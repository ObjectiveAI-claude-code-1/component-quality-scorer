# Component Quality Scorer

A vector function with DYNAMIC output length that decomposes a single startup idea into its constituent parts and scores each component's quality.

## Input Schema

The input is an object with an `idea` field containing a single startup idea. The idea can be:
- A **string** (text pitch) → output length is 1
- A **multimodal part** (image, audio, video) → output length is 1
- An **array** of N strings and/or multimodal parts → output length is N

```json
{
  "idea": "An AI-powered personal stylist"
}
```

Or composite:
```json
{
  "idea": [
    "A decentralized marketplace for tutors",
    { "type": "video", "url": "https://example.com/demo.mp4" },
    "Target market: K-12 parents"
  ]
}
```

## Output

A vector of scores where length equals the number of components in the input:
- For simple string/multimodal: length 1
- For array of N parts: length N

Each score represents that component's quality and contribution to the overall pitch.

## Output Length (DYNAMIC)

The output_length MUST be computed from the input structure:
- If `idea` is a string or multimodal object (not an array): output_length = 1
- If `idea` is an array: output_length = length of array

This is the key requirement: output_length varies based on input.

## Evaluation Criteria Per Component

**Contribution to Value Proposition (Weight: High)**
- Does this component strengthen the overall pitch?
- Is it redundant with other components, or additive?

**Quality of Execution (Weight: High)**
- Is this component well-crafted within its medium?
- For text: clear, concise, compelling?
- For images: professional and informative?
- For audio/video: well-produced and engaging?

**Coherence with Other Components (Weight: Medium)**
- Does this component align with or contradict other parts?

**Evidence Strength (Weight: Medium)**
- If this component provides evidence, how strong is it?

## Scoring Anchors

- >0.7: Component strengthens the pitch significantly
- 0.4-0.7: Neutral or adds modest value
- <0.4: Weak, redundant, or harmful