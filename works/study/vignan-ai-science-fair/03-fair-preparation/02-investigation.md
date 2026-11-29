# Turn the assistant into a scientific investigation 🔍

A science-fair project can be a software **design investigation**: state a problem, define what you can test, observe the results, and report limitations. The study below is a proposed plan, **not a completed study or proof of effectiveness**.

## Research question

> When given a short source passage and a question, does this particular version of the assistant provide an answer supported by that passage, and does its citation lead to the correct source?

This asks about **answer support and source location**, not whether students learn faster or whether AI never makes mistakes.

## Build a small phone-friendly test set

Write 10 short passages yourself, with distinct facts and no private information. Example:

- Passage: “The imaginary library opens at 8 am and closes at 6 pm.”
- Supported question: “When does this library open?” Expected fact: **8 am**.
- Unsupported question: “How many books does it contain?” The passage does not say.

Make 5 supported questions and 5 unsupported questions, or adapt the counts. Label them before running tests so you don't choose expected answers after seeing the result. Use topics from school such as seeds, heat and everyday measurements if you prefer; check the facts first.

## Test and score each observed answer

| ID | Expected support | Answer shown? | Supported by passage? | Citation opens correct place? | Outside-source label/refusal if applicable? | Notes |
|---|---|---|---|---|---|---|
| 1 | Supported | Not tested | Not tested | Not tested | Not tested | — |
| 2 | Unsupported | Not tested | Not tested | Not tested | Not tested | — |

For each supported question, mark “yes” only if the answer is actually supported by the passage. Separately mark whether its citation opens the right source/location. For unsupported questions, record whether it refuses, labels another source, guesses or behaves differently; **do not assume** the result.

## Report the numbers honestly

Example only: if 4 out of 5 supported answers were supported by the passage, calculate 4/5 × 100 = **80% in this tiny example**. This is a made-up calculation, not your result. Report the numerator/denominator, failures and exact setup. Ten hand-picked tests do not establish performance on all textbooks or in every language.

A fair comparison with a different system would need the same passages/questions, answer conditions and a scoring method chosen before testing. Do not claim your project outperforms another product without a fair actual comparison.

## A second possible question: offline availability

After the app shell and materials are prepared on the same phone, does the tested question still work in airplane mode? Record the setup, answer and citation. This is a **device-specific observation**, not proof it works offline everywhere. Cloud answers, online rooms and web search need network access; an optional local model requires prior compatible setup.

## Ethics, AI and privacy

- Use invented passages and avoid names, private papers, passwords, health data and credentials.
- Connected AI or web search may transmit questions and excerpts to outside services; inspect the deployed app's privacy information.
- If classmates take part, ask your teacher about consent and rules; avoid collecting personal data. A study of learning outcomes needs a proper protocol, comparison and permission.
- Cite the [project repository](https://github.com/Techno-projects-cpu/Vignan-Vidyanikethan-AI), existing model providers and AI coding assistance honestly. Retrieval is finding passages; it is not training the model.
