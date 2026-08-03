# Accessibility Checklist

Use this before publishing any AI-generated design.

Accessibility is part of visual quality.

A design is not strong if people cannot read, interpret, or use it.

## Reject if

- text cannot be read on mobile
- text contrast is weak
- meaning depends only on color
- motion is required to understand the message
- small text appears inside complex visuals
- image meaning has no alt text plan
- the layout has no clear reading order
- the asset is too dense to scan

## Basic checks

```text
1. Is all text readable on mobile?
2. Does text have strong contrast?
3. Can the message be understood without animation?
4. Does the design avoid color-only meaning?
5. Is there a clear alt text description?
6. Can someone understand the asset from the headline alone?
7. Is the reading order obvious?
8. Are icons supported by text when meaning matters?
```

## Alt text prompt

```text
Write concise alt text for this visual.
Explain the main message, not every decorative detail.
If the image contains important text, include that text in the description.
Avoid saying "image of" unless needed for clarity.
```

## Motion prompt

```text
Review whether this design depends on motion.
If motion is removed, can the viewer still understand the message?
If not, revise the static layout.
```

## Accessibility score

| Score | Meaning |
|---|---|
| 0 | Unreadable or inaccessible. |
| 1 | Major readability or contrast issues. |
| 2 | Usable with effort. |
| 3 | Readable and understandable. |
| 4 | Strong accessibility basics. |
| 5 | Clear, readable, inclusive, and easy to interpret. |
