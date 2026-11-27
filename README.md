# Shotcut frame-label checks

Use a short, visibly labelled fixture to check whether a cut stayed in place after reopening a native Shotcut project. These notes and the comparison script are original FOSS Desk material. AI helped prepare this documentation and script.

## Fixture

1. Make two silent 150-frame clips at 25 fps. Put A000 through A149 on the first clip and B000 through B149 on the second, in a fixed high-contrast location. Use your own synthetic artwork.
2. On one video track, keep A025–A124 inclusive and append B000–B149. Export the timeline at 25 fps, with audio disabled.
3. Save the MLT, quit Shotcut, reopen the MLT, and export again with the same settings.
4. Decode both outputs. The expected checkpoints are frame 0 = A025, 99 = A124, 100 = B000, and 249 = B149. Inspect those labels visually in both exports. The boundary pair catches an off-by-one cut that a duration check can miss.

## Compare repeated output

Run FFmpeg separately for each export:

```bash
ffmpeg -v error -i before.mp4 -map 0:v:0 -an -f framemd5 before.framemd5
ffmpeg -v error -i reopened.mp4 -map 0:v:0 -an -f framemd5 reopened.framemd5
```

Save this snippet as `check.py` and run `python check.py` from the same directory:

```python
from pathlib import Path

def video_hashes(filename):
    hashes = []
    for line in Path(filename).read_text(encoding="utf-8").splitlines():
        if not line.strip() or line.lstrip().startswith("#"):
            continue
        fields = [field.strip() for field in line.split(",")]
        if len(fields) != 6 or fields[0] != "0":
            raise ValueError(f"Unexpected framemd5 row in {filename}: {line}")
        hashes.append(fields[-1])
    return hashes

before = video_hashes("before.framemd5")
after = video_hashes("reopened.framemd5")
if len(before) != 250 or len(after) != 250:
    raise SystemExit(f"Expected 250 frames in each export; got {len(before)} and {len(after)}")
print("Expected labels: 0 A025, 99 A124, 100 B000, 249 B149")
mismatches = [index for index, pair in enumerate(zip(before, after)) if pair[0] != pair[1]]
if mismatches:
    raise SystemExit(f"Decoded frames differ; first affected indices: {mismatches[:12]}")
print("250 decoded frame hashes match; confirm the four visible labels separately.")
```

In the documented Windows test, both outputs were 250 frames over 10 seconds, the four labels matched, and all decoded frame hashes matched. Different encoder settings or a different project can change frame hashes without shifting a cut. This fixture does not cover audio, hardware encoding, or Premiere project import.

I maintain FOSS Desk. The [actual Shotcut test and its limits](https://fossdesk.com/adobe-alternatives/#premiere) include the sampled frame evidence and project details.
