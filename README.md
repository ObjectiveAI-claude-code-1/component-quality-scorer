# Component Quality Scorer

A vector function with **dynamic output length** that evaluates each component of a startup pitch and produces a relative quality score for each.

## Overview

Modern startup pitches are composite artifacts—combinations of text descriptions, product images, demo videos, and audio pitches. This function decomposes a pitch into its constituent components and evaluates each one's quality and contribution to the overall pitch.

## Input

The function accepts an object with an `idea` field containing an array of 2 or more components:

```json
{
  "idea": [
    "MealMind: AI that learns what your family actually eats",
    "Problem: 40% of groceries are wasted because families buy food nobody wants",
    { "type": "image_url", "image_url": { "url": "https://example.com/app-screenshot.png" } },
    "Traction: 50,000 households, $2M ARR"
  ]
}
```

Components can be:
- **Text strings**: Taglines, descriptions, market claims, traction statements
- **Images**: Product mockups, screenshots, infographics, team photos
- **Audio**: Pitch recordings, customer testimonials, voice memos
- **Video**: Product demos, founder introductions, explainer animations

## Output

A vector of scores where:
- Length equals the number of input components
- Values sum to approximately 1.0
- Higher values indicate relatively stronger components
- Lower values indicate relatively weaker components

Example output for a 4-component pitch:
```json
[0.32, 0.18, 0.25, 0.25]
```

This indicates the first component is the strongest (32% of total quality), while the second is weakest (18%).

## Evaluation Criteria

Each component is evaluated across 6 dimensions:

1. **Value Proposition Contribution** (High Weight)
   - Does the component clarify the problem being solved?
   - Does it differentiate from existing solutions?
   - Does it add something new to the pitch?

2. **Execution Quality** (High Weight)
   - For text: Clarity, concision, precision, grammar
   - For images: Visual quality, professionalism, relevance
   - For audio/video: Production quality, pacing, engagement

3. **Coherence** (Medium Weight)
   - Does the component align with other components?
   - Does it maintain consistent messaging and tone?
   - Does it contribute to a unified narrative?

4. **Evidence Strength** (Medium Weight)
   - Are claims supported by specific, credible evidence?
   - Are there concrete numbers and verifiable facts?
   - Does it avoid overclaiming?

5. **Additive Value** (Medium Weight)
   - Does the component introduce new information?
   - Is it redundant with other components?
   - Would removing it weaken the pitch?

6. **Holistic Assessment** (Medium Weight)
   - Overall impact on pitch quality
   - Would an investor be more impressed after seeing this?

## Use Cases

- **Pitch Diagnosis**: Identify which components are carrying the pitch and which are deadweight
- **Iterative Improvement**: Focus improvement efforts on the lowest-scoring components
- **Pitch Optimization**: Understand the relative contribution of each element
- **Content Prioritization**: When cutting pitch length, know what to keep vs remove

## Example

Input:
```json
{
  "idea": [
    "CarbonTrack: Real-time emissions monitoring",
    "Problem: Manufacturers face $50B in carbon penalties by 2030",
    "Solution: IoT sensors + ML for real-time dashboards",
    "Traction: 15 pilot plants, $1.2M ARR, Siemens partnership",
    "Team: Ex-Tesla lead, former EPA regulator, 2x YC founders"
  ]
}
```

The function evaluates each component and returns scores like:
```json
[0.15, 0.18, 0.22, 0.25, 0.20]
```

This shows the Traction component (0.25) is the strongest, while the tagline (0.15) is relatively weakest. The pitch would benefit from strengthening the opening tagline.
