# Frameproof

**Screen recording → verified markdown**

Most converters throw the video track away. This one reads the screen, merges it with the speech on one timeline, and then checks the numbers.

In an illustrative case, the speaker says *"I have set this a little wider"* and never says a number, while the screen shows the value. (Invented example.) A transcript of that recording does not lose detail — it loses the substance. That single observation is why the tool exists, and why every figure it prints should be checked against the pixels it came from.

- **19 of 19 lectures**
- **34,097 frames sampled to 13,538 kept**
- **79 real errors found and fixed by seven independent verification layers**

**Repository:** [github.com/nitishiot/FrameProof](https://github.com/nitishiot/FrameProof) · MIT licence

---

## What it is

Off-the-shelf converters (MarkItDown, Whisper on its own) drop the video track. For a slide talk or a chart-heavy demo, that loses most of the content. Frameproof runs the audio and the visuals through separate pipelines and merges them on one timestamped timeline.

The repository ships a Claude Code skill, `video-to-markdown`, with three scripts: frame extraction and dedupe, frame description, and the merge.

## How it works

```mermaid
flowchart TD
    A["recording.mp4"] --> B["Audio: ffmpeg"]
    A --> C["Video: sample frames every N seconds"]
    B --> D["Whisper transcribes<br>timestamped transcript.vtt"]
    C --> E["Mask volatile regions<br>clock, status strip, taskbar"]
    E --> F["Perceptual dedupe<br>distinct screens only"]
    F --> G["Vision model extracts<br>tables, not prose"]
    D --> H["Merge on one timeline"]
    G --> H
    H --> I["notes-raw.md"]
    I --> J["Synthesis pass"]
    J --> K["notes.md"]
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

> The repository holds the generic skill only. The verification stack and the corpus-specific tuning are not published.

---

## 01 · The problem: why a transcript is not the deliverable

The input is a long screen recording: slides, documents, charts and live applications. The deliverable is one self-contained markdown file per recording that keeps **both** what is said and what is on screen, with no references back to the video.

That second half is not a nicety. Figures, settings, dialog fields and labelled values often appear only on screen. And where speech and screen disagree on a number, both matter: Frameproof keeps both and names which one is authoritative, rather than silently preferring either.

Dedupe is harder than it looks. A naive perceptual hash keys on the application's own clock and re-keeps every frame; masking the clock, status strips and the taskbar *before* hashing is what makes the reduction real. Across the delivered set: 34,097 frames sampled to 13,538 kept.

---

## 02 · Pipeline: eight stages, in order

These are numbered because they are a real sequence — each stage consumes the previous one's output. The public skill covers sampling, dedupe, extraction and the merge; `SKILL.md` gives a masking snippet. Classification, thinning and verification are not in the public skill.

1. **Sample** — Fixed-rate frame grid, with denser re-sampling where content moves fast. Chosen over scene detection, which misses slow slide builds and over-fires on cursor movement.
2. **Mask** — Black out the volatile regions — clock, status strip, taskbar — before hashing, so dedupe cannot key on a running clock.
3. **Dedupe** — Perceptual dHash with a tuned threshold. The threshold curve is checked, not assumed.
4. **Classify** — Identify which application is on screen per frame. One recording can switch between several surfaces, and each needs different handling.
5. **Thin** — Keep the last frame of each contiguous run — the settled state. The speaker talks while drawing or typing, so the in-between frames are noise.
6. **Extract** — Read each screen as **tables**, not prose. A chart comes back as its values; a dialog comes back as its fields. A frame carrying nothing returns nothing.
7. **Merge** — Interleave with the timestamped transcript on one timeline, timestamps as inline anchors, speech rendered as readable prose.
8. **Verify** — Staged checks of the output, most of them model-free.

---

## 03 · Verification: what the checks found

Any tool can produce a confident-looking document. The question is whether its numbers are real. The checks were deliberately built on *different mechanisms* rather than as a second opinion from the same model that wrote the document.

Across the delivered set: **79 real errors found and fixed by seven independent verification layers**. Most were not misread digits but misread *state*: whether a box is ticked, how many items a menu has, whether a mark on a chart is a line someone drew or a cursor guide that follows the mouse. No arithmetic check can see any of that, which is why a blind re-read by a second model, and a human spot-check, stay in the stack.

Two lessons generalise:

- **A check that cannot resolve a difference cannot catch it.** A small misread can sit inside the tolerance of every mechanical check and pass them all.
- **Every figure can be read correctly and the document still be wrong.** A frame caught mid-drag can show a transient state that never settled. The figures are right; the inference is wrong. Only a look at the frames either side catches it.

> **What the checks do not prove.** A check of the *merge* is not a check of the *extraction*: if a value was misread from the pixels, every downstream file agrees with it and the merge check still passes. That gap has to be closed by checks that go back to the pixels, and it should be stated in the output rather than papered over.

---

## 04 · Comparison: against the alternatives

The obvious candidates are document converters. They are good at what they do, and what they do is not this — hand either an `.mp4` screen recording and you get, at best, a transcript.

| Capability | Frameproof skill | MarkItDown | Docling |
|---|---|---|---|
| Video frame sampling | ✅ yes | — | — |
| Region masking before hashing | ⚠️ snippet in `SKILL.md` | — | — |
| Perceptual dedupe | ✅ yes | — | — |
| On-screen app classification | — not in the public skill | — | — |
| Thinning to settled states | — not in the public skill | — | — |
| Screens read as tables | ✅ yes | ⚠️ images only | ✅ strong on documents |
| OCR | ⚠️ optional tesseract hint | ⚠️ basic | ✅ multiple backends |
| Audio transcription | ✅ Whisper | ⚠️ weaker | ⚠️ partial |
| Timeline merge, speech × screen | ✅ yes | — | — |
| Accuracy verification stack | — not in the public skill | — | — |

> **How far to trust this table.** The MarkItDown and Docling columns are assessed from knowledge of what those projects do, not from reading their source. The architectural claim — both are document converters with no video pipeline — is solid and is what the comparison rests on. The finer-grained cells are the part to re-verify before acting on them.

### How to evaluate a new candidate

Searching "video to markdown" returns document converters, which is how you arrive at these two. The productive framing is *screen recording → structured knowledge*. When something promising turns up, score it in this order:

- **Frame sampling and dedupe first.** A tool with neither is a document converter and cannot do this job, however good its table extraction is. This is the fast reject.
- **Then OCR and table structure.** This is where Docling-class tools are genuinely strong, and where a component might be borrowed rather than a framework adopted.
- **Then verification.** Anything scoring here deserves real attention.
- **Then extraction versus description.** A tool that captions a frame — "a person is speaking beside a chart" — is solving a different problem from one that returns the chart as a table. This difference never shows up in a feature list, so it has to be tested on a real chart-heavy recording.
- **Ignore transcription.** Whisper is Whisper. Nobody wins on that row.

**What would change the verdict:** a tool that samples video frames, dedupes them, and extracts on-screen structure against a timeline. A better document converter is not it, however good it is at documents.

---

## 05 · Lessons from running it

<details>
<summary><strong>Settings that are wrong by default</strong></summary>

Each of these cost a session to discover. They are recorded so they are not rediscovered.

- **The mask is per recording, not per project.** The strip that is a noise band in one layout can be the most informative label on screen in another, such as a maximised chart's title.
- **Do not raise the dedupe threshold to reduce frame count.** Check the curve first. If it is flat, the frames are genuinely distinct and raising it deletes real content.
- **Read lossless frames for OCR.** JPEG ringing around small glyphs costs accuracy; re-extracting a frame as PNG takes a second.
- **Mask on distance from the cell's own background**, not absolute darkness — tinted cells often print white text and untinted ones black, so any fixed threshold reads one and blanks the other.
- **Do not binarise before upscaling.** Small text lives in its antialiasing; upscale the greyscale image instead.
- **Resume must key on the completion marker**, not the output file — the output is created the moment work starts, so keying on it permanently skips any interrupted item.

</details>

<details>
<summary><strong>Dead ends, so nobody retries them</strong></summary>

- **Voting across frames of a static screen buys nothing.** OCR is deterministic on identical pixels, so three frames give three identical errors.
- **Lightweight offline speech recognition is not a substitute** for Whisper: on the recordings tested, its output was unusable.

</details>

---

*Frameproof · the `video-to-markdown` skill. Last updated 21 November 2026.*
