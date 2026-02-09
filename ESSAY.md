# Component Quality Scorer: An Essay on Evaluating the Building Blocks of a Startup Pitch

## Introduction

A startup pitch is rarely a monolithic artifact. It is a mosaic—a composition of distinct elements that together aim to persuade, inform, and inspire. A founder might lead with a bold text statement, follow with a product demonstration video, supplement with market research data, and conclude with a vivid image of their prototype. Each of these components carries weight. Each contributes—or detracts—from the overall impression the pitch creates.

The Component Quality Scorer is an ObjectiveAI function designed to decompose a startup idea into its constituent parts and evaluate each component's quality and contribution to the whole. Unlike holistic scoring functions that produce a single judgment, this function produces a vector of scores whose length matches the number of components in the input. This dynamic output structure reflects a fundamental truth about pitches: they are not uniform, and their parts deserve individual scrutiny.

## The Philosophy of Decomposition

Why decompose? Why not simply score the pitch as a whole?

The answer lies in actionability. A founder who receives a single score of 0.5 knows they have work to do, but they don't know where to focus. Was it the weak value proposition statement? The amateur product video? The irrelevant market size claim? By scoring components individually, we transform evaluation from a verdict into a diagnostic—a map that shows exactly where the pitch succeeds and where it falters.

This approach also honors the heterogeneous nature of modern pitches. A startup idea might be expressed through:
- **Text**: concise statements, detailed descriptions, taglines, problem statements
- **Images**: product mockups, team photos, infographics, screenshots
- **Audio**: podcast pitches, voice memos, customer testimonials
- **Video**: product demos, founder introductions, explainer animations

Each medium has its own quality criteria. A text component should be clear, concise, and compelling. A video should be well-produced and engaging. An image should be professional and informative. The Component Quality Scorer must be fluent in the languages of all these media.

## Input Structure and Dynamic Output

The function accepts an input object with an `idea` field that can take three forms:

1. **A single string**: The simplest case—one text component, output length 1
2. **A single multimodal object** (image, audio, video): One media component, output length 1
3. **An array of components**: Multiple strings and/or multimodal parts, output length equals array length

This dynamic output length is the function's defining characteristic. The output is not a fixed-dimension vector but a variable-length sequence that mirrors the input's structure. This creates a one-to-one correspondence: the i-th output score evaluates the i-th input component.

Consider a pitch with three components:
```json
{
  "idea": [
    "A decentralized marketplace for tutors",
    { "type": "video", "url": "https://example.com/demo.mp4" },
    "Target market: K-12 parents"
  ]
}
```

The output would be a vector of three scores, each representing the quality of its corresponding component.

## Core Evaluation Dimensions

### 1. Contribution to Value Proposition (Weight: High)

The value proposition is the heart of any startup pitch—the answer to "why should anyone care?" Each component should strengthen this core message.

**What strengthens a value proposition:**
- Clarity about the problem being solved
- Specificity about who benefits and how
- Differentiation from existing solutions
- Quantification of value created
- Emotional resonance with the target audience

**What weakens a value proposition:**
- Vagueness and abstraction ("we make things better")
- Generic claims that could apply to any company
- Focus on features rather than benefits
- Confusion about the core offering
- Contradiction with other components

A strong component doesn't just exist—it *adds*. It brings something new to the table that wasn't already present in other components. Redundancy is not neutral; it dilutes the pitch by consuming attention without providing new value.

**Evaluation questions:**
- Does this component make the overall pitch more compelling?
- Does it clarify or reinforce the core value proposition?
- Would removing it weaken the pitch, or would it go unnoticed?
- Does it introduce new, valuable information, or repeat what's already said?

### 2. Quality of Execution (Weight: High)

A brilliant idea poorly expressed is indistinguishable from a mediocre idea. Execution quality is medium-specific:

**For text components:**
- **Clarity**: Is the meaning immediately apparent?
- **Concision**: Is every word necessary?
- **Precision**: Are claims specific rather than vague?
- **Flow**: Does the text read naturally?
- **Grammar and mechanics**: Is it professionally written?
- **Tone**: Does it match the context and audience?
- **Memorability**: Does any phrase stick in the mind?

**For image components:**
- **Visual quality**: Is it crisp, well-composed, properly lit?
- **Professionalism**: Does it look like it belongs in a serious pitch?
- **Informativeness**: Does it convey useful information?
- **Relevance**: Does it clearly connect to the startup idea?
- **Design sense**: Are colors, typography, and layout thoughtful?
- **Authenticity**: Does it feel genuine rather than generic stock?

**For audio components:**
- **Sound quality**: Is it clear, without background noise or distortion?
- **Vocal delivery**: Is the speaker confident, articulate, paced well?
- **Content density**: Is the audio time used efficiently?
- **Engagement**: Does it hold attention throughout?
- **Emotional tone**: Does it convey appropriate energy and conviction?

**For video components:**
- **Production quality**: Lighting, framing, editing, transitions
- **Pacing**: Does it maintain momentum without rushing?
- **Visual storytelling**: Does it show rather than just tell?
- **Audio integration**: Is sound crisp and well-mixed?
- **Call to action**: Does it guide the viewer toward next steps?
- **Length appropriateness**: Is it long enough to convey value, short enough to respect attention?

Poor execution signals amateur status. It suggests that the founders may lack the attention to detail, resources, or taste required to build a successful company. Conversely, exceptional execution—even of simple content—signals competence and care.

### 3. Coherence with Other Components (Weight: Medium)

A pitch is not a collection of independent elements—it is a *story*. Components must work together, each supporting and amplifying the others.

**Signs of coherence:**
- Consistent messaging across components
- Logical flow from one component to the next
- Visual and tonal alignment
- Components that reference or build on each other
- A unified narrative thread

**Signs of incoherence:**
- Contradictory claims between components
- Jarring shifts in tone or style
- Components that seem to be from different pitches
- Logical gaps that the audience must bridge themselves
- Mixed signals about the target market or value proposition

When evaluating coherence, we must consider the component in context. A component that would be excellent in isolation might score lower if it contradicts or confuses the other elements of the pitch. The whole must be greater than the sum of its parts—and components that undermine this synergy are problematic regardless of their individual quality.

### 4. Evidence Strength (Weight: Medium)

Claims without evidence are just assertions. The most compelling pitches back up their claims with proof.

**Types of evidence components might provide:**
- Market data (size, growth, trends)
- Customer testimonials or quotes
- Usage metrics or traction numbers
- Competitive analysis
- Team credentials and track record
- Product demonstrations
- Third-party validation (press coverage, awards, partnerships)

**Evaluating evidence quality:**
- **Relevance**: Does this evidence support the specific claims being made?
- **Recency**: Is the data current, or potentially outdated?
- **Source credibility**: Where does this evidence come from?
- **Specificity**: Are there concrete numbers, or vague generalizations?
- **Verifiability**: Could an investor check this if they wanted?
- **Proportionality**: Is the evidence sufficient for the claim's boldness?

A component that provides weak evidence may be worse than no evidence at all—it can signal that stronger evidence doesn't exist, or that the founders don't know what good evidence looks like.

## Scoring Anchors and Interpretation

The function produces scores in the range [0, 1] for each component:

**High Quality (>0.7)**: This component meaningfully strengthens the pitch.
- It introduces valuable new information
- It is executed with skill and care
- It aligns with and amplifies other components
- It provides credible evidence where relevant
- Removing it would noticeably weaken the pitch

**Moderate Quality (0.4-0.7)**: This component is neutral or adds modest value.
- It may be competently executed but unremarkable
- It might be somewhat redundant with other components
- It neither significantly helps nor hurts the pitch
- It's acceptable but not a strength

**Low Quality (<0.4)**: This component is weak, redundant, or actively harmful.
- It may be poorly executed
- It might contradict other components
- It could distract from the core message
- It might provide weak or unconvincing evidence
- Removing it would likely improve the pitch

## Edge Cases and Special Considerations

### Single-Component Pitches

When the input contains only one component, the evaluation shifts from relative contribution to absolute quality. Without other components to compare against, we focus on:
- Standalone completeness: Does this single component convey a coherent idea?
- Execution quality: How well is it crafted?
- Potential: How much promise does this idea show?

### Multimodal Coherence

When a pitch combines multiple media types, coherence becomes especially important. Does the video reinforce what the text claims? Does the image match the tone of the audio? Cross-media alignment is a sophisticated skill, and pitches that achieve it deserve recognition.

### Component Length and Depth

A brief, punchy tagline and a detailed market analysis are both valid components, but they serve different purposes. The evaluation must be calibrated to the component's apparent intent. A tagline should be judged on memorability and impact; a market analysis should be judged on rigor and insight.

### Redundancy vs. Reinforcement

There's a fine line between beneficial reinforcement and wasteful redundancy. Reinforcement adds emphasis to a key point through different angles or media. Redundancy merely repeats without adding value. The distinction often lies in whether the repetition brings new perspective or merely occupies space.

## The Broader Purpose

The Component Quality Scorer serves multiple use cases:

1. **For Founders**: A diagnostic tool that identifies which parts of their pitch need work. Instead of generic feedback ("make it better"), they get targeted guidance ("your market size claim is weak," "your demo video is excellent").

2. **For Investors**: A systematic way to evaluate pitches that acknowledges their composite nature. An investor can quickly see which components are carrying the pitch and which are deadweight.

3. **For Pitch Coaches**: An objective baseline for coaching conversations. The scores provide a starting point for discussing what's working and what isn't.

4. **For AI Systems**: A structured output that can be aggregated, compared, and analyzed at scale. The component-level granularity enables sophisticated analysis of what makes pitches succeed.

## Conclusion

The Component Quality Scorer embodies a belief that evaluation should be granular, actionable, and fair to the heterogeneous nature of modern pitches. By decomposing ideas into their parts and scoring each independently, we provide not just judgment but guidance—a map that shows the path from an adequate pitch to a compelling one.

The dynamic output length is not merely a technical feature but a philosophical commitment: we meet pitches where they are, in whatever form they take, with however many components they contain. This flexibility, combined with rigorous per-component evaluation, creates a function that is both adaptable and precise.

In the end, the goal is not to replace human judgment but to augment it—to surface insights that might be missed in a holistic review, and to provide founders with the specific, actionable feedback they need to improve. Every great pitch is built from great components, and this function helps identify which components are already great and which have room to grow.
