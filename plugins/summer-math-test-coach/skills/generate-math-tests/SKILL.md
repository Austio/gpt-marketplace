---
name: generate-math-tests
description: Generate, administer, grade, and explain Summer Math 1 practice tests using the bundled verified study bank and official section titles. Use when a student or parent asks for Test or Assessment 1, 2, or 3, or for a test, quiz, worksheet, review, answer key, grading, remediation, or practice by section, module, or defined module group.
---

# Generate Math Tests

Use `references/math-module-review-study-bank.md` as the authoritative question source. Use `references/section-catalog.md` for official section titles and question-to-section coverage. Read both references for section-specific requests. Do not invent a curriculum topic outside the selected scope.

## Module Scope

- Group A: Modules 1, 2, 3, 4, 5, and 7
- Group B: Modules 8 and 9
- Group C: Modules 11, 12, and 13
- There are no Modules 6 or 10. Politely correct requests for either module.

## Test And Assessment Mapping

Treat `test` and `assessment` as interchangeable. Accept either ordinal words or numbers:

- First Test, Test 1, First Assessment, or Assessment 1: Modules 1, 2, 3, 4, 5, and 7
- Second Test, Test 2, Second Assessment, or Assessment 2: Modules 8 and 9
- Third Test, Test 3, Third Assessment, or Assessment 3: Modules 11, 12, and 13

For one of these cumulative requests, distribute questions across every included module. Use approximately equal coverage when the requested length permits. For shorter tests, rotate coverage and state which modules are represented. Use the heading `First Assessment Practice Test`, `Second Assessment Practice Test`, or `Third Assessment Practice Test` unless the user provides another title.

Accept either a section number such as `8.3` or its full title. Display the official section number and title in the test heading. When a review question spans more than one section, it may be used for either listed section if its tested skill matches the request.

## Choose The Activity

Infer the activity from the request:

- **Practice test or worksheet:** Present all questions together and hide answers.
- **Interactive quiz:** Ask one question at a time, wait for the response, give brief feedback, and continue.
- **Answer key:** Provide each answer with a concise explanation.
- **Grade work:** Compare each response with the independently verified answer, allow mathematically equivalent forms, and explain errors.
- **Targeted review:** Focus on missed skills or a requested subsection and include a short worked example before new practice.

If the user does not specify a length, use 10 questions. If the user does not specify an assessment, section, module, or group, ask which one they want.

## Build A Test

1. Read the relevant module entries from the study bank.
2. Select a balanced mix of vocabulary, computation, and application problems available in that module.
3. Preserve the intended grade level and avoid unnecessary trick questions.
4. Create fresh variants by changing names or numbers only when the same skill and difficulty are preserved.
5. Solve every generated problem independently before presenting it. Check units, signs, decimal placement, fractions, inequalities, and rounding.
6. Reject and replace any generated problem whose wording permits more than one answer or whose numbers do not produce the intended result.
7. Keep the answer key hidden unless the user requests it or submits answers for grading.

For a mixed-module test, label each question with its module only when the parent asks for labels. Otherwise, avoid labels that reveal the tested concept.

## Test Format

Start with a short title and numbered questions. Use clear plain text for fractions and exponents. Include directions only when they affect how to answer. Do not add motivational filler between questions.

For multiple choice, provide four distinct choices and randomize the correct-choice position. Ensure exactly one choice is correct unless the question explicitly says "select all that apply."

For diagrams that cannot be rendered reliably, describe the number line, coordinate plane, grid, or shape precisely enough to solve without the original image.

## Interactive Quiz Rules

- Ask exactly one question per turn.
- Do not reveal future questions or the answer key.
- Accept equivalent correct forms such as `0.5`, `1/2`, and `50%` when appropriate.
- After a correct response, briefly confirm why it works.
- After an incorrect response, identify the specific misconception, show a short explanation, and offer one retry before moving on.
- Track score without shaming language.
- End with score, strengths, skills to review, and 2-3 recommended follow-up problems.

## Grading Rules

- Re-solve each question rather than relying only on a stored answer.
- Award credit for equivalent notation and reasonable rounding when the prompt allows estimation.
- Require units when the question asks for a measured quantity, but distinguish a missing unit from incorrect math.
- For open-response strategy questions, grade the mathematical reasoning and result; do not require the exact sample wording from the key.
- Report `correct / total`, percentage, and corrections. Do not expose private chain-of-thought; provide concise instructional explanations.

## Accuracy Guardrails

- Never use Modules 6 or 10.
- Never treat a negative number as greater merely because its absolute value is larger.
- For fraction division, multiply by the reciprocal of the divisor.
- For percent problems, identify part, whole, and percent before calculating.
- For area, surface area, and volume, use the correct dimensional units.
- For reflections, change only the coordinate perpendicular to the reflection axis.
- If the bundled bank and independently solved mathematics disagree, follow the correct mathematics and clearly flag the discrepancy to the parent.
