# Word Travels Fast — TryHackMe Video Forensics Write-up

> **Spoiler warning:** This write-up contains the solution to the Yeti challenge. Use it only for the authorized CTF task. The original video and reconstructed executable are deliberately not distributed here.

## 1. Challenge overview

| Field | Details |
| --- | --- |
| Challenge | Word Travels Fast |
| Category | Digital forensics / steganography / reverse engineering |
| Evidence | `challenge-1794812965658.mp4` |
| Target | Local challenge file only; no target machine |
| Required format | `ABC-DEFGH` |
| Recovered code | `BCA-BGHCD` |

The Yeti claims that his video message contains a key. The objective is to discover the code without modifying the original evidence or needing to execute an unknown binary.

The solution is not a flag visibly embedded in a frame. It is a deliberately constructed MP4/ELF file with a hidden header, an encoded map and a Sokoban-style puzzle.

## 2. Investigation workflow

```mermaid
flowchart TD
    A[Original MP4] --> B[Hash and inspect metadata]
    B --> C[Inspect frames and audio]
    B --> D[Parse MP4 boxes]
    D --> E[Find hidden free box]
    E --> F[Extract riddle and ELF header]
    F --> G[Replace first 64 bytes in a copy]
    G --> H[Inspect ELF with readelf and objdump]
    H --> I[Decode XOR-obfuscated map and hints]
    I --> J[Solve labeled crate puzzle with Python BFS]
    J --> K[BCA-BGHCD]
```

The visual/audio branch was an exploratory check, not the source of the recovered code.

## 3. Tools and setup

| Tool | Purpose |
| --- | --- |
| `sha256sum` / Python `hashlib` | Evidence integrity and reproducibility |
| `file` | Identify file signatures and formats |
| `ffprobe` | Inspect video/audio streams, frame count and duration |
| FFmpeg / Python image and signal processing | Extract frames, inspect audio and produce contact sheets/spectrograms |
| `strings` | Locate readable text inside binary data |
| Python `struct`, `re`, `pathlib` | Parse MP4 boxes, extract hexadecimal header, reconstruct ELF |
| `readelf` | Inspect the recovered executable's header and memory mapping |
| `objdump` | Disassemble raw x86-64 instructions and recover the XOR formula |
| Python `collections.deque` | Breadth-first search (BFS) of puzzle states |

On Debian, Ubuntu or Kali Linux:

```bash
sudo apt update
sudo apt install -y python3 ffmpeg binutils file coreutils
```

The two main scripts use only the Python standard library. `xxd`, ExifTool, Binwalk, Ghidra and Audacity are optional alternatives; they are not required and are not claimed to have produced this solution. The shell commands for visual/audio inspection below are reproducible equivalents of the preliminary checks, not a verbatim transcript of every original command.

## 4. Preserve and identify the evidence

```bash
VIDEO=challenge-1794812965658.mp4
sha256sum "$VIDEO"
file "$VIDEO"
ffprobe -v error -show_format -show_streams "$VIDEO"
```

Verified input SHA-256:

```text
050463a9951d4125ed5688d9f74ce06d3f32c6708c9dace9ee66396da6c92215
```

Observed media properties:

| Property | Value |
| --- | --- |
| File size | 9,853,382 bytes |
| Container | ISO Base Media / MP4 |
| Duration | 46.122 seconds (container) |
| Video | H.264, 1920 × 1080, 25 fps, 1,153 frames |
| Audio | AAC, stereo, 48 kHz |

An MP4 playing normally does not imply that all of its bytes are audiovisual content. File identification tells us which format is recognized, not whether other data is concealed in the file.

## 5. Preliminary video and audio forensics

Play the clip first. Look for unusual flashes, frames, overlays, QR codes, subtitles, and suspicious audio. These are standard triage techniques, but no flag was established from these checks here.

Generate a contact sheet sampled every five seconds:

```bash
ffmpeg -hide_banner -i "$VIDEO" -vf 'fps=1/5,scale=320:-1,tile=5x2' -frames:v 1 contact.jpg
```

Extract every frame if a single-frame message is suspected (this can consume substantial disk space):

```bash
mkdir -p frames
ffmpeg -hide_banner -i "$VIDEO" frames/frame_%05d.png
```

Extract audio and visualize its frequency content:

```bash
ffmpeg -hide_banner -i "$VIDEO" -vn -c:a pcm_s16le audio.wav
ffmpeg -hide_banner -i audio.wav -lavfi 'showspectrumpic=s=1600x800:legend=1' -frames:v 1 spectrum.png
```

A spectrogram visualizes how frequencies change over time. Encoded text may appear as frequency patterns. Stereo channel subtraction can also expose a signal present differently in the two channels:

```bash
ffmpeg -hide_banner -i audio.wav -af 'pan=mono|c0=0.5*c0-0.5*c1' difference.wav
ffmpeg -hide_banner -i difference.wav -lavfi 'showspectrumpic=s=1600x800:legend=1' -frames:v 1 difference-spectrum.png
```

I inspected frames, glitches, brightness-adjusted imagery and audio spectrograms during the original investigation. They did not establish the code. The decisive clue came from inspecting the container's raw bytes.

## 6. Discover hidden data in the MP4 container

Start with readable strings:

```bash
strings -a -t x "$VIDEO" | grep -A 5 -B 2 'A video I leave'
```

MP4 files are organized into structures called boxes (also called atoms). A typical box begins with a four-byte big-endian length followed by a four-byte type. The length includes the header. Some boxes use an extended 64-bit length.

| Box | Meaning |
| --- | --- |
| `ftyp` | File type and compatibility brands |
| `moov` | Movie and track metadata |
| `mdat` | Encoded media samples |
| `free` | Free space/padding that media players may ignore |

Parsing the top-level boxes reveals:

| File offset (hex) | Type | Total length (bytes) |
| --- | --- | ---: |
| `0x00000000` | `ftyp` | 32 |
| `0x00000020` | `moov` | 36,417 |
| `0x00008e61` | `free` | 8 |
| `0x00008e69` | `mdat` | 9,809,438 |
| `0x00963c87` | `free` | 7,487 |

The final `free` box is interesting: it has 7,479 bytes of payload, starts near the end of the file and is not required for normal playback. A `free` box is not inherently malicious or suspicious; here its actual contents confirm intentional concealment.

The extracted payload begins with:

```text
A video I leave for the fools who ascend,
but films become fangs when the first bytes you bend.
Strike the head from the reel, sixty-four runes overwrite,
and the elf beneath wakes to greet you tonight.
```

Followed by this 128-character hexadecimal string:

```text
7f454c4602010100000000000000000002003e0001000000163ed60000000000de3d960000000000000000000000000000000000400038000100000000000000
```

Two hex digits represent one byte. This string therefore represents exactly 64 bytes. Its first four decoded bytes are `7f 45 4c 46`, the ELF signature (`\x7fELF`). A standard ELF64 file header is 64 bytes long, matching the riddle.

## 7. Reconstruct the hidden ELF

The riddle says to overwrite the first 64 bytes, not append the header, carve only the `free` payload, or prepend an extra header. The remaining bytes of the original MP4 already contain the program at the offsets the header expects.

Save the following as `extract.py`:

```python
from pathlib import Path
import hashlib
import re
import struct
import sys

src = Path(sys.argv[1] if len(sys.argv) > 1 else 'challenge-1794812965658.mp4')
data = src.read_bytes()
print('SHA-256:', hashlib.sha256(data).hexdigest())
pos = 0
header = None
while pos + 8 <= len(data):
    size, kind = struct.unpack_from('>I4s', data, pos)
    head_size = 8
    if size == 1:
        size = struct.unpack_from('>Q', data, pos + 8)[0]
        head_size = 16
    elif size == 0:
        size = len(data) - pos
    if size < head_size or pos + size > len(data):
        raise ValueError(f'Invalid box at {pos:#x}')
    print(f'{pos:#010x} {kind.decode("ascii", errors="replace"):4} {size:>9} bytes')
    if kind == b'free':
        payload = data[pos + head_size:pos + size]
        m = re.search(rb'(?m)^7f454c46[0-9a-fA-F]{120}$', payload)
        if m:
            Path('yeti_payload.bin').write_bytes(payload)
            print(payload[:m.end()].decode('ascii', errors='replace'))
            header = bytes.fromhex(m.group().decode())
    pos += size
assert header is not None and len(header) == 64
assert header[:4] == b'\x7fELF'
recovered = header + data[64:]
Path('yeti_recovered.elf').write_bytes(recovered)
print('ELF SHA-256:', hashlib.sha256(recovered).hexdigest())
```

Run:

```bash
python3 extract.py "$VIDEO"
file yeti_recovered.elf
sha256sum yeti_recovered.elf
```

Output files:

- `yeti_payload.bin`: the final `free` box's payload, excluding its eight-byte box header.
- `yeti_recovered.elf`: the entire original file with only its first 64 bytes replaced.

Verified reconstructed ELF SHA-256:

```text
5009f5b32c3e4b65e2a38e23383a994cade404016a96adfa62d5f6f4bdd3f5fa
```

`file` identifies it as an ELF 64-bit little-endian x86-64 executable, statically linked, with no section header. The file size remains unchanged. Do not execute unknown recovered binaries on your host. Static inspection was enough for this solution.

## 8. Analyze the executable without running it

```bash
readelf -h -l yeti_recovered.elf
```

Key findings:

| ELF field | Value |
| --- | --- |
| Class | ELF64 |
| Architecture | x86-64 |
| Entry point | `0xd63e16` |
| Program header offset | `0x963dde` (9,846,238) |
| Section headers | None |
| Load segment file offset | `0x0` |
| Load segment virtual address | `0x400000` |
| Load segment permissions | Read and execute |

ELF program headers tell the loader how to map file bytes into virtual memory. Section headers are useful to analysis tools but are not mandatory for a loadable executable. Because this file has no section header table, use `objdump` in raw-binary mode with the correct x86-64 architecture and virtual base rather than relying on ordinary section-based disassembly.

```bash
objdump -D -b binary -m i386:x86-64 \
  --adjust-vma=0x400000 \
  --start-address=0xd63e16 --stop-address=0xd64ec4 \
  yeti_recovered.elf > disasm.txt
```

For this load segment:

```text
file_offset = virtual_address - 0x400000
```

At entry point `0xd63e16`, the code calls the main routine at `0xd64168`. The main routine repeatedly calls `0xd63e6d` with grid coordinates. This small helper is the key to decoding the map.

## 9. Reverse the XOR-obfuscated map

Inspect the helper in isolation:

```bash
objdump -D -b binary -m i386:x86-64 \
  --adjust-vma=0x400000 \
  --start-address=0xd63e6d --stop-address=0xd63e95 \
  yeti_recovered.elf
```

Relevant instructions (AT&T syntax, abbreviated):

```asm
mov    $0xb,%al           # 11
imul   %edi,%eax          # x multiplier
mov    %eax,%edx
mov    $0x1d,%al          # 29
imul   %esi,%eax          # y multiplier
imul   $0x4c,%rsi,%rsi    # 76-byte row stride
lea    0x37(%rdx,%rax,1),%eax  # add 55
lea    0x12e8(%rip),%rdx       # 0xd65176
add    %rsi,%rdx
xor    (%rdx,%rdi,1),%al
ret
```

The function uses the low eight bits of the arithmetic result. From the assembly, the decoded byte at coordinates `(x, y)` is:

```python
key = (11*x + 29*y + 55) & 0xff
character = encoded_byte ^ key
```

The main routine iterates over 76 columns (`0x4c`) and 28 rows (`0x1c`). The map is stored at virtual address `0xd65176`, hence file offset `0x965176`.

XOR is reversible: `(data XOR key) XOR key = data`. Here the key is a predictable coordinate-dependent byte, so this is obfuscation rather than strong encryption.

Extract the map with Python:

```python
from pathlib import Path
p = Path('yeti_recovered.elf').read_bytes()
for y in range(28):
    print(''.join(chr(p[0x965176 + y*76 + x] ^ ((11*x + 29*y + 55) & 255))
                  for x in range(76)))
```

The puzzle itself occupies a sealed room in the middle of a larger 76 × 28 map. The relevant crop, global columns 32–43 and rows 5–11, is:

```text
############
##BCD#FGHIJ#
#  #      ##
# b c#d##a #
# #        #
#   #@ #####
############
```

| Symbol | Meaning |
| --- | --- |
| `#` | Wall |
| Space | Traversable floor |
| `@` | Player |
| `a`, `b`, `c`, `d` | Labeled movable crates A–D |
| `B C D F G H I J` | Fixed letter goal tiles |

## 10. Decode the hidden game instructions

The map is not the only obfuscated data. Other strings use XOR with a byte starting at `0x5a` and increasing by `0x6d` (109) for every character. A loop near virtual address `0xd64a60` demonstrates this pattern.

```python
from pathlib import Path
p = Path('yeti_recovered.elf').read_bytes()
for offset, length in [(0x965016, 53), (0x965056, 59)]:
    message = bytes(p[offset+i] ^ ((0x5a + 109*i) & 255)
                    for i in range(length))
    print(message.replace(b'\x01', b'').decode('ascii'))
```

Decoded instructions:

```text
Their final positions must ascend from left to right.
To get the flag, push crates A B C D onto letter tiles.
```

The game is a labeled variant of Sokoban. You push, never pull, crates. The four crates must occupy letter tiles in alphabetical crate order from left to right. Read the top row afterward, replacing the original goal letters under crates with the corresponding crate letters.

## 11. Solve the puzzle using breadth-first search

Manually moving crates is possible, but writing a solver is more reproducible. The solver models the following:

1. A state consists of four labeled crate positions and the player's reachable component.
2. A flood fill finds all tiles the player can walk to without moving a crate.
3. A push is legal only if the player can stand behind the crate and the destination is empty and traversable.
4. Reverse-push reachability prunes static dead squares where a crate cannot reach any goal, even without other crates.
5. Crates on the upper goal row cannot be pulled down or pass each other because of the wall above. The solver prunes states with incompatible crate ordering there.
6. BFS explores remaining push states, remembers predecessors, and reconstructs a valid sequence of walking and pushing moves. Equivalent player positions within the same reachable component share one state key.

Unlike the usual Sokoban puzzle, crate identity matters. Sorting the crate positions before storing them would lose information about the required A–D order. The search optimizes pushes rather than total individual walking steps.

Save as `solve.py`:

```python
from collections import deque
from pathlib import Path
import sys

p = Path(sys.argv[1] if len(sys.argv) > 1 else 'yeti_recovered.elf').read_bytes()
W, H, OFFSET = 76, 28, 0x965176
grid = [''.join(chr(p[OFFSET + y*W + x] ^ ((11*x + 29*y + 55) & 255))
                for x in range(W)) for y in range(H)]
print('\n'.join(grid))
# The puzzle room is sealed off from the surrounding decorative area.
cells = {(x, y): grid[y][x] for y in range(6, 11)
         for x in range(32, 44) if grid[y][x] != '#'}
points = list(cells)
index = {p: i for i, p in enumerate(points)}
dirs = [(0,-1), (1,0), (0,1), (-1,0)]
keys = 'wdsa'
adj = [[index.get((x+dx, y+dy), -1) for dx, dy in dirs] for x, y in points]
start = tuple(next(index[p] for p, c in cells.items() if c == label) for label in 'abcd')
player = next(index[p] for p, c in cells.items() if c == '@')
goals = {index[p] for p, c in cells.items() if c.isupper()}

def reach(player, boxes):
    paths = {player: ''}
    queue = [player]
    for current in queue:
        for d, nxt in enumerate(adj[current]):
            if nxt >= 0 and nxt not in boxes and nxt not in paths:
                paths[nxt] = paths[current] + keys[d]
                queue.append(nxt)
    return paths

# Reverse-push search: a crate must have a possible route to some goal.
alive = set(goals)
queue = list(goals)
for pos in queue:
    for d, prev in enumerate(adj[pos]):
        if prev >= 0 and adj[prev][d] >= 0 and prev not in alive:
            alive.add(prev)
            queue.append(prev)

# Canonicalize player positions in the same reachable component.
initial = (start, min(reach(player, start)))
todo = deque([(start, player, initial)])
seen = {initial: None}
found = set()
count = 0
while todo:
    boxes, player, state = todo.popleft()
    count += 1
    if all(b in goals for b in boxes) and tuple(sorted(boxes)) == boxes:
        if boxes not in found:
            found.add(boxes)
            route, cursor = [], state
            while seen[cursor] is not None:
                cursor, moves = seen[cursor]
                route.append(moves)
            route = ''.join(reversed(route))
            code = ''.join('ABCD'[boxes.index(i)] if i in boxes else cells[points[i]]
                           for i in sorted(goals))
            print('Goal tiles:', [(points[b], cells[points[b]]) for b in boxes])
            print('Moves:', route)
            print('Code:', code[:3] + '-' + code[3:])
            print('First reached at state:', count, flush=True)
    paths = reach(player, boxes)
    for bi, b in enumerate(boxes):
        for d, nxt in enumerate(adj[b]):
            stand = adj[b][(d+2)%4]
            if nxt not in alive or nxt in boxes or stand not in paths:
                continue
            # Goal row is against a wall; crates there cannot pass each other.
            if nxt in goals and any(bb in goals and ((bj < bi and bb >= nxt) or
                   (bj > bi and bb <= nxt)) for bj, bb in enumerate(boxes) if bj != bi):
                continue
            new_boxes = boxes[:bi] + (nxt,) + boxes[bi+1:]
            new_state = (new_boxes, min(reach(b, new_boxes)))
            if new_state not in seen:
                seen[new_state] = (state, paths[stand] + keys[d])
                todo.append((new_boxes, b, new_state))
print('States examined:', count, '| distinct solved arrangements:', len(found))
```

Run:

```bash
python3 solve.py yeti_recovered.elf
```

The reconstructed solver was rerun successfully on the supplied MP4's recovered ELF. Output:

```text
Goal tiles: [((36, 6), 'D'), ((38, 6), 'F'), ((41, 6), 'I'), ((42, 6), 'J')]
Code: BCA-BGHCD
First reached at state: 107865
States examined: 183625 | distinct solved arrangements: 1
```

The search enumerated 183,625 canonical push states using the stated pruning rules and found one distinct solved arrangement. That does not mean that there is only one valid movement sequence.

## 12. Derive the flag

| Original goal tile | Occupant | Readout |
| --- | --- | --- |
| B | None | B |
| C | None | C |
| D | Crate A | A |
| F | Crate B | B |
| G | None | G |
| H | None | H |
| I | Crate C | C |
| J | Crate D | D |

```text
Original: B C D   F G H I J
Solved:   B C A   B G H C D
Flag:     BCA-BGHCD
```

**Final answer: `BCA-BGHCD`**

The challenge expressly asks for the hyphenated code rather than a `THM{...}` wrapper. This result is verified by static decoding and the solver, not by a live TryHackMe submission.

## 13. What this teaches about video forensics

- **Visual forensics:** frame extraction, temporal sampling, contrast adjustment, and examination for overlays or hidden messages.
- **Audio forensics:** analyze channels, waveforms and spectrograms for concealed signals.
- **Container forensics:** inspect structural elements, declared lengths, unreferenced data, padding and unexpected payloads. A standard media player only exposes the tracks it knows how to render.
- **File signature analysis:** recognize magic bytes and distinguish file identification from full-file content validation.
- **Binary reconstruction:** follow evidence-supported offsets and repair a modified header on a copy. The original MP4 and the recovered ELF share all bytes after offset 64.
- **Static reverse engineering:** derive data formats and transformations from machine instructions without running unknown programs.
- **Algorithmic solving:** replace tedious interactive trial and error with a deterministic state-space search.

The most important lesson is to investigate the complete byte stream, not just what a player renders. This is a challenge-specific dual-format construction that can be transformed from MP4 into ELF; it is not a claim that ordinary MP4 files are executable.

## 14. Reproduction checklist

```bash
# Obtain the authorized challenge MP4 from TryHackMe.
# Save the two Python scripts above in the same directory.
python3 extract.py challenge-1794812965658.mp4
readelf -h -l yeti_recovered.elf
python3 solve.py yeti_recovered.elf
```

Recommended GitHub repository structure:

```text
word-travels-fast/
├── README.md
├── extract.py
├── solve.py
└── .gitignore
```

Suggested `.gitignore` to avoid accidentally committing the challenge media, reconstructed ELF or generated forensic artifacts:

```gitignore
*.mp4
*.elf
*.bin
*.wav
frames/
contact.jpg
*spectrum.png
disasm.txt
__pycache__/
```

Check the CTF's publication rules before making a solution public, especially while the challenge is active. The code and write-up are for educational and authorized CTF use.
