# Prompt Architecture

Use this reference whenever constructing or substantially revising a Midjourney prompt.

## Build One Readable Scene

Resolve the scene in this order. The final prose may combine adjacent fields, but the decisions should remain distinct.

1. **Medium and image type** — cinematic film still, documentary photograph, Mini-DV freeze frame, ink wash painting, macro photograph, editorial portrait.
2. **Primary subject** — identity-neutral description, age range when relevant, clothing, material, condition.
3. **Observable action** — what is happening at this instant, including gaze, gesture, interaction, wind, water, or movement.
4. **Setting and era** — the smallest set of environmental cues needed to establish place and time.
5. **Shot design** — shot size, angle, placement, foreground, subject scale, depth, focus, and motion.
6. **Lighting** — source, direction, softness, exposure, shadow character, and atmospheric interaction.
7. **Color** — dominant and supporting hues, saturation, value range, temperature, and accent.
8. **Material and imaging texture** — skin, fabric, water, metal, wood, grain, halation, paper fiber, ink diffusion, video artifacts.
9. **Mood and narrative subtext** — quiet discovery, restrained longing, pre-battle tension, ritual sorrow, cosmic solitude.
10. **Exclusions and parameters** — only at the end.

Lead with the elements that must survive. Do not spend early prompt space on generic quality claims.

## Specificity Rules

- Describe visible evidence of mood. Replace “sad” with a distant gaze, lowered posture, empty space, cool reflected light, or another observable choice.
- Prefer one precise action over multiple sequential events.
- Name important spatial relationships: blade across the lower face, figure occupying ten percent of the frame, reflection visible without the person, foreground flowers obscuring the lens.
- Use technical terms only when they change the image. A lens number without matching framing or depth behavior is decoration.
- Do not repeat synonyms such as `cinematic, filmic, movie still, cinema frame` unless each contributes a distinct property.
- Use a primary style and at most one compatible secondary influence. Preserve hierarchy instead of averaging many unrelated looks.
- Keep cultural objects, dress, architecture, and ritual details internally consistent. When uncertain, use broader accurate wording rather than invented specificity.

## Negative Guidance

Midjourney does not need a long Stable Diffusion-style negative block. Add a short `--no` list only for likely, consequential failures.

Good exclusions are concrete and non-conflicting:

```text
--no modern objects text watermark plastic skin
```

Do not exclude a broad category required by the subject. Do not use negative wording inside the main prose unless it describes composition clearly, such as `no person physically visible, only a reflection in the puddle`.

## Quality Pass

Remove or repair:

- mutually exclusive focal lengths or viewpoints;
- simultaneous frozen action and strong full-subject motion blur without a clear distinction;
- incompatible media, such as Mini-DV plus pristine large-format detail;
- lighting with no plausible source;
- palettes that list many colors without hierarchy;
- foreground, subject, and background that all demand equal sharpness while also requesting extreme shallow depth of field;
- account-specific identifiers copied from examples;
- empty quality words that do not change the visual result.

## Default Output Template

```markdown
视觉方向：<one sentence>

可见关系：<decisive action, attention order, motion/stillness, and spatial hierarchy; include when useful>

镜头与构图：<shot, angle, placement, depth, focus, motion>

灯光与配色：<source, contrast, dominant/support/accent colors>

相机与成像：<coherent system, or omit>

MJ Prompt:
<copy-ready English prompt> <parameters at the end>

替代镜头：<one genuinely different framing, only when useful>

参考图设置：<Image Prompt / Style Reference / Omni Reference guidance, only when relevant>
```

If the user asks for prompt-only output, collapse everything into the English prompt and do not add headings or explanation.
