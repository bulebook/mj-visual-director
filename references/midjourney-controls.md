# Midjourney Controls

Use this reference for Midjourney-specific syntax and reference strategy. Features and compatibility can change; verify exact current behavior in official Midjourney documentation when the user's version, production workflow, or GPU cost depends on it.

Official starting points:

- Prompt basics: <https://docs.midjourney.com/docs/prompts>
- Parameter list: <https://docs.midjourney.com/hc/en-us/articles/32859204029709-Parameter-List>
- Image Prompts: <https://docs.midjourney.com/hc/en-us/articles/32040250122381-Image-Prompts>
- Style References: <https://docs.midjourney.com/hc/en-us/articles/32180011136653-Style-Reference>
- Using your own images: <https://docs.midjourney.com/hc/en-us/sections/32013397184397-Using-Your-Own-Images>

## Choose the Reference Mechanism

### Image Prompt

Use when the supplied image should influence content, composition, shapes, or overall colors. Describe the new intended scene in text; do not write instructions such as “change this image into.” Use image weight only when the platform/version supports it and the user needs stronger or weaker influence.

### Style Reference

Use when the supplied image should transfer visual vibe—palette, medium, texture, lighting, or treatment—without importing its subject. Keep the text prompt focused on desired content and add style words only when they do not conflict with the reference. When an actual URL is supplied and syntax is compatible, `--sref <URL>` and an optional `--sw <value>` can be suggested.

### Omni or Character Reference

Use when the user wants a recognizable person, character, or object to remain consistent. Feature names and version compatibility may differ; verify the user's Midjourney version. Do not promise exact identity reproduction.

### Moodboard or Personalization

Use for a broader recurring taste assembled in the user's own Midjourney account. Never copy a moodboard ID or `--profile` value from another person's example. Include it only when the user supplies their own identifier.

## Parameter Placement

Parameters belong after all prompt prose. Keep a space before the first parameter and avoid prose after parameters.

```text
<visual prompt prose> --ar 16:9 --raw --stylize 250 --no text watermark
```

Do not copy this example as a universal preset. Select only parameters that serve the request.

## Common Decisions

- **Aspect ratio (`--ar`)** — choose from delivery use and composition: portrait, square, landscape, ultrawide. Do not default every cinematic scene to 16:9 when another ratio better serves the frame.
- **Raw mode (`--raw`)** — consider when the user wants more literal, photographic, restrained interpretation; do not append automatically to every painted or stylized prompt.
- **Stylization (`--stylize`)** — use deliberately. Lower values can protect explicit content; higher values give Midjourney more aesthetic latitude. Avoid claiming an exact value guarantees a look.
- **Chaos (`--chaos`)** — increase only when the user wants exploratory variation; keep lower for controlled production or continuity.
- **Weird (`--weird`)** — reserve for purposeful surreal exploration, not ordinary quality enhancement.
- **Quality (`--quality`)** — use only when the current version supports the intended value and the cost/detail tradeoff matters.
- **Seed (`--seed`)** — include only when the user supplies one or specifically requests reproducibility experiments. Do not invent it as a consistency guarantee.
- **No (`--no`)** — use a short list of concrete unwanted elements. Avoid punctuation-heavy negative blocks and do not exclude required concepts.
- **Style Reference (`--sref`) / style weight (`--sw`)** — include only with a real user-provided URL or code and compatible mode.
- **Image weight (`--iw`)** — use only with an Image Prompt and compatible version.
- **Profile (`--profile` or equivalent)** — include only the user's own profile or moodboard identifier.

## Syntax Hygiene

- Never use `Negative Prompt:` as a separate Stable Diffusion-style section in the copy-ready MJ prompt.
- Never invent or copy account-specific `--profile`, style codes, URLs, or seeds.
- Never place parameters in the middle of prose.
- Normalize spacing such as `--ar 16:9`; do not merge tokens into `--ar16:9`.
- Do not retain legacy controls such as `--hd` merely because they appear in a screenshot. Confirm that a control is supported before recommending it.
- When the user does not specify a Midjourney version, favor stable general controls and label version-sensitive suggestions as optional.

## Reference-Image Report

When images are supplied, return only the relevant setup:

```markdown
参考用途：Style Reference
保留：低饱和青灰色、柔和逆光、颗粒和失焦方式
不要继承：原图人物、服装、文字和水印
MJ 设置：在网页中放入 Style Reference 槽；若使用兼容的 Discord 语法，再使用用户自己的图片 URL 和适度风格权重
```

Do not pretend that visual analysis can recover the original hidden prompt, seed, model version, personalization, or generation settings.
