# Case files: think like a researcher 🕵️

All scenarios and numbers are **invented for practice**, not CCMB questions or actual experimental data. Don't perform biological experiments without appropriate trained supervision.

## Case 1: a negative control is positive

A lab tests samples A and B for a DNA target. Its positive control has a band at the expected position; a negative control, which should have no target, also has a band there.

- **Observation:** the negative control gave an unexpected signal.
- **Possible explanations:** contamination, mislabelling or another error. It is not proof of exactly where contamination occurred.
- **Conclusion:** results should be questioned; investigate and repeat appropriately. A positive sample cannot confidently be accepted as correct from this run alone.
- **Trap:** “the positive control worked, so every result is valid” ignores the failed negative control.

## Case 2: a failed positive control

Sample A and the positive control both show no band; the negative control has no band.

- **Observation:** the positive control failed to produce its expected signal.
- **Possible explanations:** extraction, amplification, reagents, equipment or other steps may have failed, depending on where the control entered the process.
- **Conclusion:** a negative sample result is not secure when the relevant positive control fails. A clean negative control does not demonstrate that the detection method worked.

## Case 3: band sizes, not band brightness

Under the same gel conditions, a labelled reference shows 200-base-pair fragments travel farther than 500-base-pair fragments. An unknown band aligns with 200 bp.

- It is **consistent with approximately 200 bp**, subject to resolution and proper reference interpretation.
- A matching size alone does **not prove the DNA has the expected sequence**: different sequences can be the same length.
- A brighter band is not automatically a different size; brightness and migration position are different observations.

## Case 4: replication and variation

A treated group has values 4, 5, 6; a comparison group has 3, 4, 5 (same units).

- Treated mean = (4+5+6)/3 = **5**. Comparison mean = (3+4+5)/3 = **4**.
- The observed mean difference is **1 unit** in this tiny hypothetical sample.
- It does not prove the treatment works for every individual or establish statistical significance. Sample selection, controls, variability and repetitions matter.

## Case 5: rare condition and positive results

Imagine **1,000 people**, 10 truly have a condition. A hypothetical test has **90% sensitivity** and **95% specificity**. Assume these values apply exactly to this population:

- Of 10 with the condition: **9 true positives**, 1 false negative.
- Of 990 without it: **940.5 true negatives and 49.5 false positives on average**. These fractional counts are expected values, not individual people.
- Expected positive results = 9 + 49.5 = 58.5. Fraction of positives that are true positives = 9/58.5 ≈ **15.4%**.
- This is a toy calculation, not a real diagnostic recommendation. Prevalence, test performance and independent confirmatory testing matter. A qualified clinician interprets actual results.

## Case 6: which explanation fits?

An enzyme-associated reaction is slower after a sample was exposed to high heat. One possible explanation is that the enzyme's structure changed and its activity fell. Other possibilities include different pH, concentration or measurement error. Without controls, the observation alone doesn't identify the cause.

## 10-second recap

- PCR = copies; sequencing = base order; gel = separates by movement/size under specified conditions.
- Expected positive missing → method may have failed. Unexpected negative-control signal → possible contamination or other error.
- Same band position ≠ same sequence. A DNA signal ≠ necessarily a live organism.
- Mean difference ≠ proof of universal effect. A test's predictive value depends on prevalence as well as sensitivity and specificity.
