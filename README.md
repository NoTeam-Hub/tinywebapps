# Tiny Web Apps

**Free, private tools that run in your browser. No sign-up, no uploads, no price tag.**

Live at **https://tinywebapps.in**

Tiny Web Apps is one small website that hosts twelve tools, plus a hub page that links them together. Every tool does its work on the visitor's own device, so photos, recordings, videos and resumes are never sent to a server.

| Tool | Address | What it does |
|---|---|---|
| **Upright** | [/upright/](https://tinywebapps.in/upright/) | A vertical video editor for Reels, Shorts and TikTok. Timeline with trim, split, reorder, speed ramps, reverse and freeze frame; 22 looks, effects and .cube LUTs; draggable text, stickers, logos and video overlays with green screen; on-device auto captions; voiceover with music ducking; a built-in music library with an Auto reel that cuts on the beat; autosave and offline use; fast MP4 export. |
| **Clearcut** | [/clearcut/](https://tinywebapps.in/clearcut/) | Removes the background from a photo and exports a transparent PNG. A precision brush lets you refine the edges. |
| **Verbatim** | [/verbatim/](https://tinywebapps.in/verbatim/) | Turns speech into text. Add an audio or video file, or record with the microphone, and copy the transcript. |
| **Stillreel** | [/stillreel/](https://tinywebapps.in/stillreel/) | Builds a video from photos and words: text scenes, a 3D depth effect on photos, music, and export to MP4 or WebM. |
| **Tailorly** | [/tailorly/](https://tinywebapps.in/tailorly/) | Tailors a resume to a job post. Shows a match score, the missing keywords and stronger bullet points beside your text. |
| **Polish** | [/enhance/](https://tinywebapps.in/enhance/) | Drop a photo and it is enhanced automatically: light, colour, noise and detail are fixed with no prompts. Then pick one of 12 filters, compare before and after, and download as JPG or PNG. |
| **Unmark** | [/unmark/](https://tinywebapps.in/unmark/) | Brush or box over a watermark, logo, date stamp or object and it is filled in by the LaMa inpainting model (ONNX Runtime Web, 512 px windows around the marked area, half-precision weights in six parts). Runs on your device; PNG or JPG out. |
| **Redactly** | [/redactly/](https://tinywebapps.in/redactly/) | Finds phone numbers, emails, card and bank numbers, Aadhaar, PAN, SSN and custom words (text layer of a PDF, or Tesseract OCR on scans and photos), or lets you draw boxes and brush strokes. Export burns the black boxes into the pixels and rebuilds the PDF from flat images, so no text layer survives. pdf.js, Tesseract.js and jsPDF are bundled locally. |
| **RupeeKit** | [/rupeekit/](https://tinywebapps.in/rupeekit/) | Printable UPI QR cards (three templates, standard `upi://pay` links) and GST invoices with automatic CGST/SGST or IGST, rupees in words and a pay QR for the exact total. qrcode-generator, jsPDF and html2canvas are bundled locally; business profile is optional and stored only in localStorage. |
| **FrameDrop** | [/framedrop/](https://tinywebapps.in/framedrop/) | Screen and webcam recorder with framed backgrounds, a webcam bubble, click-to-zoom, trim and MP4/WebM download. Runs in the browser, nothing is uploaded. |
| **SliceGrid** | [/slicegrid/](https://tinywebapps.in/slicegrid/) | Splits one wide image into seamless carousel slides (4:5, 1:1, 3:4, 16:9) or a 3-column Instagram profile grid with the posting order shown. Pan, zoom, padding, PNG or JPG, a ZIP made without any library. Runs in the browser. |

## How each tool works

**Upright.** Frames are drawn on the GPU with WebGL 2 (looks, glow, glitch, VHS, LUTs, transitions, chroma key). Export uses WebCodecs and mp4-muxer (MIT, bundled as `upright/mp4-muxer.js`) to write MP4 with H.264 and AAC where the browser supports them, VP9/Opus otherwise, and falls back to real-time MediaRecorder. Auto captions run Whisper through ONNX Runtime Web using the model files already in `verbatim/` (Upright loads them from `../verbatim/`, so both folders must be deployed). Projects autosave to IndexedDB in the visitor's own browser. The 12 library tracks in `upright/music/` are original compositions with exact beat times from their tempo.

**Clearcut.** A segmentation model (IS-Net, from the DIS project) runs in the browser through WebAssembly. The model is about 47 MB. It loads when the page opens and the browser keeps it afterwards.

**Verbatim.** OpenAI's Whisper (Tiny or Base) runs in the browser through WebAssembly. Base is about 80 MB and Tiny about 45 MB. The model is downloaded once and then cached. Accuracy is best on clear speech in widely spoken languages, and weaker on noisy audio, names and less common languages.

**Stillreel.** A depth model (MiDaS, about 34 MB) gives photos a 3D camera move. If the model cannot load, the editor still works with a flat camera move. Exporting needs a browser with WebCodecs: Chrome, Edge, Safari 16.4 or newer, or Firefox 130 or newer on a computer.

**Tailorly.** Matching, scoring and rewriting use plain text analysis written for this site. There are no model files. Resumes can be pasted or dropped in as PDF, Word (.docx) or text; scanned PDFs (images of text) cannot be read. An optional "AI boost" lets a visitor add their own Anthropic API key, and the request then goes straight from their browser to Anthropic. It is off until a key is added. Tailorly checks wording and keywords only. It cannot judge how good someone's experience is, and every suggestion should be checked for accuracy before it is used.

**Polish.** Real-ESRGAN's small general model (`realesr-general-x4v3`, about 4.7 MB, converted to ONNX) rebuilds detail in small photos and removes noise, running in the browser through ONNX Runtime Web. Polish first measures each photo (brightness, colour cast, contrast, noise, sharpness) and then applies only the fixes it needs: automatic levels and exposure, colour-cast correction, smart saturation, noise reduction and sharpening. Small photos get the AI upscale (2 to 4 times larger); larger photos get the light, colour and sharpness fixes without upscaling. On a processor the AI step handles photos up to about 320,000 pixels; browsers with WebGPU (recent Chrome or Edge) use the graphics card, check it against a known answer first, and handle photos up to about 2.2 million pixels. The model chip at the top right shows the engine state, and "Details" opens a report with a file check. AI upscaling can invent plausible detail that was not in the original, so it should not be used for evidence or identification. An optional Better quality mode uses Real-ESRGAN x4plus (about 33 MB, fp16 weights) on browsers with WebGPU.

**Docsmith.** A PDF and image toolkit driven by a plain-language command bar (a fixed set of phrases, not an AI model). PDFs are edited with pdf-lib, rendered with PDF.js and zipped with fflate; all three are vendored in `docsmith/vendor/`.

## Privacy

- Files are processed on the visitor's device. The site has no server code and no database.
- There are no accounts, no tracking scripts and no ads.
- Polish processes photos entirely on the device, like the other tools.
- Upright edits and exports video entirely on the device; nothing is uploaded.
- The one exception is Tailorly's optional AI boost, which sends the text to Anthropic only when the visitor adds a key and presses an AI button.
- Each tool stores its cached model and settings in the visitor's own browser.

## About this repository

Everything here is plain static files. There is no build step.

```
index.html      the hub page
clearcut/       Clearcut
verbatim/       Verbatim
stillreel/      Stillreel
tailorly/       Tailorly
enhance/        Polish
unmark/         Unmark
redactly/       Redactly
rupeekit/       RupeeKit
framedrop/      FrameDrop
slicegrid/      SliceGrid
terms/ privacy/ disclaimer/ licenses/   Legal pages
docsmith/       Docsmith
upright/        Upright
CNAME           the custom domain (tinywebapps.in)
.nojekyll       tells GitHub Pages to publish the files as they are
```

The site is published with GitHub Pages from the `main` branch. Keep `CNAME` and `.nojekyll`. To update the site, change the files, commit, and push. The new version is live within a couple of minutes.

Some files are named with a short fingerprint (for example `model/m01-207643fe3d5d.dat`). Each page asks for exactly those files and checks them, so an old and a new upload are never mixed up. Please don't rename files inside the `model/`, `vendor/`, `music/` or `media/` folders.

### Running it on your own computer

The pages load their files with `fetch`, so they must be served over HTTP. Opening `index.html` by double-click will not work for most tools.

```
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser.

## Credits and licences

The tools use these open-source parts. The full licence texts are in each tool's page footer, under "Open-source licences".

- IS-Net (DIS), Apache License 2.0
- Real-ESRGAN (realesr-general-x4v3 and x4plus), BSD 3-Clause
- pdf-lib (MIT), PDF.js (Apache 2.0) and fflate (MIT) in Docsmith
- Whisper by OpenAI, MIT; ONNX versions from sherpa-onnx, Apache-2.0
- MiDaS depth model, MIT
- ONNX Runtime Web, MIT
- PDF.js, Apache-2.0, and fflate, MIT (Tailorly)
- Fraunces, Instrument Sans and JetBrains Mono typefaces, SIL Open Font License (Polish, Upright and Tailorly)

Images, recordings, videos and resumes that visitors process remain theirs, and no claim is made over them.

&copy; 2026 [tinywebapps.in](https://tinywebapps.in/). All rights reserved, except as the open-source licences above allow.
