# Before / After Reviews

Use these examples to understand what the framework catches and how to improve weak AI-generated prompts.

## Example 1: AI SaaS website hero

### Weak version

```text
Create a futuristic AI landing page with purple gradients, glowing data streams, floating cards, and a 3D brain in the center.
```

### Problems

- Generic AI SaaS aesthetic
- No specific buyer
- No clear product value
- Decorative background
- Weak brand memory
- Visual metaphor says "AI" but not what the product does

### Stronger version

```text
Create a B2B website hero for a technical buyer.
Use one specific visual metaphor that explains workflow coordination, control, or decision support.
Avoid glowing blobs, abstract AI brains, generic gradient backgrounds, floating cards, and decorative data streams.
Prioritize clarity, trust, readable typography, and strong first-screen hierarchy.
Before finalizing, score the concept for originality, clarity, hierarchy, brand specificity, readability, accessibility, and buyer trust.
Reject the concept if it could belong to any AI startup.
```

### Why it works

- Defines the buyer
- Gives the visual a job
- Bans generic tropes
- Adds scoring
- Makes rejection part of the workflow

## Example 2: LinkedIn carousel

### Weak version

```text
Create a LinkedIn carousel about the future of AI design. Make it bold, futuristic, and viral.
```

### Problems

- Vague topic
- No audience
- No point of view
- No slide structure
- "Futuristic" often creates generic visuals
- "Viral" does not define quality

### Stronger version

```text
Create a 7-slide LinkedIn carousel for founders and marketers using AI to create visuals.
Core argument: AI-generated visuals often look polished but fail because they are generic.
Use one clear idea per slide.
Make all text readable on mobile.
Avoid purple gradients, glowing blobs, random 3D cubes, abstract AI brains, and decorative motion cues.
Each slide must include:
1. slide title
2. main point
3. visual metaphor
4. so what line
5. anti-slop risk
Run the final QA gate before output.
```

### Why it works

- Defines audience
- Defines argument
- Sets slide rules
- Protects mobile readability
- Forces critique before final output

## Example 3: Executive slide

### Weak version

```text
Create a beautiful executive slide with a futuristic AI background and data network.
```

### Problems

- Beauty is not a business goal
- No decision context
- No audience clarity
- No single slide message
- Visual likely becomes generic technology wallpaper

### Stronger version

```text
Create an executive slide for a leadership audience.
The slide must make one point only: visual polish is not the same as visual judgment.
Use a clean editorial layout with one focal point and a small scorecard visual.
Avoid abstract AI backgrounds, glowing networks, decorative gradients, and cluttered dashboards.
Include a clear so what line.
Score the slide for clarity, buyer trust, hierarchy, readability, accessibility, and originality.
```

### Why it works

- Defines the message
- Defines the audience
- Limits visual noise
- Adds a useful visual object
- Adds final scoring

## Example 4: Marketing graphic

### Weak version

```text
Create a cool AI marketing graphic with neon colors and floating 3D shapes.
```

### Problems

- "Cool" is not measurable
- Neon and floating shapes are common slop signals
- No brand, audience, or channel
- No business message

### Stronger version

```text
Create a static marketing graphic for a B2B audience.
Core message: AI can generate visuals, but humans must enforce taste, clarity, and standards.
Use a split composition: left side shows a rejected generic AI visual pattern; right side shows a clean scorecard with pass/fail criteria.
Keep text readable on mobile.
Avoid decorative neon, random 3D shapes, abstract AI brains, and generic SaaS gradients.
Return the concept, layout, headline, alt text, and anti-slop score.
```

### Why it works

- Makes the message concrete
- Uses contrast between bad and good
- Adds alt text
- Adds scoring
- Makes the visual useful, not just decorative
