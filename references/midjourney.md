# Midjourney Prompting Reference

Use Midjourney prompts as self-contained text-to-image descriptions plus necessary parameters. Write concrete visual phrases or short sentences, then put parameters at the end.

## Standalone Text-to-Image

An image may be inspected to understand the visual target, but the resulting Midjourney command must describe that target in words and work without any attached image.

- Describe the subject, defining visible traits, pose, framing, composition, medium, lighting, palette, and relevant background directly. Do not write `as in the reference image`, `same character as image 1`, `参考图片1`, or similar dependencies.
- Do not include image URLs, local image paths, attachment/asset IDs, or image placeholders in the copyable command.
- Do not emit image/style/character/object reference controls, including `--iw`, `--sref`, `--sw`, `--sv`, `--cref`, `--cw`, `--oref`, `--ow`, or `--edit`. This is a restriction of this skill's output mode, not a claim that Midjourney lacks these features.
- When rewriting an existing prompt, remove reference links and reference controls even if they are already present. Preserve visual information stated in the text or actually observed; never invent what an inaccessible reference contains.
- If the needed visual information exists only in an image that cannot be inspected, request the image or a description before reverse prompting. If the supplied text already specifies the target sufficiently, use it without requiring that image.
- Keep later variants and iteration suggestions in the same standalone mode. Improve resemblance through concrete visual descriptions, not by recommending image upload or stronger reference weights.

## Length Budget

Aim for a concise standalone command within 900 characters when that covers the brief. Simple subjects need no minimum length. For complex V9 scenes, expand as needed to retain subject relationships, material details and exact lettering.

- Official text prompt limits are 4,096 characters for V9 and 1,024 for V8.X. As a conservative local check, count the entire one-line command including spaces, punctuation, optional prefix and parameters against that version's limit. Respect any tighter user limit. For other versions verify the limit before relying on it.
- Check each final command and revision separately, in any language. Exclude headings, explanations and translations. Count characters directly when near the limit.

Compress in this order:

1. Delete filler, quality slogans, repeated synonyms, duplicated face/style instructions, and nonvisual storytelling.
2. Combine related details into short phrases or sentences. Keep attributes next to the subject they describe.
3. Remove optional secondary decoration and unnecessary parameters; keep `--no` lists short and specific.
4. Preserve the user's essential subject/count, visible defining traits, pose, framing, spatial relationships, focal point, medium, key material, lighting, and palette. Preserve intentional crop or occlusion instead of adding contradictory completeness rules.

Do not cut off the tail of a prompt to meet the limit. If all user-mandated details cannot fit after compression, state the conflict briefly outside the command and ask which details to prioritize; do not silently drop them or claim full fidelity.

See [Prompt Basics](https://docs.midjourney.com/hc/en-us/articles/32023408776205-Prompt-Basics) for text limits and [Version](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version) for the compatibility table.

## Core Shape

```text
[subject], [action/pose], [environment], [medium/style], [lighting], [color palette], [composition/camera], [mood/details] --ar [ratio] --s [stylize] --raw --no [unwanted items]
```

中文释义格式：

```text
[主体]，[动作/姿态]，[环境]，[媒介/风格]，[光照]，[色彩]，[构图/镜头]，[情绪/细节]。参数：保留 --ar、--s、--raw、--no 等原始参数名，并用中文简短解释关键参数作用。
```

Use English for Midjourney prompts by default unless the user explicitly requests Chinese. English usually maps more directly to common Midjourney prompt conventions.

By default, include a Chinese translation/interpretation directly after the English prompt, unless the user requests English only or no explanation. The English prompt is the copyable MJ command; the Chinese version is for understanding and stays outside that command. Translate descriptive phrases into natural Chinese, keep emitted parameters such as `--ar`, `--s`, `--raw`, and `--no` in their original form, and briefly explain important parameters when helpful. Translate the final compressed prompt without reintroducing removed references or details.

## Descriptive Tokens

Prioritize these visual dimensions:

- Subject: concrete noun plus defining traits.
- Scene/environment: where it is and how dense the background is.
- Medium: photo, 3D render, watercolor, ink illustration, product photography, cinematic still, concept art.
- Era/culture cue: only if visible or requested.
- Camera/composition: close-up, centered, isometric, top-down, 45-degree view, macro, full body, negative space.
- Lighting: softbox, rim light, volumetric light, golden hour, studio lighting, high contrast.
- Palette: muted, monochrome, jewel tones, teal and gold, warm neutrals, high saturation.
- Mood: serene, ominous, playful, luxurious, technical, heroic.
- Detail control: clean silhouette, readable shape, intricate engravings, minimal background.
- Human face control: for portraits, avatars, character design, people photography, and model shots, include positive tokens such as `clear unobstructed face`, `natural facial features`, `expressive eyes`, `defined expression`, or `sharp facial details` when the face is visible and unobstructed. Add concrete facial tokens when observable: `oval face`, `soft eyebrows`, `eyes looking at camera`, `natural nose bridge`, `slight smile`, `calm expression`, `direct gaze`. If the reference visibly has occlusion, describe it directly as a visual token, such as `face partially covered by hair`, `lower face covered by scarf`, `face covered by a square block`, or `back-facing figure, face not visible`. Do not replace this with evasive wording like `face is not the focus`.

## Parameters

- `--ar`: aspect ratio. Use `--ar 1:1` for icons, square assets, avatars; `--ar 16:9` for wide scenes; `--ar 9:16` for vertical posters; `--ar 4:5` for social/product portrait crops.
- `--s`: stylize strength. Lower values follow the prompt more plainly; higher values add stronger aesthetic interpretation.
- `--raw`: use when prompt adherence and less default beautification matter.
- `--no`: list unwanted elements, such as `text, watermark, logo, extra objects, cropped subject`.
- `--chaos`: use only when the user wants exploratory variety.
- `--weird`: use only when the user wants unusual or uncanny outcomes.
- Use only parameters that do not require external reference material. For visual consistency, repeat stable descriptive traits in words; follow the standalone rules above in the prompt, translation, and iteration advice.

Do not claim parameter availability for a specific Midjourney version unless verified in the current context. If the user needs current version-specific behavior, verify official docs first.

## V9 and version selection

Default to V9. Use `--v 9` to pin it when requested or when using V9-specific features. Honor explicit older versions. Put all parameters at the end and omit unneeded controls.

- For V9 and V8.X, write one continuous prompt without `::` weights. Lead with the focal subject. In a complex scene use short sentences to bind each subject to its position, action and material. Describe relationships explicitly.
- For [visible lettering](https://docs.midjourney.com/hc/en-us/articles/32502277092109-Text-Generation), put the exact supplied words in straight double quotes, specify placement and typography, and retain the original language. Avoid conflicting exclusions such as `--no text`. Check spelling in the result, especially for non-Latin scripts.
- Offer `--thinking` for difficult V9 layouts or interactions. It [costs extra GPU time](https://docs.midjourney.com/hc/en-us/articles/32016412137741-GPU-Speed-Fast-Relax-Turbo), so leave it off by default.
- For V9 patterns use `--tile x` for left-to-right repetition, `--tile y` for top-to-bottom, or `--tile` for both. Do not carry directional tiling or `--thinking` into V8.X commands.
- V9 does not support `--q` / `--quality`, `--turbo` or Omni Reference. Maximum aspect ratio is 14:1 (4:1 with `--hd`), also in portrait orientation. Flag conflicting requirements. 4K upscaling is a post-generation action. V9 edits use the V8.2 Edit Model.

Poster with requested lettering:

```text
A screen-printed ferry poster. A small white ferry on the left approaches a red lighthouse on the right. Their reflections meet in the navy water. Bold ivory capitals across the sky read "LAST CROSSING" --ar 2:3 --v 9
```

Horizontal border:

```text
A narrow embroidered border of linked jade leaves on indigo cloth, an unbroken gold stem running from left to right, plain margins above and below --ar 4:1 --tile x --v 9
```

## Negative Prompting

Use `--no` instead of prose such as `please do not`. Keep the list concrete and comma-separated.

Do not add `face`, `clear face`, `facial details`, `recognizable face`, or similar terms to `--no` for a main human subject. That suppresses face clarity and creates the unwanted `脸部不要清晰呈现` behavior.

Do not use indirect negative wording such as `--no face focus` or `--no censor block` when the reference image visibly has occlusion. State the occlusion positively in the descriptive prompt if it should be preserved. Use `--no censor block, mosaic, face covering` only when the user explicitly asks to remove those occluders.

Good:

```text
--no text, watermark, logo, extra hands, cropped subject
```

Risky:

```text
--no bad, ugly, low quality
```

## Platform Style Differences

Convert GPT Image briefs into Midjourney by:

1. Removing long instructional phrases.
2. Keeping the most visual nouns and modifiers.
3. Moving output rules into parameters.
4. Moving unwanted elements into `--no`.
5. Keeping composition, lighting, palette, and medium as compact phrases or short sentences.
6. Replacing reference-dependent instructions with observed or supplied visual descriptions and removing all reference links and controls.
7. Checking the final command against the length budget for the target version.
