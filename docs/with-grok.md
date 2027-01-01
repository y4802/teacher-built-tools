# What I would build with Grok

[Portfolio](../README.md) · [Current engineering work](engineering.md)

After an assessment, my students and I have different questions. They want to know what to practice tonight. As a high school teacher, I need to decide what to teach tomorrow. I want to use Grok to develop tools that help us answer both questions.

These are proposed projects. All scores, passages and draft materials below are fictional examples. The three [recorded apps](../videos/portfolio-120s.mp4) work independently of Grok.

## One assessment, two audiences

My first prototype would be a Windows app that reads scored items locally and groups them by the skill each question tests. It would keep unanswered items separate from incorrect answers and show the denominator for every figure.

### A fictional reading exercise

> 비가 그쳤는데도 그는 우산을 접지 않았다. 손에 든 편지가 젖을까 봐서였다.
>
> The rain had stopped, but he kept his umbrella open. He was afraid the letter in his hand would get wet.

In this example, a learner answers ten equally weighted questions about several passages, including the one above.

| Skill | Correct answers | Questions | What to practice |
| --- | ---: | ---: | --- |
| Finding explicit details | 4 | 4 | Locate the exact phrase that states a fact. |
| Supporting an inference | 2 | 4 | Explain how a detail supports a conclusion. |
| Vocabulary in context | 1 | 2 | Check a word's meaning against the surrounding sentence. |
| **Total** | **7** | **10** | |

**For the student** · A private progress card would pair the score with one concrete next step.

> You found all four explicit details. Now try connecting a detail to an idea. What might the open umbrella suggest about how the character feels about the letter? Quote a phrase and explain your reasoning.

A follow-up practice sheet could give the learner a new passage and a hint they can reveal after the first attempt.

**For the teacher** · A separate class dashboard would show item-level results and a suggested activity. In this fictional class, 8 of 20 learners supported their inference with evidence on one question. I would review the responses to see whether students needed help choosing a quotation or explaining it.

> **Five-minute lesson** · Put two headings on the board, “What the text says” and “What I infer.” Model one pair, then ask students to supply another. End with a new sentence and ask for one inference backed by a quotation.

The class handout would contain only the activity and teaching materials. A teacher would choose what to share and could edit or discard every suggestion.

### How I would use Grok

1. **Build and test the calculations.** I would use Grok Build to help write local import checks and tests for missing items, repeated rows and unequal point values. The app would calculate results from teacher-scored work.
2. **Draft materials by skill.** I would use the Grok API with original sample passages and generic skill descriptions to create a bank of practice tasks, hints and teaching activities. The app would match approved materials to results locally. This design keeps student names, marks, writing and school records out of model requests.
3. **Check the output.** I would test that the learner's 7 out of 10 and the class's 8 out of 20 appear only in their respective views. I would inspect outgoing test requests for forbidden fields and check that no draft reaches a student without teacher approval.

Here is a sample request I would use when preparing the materials, before loading any scores.

> Using the umbrella passage above, write two hints in Korean. The first should help a reader notice a detail. The second should ask how that detail supports an inference. Leave the interpretation to the reader.

I would reject a hint that tells the student how the character feels. I would also check that quotations match the passage exactly.

## Other learning and teaching tools

| Proposed tool | What Grok would help me develop | What I would check |
| --- | --- | --- |
| Reading coach | Graduated hints for original Korean passages | The first hint prompts a search for evidence without giving away the answer. |
| Writing revision tool | Examples of how to strengthen a claim and a checklist students can apply locally | The student retains the wording and chooses the revision. |
| Discussion planner | Questions that invite competing interpretations of a passage | Each interpretation can be defended with textual evidence. |
| Rubric editor | Draft criteria illustrated with pairs of invented responses | The teacher can revise every criterion and retains grading authority. |

## Testing the existing worksheet converter

The [worksheet demo](../videos/worksheets-35s.mp4) shows two converted files. I also checked the underlying tables. A harder question is whether a blank cell or a long Korean sentence causes an answer to move.

I would ask Grok to vary one feature of an invented worksheet at a time. I would compare the converted result with a reference table created before conversion. [The test design](engineering.md#proposed-grok-experiment) covers merged headers, wrapped text and empty cells.

For the Builders program, I could share small synthetic examples with the expected result, the observed behavior and steps to reproduce it. That would let me give precise feedback on Grok's handling of Korean text and table layouts without sharing school data.
