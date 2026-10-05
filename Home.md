# Frameproof

**Screen recording → verified markdown**

Most converters throw the video track away. This one reads the screen, merges it with the speech on one timeline, and then proves the numbers.

| What he says — 00:52:40 | What is on the screen |
|---|---|
| *"I have made this stop loss a little bit wide."* | Entry **88.55**<br>Stop 86.25 → 86.35 → **86.45** |

He never says a number. A transcript of this lecture does not lose detail — it loses the lesson. That single observation is why the tool exists, and why every figure it prints is checked against the pixels it came from.

| 19 / 19 | 34,097 → 13,538 | 8,492 | 79 | 222,152 |
|---|---|---|---|---|
| lectures delivered | frames sampled → kept | grid cells re-read by OCR | errors found & fixed | lines of Python |

**Repository:** [github.com/nitishiot/FrameProof](https://github.com/nitishiot/FrameProof) · MIT licence

---

## What it is

Off-the-shelf converters (MarkItDown, Whisper on its own) drop the video track. For a slide talk or a chart-heavy demo, that loses most of the content. Frameproof runs the audio and the visuals through separate pipelines and merges them on one timestamped timeline.

The repository ships a Claude Code skill, `video-to-markdown`, with three scripts: frame extraction and dedupe, frame description, and the merge.

## How it works

```mermaid
flowchart TD
    A["recording.mp4"] --> B["Audio: ffmpeg, 16 kHz mono"]
    A --> C["Video: sample frames every N seconds"]
    B --> D["Whisper transcribes<br>timestamped transcript.vtt"]
    C --> E["Mask volatile regions<br>clock, ticker, taskbar"]
    E --> F["Perceptual dedupe<br>distinct screens only"]
    F --> G["Vision model extracts<br>tables, not prose"]
    D --> H["Merge on one timeline"]
    G --> H
    H --> I["notes-raw.md"]
    I --> J["Synthesis pass"]
    J --> K["notes.md"]
    K --> L["Verify: V0 to V6<br>arithmetic, geometry, OCR, blind re-read"]
```

## How to install

Requires `ffmpeg`, Python 3 and an Anthropic API key. `tesseract` is optional and improves small text.

```bash
git clone https://github.com/nitishiot/FrameProof.git
pip install pillow openai-whisper
export ANTHROPIC_API_KEY=sk-ant-...

cd FrameProof/skills/video-to-markdown
whisper recording.mp4 --model medium --output_format vtt --output_dir work/
python scripts/extract_frames.py  recording.mp4 --out work/ --interval 5
python scripts/describe_frames.py work/frames.json --ocr
python scripts/build_notes.py     work/frame_content.json work/recording.vtt --out notes-raw.md
```

`notes-raw.md` is the full interleaved record. `SKILL.md` covers the synthesis pass, tuning the dedupe threshold for screen recordings, and a preflight check for blocked model-weight hosts. To use it as a Claude Code skill, copy `skills/video-to-markdown/` into `~/.claude/skills/` or a project's `.claude/skills/`.

> The repository holds the generic skill only. The verification stack (`_vtm_work/`) and the per-recording instruments live in the Trading Videos project and are not published in this repository.

---

## 01 · The problem: why a transcript is not the deliverable

The source material is nineteen screen-recorded trading lectures — a live terminal, shared for two to three hours at a time, narrated in Hindi with English trading vocabulary mixed in. The deliverable is one self-contained markdown file per lecture that captures **both** what the instructor says and what was on his screen, with no image links and no references back to the video.

That second half is not a nicety. Entry prices, stop levels, dialog settings and replicated level values appear only on screen. And where speech and screen disagree, both matter: the instructor says a stock is "down 6–7 %" while the terminal prints `−11.58 %`. Frameproof keeps both and names which one is authoritative, rather than silently preferring either.

**Dedupe example.** One lecture at 5-second sampling: 1,698 frames, of which 606 survive masked perceptual dedupe.

Dedupe is harder than it looks. A naive perceptual hash keys on the terminal's own clock and re-keeps every frame; masking the clock, the index ticker and the taskbar *before* hashing is what makes the reduction real. The remaining 606 are genuinely distinct — the screen changes about every fourteen seconds because the instructor draws zones live.

---

## 02 · Pipeline: eight stages, in order

These are numbered because they are a real sequence — each stage consumes the previous one's output, and the whole thing is resumable at every step.

1. **Sample** — Fixed-rate frame grid, with denser re-sampling where content moves fast. Chosen over scene detection, which misses slow slide builds and over-fires on cursor movement.
2. **Mask** — Black out the volatile regions — clock, ticker, taskbar — before hashing, so dedupe cannot key on a running clock.
3. **Dedupe** — Masked 256-bit dHash with a tuned threshold. The threshold curve is checked, not assumed.
4. **Classify** — Identify which application is on screen per frame, from measured pixel discriminators. One recording held four surfaces: charts, a PDF reader, a paint program and a windowed watchlist.
5. **Thin** — Keep the last frame of each contiguous run — the settled state. The instructor narrates while drawing, so mid-drawing frames are noise.
6. **Extract** — Read each screen as **tables**, not prose. A chart comes back as its levels; a dialog comes back as its fields. A frame carrying nothing returns nothing.
7. **Merge** — Interleave with the timestamped transcript on one timeline, timestamps as inline anchors, speech rendered as readable prose.
8. **Verify** — Seven layers, most of them model-free. This is the part below.

---

## 03 · Verification: the part nothing else has

Any tool can produce a confident-looking document. The question is whether its numbers are real. Frameproof answers that with a stack of independent checks, deliberately built on *different mechanisms* — arithmetic, geometry, OCR — rather than a second opinion from the same model that wrote the document.

| Layer | Mechanism | Model? | Lectures run | Across the corpus |
|---|---|---|---|---|
| **V0** | Merge integrity — every figure traceable to a source, every quote word-contained in a transcript window, every trade row satisfying RR = reward ÷ risk | no | 19 / 19 | 9,057 figures · 2,826 quotes · all pass |
| **V1** | Timestamp attribution — every cited time checked against what was actually on screen then | no | 19 / 19 | 10,442 citations · all pass · 1 error fixed |
| **V2** | **Geometric back-projection** — claimed prices fitted against the horizontal lines actually drawn in the pixels | no | 8 / 19 | 8,243 figures placed on a drawn line · 2 errors fixed |
| **V3** | OCR census — an independent mechanical re-read of every watchlist cell, with every disagreement adjudicated | OCR | 8 / 19 | 8,492 cells · 21 errors fixed, 14 of them figures |
| **V4** | Blind model re-read of what mechanism cannot reach — label-to-value attachment, dialog fields, diagram structure. Gated on a calibration set and run by two readers, at least one a *different* model from the one that wrote the extraction | yes, gated | 7 / 19 | 52 errors fixed |
| **V5** | Translation fidelity — every quoted passage re-checked against a second, independent decode of the same audio | partly | 1 / 19 | 103 / 115 windows matched · 2 errors fixed |
| **V6** | Human ground truth — adversarially chosen timestamps eyeballed in the player | no | 1 / 19 | 1 error fixed — the one nothing mechanical caught |

### The idea worth stealing

**V2 verifies a number read off a chart by checking it against the pixel position of the line it labels.** Every price claim is a horizontal line at a known value, and the price axis is linear — so fitting claimed prices against detected line positions should be near-perfect if the readings are right. A misread digit becomes an outlier whose residual converts straight back into rupees.

On the proof-of-concept frame, five claimed values fitted with an RMS of `0.025` rupees. Transposing one digit by hand raised the error ninefold and the check flagged it. It never reads the axis labels, so the axis stays an independent witness.

### What the checks found

Not a formality. **79 real errors so far**, every one corrected in the delivered documents, and each counted from the verification record that found it. They fall into three failure modes, and **only the first is reachable by any machine check**. That is the whole argument for layers V4 to V6.

| Layer | Errors fixed | What they were |
|---|---|---|
| V1 | 1 | A section dated five seconds early, on a frame that was still the meeting splash screen |
| V2 | 2 | A target endorsed by a mid-drag ratio; an extract listing levels that sat off the visible price axis in the frame it cited |
| V3 | 21 | 14 misread grid cells; 7 citation and coverage errors, among them a table attached to the wrong screen and a census missing eleven rows it claimed to hold |
| V4 | 52 | Ticked boxes that were unticked, menus miscounted, a whole dialog missing, cursor previews read as drawings |
| V5 | 2 | Two quotations that drifted during the merge |
| V6 | 1 | A mouse-drag transient written up as a real stop placement |

**Two-thirds of the errors came from V4, and few of them are digits.** The mechanical layers are very good at numbers, and the extraction turned out to be good at numbers too. What it gets wrong is *state*: whether a box is ticked, how many items a menu has, whether a mark on the chart is a line someone drew or a cursor guide that follows the mouse. No arithmetic or geometry check can see any of that, which is why the blind re-read is gated and run by a second model.

#### Mode 1 — misread digits

| Found by | Claim | Was | Is |
|---|---|---|---|
| V3 | BALKRISIND high | 1829.90 | 1829.50 |
| V3 | BPCL last update | 15:58:38 | 15:59:38 |
| V3 | DIXON last update | 15:59:55 | 15:59:59 |
| V4 | SRTRANSFIN target | 1283.45 | 1283.40 |

The first three are single-digit 5/9 confusions — precisely the failure mode of reading an 11-pixel interface font by eye, and precisely what a mechanical census is for. **The fourth is the instructive one:** arithmetic and geometry both *tolerated* it, because the ratio rounds identically either way and 0.05 rupees at 1,283 is far inside the pixel tolerance. **A check that cannot resolve a difference cannot catch it.**

Later recordings added a cheaper witness than OCR: the grid's own identities. Every price must be a multiple of the 0.05 tick, and a scrip must read identically on two recordings that show the same end-of-day snapshot. These cost about a second to run, need no reader at all, and on two recordings in a row they found the day's worst figure errors before a single pixel was OCR-ed. One was a `Last Upd` time copied from a row nine lines above.

#### Mode 2 — quote assembly

Two quotations drifted during the merge, and neither is a number: one lost a word, and one spliced in a fragment from 28 seconds later across an ellipsis — **inverting its meaning**. Both were caught by re-decoding the same audio a second time and comparing windows. The rule that came out of it: never stitch across an ellipsis without re-reading both sides of the gap.

#### Mode 3 — framing, and nothing mechanical reaches it

A frame showed two stop labels at once and was written up as three successive stop placements. The frames either side each show one: it was a **mouse-drag transient**, and the placement that actually settled was missing from every file in the project. **Every figure had been read correctly and the arithmetic was self-consistent — the inference was wrong.** Geometry fits lines that really were drawn, so it passes; the arithmetic closes, so it passes; the document is still wrong.

This mode has since recurred on four further recordings, and a later geometry run found a live instance in a delivered file — a target the platform's own ratio endorsed for exactly as long as the drag lasted. The blind re-reads then found it in new shapes. On one recording, **nine values written up as lines that were dragged and never named** turned out to be the chart's tooltip cursor guide, which follows the mouse; only one of the nine was a real drag. On another, a floating fourth "stamp" was the stamp tool's cursor preview. It is the most durable finding the project has, and the reason a human check stays in the stack.

| Found by | Claim | Was | Is |
|---|---|---|---|
| V2 | Hand-drawn level, estimated off the axis | ≈104.5 | 105.25 |
| V2 | HINDUNILVR target, endorsed by a mid-drag ratio | 2249.55 | 2253.85 |

> **What the checks do not prove.** V0–V1 validate the *merge*, not the *extraction*: if a value was misread from the pixels, every downstream file agrees with it and the merge check still passes. That is the gap V2–V6 exist to close, and it is stated in the output rather than papered over.

---

## 04 · Comparison: against the alternatives

The obvious candidates are document converters. They are good at what they do, and what they do is not this — hand either an `.mp4` screen recording and you get, at best, a transcript.

| Capability | Frameproof | MarkItDown | Docling |
|---|---|---|---|
| Video frame sampling | ✅ yes | — | — |
| Region masking before hashing | ✅ yes | — | — |
| Perceptual dedupe | ✅ yes | — | — |
| On-screen app classification | ✅ yes | — | — |
| Thinning to settled states | ✅ yes | — | — |
| Screens read as tables | ✅ yes | ⚠️ images only | ✅ strong on documents |
| OCR | ✅ tuned for 11 px UI text | ⚠️ basic | ✅ multiple backends |
| Audio transcription | ✅ Whisper large-v3 | ⚠️ weaker | ⚠️ partial |
| Timeline merge, speech × screen | ✅ yes | — | — |
| Accuracy verification stack | ✅ V0–V6 | — | — |

> **How far to trust this table.** The MarkItDown and Docling columns are assessed from knowledge of what those projects do, not from reading their source. The architectural claim — both are document converters with no video pipeline — is solid and is what the comparison rests on. The finer-grained cells are the part to re-verify before acting on them.

### How to evaluate a new candidate

Searching "video to markdown" returns document converters, which is how you arrive at these two. The productive framing is *screen recording → structured knowledge*. When something promising turns up, score it in this order:

- **Frame sampling and dedupe first.** A tool with neither is a document converter and cannot do this job, however good its table extraction is. This is the fast reject.
- **Then OCR and table structure.** This is where Docling-class tools are genuinely strong, and where a component might be borrowed rather than a framework adopted.
- **Then verification.** Anything scoring here deserves real attention; most projects score zero.
- **Then extraction versus description.** A tool that captions a frame — "a person is speaking beside a chart" — is solving a different problem from one that returns the chart as a table. This difference never shows up in a feature list, so it has to be tested on a real chart-heavy recording.
- **Ignore transcription.** Whisper is Whisper. Nobody wins on that row.

**What would change the verdict:** a tool that samples video frames, dedupes them, and extracts on-screen structure against a timeline. A better document converter is not it, however good it is at documents.

---

## 05 · Using it: how to run it

Two pieces ship together. The **skill** is the generic pipeline and works on any recording; the **harness** is the corpus-specific tuning and the verification stack.

### Requirements

- `ffmpeg` for audio and frame extraction.
- Python with `numpy` and `Pillow`. No OpenCV, no local GPU.
- `tesseract` — optional, but it is what makes the OCR census possible.
- A free Colab T4 for transcription. On a 15 W laptop CPU, Whisper `medium` takes 1.5–2.5 hours per video; a T4 does `large-v3` in 10–15 minutes.

### 1 · Audio

```bash
# 16 kHz mono MP3 — about 400 MB of video becomes 32 MB of audio
python extract_audio.py
```

### 2 · Transcribe

Run the notebook on a T4. Two settings carry the result: `MODEL = 'large-v3'`, because smaller models visibly garble non-English speech, and `TASK = 'translate'` to emit English from Hindi audio. **The task choice is one-way** — original phrasing is not recoverable from a translated transcript, so decide before the run, not after.

### 3 · Frames

```bash
# --profile auto picks the mask per recording. Getting this wrong fails
# silently: dedupe still runs, it just stops distinguishing screens.
python extract_frames_masked.py --profile auto --keep-raw
```

### 4 · Extract, then merge

Read the surviving frames in batches and write each batch's extraction to disk as you go, so a long run cannot lose work. Then interleave with the transcript and write the final document: headings that follow the actual topic structure rather than the clock, speech as readable prose, and **every extracted table kept intact** — never paraphrased into a sentence.

### 5 · Verify

```bash
# the regression gate — seconds to run, exit 0 on pass
python _vtm_work/validate_day.py "output/Day NN/<file>.md"

# the independent census layers
python _vtm_work/v1_timestamps.py   # timestamp attribution
python _vtm_work/v2_geometry.py     # price-line back-projection
python _vtm_work/v3_merge.py        # OCR census
python _vtm_work/v3_adjudicate.py   # settle the disputes
```

<details>
<summary><strong>Settings that are wrong by default</strong></summary>

Each of these cost a session to discover. They are recorded so they are not rediscovered.

- **Mask profile is per-recording, not per-project.** The strip that is a noise band on a windowed grid is the chart *title* on a maximised chart — scrip, exchange and interval, the most informative label on screen.
- **Do not raise the dedupe threshold to reduce frame count.** Check the curve first. If it is flat, the frames are genuinely distinct and raising it deletes real content.
- **Read lossless frames for OCR.** JPEG ringing around 11-pixel glyphs costs several percent of accuracy; re-extracting a frame as PNG takes a second.
- **Mask on distance from the cell's own background**, not absolute darkness — tinted columns print white text and untinted ones print black, so any fixed threshold reads one and blanks the other.
- **Do not binarise before upscaling.** Small text lives in its antialiasing. Upscaling the grayscale map instead took cell accuracy from about 50 % to 95 %.
- **Resume must key on the completion marker**, not the output file — the output is created the moment work starts, so keying on it permanently skips any interrupted item.

</details>

<details>
<summary><strong>Dead ends, so nobody retries them</strong></summary>

- **Voting across frames of a static screen buys nothing.** Worth trying — the mouse drags a tooltip across the grid — but OCR is deterministic on identical pixels, so three frames give three identical errors.
- **A glyph-template reader was attempted and abandoned.** The font is one fixed bitmap, so digits could in principle be decoded exactly; but digits touch constantly, so self-labelling never fills the template bank. The missing piece is a segmenter for merged runs, not a better filter.
- **Lightweight offline speech recognition is not a substitute** for Whisper on this audio. Measured output was unusable.

</details>

---

## 06 · Status: where it stands

**All nineteen lectures are delivered.** Every one passes the merge check and the timestamp check. Eight have been through the geometry and OCR censuses, seven through the blind re-read, and one, the reference recording, through all seven layers. Verification of the rest is under way and follows the same recipe.

| Component | Scope | Size | State |
|---|---|---|---|
| **video-to-markdown** skill | generic — any screen recording | 736 lines · 3 scripts | reusable |
| Shared pipeline | extraction, merge, verification | 4,578 lines · 40 scripts | working |
| Per-recording instruments | title composites, diffs, colour censuses, caption sweeps, claim builders | 217,574 lines · 3,002 scripts | measured, not assumed |
| Verification stack | V0–V6 | 7 layers | all 7 pass on the reference day |
| Corpus | 19 lectures | 19 delivered | verification under way |

The second row is the surprising one, and it is the honest shape of this work: **the per-recording instruments outweigh the shared pipeline nearly fifty to one**, up from nine to one at the thirteenth lecture. The late recordings were the most heavily hand-drawn, and a hand-drawn recording earns its own small instrument for nearly every question asked of it: two of them account for 1,503 scripts between them, averaging about seventy-five lines each. Almost none of them decide anything — they are cheap, model-free passes that establish what is on screen *before* a frame is read, so that a reading pass is never the thing that discovers a wrong assumption. One of them, a title-bar composite run over each batch, caught **125 frames out of 720** in a single recording that the surface classifier had labelled as charts and which were in fact a spreadsheet and a browser.

Every delivered file carries its own machine-readable accuracy statement beside it, which reports each layer as passed, partial or *not run* — never omitting one, so that a partial record cannot be mistaken for a verified document. What remains is the geometry, OCR and blind re-read layers on eleven or twelve recordings, which need the frames and run locally; a second transcription of eighteen recordings, which runs unattended on a free GPU; and the human spot-check last, deliberately left to a person, because a bilingual reader comparing two columns beats any automated semantic check.

---

## How we used it on the Trading Videos project

The source was nineteen screen-recorded trading lectures: a live terminal, shared for two to three hours at a time, narrated in Hindi with English trading vocabulary. The deliverable was one self-contained markdown file per lecture.

- **Why a transcript was not enough.** In one lecture the instructor says *"I have made this stop loss a little bit wide"* and never speaks a number. The screen shows Entry 88.55 and the stop moving 86.25 → 86.35 → 86.45.
- **Transcription.** Whisper `large-v3` with `TASK = 'translate'` on a free Colab T4, 10 to 15 minutes per video.
- **Frames.** 34,097 sampled, 13,538 kept after masked dedupe. The mask profile was chosen per recording.
- **Verification.** Seven layers, V0 to V6. All 19 lectures pass the merge and timestamp checks; eight have been through the geometry and OCR censuses (8,492 grid cells re-read), seven through the blind re-read, one through all seven.
- **Result.** 79 real errors found and fixed. Most were not digits but state: a box read as ticked that was not, or a cursor guide read as a drawn line.
- **Status.** All 19 lectures delivered, verification of the rest under way (as of 5 October 2026).

---

*Frameproof · pipeline, skill and verification stack. Figures are taken from the project's own run records and counted from disk, not estimated. Last updated 5 October 2026, with all nineteen lectures delivered and verification under way.*


[Original styled page (frameproof.html)](https://github.com/user-attachments/files/33059537/frameproof.html)
