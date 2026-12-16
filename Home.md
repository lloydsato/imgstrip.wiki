# imgstrip wiki

Dec 16, 2026 · @Lloyd Sato

imgstrip removes metadata and hidden data from images. It rebuilds each file from its decoded pixels, checks the result, and writes nothing if a check fails.

This wiki covers version 2.1.1 of [lloydsato/imgstrip](https://github.com/lloydsato/imgstrip), read at commit [9c18554](https://github.com/lloydsato/imgstrip/commit/9c18554967fa56fe047181348174b481c8be9274). It needs Python 3.11 or newer and is BSD-3-Clause licensed (versions up to 1.2.0 were AGPL-3.0-or-later).

## Pages

| Page | Answers |
| --- | --- |
| Getting started | How do I install it and clean a photo? |
| Command line | What does each option do? |
| Web app and Python | How do I use it in a browser or from code? |
| How it works | What happens to a file, and what checks it? |
| Hidden data | What about steganography and camera fingerprints? |
| Credentials and records | How do I show later what was done? |
| Security and limits | What is not guaranteed, and how do I report a flaw? |
| Development | How is the project built, tested and released? |

## Formats

| Support | Formats |
| --- | --- |
| Same format out | JPEG (MPO comes out as JPEG), PNG/APNG, WebP, GIF, TIFF, BMP, HEIC/HEIF, AVIF |
| Read, written as PNG | ICO, PSD (8-bit), TGA, QOI, JPEG 2000, PCX, SGI, PNM, ICNS, DDS |
| Refused with an error | Camera RAW (DNG, CR2, NEF, ARW and others), 16-bit Lab TIFF, 16-bit PSD, SVG, PDF, EPS |

## Source documents in the repository

- [README](https://github.com/lloydsato/imgstrip/blob/main/README.md): short introduction, generated from `docs/README.template.md`
- [Technical reference](https://github.com/lloydsato/imgstrip/blob/main/docs/REFERENCE.md): the full detail behind most of these pages
- [JPEG coefficient workflow](https://github.com/lloydsato/imgstrip/blob/main/docs/DCT_WORKFLOW.md): diagrams of the DCT modes
- [Security policy](https://github.com/lloydsato/imgstrip/blob/main/SECURITY.md) and [changelog](https://github.com/lloydsato/imgstrip/blob/main/CHANGELOG.md)

# Getting started

Install from PyPI, then point `imgstrip` at a photo. The clean copy is saved beside the original, which is not modified.

## Install

```console
pip install imgstrip                # or: pipx install imgstrip / uv tool install imgstrip
imgstrip --version                  # imgstrip 2.1.1
imgstrip --self-test                # proves the installation works end to end
```

Dependencies are Pillow 13.0.0 or newer, numpy 1.26 or newer and pillow-heif 0.18 or newer. imgstrip refuses to start on an older Pillow, because older versions can return memory as the pixels of damaged TIFF files.

| Extra | Adds |
| --- | --- |
| `pip install 'imgstrip[c2pa]'` | Content Credentials signing (c2pa-python 0.38 or 0.39, cryptography) |
| `pip install 'imgstrip[record]'` | Signed processing records (cryptography) |

## First commands

```console
$ imgstrip --check holiday.jpg
FOUND    holiday.jpg (JPEG 640x480): 4 item(s)
           [metadata] EXIF: make=NIKON, model=COOLPIX P6000, date=2008:10:22 16:28:39
           [metadata] GPS location: 43.467448, 11.885127
           [hidden]   Embedded EXIF thumbnail: 6702 bytes
           [metadata] XMP: 4000 bytes

$ imgstrip holiday.jpg
cleaned  holiday.jpg -> holiday.clean.jpg
           removed: EXIF, GPS location, Embedded EXIF thumbnail, XMP
```

The example output is the README's.

## Everyday tasks

| Task | Command |
| --- | --- |
| See what a photo gives away | `imgstrip --check photo.jpg` |
| Clean one photo | `imgstrip photo.jpg` |
| Clean a folder and its subfolders | `imgstrip -r my-photos/ -o clean-photos/` |
| Replace the originals | `imgstrip -i photo.jpg` |
| Give outputs random names | `imgstrip --random-name photo.jpg` |
| Clean a JPEG with no quality loss | `imgstrip --jpeg-lossless photo.jpg` |
| Convert while cleaning | `imgstrip --format png photo.jpg` |
| Do all the work but write nothing | `imgstrip -n photo.jpg` |
| Also search pixels for hidden data | `imgstrip --check --deep photo.png` |
| Use a pipe | `cat a.heic \| imgstrip - --format jpeg > a.jpg` |
| Open the web app | `imgstrip-web` |

JPEGs are re-encoded at quality 95 by default. `--jpeg-lossless` avoids that loss but keeps the compressed picture data, so use it only for pictures you trust.

# Command line

`imgstrip [options] PATH ...` cleans files or folders; `-` reads standard input. Originals are changed only with `-i`, and existing outputs are overwritten only with `-f`.

## Exit status

| Status | Meaning |
| --- | --- |
| 0 | Success, or `--check` found everything clean |
| 1 | At least one file failed |
| 2 | Usage error |
| 3 | `--check` found metadata or hidden data, or a record did not verify |

## Output

| Option | Effect |
| --- | --- |
| `-o PATH` | Output file, or folder for several inputs; `-` is stdout |
| `-i`, `--in-place` | Replace originals atomically |
| `--backup-suffix SUFFIX` | With `-i`, keep each original; the backup still holds its metadata |
| `-s`, `--suffix` | Suffix before the extension (default `.clean`) |
| `--random-name` | Random output file names |
| `-f`, `--force` | Overwrite existing outputs |
| `-r`, `--recursive` | Walk folders; hidden folders are skipped |

## Processing

| Option | Effect |
| --- | --- |
| `--format FMT` | `jpeg png webp gif tiff bmp avif heif` (aliases `jpg`, `tif`, `heic`) |
| `-q`, `--quality N` | Lossy quality; default 95 for JPEG and WebP, 90 for AVIF and HEIF |
| `--jpeg-lossless` | No re-encode; compressed data copied bit for bit |
| `--jpeg-canonical` | Rebuild JPEG data from its coefficients; pixels unchanged |
| `--icc convert\|sanitize\|drop` | Colour profile: convert to sRGB (default), rebuild anonymously, or discard |
| `--no-auto-orient` | Do not apply EXIF orientation to the pixels |
| `--scrub-lsb` | Randomise least-significant bits |
| `--scrub-alpha` | Clean data hidden in transparency |
| `--alpha-tolerance N` | 1 to 32, default 5 |
| `--scrub-dct` | Destroy JPEG coefficient steganography; costs quality |
| `--dct-min-psnr DB` | Refuse a larger change than this (default 25; 0 never refuses) |
| `--scrub-prnu` | Disrupt the camera sensor fingerprint |
| `--optimize` | Extra PNG compression strategies |
| `--independent-jpeg-check` | Second JPEG decoder, about 0.3 s per megapixel |

## Safety and resources

| Option | Effect |
| --- | --- |
| `--require-sandbox` | Refuse to decode without full confinement |
| `--no-sandbox` | Decode in the main process (less safe) |
| `--accept FORMATS` | Only these input formats reach a decoder |
| `--max-bytes N` | Input size limit (default 1 GiB) |
| `--max-pixels N` | Image size limit (default 150 million) |
| `-j`, `--jobs N` | Files processed in parallel |

## Modes and reporting

| Option | Effect |
| --- | --- |
| `--check` | Report what a file holds; write nothing |
| `--deep` | Also analyse the pixels, with `--check` or while cleaning |
| `-n`, `--dry-run` | Do all the work, write nothing |
| `--json` | Machine-readable report |
| `-v` / `--quiet` | Every removed item / errors only |
| `--self-test` | End-to-end installation test |
| `--version` | Print the version |

Options for `--c2pa*` and `--record*` are on the Credentials and records page.

## Memory

An 8-bit picture needs about 6 to 9 bytes per pixel at peak; a 16-bit one with alpha up to about 40. A 150-megapixel photo is about 1.4 GB, and about 6 GB as 16-bit RGBA ([measurements](https://github.com/lloydsato/imgstrip/blob/main/docs/REFERENCE.md#memory)).

# Web app and Python API

The command line, web app and Python package share one engine, so they run the same checks and fail the same way.

## Web app

`imgstrip-web` starts a server on `127.0.0.1` and opens it in your browser. It works offline, uploads nothing and never writes originals to disk.

1. Drop, choose or paste images. Each is scanned and lists what it gives away, with SHA-256 and MD5.
2. Clean. Each file is rebuilt and verified before it is offered back.
3. Download one, download a ZIP, or save to a folder. Saving never replaces an existing file.

Options come as **Sharing** (standard settings), **Evidence** (adds a signed processing record) or **Custom** (the full set of switches).

| Server option | Effect |
| --- | --- |
| `--port N` | Port (default 8765; a free one is used if taken) |
| `--no-browser` | Print the link instead; use this on shared computers |
| `--any-user` | Also serve other users of this computer |
| `--require-sandbox`, `--no-sandbox` | As on the command line |
| `--record-key FILE`, `--record-passphrase-file FILE` | Load the record signing key at start |

Access is gated by a `Host` header check, a single-use launch key, a per-tab token and, on Linux, a check of which user owns the connection. No cookies are used.

## HTTP routes

These serve the bundled page. Source: [`web/server.py`](https://github.com/lloydsato/imgstrip/blob/main/src/imgstrip/web/server.py).

| Routes | Purpose |
| --- | --- |
| `/api/session`, `/api/info`, `/api/reset` | Session, capabilities and sandbox tier, reset |
| `/api/inspect`, `/api/preview`, `/api/clean` | Scan, preview, clean |
| `/api/result/`, `/api/zip`, `/api/save` | Collect cleaned files |
| `/api/identity`, `/api/identity/test`, `/api/receipts` | Content Credentials identity and receipts |
| `/api/record/key`, `/api/record/key/new`, `/api/record/verify` | Processing records |

## Python API

```python
from imgstrip import Options, StripError, strip_image

with open("photo.jpg", "rb") as f:
    data = f.read()

try:
    result = strip_image(data, Options(scrub_lsb=True))
except StripError as exc:  # includes VerificationError: nothing was produced
    raise SystemExit(f"could not clean it safely: {exc}")

with open("photo.clean.jpg", "wb") as f:
    f.write(result.data)

print([str(item) for item in result.removed])
```

The package exports `strip_image`, `inspect_bytes`, `Options`, `Result`, `Report`, `Finding`, `StripError`, `VerificationError` and `__version__`.

`inspect_bytes` parses in the calling process, not in the decoder sandbox.

### Options fields

| Field | Default | Meaning |
| --- | --- | --- |
| `format` | `None` | Output format; `None` keeps the input's |
| `quality` | `None` | Lossy quality; `None` uses the format default |
| `jpeg_lossless` | `False` | No re-encode |
| `icc` | `"convert"` | `convert`, `sanitize` or `drop` |
| `auto_orient` | `True` | Apply EXIF orientation |
| `scrub_lsb`, `scrub_alpha`, `scrub_prnu` | `False` | The scrubbers |
| `alpha_tolerance` | `5` | 1 to 32 |
| `scrub_dct` | `"off"` | `"off"`, `"canonical"` or `"full"` (`True` means full) |
| `dct_min_psnr` | `25.0` | Quality floor for `full` |
| `optimize` | `False` | Extra PNG compression |
| `max_pixels` | 150 million | Size limit |
| `independent_jpeg` | `False` | Second JPEG decoder |
| `sandbox` | `None` | `None` follows the process-wide setting (on by default) |

### Result fields

| Field | Meaning |
| --- | --- |
| `data`, `input_format`, `output_format`, `size`, `frames` | The output and its shape |
| `removed`, `actions`, `warnings`, `input_report` | What was found and done |
| `pixels_exact`, `verified_exact`, `verified_by` | Fidelity and checks passed |
| `lsb_scrub`, `alpha_scrub`, `alpha_pixels`, `alpha_tolerance`, `dct_scrub`, `dct_psnr`, `prnu_applied` | What the scrubbers actually did |
| `kept` | Values carried over from the input besides pixels |

Read the scrubber fields, not the options you set: a scrub that cannot apply to a file is reported as not applied.

# How it works

Most cleaners delete the tags they recognise and copy the rest. imgstrip instead decodes to pixels and builds a new file, so by default only pixel values and a few structural choices carry over.

*Diagram: A file is saved only if both checks pass (cleaning pipeline, default mode)*

## The two checks

1. **Structure.** A format-aware parser walks the whole output. An unknown segment, chunk, box or tag fails the run, and so does data in padding, reserved fields, unused palette entries or under fully transparent pixels.
2. **Pixels.** The output is decoded again. Lossless formats must match bit for bit. Lossy ones must stay within a quality-dependent bound on both the mean error and the worst 8 x 8 block.

Where Pillow wrote and reads the output (PNG, APNG, BMP), a second reader that shares no code with it also checks. For default-mode JPEG that second reader runs only with `--independent-jpeg-check`. WebP, AVIF and HEIF have none.

A very noisy picture can be refused by the lossy bound. `--format png` gets it through with an exact check.

## Decoder sandbox

Image decoders are large C libraries reading bytes an attacker may have chosen, so they run in a separate process.

| System | Confinement |
| --- | --- |
| Linux 5.13+ with Landlock and seccomp (x86-64, arm64) | Reads only what Python needs; no writes, sockets or new programs; resource limits |
| Other Linux, macOS | Separate process with resource limits; one warning |
| Windows | A fresh process per file, without those limits |

`--require-sandbox` or `IMGSTRIP_REQUIRE_SANDBOX=1` turns the warning into a refusal. imgstrip does not fall back to in-process decoding by itself.

## What the output keeps

Besides pixels, the output may follow the input's format, chroma subsampling, lossy or lossless WebP, CMYK, 16-bit depth, frames, frame durations, loop count and, with `--icc sanitize`, a rebuilt colour profile. `Result.kept` names what was carried over. Orientation is applied to the pixels, and non-sRGB colours are converted to sRGB by default.

## JPEG modes that keep compressed data

`--jpeg-lossless` copies the compressed data and rebuilds everything around it. `--jpeg-canonical` and `--scrub-dct` rewrite it from the DCT coefficients. These three carry more over from the input than the default does.

## Module map

All paths are under [`src/imgstrip/`](https://github.com/lloydsato/imgstrip/tree/main/src/imgstrip).

| Area | Modules |
| --- | --- |
| Pipeline | `core.py` (decode, normalise, re-encode, verify) |
| Interfaces | `cli.py`, `web/server.py`, `web/static/` |
| Inspection and verification | `inspect.py`, `refdecode.py`, `oracles.py` |
| Sandbox | `sandbox.py`, `_seccomp.py` |
| Encoding and colour | `codecs.py`, `icc.py`, `jpeg.py`, `dct.py` |
| Hidden data | `analysis.py`, `stego.py`, `prnu.py` |
| Credentials and records | `credentials.py`, `jumbf.py`, `record.py` |
| Files and startup | `fileio.py`, `_floor.py` |
| Self-test | `selftest.py`, `fixtures.py` |

# Hidden data and scrubbers

Default cleaning removes metadata and hidden containers. Data hidden in pixel values, transparency, JPEG coefficients or the sensor's noise needs an opt-in scrubber, and no scrubber proves nothing is left.

## Which one to use

| Concern | Option | Cost |
| --- | --- | --- |
| Low bits of pixels (LSB) | `--scrub-lsb` | Each colour sample changes by at most 1/255 |
| Transparency channel | `--scrub-alpha` | Alpha near solid or clear snaps to it |
| JPEG coefficients (JSteg, F5, steghide and others) | `--scrub-dct` | Visible loss on close inspection |
| Camera sensor fingerprint | `--scrub-prnu` | Parts of the picture move by a few pixels |

## Looking first: `--deep`

`--check --deep` looks for colour under clear pixels, palette entries holding data, and LSB steganography. Two detectors must agree before a file is flagged. Reports use one of four verdicts:

| Verdict | What it tells you |
| --- | --- |
| detected | Statistics suggest LSB steganography; it can be a false alarm |
| scrubbed | Colour low bits were randomised; other methods may remain |
| not detected | The LSB tests found nothing; this is not proof |
| not scanned | Nothing was tested, and the reason is given |

## LSB and transparency

`--scrub-lsb` replaces the lowest bit of every colour sample with noise. It leaves alpha 0 and 255 alone, so add `--scrub-alpha` for transparency.

`--scrub-alpha` snaps alpha within the tolerance (default 5 of 255) to fully solid or clear, and randomises the lowest bit of the rest. A message written with a larger difference than the tolerance survives. There is no detector for the alpha channel.

## JPEG coefficients

| Option | Pixels | Effect on coefficient payloads |
| --- | --- | --- |
| `--jpeg-lossless` | Identical | Survive |
| default re-encode | Changed | Some survive, mostly from zero-changing tools |
| `--jpeg-canonical` | Identical | Survive; other JPEG hiding places are closed |
| `--scrub-dct` | Changed | Parity and support payloads destroyed; ±1 methods greatly weakened |

The reference reports 33 to 39 dB PSNR for `--scrub-dct` on its test photograph; the [workflow document](https://github.com/lloydsato/imgstrip/blob/main/docs/DCT_WORKFLOW.md) says roughly 29 to 39 dB. A receiver who already knows the carrier positions of a ±1 payload can still recover about 0.08 bit per carrier.

Both modes refuse arithmetic-coded, 12-bit, lossless and hierarchical JPEGs.

## Camera sensor fingerprint

Plain cleaning leaves the fingerprint (PRNU) in place. `--scrub-prnu` warps the picture smoothly and randomly so the sensor noise no longer lines up.

| Image size | Cleaned only (PCE) | With `--scrub-prnu` (PCE) |
| --- | --- | --- |
| 1 MP | 10,600 | 23 |
| 6 MP | 72,600 | 26–28 |
| 12 MP | 117,000 | 27–30 |

These are median values from a simulation; 60 is the usual same-camera threshold.

> **Do not rely on this if the scene can be photographed again.** Someone with an aligned reference of the same scene can undo much of the warp. It was not measured on real cameras, costs about 20 dB PSNR, and can shift text by several pixels.

It cannot be combined with `--jpeg-lossless`, `--jpeg-canonical` or `--scrub-dct`. Palette, colour-keyed and very small images (under 48 px a side) are left alone, and the report says so.

# Credentials and records

Both features are off by default. A Content Credential travels inside the image for the public; a processing record stays with your evidence.

## Content Credentials (C2PA)

A signed statement that imgstrip sanitised the image, and whether its pixels are **identical** to, **equivalent** to or deliberately **altered** from the file received. It says nothing about who took the picture or whether it is real.

```console
pip install 'imgstrip[c2pa]'
imgstrip --c2pa-test-identity ~/id-test      # throw-away TEST certificate
imgstrip --c2pa --c2pa-cert ~/id-test/test-signer-chain.pem \
         --c2pa-key ~/id-test/test-signer-key.pem --jpeg-lossless photo.jpg
imgstrip --c2pa-verify photo.clean.jpg
```

| Option | Purpose |
| --- | --- |
| `--c2pa`, `--c2pa-cert`, `--c2pa-key` | Sign with your certificate and key |
| `--c2pa-passphrase-file` | Key passphrase (or `IMGSTRIP_C2PA_PASSPHRASE`, or a prompt) |
| `--c2pa-date day\|minute` | Precision of the signing date (default day) |
| `--c2pa-detail minimal\|full` | How much the credential lists |
| `--c2pa-commit-source`, `--c2pa-receipt` | Let you later prove which original it came from |
| `--c2pa-verify`, `--c2pa-original`, `--c2pa-trust-anchors` | Check and audit credentials |

Things to know before publishing:

- Formats: JPEG, PNG, WebP, GIF, AVIF and HEIF. BMP and TIFF are not signed.
- Test certificates show to the public as **Unverified**.
- There is no trusted timestamp, so a credential reads as invalid once the certificate expires.
- The certificate names your organisation. It is not for anonymous publishing.
- The receipt holds secrets and the original's hash. Keep it private.

## Processing record

A small JSON file, optionally signed with Ed25519, holding the hashes of the original and cleaned files, versions, options, what was removed, checks passed, time, case and operator.

```console
pip install 'imgstrip[record]'
imgstrip --new-record-key ~/keys/lab.pem
imgstrip photo.jpg -o clean/ --record ~/case-114/records \
         --record-key ~/keys/lab.pem --case "CASE-2026-114" --operator "A. Examiner"
imgstrip --verify-record ~/case-114/records/*.json --record-pubkey ~/keys/lab.pem.pub
```

| Verification result | Exit |
| --- | --- |
| Signed with the key you trust | 0 |
| Signature intact but key not checked, unsigned, invalid, or files do not match | 3 |
| Unreadable | 1 |

> **A record is sensitive.** It names the original and holds its SHA-256. Keep it with the evidence and never publish it with the image.

A record is not a chain of custody, and its time comes from the computer's clock. imgstrip refuses to write it into the folder that receives cleaned files. Full detail: [reference](https://github.com/lloydsato/imgstrip/blob/main/docs/REFERENCE.md#processing-record-optional).

# Security and limits

imgstrip refuses to write a file it cannot verify. That is a strong guarantee about metadata and file structure, and no guarantee about what the picture itself shows or hides.

## What it does not remove

- **Visible content:** faces, signs, reflections, landmarks.
- **Sensor fingerprint:** stays without `--scrub-prnu`, and its removal cannot be proven.
- **Robust watermarks** such as SynthID, which live in the image content.
- **Pixel or coefficient steganography** without the matching scrubber.
- **File names**, unless you use `--random-name`.
- **Old copies:** `-i` is not a secure erase.

## Limits of the checks

- `--check` reads the file's structure. It does not look inside compressed picture data, so it is a leak detector, not proof of cleanliness.
- The lossy pixel check can miss a small change spread evenly over the picture, and is looser at low quality.
- Without full sandbox confinement, an exploited decoder could read or delete your files and use the network.
- The AArch64 system-call filter has not been tested on an Arm computer.

## Running on untrusted files

- Use Linux 5.13 or later and add `--require-sandbox`.
- Narrow the decoders with `--accept jpeg,png`.
- On a shared computer, start the web app with `--no-browser`.
- Stay on the latest release; only it gets fixes.

## Reporting a security flaw

Report privately through [GitHub's advisory form](https://github.com/lloydsato/imgstrip/security/advisories/new), not a public issue. In scope:

- A cleaned file that still carries metadata or hidden data with every check passing
- A way out of the decoder sandbox, or an uncontained crash or hang
- A way into the local web app from another page or user
- A Content Credential that reveals more about the source than documented

Include the imgstrip, Python and Pillow versions, the command, and the smallest file that shows the problem. See [SECURITY.md](https://github.com/lloydsato/imgstrip/blob/main/SECURITY.md).

## Recent security history

| Release | What was reported |
| --- | --- |
| 2.1.1 | Fixes for seventeen audit findings in 2.1.0, three of medium severity; none let hidden data reach a cleaned file or escape the sandbox ([changelog](https://github.com/lloydsato/imgstrip/blob/main/CHANGELOG.md)) |
| 2.0.6 | Fixes for twelve smaller issues found in a security test of 2.0.5 |

# Development

Install in editable mode with the test extra, then run `pytest`. The web app is plain HTML, CSS and JavaScript with no build step.

```console
git clone https://github.com/lloydsato/imgstrip.git
cd imgstrip
pip install -e '.[test]'
pytest
ruff check .            # pip install ruff
```

exiftool, ImageMagick and FFmpeg are needed for the independent comparisons; without them those tests are skipped.

## Repository layout

| Path | Contents |
| --- | --- |
| `src/imgstrip/` | The package |
| `src/imgstrip/web/` | Local server and static front end |
| `tests/` | pytest suite, reference steganography tools, regression files |
| `fuzz/` | Atheris targets and regression inputs |
| `scripts/` | Benchmarks, calibration, measurements, README rendering |
| `docs/` | Reference, DCT workflow, README template, images |
| `PRODUCT.md`, `DESIGN.md` | Product principles and web design system |

## Testing

| Layer | What it shows |
| --- | --- |
| `imgstrip --self-test` | 21 loaded fixtures, every mode and output format; no planted marker survives |
| pytest (about 2,000 tests, per the reference) | Codecs, command-line safety, web security, scrubbers, credentials, records |
| Differential tests | Files from other encoders still show the same picture |
| Byte-flip coverage audit | Every byte is checked or on a reasoned allow-list |
| Fuzzing | Eight Atheris targets: `inspect`, `jpeg_rebuild`, `dct_round_trip`, `icc_sanitise`, `jumbf_store`, `sandbox_answer`, `decode`, `strip` |

## Continuous integration

| Workflow | Runs | Does |
| --- | --- | --- |
| `ci.yml` | Pushes and pull requests | Ruff, tests on Python 3.11 to 3.14, self-test, minimum dependency versions; README check on pull requests |
| `fuzz.yml` | Pushes, pull requests, nightly | One minute per target, or half an hour nightly |
| `audit.yml` | Weekly | `pip-audit` of installed dependencies |
| `readme.yml` | Changes on `main` to version or template | Regenerates and commits `README.md` |
| `publish.yml` | A published GitHub release | Tests, builds and publishes to PyPI |

## Releasing

1. Set `__version__` in `src/imgstrip/__init__.py`, the one place the package version is defined.
2. Update `CHANGELOG.md`, and the version in `CITATION.cff`.
3. Publish a GitHub release tagged `vX.Y.Z`. The workflow fails if the tag does not match the version.

## Editing documentation

Edit `docs/README.template.md`, never `README.md`, then run `python scripts/render_readme.py`.

## Design principles

- Fail closed: no unverified output.
- Never modify originals in the web app.
- Show what a file holds before removing it.
- State limits as plainly as features.
