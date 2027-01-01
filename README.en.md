<p align="right"><a href="README.md">한국어</a> · <b>English</b> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">中文</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a></p>

# 🔍 Upscaly: Lossless-Oriented Upscaler (무손실 지향 확대기) `v1.4.3`

An image upscaler that aims to be lossless. It runs as a single file (`upscaler.html`) and does all of its computation inside the browser.
There is nothing to install and nothing to upload. The weights used by learned restoration are inside this file too. Your images never leave your device.

Current version **v1.4.3** · what changed is in [12. Changelog](#12-changelog). Development sources, tests and research material are in the [Upscaly-dev](https://github.com/Velvitty/Upscaly-dev) repository.

**Contents**

1. [At a glance](#1-at-a-glance)
2. [Principles](#2-principles)
3. [How it works](#3-how-it-works)
4. [Algorithms and formulas](#4-algorithms-and-formulas)
5. [The physical world](#5-the-physical-world)
6. [System](#6-system)
7. [Issues and fixes](#7-issues-and-fixes)
8. [Optimization](#8-optimization)
9. [Validation](#9-validation)
10. [Strengths](#10-strengths)
11. [Limitations](#11-limitations)
12. [Changelog](#12-changelog)
13. [References](#13-references)

---

## 1. At a glance

### What is this tool?

When you enlarge a small image, it usually turns blurry, gets jagged staircases, or grows white rims around its edges. Upscaly enlarges different kinds of images — photos, illustrations, comics, documents, logos, pixel art — each in the way that suits it, reducing these flaws while preserving as much of the information the original image contained as possible.

"Aiming to be lossless" means the restoration is fitted so that shrinking the enlarged image back to its original size gives the original again. The enlargement does not invent picture content that was not in the original; it concentrates on laying out the information the original has in the most plausible way. Corrections layered on top, such as edge enhancement or staircase removal, are steps that refine this restoration to look better to the eye, so turning them on moves the result slightly away from the original information ([2.1](#21-upscaling-does-not-create-information)).

### Why it is good

- **Nothing to install.** Open one file in a browser and you are done. No internet connection needed.
- **Your images stay with you.** It uses no server and no external libraries. The weights learned for learned restoration and the WebAssembly kernel are inside the file too, and it connects to nothing while running. The only exception is the screen font, and if that cannot be fetched, the system font is used.
- **It tunes itself.** The 「Auto」(자동) button identifies the kind of image among 9 categories and sets the settings by measuring that image directly. For the kinds and scales (2 · 3 · 4 · 6 · 8×) confirmed by measurement, it picks learned restoration.
- **It holds up at large sizes.** The image is computed in tiles, and each row of tiles is compressed and appended, so even if the result is hundreds of millions of pixels, the whole uncompressed result is never held in memory. The compressed PNG file, however, accumulates in memory until saving finishes.
- **Band-free gradients.** When saving at 8 bits, fine dither is mixed in so that heavily enlarged skies and gradients do not show stair-like bands. You can also save as 16-bit PNG.
- **Phone photo colors kept intact.** Display P3 photos from iPhones and similar devices are read as P3 and saved as P3, so vivid reds and greens do not turn dull.
- **Texture revival (optional).** You can put fine grain back onto skin and fabric that became waxy-smooth from heavy enlargement. It is off by default.
- **Transparent images stay clean too.** Colors do not bleed at semi-transparent edges.
- **It upscales with what it has learned (learned restoration, 학습 복원).** A small convolutional network trained on pairs of downscaled images and their originals decides the new pixels. It is especially close to the original on images with clear shapes, such as text, lines, logos and comics. For JPEG files it uses separate weights that also learned the compression artifacts. On the 62 validation patches it gained +5.75 dB on 2× clean input and +2.53 dB on 4× JPEG input over 「Auto」 of the previous version (v1.3.1) ([9.11](#911-learned-restoration-real-image-benchmark)). It does not invent faces or letters that are not there. Where the answer cannot be known, it fills in the most plausible average.
- **It also revives images that were already enlarged (soft-source restoration, 무른 원본 되살리기).** An image that was enlarged once before, or a smeared one, stays blurry when enlarged as is. If the image is first shrunk to the size it actually holds and then enlarged again with learned restoration, it becomes crisp. At 2×, 「Auto」 measures the image and turns it on by itself.
- **Two goals: accuracy and perception.** The default 「Accuracy」(정확도) upscales as close to the original as possible. 「Perceptual」(체감) makes edges steeper and brings out buried contrast, so the result looks crisper to the eye. No white fringes (halos) appear.

### How to use

1. Open `upscaler.html` in a modern browser.
2. Press **Open image** (이미지 열기), drag an image onto the screen, or paste one. You can open up to 20 images at once, in JPEG, PNG, WebP or AVIF.
3. Choose the **scale** (배율). There is a width/height-based scale (1–12×) and a pixel-count (area) based scale; choosing 「Auto」 picks the largest scale (3–8×) this device can process to the end.
4. Press **「Auto: (recommended, suggested)」(자동: (권장, 추천))**. It measures the kind and condition of the image, fills in all the settings below, and writes a short note on what it based them on. For a kind and scale confirmed by measurement it settles on learned restoration and writes 「Final choice: learned restoration (…)」(최종 선택은 학습 복원(…)) at the end of the note. If looking crisp matters more than staying faithful to the original, choose 「Perceptual」 under **Goal** (목표). When learned restoration is picked under 「Perceptual」, the perceptual strength may be set to 0% or 50%. That is the strength picked most often in the panel ([9.15](#915-perceptual-panel)), and if you do not like it, you can raise it yourself.
5. Press **Run upscale** (확대 실행). With **Compare original** (원본 비교) on, the left half of the screen shows the original enlarged by the app with a cubic B-spline, and the right half shows the result. Drag to pan, use the wheel to zoom, and use the **Fit** (맞춤, F key), **1:1** and **Compare original** (C key) buttons.
6. **Save PNG** (PNG 저장) saves the current image, and **Save all** (모두 저장) saves all processed images at once.

### Choosing settings yourself

The panels on the left side of the screen (below it on narrow screens) are laid out in processing order.

| Panel | What it does |
|---|---|
| Scale (배율) | How many times to enlarge. 1× only cleans up without enlarging |
| Preset · Auto (프리셋 · 자동) | 34 presets or 「Auto」 |
| Goal (목표) | 「Accuracy」 (closest to the original, default) or 「Perceptual」 (raises edge steepness and local contrast to look crisper, strength 0–150%; 0% adds nothing). Presets and 「Auto」 do not change the goal. 「Auto」 sets the strength from the panel result only when it has picked learned restoration under 「Perceptual」 |
| Soft-source restoration (무른 원본 되살리기) | First shrinks an already enlarged or smeared image to the size it actually holds (⅔ · ½ · ⅓ · ¼), then restores it with learned restoration. Set per image, off by default. At 2×, 「Auto」 measures and turns it on |
| Reconstruction kernel (재구성 커널) | How to fill in new pixels (DCCI · learned restoration · pixel art · Lanczos · Catmull–Rom · Mitchell · nearest), staged upscaling, ringing suppression, source consistency. Choosing 「Learned restoration · small neural network (based on 2 · 3 · 4×)」(학습 복원 · 작은 신경망 (2·3·4배 기준)) shows 「Learned restoration model」(학습 복원 모델) below it (the one shipped in this version is 「General (all images)」(일반 (모든 그림))) and 「Direction averaging」(방향 평균) (1 · 4 · 8 directions, default 8 directions), and staged upscaling is not used with it |
| Noise · artifact cleanup (노이즈·잡티 정리) | Removes noise and JPEG artifacts before enlarging |
| Sharpness restoration (선명도 복원) | Undoes blur from shooting or scanning before enlarging |
| Staircase removal (계단 제거) | Averages only along the edge direction to remove staircases, contour redrawing, JPEG deblocking |
| Edge enhancement (윤곽 강조) | Unsharp mask with halo suppression |
| Texture revival (질감 되살리기) | Adds fine grain that was not in the original. Off by default, 20–30% recommended for photos and paintings |
| Color processing (색 처리) | White balance (a separate feature that presets and Auto do not touch), linear-light computation, 8-bit dithering, 16-bit saving |

Checkboxes and sliders work exactly as you set them. For example, 「Upscale in stages」(단계로 나눠 확대), when on, splits the upscale even if measurements say it is worse. Instead, the indicator next to it tells you the result measured on the current image. Right after an image is opened, the initial value of this checkbox is decided by measuring the image; if you change the checkbox or press 「Auto」 before that measurement finishes, the late-finishing measurement does not touch your choice.

### Good to know

- An image that has already been shrunk and re-saved many times has lost the detail it originally had, and that detail cannot be brought back. Upscaly only lays out the remaining information in the most plausible way; it does not invent faces or letters that are not there.
- For an image that was soft from the start (an image that was already enlarged once, a photo of a screen), try 「Soft-source restoration」. On a sharp image it loses detail when shrinking, so compare the result against the original.
- For logos and drawings that have a vector original (SVG, AI), using that original is always better.
- Enlarging 8× produces a result of hundreds of megapixels and takes a long time. The progress display shows the remaining time.
- 「Direction averaging」 for learned restoration is most accurate with 8 directions but takes 8 times as long. If it takes too long, lower it to 1 direction. Presets and 「Auto」 do not change this value, so you choose it yourself.
- In browsers that cannot use WebAssembly SIMD, learned restoration is computed on a slow path. It is only slower; the result is the same.
- The small **?** button at the far right of the top bar (or the <kbd>?</kbd> key) opens the help in a new tab. The tabs at its top switch between **Help** (도움말, plain language), **Manual** (설명서, every feature) and **Developer paper** (개발자 논고, the Korean original of this document). Keep the three files (`help.html`, `instruction.html`, `paper.html`) in the same folder as `upscaler.html`. The documents are in Korean.

---

## 2. Principles

### 2.1 Upscaling does not create information

A digital image is a set of samples taken from a continuous scene at regular intervals. Patterns finer than the sampling interval were never recorded in the first place. So the essence of upscaling is "how to fill in between the samples", and depending on how you fill them in, flaws such as blur, staircases and ringing appear.

Upscaly follows three principles when choosing how to fill them in. The first two are constraints of the restoration stage (interpolation → cell range → consistency) and hold when the corresponding checkboxes (「Block ringing · halos」(링잉·후광 차단), 「Source consistency correction」(원본 정합 보정)) are on.

1. **Create no new extremes.** A restored pixel lies between the darkest and brightest values of the original 2×2 cell it belongs to (cell range limit). Ringing and halos are extremes that did not exist in the original, so they do not arise at this stage.
2. **Shrinking back gives the original.** The restored image is fitted so that shrinking it back by area-averaging light gives the original (source consistency correction). This means it does not contradict the information in the original.
3. **Fill edges along their direction.** Mixing across an edge blurs it, and mixing along the axes creates staircases. The direction in which an edge runs is read, and filling happens only along that direction (DCCI).

The two constraints (1 · 2) are hard to satisfy at the same time. Satisfying one slightly breaks the other. So alternating projection, which satisfies them in turn, is used ([4.6](#46-alternating-projection)).

Unsharp masking, directional smoothing, contour redrawing and texture revival after restoration are steps that refine the result for the eye, and they do not re-enforce these two constraints. So a final result with them on may slightly exceed the original cell ranges, or differ slightly from the original when shrunk back. The on-screen "upscale consistency error" is measured on values before these corrections. Presets such as 「Minimal intervention · pure Lanczos」(최소 개입 · 순수 Lanczos) turn both constraints off.

When learned restoration is chosen as the kernel, the network's result takes the place of interpolation. The preset 「Learned restoration · small neural network」(학습 복원 · 작은 신경망) turns off cell range, consistency, sharpening and smoothing altogether, because applying them after the network moved the result further from the ground truth ([9.12](#912-learned-restoration-design-choices)). Even so, the result hardly departs from the information in the original. On the validation patches with clean input, the difference from the input when the result was shrunk back was 1.3 levels at 4× and 0.5 levels at 2×, while the results of 「Auto」 of the previous version (v1.3.1; "the previous 「Auto」" below) were 5.0 · 4.1 levels. This means that even without separate constraints, the learned estimate goes in the direction that does not contradict the original. The principle behind this estimate is described in [2.10](#210-a-learned-average-is-not-invented-detail).

### 2.2 Light mixes in linear light

The values stored for the screen (sRGB) are bent to match the human eye. Mixing the light of two pixels is correct in the actual amount of light (linear light), not in these bent values. Interpolating directly on the bent values makes the boundary between bright and dark areas clump darker. Upscaly computes in linear light by default, and converts back to sRGB only when saving. Turning off the 「Compute in linear light」(선형광에서 계산) checkbox computes directly in gamma space (not recommended).

Transparent images are computed with color multiplied by alpha (premultiplied). And in source preparation, in the intermediate stages of staged upscaling, and in the final tile computation alike, **alpha goes through exactly the same operations as color.** If color and alpha were filtered differently, dividing color by alpha later would distort the color of semi-transparent edges.

### 2.3 Blur and noise are handled before upscaling, at the original resolution

Camera lenses and scanners capture a scene slightly blurred, and sensors and compression add noise. These flaws arose at the original resolution, so it is right to undo them at the original resolution. Handling them after upscaling means the flaws have been enlarged too, which is harder and slower.

- **Blur** is inverted with Richardson–Lucy deconvolution. Most of the reason the upscaled image looks crisper than the original comes from here.
- **Noise** is removed based on a noise spectrum measured directly from the image. Components larger than the noise (edges, texture) are kept, and only components indistinguishable from noise are reduced.
- **JPEG artifacts** are removed by reading the file's quantization tables. Here the luminance DCT coefficients are brought back so that they do not leave the quantization intervals of the original file, so detail recorded in the file is not erased. This guarantee applies only to luminance in this projection step. The chroma components, and the deblocking, noise cleanup, deconvolution, upscaling and sharpening that follow, can move coefficients outside their intervals.

### 2.4 Lines are redrawn

In graphics where two colors split sharply (logos, line art, text), the original's staircase itself tends to be preserved as if it were the "correct answer". Upscaly finds such boundaries and redraws them at the upscaled resolution as contours one pixel wide. It takes the 50% isoline of the smooth interpolated values as the contour position and builds the profile according to that distance (signed-distance method). Directional smoothing straightens the shape of the contour and redrawing sharpens its profile, so using both together gives lines that are smooth without staircases and do not bleed.

### 2.5 Invented texture is grain, not texture

Upscaling cannot create patterns finer than the original pixel spacing. So in a heavily enlarged photo, skin texture, fabric threads and leaf veins disappear and it looks waxy-smooth. The **amount** of the lost texture can be estimated. This is because natural images hold similar energy each time the spatial frequency doubles (the power spectrum is roughly $`1/f^2`$). From the strength of texture measured in the original's fine band, one can estimate how much texture the missing octave would have had.

But the **position and shape** of the texture are not in the original. What Upscaly adds is noise matched to that amount, that is, fine grain like film grain. Since its positions do not match the ground truth, the more the energy is filled up to the ground truth, the larger the difference from the original (PSNR) becomes, and to the eye it starts to look more like noise than texture. That is why texture revival is an optional feature that 「Auto」 does not touch, and the guidance is to use it at low strength on smooth surfaces such as portraits, skin and fabric. Drawing a plausible texture shape as well would require a generative model. The network of learned restoration is not a generative model, so it does not paint in such texture ([2.10](#210-a-learned-average-is-not-invented-detail), [11. Limitations](#11-limitations)).

### 2.6 8-bit staircases are hidden with fine noise

Processing is done in floating point, but the commonly saved 8-bit PNG records brightness in only 256 levels. Enlarging a smooth sky 8× turns brightness that changed by one level every few pixels in the original into bands tens of pixels wide. Mixing in noise smaller than half a level just before rounding (dithering) scatters the band boundaries into fine grain that is invisible to the eye. The noise is a pattern determined only by screen coordinates, so it is the same for every tile, and it is applied equally to the three channels so gray stays gray. Values that already fall exactly on a level, such as flat solid areas, do not change.

### 2.7 Phone photo colors are wider than sRGB

Recent phone photos are often captured in the Display P3 gamut, which is wider than sRGB. Reading them into an ordinary (sRGB) canvas makes the browser squeeze the vivid reds and greens outside sRGB into sRGB, so the upscaled result looks duller than the original. Upscaly reads the color profile of the original file, reads it into a P3 canvas if the gamut is wide, and saves the result with a P3 profile attached. Display P3 uses the same transfer curve as sRGB, so linear-light computation stays the same; only the primaries differ.

### 2.8 Each image has a different answer

Settings that suit photos ruin line art, and settings that suit line art ruin photos. Source consistency is good for photos, but in line art where two colors split cleanly it restores the original's staircase as the correct answer. So 「Auto」 first identifies the kind of image (9-class classifier), starts from the preset suited to that kind, and adjusts details with values measured on that image. For large enlargements it uses values found by searching a space of 1.52 trillion settings ([9.4](#94-large-scale-restoration-search)).

With learned restoration, the sequence of 「Auto」 gained one more layer. After the 9-class classification has settled the preset, the measurements and the search values, it switches to learned restoration if the kind · scale · input is an adopted entry ([3.6](#36-auto), [4.27](#427-learned-restoration-adoption-by-auto-and-the-perceptual-setup)). The weights and the perceptual setup are chosen not by kind but by four weight groups (natural images · vector graphics · text and screens · comics). This is because where the fine 12-class and group classifier goes wrong is almost always inside the same group (in cross-validation on the real-image data, 67.6% by the 9 classes and 94.9% by group). The 9-class decision was left to the old classifier as is. The presets and search values are tuned to that decision, so replacing only the decision with the new classifier made the results worse ([9.14](#914-fine-class-and-group-classifier)).

### 2.9 Accuracy and perceived sharpness are different goals

The result closest to the original (the one with the highest PSNR) is not the one that looks sharpest. Upscaling blunts even the edges the source resolution can hold (edge slope 0.81× the ground truth) and weakens contrast at the scale of a few source pixels (0.94×). The eye reads both as sharpness. So there are two goals. 「Accuracy」 is the restoration as before; 「Perceptual」 brings these two back to the ground-truth level on top of it. It creates no new extrema, so no white fringes appear, and it does not draw in texture the source never had. In exchange, the numbers against the original drop slightly ([4.21](#421-perceived-sharpness), [9.10](#910-perceived-sharpness)).

Which of the two looks better to the eye cannot be settled by numbers alone. So it was checked with a perceptual panel. Nine judges (language models that look at images) screened out candidates with clear defects, 31 picked the best one, and 11 decided the winner for each patch ([9.15](#915-perceptual-panel)). On 4× clean input with learned restoration as the base, 「Accuracy」 as is and Perceptual 50% were picked more often than Perceptual 100% · 150% (by the vote counts of the 42 judges of rounds 2 and 3, 31% · 27% versus 21% · 21%). At 2× the judges could not tell the candidates based on learned restoration apart. So when 「Auto」 picks learned restoration under 「Perceptual」, it sets the perceptual strength to 0% for natural images · vector graphics · text and screens and to 50% for comics. 0% means the perceptual processing is not applied.

Viewed at high magnification, the result of learned restoration keeps a faint mosaic (cell grid) the size of a cell (the square that one original pixel occupies). It is a property of the estimate that minimizes error ([2.10](#210-a-learned-average-is-not-invented-detail)), so numerically it is the right answer, but to the eye it looks like a grid. So it is removed only when the goal is 「Perceptual」 and the perceptual strength is above 0% ([4.25](#425-cell-grid-removal)). On an image where 「Auto」 has set the strength to 0%, cell-grid removal is not applied either, and the result of learned restoration is kept as is.

### 2.10 A learned average is not invented detail

Learned restoration uses an answer learned from examples instead of rules set by people (directional interpolation, cell range, sharpening). Given pairs of a downscaled image (the input) and its original (the ground truth), a small convolutional network is trained to look at the surrounding 15×15 pixels of the input (receptive field $`R = 7`$) and predict the $`s \times s`$ original pixels at that position. What the network learns is "originals with this kind of pattern looked like this on average".

There are many originals $`x`$ that shrink to the same input $`y`$. Among all answers, the one that minimizes the mean squared error (maximizes PSNR) is the mean of those originals, that is, the conditional mean $`\hat{x} = \mathrm{E}[x \mid y]`$. The network learns toward this answer (the loss starts as Charbonnier and switches to squared error for the last 15%). So where the input determines the answer (straight strokes, clear edges) it gives that answer, and where the answer cannot be known it gives a plausible average. This is where it differs from a generative model, which picks one plausible original and paints it in. The average may be less crisp, but it does not invent texture or letters that were not in the original.

The place to learn had to be the original resolution. First, an approach that puts a learned filter on top of the engine's result (a learned filter at the result resolution, the RAISR approach) was tried, but it gave no gain. A plane that has already gone through consistency and cell range had little information left to draw out ([9.12](#912-learned-restoration-design-choices)). A small network that looks directly at the neighborhood of the original pixels raised the mean PSNR over the previous 「Auto」 at every scale of the real-image benchmark ([9.11](#911-learned-restoration-real-image-benchmark)).

Removing blur and JPEG artifacts is also learned by the network. The JPEG weights are trained on input that was downscaled by area averaging and then went through blur and JPEG compression, and they receive the quality read from the file's quantization tables as an input. Since the network's input is at the original resolution, this work happens in the same place as the "before upscaling, at the original resolution" of [2.3](#23-blur-and-noise-are-handled-before-upscaling-at-the-original-resolution). That is why the preset 「Learned restoration · small neural network」 also turns off noise cleanup and deconvolution.

Three things follow from the same principle. First, the part in which the network errs a little differently in each direction is not the answer but the wobble of the estimate. Averaging several answers obtained by feeding the image flipped or with its rows and columns swapped cancels this part out (direction averaging (self-ensemble), [4.23](#423-direction-averaging)). Second, a gray input gives no grounds for deciding a color, so the result must be gray too (gray matching, [4.24](#424-gray-matching)). Third, the mean of a cell is determined by the input, but the variation inside the cell is uncertain. An estimate that gives the average flattens the inside of the cell, and so the cell grid remains faintly ([4.25](#425-cell-grid-removal)). The third is not a lack of training but a property of error-minimizing estimation. In an upscaler fitted by linear least squares, the grid metric was even larger than the network's ([9.13](#913-gray-matching-and-cell-grid-removal)).

### 2.11 The starting point is what the image holds, not its pixel count

A scale multiplies the number of pixels of the original. But some images do not hold as much as their pixel count. These are images that were already enlarged once, photos of a screen showing an enlarged image, and images that are out of focus or smeared. In such a **soft source**, the space between pixels has already been filled in by interpolation, so the finest band (the top octave) is empty. Enlarging it as is interpolates the empty band once more, and the result grows bigger while staying soft.

For learned restoration the problem is even clearer. The network learned from images shrunk by area averaging, that is, from input that is sharp pixel by pixel ([2.10](#210-a-learned-average-is-not-invented-detail)). The gentle slopes of a soft input are not among the patterns the network learned. The network takes that gentleness for the shape of the original and enlarges it as is, so the result becomes almost the same as uncorrected interpolation.

The remedy is to **shrink the image first to the size it actually holds**. Shrinking an image that was enlarged 2× to ½ brings it close to the original small, sharp image and returns it to the conditions the network learned. Enlarging it from there in one step with the 4× network gives 2× of the original. Shrinking throws information away, but if only the empty band is thrown away, nothing is lost.

How much the image holds is measured by shrinking and enlarging it again. Shrink the image to $`1/r`$ and enlarge it back, measure the difference $`E_r`$ from the original, and compare it with the amount lost in the octave below.

```math
\kappa_r = \frac{E_r}{E_{2r} - E_r}
```

An image that is sharp pixel by pixel has energy in the top octave too, so $`\kappa_2`$ is large. An image that was enlarged 2× loses almost nothing when shrunk to ½, so $`\kappa_2`$ is small (in the simulation, 0.38 or more for sharp images and 0.16 or less for enlarged ones, [4.28](#428-soft-source-detection-and-restoration)).

This principle has a price. When a sharp image is shrunk, the detail thrown away does not come back. On the 61 search images, shrinking a sharp original to ½ and restoring it gave −6.78 dB on average, and all 61 got worse ([9.16](#916-soft-source-restoration)). So 「Auto」 turns it on only when it is sure after measuring, and leaves the image alone if even one patch is sharp. The default is off.

---

## 3. How it works

### 3.1 Overall flow

```
File ─▶ decode (EXIF orientation) ─▶ color profile (P3 canvas if wide gamut) ─▶ JPEG header (quantization tables · sampling) ─▶ subject box
                                              │
              「Auto」: analysis image ─▶ 9-class classification ─▶ fine 12 classes · groups ─▶ preset + measured adjustments ─▶ large-scale restoration search values / directional smoothing · staged upscaling measurement
                         ─▶ learned restoration adoption (adoption table + measurement on the image) ─▶ perceptual setup
                                              │
Source preparation (original resolution) : linear-light planes (premultiplied) ─▶ color processing ─▶ precise DCT restoration ─▶ deblocking ─▶ noise cleanup ─▶ RL deconvolution ─▶ staged upscaling intermediate stages
                                              │
Tile computation (worker pool)   : interpolation (or learned restoration: direction averaging ─▶ gray matching ─▶ cell-grid removal under 「Perceptual」) ─▶ cell range ─▶ consistency↔cell range alternating projection ─▶ statistics
                         ─▶ unsharp ─▶ directional smoothing ─▶ contour redrawing ─▶ (perceptual) ─▶ (texture) ─▶ un-premultiply ─▶ encoding (8-bit dither)
                                              │
                         Tile cache (LRU) ─▶ screen / PNG saving per tile row (8 · 16 bits, sRGB or P3)
```

### 3.2 Loading

A file is first decoded with `createImageBitmap` (applying EXIF orientation); if that is blocked, it falls back to a Blob URL in `<img>`, and then to a Data URL. Wide-gamut files ([2.7](#27-phone-photo-colors-are-wider-than-srgb)) are detected before decoding and use the `<img>` path first (Blob URL, Data URL if blocked), falling back to `createImageBitmap` only when both fail. This is because the default color conversion of `createImageBitmap` differs between browsers and can clip to sRGB. Browsers can really take tens of seconds on large files, so the time limit is set in proportion to file size (45 s + 9 s per MB, at most 5 minutes). No path is ever left waiting without end.

For JPEG, only the header is read to get the quantization tables, the sampling ratio (4:2:0 etc.), an estimated quality and the EXIF orientation. The entropy-coded data is not decoded. Whether the decoder applied the EXIF orientation is checked from the width and height of the decoded result, and the JPEG 8×8 grid is realigned to the display orientation.

The color profile is also looked up in the file (it follows fragment, chunk and box headers and reads only the parts needed, so it is found even if large metadata or image boxes come first). For JPEG it is the APP2 `ICC_PROFILE` fragments, for PNG the cICP · iCCP · sRGB chunks (in this priority regardless of order), for WebP the ICCP chunk, and for AVIF · HEIF the colr box associated with the primary image. If the gamut is wider than sRGB, the source canvas is created as `display-p3` and drawn into, and the info line says "Display P3". If the browser does not support P3 canvases, it reads as sRGB as before.

For each image, the original is shrunk to about 360px, blobs of saliency (distance from the mean color) are found, and a subject box is made. It can be viewed with the 「Subject」(피사체) button on screen.

### 3.3 Source preparation (`prepareSource`)

All corrections that complete at the original resolution happen here. If 「Soft-source restoration」 is on, the image is shrunk after step 4 (JPEG deblocking) and before noise cleanup, and depending on the path it is restored back to its original size here ([3.11](#311-soft-source-restoration)). The results are cached, together with a key of the settings, for up to the two most recent, so even if an upscaled result is evicted from the cache, the same settings reuse it.

1. **Linear-light planes.** 8-bit sRGB is converted to linear light with a 256-entry table, and if there is alpha, color is multiplied by alpha.
2. **Color processing.** Only when the white balance strength is not 0 (default 0).
3. **Precise DCT restoration.** The original is cleaned up using the noise spectrum and the JPEG quantization tables. It is split into bands handed to workers, and the DCT grid is fixed to global coordinates, so there are no seams at band boundaries.
4. **JPEG deblocking.** Steps at multiples of 8 are flattened only when they are smaller than the surrounding variation.
5. **Noise cleanup.** Only neighbors of similar brightness are averaged (bilateral filter). Alpha is averaged with the same weights.
6. **RL deconvolution.** Alpha goes through the same number of iterations.
7. **Intermediate stages of staged upscaling.** If a large scale is split into two or more stages, everything up to the last stage is enlarged here. DCCI uses directional interpolation in intermediate stages too, and pixel art restores contours at each stage. Alpha goes through the same direction weights, cell range and inter-stage sharpening as color. The reference for the cell range and consistency of the final stage is the **original**, not the intermediate image.

### 3.4 Tile computation (`renderTile`)

The result is computed in tiles (512–1024px depending on scale, a multiple of the scale for integer scales). Each tile receives the original patch it needs (interpolation support + consistency margin + margins for the direction field and contour model) and is computed independently, so the result is the same whichever tile is computed first.

1. **Interpolation.** With DCCI, all channels are enlarged at once (`dcciStageMulti`). The direction weights are computed only once on a guide plane (gamma luminance + an alpha edge term) and shared between channels. Then Catmull–Rom brings it to the exact scale. When the kernel is learned restoration, the network's result takes the place of interpolation (`cnnRegion`, [3.10](#310-learned-restoration)). The later steps (cell range · consistency · unsharp · directional smoothing · contour redrawing · perceptual · texture) are applied on top of it as set, but the preset 「Learned restoration · small neural network」 turns them all off, because applying them after the network made the result worse ([9.12](#912-learned-restoration-design-choices)).
2. **Cell range limit.** Values are clipped to the per-channel minimum and maximum of the original 2×2 cell.
3. **Alternating projection of consistency correction and cell range.** The two are projected alternately twice (once for consistency if cell range is off). Each pass is solved on a region 7 pixels wider than the result region, so no pass reads outside the coefficient grid.
4. **Statistics.** To show on screen how much the result differs from the original when shrunk back (upscale consistency error), it is measured on values before the corrections.
5. **Unsharp.** Halos are suppressed with a knee limiter proportional to local amplitude.
6. **Directional smoothing.** Averaging only along the tangent direction found from the original's structure tensor.
7. **Contour redrawing.** Contours one pixel wide are redrawn by signed distance.
8. **Perceived sharpness.** Only when the goal is 「Perceptual」 and the perceptual strength is above 0%, raises edge slope and local contrast in the luminance. It never exceeds the surrounding brightness range ([4.21](#421-perceived-sharpness)). A strength of 0% means nothing is added (`cfg.pop` = 0), and the result is the same as 「Accuracy」. When the kernel is learned restoration, cell-grid removal is also applied under the same condition (「Perceptual」, strength above 0%). It is applied not here but to the network output of step 1 ([4.25](#425-cell-grid-removal)).
9. **Texture revival.** Only when on, fine texture missing from the result is added in proportion to the texture strength measured on the original. With staged upscaling it is measured on the original, not on the intermediate image. It is not used with the nearest kernel, which copies the original as is, or the pixel-art kernel, which preserves the palette, and the slider is turned off too.
10. **Un-premultiplication and encoding.** Converted to 8 bits for the screen and 8 · 16 bits for saving. For 8 bits, with dithering on (default), fine noise determined by coordinates is mixed in just before rounding. The screen and 8-bit saving use the same tiles, so what you see is what is saved.

The worker pool starts cores − 1 workers (at most 8), and if they do not respond within 5 seconds, the same engine computes on the main thread. The engine (`ENGINE_FACTORY`) is a bundle of pure computation functions, so the same code is also loaded as a Blob URL worker. The weights of learned restoration are registered with the engine on the main thread at first use and sent to each worker once by message (`cnnSetModel`). Workers, the main thread and saving compute the same weights in the same order, so the values are the same ([9.1](#91-invariants)).

### 3.5 Staged upscaling

A method of enlarging a large scale over several steps. You choose among 2× first, large scale first, balanced (smaller or larger first), even (√×√), and three stages. Sharpening can be applied between stages. The indicator shrinks the center of the current image by the target scale with area-averaging of light, then compares a single-step upscale and an upscale split in the current way against the original (PSNR), and tells you whether the current checkbox state is the better one. The result is remembered per image and setting. Learned restoration is not used together with staged upscaling, because the network sees the original-resolution input in one go. When the kernel is learned restoration, the 「Upscale in stages」 checkbox is locked, and even if it was left checked, the upscale is done in a single step. In place of the indicator it says 「Learned restoration is not staged」(학습 복원은 나누지 않습니다).

### 3.6 Auto

1. **Analysis.** If the long side exceeds 1024, the image is halved with 2×2 averaging, then shrunk with integer-factor box averaging to 512 or less, and 27 features are measured on this analysis image. These include the structure tensor (texture ratio, axis-aligned edges), strong edges and contour lines, text-line periodicity, long straight lines, color and brightness composition, 8×8 block flat residual on an original-resolution patch, a nearest-neighbor upscaling grid, the number of original colors, screentone and so on.
2. **Classification.** Multinomial logistic regression picks one of photo, illustration, painting, comic, line art, document, UI, logo and pixel art. Pixel art is confirmed by structure (a nearest-neighbor integer grid, or a small palette at 1×) rather than by probability. The reasons that pushed the decision (per-feature contributions to the logit difference between first and second place) are written on screen.
3. **Fine classes and groups.** A fine 12-class classifier is applied once more to the same 27 features (`autoFine`, `AUTO_FINE`, [4.26](#426-fine-12-class-and-group-classifier)). The fine-class probabilities are summed to give one of four weight groups (natural images · vector graphics · text and screens · comics). The 9-class decision stays that of the classifier in step 2 ([9.14](#914-fine-class-and-group-classifier)). The group is used only for choosing the weights of learned restoration (step 7) and for the perceptual setup (step 8), and if the group's confidence is below 0.7 (`AUTO_ROUTE_MIN`), the general weights and the overall (all) setup are used. In the note they are written as 「Fine class: …」(세부: …) and 「Group: … %」(묶음: … %).
4. **Preset and measured adjustments.** Starting from the preset suited to the kind, deconvolution iterations · σ, JPEG restoration, deblocking and so on are adjusted by noise (median Laplacian of flat areas), edge width, 8px grid contrast and JPEG quality.
5. **Large-scale restoration search values.** If the kind and scale meet the validation conditions, the settings found by search are used as is (`AUTO_BIG`). Photos, line art, UI and paintings at 2× or more, documents at 4× or more. Logos and comics use them only at 2× or more and when the file is JPEG, because they did not pass validation on clean input ([9.4](#94-large-scale-restoration-search)). Illustrations do not use them.
6. **Per-image measurement.** When search values are not used, for graphics (excluding photos and pixel art) the strength of directional smoothing is chosen by measuring it on that image (`autoAA`), and then all staged-upscaling methods are measured and the best is chosen (`autoStage`).
7. **Learned restoration adoption.** It is considered only when the width/height scale is one of 2 · 3 · 4 · 6 · 8× and the file is JPEG or a lossless format (PNG · BMP · GIF). Kind + scale + input (clean image c, JPEG file q) must be an entry in the adoption table (`AUTO_CNN`). The table holds the 69 entries that passed the adoption rule against the previous 「Auto」 on the validation patches of the real-image benchmark ([4.27](#427-learned-restoration-adoption-by-auto-and-the-perceptual-setup)). A JPEG file is switched to learned restoration straight from the table. This decision is made before step 6, and when it switches, the measurements of step 6 are skipped. A clean image is compared once more, on that image, with the settings decided up to step 6. The center is shrunk by the scale and restored, and it switches only when the PSNR is higher. It is not used for lossy-compressed WebP · AVIF · HEIC. The weights are designed to be chosen by the group of step 3, but v1.4.0 ships only four sets of general weights, so they are always the general weights. When it switches, 「Final choice: learned restoration (…)」 is appended to the note, and when it measures and decides not to use it, the reason is written (「Learned restoration not used: measured on this image, it was not better (… dB)」(학습 복원은 이 그림에서 재 보니 더 낫지 않아 쓰지 않음(… dB))).
8. **Perceptual setup.** Only when the goal is 「Perceptual」 and step 7 settled on learned restoration, the perceptual strength is set to the value picked in the perceptual panel (`AUTO_POP`, `applyAutoPop`). Natural images · vector graphics · text and screens get 0% (nothing added), and comics get 50%. If the group's confidence is below 0.7, it is the 0% of the overall (all) setup ([9.15](#915-perceptual-panel)). 「Perceptual: setup picked by the panel (…)」(체감: 심사에서 뽑힌 셋업(…)) is appended to the note. If it did not switch to learned restoration, the strength stays as it was.

Before the analysis there is a step 0. If the scale is set and larger than 1×, it first measures whether the image is a soft source (`autoSoft`, [3.11](#311-soft-source-restoration)). If it judges the image soft at 2× in width and height, it turns on shrinking to ⅔ or ½ and restoring, sets the preset to 「Learned restoration · small neural network」, and skips steps 5–7 (because only the configuration that goes from the shrunk image to the target in a single network pass was validated). The analysis of steps 1–3 is done on the shrunk image, and if the shrunk image is classified as pixel art, it is not turned on. The perceptual setup of step 8 is applied as usual. 「Auto」 always decides this field anew, so even a value turned on by hand is replaced by the value measured on that image when you press 「Auto」.

Auto requests are numbered, so an earlier measurement that finishes late is not applied to a newly opened image. If you change the scale after Auto, it tells you to press it again. What 「Auto」 does not change are the goal (「Accuracy」 · 「Perceptual」), texture revival, color processing, 「Compute in linear light」 and the direction averaging of learned restoration. It does not change the perceptual strength either, except in the case of step 8.

### 3.7 Auto scale

Among 3–8×, it picks the largest scale whose rendering is **guaranteed**. Pressing 「Auto」 in the scale row moves the scale at once to the largest one guaranteed with the current settings. Guaranteed means the peak memory over the whole process is within 80% of the memory budget, the remaining share is larger than the minimum cache, and the result is within the save limit. It also counts the compressed PNG that accumulates in memory while saving (maximum compression ratio measured on 47 images in the data, plus a 10% margin) and the prepared originals of previous images still in the cache. Since the settings 「Auto」 picks (preset · large-scale restoration search values · staged upscaling) differ by scale, the budget differs too, so 「Auto」 actually applies each scale's settings starting from the largest scale and picks the first guaranteed scale. When staged upscaling is decided by measuring this photo, only methods within the guarantee are chosen. Once chosen, the tile cache limit is actually lowered to that value. If even 3× is not guaranteed, it falls back to the largest guaranteed scale below that. A JPEG file uses learned restoration without measurement if its entry is adopted ([3.6](#36-auto)), so even when the engine settings of a scale are not guaranteed, the scale is worked out again with the budget of the learned restoration settings and is picked if that is guaranteed (`cnnCellFor` · `cnnSetFor`). For a clean image, the scale is picked with the budget of the engine settings, and learned restoration is measured and switched to afterwards (a known limitation, [11. Limitations](#11-limitations)). Either way, if learned restoration is not guaranteed at that scale it is not used, and the note says 「Learned restoration not used: rendering is not guaranteed at this scale」(학습 복원은 이 배율에서 렌더링이 보장되지 않아 쓰지 않음). The budget terms of learned restoration (per worker, 400 B per pixel of the original patch fed to the network, 610 B with direction averaging) are in [4.16](#416-rendering-budget).

### 3.8 Saving

If the browser supports `CompressionStream('deflate')`, each row of tiles (128-row bands for 16 bits) is compressed and appended as PNG fragments. 8 bits reuses the tiles in the cache, and 16 bits recomputes each band. No large canvas holding the whole result is created, but the compressed fragments are collected in memory until saving finishes and then exported as one file. The file contains a color space chunk and a `Software` iTXt chunk (UTF-8) recording the kernel and scale. The color space chunk is normally sRGB; for images read as P3, it is cICP (primaries 12 = Display P3, transfer 13 = sRGB curve) and a Display P3 ICC profile (iCCP) with the same meaning. Programs that read cICP use that, and programs that do not use the ICC. Browsers without streaming compression can save only 8 bits. They collect the result in one canvas and save with the browser encoder, and if the canvas limit is exceeded, they learn that device's actual limit. Choosing 16-bit saving in such browsers makes saving fail.

### 3.9 Color processing

Color processing is a separate feature from upscaling and defaults to 0. Pressing 「Color auto」(색 자동) estimates the illuminant color in three ways (mean, edges, bright areas) and sets the white balance strength only as far as all three agree. A real illuminant cast tints even the bright areas so all three grow together, whereas a subject's own colors, such as an orange cat or a sunset, pull only the mean. Colors in illustrations, paintings, UI, logos and pixel art are treated as intended colors and not corrected. Overall brightness is preserved and channel gains are limited to 0.55–1.8.

### 3.10 Learned restoration

When the kernel is set to 「Learned restoration · small neural network (based on 2 · 3 · 4×)」 or 「Auto」 adopts it ([3.6](#36-auto)), the result of a small convolutional network takes the place of interpolation. The network's structure and formulas and the reasons behind the design are in [4.22](#422-learned-restoration-small-convolutional-network)–[4.25](#425-cell-grid-removal); here the execution path is described in order. At 1× nothing is enlarged, so the network is not used.

1. **Loading the weights.** The weights are in the CNN-MODELS block at the end of `upscaler.html` as base64 (`CNN_MODELS`). v1.4.0 ships four sets of general weights. `g2c` · `g2q` are 2× networks and `g4c` · `g4q` are 4× networks; c is for clean images and q for JPEG. At first use they are unpacked once, registered with the engine on the main thread, and sent to each worker by message (`cnnSetModel`). It connects to nothing while running.
2. **Convolution kernel.** Convolutions are computed with a WebAssembly SIMD kernel (`CNN_WASM`, also base64 inside the file). In browsers that cannot use WebAssembly SIMD it falls back to a JS version with the same order of operations. It is only slower and the result is bit-for-bit identical ([8. Optimization](#8-optimization)), and the note under the kernel says so.
3. **Choosing the model** (`cnnKeyFor`). It is decided in the order input (q for a JPEG file, otherwise c), scale (the smallest network at or above the width/height scale; the 4× network above 4), and weight group (the general weights if that group's specialist weights are not shipped). The options (「Learned restoration model」) show only what is shipped, so in v1.4.0 there is only 「General (all images)」.
4. **Input.** The original patch the tile received is converted to sRGB values and fed in. JPEG weights are also given the quality estimated from the file header ([3.2](#32-loading)) as a fourth channel (quality plane). If clean-image weights are not shipped and a non-JPEG image ends up receiving JPEG weights, it is fed the highest quality (98). With the four sets shipped in v1.4.0 this case does not arise.
5. **Tiles.** At the image border the edge pixels are replicated outward, a margin of the receptive field is attached, and unpadded convolutions are run. One result pixel is determined only by the surrounding 15×15 original pixels at absolute coordinates, so however the tiles are cut, the same pixel has the same value and tile seams are 0 ([9.1](#91-invariants)).
6. **Alpha.** If there is alpha, the premultiplied color is turned back into straight color, and the three color channels and alpha are fed to the network separately (`straightPlanes`). The color that comes out of the network is multiplied by alpha again and passed on to the later steps.
7. **Three things after the network.** In order: direction averaging, gray matching, cell-grid removal. Direction averaging puts the outputs for 4 or 8 flipped and transposed versions of the input back in place and averages them ([4.23](#423-direction-averaging)). The default is 8 directions, and the time grows with the number of directions. Gray matching makes the three channels one in cells whose receptive field is entirely gray (R = G = B) ([4.24](#424-gray-matching)). Cell-grid removal is applied only when the goal is 「Perceptual」 and the perceptual strength is above 0% ([4.25](#425-cell-grid-removal)). After that the values are clipped to [0, 1] and converted back to working-space (linear-light) values.
8. **Other scales.** If the network's scale equals the target, the result is used as is. If the target is smaller (3×, 1.25× · 1.5×, area scales), the result is made with the larger network and then reduced by area averaging in the working space (linear light). 3× is the result of the 4× network reduced. If the target exceeds 4 (6 · 8 · 12×), the 4× result is enlarged the rest of the way with Catmull–Rom.
9. **Later steps.** Steps 2 onward of the tile computation are applied to the network's result as set ([3.4](#34-tile-computation-rendertile)). The corrections of source preparation (noise cleanup, deconvolution, precise DCT restoration), if left on, are applied before the image enters the network. The network was trained on untouched input, so the preset 「Learned restoration · small neural network」 turns off the corrections both before and after it. It is not used together with staged upscaling ([3.5](#35-staged-upscaling)).

### 3.11 Soft-source restoration

There are two settings: 「Shrink first to」(먼저 줄일 크기) (`soft`: off · 「Do not shrink」(줄이지 않음) · ⅔ · ½ · ⅓ · ¼) and 「Weights when restoring」(되살릴 때 가중치) (`softW`: 「For clean images」(깨끗한 그림용) · 「For blur · JPEG」(흐림·JPEG용)). How soft an image is belongs to the image, so it is kept **per image**. When you move to another image, that image's value comes back, presets do not change it, and it is not saved in the browser (it is off the next time you open the app). It is not used with the nearest and pixel-art kernels. The principle is in [2.11](#211-the-starting-point-is-what-the-image-holds-not-its-pixel-count), and the formulas and the detection rule are in [4.28](#428-soft-source-detection-and-restoration).

1. **Shrinking** (`softShrink`). In source preparation it comes after color processing, precise DCT restoration and JPEG deblocking (these three need the original pixel grid), and before noise cleanup and deconvolution. The image is shrunk to $`1/r`$ by area averaging in the working space ($`r`$ = 1.5 · 2 · 3 · 4). A shrunk pixel $`x`$ is the interval $`[xr, (x+1)r)`$ of the original. If the size of the original is not divisible by $`r`$, the last pixel is extended to fill. If there is alpha, the color is shrunk while still premultiplied. If the short side of the shrunk image would become smaller than 16 pixels, it is skipped.
2. **In one pass** (`softOne`). If the kernel is learned restoration and the width/height scale × $`r`$ is 4 or less, the shrunk image stands in for the original. The network goes from the shrunk image to the target size in one pass (shrunk to ½ for 2× means one pass of the 4× network). There is no staged upscaling, and the tile computation takes the shrunk image as the original and proceeds as usual.
3. **Restore, then enlarge** (`softRestore`). In all other cases the shrunk image is restored with learned restoration up to the original size to make a "sharp original". It is split into 240-pixel tiles and handed to the workers, and only the network is applied here (no consistency, cell range, sharpening, perceptual or texture). The rest is as usual: the restored image is enlarged with the current settings (kernel, staged upscaling, corrections).
4. **Weights.** 「For clean images」 suits images that become crisp when shrunk. 「For blur · JPEG」 suits images that stay soft even after shrinking (it removes the blur that remains). The quality input of 「For blur · JPEG」 is the file's quality if it is a JPEG file, and otherwise the highest quality (98).
5. **「Do not shrink」.** It does not shrink, and learned restoration uses the 「For blur · JPEG」 weights at quality 98. It is for an image that holds as much as its pixel count but has merely become blurred. It is honored only when the kernel is learned restoration and the scale is larger than 1×. A JPEG file uses those weights anyway, so it is the same as off.
6. **Cache and memory.** `soft` and `softW` go into the key of the prepared original. Measurements (the staged-upscaling indicator, the per-image measurements of 「Auto」) are made on the shrunk image, so up to the 3 most recent shrunk images are kept as 8-bit canvases (`SOFT_ITEMS`), and they are dropped together when the image is closed. These canvases are counted in the memory display and in the budget of auto scale ([4.16](#416-rendering-budget)).
7. **1×.** The result is the image shrunk and then restored to the original size (the restore-then-enlarge path). Since the original pixels are kept as they are, the 「Removed part」(제거분) view and the change statistics work as usual. 「Do not shrink」 does nothing at 1×.
8. **「Auto」.** `autoSoft` measures the image (`softMeasure`) and decides with a rule table (`softDecide`). It turns on only at 2× in width and height, and only ⅔ and ½. At other scales it does not turn on, and only writes 「Looks like a soft source」(무른 원본으로 보임) in the note. If you choose a preset or move to another image during the measurement, it stops, and then it leaves the value you set by hand as it is. If you change the scale during the measurement, it judges with the changed scale.

When shrinking and restoring, the 「Learned restoration model」 and 「Direction averaging」 fields are shown even if the kernel is not learned restoration, and their values are used for the restoration.

---

## 4. Algorithms and formulas

Below, $`I`$ is the original (linear light, premultiplied), $`U`$ is the result, and $`s_x, s_y`$ are the horizontal and vertical scales.

### 4.1 Color space

```math
\mathrm{lin}(u) =
\begin{cases}
u / 12.92 & u \le 0.04045 \\[2pt]
\left(\dfrac{u + 0.055}{1.055}\right)^{2.4} & \text{otherwise}
\end{cases}
\qquad
\mathrm{srgb}(v) =
\begin{cases}
12.92\,v & v \le 0.0031308 \\[2pt]
1.055\,v^{1/2.4} - 0.055 & \text{otherwise}
\end{cases}
```

8 bits → linear light uses a 256-entry table, and linear light → 8 bits uses an 8,192-entry table (quantization error under 1 level). The 16-bit encoder builds its table on a $`\sqrt{v}`$ axis, so it stays within 1 level even in the steep region near black. Converting the 256 levels of 8 bits to linear light and back leaves all 256 levels unchanged ([9.1](#91-invariants)).

With alpha, computation uses premultiplied values $`(\alpha R, \alpha G, \alpha B, \alpha)`$, and just before encoding, values are divided by $`\alpha`$ if $`\alpha > 10^{-7}`$.

### 4.2 Reconstruction kernels

Applied separably (horizontal → vertical), with pixel centers aligned ($`u = (X + 0.5)/s - 0.5`$). When downscaling, the kernel is stretched by the scale to prevent aliasing.

```math
L_a(x) = \mathrm{sinc}(x)\,\mathrm{sinc}(x/a)\ \ (|x| < a),\qquad
k_{B,C}(x) = \tfrac16
\begin{cases}
(12 - 9B - 6C)|x|^3 + (-18 + 12B + 6C)|x|^2 + (6 - 2B) & |x| < 1 \\
(-B - 6C)|x|^3 + (6B + 30C)|x|^2 + (-12B - 48C)|x| + (8B + 24C) & 1 \le |x| < 2
\end{cases}
```

Lanczos-3 · 4 use $`a = 3, 4`$, Catmull–Rom is $`(B, C) = (0, 0.5)`$, and Mitchell–Netravali is $`(1/3, 1/3)`$. Nearest copies the original as is at integer scales, so shrinking back gives a bit-for-bit identical original. Among the kernel options, DCCI ([4.3](#43-edge-adaptive-dcci)), pixel-art contour restoration ([4.13](#413-pixel-art-contour-restoration)) and learned restoration ([4.22](#422-learned-restoration-small-convolutional-network)) are not separable kernels and are described separately.

### 4.3 Edge-adaptive DCCI

Based on the directional cubic convolution interpolation of Zhou et al. (2012), each stage doubles the size (corner-aligned: output $`(2i, 2j)`$ = input $`(i, j)`$).

**Stage 1: the center of a 2×2 cell.** The variation along the two diagonal directions is measured over a 4×4 neighborhood. $`G`$ is the guide plane (gamma luminance 0–255) and $`n_{\mathrm{off}}`$ is the noise floor.

```math
d_1 = \sum_{(p,q) \in \nearrow} |G_p - G_q| + n_{\mathrm{off}},\qquad
d_2 = \sum_{(p,q) \in \searrow} |G_p - G_q| + n_{\mathrm{off}}
```

Each sum is over the 9 pairs adjacent along that diagonal direction. The weights are as follows ($`T = 1.15`$).

```math
(w_a, w_b) =
\begin{cases}
(0, 1) & 1 + d_1 > T(1 + d_2) \\
(1, 0) & 1 + d_2 > T(1 + d_1) \\
\left(\dfrac{a}{a+b}, \dfrac{b}{a+b}\right),\ a = \dfrac{1}{1 + d_1^{5}},\ b = \dfrac{1}{1 + d_2^{5}} & \text{otherwise}
\end{cases}
```

If the $`\nearrow`$ variation is large, the edge runs in the $`\searrow`$ direction, so interpolation is done in that direction. The value in each direction uses the cubic convolution taps $`(-1, 9, 9, -1)/16`$.

```math
p_a = \tfrac{1}{16}\big(9(f_{12} + f_{21}) - (f_{03} + f_{30})\big),\quad
p_b = \tfrac{1}{16}\big(9(f_{11} + f_{22}) - (f_{00} + f_{33})\big),\quad
v = \mathrm{clip}\big(w_a p_a + w_b p_b,\ \min_4 f,\ \max_4 f\big)
```

The final `clip` is an addition not in the original paper. It keeps the new value from exceeding the range of the 4 nearest neighbors, so ringing and halos do not arise from this stage on.

**Stage 2: pixels between horizontal and vertical neighbors.** The same procedure is applied in the horizontal and vertical directions on a grid rotated by 45°. Borders are folded by mirror reflection to preserve even symmetry.

**Number of stages.** A table measured and fixed per scale (`EDI_PLAN`) is used. At 2× or less, one stage on a 2× grid; above that, it goes up to a 4× grid (two stages) and then Catmull–Rom brings it to the exact scale ([8. Optimization](#8-optimization)).

### 4.4 Cell range limit

An output sample $`U(X, Y)`$ is clipped to the per-channel range of the original cell $`(i..i{+}1,\ j..j{+}1)`$ it belongs to.

```math
U(X, Y) \leftarrow \mathrm{clip}\Big(U(X, Y),\ \min_{(p,q) \in \mathrm{cell}} I_{p,q},\ \max_{(p,q) \in \mathrm{cell}} I_{p,q}\Big)
```

Nearest-neighbor upscaling always lies within this range, so a solution exists. The per-cell minimum and maximum are built only once per channel plane (`cellRange` cache).

### 4.5 Source consistency correction

If $`D`$ is the operation that shrinks the result back by area averaging, the goal is $`D(U) = I`$. Coefficients $`c`$ at the original resolution are spread by bilinear interpolation $`P`$ and added to the initial estimate $`U_0`$.

```math
U = U_0 + P(c),\qquad D(U_0 + P c) = I \;\Longrightarrow\; K c = I - D(U_0),\quad K = D P
```

Since $`D`$ and $`P`$ are both separable by axis, $`K = K_x \otimes K_y`$, and the $`K`$ of each axis is a tridiagonal matrix. So $`c`$ is solved exactly at the original resolution with the Thomas algorithm. The per-axis coefficients are built from each output pixel's footprint on the original (including fractional overlaps). The inverse decays by about 0.17× per pixel, so influence beyond 7 pixels is at most $`0.17^7 \approx 4 \times 10^{-6}`$. So solving each tile with a 7-pixel margin is the same as solving the whole at once.

### 4.6 Alternating projection

The consistency condition $`\{U : D U = I\}`$ is an affine set, and the cell range $`\{U : m \le U \le M\}`$ is a box set. Both are convex, so projecting alternately approaches their intersection.

```math
U^{(k+1)} = \Pi_{\mathrm{box}}\Big(\Pi_{\mathrm{affine}}\big(U^{(k)}\big)\Big),\qquad k = 0, 1
```

Upscaly projects twice (once for consistency if cell range is off). The consistency projection is not a strict orthogonal projection but a correction along the $`P`$ direction, and the last projection is the cell range, so the promise of no new extremes is always kept.

### 4.7 Richardson–Lucy deconvolution

Blur is modeled as a Gaussian $`h`$ with standard deviation $`\sigma`$, and the estimate $`e`$ is updated multiplicatively from the observation $`o`$.

```math
e^{(t+1)} = e^{(t)} \cdot \left( h \ast \mathrm{clip}\!\left(\frac{o}{h \ast e^{(t)}}\right) \right)
```

The ratio is clipped so it does not diverge. Multiplicative updates preserve constant factors, so applying the same number of iterations to premultiplied color and alpha keeps the color/alpha ratio unchanged within regions of the same color.

### 4.8 Noise cleanup (bilateral filter)

Applied separately horizontally and vertically, and the brightness-difference weights are built as a 1,025-entry table to avoid calls to the exponential function.

```math
\hat I_p = \frac{\sum_q w_s(\|p - q\|)\, w_r(|G_p - G_q|)\, I_q}{\sum_q w_s(\|p - q\|)\, w_r(|G_p - G_q|)}
```

$`G`$ is a gamma-approximated brightness. The alpha plane is averaged with the same weights.

### 4.9 Precise DCT restoration

**Noise model.** For each channel (Y, Cb, Cr), noise is represented by a per-frequency variance $`S_c[k]`$ of the 8×8 DCT and a gain per brightness bin $`g_c(I)`$.

1. Blocks with low high-frequency ($`u + v \ge 6`$) energy are repeatedly selected, and the spectrum shape is obtained from the per-frequency mean. Texture energy concentrates in low frequencies, so only high frequencies are used for selection and gain.
2. Luminance is capped by a PCA noise floor: the mean of the 3 smallest eigenvalues of the 63-dimensional covariance of weak-texture blocks. Texture spreads in only a few directions while noise spreads in all 63, so this prevents texture from being mistaken for noise and removed. The finite number of samples is corrected with the Marchenko–Pastur lower bound $`\gamma = \sqrt{n / n_{\mathrm{sel}}}`$.
3. When uncertain, it is biased toward underestimating (the side that preserves detail). A clean image with only 8-bit quantization noise ($`1/12`$) left is treated as essentially 0.

**Denoising.** A two-stage structure on a sliding 8×8 DCT, BM3D without block matching. From the block mean brightness $`\bar I`$, the per-coefficient noise variance is set to $`\sigma_k^2 = S[k]\, g(\bar I)\, \lambda^2`$ ($`\lambda`$ is the strength). $`F_k`$ are the coefficients of the input block, and $`B_k`$ the coefficients of the same block of the stage-1 result image.

```math
\text{Stage 1: } \hat F_k = F_k \cdot \mathbf{1}\big[\,F_k^2 \ge \tau^2 \sigma_k^2\,\big],\qquad
\text{Stage 2: } \tilde F_k = F_k \cdot W_k,\quad W_k = \frac{B_k^2}{B_k^2 + \sigma_k^2}
```

Overlapping blocks are combined with a Kaiser window ($`\beta = 2`$) and, as in BM3D, per-block weights of $`1/(1 + n_{\mathrm{nz}})`$ in stage 1 and $`1/\sum_k W_k^2 \sigma_k^2`$ in stage 2 ($`n_{\mathrm{nz}}`$ is the number of remaining coefficients). The block grid is fixed to global coordinates, so there are no tile seams.

**JPEG quantization constraint set projection (QCS).** For JPEG, the variance of the quantization noise from the file's quantization table $`q_k`$ is added to the noise model, and the luminance DCT coefficients are brought back into the interval around the observed quantized value. The entropy-coded data is not decoded, so the observed coefficients are obtained by taking the DCT $`G_k`$ of the decoded image aligned to the file's 8×8 grid and rounding it with the quantization table.

```math
c_k = q_k \cdot \mathrm{round}\!\left(\frac{G_k - \ell_k}{q_k}\right) + \ell_k,\qquad
F_k \leftarrow \mathrm{clip}\big(F_k,\ c_k - \Delta_k,\ c_k + \Delta_k\big),\qquad
\Delta_k = \tfrac12 \rho_k q_k + \delta_k
```

$`\ell_k`$ is the level shift of 128 that exists only for DC. For AC coefficients recorded as nonzero, excluding the lowest frequencies ($`u + v \ge 2`$, real texture left by the encoder), the interval is narrowed with $`\rho_k = \rho`$ (default 0.5) to preserve texture strength, while zero coefficients, DC and the lowest frequencies (the source of blocking and ringing) use the whole interval with $`\rho_k = 1`$ to remove artifacts. $`\delta_k = 2.5\sigma_k`$ (AC only) is room to remove noise when the image was compressed with noise mixed in. (Denoising → projection) is repeated twice, and the second time the quantization noise variance is halved.

**Color.** The chroma planes are cleaned the same way, and then color boundaries smeared by chroma subsampling such as 4:2:0 are aligned with a guided filter to the restored luminance edges (locally, color $`= a \cdot`$ luminance $`+ b`$).

**Detail recovery.** For non-JPEG input, when the local energy $`v`$ of the removed amount exceeds the amount $`\tau \sigma^2`$ explained by the noise model, it is restored in proportion to the excess.

```math
\hat I \leftarrow \hat I + \mu \left(1 - \frac{\tau \sigma^2}{v}\right)(I - \hat I)\qquad (v > \tau \sigma^2)
```

### 4.10 Unsharp mask (halo suppression)

After computing the detail $`d = I - G_\sigma \ast I`$ and the local amplitude $`A = G_{2\sigma} \ast |d|`$, it is processed in the following order.

```math
d \leftarrow d \cdot \frac{d^2}{d^2 + t^2}\ \ (\text{flat-area protection}),\qquad
d \leftarrow a\, d,\qquad
d \leftarrow \frac{d}{1 + |d| / (o A + 10^{-4})}\ \ (\text{halo tolerance})
```

$`a`$ is the strength, $`t`$ the flat-area protection, and $`o`$ the halo tolerance. The last formula is a soft-knee limiter, so at large edges the overshoot cannot exceed $`o`$ times the local amplitude. A radius of 0 is set automatically according to the scale.

### 4.11 Directional smoothing (staircase removal)

The structure tensor $`J = G \ast (\nabla Y \nabla Y^{\top})`$ is computed on the original; the eigenvector of the small eigenvalue gives the tangent direction $`\mathbf t`$, and the large eigenvalue $`\lambda_1`$ gives the strength $`w = \min(1, \lambda_1 / 0.0016)`$. On the upscaled image, averaging is done only along the tangent direction.

```math
\bar U = 0.34\,U(\mathbf x) + 0.22\,\big(U(\mathbf x + \ell \mathbf t) + U(\mathbf x - \ell \mathbf t)\big) + 0.11\,\big(U(\mathbf x + 2\ell \mathbf t) + U(\mathbf x - 2\ell \mathbf t)\big),\qquad
U \leftarrow U + w\,\kappa\,(\bar U - U)
```

The staircase period equals the scale, so the step $`\ell`$ is set to 0.8 times the scale (1–8). Once is not enough, so it is repeated 1–4 times in proportion to the strength. With each repetition the wobble shrinks multiplicatively while the transition width stays the same. The direction field is found in global coordinates, so tile boundaries give the same values.

### 4.12 Contour redrawing (signed distance)

When pixels lie on the segment between the dark and bright colors $`(\mathrm{lo}, \mathrm{hi})`$ of a 5×5 window of the original, and the change happens within 1–2 pixels, it is treated as a contour. The upscaled image is converted to a position $`t \in [0, 1]`$ on the segment, and a 1-pixel-wide ramp is redrawn by the signed distance to the 0.5 isoline.

```math
t' = \mathrm{clip}\!\left(0.5 + \frac{t - 0.5}{|\nabla t|},\ 0,\ 1\right),\qquad
U \leftarrow U + \gamma\,w_{\mathrm{fit}}\big(\mathrm{lo} + t'(\mathrm{hi} - \mathrm{lo}) - U\big)
```

$`|\nabla t|`$ is the gradient per output pixel. The actual computation uses as target $`U + (t' - t)(\mathrm{hi} - \mathrm{lo})`$ clipped to $`[\mathrm{lo}, \mathrm{hi}]`$, and the blending weight $`\gamma\,w_{\mathrm{fit}}`$ is a weight built at the original resolution from the redrawing strength and the fit (how far the central 3×3 deviates from the segment), spread bilinearly. Redrawing at the 50% isoline preserves area (density) only for lines wider than 1 pixel, so thin lines whose width, measured as the integrated density across the line, is around 1 pixel are left untouched to prevent wiggling.

### 4.13 Pixel-art contour restoration

The shape is determined by the DCCI field (45° · 2:1 staircases become straight lines), and the color of each subsample is fixed to whichever of the 4 original colors of the original 2×2 cell it belongs to is closest to the field value. Each output pixel averages 4×4 subsamples, antialiasing only the contours, so new colors appear only at contour boundaries. If the 4 colors of a cell are the same, a fast path skips it.

### 4.14 White balance consensus

「Color auto」 removes saturated (0.95 or more) and nearly black (0.004 or less) pixels from the analysis image (linear light) and estimates the illuminant color with three estimators.

```math
e^{\mathrm{sog}}_c = \Big(\tfrac1n \sum f_c^{6}\Big)^{1/6},\qquad
e^{\mathrm{ge}}_c = \Big(\tfrac1n \sum |\nabla (G \ast f_c)|^{6}\Big)^{1/6},\qquad
e^{\mathrm{wp}}_c = Q_{0.99}(f_c)
```

These are shades of gray (mean), gray edge (edges) and white patch (bright areas, 99th percentile). $`G`$ is a $`[1,4,6,4,1]/16`$ smoothing. The strength $`a`$ is set from the angle $`\theta`$ each estimate makes with neutral $`(1,1,1)`$.

```math
a =
\begin{cases}
0 & \theta_{\min} < 3^\circ \ \text{or}\ \theta_{\min} > 28^\circ \ \text{or}\ \theta_{\max} - \theta_{\min} > 10^\circ \\[2pt]
\min\!\big(1,\ \theta_{\min} / \theta_{\mathrm{sog}}\big) \cdot h,\quad h = \begin{cases} \tfrac12 & \theta_{\mathrm{wp}} < 0.8\,\theta_{\mathrm{sog}} \\ 1 & \text{otherwise} \end{cases} & \text{otherwise}
\end{cases}
```

The three conditions are, in order, no cast, a scene's own color hard to attribute to lighting, and mixed lighting. If the bright areas are tinted less than the mean, the subject's color is taken to have pulled the mean, and only half is corrected. The strength is rounded to steps of 0.05. During processing, channel gains are computed from at most 150,000 pixels excluding semi-transparent (alpha under 0.5), saturated and nearly black pixels, normalized to preserve overall luminance ($`0.2126R + 0.7152G + 0.0722B`$), blended as $`1 + (g - 1)a`$, and then clipped to 0.55–1.8.

### 4.15 9-class classifier

Multinomial logistic regression is applied to $`\mathbf z`$, the 27-dimensional features $`\mathbf x`$ standardized by the training mean and standard deviation.

```math
P(k \mid \mathbf x) = \frac{\exp(\mathbf w_k^{\top} \mathbf z + b_k)}{\sum_j \exp(\mathbf w_j^{\top} \mathbf z + b_j)}
```

Since the number of samples differs by class, class-balancing weights were used, and the L2-regularized cross-entropy was minimized with L-BFGS-B. Features affected by JPEG quality (single-color blocks, noise-free blocks, noise floor, smooth blocks) are multiplied by a quality reliability $`r = \mathrm{clip}((q - 50)/40,\ 0.05,\ 1)`$. The reasons for the decision are the per-feature contributions $`z_j (w_{k_1 j} - w_{k_2 j})`$ to the logit difference between first place $`k_1`$ and second place $`k_2`$, in descending order.

In v1.4.0 the 9-class decision is still made by this classifier as is. A separate classifier produces the fine 12 classes and the weight group from the same 27 features, and its result is not used for the 9-class decision ([4.26](#426-fine-12-class-and-group-classifier)).

### 4.16 Rendering budget

For scale $`L`$, original pixel count $`n_0`$ and result pixel count $`N`$, the peak memory of each stage is estimated as follows (bytes).

```math
\begin{aligned}
M_{\mathrm{prep}} &= \max\big(32\,n_0,\ \ 4 c\, n_0 + 32\, n_0 s_k^2\big) && \text{source preparation, staged upscaling intermediate stages} \\
M_{\mathrm{cnn}} &= n_w \left(\frac{T}{\min(L, 4)} + 48\right)^2 \big(400 + 210\,[n_d > 1]\big)\big(1 + 0.25\,[c = 4]\big) && \text{working planes of learned restoration (0 for other kernels)} \\
M_{\mathrm{fixed}} &= M_{\mathrm{other}} + M_{\mathrm{src}}^{1} + M_{\mathrm{keep}} + n_w (T + 64 + 2t + 2p)^2 \big(48 + 24[t > 0] + [p > 0]\,(32 + 16[c = 4] + 32[\text{learned restoration}])\big) + M_{\mathrm{cnn}} + 1.5\,W \max(4T, 1024) + 1.1\,\rho\, c\, b\, N && \text{other originals · prepared originals, remaining planes, worker tiles, learned restoration, save bands, compressed PNG} \\
\text{guaranteed} &\iff M_{\mathrm{other}} + M_{\mathrm{src}}^{2} + M_{\mathrm{prep}} \le 0.8B \ \wedge\ 0.8B - M_{\mathrm{fixed}} \ge 4 \min\big(N, \max(4 \times 10^6, 2WT)\big)
\end{aligned}
```

$`c`$ is the number of channels, $`s_k`$ the intermediate scale of staged upscaling, $`n_w`$ the number of workers, $`T`$ the tile size, $`t`$ the result margin of texture revival (0 when off), $`W`$ the result width, and $`B`$ the memory budget. $`M_{\mathrm{src}}^{2}`$ is all the other prepared originals left in the cache (both remain while a new one is being prepared), and $`M_{\mathrm{src}}^{1}`$ is the most recent one of them (only one remains once the new one is inserted).

When the kernel is learned restoration, the network's working planes $`M_{\mathrm{cnn}}`$ are counted in addition for each worker ([4.22](#422-learned-restoration-small-convolutional-network)). The side of the original patch the network sees for one tile is taken as $`T / \min(L, 4) + 48`$ pixels (48 is a margin of 24 pixels on each side). The 400 B per original pixel is two sets of 48-channel feature planes (48 × 4 B × 2) plus the share of the input and the result. With direction averaging (number of directions $`n_d > 1`$, [4.23](#423-direction-averaging)), the flipped input and the accumulating planes are needed as well, so it is counted as 610 B. With alpha ($`c = 4`$) it is counted at 1.25 times. When learned restoration is used under 「Perceptual」, 32 B is added to the bytes per pixel of the worker tile for the double-precision planes of cell-grid removal ([4.25](#425-cell-grid-removal)) (the $`32[\text{learned restoration}]`$ term in the formula above).

$`b`$ is bytes per channel (1 for 8 bits, 2 for 16 bits), and $`\rho`$ is the maximum compression ratio of the saved PNG. It was measured with the app's encoder by upscaling the 47 images of `data/big` at 1.1 · 1.25 · 1.5 · 2 · 3 · 4×. At 2× and above it is the larger of the case using only presets and the case also using 「Auto」's large-scale restoration search values (`AUTO_BIG`); below 2× search values are not used, so presets only. The results of learned restoration are not measured separately and use the same values (`research/budget/png_ratio.js`, `research/results/png_ratio.json`). The larger value of the two measured scales bracketing the result scale is used (the 4× value for 4× and above). An area scale of 1.25× is also 1.12× in width and height, so it is within the measured range, and below 1.1× it is counted at uncompressed size. $`p`$ is the result margin of 「Perceptual」 (the two blurs and the neighborhood minimum/maximum), and it is 0 for 「Accuracy」 or when the perceptual strength is 0%. When the 「Perceptual」 processing is applied, 32 B more per pixel of the worker tile is counted, and with alpha ($`c = 4`$) another 16 B. The compression ratio was also measured with 「Perceptual」 (strength up to 150%, texture off and on), and the larger value of the two goals is used (`research/results/png_ratio_pop.json`).

| Scale | 8-bit, texture off | 8-bit, texture on | 16-bit, texture off | 16-bit, texture on |
|---|---|---|---|---|
| 1.1× | 0.721 | 0.767 | 0.928 | 0.933 |
| 1.25× | 0.686 | 0.766 | 0.913 | 0.928 |
| 1.5× | 0.650 | 0.760 | 0.898 | 0.926 |
| 2× | 0.688 | 0.790 | 0.876 | 0.933 |
| 3× | 0.615 | 0.751 | 0.842 | 0.931 |
| 4× and above | 0.562 | 0.731 | 0.817 | 0.934 |

8-bit values are with dither on, and texture on is the larger of 25% and 100%. The last term is the cache of two tile rows (at least 4 megapixels) needed for saving. The memory budget $`B`$ is 15% of `navigator.deviceMemory` (400–1500 MB); if unavailable, 50% of the JS heap limit (at most 1500 MB); and if that is also unavailable, 600 MB. On mobile it is 12% (at most 400 MB, 180 MB if unavailable).

### 4.17 8-bit dither

Interleaved gradient noise (IGN, Jimenez 2014), determined only by the result coordinates $`(X, Y)`$, is added to the continuous sRGB value $`s = 255\,\mathrm{srgb}(v)`$ just before rounding.

```math
\nu(X, Y) = \mathrm{frac}\!\big(52.9829189 \cdot \mathrm{frac}(0.06711056\,X + 0.00583715\,Y)\big) - \tfrac12,\qquad
b = \big\lfloor s + \tfrac12 + 0.98\,\nu \big\rfloor
```

The amplitude is ±0.49 levels, so values with $`|s - k| < 0.01`$ (an exact code value $`k`$) stay $`k`$. The continuous sRGB value is obtained by interpolating the 16-bit encoder's $`\sqrt v`$-axis table, with interpolation error of at most 0.002 levels. The same $`\nu`$ is used for the three channels, and alpha is not dithered.

### 4.18 Texture revival

From the gamma-approximated brightness $`Y = \sqrt{\ell}`$, $`\ell = 0.2126R + 0.7152G + 0.0722B`$ of the original (linear light, premultiplied), the local strength of the second-finest band and the edge mask are measured.

```math
a = \mathrm{erode}_{5\times5}\!\left(\sqrt{G_{1.5} \ast (G_1 \ast Y - G_2 \ast Y)^2}\right),\qquad
m = \big(1 - c^2\big)^2,\quad c = \frac{\sqrt{(J_{xx} - J_{yy})^2 + 4J_{xy}^2}}{J_{xx} + J_{yy}}
```

$`G_\sigma`$ is a Gaussian, $`J = G_{1.5} \ast (\nabla Y \nabla Y^{\top})`$ is the structure tensor, and $`c`$ is the coherence. The 5×5 minimum (erosion) removes the strength of narrow strong structures such as edges, thin lines and corners, and keeps only widely spread texture. $`m`$ approaches 0 at edges running in one direction.

At the result resolution (scale $`L`$), unit-variance noise keeping only the band above the original's Nyquist is created. $`h(X,Y,s)`$ is an integer hash mapped to [0, 1).

```math
n = \sqrt3\Big(\textstyle\sum_{s=1}^{4} h(X, Y, s) - 2\Big),\qquad
\eta = \frac{n - G_{0.375L} \ast n}{\sqrt{1 - 2k_0^2 + (\sum_i k_i^2)^2}}
```

$`k_i`$ is the 1-D Gaussian kernel, and the denominator makes the variance of this difference exactly 1. $`\sigma = 0.375L`$ is the value whose response halves at the original's Nyquist. From the target variance and the variance of the same band already present in the result, only the missing share is added.

```math
T = \big(\alpha\, C\, \sqrt{\log_2 L}\; a\, m\big)^2,\qquad
E = G_{0.5L} \ast \big(Y_U - G_{0.375L} \ast Y_U\big)^2,\qquad
\Delta = \mathrm{clip}\!\big(\sqrt{\max(0, T - E)}\;\eta,\ \pm 0.4\,Y_U\big)
```

$`\alpha`$ is the strength slider, $`C = 6.256`$ is a constant fitted by measurement ([9.8](#98-texture-revival)), and $`Y_U`$ is the gamma-approximated brightness of the result. Finally, the three channels (premultiplied) are multiplied by the same ratio $`f = \big((Y_U + \Delta)/Y_U\big)^2`$, keeping hue and alpha unchanged. When brightening ($`f > 1`$), it is reduced to $`f \le \max\!\big(1,\ \min(1, A) / \max(R, G, B)\big)`$ so that the largest channel does not exceed its upper bound (alpha, or 1 if opaque). Otherwise, in bright, highly saturated colors only one channel gets clipped and the hue changes (e.g. 250·127·73 became 255·130·76; fixed in v1.1.1). The noise, the original statistics and the result energy window are all determined in global coordinates and correspondingly larger margins are computed, so the result is the same regardless of tiles.

### 4.19 Gamut detection and the Display P3 profile

The primaries matrix $`(\mathbf r, \mathbf g, \mathbf b)`$ (XYZ relative to D50) of an ICC profile is compared with sRGB's values, and if even one component differs by more than 0.02, it is treated as wide gamut. LUT profiles without a matrix are judged by their description string (P3, Adobe, 2020, ProPhoto). PNG cICP and AVIF nclx are treated as wide if the primaries code is not 1 (BT.709 = sRGB) or 2 (unspecified). For AVIF · HEIF, `pitm` (primary item) of the `meta` box and `ipma` (item ↔ property index) · `ipco` (properties) inside `iprp` are read, and only the `colr` associated with the primary image is considered. Even if a thumbnail's or auxiliary image's `colr` comes first, the primary image is what counts. If this structure cannot be read, the first `colr` found is used.

The Display P3 profile attached when saving is generated by the app itself (ICC v4.3, 532 bytes). The primaries are obtained by deriving the RGB→XYZ matrix from the P3 chromaticity coordinates (0.680, 0.320), (0.265, 0.690), (0.150, 0.060) and the D65 white, then adapting to D50 with the Bradford transform.

```math
\mathbf r = (0.515119,\ 0.241189,\ -0.001050),\quad
\mathbf g = (0.291978,\ 0.692244,\ 0.041879),\quad
\mathbf b = (0.157103,\ 0.066567,\ 0.784071)
```

The curve is the same parametric curve as sRGB (type 3: $`\gamma = 2.4`$, $`a = 1/1.055`$, $`b = 0.055/1.055`$, $`c = 1/12.92`$, $`d = 0.04045`$). These values match the primaries of Apple's Display P3 profile within $`10^{-5}`$.

### 4.20 Metrics

```math
\mathrm{PSNR} = 10 \log_{10} \frac{255^2}{\frac{1}{3n}\sum (U - I_{\mathrm{gt}})^2},\qquad
E_{\mathrm{dir}} = \frac{\sum_p m_p\, \arccos\!\big(|\hat{\mathbf g}^{U}_p \cdot \hat{\mathbf g}^{\mathrm{gt}}_p|\big)}{\sum_p m_p}\quad (m_p \ge 80)
```

$`E_{\mathrm{dir}}`$ is the edge direction error. At strong edges of the original (Sobel magnitude 80 or more, a step of about 20 levels), the angle by which the gradient directions of the result and the original disagree is averaged, weighted by edge strength. Staircases push gradient directions toward the axes and increase it. SSIM uses the definition of Wang et al. (2004).

### 4.21 Perceived sharpness

In 「Perceptual」 mode, two bands are added to the result luminance $`Y`$ ($`\sqrt{\ell}`$ in linear light, $`\ell`$ for gamma values; $`\ell`$ is the luminance of the channels clipped to 0–cap). $`L`$ is the scale, $`G_\sigma`$ a Gaussian (three-box approximation), and $`a`$ the perceptual strength.

```math
d_1 = Y - G_{0.5L}Y,\qquad d_2 = G_{0.5L}Y - G_{2L}Y,\qquad
\tilde d = d\,\frac{d^2}{d^2+\tau^2}\quad(\tau = 0.004)
```

```math
\Delta = a\Big(k_1\,\tilde d_1 + k_2\,\frac{\tilde d_2}{1+|\tilde d_2|/c_2}\Big),\qquad
Y' = Y + \Delta\,\frac{h}{h+|\Delta|},\qquad
h = \begin{cases}\max_{\mathcal N}Y - Y & \Delta>0\\ Y-\min_{\mathcal N}Y & \Delta\le 0\end{cases}
```

$`d_1`$ is the edge slope near the source Nyquist frequency, $`d_2`$ the local contrast at the scale of 1–4 source pixels. $`\tilde d`$ is a threshold of the same form as the unsharp mask, so small amplitudes such as noise and JPEG traces are hardly raised. Local contrast is raised less as its amplitude grows ($`c_2 = 0.05`$), leaving already clear contrast as it is and bringing out buried contrast. $`\mathcal N`$ is a square neighborhood of radius $`\mathrm{round}(0.75L)`$ (inside the image only), and $`h`$ the room left to the neighborhood minimum or maximum. $`\Delta\,h/(h+|\Delta|)`$ only approaches that room smoothly and never crosses it, so no new extrema (halos) appear, and since values do not stick to the bound, surfaces do not clump (posterize). A first version clipped exactly to the neighborhood range; surfaces clumped and looked like an oil painting, so it was changed. The new luminance is applied as a ratio $`s = Y'/Y`$ ($`s^2`$ in linear light) multiplied equally into the three premultiplied color channels, so hue, gray and alpha are kept; when brightening, the ratio is reduced so the largest channel stays under the cap (the same handling as texture revival). With alpha, luminance is measured on the un-premultiplied color, the blurs are opacity-weighted averages, and nearly transparent pixels (alpha below 2%) are left out of the neighborhood minimum/maximum, so a boundary where only opacity changes while the color stays the same gets no fringe.

$`k_1 = 0.5`$ and $`k_2 = 1.5`$ were chosen on the exploration images. The 16 combinations $`k_1 \in \{0.5, 1, 2, 3\}`$ × $`k_2 \in \{0, 0.5, 1, 1.5\}`$ were measured on 22 images × 3 conditions (4× clean, 4× degraded, 8× degraded; 66 cases), comparing the median log error $`|\ln A| + |\ln C|`$ of edge slope $`A`$ and local contrast $`C`$ against the ground truth. $`A`$ is the ratio of slopes measured at ground-truth edges (top 10% of slope) after blurring both with $`\sigma = 0.5L`$; $`C`$ is the RMS ratio of the $`G_{0.5L}-G_{2L}`$ band. All 16 had a smaller error than 「Accuracy」 (0.418), from 0.343 to 0.410; among them the one adding the least halo and flat-area noise was chosen (error 0.357, halo +0.20 levels, flat-area noise ×1.14, SSIM +0.004). The results are in `research/results/pop_grid.json`.

The perceptual strength $`a`$ ranges over 0–1.5 (0–150% on screen). With $`a = 0`$ this processing is not applied, so the result is the same as 「Accuracy」. Presets do not change $`a`$. 「Auto」 sets $`a`$ to the value decided in the perceptual panel (`AUTO_POP`) only when the goal is 「Perceptual」 and it has picked learned restoration ([4.27](#427-learned-restoration-adoption-by-auto-and-the-perceptual-setup)).

### 4.22 Learned restoration (small convolutional network)

When the kernel is learned restoration, the result of a small convolutional network is put in the place of interpolation. The network works at the original resolution and enlarges only in its last layer (Dong et al. 2016, Shi et al. 2016). The input $`x`$ is the 3 channels of the original's sRGB values, and JPEG weights additionally receive a quality plane $`(q - 50)/50`$ as a fourth channel ($`q`$ is the file's estimated JPEG quality clipped into the trained range 55–98). Six rounds of 3×3 convolution and PReLU (He et al. 2015) build 48-channel features, and a final 3×3 convolution outputs $`3s^2`$ channels. $`s`$ is the network's scale (2 or 4).

```math
h^{(0)} = x,\qquad
h^{(l+1)} = \mathrm{PReLU}\big(W^{(l)} \ast h^{(l)} + b^{(l)}\big)\ \ (l = 0, \ldots, 5),\qquad
y = W^{(6)} \ast h^{(6)} + b^{(6)},\qquad
\mathrm{PReLU}(v_k) =
\begin{cases}
v_k & v_k > 0 \\
a_k v_k & \text{otherwise}
\end{cases}
```

$`W^{(l)}`$ are the weights of the 3×3 convolutions, $`b^{(l)}`$ the biases, and $`a_k`$ the negative-side slope learned per channel. The channels of the last layer are spread over the $`s \times s`$ positions inside the cell (the square that one original pixel occupies) (pixel shuffle, Shi et al. 2016), and the input enlarged by nearest neighbor is added.

```math
U_c(sX + i,\ sY + j) = x_c(X, Y) + y_{c s^2 + j s + i}(X, Y),\qquad 0 \le i, j < s,\quad c \in \{0, 1, 2\}
```

$`i`$ is the horizontal position inside the cell and $`j`$ the vertical position. The network learns only the difference to be added to an image that copies the input as is. Values are handled in the sRGB domain. Working-space values (linear if in linear light) are converted to sRGB and fed in, and the result is clipped to [0, 1] and then converted back to working-space values. With seven convolution layers, the receptive field is $`R = 7`$. One result pixel is determined only by the $`15 \times 15`$ original pixels around its cell. The 4× clean-image model has 126,336 weights (505 KB as float32), and the 2× models have 110,748 because their last layer is smaller. The JPEG models have 432 more for the quality plane (`research/results/cnn`).

**Order of computation.** The value of one output channel starts from the bias and goes through the taps in the order vertical → horizontal → input channel, doing one float32 multiplication and one float32 addition per tap. Fused multiply-add is not used. The WebAssembly SIMD version (`research/wasm/conv.c`) only packs four output channels into one vector, and the order of additions for each channel is the same. So it is bit-for-bit identical to the JS version, and the results of workers, the main thread and saving are the same. In environments that cannot use WebAssembly the result is the same too, only slower ([9.1](#91-invariants)).

**Borders.** At the image border the edge pixels are replicated outward by $`R`$ pixels, and unpadded convolutions are run. Each layer shrinks every side by 1 pixel, leaving exactly the size needed. Whichever tile computes it, the same pixel sees the same input, so tile seams are 0.

**Training.** It is trained in the sRGB domain with the Charbonnier loss (Charbonnier et al. 1994; the mean of $`\sqrt{d^2 + 10^{-6}}`$, where $`d`$ is the difference from the ground truth), switching to the L2 loss for the last 15%. Inputs are made in two ways. For clean images (c), the ground truth is downscaled by area averaging in linear light. For JPEG (q), the area average is followed by blur ($`\sigma`$ 0–0.9) and JPEG compression (quality 55–98), and that quality is fed in as the quality plane. Only CC0 and public-domain material was used, and 12% of the originals were set aside for validation ([9.11](#911-learned-restoration-real-image-benchmark)).

**Choosing the model.** The key of one set of weights (a model) is weight group (g general · text · vector · manga) + network scale (2 · 4) + input (c · q). v1.4.0 ships four sets of general weights (g2c · g2q · g4c · g4q). The choice has three steps (`cnnKeyFor`). First the weights matching the input are chosen (q for a JPEG file, otherwise c), because clean-image weights applied to JPEG input take the compression artifacts for detail and sharpen them ([9.12](#912-learned-restoration-design-choices)). Next the smallest network at or above the target scale is chosen (the 4× network above 4×). Finally, if there are no weights for the chosen group, the general weights are used.

**Other scales.** If the network's scale is larger than the target, the network's result is reduced by area averaging in the working space (linear light). 3× is the result of the 4× network, and 1.5× the result of the 2× network, reduced to 3/4. If the target exceeds 4×, the 4× result is enlarged the rest of the way with Catmull–Rom (6× · 8× · 12×). There is no dedicated 3× network. The measurement of 3× made by reducing the result of the 4× network is in [9.12](#912-learned-restoration-design-choices).

**Alpha.** The other stages handle premultiplied color, but the network is fed straight color and alpha separately. Straight color is premultiplied color divided by alpha. Transparent areas (alpha below 24/255) are filled by spreading the surrounding colors up to $`R + 3 = 10`$ pixels. Faint areas with no denser color within that distance (soft glows and shadows) have nothing to borrow, so they keep their own color, which is then spread $`R = 7`$ pixels into the transparent side. This keeps the meaningless color on the transparent side (usually black) from entering the receptive field and creating an edge. The alpha plane is fed to the network as a single gray image, and the mean of the three result channels is used. The color given by the network is multiplied by the alpha given by the network and passed on to the later stages. The network is nonlinear, so if premultiplied color is fed in as is, the edges of color and alpha are sharpened differently and the color of semi-transparent boundaries is distorted. On the semi-transparent boundary of a single-color shape, premultiplied input was off by 44 levels and straight-color input by 0 levels.

**Stages after the network.** The preset 「Learned restoration · small neural network」 turns off consistency, cell range, sharpening and smoothing altogether, because applying them after the network made the result worse ([9.12](#912-learned-restoration-design-choices)). It is not used together with staged upscaling, because the network sees the original-resolution input in one go.

### 4.23 Direction averaging

Direction averaging feeds the input to the network several times, flipped or transposed, puts the results back in place and averages them (Timofte et al. 2016). $`f`$ is the network of [4.22](#422-learned-restoration-small-convolutional-network), and $`g_k`$ are the eight combinations of flips and transposition. Bit 1 of $`k`$ is a horizontal flip, 2 a vertical flip, and 4 transposition.

```math
\bar y = \frac1N \sum_{k=0}^{N-1} g_k^{-1}\Big(f\big(g_k\,x\big)\Big),\qquad N \in \{1, 4, 8\}
```

$`N = 4`$ is the four flips, and $`N = 8`$ the eight that also use transposition. The default is 8 directions. The values added are the network outputs before clipping to [0, 1], and one float32 addition is done for each in the order $`k = 0, 1, \ldots, N - 1`$. The divisor is a power of two, so the average is exact. Since the order is fixed, the results of the WebAssembly and JS versions, and of workers and the main thread, are the same. In every direction a result pixel is still determined only by the surrounding 15×15 original pixels, so tile seams are 0 as well.

The network is not built to be symmetric under flips and transposition. So it errs a little differently in each direction even on the same image. Writing $`e_k`$ for the amount by which the result of direction $`k`$ deviates from the ground truth and $`\bar e`$ for their mean, the squared error of the averaged result is as follows.

```math
\|\bar e\|^2 = \frac1N \sum_{k} \|e_k\|^2 - \frac1N \sum_{k} \|e_k - \bar e\|^2
```

The first term is the mean of the per-direction squared errors, and the second is how far the per-direction errors spread from one another. The part that errs differently in each direction cancels out, and only the error common to all directions remains.

Comparing the shipped 4× JPEG model (g4q) with 1 direction on the 62 validation patches of 4× JPEG input, 4 directions gain +0.206 dB on average (62/62) and 8 directions +0.252 dB (62/62) (`research/results/bench2/score_f_g4q_t1.jsonl` · `score_f_g4q_t4.jsonl` · `score_f_g4q_c48l5.jsonl`). With 8 directions SSIM is +0.006 and the edge direction error −1.06° (20.43° → 19.36°). The computation time grows with the number of directions. The number of directions is a setting the user decides, and presets and 「Auto」 do not change it.

### 4.24 Gray matching

The network was trained on color images, so even for gray input (pixels whose three channels have the same value) it gives slightly different values per channel. Gray matching turns the result of cells whose receptive field is entirely gray back to gray.

The condition is that the cell's receptive field, that is, the surrounding $`(2R + 1)^2 = 15 \times 15`$ original pixels, is entirely gray. In such a cell, for each result pixel the three channels are clipped to [0, 1] and then replaced by their single mean. $`y_c`$ is channel $`c`$ of the network output after direction averaging, and $`x`$ is the input value of that cell.

```math
v_c = \mathrm{clip}\big(y_c + x,\ 0,\ 1\big),\qquad
u = \tfrac13 \sum_c v_c
```

All three channels of the result are set to $`u`$.

If the receptive field holds no grounds for color, the ground truth is taken to be gray too. When the ground truth is a gray $`g`$, the value $`u`$, the projection of the clipped values onto the gray axis, does not increase the error against the ground truth.

```math
\sum_c (v_c - g)^2 = \sum_c (v_c - u)^2 + 3\,(u - g)^2 \ \ge\ 3\,(u - g)^2
```

The decision looks only at the input at absolute coordinates, so it is the same however the tiles are cut. A cell whose receptive field is touched by even one colored pixel is left as is. Its place in the order is after direction averaging and before cell-grid removal ([4.25](#425-cell-grid-removal)). The purpose is not PSNR but removing color bleeding. The channel difference of the result for a gray image becomes 0, so the invariant 「Grayscale preserved」(흑백 유지) holds for learned restoration as well ([9.1](#91-invariants)). The measurements of channel difference and PSNR are in [9.13](#913-gray-matching-and-cell-grid-removal).

### 4.25 Cell-grid removal

Viewed at high magnification, the result of learned restoration can show a faint mosaic the size of a cell. This is measured with the grid metric $`G`$.

```math
g(V) = \frac{D_{\mathrm{b}}(V)}{D_{\mathrm{in}}(V)},\qquad
G = \frac{g(U)}{g(I_{\mathrm{gt}})}
```

$`D_{\mathrm{b}}`$ is the mean (absolute) difference of the horizontally and vertically adjacent pixel pairs that cross a cell boundary, and $`D_{\mathrm{in}}`$ is the mean over the pairs inside a cell. It is divided by the same ratio of the ground truth $`I_{\mathrm{gt}}`$ because some images, such as documents and screens, have lines aligned to cell boundaries in the ground truth as well. It is computed per patch and the median is taken. $`G = 1`$ means the same as the ground truth, and a value above 1 means there is a cell-sized mosaic.

This does not come from a lack of training; it is a property of the estimate that minimizes error ([2.10](#210-a-learned-average-is-not-invented-detail)). The grid metric is measured with `research/learn/grid_check.py`, and the values compared with the bicubic and linear least-squares upscalers are in [9.13](#913-gray-matching-and-cell-grid-removal).

**Filter.** A symmetric filter $`K_s`$ with zeros at the components whose period is the network's scale of $`s`$ pixels ($`1/s,\ 2/s,\ \ldots`$ cycles per pixel) is applied horizontally and vertically.

```math
K_s = \mathrm{box}_s \ast \tfrac12[1,\ 1] \ast [-a,\ 1 + 2a,\ {-a}]\ \ (s = 2, 4),\qquad
K_3 = \mathrm{box}_3 \ast \tfrac14[1,\ 2,\ 1] \ast [-a,\ 1 + 2a,\ {-a}]
```

$`\mathrm{box}_s`$ is a box average of length $`s`$, which creates zeros at $`k/s`$. The 3-tap correction $`[-a,\ 1 + 2a,\ {-a}]`$ sums to 1 and makes up for the droop of the passband up to the original's Nyquist. The actual taps are the values of `CNN_DG` (given to six decimal places). The taps for 3× are meant for a 3× network and are not used by the networks shipped in v1.4.0 (2 · 4×).

| Network scale | $`a`$ | Taps |
|---|---|---|
| 2 | 0.386 | −0.096608 · 0.25 · 0.693216 · 0.25 · −0.096608 |
| 3 | 0.820 | −0.068367 · 0.014966 · 0.318367 · 0.470068 · 0.318367 · 0.014966 · −0.068367 |
| 4 | 0.967 | −0.120824 · 0.125 · 0.370824 · 0.25 · 0.370824 · 0.125 · −0.120824 |

**Coring.** The filtered value $`d`$ is not used as is; the removed component $`r`$ is discarded only when it is small. $`o`$ is the network's result after direction averaging and gray matching (sRGB values).

```math
d = K_s \ast o,\qquad r = o - d,\qquad m = \max_c r_c^2,\qquad
u = d + r \left(\frac{m}{m + T^2}\right)^2,\qquad T = \frac{5}{255}
```

A small $`r`$ is taken to be grid and discarded, and a large $`r`$ is taken to be a real edge or stroke and put back. Since $`m`$ is the maximum over the three channels, the three channels are multiplied by the same ratio. $`u`$ is clipped to [0, 1] and then converted back to working-space values. The threshold $`T`$ was chosen as 5 levels on the 62 search patches. On the 62 validation patches of 4× JPEG input (8-direction results), $`G`$ goes down from 1.42 to 1.15, below bicubic (1.18), and PSNR is −0.02 dB (values measured with the 4× JPEG weights of the time when cell-grid removal was designed). The case of using $`d`$ as is without coring and the values per threshold are in [9.13](#913-gray-matching-and-cell-grid-removal).

**When it is used.** It is applied only when the goal is 「Perceptual」 and the perceptual strength is above 0 (`cfg.cnn.dg`). Under 「Accuracy」 the network's result is kept as is. The computation is done once, in double precision, in the sRGB domain where the network works. A margin of the filter's half-width is computed in addition, and a result pixel is determined only by the network outputs at absolute coordinates, so it is independent of tiles. The area averaging and Catmull–Rom that match other scales come after this.

### 4.26 Fine 12-class and group classifier

One more multinomial logistic regression of the same form as in [4.15](#415-9-class-classifier) is applied to the same 27 features as the 9-class classifier (`AUTO_FINE`). Standardization is done separately, with this classifier's own training mean and standard deviation. The classes are the fine 12 classes.

| Fine 12 classes | As one of the 9 classes | Weight group |
|---|---|---|
| Recent photo | Photo | Natural images |
| Old photo | Photo | Natural images |
| Painting | Painting | Natural images |
| Woodblock print · printed picture | Illustration | Natural images |
| Drawing · print | Line art | Natural images |
| Vector illustration | Illustration | Vector graphics |
| Vector line art | Line art | Vector graphics |
| Logo | Logo | Vector graphics |
| Pixel | Pixel art | Vector graphics |
| Document | Document | Text and screens |
| UI | UI | Text and screens |
| Comic | Comic | Comics |

The probability of weight group $`r`$ is the sum of the probabilities of the fine classes in that group. The group with the largest probability is the image's group, and that probability is the confidence.

```math
P(r) = \sum_{k \in r} P(k \mid \mathbf x),\qquad
\text{confidence} = \max_r P(r)
```

The fine classes are not used directly but summed into groups because where this classifier goes wrong is almost always inside the same group (vector illustration ↔ vector line art ↔ logo, painting ↔ woodblock print ↔ drawing). The group is used only to choose the specialist weights of learned restoration and the perceptual setup ([4.27](#427-learned-restoration-adoption-by-auto-and-the-perceptual-setup)). If the confidence is below 0.7 (`AUTO_ROUTE_MIN`), the general weights and the overall (all) setup are used. An image that the 9-class classifier has confirmed as pixel art by structure is put in the vector graphics group with confidence 1.

This classifier is not used for the 9-class decision (`AUTO_FLAGS.fine9` off). The presets and search values are tuned to the old classifier's decisions, so changing only the decision made the engine path worse. In the on-screen 「Auto」 note it appears in two ways. 「Fine class: …」 is written only when the top fine class lies within the same kind as the 9-class decision (the fine classes of photo · illustration · line art). 「Group: … %」 is the group and its confidence, and it is not written for images confirmed as pixel art. The cross-validation numbers and the measurement with the 9-class decision changed are in [9.14](#914-fine-class-and-group-classifier).

### 4.27 Learned-restoration adoption by 「Auto」 and the perceptual setup

After settling the preset and the measured adjustments, 「Auto」 switches to learned restoration if the image's entry is in the adoption table `AUTO_CNN`. The key of an entry is the kind assigned by the 9-class classifier + the width/height scale (2 · 3 · 4 · 6 · 8) + the input (c clean image · q JPEG file). The table lists only the entries that passed the adoption rule against the previous 「Auto」 on the validation patches of the real-image benchmark.

```math
\text{adopted} \iff \bar\Delta_{\mathrm{PSNR}} > 0 \ \wedge\ n_{+} \ge \tfrac23\,n \ \wedge\ \bar\Delta_{\mathrm{SSIM}} \ge -0.003 \ \wedge\ \bar E_{\mathrm{dir}} \le 1.1\,\bar E_{\mathrm{dir}}^{\text{previous}}
```

$`\bar\Delta_{\mathrm{PSNR}}`$ is the mean of the per-patch PSNR differences, $`n_{+}`$ the number of patches that improved, and $`n`$ the number of patches of that entry. $`\bar\Delta_{\mathrm{SSIM}}`$ is the difference of the mean SSIM, and $`\bar E_{\mathrm{dir}}`$ the mean edge direction error ([4.20](#420-metrics)). The patches of an entry are the validation patches that the app's classifier saw as that kind. If there are fewer than 3 such patches, the decision is made on the validation patches whose source is of that kind (`research/learn/make_auto_table.py`).

The shipped table has 69 entries. For 2 · 3 · 4× of the eight kinds (photo · illustration · painting · comic · line art · document · UI · logo), all 48 entries of clean input and JPEG input passed. For 6 · 8× there are the 20 entries of photo · illustration · painting · line art · logo and 1 entry for document at 6× with JPEG input. The 6 · 8× entries of comic · UI and the remaining 6 · 8× entries of document have no validation patches and were not included. 12× was not validated and is not used (`research/results/bench2/final_report.md`, [9.11](#911-learned-restoration-real-image-benchmark)).

**Once more on the image.** Even for an entry in the table, a clean image is measured again on that image. The center of the image is shrunk by the scale with area averaging, restored with both settings and compared against the original, and it switches only when $`\mathrm{PSNR}_{\text{learned restoration}} > \mathrm{PSNR}_{\text{current settings}}`$. The current settings are the settings after the engine side has been fully decided (the large-scale restoration search values, or directional smoothing and staged upscaling as measured on that image). If the image is too small to measure, the table is followed. For a JPEG file this measurement cannot assess the JPEG weights, because the shrunk image has no JPEG artifacts. So a JPEG file follows the table, and when it switches to learned restoration, the measurements of directional smoothing and staged upscaling are skipped.

**When it is not used.** The clean-image weights are used only for lossless formats (PNG · BMP · GIF). Lossy-compressed WebP · AVIF · HEIC carry compression artifacts, and there are no weights trained on those artifacts. The clean-image weights take those artifacts for detail and sharpen them. So for such files 「Auto」 uses the old path. Choosing learned restoration directly as the kernel is not blocked. Under auto scale it does not switch either when rendering is not guaranteed with the learned restoration settings ([4.16](#416-rendering-budget)).

**Specialist weights.** The key of the table `AUTO_CNN_SPEC` is weight group + scale + input. An entry is listed only when, on the validation patches judged to belong to that group (confidence 0.7 or more), the specialist weights beat the general weights by the same adoption rule ([4.26](#426-fine-12-class-and-group-classifier)). v1.4.0 ships no specialist weights and this table is empty. So 「Auto」 always picks the general weights.

**Perceptual setup.** Only when the goal is 「Perceptual」 and learned restoration was settled on, 「Auto」 sets the perceptual strength $`a`$ to the value in `AUTO_POP` ([4.21](#421-perceived-sharpness)). The values per weight group are natural images 0 · vector graphics 0 · text and screens 0 · comics 0.5, and if the confidence is below 0.7 it is the 0 of the overall (all) setup. A strength of 0 means that neither the perceptual processing nor cell-grid removal is applied and the result of learned restoration is used as is. On an image for which learned restoration ended up not being used, the strength set by the user is left as is. The value is the strength of the candidate with the highest corrected vote share in each group, with the votes of the 42 judges of rounds 2 and 3 of the perceptual panel on 4× clean input pooled (`research/results/pop_panel4/pooled23.json`, [9.15](#915-perceptual-panel)).

### 4.28 Soft-source detection and restoration

**Shrinking.** The pixel $`o`$ of an axis of length $`n`$ shrunk to $`1/r`$ is the area average of the original interval $`[or, (o+1)r)`$. When the end of the interval passes through the middle of a pixel, that pixel is weighted by the length of the overlap.

```math
d[o] = \frac{1}{r} \sum_{i} w_{o,i}\, s\big[\min(i, n-1)\big], \qquad w_{o,i} = \max\big(0,\ \min(i+1,\ (o+1)r) - \max(i,\ or)\big)
```

$`w_{o,i}`$ is the length over which the original pixel $`i`$ overlaps that interval. The shrunk length $`m`$ is $`2\lceil n/3 \rceil`$ for $`r = 1.5`$ and $`\lceil n/r \rceil`$ for the others. Since $`m \cdot r \ge n`$ and $`m`$ is an integer, restoring gives exactly $`r`$ times, and there is no interpolation to fit the size again. It is applied separately to width and height (`softWeights1D`, `softShrinkPlane`). The computation is done in the working space (linear light if 「Compute in linear light」 is on).

**Path.** Let $`L`$ be the width/height scale. Then

```math
\text{in one pass} \iff \text{kernel} = \text{learned restoration} \ \wedge\ L > 1 \ \wedge\ L \cdot r \le 4
```

On the one-pass path, learned restoration with scale $`L \cdot r`$ is applied to the shrunk image (the other-scale handling of [4.22](#422-learned-restoration-small-convolutional-network) as is: the 2× network if $`L r \le 2`$, otherwise the 4× network, and area averaging for the remaining difference). Otherwise, only learned restoration with scale $`r`$ is applied to the shrunk image to restore it to the original size, and then the usual computation is done with that result as the original.

**What the detection measures.** 「Auto」 picks 240×240 patches from the image and measures three things. All errors are measured in luminance $`Y = 0.299R + 0.587G + 0.114B`$ (sRGB values). This is because JPEG 4:2:0 stores color at half resolution, so when measured with three channels, a sharp JPEG image was read as soft.

1. **Octave ratio.** The luminance difference between a patch $`P`$ and the patch shrunk to $`1/r`$ ($`D_r`$) and enlarged back $`r`$ times with Catmull–Rom ($`U_r`$). It is measured at $`r`$ = 1.5 · 2 · 3 · 4 · 6 · 8, and the ratio to the neighboring octave is taken.

```math
E_r = \frac{255^2}{N} \sum_{p} \Big( Y\big[U_r D_r P\big](p) - Y[P](p) \Big)^2, \qquad \kappa_r = \frac{E_r}{E_{2r} - E_r} \quad (r = 1.5,\ 2,\ 3,\ 4)
```

2. **Restoration test.** The patch $`D_r P`$ shrunk to $`1/r`$ is shrunk to half again and enlarged 2×. This is done once with Catmull–Rom and once with learned restoration (the 2× network for clean images, 1 direction). Let $`e^{\mathrm{p}}_r`$ and $`e^{\mathrm{c}}_r`$ be the amounts by which the two results deviate from $`D_r P`$. Then

```math
c_r = 10 \log_{10} \frac{\sum e^{\mathrm{p}}_r}{\sum e^{\mathrm{c}}_r} \ \text{dB} \quad (r = 1,\ 1.5,\ 2,\ 3,\ 4), \qquad d_{a,b} = c_a - c_b, \qquad c_{\max} = \max(c_{1.5}, c_2, c_3, c_4)
```

$`c_r`$ is how much better the network restores than interpolation on the image shrunk to that size ($`r = 1`$ is the original as is). For a soft image the network has nothing to do on the original as is ($`c_1`$ is small or negative), and it does its part once the image is shrunk to the size it holds. For textures the network does not know how to restore, such as brush strokes or film grain, $`c_r`$ is small at every size.

3. **Octave ratio of the shrunk patch.** The same ratio is measured once more on the shrunk patch. If it is still soft after shrinking (a gentle blur), the 「For blur · JPEG」 weights are right.

The sums ($`\sum`$) are taken over the chosen patches. The ratio is taken after adding up the errors, not by taking a ratio per patch and averaging, so patches with a lot of detail weigh heavily (`softFeatures`).

**Choosing patches.** The image is divided evenly into at most 12 cells across and down, and only $`E_2`$ and $`E_4`$ are measured first at each position (a few ms per patch, no network). Among the patches whose second-octave energy $`E_4 - E_2`$ is at least 0.5 times the mean of the scanned patches, up to nine are chosen in descending order of $`\kappa_2`$. The aim is to measure the sharpest places of the image. In a photo where only the background is blurred, measuring only the blurred places would lose the detail of the in-focus places.

Patch positions are placed at multiples of 48. The area averaging measured inside a patch starts at the patch's first pixel, whereas the actual shrinking starts at the image's first pixel. At positions that are not common multiples of the measured periods (2 · 3 · 4 · 6 · 8, and the half and ¼ after shrinking), the two grids are offset. An image that was enlarged 2× has $`\kappa_2`$ of around 0.1 if the grid matches, but reads as 0.5–0.9 if it is off by one pixel ([9.16](#916-soft-source-restoration)).

**Rule.** It looks in order (`softDecide`).

1. **Gate.** If $`\kappa_2 \ge 0.6`$ for the sharpest patch, the image is sharp. It ends without running the network.
2. **Tree.** It walks a small decision tree over the collected features (`SOFT_RULE`). $`\ell_r = \log_{10} \kappa_r`$.

| Condition | Action |
|---|---|
| $`d_{1.5,1} \ge 5.77`$, $`\ell_3 < -0.411`$ | ½, for clean images |
| $`d_{1.5,1} \ge 5.77`$, $`\ell_3 \ge -0.411`$ | ½, for blur · JPEG |
| $`d_{1.5,1} < 5.77`$, $`\ell_{1.5} < -0.938`$, $`\ell_2 < -0.896`$ | ½, for blur · JPEG |
| $`d_{1.5,1} < 5.77`$, $`\ell_{1.5} < -0.938`$, $`\ell_2 \ge -0.896`$ | ⅔, for blur · JPEG |
| $`d_{1.5,1} < -4.263`$, $`\ell_{1.5} \ge -0.938`$, $`d_{2,1} < 1.544`$ | ⅔, for blur · JPEG |
| $`d_{1.5,1} < -4.263`$, $`\ell_{1.5} \ge -0.938`$, $`d_{2,1} \ge 1.544`$ | ½, for blur · JPEG |
| $`-4.263 \le d_{1.5,1} < 5.77`$, $`\ell_{1.5} \ge -0.938`$, $`\ell_2 < -1.37`$ | ½, for blur · JPEG |
| $`-4.263 \le d_{1.5,1} < 5.77`$, $`\ell_{1.5} \ge -0.938`$, $`\ell_2 \ge -1.37`$ | off |

3. **Focus check.** Even if the tree says to shrink, it turns off if even one of the chosen patches is sharp (`softFocused`). A sharp patch is one whose second-octave energy is at least 0.5 times the mean, whose $`\kappa_2 \ge 0.3`$, and whose $`c_{\max} - c_1 < 1`$ dB. The collected features can lean toward soft when there are many soft patches, so each patch is checked once more separately.

The rule is learned from simulations with ground truth ([9.16](#916-soft-source-restoration)). The gate, the tree and the focus check are decided together on the same data, so the table is written by a tool (`research/soft/soft_tree.py --write`).

**Range that 「Auto」 turns on.** It measures only when the scale is set (not auto scale), larger than 1×, the short side of the image is at least 240 pixels, and there is no transparency. It turns on only when the width/height scale is 2 and the rule picks ⅔ or ½. An area 4× is 2× in width and height, so it is turned on. At other scales it makes the same detection but does not turn on, and only writes it in the note. The 4× rule did not pass the adoption rule in validation.

---

## 5. The physical world

| Physical phenomenon | Model in Upscaly |
|---|---|
| A sensor pixel sums all the light falling on its area | Downscaling model = linear-light area average $`D`$. The consistency correction target $`DU = I`$, the staged-upscaling measurement and the downscaling of the search data all use this model |
| Blur from lens and scanner optics | Gaussian point spread function (σ 0.45–0.95). Inverted with RL deconvolution |
| Sensor noise strength depends on brightness | Noise spectrum with a gain per brightness bin $`g(I)`$ |
| JPEG rounds DCT coefficients to integers | A quantization interval of width $`q_k`$ per coefficient. The true original lies somewhere within that interval |
| Chroma subsampling (4:2:0) records color at half resolution | Guided filter aligning color boundaries to luminance edges |
| Illuminant color tints even the bright areas | Three-estimator consensus rule |
| Semi-transparent edges mix foreground and background light by area ratio | Premultiplied alpha. The same operations on color and alpha |
| The eye perceives brightness nearly logarithmically | Saving in sRGB; direction and edge decisions on a gamma-luminance guide plane |
| The power spectrum of natural images is roughly $`1/f^2`$ (similar energy per octave) | Texture revival's estimate of the missing octave: original band strength × $`\sqrt{\log_2 L}`$ |
| Film grain is fine particles at random positions | Texture revival is grain matched only to the amount of texture. The position and shape of the texture are not in the original |
| The eye is sensitive to steps (bands) over wide areas and insensitive to very fine noise | 8-bit dither: moves low-frequency quantization error into high-frequency noise |
| Each display and camera has a different range of reproducible colors (gamut) | Reads the original color profile, processes with a P3 canvas · P3 profile, and saves |
| The estimate that minimizes error is the average of the possible ground truths | Learned restoration: the network gives the average of the originals that produce the same input. Unknowable detail is left as the average and not invented |
| The statistics of images stay the same when they are flipped or their rows and columns are swapped | Direction averaging: the image is fed to the network in the 8 flips · transpositions, put back in place and averaged. Errors that differ by direction cancel out |
| A gray scene holds no grounds for color | Gray matching: if the receptive field (the surrounding 15×15 original pixels) is entirely gray, the result is gray too |
| The mean of a cell is determined by observation, and the variation inside the cell is uncertain | Error-minimizing estimation flattens the inside of the cell, so a cell grid remains (the same holds for a linear least-squares upscaler). Cell-grid removal only under 「Perceptual」 |

---

## 6. System

### Files and runtime environment

The whole tool is a single file, `upscaler.html` (about 7,200 lines, about 3 MB including the weights), containing HTML, CSS and JavaScript. There are no external libraries and no server is needed. The four sets of weights of learned restoration and the WebAssembly kernel for its convolutions are also carried inside the file as base64, and it connects to nothing while running. Only the screen font (IBM Plex Sans KR) is fetched from Google Fonts, and if it cannot be fetched, the system font is used. It uses `CompressionStream` for streaming PNG saving, Web Workers for parallel computation and WebAssembly SIMD for the convolutions of learned restoration, and falls back to a slower path for each one that is missing. The JS version used when WebAssembly SIMD is missing is only slower; its result is bit-for-bit identical. If the device is in dark mode, it uses a dark theme. The help, the manual and the developer paper are three separate files, `help.html`, `instruction.html` and `paper.html` (built by `docs/build_docs.py` in the development repository from `docs/help.md`, `docs/instruction.md` and the Korean original of this README, with formulas as MathML). Kept in the same folder as `upscaler.html`, they open from the small 「?」 button at the far right of the top bar.

### Components

| Layer | Main functions | Role |
|---|---|---|
| Color space | `S2L`, `L2S`, `enc16Linear` | sRGB ↔ linear-light tables, 16-bit encoder |
| Engine | `ENGINE_FACTORY`, `PORT` | Pure computation shared by main thread and workers |
| Interpolation | `dcciStageMulti`, `ediUpsample`, `resample2D`, `interpRegion` | DCCI, kernel resampling |
| Learned restoration | `cnnSetModel`, `cnnForward`, `cnnRect0`, `cnnDegrid`, `cnnRegion`, `straightPlanes`, `cnnKeyFor`, `CNN_WASM`, `CNN_MODELS` | Weight registration, convolutional network (WebAssembly SIMD · JS), direction averaging · gray matching, cell-grid removal, scale matching, straight color, model choice |
| Soft source | `softShrink`, `softRestore`, `softItem`, `softMeasure`, `softFeatures`, `softDecide`, `autoSoft`, `SOFT_RULE` | Shrinking to the size the image holds, restoring with the network, detection by 「Auto」 |
| Constraints | `cellRange`, `clampRegion`, `consistencyCorrectPlanar` | Cell range, consistency (Thomas) |
| Restoration | `estimateNoise`, `sdctDenoise`, `qcsLuma`, `guidedFilter`, `restoreTile`, `richardsonLucy`, `denoise`, `deblock` | Noise · JPEG · blur |
| Contours | `edgeField`, `antialiasRegion`, `crispFields`, `steepenRegion`, `pixelTile` | Directional smoothing, redrawing, pixel art |
| Tiles | `renderTile`, `tileJob`, `cropRectFor`, `outMarginFor` | Computing one tile, margin planning |
| Source preparation | `prepareSource`, `dctRestorePool` | Original-resolution corrections, staged upscaling intermediate stages |
| Parallelism | `initPool`, `poolRun`, `runLimited` | Worker pool, queue, limit on concurrent pieces |
| Cache | `tcGet`, `tcPut`, `tcMax`, `srcGet` | Result tile LRU, 2 prepared originals |
| Auto | `analyzeImage`, `autoClassify`, `autoFine`, `AUTO_FINE`, `autoPick`, `AUTO_BIG`, `autoAA`, `autoStage`, `AUTO_CNN`, `autoCnn`, `AUTO_POP`, `applyAutoPop`, `pickAutoScale`, `renderBudget` | Analysis, classification (9 classes, fine classes · groups), settings, learned restoration adoption, perceptual setup, scale |
| Color processing | `estimateWB`, `colorAuto` | White balance |
| 8-bit dither | `ditherTile`, `srgbF` | Coordinate-determined IGN dither |
| Perceptual | `addPop`, `popMargin` | Raising edge slope · local contrast, result margin |
| Texture | `texFields`, `texNoise`, `addTexture`, `texMargin` | Original texture strength, band noise, adding only the missing share |
| Gamut | `P3_OK`, `sniffWideGamut`, `iccIsWide`, `displayP3Icc`, `p3IccpChunk` | Wide-gamut detection, P3 canvas, P3 profile |
| Saving | `createPngEncoder`, `exportPng`, `exportViaCanvas`, `saveAll` | PNG per tile row, batch saving |
| Screen | `render`, `drawTiles`, `detectSubjects` | Comparison view, subject box |

### Data flow and cache

Each image separately holds its source canvas, JPEG grid and quality, noise model (computed once when first needed), subject box and settings. A result carries a snapshot of the settings at the time it was made, so even if settings change later, saving and recomputation produce the same values as that result.

Result tiles are kept in an LRU cache. The cache limit is 60% of the memory budget, and if creating a canvas actually fails, 80% of the cache size at that moment is learned as this device's limit. At a scale chosen by auto scale, the limit is lowered further according to the guarantee conditions. For results that do not fit entirely in the cache, only half the cache is computed first, starting from the center, and the rest is computed when it becomes visible on screen or when saving. Tiles visible on screen but not yet available are filled with an enlargement of the original and their computation is queued in the background.

### Determinism: screen = saved result

The screen, saving and recomputation all use the same `renderTile`. Operations that look at neighbors (interpolation, consistency, unsharp, directional smoothing, redrawing) compute an extra margin of the needed radius and then crop it, and the DCT block grid and direction field are fixed to global coordinates. So the result is the same regardless of tile size, order and number of workers. Even when computed finely in 64px tiles, tile seams are at most 1 level, and the difference between two computations with the same settings is 0 ([9.1](#91-invariants)).

The same holds for learned restoration. One result pixel is determined only by the surrounding 15×15 original pixels at absolute coordinates, so tile seams are 0. The order of computation is also fixed to a single one, so the WebAssembly and JS versions are bit-for-bit identical and the values of workers, the main thread and saving are all the same ([4.22](#422-learned-restoration-small-convolutional-network)). The order of additions in direction averaging is fixed too ([4.23](#423-direction-averaging)), and the gray matching decision and cell-grid removal also look only at values at absolute coordinates ([9.1](#91-invariants)).

---

## 7. Issues and fixes

### Image quality

| Issue | Cause | Fix |
|---|---|---|
| White rims around edges (ringing · halos) | The kernel's negative tails create extremes not in the original | DCCI 4-neighbor clip, cell range limit, unsharp knee limiter |
| Shrinking the result does not give the original | Even if interpolation passes through the original samples, the area averages do not match | Solve consistency correction exactly at the original resolution (Thomas) |
| Consistency and cell range break each other | Satisfying one breaks the other | Alternating projection, twice |
| Color bleeding at semi-transparent edges (compositing error up to 29 levels) | Alpha and color went through different operations | Make alpha go through the same operations as color (0.1–4 levels) |
| Staged upscaling actually gets worse (−0.4 to −0.8 dB) | The cell range · consistency reference was the intermediate image | Use the original as reference (+0.03 to 0.06 dB) |
| The original's staircase comes back in line art | Consistency treats the original's staircase as the correct answer | Redrawing and directional smoothing for line art · logos; whether to use consistency is decided per kind in the search |
| Thin lines wiggle | 50% isoline redrawing cannot preserve the density of lines thinner than 1 pixel | Measure line width by integrated density and leave thin lines as they are |
| DCCI misjudges direction in noise | Noise shakes the directional variation | Add a noise floor $`n_{\mathrm{off}}`$ to the variation (Immerkær σ) |
| Texture mistaken for noise and removed | Texture blocks inflate the noise spectrum | Cap with the PCA noise floor, select by high frequencies only |
| JPEG restoration erases even the detail in the file | Denoising alone does not know the original coefficients | Quantization constraint set projection (QCS) |

### Color

| Issue | Cause | Fix |
|---|---|---|
| Presets change colors too | Presets used to include white balance | Color processing split out as a separate feature, default 0, only the 「Color auto」 button |
| Orange cats · sunsets mistaken for a cast | Only a single mean estimator was used | Three-estimator consensus (strong color bias over 54 pairs 13.9° → 4.0°) |
| Dark boundaries clump | Interpolation in gamma space | Compute in linear light |
| Phone photos turn dull after upscaling | The sRGB canvas squeezed Display P3 colors into sRGB (P3 red as P3 values 234,51,35) | Read the original profile, process with a P3 canvas and save with a P3 profile (cICP · iCCP) (v1.1.0) |
| Stair-like bands in heavily enlarged skies | 8-bit rounding bands widen by the scale | Coordinate-determined dither (v1.1.0) |
| Adding texture gives white dots at corners · dark areas | Band strength of narrow strong structures is large, and in dark areas the same change is relatively large | 5×5 erosion on texture strength, limit a pixel's change to ±40% of brightness (√) |
| Turning off 「Compute in linear light」 makes texture overshoot 1.8× | Gamma values were treated as linear light and √ and squaring were applied once more | In gamma mode the brightness axis is the gamma value as is, and the ratio is not squared. R on 12 photos: 2.24 before the fix, 1.32 after (linear-light mode 1.22, v1.1.1) |
| Texture changes the hue of bright, highly saturated colors | Even multiplying the three channels by the same ratio, only the largest channel gets clipped at its bound | Limit the brightening ratio to the headroom of the largest channel (alpha · 1). Bright red at 4×: maximum change in linear color ratio 14.0% → 2.9% (8-bit quantization level, v1.1.1) |
| Texture strength overshoots on clean input and falls short on degraded input | The finest band is eroded first by blur · JPEG | Measure on the band one octave lower, subtract the high frequencies already in the result, and add only the missing share |

### Stability and I/O

| Issue | Cause | Fix |
|---|---|---|
| The app freezes right at startup | `updateSizeNote`, called at startup, read a `let` global declared later, causing a TDZ error | Declare such globals with `var` or place them earlier |
| A late-finishing measurement is applied to a new image | Race between asynchronous measurements | Auto request number `AUTO_SEQ` and `alive()` check |
| A large canvas is blank without any exception | The browser's hidden area limit | If the source canvas is entirely transparent, read the original directly in 1024² pieces to see whether any pixel is visible; for save assembly, find one visible pixel in the result, check that spot on the canvas, then learn the limit. Even an image with a single visible dot is detected (v1.1.1. Previously only the bottom-right pixel was checked, so it was missed if that pixel was transparent to begin with) |
| AVIF wide gamut detected as sRGB | The first colr box in the file was used, which may belong to a thumbnail | Only the colr associated with the primary image via `pitm` · `ipma` · `ipco` (v1.1.1) |
| PNG wide gamut detected as sRGB | It stopped at an sRGB · iCCP chunk placed before cICP | Look at all color chunks before IDAT, then cICP > iCCP > sRGB. If the cICP primaries are unspecified (2) or a reserved code, use iCCP (v1.1.1) |
| 「Upscale in stages」 changed right after opening an image reverts | The measurement deciding the checkbox's initial value finished late and overwrote it | Increment a number (`STAGE_SEQ`) whenever the user or 「Auto」 decides, and do not apply if it differs from when the measurement started or conditions changed (v1.1.1) |
| Edge color bleeding · tile seams in transparent images with staged upscaling | Only alpha went through ordinary resampling in the intermediate stages | Alpha goes through the same operations as color (DCCI 4× edge color max 19–38 → 1–4 levels, logo seam 206 → 1, v1.1.1) |
| Decoding a large file never finishes | Cases where neither `onload` nor `onerror` arrives | Try three paths in turn with size-proportional time limits |
| Environments where workers are blocked | Security policy | Check for a response within 5 seconds, then fall back to the main thread |
| Memory exceeded because the result is large | A canvas for the whole result | Tile cache and streaming PNG |
| Settings go out of sync if the scale is changed after Auto | Auto decides based on that scale | Notify via `AUTO_LAST` and ask to press again |
| Clean-input validation processed like JPEG input | The validation script passed JPEG quality 85 even for clean input | Revalidated without JPEG information; logo · comic search values only for JPEG input (v1.1.0) |

### Learned restoration and Auto

| Issue | Cause | Fix |
|---|---|---|
| Color tints the result of gray photos (R · G · B difference up to 8 levels with the 2× network · up to 18 levels with the 4× network) | The network was trained on color images, so it gives different values per channel even for gray input | Gray matching: in cells whose receptive field (the surrounding 15×15 original pixels) is entirely gray, the three channels are replaced by their single mean (channel difference 0). Cells touched by color are left as is ([4.24](#424-gray-matching)) |
| Viewed at high magnification, the result shows a faint mosaic the size of an original pixel (4× JPEG input, grid metric G 1.42, bicubic 1.18) | The estimate that minimizes error reduces the variation inside a cell, which observation does not determine. It is not a lack of training (a linear least-squares upscaler gives 1.85) | Cell-grid removal only when the goal is 「Perceptual」 and the perceptual strength is above 0% (threshold 5 levels, G 1.42 → 1.15, PSNR −0.02 dB). Removing everything without a threshold lowers PSNR a lot, so only small components are removed. 「Accuracy」 keeps the network's result as is ([4.25](#425-cell-grid-removal), [9.13](#913-gray-matching-and-cell-grid-removal)) |
| Color off by 44 levels on the semi-transparent boundary of a single-color shape | Premultiplied color was fed to the network. The network is nonlinear, so the edges of color and alpha are sharpened differently | Feed straight color and alpha to the network separately (0 levels). The color of transparent areas is filled by spreading the surrounding colors R+3 pixels ([4.22](#422-learned-restoration-small-convolutional-network)) |
| Applying consistency · cell range after the network makes it worse (clean input 4×, consistency −0.362 dB · cell range −1.142 dB · both −1.423 dB) | The two constraints exist to tie the interpolation result to the original. The network's result is nearly the same as the input when shrunk back even without them ([2.1](#21-upscaling-does-not-create-information)) | The preset 「Learned restoration · small neural network」 turns off consistency · cell range · sharpening · smoothing altogether ([9.12](#912-learned-restoration-design-choices)) |
| JPEG weights trained only on the benchmark condition (blur σ 0.6 · JPEG 85) break down under other conditions (4×, JPEG 95 · no blur −0.45 dB, JPEG 75 · blur σ 0.9 +0.31 dB) | They were fitted to a single degradation | Train on a mix of blur (σ 0–0.9) and quality (55–98) and give the quality as an input (+2.74 dB · +1.59 dB). On the benchmark condition this gives up 0.34 dB, +2.87 → +2.53 dB ([9.12](#912-learned-restoration-design-choices)) |
| Clean-image weights used on JPEG input are worse than the previous 「Auto」 (4× −0.076 dB, 18/62, edge direction error 22.48° → 24.10°) | A network that has seen only clean images takes compression artifacts for detail of the image and sharpens them | Ship clean-image weights and JPEG weights separately, and use the JPEG weights for JPEG files |
| Pressing 「Auto」 on a patch makes the classification unstable (on 96px patches, paintings 15/15 · drawings 11/16 classified as photos) | A patch lacks the cues of the whole image | The benchmark baseline processes each patch with the settings decided by pressing 「Auto」 on the whole image ([9.11](#911-learned-restoration-real-image-benchmark)) |
| Changing the 9-class decision with a classifier retrained on new data made the engine path worse (mean −0.403 dB over the 248 validation cases of the real-image benchmark, 90 of the 124 cases whose kind changed got worse) | The presets and search values are tuned to the old decisions | The 9-class classifier is left as is. The retrained fine 12-class and group classifier is used only to choose the weight group and the perceptual setup ([9.14](#914-fine-class-and-group-classifier)) |
| Votes in the perceptual panel follow the position rather than the candidate (on four-candidate sheets, 2× A 36% · C 39% · B 14% · D 11%, 4× C 68%) | When judges cannot tell the candidates apart, they pick the slot next to (A) or below (C) the reference | Place the candidates evenly over the positions (position balancing) and correct the weight of the votes by the per-position win rate (position correction). With the correction, the winner of 2× round 2 changes in 13 of the 24 patches ([9.15](#915-perceptual-panel)) |
| Enlarging an already enlarged image with learned restoration still leaves it soft (an image enlarged 2× with bicubic: 0.06 dB apart from uncorrected Catmull–Rom) | The network learned from input that is sharp pixel by pixel. It takes the gentle slopes of a soft input for the shape of the original | Soft-source restoration: first shrink to the size the image holds, then restore with the network. Shrinking the same image to ½ and restoring gives +1.64 dB (52 of 61 search images) |
| Soft-source detection splits by image size (a 1920×1080 image enlarged 2× is always judged "sharp") | The detection patch positions were rounded from an even division, so the shrinking grid inside a patch was off by one pixel from the image's grid (κ₂ 0.1 → 0.5–0.9). The simulation images have a single patch each, so it did not show | Patch positions are placed at multiples of 48 (measuring grid = shrinking grid) |
| Stopping 「Auto」 midway still erased the 「Soft-source restoration」 value set by hand, and the button stayed locked until the measurement finished | The value was cleared before measuring, and the stopped measurement ran to the end | The value is changed only after everything is measured, and the measurement checks for cancellation at every patch |
| Reusing a prepared original at another scale gives unsharp's automatic radius of the previous scale (up to v1.3.1; running the same image at 4× after 2× gives radius 0.84, the right value is 1.68) | The cache key has no scale, yet the radius was decided from the 「steps」 value held in the cache | The radius is computed anew at the current scale. The result of the first run is unchanged, and only the reused case differs, by at most 1 level |
| The perceptual strength row showed even under 「Accuracy」 (up to v1.3.1) | `label.row{display:block}` overrode the `hidden` attribute | `label.row[hidden]{display:none}` |

---

## 8. Optimization

Speed optimizations were added only when the output is byte-for-byte identical. The 16-bit output and statistics of 134 setting combinations are compared against the baseline (`tests/engine_regression.js`). The exception is the DCCI internal grid table, the first row of the table below. It is a trade-off adopted after measuring that it becomes faster at the cost of a slight change in output (±0.007 dB), and the current baseline is the version after this table was introduced.

| Optimization | Details | Effect |
|---|---|---|
| DCCI internal grid table | 4× grid instead of 8× grid at 6 · 8 · 12×. Within ±0.007 dB over 25 presets × 1,800 pairs | 25–30% faster |
| Shared DCCI direction weights | Computed once on the guide plane and used for all channels | |
| Cell range cache | Per-cell minimum and maximum only once per channel plane | |
| Grouped consistency channels | Footprints, coefficients and interpolation weights shared across channel planes without copying them into an interleaved buffer | |
| Total | 1024×768 → 4× 「Standard」(표준) | 13.9 s → 12.0 s, 134 combinations byte-identical |
| WebAssembly SIMD for the convolutions of learned restoration | Four output channels packed into one vector. The order of additions per channel is unchanged, so it is bit-for-bit identical to the JS (float32) version | One core 0.2–0.5 → 3–16 GMAC/s |

In addition, Gaussians are approximated by three box blurs (Kutskir's method), the bilateral filter's brightness weights use a table, and 16-bit bands are recomputed in 128 rows to save memory. A 4× grid was also tested at 2× and below, but although the mean rose by +0.013 dB, cases that got worse (24%) outnumbered cases that got better (21%) and the time doubled, so it was not adopted.

The principle of adding an optimization only when the output is byte-for-byte identical holds for learned restoration as well. GMAC/s is a billion multiply-adds per second. The WebAssembly kernel (`research/wasm/conv.c`) computes in the same order as the JS version ([4.22](#422-learned-restoration-small-convolutional-network)) and does not use fused multiply-add, because fusing removes one rounding and changes the value. That the two versions agree is checked on a single convolution layer (`research/wasm/bench_conv.js`, 0 values with differing bits) and on the app's processing path by the bytes of the 16-bit output (`tests/cnn_engine.js` ②).

The remaining bottlenecks are DCCI interpolation (per channel), consistency correction and resampling. It is hard to reduce them substantially without changing the output. Learned restoration is heavy in the amount of computation itself. The 4× network does about 126,000 multiply-adds per original pixel, and with direction averaging this grows with the number of directions, 8 times for 8 directions. To make it faster, lower direction averaging to 「1 direction (fast)」(1방향 (빠름)).

---

## 9. Validation

### 9.1 Invariants

`tests/verify_suite.js` loads the app script as is onto a fake DOM and runs the actual processing path to the end.

| Item | Expected | v1.1.1 |
|---|---|---|
| Tile seams (29 presets, 64px tiles) | At most 1 | All at most 1 |
| Staged upscaling tile seams (lanczos3 4× · edi 2× · pixelart 4×) | 0 | 0 · 0 · 0 |
| Determinism (5 presets computed twice) | 0 | 0 |
| 1× no-op identity | 0 | 0 |
| Nearest 3× bit exactness | 0 mismatched values | 0 |
| Grayscale preserved (max R · G · B difference over 29 presets) | 0 | 0 |
| Alpha edge color (alpha 5% or more) | At most 4 | 4 |
| Staged upscaling 4× alpha edge color · tile seams (photo · logo × lanczos3 · edi) | At most 4 · at most 1 | 4 · 0, 0, 1, 1 (v1.1.0: color 22–38, logo seam 206) |
| Linear-light table round trip (256 levels) | 0 mismatches | 0 |

The invariants are measured with 8-bit dithering on (default). Apart from the staged-upscaling alpha item, they are the same as v1.0.0. The 29 in the table is the number of upscaling presets (leaving out the four correction-only · 1× presets) and is the value up to v1.3.1. In v1.4.0 the preset 「Learned restoration · small neural network」 was added, making 30 upscaling presets, and the test runs all 30 (the output text of the test still says 29). Since gray matching was added, grayscale preservation is 0 for this preset as well ([4.24](#424-gray-matching)). The invariants of learned restoration (agreement with the reference implementation, tile seams, determinism, alpha, gray matching) are checked separately by `cnn_engine.js`. Other tests:

| Test | Contents | v1.4.3 |
|---|---|---|
| `e2e_presets.js` | Processing 8 presets + 8 · 16-bit saving | ✓ 8, 45,711 · 239,731 bytes (8-bit is +5% from v1.0.0's 43,446 due to dither) |
| `engine_regression.js` | 16-bit output · statistics of 134 combinations compared against the baseline | 134/134 byte-identical |
| `worker_test.js` | Worker tile = main computation | Byte-identical |
| `alpha_probe.js` | Semi-transparent edge color error per preset | |
| `e2e_autoscale.js` | Auto scale: with a 600 MB budget, 512² · 800×600 → 8×, 4000×3000 → 2×. Guaranteed even after pressing 「Auto」 with nearest · DCCI three stages (texture on), and larger scales are not guaranteed with that scale's 「Auto」 settings (6 cases). 4000×3000 with classification fixed in the UI, 「Auto」 at 1.25× → 2× | 4000×3000 was 4× in v1.1.0. At 4× the result is 192 MP and the compressed PNG alone piles up to about 300 MB, so it is not guaranteed. In the UI case, versions before v1.1.1 stayed at 1.25× with 「No guarantee」(보장 없음) |
| `e2e_auto_stale.js` | Notice on scale change after Auto; Run upscale locked while Auto is in progress (opens at 100%); notice when a preset is chosen after Auto, and a measurement still running stops | ✓ 2 (v1.2.1: both ✗) |
| `e2e_stage_force.js` | Forcing staged upscaling on · indicator, keeping user changes during the initial measurement | ✓ 2 (v1.1.0 overwrote both) |
| `blank_canvas.js` | Blank canvas detection: 6 source reads, 4 canvas saves | ✓ 10 (v1.1.0 missed 4 cases where the bottom-right was transparent · only one dot was visible) |
| `gamut_sniff.js` | Wide-gamut detection: 5 AVIF primary-image colr cases, 4 PNG color chunk orders, 5 cases with over 2 MB of metadata · boxes before the color information (JPEG extended XMP, PNG text chunks, AVIF mdat before meta), 4 cICP primaries codes (unspecified · reserved · sRGB) | ✓ 18 (v1.1.0 got 10 wrong) |
| `dither_probe.js` | 8-bit dither banding metric | [9.7](#97-8-bit-dithering) |
| `texture_seam.js` | Texture on: seams · determinism · grayscale · hue of bright colors | Seams at most 1 (same as texture off), two computations 0, grayscale 0, bright red color ratio change 2.9% (v1.1.0: 14.0%) |
| `pop_seam.js` | 「Perceptual」: tile seams · determinism · grayscale · no halo (within the neighborhood range of the Accuracy result) · gamma mode · hue of bright colors · opacity-only boundaries | Seam at most 1 (same as Accuracy), 0 between two runs, grayscale 0, at most 0.9 levels beyond the neighborhood range (8-bit rounding), bright red color ratio change 2.8%, color difference at opacity-only boundaries at most 1 (24 before the fix, 18 on a white ramp) |
| `p3_browser.js` | P3 color preservation in real Chromium (primaries · mixed colors, including simulated environments where blob: images are blocked and `createImageBitmap` converts to sRGB) | [9.9](#99-display-p3) |
| `build_docs.py --check` | Whether `help.html`, `instruction.html` and `paper.html` match their sources (`docs/*.md`, README); internal links and formulas | up to date ✓ |
| `docs_browser.js` | In real Chromium: the app's 「?」 button and <kbd>?</kbd> key → help in a new tab, top tabs of the three documents, 376 links inside the documents, 386 formulas as MathML, no overflow at 390 px, spring of the tab marker | ✓ 13 |
| `view_pixels.js` | Whether the original enlarged on screen (original only, left of compare, fill-in before tiles) is the app's cubic B-spline (black-and-white checkerboard, compared with independently computed values) with no pixel steps; canvas 1:1 at a 3× pixel ratio | ✓ 8, max difference ≤ 1 (v1.3.0: over 110 with browser interpolation) |
| `cnn_engine.js` | Learned restoration kernel: ① at most 1 level at 8 bits from the research reference implementation (the same computation as the trainer) ② WebAssembly version = JS version (16-bit output byte-identical) ③ 0 seams however the tiles are cut ④ determinism (0 between two computations) ⑤ alpha edges (opaque areas stay opaque, transparent areas stay transparent, no color bleeding, areas of faint alpha only keep their own color) ⑥ at scales different from the network's (1.5× · 6× · 8×) the linear-light average equals the result at the network's scale ⑦ direction averaging with 4 · 8 directions = the average of the reference implementation flipped and transposed (within 1 level), 0 seams ⑧ cell-grid removal (within 1 level of independently computed values, the grid metric goes down, only under 「Perceptual」) ⑨ gray matching (gray image → gray result: 1 · 8 directions, 2 · 3 · 6×, 「Perceptual」, alpha. In an image mixing gray and color only the gray side changes, 0 seams) | ✓ 50 |
| `cnn_browser.js` | Learned restoration in real Chromium: choosing the kernel · direction averaging and the notes, a 4× run with the preset 「Learned restoration · small neural network」, worker tile = main computation, WebAssembly version on the main thread = JS version, browser result = Node result | Pass (all three comparisons byte-identical) |
| `e2e_auto_cnn.js` | 「Auto」 and learned restoration: ① an entry not in the adoption table is not picked ② a JPEG file + an adopted entry is picked, and the other corrections and staged upscaling are turned off ③ a clean image only when measuring on that image shows it is better ④ 6 · 8× are picked if in the table, and 12× and other lossy-compressed formats (WebP · AVIF etc.) are not ⑤ tile computation runs to the end with the picked settings ⑥ weight group (specialist weights only when the confidence is 0.7 or more and that entry's specialist weights are shipped and adopted) ⑦ perceptual setup (only under 「Perceptual」, only with learned restoration, `cfg.pop` = 0 at strength 0%) ⑧ settings the user changes while it is measuring are kept | Pass |
| `soft_engine.js` | Soft-source restoration engine: area averaging of shrinking (including fractional scales) · size, result size and tile seams of the two paths (in one pass · restore then enlarge), determinism, alpha, key, removed part and statistics at 1×, result of reusing a cached original at another scale = freshly computed result | ✓ 21 |
| `e2e_auto_soft.js` | Soft-source detection by 「Auto」: sharp images and images in focus on one side only are left alone, a smeared image gets ½, what it decides = the result of walking the rule table separately, turns on only at 2× and gives only a note at other scales, remembered per image, cancel · scale change · close during measurement, patch positions are multiples of 48 | ✓ 15 |
| `research/wasm/bench_conv.js` | Convolution kernel only: the outputs of the WebAssembly SIMD version and the JS (float32) version compared bit for bit on six layer shapes, speed | 0 values with differing bits, one core 0.2–0.5 → 3–16 GMAC/s |

### 9.2 Data

`data/ds` holds 567 originals divided into 9 kinds. Variants made from the same originals by JPEG quality, downscaling, blur, noise, simulated scanning and so on are included alongside.

| Kind | Photo | Illustration | Painting | Comic | Line art | Document | UI | Logo | Pixel | Total |
|---|---|---|---|---|---|---|---|---|---|---|
| Count | 135 | 152 | 36 | 45 | 40 | 55 | 38 | 43 | 23 | 567 |

`data/big` is for the large-scale restoration search (`research/search/prep_big.py`). For each kind, 3 search images and 3 validation images are set apart, and the 256px patch with the most detail in each original is taken as ground truth to build four inputs.

| Condition | Input | Ground truth |
|---|---|---|
| Realistic degradation 2 · 4 · 8× | Linear-light area downscale → blur σ0.6 → JPEG 85 (4:2:0) | 256px patch |
| Clean input 4× | Linear-light area downscale only | 256px patch |
| Large image 4× (validation only) | Realistic degradation of the central 384–512px | That patch |

Learned restoration is trained and measured on newly collected material, `data/learn` (about 25 GB, kept outside git and rebuilt by following the steps in `research/learn/README.md`). The downloaded material is CC0 · public domain only. A few originals of `data/ds` are included too, but the original images of the `data/big` evaluation patches were left out of training. The material and the real-image benchmark are described in [9.11](#911-learned-restoration-real-image-benchmark).

### 9.3 Graphics presets and graphics auto

The 11 presets cel, digital painting, poster, comic, line art, document, handwriting, drawing, UI, screen text and logo have consistency on, with directional smoothing lowered to 50% for cel and 75% for digital painting · poster. These are settings where, on 29 tuning and 30 validation images degraded with blur + JPEG, PSNR · SSIM rose by 0.2–0.6 dB and staircases on edges such as 45° (direction error) stayed within 10% of the original. When graphics auto measured and chose directional smoothing per image, the 59 graphics images gained +0.44 dB on average, with edge direction error −8.4%.

### 9.4 Large-scale restoration search

**Space.** Kernel 4 × consistency 2 × cell range 2 × sharpening amount 19 × (radius · threshold · overshoot · directional smoothing · redrawing · deconvolution multiplier · noise multiplier · JPEG restoration multiplier · staged upscaling) 10 each × deconvolution σ multiplier 5 = **1,520,000,000,000 combinations**.

**Constraints.** SSIM drop within 0.003 and edge direction error within +10%, relative to the current Auto.

**Procedure.** 1,500 random → re-evaluation of the top 150 → coordinate descent from 4 starting points (all stages, until convergence) → values stuck at the slider ends are retried with a widened range. About 55,000 evaluations in total. The log (`data/big/search.jsonl`) accumulates, so runs continue where they left off.

**Validation.** PSNR difference (dB) relative to Auto before the search values were added (preset + measured adjustments), on the 3 validation images set apart. It is adopted only for kinds · scales where the mean rises and at least 2 of the 3 images improve. The whole table was re-measured in v1.1.0 (`research/results/val_v3.json`). The earlier validation differed from actual use in two ways. First, JPEG quality 85 was passed even for clean input, so JPEG restoration was applied to that Auto used as the comparison baseline. Second, only the quality number was passed for JPEG input, not the quantization tables · grid, so the quantization interval restoration used on real JPEG files was missing. Even after fixing both, the adoption range did not change except for the JPEG condition on logos · comics.

| Kind | 2× | 4× | 8× | 4× clean input | 4× large image | Adopted |
|---|---|---|---|---|---|---|
| Photo | +1.73 | +0.36 | +0.19 | +0.94 | +0.89 | 2× and above |
| Line art | +1.22 | +1.08 | +0.32 | +0.42 | +1.67 | 2× and above |
| UI | +0.84 | +0.36 | +0.15 | +0.37 | +0.22 | 2× and above |
| Comic | +2.27 | +0.62 | +0.07 | −0.15 | +0.44 | 2× and above, JPEG input only |
| Painting | +2.37 | +1.46 | +0.25 | +1.50 | +1.51 | 2× and above |
| Document | −0.48 | +0.55 | +0.22 | +0.58 | +0.55 | 4× and above only |
| Illustration | +0.28 | +0.26 | +0.04 | −0.12 | +0.16 | Not used |
| Logo | +2.09 | +3.04 | +1.57 | +0.18 (1/3 images) | +1.36 | 2× and above, JPEG input only |

For logos, re-measuring clean input still improved only 1 of 3 images, and the edge direction error of +14.8% exceeded the constraint (+10%). Inputs that went through JPEG (2 · 4 · 8× realistic degradation, 4× large image) all passed, so the values are used only for JPEG files. For comics, the mean on re-measured clean input fell to −0.15 dB, so the same condition was attached. The clean-input numbers for photos · paintings decreased but still pass.

### 9.5 Classifier

567 images were trained on with the 27 features (`features2.py`) in `research/classifier`. Variants from the same original were kept in one group and cross-validated by group, so different versions of the same image never appear in training and testing at the same time. The grouped cross-validation accuracy is **92.9%**. The weights are in `AUTO_MODEL` in `upscaler.html` as inline JSON, and the JS decisions match Python on 567/567.

The 9-class classifier is unchanged in v1.4.0. The fine 12-class and group classifier, retrained on new data with the same 27 features, and the reason the 9-class decision was not changed with it are described in [9.14](#914-fine-class-and-group-classifier).

### 9.6 Color processing

With the three-estimator consensus rule, strong color bias (angle from neutral) on 54 test pairs dropped from 13.9° to 4.0°.

### 9.7 8-bit dithering

The error of the 8-bit output is measured against the 16-bit output of the same processing (`tests/dither_probe.js`). The banding metric is the RMS after blurring the error with a Gaussian σ2 (result pixels). Bands are low-frequency errors spanning wide areas, so they survive blurring, while the fine grain of dither disappears when blurred. 20 cases: a synthetic sky gradient and 9 photo · painting · illustration patches from the large-scale restoration validation set, enlarged 4 · 8×.

| Metric (mean of 20 cases, levels) | Rounding | Dither | Change |
|---|---|---|---|
| Banding metric σ2 | 0.059 | 0.033 | −44% (about −50% at 8×) |
| Banding metric σ4 | 0.040 | 0.017 | −58% |
| Overall RMS | 0.245 | 0.340 | +39% |

The overall RMS rises by as much fine noise as the dither adds. Even with dither on, the nearest 3× output has 0 mismatched values, and the maximum R · G · B difference for grayscale input is 0.

### 9.8 Texture revival

On the large-scale restoration data (256px ground truth → 4 · 8× downscale → upscale again), it is measured by the energy of the band above the original's Nyquist (Gaussian σ = 0.375 · scale difference) (`research/texture/tex_probe.js`, results `research/results/texture*.json`).

- **High-frequency energy ratio R** = result / ground truth. Upscaling cannot create this band, so R is much smaller than 1.
- **Texture map error** = RMS of the log ratio of high-frequency energy in 16×16 blocks. It checks whether texture is where it should be.
- **PSNR · SSIM.** Invented texture does not match the ground truth in position, so it is normal for these to go down.

**Fitting the constant.** On 9 cases from the 3 photo search images × (4× clean input, 4× · 8× realistic degradation), the constant giving R = 1 was found by the secant method, and the median of the 8 cases where R could be matched, $`C = 6.256`$, was set as 100% (5.915 in v1.1.0; it grew slightly once brightening was reduced by the channel headroom). The settings are the presets · search values chosen by classifying the downscaled input, as 「Auto」 does. It spreads widely from 2.4 to 12 per image, because the amount of texture differs by photo and a single original band cannot estimate the missing energy precisely. Checked against the ground-truth images, the original's second band × number of octaves was the most accurate of the four prediction formulas tested on photos (energy ×÷1.45).

**Validation (3 photo validation images × 4 conditions = 12 cases).**

| Strength | R | Texture map error | Cases where both improved | PSNR | SSIM |
|---|---|---|---|---|---|
| Off | 0.11 | 1.04 | | | |
| 25% | 0.27 | 0.70 | 12/12 | −0.39 dB | −0.05 |
| 100% | 1.22 | 0.57 | 12/12 | −2.24 dB | −0.18 |

**Other kinds.** Values measured with the same constant (`research/results/texture.log`, `texture_25.log`). The settings are the same as 「Auto」: the downscaled input is classified to choose a preset, and the large-scale restoration search values are read as is from the app's `AUTO_BIG` and used only under their kind · scale · JPEG conditions (the v1.1.0 measurement chose presets by ground-truth image · data classification and also used search values for illustrations with JPEG input, which differed from the actual app).

| Kind (cases) | Strength | R | Texture map error | Cases where both improved | PSNR |
|---|---|---|---|---|---|
| Painting (12) | 25% | 0.18 → 0.78 | 0.88 → 0.41 | 12/12 | −0.63 dB |
| Painting (12) | 100% | 0.18 → 8.51 | 0.88 → 0.94 | 7/12 | −4.50 dB |
| Illustration (12) | 25% | 0.07 → 0.11 | 1.12 → 1.01 | 10/12 | −0.12 dB |
| Illustration (12) | 100% | 0.07 → 0.41 | 1.12 → 0.99 | 6/12 | −1.02 dB |
| Flat graphics (24) | 25% | 0.27 → 0.28 | 0.67 → 0.65 | 14/24 | −0.04 dB |
| Flat graphics (24) | 100% | 0.27 → 0.63 | 0.67 → 0.56 | 12/24 | −0.94 dB |

Paintings all improve at 25%, but at 100% R overshoots greatly to 8.5× and the texture map error actually gets worse. Brush paintings have large mid-band energy, so a constant fitted to photos goes too far. Illustrations improve in 10/12 at 25%, but R barely rises, 0.07 → 0.11, so the effect is small. Flat graphics (logos · UI · line art · documents) improve in only about half. Neither is recommended.

**What the eye sees.** The numbers are closer to the ground truth at 100%, but in the comparison images (`research/results/texture_samples/`, from left: ground truth · texture off · texture on), 100% mostly looks like noise. In scenes with dense texture (a motorcycle engine, a steel tower), fine dots are visible even at 25%. Smooth surfaces such as faces and skin in portraits gain a subtle texture at 20–30%. So the guidance text recommends 20–30% for photos · paintings.

### 9.9 Display P3

Measured in real Chromium (Playwright) (`tests/p3_browser.js`). P3 primary patches are drawn on Chromium's display-p3 canvas and made into JPEG · PNG (the browser encoder attaches a P3 profile), fed into the app, upscaled 2× → saved as PNG → the saved file is read back into a P3 canvas, and the color at the center of each patch is checked.

| Patch (P3 values) | v1.0.0 saved result | v1.1.0 saved result |
|---|---|---|
| Red 255, 0, 0 | 234, 51, 35 | 255, 0, 0 (JPEG input 254, 0, 0) |
| Green 0, 255, 0 | 117, 251, 76 | 0, 255, 0 (JPEG input 0, 255, 1) |
| Gray 128, 128, 128 | 127, 127, 127 | 127, 127, 127 |

The gray 127 is the value of the test image itself. The Display P3 ICC profile generated by the app was also checked with LittleCMS (Pillow ImageCms). Converting P3 (200, 100, 50) · (60, 180, 220) to sRGB gives the same values as computing with the primaries matrix. JPEG · PNG with an sRGB profile attached and dataset files without a profile were detected as sRGB, and the P3 test images and v1.1.0 saved files as wide gamut.

### 9.10 Perceived sharpness

The 23 validation images (pixel art excluded) × 3 conditions (4× clean, 4× degraded, 8× degraded) = 70 cases are upscaled with the same settings as 「Auto」, comparing 「Accuracy」 and 「Perceptual」 (`research/pop/pop_probe.js`, `research/results/pop_val.json`). The error is $`|\ln A| + |\ln C|`$ from [4.21](#421-perceived-sharpness), which counts being blunter than the ground truth and overshooting it equally. Halo is the mean amount by which the result exceeds the ground-truth neighborhood range (radius = scale) around ground-truth edges (within 2× the scale); flat-area noise is the high-frequency RMS of the result where the ground truth is flat (bottom 30% of slope).

| Perceptual 100% | Error (Accuracy → Perceptual) | Improved | Edge slope A | Local contrast C | Halo | Flat-area noise | PSNR | SSIM |
|---|---|---|---|---|---|---|---|---|
| Photos, 9 cases | 0.303 → 0.226 | 6/9 | 0.849 → 0.949 | 0.967 → 1.088 | +0.16 levels | ×1.09 | −0.22 dB | −0.0003 |
| Paintings · illustrations · manga, 26 cases | 0.676 → 0.529 | 20/26 | 0.731 → 0.825 | 0.865 → 0.983 | +0.12 levels | ×1.16 | −0.16 dB | +0.006 |
| Line art · documents · UI · logos, 35 cases | 0.621 → 0.559 | 20/35 | 0.865 → 0.949 | 0.982 → 1.078 | +0.52 levels | ×0.95 | −0.06 dB | +0.012 |
| All 70 cases | 0.600 → 0.505 | 46/70 | 0.813 → 0.903 | 0.937 → 1.044 | +0.33 levels | ×1.05 | −0.12 dB | +0.008 |

| Strength (all 70 cases) | Error | Improved | Halo | Flat-area noise | PSNR | SSIM |
|---|---|---|---|---|---|---|
| 50% | 0.526 | 49/70 | +0.22 levels | ×1.00 | −0.06 dB | +0.006 |
| 100% | 0.505 | 46/70 | +0.33 levels | ×1.05 | −0.12 dB | +0.008 |
| 150% | 0.497 | 46/70 | +0.40 levels | ×1.09 | −0.17 dB | +0.008 |

Edge slope and local contrast rise toward the ground truth, while halo and flat-area noise barely increase. Photos and pictures improve in two thirds or more of the cases, but line art, documents, UI and logos improve in 20/35, just over half: their edges are already steep, so local contrast easily overshoots the ground truth. Comparison images are in `research/results/pop_samples/` (from left: ground truth · Accuracy · Perceptual 50% · 100% · 150%; 4× degraded, and a 500px ground truth halved and upscaled 2×).

At first, 「Perceptual」 also added fine grain (texture revival, 25% at strength 100%). The texture metric improved (high-frequency energy ratio R 0.13 → 0.30), but flat-area noise rose 4.0× and SSIM dropped by 0.044 (`pop_val_grain.json`), and dots showed on smooth surfaces. So 「Perceptual」 raises only edges and local contrast, and fine grain is chosen separately with the 「Texture revival」 slider.

All the numbers in this section were measured on the engine base (the same settings as 「Auto」). The strength to add on top of the learned restoration base was not decided with this error metric. It was treated as a matter to be chosen by eye and decided with the perceptual panel ([9.15](#915-perceptual-panel)). The range of the perceptual strength was widened in v1.4.0 from 25–150% to 0–150%. 0% means the perceptual processing is not applied, and the result is the same as 「Accuracy」.

### 9.11 Learned restoration: real-image benchmark

**Material.** The material for learned restoration, `data/learn`, was collected anew, separately from the two datasets of [9.2](#92-data) (`research/learn/README.md`). This is because the non-photo kinds of `data/ds` were synthetic images made by procedure (the comics were variations of a single face, the documents were lists of words). The new material is CC0 · public domain only. Photos come from the NASA image library and old photographs, paintings · prints · drawings · woodblock prints from the Cleveland Museum of Art, and vector illustrations · line art · logos from openclipart. Documents and screens were laid out and captured with a browser, and comics are semi-synthetic, combining an ink layer and a screentone layer. 12% is split off to the validation side by a hash of the original's name, and training does not use the originals on the validation side.

**Benchmark.** `data/learn/bench2` is 124 patches of 384×384 taken from the originals on the validation side (`research/learn/make_bench.py`). One patch is taken from each original, and each kind is split into 8 search patches and 8 validation patches (7 each for UI · comic, none for pixel art). The search patches are looked at when choosing models and settings, and the validation patches are used only for the adoption decision. The position of a patch is, among the candidates on a 48px grid, the one closest to the center of the image after leaving out places that are too flat (amount of detail below half the median of the candidates). The aim is to pick neither only the hardest places nor empty ones.

| Condition | Input | Patches |
|---|---|---|
| Clean input 2 · 3 · 4× | Linear-light area downscale | 124 (62 validation) |
| JPEG input 2 · 3 · 4× | Area downscale → blur σ 0.6 → JPEG 85 (4:2:0), together with the actual JPEG file | 124 (62 validation) |
| 6 · 8× | The two inputs above. Only the five kinds that use one ground truth for several scales (photo · illustration · painting · line art · logo) | 80 (40 validation) |
| Robustness test 2 · 4× | JPEG 60 · blur σ 0.6 / JPEG 75 · blur σ 0.9 / JPEG 95 · no blur | 62 validation |

Documents · UI · comics were left out of 6 · 8× because for them the image rendered separately at each screen scale is the ground truth of that scale.

**Baseline and metrics.** The baseline is 「Auto」 of the v1.3.1 app (the previous 「Auto」). Each patch is processed with the settings obtained by pressing it on the whole image, not on the patch (`research/results/bench2/engine_auto.jsonl`). Pressed on 96px patches, paintings 15/15 and drawings 11/16 were classified as photos, which would make settings different from actual use the baseline. JPEG input is passed the quantization tables and grid like a real file. The metrics are PSNR, SSIM and edge direction error ([4.20](#420-metrics)). The adoption rule follows the same principle as [9.4](#94-large-scale-restoration-search). It is judged only on the validation patches: the mean PSNR must rise, at least 2/3 of the patches must improve, the drop in mean SSIM must be within 0.003, and the mean edge direction error must be within +10% (the formula is in [4.27](#427-learned-restoration-adoption-by-auto-and-the-perceptual-setup)).

**Results.** These are the values from processing every condition with the four shipped sets of general weights (g2c · g2q · g4c · g4q) (`research/learn/final_eval.sh`). 2× and 4× run the network of that scale with 8 directions. 3× reduces, by linear-light area averaging, the result of the 4× network run without direction averaging (1 direction). That is the default of the evaluation tool, and it is the unfavorable side for the decision. 6 · 8× enlarge the result of the 4× network (8 directions) with Catmull–Rom, exactly as on the app path. The tables below were made by `research/learn/readme_tables.py` from the score files, and all values compare against the previous 「Auto」 on the validation patches.

| Scale | Input | Patches | PSNR difference | Patches improved | SSIM (before → learned) | Edge direction error (before → learned) |
|---|---|---|---|---|---|---|
| 2× | clean input | 62 | +5.75 dB | 62/62 | 0.8938 → 0.9408 | 10.53° → 6.88° |
| 2× | JPEG input | 62 | +3.13 dB | 60/62 | 0.8353 → 0.8891 | 14.35° → 11.35° |
| 3× | clean input | 62 | +3.18 dB | 62/62 | 0.8356 → 0.8876 | 15.82° → 13.45° |
| 3× | JPEG input | 62 | +2.08 dB | 57/62 | 0.7618 → 0.8258 | 19.66° → 17.32° |
| 4× | clean input | 62 | +3.65 dB | 62/62 | 0.7746 → 0.8551 | 18.57° → 15.75° |
| 4× | JPEG input | 62 | +2.53 dB | 59/62 | 0.6969 → 0.7852 | 22.48° → 19.36° |
| 6× | clean input | 40 | +1.58 dB | 39/40 | 0.6503 → 0.7045 | 28.15° → 24.69° |
| 6× | JPEG input | 40 | +1.17 dB | 38/40 | 0.5802 → 0.6352 | 28.77° → 27.30° |
| 8× | clean input | 40 | +1.33 dB | 39/40 | 0.5896 → 0.6432 | 32.09° → 27.58° |
| 8× | JPEG input | 40 | +0.89 dB | 37/40 | 0.5359 → 0.5890 | 32.88° → 30.01° |

PSNR difference (dB) and number of improved patches by kind. The patches are grouped by the kind of their source.

| Kind | 2× clean input | 2× JPEG input | 4× clean input | 4× JPEG input |
|---|---|---|---|---|
| Photo | +2.95 (8/8) | +0.41 (8/8) | +1.19 (8/8) | +0.30 (8/8) |
| Painting | +3.41 (8/8) | +1.04 (7/8) | +1.98 (8/8) | +0.52 (7/8) |
| Illustration | +5.99 (8/8) | +3.35 (8/8) | +3.21 (8/8) | +2.03 (8/8) |
| Line art | +4.39 (8/8) | +2.06 (8/8) | +1.81 (8/8) | +0.80 (7/8) |
| Logo | +10.87 (8/8) | +4.83 (7/8) | +5.45 (8/8) | +3.93 (7/8) |
| Comic | +5.84 (7/7) | +6.14 (7/7) | +6.65 (7/7) | +7.21 (7/7) |
| Document | +6.49 (8/8) | +4.02 (8/8) | +5.18 (8/8) | +3.50 (8/8) |
| UI | +6.09 (7/7) | +3.64 (7/7) | +4.16 (7/7) | +2.52 (7/7) |
| All | +5.75 (62/62) | +3.13 (60/62) | +3.65 (62/62) | +2.53 (59/62) |

The robustness test measures the JPEG weights (8 directions) on JPEG input that differs from the benchmark condition.

| Input | 2× | 4× |
|---|---|---|
| JPEG 60 · blur σ 0.6 | +2.50 dB (60/62) | +2.10 dB (60/62) |
| JPEG 75 · blur σ 0.9 | +2.21 dB (54/62) | +1.59 dB (62/62) |
| JPEG 95 · no blur | +4.23 dB (61/62) | +2.74 dB (59/62) |

In all ten rows the mean PSNR and SSIM rose and the edge direction error fell. The gain is largest at 2× and small at 6 · 8×, and at the same scale it is larger for clean input than for JPEG input. 3×, made by reducing the result of the 4× network, gains a little less than 4× (clean input +3.18 dB versus +3.65 dB; 3× was measured with 1 direction and 4× with 8 directions). By kind it is large for logos · comics · documents and small for photos · paintings. On 4× JPEG input, comics gain +7.21 dB and photos +0.30 dB. In the robustness test the mean rose under all three conditions, and the smallest gain is the +1.59 dB (62/62) of 4× with JPEG 75 · blur σ 0.9.

The adoption table of 「Auto」 (`AUTO_CNN`) groups the patches not by the kind of their source but by the kind assigned by the app's classifier, and applies the adoption rule entry by entry ([4.27](#427-learned-restoration-adoption-by-auto-and-the-perceptual-setup)). So the patch counts differ from the per-kind table above. For example, on 4× clean input the classifier saw 24 patches as photos. All 69 entries that had patches to judge passed, and the eight comic · UI entries and the three document entries at 6 · 8× were left empty for lack of patches (`research/results/bench2/final_report.md`).

### 9.12 Learned restoration: design choices

These are the measurements that settled the form of learned restoration. Rows that say nothing else are PSNR differences measured on the 62 validation patches of the real-image benchmark ([9.11](#911-learned-restoration-real-image-benchmark)), and the numbers in parentheses are the number of improved patches.

| Choice | Measurement | Conclusion |
|---|---|---|
| Putting a learned filter at the result resolution (the RAISR approach, Romano et al. 2017) after the engine | 180 document samples (126 training · 54 validation), 9×9 filters on planes that went through consistency · cell range. Linear-light planes −3.106 dB (0/54), gamma planes −0.065 dB (40/54, 2× −0.144 · 4× +0.014) | Not adopted |
| Finding engine settings separately for each image | 47 patches, 4× realistic degradation. Mean +0.27 dB over the search values shared within a kind (median +0.10 dB). Logo +1.15 dB, illustration +0.46 dB (a value pulled up by the +2.33 dB of one image), the other six kinds +0.03 to 0.20 dB | Little to gain from splitting the settings further. On to a network at the original resolution |
| JPEG weights trained on a mix of blur (σ 0–0.9) and quality (55–98), with the quality as an input | 4×, against the previous 「Auto」. The order is benchmark condition / JPEG 60 · σ 0.6 · JPEG 75 · σ 0.9 · JPEG 95 · no blur. Model trained only on the benchmark condition +2.87 / +1.82 · +0.31 · −0.45 dB, model trained on the mix +2.53 / +2.10 · +1.59 · +2.74 dB | The model trained on the mix is shipped |
| Separate clean-image weights and JPEG weights | Using the clean-image weights on 4× JPEG input gives −0.076 dB against the previous 「Auto」 (18/62), edge direction error 22.48° → 24.10° | Separate weights for each input |
| No consistency · cell range after the network | Clean input 4×, compared with the network's result as is: consistency −0.362 dB (10/62), cell range −1.142 dB (9/62), both −1.423 dB (7/62). Even without them the shrink-back difference is 1.3 levels at 4× · 0.5 levels at 2× (previous 「Auto」 5.0 · 4.1 levels) | The learned restoration preset turns both off |
| Direction averaging defaults to 8 directions | Shipped 4× JPEG weights, against 1 direction: 4 directions +0.206 dB (62/62), 8 directions +0.252 dB (62/62). Edge direction error 20.43° → 19.53° · 19.36°. Time grows with the number of directions | Default 8 directions; 1 · 4 directions can also be chosen |
| Dedicated weights are shipped for 2× | JPEG input 2×, against the previous 「Auto」. Reducing the result of the 4× network (1 direction) gives +2.60 dB (56/62); the dedicated 2× weights give +2.84 dB with 1 direction (59/62) · +3.13 dB with 8 directions (60/62) | g2c · g2q are shipped |
| No dedicated 3× network | 3× made by reducing the result of the 4× network (1 direction) by area averaging: against the previous 「Auto」, clean input +3.18 dB (62/62), JPEG input +2.08 dB (57/62) | 3× uses the 4× network |
| Alpha is fed to the network separately from straight color | On the semi-transparent boundary of a single-color shape, 44 levels when premultiplied color is fed in, 0 levels when straight color is fed in | Straight color and alpha separately |

The learned filter at the result resolution was blocked in two ways. On linear-light planes, using the squared sRGB slope as the weight makes the weight about 167 at a black ground truth and about 0.19 at a white one, a difference of 860 times. For the large errors between black and white the first-order approximation does not hold, so the objective departed from sRGB PSNR. Trained on gamma planes the objective is right, but there is no mean gain. At 4×, a 9×9 window of result pixels spans only about 2 original pixels, so little information is left to draw out of planes that have already gone through consistency · cell range (`research/learn/README.md`, `research/results/lf/`). The upper bound of per-image optimal settings is also small except for logos (`research/gap/README.md`), so the work moved on to a network trained at the original resolution.

If the JPEG weights are trained on the single benchmark condition, they are 0.34 dB higher on that condition, but on input with high quality and no blur they become worse than the previous 「Auto」 (−0.45 dB). We take the cause to be that a network trained to strip the traces of blur σ 0.6 and JPEG 85 oversharpens images that are not blurred. The model trained on the mix rises under all three conditions. The robustness-test values of the model trained only on the benchmark condition were measured without direction averaging (1 direction), and that model's values on the benchmark condition are +2.61 dB with 1 direction and +2.87 dB with 8 directions. The values of the model trained on the mix are all with 8 directions.

Cell range ([4.4](#44-cell-range-limit)) and consistency ([4.5](#45-source-consistency-correction)) are the steps that tie the engine's restoration to the original, but after the network they were a loss. Even without them, the network's result differs less from the input when shrunk back than the previous 「Auto」 does (`research/learn/cons_probe.py`). The scores of the results with consistency and cell range applied are in `research/results/bench2/score_app_c.jsonl` and `score_app_c_cons.jsonl` · `score_app_c_clamp.jsonl` · `score_app_c_cons_clamp.jsonl`.

### 9.13 Gray matching and cell-grid removal

**Gray matching.** On gray (R = G = B) input, the channel difference of the result was up to 8 levels with the 2× network and up to 18 levels with the 4× network, and it is 0 since gray matching ([4.24](#424-gray-matching)) was added. `tests/cnn_engine.js` ⑨ checks, with 1 · 8 directions, at 2 · 3 · 6×, under 「Perceptual」 and on images with alpha, that the result of a gray image is gray, that in an image mixing gray and color only the gray side changes, and that tile seams are 0.

It is not a process meant to raise PSNR, but whether PSNR goes down was measured. Among the validation patches of the real-image benchmark, 24–27 patches per condition have gray cells, and the PSNR change of these patches is −0.004 to +0.003 dB as the mean per condition. The worst patch is −0.125 dB. It is a logo whose ground truth is gray, and the difference comes from 8-bit rounding, so it stayed the same when the order of clipping was changed.

**Cell grid.** Viewed at high magnification, the network's result shows a faint mosaic the size of an original pixel (cell). The grid metric $`G`$ is measured as defined in [4.25](#425-cell-grid-removal) (`research/learn/grid_check.py`, the median over the patches). 1 means the same amount as the ground truth, and the larger it is, the more the grid stands out. The grid metrics in this section were measured with the 4× JPEG weights of the time when cell-grid removal was designed (trained for 45,000 iterations on the benchmark condition).

| 4× JPEG input, 62 validation patches | Bilinear | Bicubic | Previous 「Auto」 | Network, 1 direction | Network, 8 directions | Linear least squares 7×7 |
|---|---|---|---|---|---|---|
| Grid metric G | 1.09 | 1.18 | 1.15 | 1.43 | 1.42 | 1.85 |

The grid does not come from a lack of training. It remains with more training (1.55 at 30,000 iterations → 1.43 at 45,000 iterations) and with direction averaging (1.43 → 1.42). The linear optimal upscaler fitted on the search patches is even larger, at 1.85 (`research/learn/wiener_probe.py`). It is a property of the estimate that minimizes error ([2.10](#210-a-learned-average-is-not-invented-detail)). Adding a linear function of the input's 3×3 neighbors to the result did not reduce it either (−0.03 dB, 1.55 → 1.58). By kind it is large for photos · paintings (1.8–1.9) and small for text · screens · comics (1.1–1.3).

**Threshold.** Cell-grid removal takes the result of a filter that removes the periodic components and puts the removed component back only when it is large (coring, [4.25](#425-cell-grid-removal)). The larger the threshold $`T`$, the more is removed. Below are the values measured on the 62 validation patches for the version whose passband correction has 5 taps (`research/learn/degrid_probe.py`). The PSNR difference is against the network's result before removal.

| Threshold T (8-bit levels) | 1-direction result: PSNR difference · G | 8-direction result: PSNR difference · G |
|---|---|---|
| Off | 0 · 1.43 | 0 · 1.42 |
| 2 | +0.013 dB · 1.23 | +0.004 dB · 1.24 |
| 4 | +0.015 dB · 1.16 | −0.010 dB · 1.17 |
| 6 | +0.008 dB · 1.13 | −0.032 dB · 1.15 |
| 10 | −0.024 dB · 1.10 | −0.092 dB · 1.11 |
| Applied everywhere (no coring) | −0.842 dB · 1.04 | −0.990 dB · 1.04 |

Removing everything without coring brings the grid down to 1.04, but PSNR falls by 0.8–1.0 dB. With $`T`$ at 4–6 the grid reaches the bicubic level (1.13–1.17) and the PSNR difference is −0.032 to +0.015 dB. For photos · paintings PSNR rises at any $`T`$ (+0.01 to +0.04 dB), and for text · screens · comics it falls when $`T`$ is large.

What went into the app is the version with a 3-tap correction and $`T = 5`$. On the search patches the 3-tap correction gives the same result as 5 taps (G 1.158 versus 1.166) and is better than the version without correction (1.215). A base with an additional zero at 1/2 of the period removed less of the grid (1.195) and was not used. The threshold was chosen on the 8-direction results of the 62 search patches (G 1.52 → 1.16, −0.020 dB) and confirmed on the 62 validation patches.

| App design (3 taps, T = 5), 62 validation patches | G | PSNR difference |
|---|---|---|
| 8-direction result | 1.42 → 1.155 | −0.019 dB |
| 1-direction result | 1.43 → 1.136 | +0.013 dB |

With the default 8 directions PSNR falls slightly. So cell-grid removal is applied only when the goal is 「Perceptual」 and the perceptual strength is above 0%. 「Accuracy」 keeps the network's result as is. `tests/cnn_engine.js` ⑧ checks that it is within 1 level of independently computed values, that the grid metric goes down, and that it does not run under 「Accuracy」.

### 9.14 Fine-class and group classifier

**Data and method.** From the new material of [9.11](#911-learned-restoration-real-image-benchmark), 1,958 originals and 13,138 samples were used. The features are the same 27 as for the 9-class classifier, and the fine 12 classes are told apart in one go by multinomial logistic regression (`research/classifier/train_fine.py` → `AUTO_FINE`). The pairing of the fine 12 classes with the four weight groups is in the table of [4.26](#426-fine-12-class-and-group-classifier). Summing the fine-class probabilities by kind gives the 9 classes, and summing them by weight group gives the groups. Validation is 6-fold cross-validation grouped by original, with the samples from the same original kept in one group.

| Decision | Accuracy |
|---|---|
| Fine 12 classes | 66.1% |
| 9 classes (sum of fine-class probabilities) | 67.6% |
| 9 classes (the old 9-class classifier applied to the same data, not cross-validated) | 46.5% |
| Four weight groups | 94.9% |
| Weight group, only samples with confidence 0.7 or more (91% remain) | 97.8% |

The accuracy by group is natural images 98.3%, vector graphics 93.1%, text and screens 93.9% and comics 91.7% (`research/results/classifier/train_fine_report.json`). Where the fine-class decision goes wrong is almost always inside the same group. Vector illustration, vector line art and logo get mixed with one another, and painting, woodblock print and drawing get mixed with one another. So the weights are chosen by group, not by fine class, and when the confidence is below 0.7 (`AUTO_ROUTE_MIN`) the general weights and the overall (all) setup are used.

The 46.5% here is on different data from the 92.9% of [9.5](#95-classifier). The 92.9% is the cross-validation on the 567 images of `data/ds`, and the 46.5% is the same classifier applied to the new real-image material. The old classifier sees most real paintings · drawings · prints as photos. Even when shown the whole images of the benchmark, it judged 14 of the 16 paintings and 11 of the 16 drawings · prints to be photos.

**The 9-class decision was not changed.** Replacing the 9-class decision with the sums of the new classifier and running the engine path (presets and search values) as is made the results worse. Over the 248 validation cases of the real-image benchmark (2 · 4× × clean input · JPEG input) the mean was −0.403 dB, and 90 of the 124 cases whose kind changed got worse (`research/results/bench2/engine_auto_fine9.jsonl`). This is because the presets and search values are tuned to the old classifier's decisions. For pictures drawn on paper (drawings · prints · woodblock prints · paintings), the 「Photo」(사진) settings fit better than the 「Line art」(선화) · 「Illustration」(일러스트) settings.

So the 9-class classifier is left as is, and the retrained classifier is used only to decide the weight group. The group is used for choosing the weights of learned restoration ([4.27](#427-learned-restoration-adoption-by-auto-and-the-perceptual-setup)) and for the perceptual setup ([9.15](#915-perceptual-panel)). v1.4.0 ships only four sets of general weights (`AUTO_CNN_SPEC` is empty), so what currently depends on the group is the perceptual setup. To change the 9-class decision, the presets and search values would have to be retuned together ([11. Limitations](#11-limitations)).

### 9.15 Perceptual panel

What to add on top of learned restoration under 「Perceptual」, and how much, cannot be decided by the error against the ground truth, because it is a matter of choosing what looks better to the eye. So it was decided by a panel in which several judges look at the candidates side by side and choose (`research/panel`, results in `research/results/pop_panel` · `pop_panel4`).

**Procedure.** The judges are language models that look at images, and two models are assigned alternately. One comparison sheet holds the reference (the ground-truth patch) and up to five candidates in slots of 384×384 pixels at 1:1 (1184×832 pixels). The patches are 24 search patches of the real-image benchmark, 3 per kind, and the input is clean input. There are three rounds.

1. **Round 1 (9 judges).** For each candidate, the strength of nine defects (halo · knife-edge contours · staircase · lack of sharpness · noise and grain · banding · invented patterns · color bleeding · shape change) is recorded as none · weak · clear. A candidate passes if 7 or more judges saw no 「clear」(뚜렷함) defect at all. Calibration sheets containing the ground truth as is · oversharpened · blurred · nearest neighbor are shown along with them, and an answer batch (judge × image group) that did not recognize those defects is not counted.
2. **Round 2 (31 judges).** For each patch, the best of the candidates that passed is picked. The top 5 by vote share remain.
3. **Round 3 (11 judges).** The judges pick again among the remaining candidates, which decides the winner for each patch.

**2× (10 candidates).** Two based on the engine (the previous 「Auto」) and eight based on learned restoration. These are the round 1 results (195/240 passed). One judge's natural-image batch (8 patches) was screened out by the calibration sheets, so the denominator of the passing votes is 208 (`g1_votes.json`).

| Candidate | Patches passed | Passing votes | Defects most often marked as clear (votes) |
|---|---|---|---|
| Learned · Perceptual 50% + texture 25% | 24/24 | 207/208 | shape change 1 |
| Learned · Perceptual 50% + directional smoothing 30% | 24/24 | 206/208 | shape change 2, knife-edge contours 1, invented patterns 1 |
| Learned · Perceptual 50% | 24/24 | 205/208 | shape change 3, halo 1, knife-edge contours 1 |
| Learned · Perceptual 150% | 24/24 | 205/208 | shape change 3, halo 1, knife-edge contours 1 |
| Learned · Perceptual 25% | 24/24 | 204/208 | shape change 2, halo 1, staircase 1 |
| Learned · Perceptual 100% | 23/24 | 204/208 | shape change 3, knife-edge contours 2, invented patterns 2 |
| Learned · Accuracy | 22/24 | 204/208 | shape change 2, halo 1, knife-edge contours 1 |
| Learned · Perceptual 50% + contour redrawing 50% | 22/24 | 190/208 | halo 13, shape change 6, knife-edge contours 2 |
| Engine · Perceptual 100% | 5/24 | 54/208 | halo 112, invented patterns 69, shape change 66 |
| Engine · Accuracy | 3/24 | 58/208 | halo 105, invented patterns 66, shape change 62 |

Round 1 split clearly. The candidates based on learned restoration have 91–100% passing votes (22–24/24 patches), and those based on the engine 26–28% (3 · 5/24 patches). The engine-based candidates failed because of halo (105–112 votes of 「clear」). These are the vote shares by group in round 2 (before position correction).

| Candidate | Natural images (8) | Vector graphics (7) | Text and screens (6) | Comics (3) | All (24) |
|---|---|---|---|---|---|
| Learned · Perceptual 150% | 29% | 28% | 23% | **35%** | **28%** |
| Learned · Perceptual 50% + directional smoothing 30% | **29%** | 28% | 23% | 24% | 26% |
| Learned · Accuracy | 21% | 28% | **30%** | 30% | 26% |
| Learned · Perceptual 25% | 27% | **29%** | 24% | 26% | 26% |
| Learned · Perceptual 50% + texture 25% | 26% | 28% | 23% | 22% | 25% |
| Learned · Perceptual 50% | 25% | 24% | 27% | 24% | 25% |
| Learned · Perceptual 100% | 18% | 28% | 27% | 32% | 25% |
| Learned · Perceptual 50% + contour redrawing 50% | 19% | 6% | 25% | 6% | 15% |
| Engine · Accuracy | 4% | 0% | 0% | 0% | 2% |
| Engine · Perceptual 100% | 2% | 0% | 0% | 1% | 1% |

Rounds 2 and 3 could not separate the candidates based on learned restoration from one another. The vote shares gathered near chance (25% with four candidates), and the judges' confidence was low 68% · medium 32% in round 2 and low 93% in round 3. Only two things from this panel were used in the app: that learned restoration is the base at 2× as well, and that contour redrawing is not added (13 halo votes in round 1, a vote share of 15% in round 2).

**Position bias.** When they could not tell the candidates apart, the judges picked the slot right next to (A) or below (C) the reference. On the four-candidate sheets of 2× round 2 it was A 36% · C 39% · B 14% · D 11%, and 2 of the 11 judges of 2× round 3 picked C on all 24 sheets. Correcting the weight of the votes by the per-position win rate changes the winner of 2× round 2 in 13 of the 24 patches (in 3 of them, a candidate that shared first place before the correction became the sole winner). So two things have been used since then. The order of the candidates is rotated by the judge's number so that each candidate is placed in each position almost the same number of times (position balancing, `balance` in `make_grid.py`), and the vote shares are corrected by the per-position win rate (position correction, `tally_grid.py`). The 2× round 2 table above shows the values before correction, and the corrected recount is in `research/results/pop_panel/adj/`.

**4× (5 candidates, position-balanced).** The panel was run again at 4×, where differences are visible, keeping only the strengths. The candidates are Engine · Perceptual 100%, Learned · Accuracy, and Learned · Perceptual 50% · 100% · 150%. These are the round 1 results (65/120 passed, 16 patches).

| Candidate | Patches passed | Passing votes | Defects most often marked as clear (votes) |
|---|---|---|---|
| Learned · Perceptual 100% | 16/24 | 166/216 | shape change 40, lack of sharpness 28, staircase 2 |
| Learned · Perceptual 150% | 16/24 | 166/216 | shape change 41, lack of sharpness 26, invented patterns 5 |
| Learned · Perceptual 50% | 16/24 | 163/216 | shape change 37, lack of sharpness 31, staircase 4 |
| Learned · Accuracy | 16/24 | 162/216 | shape change 39, lack of sharpness 30, staircase 6 |
| Engine · Perceptual 100% | 1/24 | 17/216 | shape change 113, halo 105, invented patterns 103 |

The four candidates based on learned restoration passed on the same 16 patches, and Engine · Perceptual 100% on only one. No candidate passed on 2 photo, 2 painting, 2 drawing-and-print and 2 document patches, because at 4× many votes marked lack of sharpness and shape change as clear. Rounds 2 and 3 looked at the same candidates, so the votes of the 42 judges were pooled. The values in the table are corrected vote shares, with the vote counts before correction in parentheses.

| Candidate | Natural images (2) | Vector graphics (7) | Text and screens (4) | Comics (3) | All (16) |
|---|---|---|---|---|---|
| Learned · Accuracy | **31% (26/84)** | **42% (97/294)** | **34% (51/168)** | 23% (32/126) | **36% (206/672)** |
| Learned · Perceptual 50% | 24% (17/84) | 32% (88/294) | 23% (42/168) | **31% (32/126)** | 28% (179/672) |
| Learned · Perceptual 100% | 19% (15/84) | 16% (56/294) | 18% (38/168) | 21% (31/126) | 17% (140/672) |
| Learned · Perceptual 150% | 20% (20/84) | 11% (53/294) | 25% (37/168) | 24% (31/126) | 17% (141/672) |

Overall, Accuracy and Perceptual 50% were picked more often than Perceptual 100% · 150%. By vote count it is 31% · 27% versus 21% · 21%. The difference between Accuracy and Perceptual 100% · 150% is 0.10, and the standard error is 0.024. The difference between Perceptual 50% and Perceptual 100% is 0.06. Comics are the only group in which Perceptual 50% comes first. However, the vote counts for comics, 32 · 32 · 31 · 31, do not separate, and Perceptual 50% moves ahead only after position correction. Engine · Perceptual 100% went on to rounds 2 and 3 only on the one patch that passed round 1 and received 6 of the 42 votes there; it is left out of the table (`pooled23.json`).

**Conclusion.** For each group, the candidate with the highest corrected vote share was taken as the setup for 「Perceptual」 (`AUTO_POP`). Natural images · vector graphics · text and screens get a perceptual strength of 0% (nothing added), and comics 50%. If the group confidence is below 0.7, the 0% of the overall (all) winner is used. This setup is applied only when the goal is 「Perceptual」 and 「Auto」 has picked learned restoration, and the same values are carried over to other scales and inputs.

This conclusion comes with caveats. Within a group, the difference between first and second place is around one standard error. The judges' confidence was low 65% · medium 35% · high 1%, and the position bias was large at 4× too (C 68% on four-candidate sheets). The judges are language models, not people, and the panel was run only on clean input at 2 · 4× and on the 24 search patches (the 16 that passed, at 4×) ([11. Limitations](#11-limitations)). The sub-agent tokens spent over the three rounds were about 6 million for 4× and about 12 million for 2×.

### 9.16 Soft-source restoration

**Simulated data.** To judge by the adoption rule, ground truth is needed, so soft sources were made backwards from sharp originals (`research/soft/make_soft.py`). From the 118 unprocessed originals of `data/ds`, the central 480×480 is cut out as the ground truth. The originals were split alternately within each kind into 61 search images and 57 validation images, and the same original is in only one side. There are 25 kinds of soft source for 2× (240×240) per original. The ones for 4× (120×120) are made the same way, for 5,900 cases in all.

| Group | How it is made |
|---|---|
| 6 kinds of sharp originals (images that must not be touched) | Linear-light area averaging, Lanczos shrinking, JPEG quality 60 · 75 · 90 · 95 of the area average |
| 7 kinds of already enlarged images | The ground truth shrunk smaller and enlarged again in gamma values: bicubic 1.5 · 2 · 3 · 4×, bilinear 2 · 3×, Lanczos 2× |
| 5 kinds of blurred images | Area averaging with Gaussian blur σ 0.5 · 0.7 · 1.0 · 1.5 · 2.5 |
| 7 kinds of soft JPEG | Bicubic 2× (quality 90 · 75), bilinear 2×, bicubic 3 · 4×, Gaussian σ 1.0 · 1.5 (quality 90) |

**Method comparison.** On the 2× of the 61 search images, compared with enlarging the soft source directly with learned restoration (`soft_run.js`, `soft_report.py`).

| Soft source | Processing | PSNR difference | Images improved |
|---|---|---|---|
| Sharp (area average) | Shrunk to ½ and restored | −6.78 dB | 0/61 |
| Sharp (area average) | No shrinking, 「For blur · JPEG」 weights | −2.32 dB | 1/61 |
| Bicubic 2× | Catmull–Rom without the network | −0.06 dB | |
| Bicubic 2× | ½, for clean images | +1.64 dB | 52/61 |
| Bicubic 2× | ½, for blur · JPEG | +1.19 dB | |
| Bilinear 2× | ½, for clean images | +0.82 dB | |
| Bilinear 2× | ½, for blur · JPEG | +1.60 dB | 50/61 |
| Lanczos 2× | ½, for clean images | +1.71 dB | 51/61 |
| Bicubic 2× JPEG 90 | ½, for clean images | +0.96 dB | 49/61 |
| Bicubic 1.5× | ½, for clean images | +0.04 dB | |
| Bicubic 1.5× | No shrinking, 「For blur · JPEG」 weights | +1.06 dB | |
| Bicubic 3× | ⅓, for clean images | +0.72 dB | 50/61 |
| Bicubic 4× | ¼, for clean images | +0.39 dB | 47/61 |
| Gaussian σ 1.0 | No shrinking, 「For blur · JPEG」 weights | +2.78 dB | 55/61 |
| Gaussian σ 1.5 | ½, for blur · JPEG | +1.09 dB | 51/61 |
| Gaussian σ 2.5 | ½, for blur · JPEG | +0.43 dB | |

Three things can be seen. First, on an already enlarged image learned restoration is almost the same as uncorrected interpolation (−0.06 dB). This agrees with the explanation of [2.11](#211-the-starting-point-is-what-the-image-holds-not-its-pixel-count) that the network finds nothing to do on a soft input. Second, shrinking to the size the image holds and then restoring raises it greatly. Which weights are better depends on how it was enlarged (bicubic suits 「For clean images」, bilinear and Gaussian blur suit 「For blur · JPEG」). Third, the same processing hurts a sharp original badly. So a detection that tells the images apart one by one is needed. The values for ⅓ and ¼ are from the tool going from the shrunk image to the target in one pass. The app handles these two in two steps at 2×, so they were left out of the candidates of 「Auto」.

**Learning the rule.** On the search images, a decision tree is grown greedily from the features measured by the app's own code ([4.28](#428-soft-source-detection-and-restoration), `soft_app.js --featonly`) and the gain of each processing (`soft_tree.py`). The reward is the gain minus 25 times the loss. The aim is a cautious rule by weighing the worsening side heavily. The depth is 4, a leaf needs at least 32 images, and the gate is $`\kappa_2 \ge 0.6`$. On the 1,525 search images, this rule touched 411, improved 401 and worsened 7 (overall mean +0.390 dB, worst −0.12 dB). If the best processing were known beforehand for each image, the upper bound that could be obtained is +1.135 dB.

**The first rule was rejected.** At first every processing (no shrinking with the 「For blur · JPEG」 weights, ⅔ · ½ · ⅓ · ¼) was a leaf. On the validation images, at 2× it improved 512 (88%) of the 584 touched with a mean of +0.454 dB, but it touched 2 sharp originals and gave −7.07 dB and −6.42 dB. At 4× only 396 (63%) of the 629 touched improved, the mean was +0.003 dB, and it touched 8 sharp originals. All 10 touched were "no shrinking with the 「For blur · JPEG」 weights". So the processing was narrowed to ⅔ and ½, only 2× was kept, and the rule was learned again.

**Validation of the shipped rule.** The app's own detection and processing path are applied as they are to the 1,425 validation images (57 originals × 25 kinds, 2×) (`soft_app.js --split val`, 1 direction). The baseline is learned restoration with the same settings and only the restoration turned off.

| Soft source | Images | Touched | Improved | Worsened | Mean gain (touched) | Worst |
|---|---|---|---|---|---|---|
| Gaussian σ 0.7 | 57 | 3 | 0 | 3 | −0.39 dB | −0.60 dB |
| Gaussian σ 1.0 | 57 | 7 | 5 | 2 | +1.28 dB | −2.11 dB |
| Gaussian σ 1.0 JPEG 90 | 57 | 2 | 0 | 2 | −1.80 dB | −2.84 dB |
| Gaussian σ 1.5 | 57 | 44 | 44 | 0 | +1.23 dB | +0.24 dB |
| Gaussian σ 1.5 JPEG 90 | 57 | 19 | 19 | 0 | +1.00 dB | +0.23 dB |
| Gaussian σ 2.5 | 57 | 25 | 25 | 0 | +0.45 dB | +0.08 dB |
| Bicubic 1.5× | 57 | 1 | 0 | 1 | −2.13 dB | −2.13 dB |
| Bicubic 2× | 57 | 30 | 29 | 1 | +2.56 dB | −2.02 dB |
| Bicubic 2× JPEG 90 | 57 | 29 | 28 | 1 | +1.91 dB | −1.56 dB |
| Bicubic 2× JPEG 75 | 57 | 25 | 25 | 0 | +2.17 dB | +0.04 dB |
| Bilinear 2× | 57 | 28 | 27 | 1 | +2.44 dB | −1.62 dB |
| Bilinear 2× JPEG 90 | 57 | 20 | 17 | 2 | +1.98 dB | −1.58 dB |
| Lanczos 2× | 57 | 23 | 22 | 1 | +2.78 dB | −0.05 dB |
| Bicubic 3× | 57 | 19 | 17 | 2 | +0.50 dB | −0.49 dB |
| Bicubic 3× JPEG 90 | 57 | 17 | 12 | 4 | +0.24 dB | −0.68 dB |
| Bilinear 3× | 57 | 27 | 27 | 0 | +0.69 dB | +0.13 dB |
| Bicubic 4× | 57 | 36 | 35 | 1 | +0.35 dB | −0.05 dB |
| Bicubic 4× JPEG 90 | 57 | 10 | 8 | 2 | +0.13 dB | −0.09 dB |
| Six kinds of sharp originals and Gaussian σ 0.5 | 399 | 0 | 0 | 0 | | |
| Total | 1425 | 365 | 340 | 23 | +1.345 dB | −2.84 dB |

Of the 365 touched, 340 (93%) improved, and the mean over all the validation images is +0.344 dB. On the touched images, SSIM rose by +0.106 on average and the edge direction error was −14.6%. The 342 sharp originals and the 57 of Gaussian σ 0.5 were not touched even once. The detection took a median of 414 ms and a maximum of 691 ms on single-threaded Node. It passes all four conditions of the adoption rule (mean rises, 2/3 or more improve, SSIM within −0.003, direction error within +10%).

The rule is cautious. It turns on only about half of the images enlarged 2× (30 of the 57 bicubic 2×). The images it does not turn on are the same as the baseline, so nothing is lost.

**Through the whole 「Auto」 flow.** A value measured on the rule alone can differ from the behavior of the product. So the 「Auto」 button was actually pressed and measured again (`soft_app.js --auto`). On all 365 images that the rule touched and 120 randomly chosen images among those it did not touch, 「Auto」 with the detection on is compared with 「Auto」 with it off. The off side is the old flow as it was, through classification, preset, large-scale restoration search values and learned restoration adoption.

| Range | Touched | Improved | Worsened | Mean gain | Worst | SSIM | Edge direction error |
|---|---|---|---|---|---|---|---|
| Total | 351 | 326 (93%) | 23 | +1.317 dB | −2.84 dB | +0.1055 | −14.2% |
| Document | 64 | 56 | 7 | +0.388 dB | −0.84 dB | +0.0817 | −4.2% |
| Illustration | 89 | 89 | 0 | +1.361 dB | +0.06 dB | +0.0385 | −18.9% |
| Line art | 64 | 61 | 3 | +1.497 dB | −0.68 dB | +0.1701 | −23.1% |
| Logo | 11 | 7 | 4 | +0.074 dB | −2.84 dB | +0.0018 | +124.4% |
| Comic | 65 | 62 | 2 | +2.800 dB | −0.17 dB | +0.2430 | −25.3% |
| Painting | 1 | 0 | 1 | −1.618 dB | −1.62 dB | −0.0383 | +28.5% |
| Photo | 23 | 21 | 2 | +0.898 dB | −2.13 dB | +0.0414 | +2.3% |
| UI | 34 | 30 | 4 | +0.553 dB | −2.02 dB | +0.0227 | −0.4% |

Of the 365 images, 14 were cancelled by 「Auto」 because the shrunk image was classified as pixel art (illustration 12, document 1, line art 1). On the 120 untouched images, the settings of the two 「Auto」 were the same. By processing: 252 images of ½ · for blur +1.550 dB, 42 images of ½ · for clean images +1.211 dB, 57 images of ⅔ · for blur +0.367 dB. On the 18 images where the off 「Auto」 had picked DCCI rather than learned restoration, it was +3.168 dB. Over all 1,425 validation images, the mean is +0.324 dB.

**Large images (images with several patches).** The images of the simulated data are 240×240, so the detection has a single patch, and that patch always starts at the first pixel of the image. A real image has several patches, and their positions depend on the image size. To compare this path with the ground truth, the validation originals were cut again to sizes close to their own size (`make_soft_big.py`, 24 originals, short side of the soft source 300–528 pixels · long side 444–960 pixels, 2–8 patches, 8 variants, 368 cases). Each original was cut to two kinds of size. One is a size at which the patch positions of the old method (rounding an even division) are all even, and the other is a size that has odd ones mixed in.

| Images already enlarged 2× (bicubic · bilinear · Lanczos · bicubic JPEG) | Images | Turned on at the old positions | Turned on at multiples of 48 |
|---|---|---|---|
| Size whose old positions are all even | 96 | 48 | 48 |
| Size whose old positions include odd ones | 88 | 15 | 41 |

The old positions missed enlarged images at sizes with odd ones mixed in. The shrinking grid measured inside the patch was off by one pixel from the image's grid, so what is lost when shrinking and enlarging back read as large ($`\kappa_2`$ 0.11 became 0.33 on a test image). Placing the patch positions at multiples of 48 makes the detection at the two sizes similar ([4.28](#428-soft-source-detection-and-restoration)). A 240×240 image has a single patch at position 0, so the earlier validation results are unchanged.

| 368 cases, positions at multiples of 48 | Touched | Improved | Worsened | Mean gain (touched) | Worst | SSIM | Edge direction error |
|---|---|---|---|---|---|---|---|
| Total | 92 | 91 (99%) | 1 | +2.991 dB | −0.12 dB | +0.2274 | −35.3% |
| Document | 22 | 22 | 0 | +0.915 dB | | | |
| Illustration | 8 | 8 | 0 | +2.412 dB | | | |
| Line art | 13 | 13 | 0 | +1.647 dB | | | |
| Comic | 39 | 39 | 0 | +5.256 dB | | | |
| UI | 10 | 9 | 1 | +0.936 dB | | | |

The 92 sharp originals (area average and its JPEG) were not touched, and the mean over all 368 cases is +0.748 dB. The 31 cases newly turned on by fixing the positions averaged +3.17 dB, and 30 of them improved. Conversely, 8 cases were turned on at the old positions but turned off at the new ones. Had the old judgment stood, these 8 would have gained +1.22 dB on average (6 improved and 2 worsened, one of them +8.19 dB). The judgment changed because the chosen patches changed, and since the images turned off are the same as the baseline, only that gain was lost. The 16 paintings were not turned on at either set of positions.

**To be clear about.**

- The validation images were looked at **twice**. After the first rule was rejected, the processing was narrowed and learned again. The second rule was not changed after seeing the validation results. The validation on large images was done once, after the patch positions were fixed.
- **Logos** have only 2 originals per group, and only 7 (64%) of the 11 touched improved, so that kind alone falls short of 2/3. The worst case is also a logo (a slightly blurred logo as JPEG, −2.84 dB).
- **Paintings** had 1 touched image, and that 1 got worse. Brush strokes are a texture the network does not know how to restore, so the rule hardly touches them.
- The 23 that got worse are images on the border between sharp and soft (Gaussian σ 0.7 · 1.0, bicubic 1.5×). Even though the rule is cautious, this border could not be separated completely.
- The soft sources of the simulated data are cleanly enlarged images, Gaussian blur and JPEG. The defocus and camera shake of real photos and images that were shrunk and re-saved many times are out of scope. On one real photo, 「Auto」 did not turn it on.
- 「Auto」 does not turn it on at 4× and other scales. The 4× rule did not pass the adoption rule in validation, and the remaining scales were not measured.

---

## 10. Strengths

**Restoration honest to the information.** In the restoration stage it creates no new extremes (cell range) and fits the result so that shrinking it back gives the original (consistency). Corrections on top are added only as much as the user turns them on.

**Restoration that has learned but does not invent.** Learned restoration decides the new pixels with a small convolutional network (about 126,000 weights) trained on pairs of downscaled images and their originals. On the 62 validation patches of the real-image benchmark it gained +5.75 dB on 2× clean input (62/62), +3.65 dB on 4× clean input (62/62) and +2.53 dB on 4× JPEG input (59/62) over the previous 「Auto」 ([9.11](#911-learned-restoration-real-image-benchmark)). It only gives the average that minimizes error, so it does not paint in texture or letters that were not in the original ([2.10](#210-a-learned-average-is-not-invented-detail)).

**Auto that knows the kind.** It decides by 9-class classification (92.9%), a search over 1.52 trillion settings, and measurements taken on each image. The fine 12-class and group classifier sorts the image once more into four weight groups (94.9% by group in cross-validation on the real-image material, [9.14](#914-fine-class-and-group-classifier)). It writes on screen what it based the decision on.

**Restoring soft sources selectively.** An image that was already enlarged or smeared is first shrunk to the size it actually holds and then restored with learned restoration. At 2×, 「Auto」 measures the image and turns it on; on the 1,425 validation images, 93% of the touched images improved and not a single sharp original was touched ([9.16](#916-soft-source-restoration)).

**Adopted only by measurement.** 「Auto」 switches to learned restoration only for the entries that passed the adoption rule (mean PSNR rises · at least 2/3 of the patches improve · SSIM drop within 0.003 · edge direction error within +10%) on the validation patches of the real-image benchmark. A clean image is measured once more on that image, and learned restoration is used only when it is closer to the original than the settings already decided. A value that numbers cannot settle (the perceptual strength) was decided with the perceptual panel ([9.15](#915-perceptual-panel)).

**Restoration finished at the original resolution.** DCT restoration that measures and removes the noise spectrum, JPEG restoration that respects the file's quantization tables, and RL deconvolution are done before upscaling.

**Graphics with living lines.** Directional smoothing and signed-distance redrawing produce sharp lines without staircases. For pixel art, each subsample picks only colors from the original palette, and new colors appear only in the antialiasing of contours.

**Honest user settings.** Checkboxes and sliders work exactly as set (for the initial value of 「Upscale in stages」 being decided by measurement right after an image is opened, see [Choosing settings yourself](#choosing-settings-yourself) in section 1; for this checkbox being locked with the learned restoration kernel, see [3.5](#35-staged-upscaling)). Only the 「Auto」 button automates, and the indicator merely reports measurement results.

**Not bound by size.** With the tile cache and per-tile-row PNG compression, results of hundreds of millions of pixels are saved without holding the whole uncompressed result in memory. Auto scale picks only scales that can be processed to the end within the memory budget.

**Screen = saved file.** With the same kernel, margins and global grids, what you see on screen is exactly what is saved. Learned restoration too has 0 tile seams, and its WebAssembly and JS versions are bit-for-bit identical, so the results of workers, the main thread and saving are the same.

**Band-free 8 bits.** Coordinate-determined dither nearly halves the banding metric while leaving exact colors, grays and tile seams as they are.

**Phone colors kept intact.** It reads the original profile, processes Display P3 photos as P3, and saves with a self-generated P3 profile and cICP attached.

**Privacy and portability.** No server and no installation, and images never leave the device. Even the weights of learned restoration and the WebAssembly kernel are inside the single file (about 3 MB), so it is easy to keep and move.

---

## 11. Limitations

**It does not invent.** Detail not recorded in the original (a single strand of hair, small text) cannot be brought back. It does not paint in plausible shapes the way a generative model does, so a very blurry original stays blurry even when enlarged. The same goes for learned restoration, which only gives the average where the answer cannot be known ([2.10](#210-a-learned-average-is-not-invented-detail)).

**Scope of soft-source restoration.** 「Auto」 turns on only at 2× in width and height, and only ⅔ and ½. The 4× rule did not pass validation, and the other scales were not measured. Because the rule is cautious, about half of the images enlarged 2× are left as they are. An image whose pixel grid is off from the image's first pixel because its edges were cut after enlarging reads as sharp and is not turned on. Some images also got worse in validation (23 of the 351 touched, the worst −2.84 dB). The gain was not measured for softness that the simulation does not have, such as the defocus or camera shake of real photos. Turning it on directly for a sharp image loses detail ([9.16](#916-soft-source-restoration)).

**Texture revival is grain.** It matches the amount of texture, but the position and shape are invented noise, so raising the strength makes it look like noise. At 100% paintings overshoot greatly. For illustrations the effect is small, and flat graphics improve only about half the time at any strength. It is recommended only at low strength for photos and paintings ([9.8](#98-texture-revival)).

**「Perceptual」 adds no information.** It redraws the edges and contrast the source holds so they stand out, but creates no detail the source lacked. On images whose edges are already steep, such as line art, documents, UI and logos, only a little over half of the cases improve (20/35). A blurry result, such as a very small source upscaled a lot, stays blurry with 「Perceptual」 ([9.10](#910-perceived-sharpness)). On 4× documents it brightens the background around letters by 2–4 levels. The change stays within the neighborhood range, but on a uniform background it shows as a band. Reducing the local contrast term on flat backgrounds has not been tried.

**Learned restoration fits best under the conditions it was trained on.** The clean-image weights were trained on images downscaled by linear-light area averaging, and the JPEG weights on images with blur (σ up to 0.9) and JPEG compression (quality 55–98) added to that. Outside these conditions the gain can shrink or reverse. An image that was originally JPEG and was re-saved as PNG receives the clean-image weights. Telling such images apart by the 8-pixel grid contrast was tried, but the distributions overlapped, with medians of 1.004 for clean images · 1.089 for JPEG 85. For lossy-compressed WebP · AVIF · HEIC there are no weights trained on their artifacts, so 「Auto」 does not use learned restoration. The strength of the blur is not given as an input, so on the benchmark condition (blur σ 0.6 · JPEG 85) it gives up 0.34 dB to a model trained only on that condition (+2.87 dB versus +2.53 dB, [9.12](#912-learned-restoration-design-choices)). Feeding the app's blur estimate in as a condition has not been tried. Direction averaging with 8 directions takes eight times as long.

**Auto scale and clean images.** Under auto scale, 「Auto」 first works out the budget of the engine settings at each scale. If the file is JPEG and that scale is an adopted entry, then when the engine settings are not guaranteed it works the budget out once more with the learned restoration settings and picks that scale if that is guaranteed. If the scale picked is one where only the engine settings are guaranteed, learned restoration is not used ([3.7](#37-auto-scale)). For a clean image, the scale is picked first with the budget of the engine settings, and learned restoration is measured and switched to afterwards, because whether to use learned restoration on a clean image is settled only by measuring on that image. So for a clean image the budget counted when picking the scale and the budget of the settings actually used can differ.

**Limits of the perceptual panel.** The judges are not people but language models that look at images. In the 4× panel the confidence was 「low」(낮음) in 65% of the answers, and the position bias was large (slot C 68% on four-candidate sheets). The candidates were placed evenly over the positions and the votes corrected per position, but within a group the difference between first and second place is around one standard error. The panel was run only on clean input at 2 · 4×, and the patches are the 24 search patches (at 4×, the 16 that passed round 1). The same setup is carried over to other scales and to JPEG input. A candidate with only cell-grid removal turned on was not judged ([9.15](#915-perceptual-panel)).

**The 9-class classifier and real-world pictures.** The 9-class classifier sees most real paintings · drawings · prints as photos (9-class accuracy of 46.5% on the real-image material). The presets and search values are tuned to those decisions, so changing only the classifier makes the results worse (mean −0.403 dB over the 248 validation cases). Changing it would require retuning the presets together ([9.14](#914-fine-class-and-group-classifier)).

**Logos and comics only for JPEG input.** They did not pass the adoption rule on re-measured clean input, so large-scale restoration search values are not used for clean input such as PNG. An image that was originally JPEG and was re-saved as PNG is treated as clean input even if it has JPEG artifacts. Clean logos · comics can also use learned restoration, after measuring on that image, if their entry is one where learned restoration is adopted ([3.6](#36-auto)).

**Illustrations not adopted.** Results were mixed across conditions, so large-scale restoration search values are not used. There is room to look again with other degradations (strong noise, different blur, originally sharp originals) and larger images.

**Search range.** The search is based on small patches (64px input) and 3 images per kind. Sharpening amount, overshoot and the like tended to stick to the ends of their ranges, and widening the ranges gained within +0.1 dB.

**Auto scale looks only at memory.** There is no processing time limit. At 8× the result is hundreds of megapixels. The memory budget is an estimate of device memory, so 「guaranteed」(보장) is relative to this budget. This is because browsers do not report remaining memory accurately.

**Tonal range of 8-bit input.** Input is read as 8 bits through the browser canvas. Dithering and 16-bit saving only preserve the new intermediate values created by upscaling; they cannot remove bands that were already in the original (especially at 1× or on very flat areas). With dither off, 8-bit saving is simple rounding, so bands widen by the scale.

**Color management.** Wide gamut is preserved only up to Display P3. Originals with colors beyond P3, such as Adobe RGB · BT.2020 · ProPhoto, are reduced into P3, and the saved PNG gets a P3 profile. This is because canvases offer only sRGB and Display P3 as working color spaces. Still, the reduction is smaller than reading as sRGB (in CIE xy area, sRGB covers 53% of the BT.2020 triangle and P3 72%). Preserving the original profile as is would require reading without color conversion, processing in that encoding and reattaching the profile, so it is left as a separate feature. Browsers that do not support P3 canvases (e.g. current Firefox) read as sRGB as before. Pasted images are always treated as sRGB. If an AVIF keeps color information only inside the AV1 bitstream (sequence header) without a `colr` box, it is not read and the file is treated as sRGB (common encoders such as libavif write `colr`). Browsers without `DecompressionStream` (Safari 15.2–16.3) cannot decompress the compressed iCCP profile of a PNG, so PNGs that signal wide gamut only by iCCP without cICP are treated as sRGB. 「Auto」's analysis (classification · detail measurement · color auto) receives even P3 images from the browser as sRGB values when measuring, so it stays on the sRGB basis the classifier was trained on. The canvas saving path of browsers without streaming compression does not attach the P3 profile directly.

**Compression ratio assumption.** Auto scale counts the saved PNG's compression ratio as the maximum measured per scale on 47 images of the data plus a 10% margin (with 16 bits and texture on, 0.934 × 1.1, 102% of the uncompressed size). Images with much more noise than the 47 compress less than this assumption, so memory may run short during saving even at a 「guaranteed」 scale. The compression ratio was measured on results made with the engine's presets and large-scale restoration search values, and was not measured on results of learned restoration. The 「guaranteed」 of the learned restoration settings carries over the same compression ratio.

**Missing data.** The RGBA cache for classifier training (about 1.3 GB) and the DCCI grid experiment data (about 1.3 GB) are not in the repository because of their size. Both can be regenerated from the `data/ds` originals. The material of learned restoration (`data/learn`) is also outside the repository ([9.2](#92-data)).

---

## 12. Changelog

### v1.4.3 — Installation and updates

- The Update button in the top right opens installation and updates in a new tab. On first installation, you can return to the app once all required files are ready.

### v1.4.2 — Fix for endless recomputation when viewing large results

- **Computation now finishes even when more tiles are visible than the cache can hold.** When a large result was viewed fitted to the window and moved slightly, newly computed tiles pushed out visible ones, which were then computed again, over and over. Now only as many tiles as fit in the cache together are computed, and then it stops. In a test with all 20 tiles visible, 239 computations dropped to 5.
- **The memory estimate for learned restoration at 6 · 8 · 12× was far too high and is fixed.** With automatic scale, learned restoration was sometimes skipped because rendering was said not to be guaranteed, even though the image fit comfortably.
- **The time estimate is shown only from a speed measured under the same conditions.** After processing with a fast kernel and switching to learned restoration, the estimate came out several times too short. Now it appears only when the kernel, scale and direction averaging are the same.
- When saving as PNG, the progress bar moves with every tile. Once 「Auto」 has chosen learned restoration, the measurement for 「Upscale in stages」, which would not be used, is skipped.
- Learned-restoration results carried over with 「Save and update」 can still be drawn and saved in a version whose weights have changed.
- Upscaling results are byte-identical to v1.4.1.

### v1.4.1 — Fixes for faint transparency and for settings changed during 「Auto」

- **Faint transparency no longer turns black.** When upscaling with learned restoration, areas made up only of alpha below 24/255 (soft glows and shadows) lost their color and came out black. White at alpha 13 came out black. Now, when there is no color nearby to borrow, the area keeps its own color.
- **Settings changed while 「Auto」 is measuring are kept.** If you changed the scale or the goal while a clean image was being compared with learned restoration, the old values came back when the measurement finished. Now settings unrelated to the comparison, such as the goal and dithering, are left as they are, and if you changed a setting being compared, such as the scale or the kernel, that measurement is not applied.
- Results for opaque images are byte-identical to v1.4.0.

### v1.4.0 — Learned restoration, direction averaging, perceptual panel

- **Learned restoration (a new reconstruction kernel).** A small convolutional network trained on pairs of downscaled images and their originals (seven layers of 3×3 convolution, 48 channels, about 126,000 weights) decides the new pixels. It is used by choosing the kernel 「Learned restoration · small neural network (based on 2 · 3 · 4×)」 or the preset 「Learned restoration · small neural network」. Four sets of weights (2 · 4× × clean-image · JPEG) and the WebAssembly kernel are carried in the file, which brought the file to about 3 MB. 3× reduces the result of the 4× network by linear-light area averaging, and scales above 4× enlarge the 4× result with Catmull–Rom. On the 62 validation patches of the real-image benchmark it gains +5.75 dB on 2× clean input (62/62), +3.65 dB on 4× clean input (62/62) and +2.53 dB on 4× JPEG input (59/62) over 「Auto」 of v1.3.1 ([4.22](#422-learned-restoration-small-convolutional-network), [9.11](#911-learned-restoration-real-image-benchmark)).
- **WebAssembly kernel.** Convolutions are computed with WebAssembly SIMD. It is bit-for-bit identical to the JS version, and the speed of one core rose from 0.2–0.5 to 3–16 GMAC/s. Browsers without WebAssembly SIMD give the same result with the JS version ([8. Optimization](#8-optimization)).
- **Direction averaging.** The input is fed to the network several times, flipped and transposed, and the results are averaged. You choose among 「1 direction (fast)」 · 「4 directions (flips · 4× the time)」(4방향 (뒤집기 · 4배 시간)) · 「8 directions (most accurate · 8× the time)」(8방향 (가장 정확 · 8배 시간)), and the default is 8 directions. On the 62 validation patches of 4× JPEG input, 4 directions gain +0.206 dB (62/62) and 8 directions +0.252 dB (62/62) over 1 direction. Presets and 「Auto」 do not change this value ([4.23](#423-direction-averaging)).
- **Gray matching.** In cells whose receptive field is entirely gray, the result is made gray too. The channel difference on gray input, which was up to 8 levels with the 2× network · up to 18 levels with the 4× network, became 0 ([4.24](#424-gray-matching)).
- **Cell-grid removal.** The faint mosaic the size of an original pixel that remains in the result of learned restoration is removed only when the goal is 「Perceptual」 and the perceptual strength is above 0%. On the 62 validation patches of 4× JPEG input the grid metric goes down from 1.42 to 1.15 (bicubic 1.18), and PSNR is −0.02 dB (values measured with the 4× JPEG weights of the time of the design, [4.25](#425-cell-grid-removal), [9.13](#913-gray-matching-and-cell-grid-removal)).
- **Learned-restoration adoption by 「Auto」.** 「Auto」 picks learned restoration for the 69 entries that passed the adoption rule on the validation patches (all eight kinds other than pixel art at 2 · 3 · 4×, 21 entries at 6 · 8×). A JPEG file follows the table, and an image in a lossless format (PNG · BMP · GIF) uses it only when measuring on that image shows it is better. It is not used for lossy-compressed WebP · AVIF · HEIC. Under auto scale, for a JPEG file with an adopted entry, a scale that is not guaranteed with the engine settings is worked out once more with the memory of the learned restoration settings. The result of 「Auto」 differs from v1.3.1 for the entries where learned restoration is adopted ([4.27](#427-learned-restoration-adoption-by-auto-and-the-perceptual-setup)).
- **Fine 12-class and group classifier.** The fine 12 classes are told apart with the same 27 features as the 9-class classifier, and the probabilities are summed to decide among the four weight groups (natural images · vector graphics · text and screens · comics). In cross-validation on the real-image material the group accuracy is 94.9%, and 97.8% when looking only at samples with confidence 0.7 or more. The 9-class decision stays with the old classifier, because changing the decision made the engine path worse by a mean of −0.403 dB. This version ships only four sets of general weights, so for now the group is used to choose the perceptual setup ([4.26](#426-fine-12-class-and-group-classifier), [9.14](#914-fine-class-and-group-classifier)).
- **Perceptual panel and perceptual setup.** The strength to add on top of learned restoration under 「Perceptual」 was decided by a panel. Judges (language models that look at images) look in three rounds, 9 → 31 → 11. In round 1 at 2×, the candidates based on learned restoration had 91–100% passing votes and those based on the engine 26–28%. The corrected vote shares at 4× are Accuracy 36% · Perceptual 50% 28% · Perceptual 100% 17% · Perceptual 150% 17% (by vote count before correction, 31% · 27% · 21% · 21%), and comics were the only group in which Perceptual 50% came first. So when 「Auto」 picks learned restoration under 「Perceptual」, it sets the perceptual strength to 0% for natural images · vector graphics · text and screens and to 50% for comics, and leaves it at 0% when the group confidence is below 0.7 ([9.15](#915-perceptual-panel)).
- **Perceptual strength 0–150%.** The range was widened from 25–150%. 0% means the perceptual processing is not applied, and the result is the same as 「Accuracy」.
- **Soft-source restoration.** An image that was already enlarged once, a photo of a screen showing an enlarged image, or a smeared image is first shrunk to the size it actually holds (⅔ · ½ · ⅓ · ¼) and then restored with learned restoration. The shrunk image is sharp pixel by pixel, so it fits the conditions the network learned again. It is set per image and is off by default. 「Do not shrink」 does not shrink and only uses the 「For blur · JPEG」 weights ([2.11](#211-the-starting-point-is-what-the-image-holds-not-its-pixel-count), [3.11](#311-soft-source-restoration)).
- **Soft-source detection by 「Auto」.** At 2×, 「Auto」 measures the image (octave ratio, restoration test) and turns on ⅔ or ½. On the 1,425 validation images, 340 of the 365 touched improved (93%; mean +1.35 dB over the touched images), and sharp originals were not touched. Measured again through the whole 「Auto」 flow, it is 326 of the 351 touched, mean +1.32 dB. At other scales it only tells you 「Looks like a soft source」(무른 원본으로 보임) ([4.28](#428-soft-source-detection-and-restoration), [9.16](#916-soft-source-restoration)).
- **Fixed (a problem that v1.3.1 also had).** When a prepared original was reused at another scale, unsharp's automatic radius stayed at the value of the previous scale; this is fixed (only the reused case differs, by at most 1 level, and the result of the first run is byte-identical to the baseline). The perceptual strength row that showed even under 「Accuracy」 is also fixed.
- **Real-image benchmark and tests.** 2 · 3 · 4× × clean input · JPEG input are measured on 124 patches of 384×384 taken from CC0 · public-domain material (8 search and 8 validation patches per kind, 7 each for UI · comic), 6 · 8× on 80 patches of five kinds, and the robustness test under three JPEG conditions. Four tests were added (`cnn_engine.js` ✓ 46, `cnn_browser.js`, `e2e_auto_cnn.js`, `research/wasm/bench_conv.js`, [9.1](#91-invariants)).

### v1.3.1 — B-spline instead of browser interpolation for the original

- When the original is enlarged on screen (a newly opened image, the left side of Compare original, and the fill-in before tiles are computed), the app enlarges it itself with a cubic B-spline (B=1, C=0, the smoothest cubic, with no ringing) instead of browser interpolation. No pixel steps are visible. On a black-and-white checkerboard the screen values match an independently computed B-spline within one level. While dragging, the computed image is shifted and reused.
- The result shows its own pixels as they are (nearest neighbor) when zoomed in, and is smoothed only when zoomed out.
- On screens with a 3× pixel ratio the canvas is drawn 1:1 with the screen pixels, so the browser no longer blurs it by stretching it.
- Computation and saved results are the same as in v1.3.0.

### v1.3.0 — Help, manual and developer paper

- Three separate documents: **Help** (`help.html`, a plain-language guide and frequent questions), **Manual** (`instruction.html`, every screen element, setting, saving, memory, shortcut and troubleshooting) and **Developer paper** (`paper.html`, the Korean original of this README, with formulas as MathML). The tabs at the top switch between them, and the tab marker moves over like a spring.
- A small **?** button at the far right of the app's top bar (the <kbd>?</kbd> key does the same). It opens the help in a new tab, so the images loaded in the app stay. To keep the top bar on one line with the extra button, buttons show only their icons at 640 px or less, and spacing is tighter at 500 px or less.
- Corrected the position of the settings panel, which was wrongly described as "the right side of the screen", to the left.

### v1.2.2 — Polishing 「Auto」 and the buttons

- Pressing 「Auto」 in the scale row now moves the scale right away to the largest one guaranteed with the current settings (before, it moved only when the 「Auto」 button was pressed). The 「Auto」 button still searches again with each scale's own settings.
- In 「Goal」, the marker behind 「Accuracy」 and 「Perceptual」 now slides to the pressed option like a spring (it overshoots once and settles in about 0.5 s; with reduced motion it moves at once). Pressing another scale releases 「Auto」.
- Pressing 「Auto」 now shows its progress as a darker orange that fills the button from left to right. It reaches 100% 0.7 s after the analysis and measurements finish, and **Run upscale** stays disabled until then (so it is not pressed the instant they end). Choosing a preset yourself after 「Auto」 now says that 「Auto」 was released, and any measurement still running stops so it cannot overwrite that choice.

### v1.2.1 — Name and version display

- The app title is now **Upscaly: 무손실 지향 확대기** (Upscaly: lossless-oriented upscaler), and the version (v1.2.1) is shown next to the name in the top bar. On narrow screens (720px or less) only "Upscaly" and the version are shown.
- Computation and saved results are the same as in v1.2.0.

### v1.2.0 — Two goals: accuracy and perception

- **「Goal: Accuracy · Perceptual」.** The default 「Accuracy」 upscales as close to the original as before (the output is byte-identical to v1.1.1). 「Perceptual」 raises edge slope and local contrast to the ground-truth level so the result looks crisper. It never exceeds the surrounding brightness range, so no white fringes appear. On 70 validation cases the error against the ground truth fell from 0.600 to 0.505, with flat-area noise ×1.05 and PSNR −0.12 dB ([2.9](#29-accuracy-and-perceived-sharpness-are-different-goals), [9.10](#910-perceived-sharpness)).
- Perceptual strength 25–150%; presets and 「Auto」 do not change this choice. Auto scale counts the margin, memory and saved-PNG compression ratio of 「Perceptual」.

### v1.1.1 — Fixes for issues found in code review

- **Transparent images with staged upscaling.** In the intermediate stages, alpha also goes through the same direction weights, cell range and inter-stage sharpening as color. At DCCI 4×, semi-transparent edge color error dropped from at most 19–38 levels to 1–4 levels, and the tile seams of the logo preset at 4× (at most 206 levels) disappeared.
- **Initial value of 「Upscale in stages」.** If you change the checkbox or press 「Auto」 before the measurement right after opening an image finishes, the late-finishing measurement does not overwrite your choice.
- **Blank canvas check.** If the source canvas is entirely transparent, the original is read directly in pieces to see whether any pixel is visible, and canvas saving finds one visible pixel in the result and checks that spot. The canvas limit is detected even in images whose bottom-right is transparent to begin with or where only one dot is visible.
- **Bright colors in texture revival.** The brightening ratio is limited to the headroom of the largest channel, so the hue of bright, highly saturated colors does not change. The constant was refitted accordingly (5.915 → 6.256), and the measurements were corrected to the same conditions as 「Auto」 and redone. Texture overshooting 1.8× in gamma mode, with 「Compute in linear light」 off, was also fixed.
- **Gamut detection.** Even if more than 2 MB of metadata or boxes (JPEG extended XMP, PNG text chunks, AVIF mdat before meta) come before the color information, it follows the headers to find it. For AVIF it looks at the color information (colr) associated with the primary image rather than a thumbnail or auxiliary image, and for PNG it looks at cICP first regardless of chunk order, but if the primaries are unspecified (2), it decides by the iCCP profile. Wide-gamut files are read via a Data URL `<img>` even when Blob URLs are blocked, preserving their colors.
- **Budget after 「Auto」.** 「Auto」 applies each scale's 「Auto」 settings starting from the largest scale and picks the first guaranteed scale. Choosing 8× for 1200×900 with nearest · texture on and then running short of source preparation memory no longer happens. Staying at a smaller scale when settings split into cheaper and more expensive ones depending on scale also no longer happens (UI image 4000×3000, current scale 1.25×, three-stage staged upscaling: 「No guarantee」 → 2×).
- **Auto scale memory calculation.** It counts the compressed PNG that piles up while saving (maximum compression ratio per scale measured by enlarging 47 images of the data at 1.1–4×, plus a 10% margin) and the other prepared originals left in the cache. So the chosen scale may be lower for large photos (with a 600 MB budget, 4000×3000 gets 2× rather than 4×). Changing the save bit depth or texture also recomputes the notice.

### v1.1.0 — Band-free 8 bits, phone colors, texture revival, logo revalidation

- **8-bit dithering (on by default).** When converting to 8 bits, fine coordinate-determined dither is mixed in, reducing bands in enlarged gradients (banding metric −44%). It can be turned off with the 「8-bit dithering」(8비트 디더링) checkbox. 16-bit output is byte-for-byte identical to v1.0.0.
- **Display P3 preservation.** If the color profile of the original file is wider than sRGB, it is read into a P3 canvas, the screen is also drawn in P3, and a Display P3 profile (cICP · iCCP) is attached to the saved PNG. P3 reds and greens are no longer squeezed as before.
- **Texture revival (off by default).** A new slider adds missing fine texture matched to the texture strength of the original. 20–30% is recommended for photos and paintings.
- **Logo · comic revalidation.** The clean-input validation error was fixed and they were re-measured. Logos now use large-scale restoration search values for JPEG input, and comics use them only for JPEG input.
- The README was rewritten in paper style.

### v1.0.0 — First version moved to Claude Code

- The project, which had been developed locally with Claude, was moved into the repository. The app (`upscaler.html`), baseline, tests, research scripts and results, and data (567 originals, search patches) were uploaded as they were.
- Conversion results are byte-for-byte identical to the baseline across 134 combinations.

---

## 13. References

1. D. Zhou, X. Shen, W. Dong. "Image zooming using directional cubic convolution interpolation." *IET Image Processing* 6(6), 2012.
2. R. Keys. "Cubic convolution interpolation for digital image processing." *IEEE Trans. ASSP* 29(6), 1981.
3. D. P. Mitchell, A. N. Netravali. "Reconstruction filters in computer graphics." *SIGGRAPH* 1988.
4. C. E. Duchon. "Lanczos filtering in one and two dimensions." *J. Applied Meteorology* 18(8), 1979.
5. W. H. Richardson. "Bayesian-based iterative method of image restoration." *JOSA* 62(1), 1972.
6. L. B. Lucy. "An iterative technique for the rectification of observed distributions." *Astronomical Journal* 79, 1974.
7. C. Tomasi, R. Manduchi. "Bilateral filtering for gray and color images." *ICCV* 1998.
8. K. Dabov, A. Foi, V. Katkovnik, K. Egiazarian. "Image denoising by sparse 3-D transform-domain collaborative filtering." *IEEE TIP* 16(8), 2007.
9. A. Zakhor. "Iterative procedures for reduction of blocking effects in transform image coding." *IEEE TCSVT* 2(1), 1992.
10. Y. Yang, N. P. Galatsanos, A. K. Katsaggelos. "Regularized reconstruction to reduce blocking artifacts of block discrete cosine transform compressed images." *IEEE TCSVT* 3(6), 1993.
11. K. He, J. Sun, X. Tang. "Guided image filtering." *IEEE TPAMI* 35(6), 2013.
12. J. Immerkær. "Fast noise variance estimation." *CVIU* 64(2), 1996.
13. V. A. Marchenko, L. A. Pastur. "Distribution of eigenvalues for some sets of random matrices." *Mat. Sbornik* 72(4), 1967.
14. J. Bigün, G. H. Granlund. "Optimal orientation detection of linear symmetry." *ICCV* 1987.
15. R. Achanta, S. Hemami, F. Estrada, S. Süsstrunk. "Frequency-tuned salient region detection." *CVPR* 2009.
16. Z. Wang, A. C. Bovik, H. R. Sheikh, E. P. Simoncelli. "Image quality assessment: from error visibility to structural similarity." *IEEE TIP* 13(4), 2004.
17. G. D. Finlayson, E. Trezzi. "Shades of gray and colour constancy." *Color and Imaging Conference* 2004.
18. J. van de Weijer, T. Gevers, A. Gijsenij. "Edge-based color constancy." *IEEE TIP* 16(9), 2007.
19. H. H. Bauschke, J. M. Borwein. "On projection algorithms for solving convex feasibility problems." *SIAM Review* 38(3), 1996.
20. L. H. Thomas. "Elliptic problems in linear difference equations over a network." Watson Sci. Comput. Lab. Report, Columbia University, 1949.
21. I. Kutskir. "Fastest Gaussian blur (in linear time)." 2013. Blog post.
22. IEC 61966-2-1:1999. Multimedia systems and equipment — Colour measurement and management — Part 2-1: Default RGB colour space — sRGB.
23. J. Jimenez. "Next generation post processing in Call of Duty: Advanced Warfare." SIGGRAPH 2014 Advances in Real-Time Rendering talk. (interleaved gradient noise)
24. D. J. Field. "Relations between the statistics of natural images and the response properties of cortical cells." *JOSA A* 4(12), 1987.
25. A. van der Schaaf, J. H. van Hateren. "Modelling the power spectra of natural images: statistics and information." *Vision Research* 36(17), 1996.
26. International Color Consortium. "ICC.1:2022 Image technology colour management — Architecture, profile format, and data structure." 2022.
27. W3C. "Portable Network Graphics (PNG) Specification (Third Edition)." 2025. (cICP chunk)
28. SMPTE EG 432-1:2010. Digital Source Processing — Color Processing for D-Cinema. (P3 primaries)
29. R. A. Ulichney. *Digital Halftoning*. MIT Press, 1987.
30. W. Shi, J. Caballero, F. Huszár, J. Totz, A. P. Aitken, R. Bishop, D. Rueckert, Z. Wang. "Real-time single image and video super-resolution using an efficient sub-pixel convolutional neural network." *CVPR* 2016. (pixel shuffle)
31. C. Dong, C. C. Loy, X. Tang. "Accelerating the super-resolution convolutional neural network." *ECCV* 2016.
32. K. He, X. Zhang, S. Ren, J. Sun. "Delving deep into rectifiers: Surpassing human-level performance on ImageNet classification." *ICCV* 2015. (PReLU)
33. P. Charbonnier, L. Blanc-Féraud, G. Aubert, M. Barlaud. "Two deterministic half-quadratic regularization algorithms for computed imaging." *ICIP* 1994. (Charbonnier loss)
34. R. Timofte, R. Rothe, L. Van Gool. "Seven ways to improve example-based single image super resolution." *CVPR* 2016. (flip · transpose averaging)
35. Y. Romano, J. Isidoro, P. Milanfar. "RAISR: Rapid and accurate image super resolution." *IEEE Trans. Computational Imaging* 3(1), 2017.
36. W3C. "WebAssembly Core Specification, Version 2.0." (fixed-width SIMD)
