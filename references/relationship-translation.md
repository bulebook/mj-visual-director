# Relationship Translation

Use this reference after making the scene-level decisions in `directorial-judgment.md`, or whenever the user speaks like a director, cinematographer, designer, or editor rather than describing literal objects. Treat these rules as prompt-design heuristics, not as claims about Midjourney's internal language model.

The goal is to convert an abstract judgment into visible nouns, attributes, spatial relationships, and priority. Keep the intention, but make the frame physically inspectable.

## Translation Pass

For each directing sentence:

1. Write the intended judgment in plain language.
2. Identify what in the frame could prove that judgment.
3. Convert it into one or more visible relationships: motion, positive state, attention, proportion, palette, camera consequence, and narrative priority.
4. Check that the translated instruction agrees with the chosen shot, light, medium, and subject behavior.
5. Insert the strongest visual facts early in the prompt; leave supporting texture and parameters later.

## 1. Translate Emotion into Motion Distribution

Emotion words are useful labels but weak visual specifications. Keep the emotion only after describing what moves, what remains still, and how the subject responds.

| Directing intent | Visible translation |
| --- | --- |
| silence | only bamboo leaves sway; the courtyard, clothing, hands, and face remain still |
| restrained grief | jaw held steady, gaze lowered, one hand paused on an unfinished task, no theatrical crying |
| unease | body still while curtains breathe in a cross-draft; focus sits slightly behind the eyes |
| tenderness | small distance between hands, relaxed shoulders, soft eye line, no posed embrace |
| pre-battle tension | footsteps stopped, blade not yet raised, rain continues moving across the frame |

Use a stable anchor and a moving element. “Silence” becomes legible through the ratio of stillness to motion, not through the word alone.

## 2. Translate Negative Direction into a Positive State

Do not rely on abstract negation such as `not heroic`, `not glamorous`, or `not a dynamic face`. Describe the observable opposite first, then add a short `--no` only for concrete failure modes.

| Negative direction | Positive visible construction |
| --- | --- |
| not heroic | level eye line, relaxed posture, lowered weapon, ordinary human scale, off-center placement |
| not posing | hands occupied with a task, gaze directed at another object, weight resting unevenly |
| not a beauty shot | visible skin texture, irregular crop, soft ambient light, no frontal glamour key |
| do not show the sky | upper frame closed by eaves, bamboo, ceiling, or cliff; horizon excluded |
| do not make the face dynamic | facial planes readable, calm mouth, steady eyes, hair movement separated from expression |

Reserve `--no` for concrete objects or artifacts such as `text`, `watermark`, `modern objects`, or `plastic skin`. Do not expect a negative list to design the desired frame.

## 3. Translate Attention into Focus, Light, Contrast, and Gaze

If a director says “look at the sword before the face,” specify why the sword wins attention.

Use one primary attention anchor and, when useful, one secondary anchor:

- brightest meaningful surface;
- sharpest focus plane;
- strongest local contrast;
- largest isolated shape;
- converging lines or repeated gaze direction;
- foreground overlap or frame-within-frame.

Example:

```text
the blade is the brightest and sharpest object in the frame, crossing the lower face; her eyes remain one stop darker and look along the blade rather than toward the camera
```

Avoid making the face, costume, weapon, background architecture, particles, and typography all compete at equal strength.

## 4. Translate Relative Scale into Spatial Ratios

Replace vague size words with approximate frame relationships when composition matters. Percentages are compositional cues, not pixel guarantees.

Useful forms:

- subject occupies about 15% of the frame;
- empty wall covers the upper two thirds;
- foreground shoulder fills the left quarter;
- sky is excluded; dense eaves close the top edge;
- face fills most of the frame and is cropped at forehead and chin;
- negative space outweighs the figure by roughly four to one.

Use no more ratios than needed. Ratios should clarify hierarchy, not turn the prompt into a layout spreadsheet.

## 5. Translate Palette Limits into Roles

“Use no more than five colors” should become a palette hierarchy, not merely a number.

Define:

- one dominant environmental family;
- one shadow family;
- one subject or skin family;
- zero to two accents;
- the brightest and darkest meaningful elements.

Example:

```text
restricted palette of mist green, cold white, charcoal, muted skin beige, and a faint silver accent; the figure is the brightest mass, with no additional vivid hues
```

When the scene is effectively monochrome, use fewer colors. Do not add accent colors merely to reach a quota.

## 6. Translate Camera Philosophy into Frame Consequences

A focal length or camera name is not a directing decision by itself. Pair it with height, direction, distance, subject scale, compression, and what is deliberately excluded.

| Camera note | Frame consequence |
| --- | --- |
| 85mm, eye level | compressed background, calm human-scale portrait, no upward monumentality |
| 24mm, low and close | foreground exaggeration, strong spatial depth, architecture or weather looming above |
| long lens from a distance | observed rather than confronted, layered obstructions, compressed separation |
| handheld 35mm | close environmental presence, slight imperfect horizon or directional motion, candid timing |

Do not add a camera specification until its visible consequence is clear.

## 7. Translate Narrative Order into Prompt Weight

The prompt should read like a hierarchy of visible facts. Put the narrative-bearing relationship before decorative texture.

Recommended order:

1. medium and decisive narrative instant;
2. subject action and attention target;
3. primary spatial relationship and proportion;
4. motion versus stillness;
5. lighting and palette hierarchy;
6. imaging texture and supporting environment;
7. exclusions and Midjourney parameters.

Example transformation:

```text
Directing note: This is a memory, not a fight. Eye-level 85mm. No sky. Five colors maximum.

Visible plan: Her gaze rests on the lowered sword and never meets the camera; both feet are still while only the bamboo at the top edge moves. Eye-level compressed portrait, eaves and bamboo close the upper frame with no visible sky. Restricted mist-green, cold-white, charcoal, skin-beige, and silver palette; she is the brightest shape.
```

The translated plan can then be combined with subject, era, setting, and Midjourney controls. Do not paste the original abstract note beside the translation unless the emotion label adds useful nuance.

## Final Relationship Check

- Can each abstract judgment be pointed to in the frame?
- Is there a clear still/moving relationship?
- Does a positive visible state carry each important negative instruction?
- Is the attention anchor unambiguous?
- Are relative scale and negative space understandable?
- Does the palette have roles rather than a color list?
- Do camera choices produce visible framing consequences?
- Are narrative facts earlier and stronger than decorative adjectives?
