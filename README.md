# AFV — Sony AF data visualizer

> **Status: archived.** This repository is read-only and no longer maintained.
> Kept as-is for reference. Alternatives:
> - [A7Info](https://soens.de/a7info.html) (freeware, actively maintained) — Sony E-mount
>   EXIF/MakerNotes viewer with AF point / Eye-AF overlay, plus A7InfoLR plugin for Lightroom;
> - [Focus Points](https://github.com/FocusPointsLrC/Focus-Points) — Lightroom Classic plugin (Sony supported);
> - Lightroom Classic has a basic AF-point display built in (Canon, Nikon, Sony).
> The tool is still useful for legacy SLT/ILCA bodies (15/19-point dedicated PDAF sensors) that
> the modern tools do not cover. Prepared for archival with Hermes Agent.

# ATTENTION! Due to dependencies of Python 3.6 of some MSVC libraries and compatibility problems of built EXE's in different Windows versions, code reworked to Python 2.7. Please see the most recent versions at branch - https://github.com/SK-Hardwired/s_afv/tree/s-afv-python-27

![alt text](a7rm2_afv.jpeg "AFV tool displaying focus data on photo made with ILCE-7RM2")

Visualizer of AF data from Sony cameras JPEG and ARW (RAW) EXIFs. This tool visualizes PDAF/CAF
statuses stored in EXIF metadata of JPEGs and ARW files from Sony cameras (parsed via ExifTool).
I.e. this tool shows where the camera focused.

With this tool you can see:
- For SLT cameras with 15-points PDAF (SLT-A33, SLT-A55, SLT-A35, SLT-A65, SLT-A57, SLT-A58):
  - AF hit status for each sensor at shutter release (color from black = out of focus to white = in focus)
  - Face detection frames (red)
  - AF points used for final focus adjustments (red frame)
  - AF point reported as in focus (yellow circle)
- For SLT cameras with 19-points PDAF (SLT-A77, SLT-A99): same without face/AF-point markers
- For CAF cameras (e.g. DSC-RX100M4, DSC-RX10M3 and older Cybershots): face frames, in-focus area
- For Hybrid AF cameras (ILCE-5100, ILCE-6000, ILCE-6300, ILCE-6400, ILCE-6500, ILCE-7RM2, ILCA-99M2,
  ILCA-77M2, ILCE-9, ILCE-7RM3, ILCE-7M3, DSC-RX100M6, DSC-RX10M4, DSC-RX100M7, ILCE-7RM4, ILCE-1, …):
  face frames, focus area, used on-sensor AF points, Eye AF marker; for ILCA-77M2/99M2 also
  dedicated PDAF sensor statuses
- For newer bodies with `FocusLocation` (ILCE-6400/6100/6600, ILCE-9, ILCE-7RM4, DSC-RX100M7, ILCE-1, ZV-1 …):
  focus point / tracking frame overlay

![alt text](pics/afv_a57_2.JPG "AF points statuses on SLT-A57 photo")

## Requirements

- Python 3.9+
- `matplotlib` (>= 3.8), `numpy`, `Pillow`, `rawpy` (to read ARW)
- Phil Harvey's **ExifTool** — download from https://exiftool.org/ (Windows: `exiftool(-k).exe`,
  rename to `exiftool.exe`). It must be in `PATH` or placed next to `afv.py`. The tool calls it as
  `exiftool`/`exiftool.exe`.
- Tkinter (part of standard Python on Windows/macOS)

## Installation

```bash
pip install -r requirements.txt
# put exiftool.exe into PATH or into this folder
python afv.py
```

## Usage

1. Run `python afv.py`.
2. Press **Open...**, select a JPEG or ARW file.
3. Use **Previous/Next** to walk through images in the same folder, **Save** to export the
   annotated image as JPEG (EXIF is copied from the source via exiftool), **1:1/Fit** to toggle zoom.

Notes:
- Use original camera JPEGs/ARW only: editing software strips or rewrites Sony MakerNotes and
  AF data is lost.
- The old `dist/afv.exe` (2017–2021 PyInstaller build, 32 MB) was removed from the repository;
  build your own if needed: `pyinstaller --onefile afv.py`.

## Known limitations

- AF point layouts are hard-coded per camera model family (see `afv.py`).
- Lens distortion is not applied; RAW is cropped to `Full Image Size` from EXIF.
- No roll-angle straightening; no support for newer models released after 2021 unless their
  EXIF matches an already known pattern.

## License

This is free and unencumbered software released into the public domain — see [LICENSE](LICENSE) (Unlicense).
