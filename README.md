# FrameCut v0.1.0

Read-only candidate scene/shot boundary detection using FFmpeg's scene-change score. FrameCut helps an editor review a rough cut or identify candidate shot divisions. It does not know editorial intent: flashes, camera movement, exposure jumps, cuts, fades and dissolves can all change its score. **Every candidate requires visual review.**

## Run

Python 3.10+ and local FFmpeg and ffprobe on PATH. No Python runtime dependencies. From the checkout:

```bash
python -m framecut detect rough.mov --threshold 0.35 --output cuts.json
python -m framecut detect rough.mov --threshold 0.25 --output cuts.csv
```

Use a lower threshold to examine more potential boundaries; higher thresholds may miss real cuts. All decoded frames are scored; no automatically suppressed adjacent detections. The first decoded frame is not a cut. The report gives zero-based decoded presentation frame indexes, the integer source PTS tick, explicit time-base, source PTS seconds, seconds relative to the first decoded frame, FFmpeg rounded score, reported rational average/nominal fps, and measured cadence compatibility. The score cutoff uses FFmpeg's rounded six-decimal metadata, not an assertion about an exact edit.

Only a local regular single-file media source is accepted. Common MOV/MP4/MKV/WebM/AVI/MPEG/MXF/FLV/OGG/ASF formats; no playlists, concat scripts, URL sources or external network protocols. By default the first non-cover-art video is analyzed; choose a different absolute FFprobe stream index with `--stream-index N`. Audio is not decoded, re-encoded or analyzed by FrameCut. Source is opened read-only and checked for file-stat changes through analysis. Use an idle stable source.

Without `--output`, reports go to stdout. Optional `--format json` or `--format csv`; CSV includes a summary row even with no detections. Reports and EDLs are exclusively created and never overwrite any existing file. If a run is interrupted while writing a new report, inspect it before use. CSV paths are untrusted text: import spreadsheet columns as text, not formulas.

## CMX 3600 candidate EDL

Only exact 24, 25 and 30 fps constant-cadence, non-drop video-only candidate segments are supported in this initial version. The reported average and nominal rate must match the explicitly supplied FPS, and decoded PTS increments must follow the constant-rate pattern within the decoded stream's time-base quantization. VFR, fractional rates (23.976/29.97/59.94 included), 50/60 fps, duplicate/non-monotonic/missing PTS, corrupted decode, inconsistent frame counts and >999 events are not supported for EDL export. A valid JSON/CSV candidate report can still be delivered when cadence prevents EDL output.

```bash
python -m framecut detect rough.mov --output cuts.json --edl candidate.edl \
    --edl-fps 24 --source-start 00:00:00:00 --record-start 01:00:00:00 --reel AX
```

Supply the **actual first decoded source frame timecode** yourself. Embedded source timecode tags are shown in JSON if present but never assumed authoritative or automatically interpreted. Record start is also explicit. Frame indexes are added to these bases using integer non-drop timecode; source and record out points are exclusive. No wrap beyond 24 hours is allowed. Reel identifiers are one to eight uppercase ASCII letters/digits/underscores, and the clip basename must be ASCII. All source frames are partitioned using candidate boundaries, with no omitted frames or synthetic transitions. The EDL represents straight cuts only and cannot represent dissolves; review and adjust before importing into an editor. The clip must be correctly mapped/relinked in the editor. No audio events, source modification, project changes, automatic import or live Resolve integrations.

Exit code 0 means report completed, code 2 means report completed but requested EDL unsupported, 1 means invalid input or decode/output failure, and 130 means interruption. A report with 0 candidates means none crossed the threshold, **not** that the video contains no edits.

### Testing

```bash
python -m unittest discover -s tests -v
```

Tests generate tiny synthetic video files with FFmpeg and validate actual CLI results (no private assets). Windows/Linux CI configuration installs FFmpeg; actual NLE import/Windows environment and professional source reels are not certified by local tests. No GUI or installer is provided.
