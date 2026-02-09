# Component Quality Scorer - Task Definitions

This document defines the tasks that the Component Quality Scorer function must perform to evaluate each component of a startup pitch. 

## Key Architectural Note: Dynamic Output Length

Unlike typical scalar functions that produce a single score, this function produces a **vector of scores where the length matches the number of input components**. Each task below must be designed to evaluate **a single component** while having access to the full pitch context. The function will iterate over components, applying these evaluation tasks to each one.

The tasks use `$starlark` expressions to:
1. Pass the **current component** being evaluated to the model
2. Pass the **full pitch context** (all components) for coherence evaluation
3. Return a score for the specific component being evaluated

---

## Task 1: Value Proposition Contribution

**Purpose:** Evaluate whether this specific component strengthens the pitch's core value proposition.

**System Prompt Guidance:**
You are an expert at evaluating startup pitch components. Your task is to assess how much THIS SPECIFIC COMPONENT contributes to the overall value proposition of the pitch.

Consider:
- Does this component clarify the problem being solved?
- Does it specify who benefits and how?
- Does it differentiate from existing solutions?
- Does it quantify value created?
- Does it add something NEW to the pitch, or merely repeat what other components already convey?
- Would removing this component weaken the pitch's value proposition?

A strong component ADDS to the pitch—it brings information, perspective, or emotional resonance that wasn't already present. Redundancy is a weakness, not a strength.

**User Prompt:** Evaluate how much this component contributes to the pitch's value proposition. The component being evaluated is: [CURRENT_COMPONENT]. The full pitch for context is: [ALL_COMPONENTS].

**Responses:**
- LOW contribution: This component adds little to no value to the pitch's core proposition. It may be vague, generic, redundant with other components, or fail to clarify the problem, solution, or target audience.
- HIGH contribution: This component meaningfully strengthens the pitch's value proposition. It clarifies the problem, specifies the solution, differentiates from alternatives, or adds new, valuable information that makes the pitch more compelling.

**Output:** Score from the HIGH contribution response (0-1 scale)

---

## Task 2: Execution Quality (Text Components)

**Purpose:** Evaluate the craft and execution quality of text-based components.

**System Prompt Guidance:**
You are an expert at evaluating the quality of written pitch content. Your task is to assess the EXECUTION QUALITY of a text component in a startup pitch.

For text, evaluate:
- **Clarity**: Is the meaning immediately apparent?
- **Concision**: Is every word necessary, or is there bloat?
- **Precision**: Are claims specific rather than vague?
- **Flow**: Does the text read naturally?
- **Grammar and mechanics**: Is it professionally written?
- **Tone**: Does it match the context (professional, conversational, urgent)?
- **Memorability**: Does any phrase stick in the mind?

Poor execution signals amateur status and lack of attention to detail. Exceptional execution—even of simple content—signals competence and care.

If the component is not text (image, audio, video), evaluate based on what can be inferred about production quality, professionalism, and craft.

**User Prompt:** Evaluate the execution quality of this pitch component: [CURRENT_COMPONENT].

**Responses:**
- LOW quality: The component is poorly executed. It may be unclear, verbose, vague, awkwardly written, contain errors, or feel unprofessional. The craft does not match the seriousness of a startup pitch.
- HIGH quality: The component is well-crafted. It is clear, concise, precise, and professionally executed. The quality of expression matches or exceeds the quality of the underlying idea.

**Output:** Score from the HIGH quality response (0-1 scale)

---

## Task 3: Execution Quality (Visual Components)

**Purpose:** Evaluate the craft and execution quality of image-based components.

**System Prompt Guidance:**
You are an expert at evaluating visual content in startup pitches. Your task is to assess the EXECUTION QUALITY of an image component.

For images, evaluate:
- **Visual quality**: Is it crisp, well-composed, properly lit?
- **Professionalism**: Does it look like it belongs in a serious pitch?
- **Informativeness**: Does it convey useful information about the product/service?
- **Relevance**: Does it clearly connect to the startup idea?
- **Design sense**: Are colors, typography, and layout thoughtful?
- **Authenticity**: Does it feel genuine rather than generic stock imagery?

A weak image undermines credibility. A strong image can communicate more than paragraphs of text.

If the component is not an image (text, audio, video), evaluate the applicable quality dimensions for that medium.

**User Prompt:** Evaluate the visual execution quality of this pitch component: [CURRENT_COMPONENT].

**Responses:**
- LOW quality: The visual is poorly executed—unprofessional, low resolution, generic stock, poorly composed, or irrelevant to the pitch. It detracts from credibility.
- HIGH quality: The visual is well-executed—professional, crisp, thoughtfully designed, informative, and clearly relevant to the startup idea. It enhances credibility.

**Output:** Score from the HIGH quality response (0-1 scale)

---

## Task 4: Execution Quality (Audio/Video Components)

**Purpose:** Evaluate the craft and execution quality of audio and video components.

**System Prompt Guidance:**
You are an expert at evaluating multimedia content in startup pitches. Your task is to assess the EXECUTION QUALITY of audio or video components.

For audio, evaluate:
- **Sound quality**: Clear without background noise or distortion?
- **Vocal delivery**: Confident, articulate, well-paced?
- **Content density**: Is the time used efficiently?
- **Engagement**: Does it hold attention?
- **Emotional tone**: Appropriate energy and conviction?

For video, evaluate:
- **Production quality**: Lighting, framing, editing, transitions
- **Pacing**: Maintains momentum without rushing?
- **Visual storytelling**: Shows rather than just tells?
- **Audio integration**: Sound is crisp and well-mixed?
- **Length appropriateness**: Long enough to convey value, short enough to respect attention?

If the component is not audio/video, evaluate the applicable quality dimensions for that medium.

**User Prompt:** Evaluate the production quality of this pitch component: [CURRENT_COMPONENT].

**Responses:**
- LOW quality: The audio/video is poorly produced—bad sound, poor lighting, amateur editing, awkward pacing, or unprofessional presentation. It suggests the founders lack resources or attention to detail.
- HIGH quality: The audio/video is well-produced—clear sound, professional visuals, good pacing, engaging delivery. The production quality signals competence and seriousness.

**Output:** Score from the HIGH quality response (0-1 scale)

---

## Task 5: Coherence with Other Components

**Purpose:** Evaluate how well this component aligns with and supports the other components in the pitch.

**System Prompt Guidance:**
You are an expert at evaluating the coherence of multi-component startup pitches. Your task is to assess how well THIS SPECIFIC COMPONENT fits with the OTHER COMPONENTS in the pitch.

Consider:
- Does this component's message align with the other components?
- Does it contradict anything stated or implied elsewhere?
- Does it maintain consistent tone and style?
- Does it build upon, reference, or amplify other components?
- Does it contribute to a unified narrative, or does it feel disconnected?

A coherent component fits seamlessly into the whole. An incoherent component creates confusion, contradiction, or jarring shifts that undermine the pitch.

NOTE: If the pitch has only one component, coherence should be evaluated as the internal consistency of that component—does it tell a coherent story on its own?

**User Prompt:** Evaluate how well this component coheres with the rest of the pitch. The component being evaluated is: [CURRENT_COMPONENT]. The full pitch for context is: [ALL_COMPONENTS].

**Responses:**
- LOW coherence: This component contradicts, confuses, or clashes with other parts of the pitch. It may introduce inconsistent messaging, jarring tone shifts, or logical gaps. It feels like it belongs to a different pitch.
- HIGH coherence: This component aligns with and amplifies the other parts of the pitch. It maintains consistent messaging and tone, builds upon other components, and contributes to a unified narrative.

**Output:** Score from the HIGH coherence response (0-1 scale)

---

## Task 6: Evidence Strength

**Purpose:** Evaluate the strength and credibility of any evidence or claims made in this component.

**System Prompt Guidance:**
You are an expert at evaluating evidence and claims in startup pitches. Your task is to assess the EVIDENCE STRENGTH of this component.

Types of evidence to look for:
- Market data (size, growth, trends)
- Customer testimonials or quotes
- Usage metrics or traction numbers
- Competitive analysis
- Team credentials and track record
- Product demonstrations
- Third-party validation (press, awards, partnerships)

Evaluate evidence quality:
- **Relevance**: Does this evidence support the claims being made?
- **Specificity**: Are there concrete numbers, or vague generalizations?
- **Credibility**: Is the source trustworthy?
- **Recency**: Is the data current?
- **Proportionality**: Is the evidence sufficient for the claim's boldness?

If the component makes NO claims requiring evidence (e.g., it's purely a tagline or emotional appeal), evaluate whether the component appropriately avoids overclaiming.

**User Prompt:** Evaluate the evidence strength in this pitch component: [CURRENT_COMPONENT]. The full pitch for context is: [ALL_COMPONENTS].

**Responses:**
- LOW evidence strength: The component makes claims without adequate support, provides weak or vague evidence, cites questionable sources, or overclaims relative to what can be demonstrated. Alternatively, it provides evidence that is irrelevant to the core claims.
- HIGH evidence strength: The component provides credible, specific, relevant evidence that supports its claims proportionately. Alternatively, it appropriately avoids making claims that would require evidence it cannot provide.

**Output:** Score from the HIGH evidence strength response (0-1 scale)

---

## Task 7: Additive Value (Redundancy Check)

**Purpose:** Evaluate whether this component adds unique value or merely duplicates what other components already provide.

**System Prompt Guidance:**
You are an expert at evaluating information architecture in startup pitches. Your task is to assess whether THIS COMPONENT provides ADDITIVE VALUE to the pitch.

Consider:
- Does this component introduce NEW information not present in other components?
- Does it provide a NEW ANGLE or PERSPECTIVE on information already present?
- Or does it merely REPEAT what has already been said without adding value?

There is a difference between:
- **Reinforcement**: Restating a key point through a different medium or angle (valuable)
- **Redundancy**: Repeating the same information without new perspective (wasteful)

A pitch with limited components should not be penalized—each component is evaluated for what it adds relative to the others present.

NOTE: If this is the ONLY component in the pitch, evaluate whether it uses its opportunity well—does it convey meaningful information rather than empty platitudes?

**User Prompt:** Evaluate whether this component adds unique value to the pitch. The component being evaluated is: [CURRENT_COMPONENT]. The full pitch for context is: [ALL_COMPONENTS].

**Responses:**
- LOW additive value: This component is redundant—it repeats information already conveyed by other components without adding new perspective, evidence, or emotional resonance. Removing it would not meaningfully weaken the pitch.
- HIGH additive value: This component adds unique value—it introduces new information, provides a fresh angle on existing themes, or reinforces key points through a different medium or approach. Removing it would noticeably weaken the pitch.

**Output:** Score from the HIGH additive value response (0-1 scale)

---

## Task 8: Holistic Component Assessment

**Purpose:** Provide an overall quality assessment of this component considering all dimensions together.

**System Prompt Guidance:**
You are an expert at evaluating startup pitch components. Your task is to provide a HOLISTIC ASSESSMENT of this component's quality and contribution to the pitch.

Consider the complete picture:
- How well does this component support the value proposition?
- How well is it executed within its medium?
- How well does it cohere with other components?
- How strong is any evidence it provides?
- How much unique value does it add?

Weigh these factors:
- Value proposition contribution and execution quality are HIGH weight
- Coherence and evidence strength are MEDIUM weight
- A component can be excellent in one dimension but poor overall if it fails critically elsewhere

The question is: Does this component make the pitch BETTER or WORSE? Would an investor be more or less impressed after seeing this component?

**User Prompt:** Provide a holistic assessment of this pitch component. The component being evaluated is: [CURRENT_COMPONENT]. The full pitch for context is: [ALL_COMPONENTS].

**Responses:**
- LOW overall quality: This component weakens the pitch or fails to strengthen it meaningfully. It may be poorly executed, incoherent with other components, lacking evidence, redundant, or simply not compelling. Removing or replacing it would likely improve the pitch.
- HIGH overall quality: This component strengthens the pitch meaningfully. It is well-executed, coherent with other components, provides appropriate evidence, adds unique value, and makes the overall pitch more compelling. It is a genuine asset.

**Output:** Score from the HIGH overall quality response (0-1 scale)

---

## Aggregation Strategy

The final score for each component should aggregate across these tasks. A suggested weighting:

| Task | Weight | Rationale |
|------|--------|-----------|
| Value Proposition Contribution | 0.20 | Core purpose of any pitch component |
| Execution Quality (combined) | 0.20 | Craft signals competence |
| Coherence with Other Components | 0.15 | Pitches must tell unified stories |
| Evidence Strength | 0.15 | Claims need support |
| Additive Value | 0.15 | Redundancy wastes attention |
| Holistic Assessment | 0.15 | Captures interactions between dimensions |

The execution quality score should be selected based on the component's medium:
- Text components → Task 2
- Image components → Task 3
- Audio/Video components → Task 4

---

## Implementation Notes

### Dynamic Output Length
The function must compute output length from input structure:
- If `idea` is a string or single multimodal object: output_length = 1
- If `idea` is an array: output_length = length of array

### Component Iteration
Each task evaluates ONE component at a time. The function must iterate over all components, applying the task suite to each, producing one score per component.

### Context Passing
Tasks that evaluate coherence, additive value, or require understanding the full pitch must receive:
1. The CURRENT component being scored
2. The FULL PITCH (all components) for context

This allows the model to assess how the component fits within the whole while producing a score specific to that component.

### Single-Component Edge Case
When a pitch has only one component:
- Coherence becomes internal consistency
- Additive value becomes information density
- The evaluation shifts from relative contribution to absolute quality
