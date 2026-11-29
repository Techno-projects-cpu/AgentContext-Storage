# Explain your project to judges — without pretending 🎤

Use your own words. The script describes the repository's design; remove or qualify any feature you haven't verified. Do not claim you trained a model or wrote all the code if you didn't.

## 45-second introduction

> Good morning. My project, Vignan Vidyanikethan AI, explores how students can study using their own learning material and check where an answer comes from. The system is designed to retrieve relevant passages, show source references and provide practice tools. Some functions can use an offline extractive mode after preparation; other functions need an internet connection or an optional compatible local model. It uses existing AI models and was developed with AI coding assistance under my direction, rather than a model I trained from scratch. A citation is a starting point for checking—not a guarantee that the answer is correct. I will show what I have personally tested and explain its limitations.

Personalise your role and collaborators honestly; test before saying a feature works on the fair device.

## Simple technical flow

1. **Input:** question plus saved, readable material.
2. **Retrieval:** search for passages related to the question, keeping source/location information where available.
3. **Answer route:** display relevant excerpts, or provide passages to an existing model to generate a response, depending on mode and availability.
4. **Citation:** show a link or reference to supporting material; the student must open and verify it.
5. **Practice:** the repo describes quizzes, flashcards and other tools built around learning material; demonstrate only what you have tested.

## Questions judges may ask

**Did you create an AI model?** No, the project uses existing models where configured; the offline extractive route is not itself a generative model.

**What did you build?** Explain truthfully the problem you chose, the features you requested, decisions you made, testing you personally performed and the AI coding assistance. The repository says an agent wrote code/tests under student direction; don't claim every line as your own.

**Why use citations?** They allow a reader to inspect the source. A citation can be wrong, irrelevant or attached to an inaccurate claim, so verify it.

**Is this new compared with other AI tutors?** Existing tools also provide tutoring and citations. Explain the specific combination you aimed for—student material, source checking and offline fallback—without saying you are the first or best unless you have evidence.

**Does it work without internet?** The repo describes a prepared, cached offline extractive mode. State only what you actually verified on the device. Web search, cloud AI and some social features require connectivity; optional local-model setup has device and download requirements.

**Does a local model train itself on my book?** The documented design retrieves relevant passages and supplies context; it does not change model weights. A retrieval index is not model training.

**Can it make mistakes?** Yes. Retrieval may pick irrelevant material; an existing model can generate wrong or unsupported statements; a source may itself be wrong. Always check.

**Is it safe for personal data?** Use non-sensitive material. The documented local mode keeps processing on-device; connected providers can receive relevant prompts/excerpts. Actual deployment and settings need checking. It has not had a professional security audit according to the judge page.

**Did you prove students improve?** Not unless you conducted a suitable study. A small passage/citation test assesses only what it measures; it does not establish learning gains.

**Why are you using AI tools to make an AI project?** Software projects commonly build on tools made by others. Be clear which tools you used and what decisions, testing and explanations are your own. Check competition rules about assistance and authorship.

**What if the internet stops?** Show a previously verified offline mode if it really works on your phone, otherwise a labelled real recording or a diagram and an honest explanation.

**Can teachers replace themselves with it?** It is intended as a study aid, not a replacement for teachers, independent judgement or reliable sources.

## Poster layout on one sheet

**Title:** Vignan Vidyanikethan AI — Evidence-Based Study Assistant

**Problem:** Students may have difficulty checking the source of an AI answer.

**Approach:** Student material → retrieval → answer/excerpt → citation → student checks.

**Demonstration:** One sample question, its answer and the opened source, *if tested*.

**Evidence:** Actual observed results only, with number of tests and failures. If not tested, write “testing planned”, not fabricated percentages.

**Limitations:** Answers/citations can be wrong; device/connectivity and privacy depend on the mode; no proven learning improvement yet.

**Credits:** Existing models, AI coding agent and any human collaborators, according to their actual contribution.

## Your practice checklist

- Explain the flow without memorising technical jargon.
- Open the cited source yourself; if wrong, say it is wrong.
- Rehearse with a real phone or a labelled recording; test any offline claim.
- Ask the teacher the fair's rules, time, whether devices/network are allowed, and how assistance must be disclosed.
- Prepare for a curious question you cannot answer: “I don't know yet. I would investigate it by …”
