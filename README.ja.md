# 画像生成プロンプト 検証済みカタログ

[English](README.md) · 日本語

AI画像生成のプロンプトのうち、**実際に生成して結果を確認したものだけ**を集めたカタログです。プロンプト全文と生成結果の画像をセットで載せています。

- 検証方法：プロンプトで生成 → 出てきた画像を目で確認 → 効いた指定とコツを記録
- ライセンス：CC BY 4.0（クレジットを入れれば転載・改変OK）

動画版のカタログはこちら： [muse-video-prompts-verified](https://github.com/Hatch11-code/muse-video-prompts-verified/blob/main/README.ja.md)

## 収録プロンプト

| No. | スタイル | 生成日 |
|---|---|---|
| 001 | レトロPCアーカイブ風デザイン | 2026-12-07 |

---

## 001：レトロPCアーカイブ風デザイン

![生成結果](mugi-archive-sample.jpg)

Webサイト [kiyunamura.pages.dev](https://kiyunamura.pages.dev) のデザインを言語化した仕様をもとに作ったプロンプトです。

デザインの核：淡い水色（#F4F9FC）のドットグリッド背景／濃紺の文字／アクセントは青系のみ／ピクセルフォントの特大タイトル（塗り＋アウトライン）／「SEC.番号＋英字見出し＋小さな日本語」／「FILE: / UPDATED: / STATUS:」形式のメタ情報／角丸なし・1px罫線・右下オフセットシャドウのカード。

用途の例：ポスター、サムネイル、アイキャッチ。

プロンプト全文（英語）：

```text
A flat graphic-design poster styled like a retro PC operating-system file archive index page, following this exact design language: background is a very pale light blue (#F4F9FC) covered with a subtle dot grid pattern; all text and lines in dark navy (#1E2A33 to #3A4A58); accents only in shades of blue (#66A3C8), no other colors, no gradients. At the top, a huge pixel-font (dot-matrix style) title reading "ARCHIVE" where some letters are solid filled navy and others are outline-only. Below it, a section header in the format "SEC.01" followed by large uppercase English text "DAILY RECORD INDEX". Monospace-style uppercase meta labels like "FILE: index.html", "UPDATED: 2026-12-07", "STATUS: PUBLIC". The lower half shows three rectangular archive cards with sharp corners (no rounded corners), thin 1px navy borders, white fill, and a hard offset shadow shifted to the bottom-right in blue-gray; each card contains a small pixel-art illustration (a bicycle, an open book, a laboratory microscope) drawn in navy and blue only, plus a short label and an underlined link-style text. Emphasis is done with underlines and bold text, never with color changes. Overall mood: quiet, minimal, internet-native digital folklore archive aesthetic, clean grid layout, lots of whitespace, flat 2D, no photorealism, no 3D.
```

使い方のメモ：

- タイトル文字（"ARCHIVE" の部分）とカードの中身（イラストとラベル）を差し替えれば、別の題材でも同じ画風になります
- 色は3色までに絞るのがコツです。色を増やすとこの画風の静けさが崩れます
- 強調は色ではなく下線と太字で、と明記すると再現度が上がります

---

検証と編集：symptom（[@Hatch11-code](https://github.com/Hatch11-code)）
