# Verified Image Generation Prompts

English · [日本語](README.ja.md)

A catalog of AI image generation prompts that have **actually been generated and checked**. Each entry pairs the full prompt with the resulting image.

- How they are verified: generate with the prompt → check the image by eye → record which instructions worked and any tips
- License: CC BY 4.0 (free to share and adapt with credit)

The video version of this catalog: [muse-video-prompts-verified](https://github.com/Hatch11-code/muse-video-prompts-verified)

## Prompts

| No. | Style | Generated |
|---|---|---|
| 001 | Retro PC archive design | 2026-12-07 |

---

## 001: Retro PC archive design

![Result](mugi-archive-sample.jpg)

A prompt built from a written spec of the design of the website [kiyunamura.pages.dev](https://kiyunamura.pages.dev).

Core of the design: pale light-blue (#F4F9FC) dot-grid background / dark navy text / blue-only accents / a huge pixel-font title (filled + outlined letters) / "SEC. number + English heading + small Japanese" / meta labels in the form "FILE: / UPDATED: / STATUS:" / cards with sharp corners, 1px borders and a bottom-right offset shadow.

Good for: posters, thumbnails, eye-catch images.

Full prompt (English):

```text
A flat graphic-design poster styled like a retro PC operating-system file archive index page, following this exact design language: background is a very pale light blue (#F4F9FC) covered with a subtle dot grid pattern; all text and lines in dark navy (#1E2A33 to #3A4A58); accents only in shades of blue (#66A3C8), no other colors, no gradients. At the top, a huge pixel-font (dot-matrix style) title reading "ARCHIVE" where some letters are solid filled navy and others are outline-only. Below it, a section header in the format "SEC.01" followed by large uppercase English text "DAILY RECORD INDEX". Monospace-style uppercase meta labels like "FILE: index.html", "UPDATED: 2026-12-07", "STATUS: PUBLIC". The lower half shows three rectangular archive cards with sharp corners (no rounded corners), thin 1px navy borders, white fill, and a hard offset shadow shifted to the bottom-right in blue-gray; each card contains a small pixel-art illustration (a bicycle, an open book, a laboratory microscope) drawn in navy and blue only, plus a short label and an underlined link-style text. Emphasis is done with underlines and bold text, never with color changes. Overall mood: quiet, minimal, internet-native digital folklore archive aesthetic, clean grid layout, lots of whitespace, flat 2D, no photorealism, no 3D.
```

Tips:

- Swap the title text (the "ARCHIVE" part) and the card contents (illustrations and labels) to get the same look with a different subject
- Keep it to three colors at most. More colors break the quiet feel of this style
- Saying explicitly that emphasis comes from underlines and bold, not color, makes the result more faithful

---

Verified and edited by symptom ([@Hatch11-code](https://github.com/Hatch11-code))
