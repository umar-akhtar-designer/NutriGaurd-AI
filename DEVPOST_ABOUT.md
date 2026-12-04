## Inspiration

Nutrient gaps are common, but they are invisible without a blood test — and most people never get one. At the same time, the first thing a clinician or community health worker can usually ask is not "what is your serum ferritin?" but "what did you eat this week?"

We wanted to test a narrower, honest question: **can a short food questionnaire rank people by their risk of inadequate dietary intake, using only public data and a model small enough to run locally?**

Nutrient inadequacy fits the brief well: it is common, diet-driven and measurable against a public reference (the Estimated Average Requirement). It is also easy to overclaim, so the project is deliberately framed as **screening, not diagnosis**.

## What it does

NutriGuard AI is a working full-stack screening tool:

1. A person answers a short questionnaire about **real foods** — how often they eat rice, eggs, lentils, milk, leafy greens, fruit, nuts and so on — plus portion size, supplement use, meals per day and basic demographics.
2. The FastAPI backend converts those answers into the same 17 features the models were trained on: seven food-group day counts, age, sex, education, income ratio, household size, meals per day, portion grams, supplement use and food-security context.
3. **Eight separately trained logistic-regression models** — iron, folate, vitamin B12, vitamin D, vitamin C, vitamin A, vitamin B6 and calcium — each return a risk band, a model probability, the estimated intake and the EAR reference.
4. The result page explains contributing dietary patterns and suggests food-based next steps. It can be downloaded as a PDF report.

The overall dietary-diversity score and affordability answers are shown as **secondary context**. They never produce the nutrient estimate.

Every result says: **screening estimate only — not a blood test, not a deficiency diagnosis.**

## How we built it

**Data.** Public CDC NHANES, two cycles: 2005–06 and 2007–08. We merge five modules on participant ID (`SEQN`): demographics, both 24-hour dietary recalls, total nutrient intake, supplement use, and food security as context. Only adults with two reliable recall days are kept: **4,050** in 2005–06 and **4,791** in 2007–08. No laboratory or biomarker file is downloaded or read anywhere.

**Labels.** For each nutrient the two recall days are averaged, and the label is `1` when the average is below the sex-specific Estimated Average Requirement — for example iron 11 mg for women, vitamin C 60 mg, folate 320 µg. Labels come from reported diet only. That is the key design choice: the model learns diet → inadequacy risk, not diet → blood level.

**Features.** 17 features, including seven food-group day counts (dairy, meat, legumes, nuts, grains, fruit, vegetables) that the questionnaire can actually collect. Food groups are inputs and never part of the label, so there is no leakage.

**Models.** One scikit-learn `Pipeline` per nutrient: median imputation → standard scaling → logistic regression (`class_weight="balanced"`, `C=0.5`, `max_iter=2000`). Imputation and scaling are fitted inside the pipeline on the training split only.

**Training and evaluation.** One deterministic 80/20 stratified split (`random_state=42`). The decision threshold is chosen only from 5-fold cross-validated out-of-fold probabilities on the training split (max F2, precision ≥ 0.35). The held-out test set is scored once and never used for tuning. No hyper-parameter search, no external data, no pre-trained model, no hosted AI API.

**Temporal external validation.** We froze the 2005–06 models and applied them, without retraining or re-tuning, to the independently collected 2007–08 survey. Seven of eight models kept their ranking ability.

**App.** React 19 + Vite + Tailwind frontend, FastAPI + Pydantic backend, scikit-learn models loaded from a single joblib bundle at startup. It is deployed as one permanent free Vercel Hobby project — static frontend plus the FastAPI app as a Python serverless function.

## Evaluation

**Task and metric.** Per-nutrient binary classification: is the two-day average intake below the EAR? The primary metric is **ROC-AUC**, which measures whether the model ranks a below-EAR person above an adequate person. We also report PR-AUC, precision, recall, F1 and the confusion matrix at the shipped threshold. **ROC-AUC 0.50 is the no-information baseline.**

**How it was measured.**

- One deterministic **80/20 stratified holdout**, seed 42.
- Threshold selected from **5-fold cross-validated out-of-fold training probabilities only**, maximising F2 subject to precision ≥ 0.35, because a missed at-risk person costs more than an extra flag in screening.
- The test set was untouched until the final report. Metrics are written to `ml/outputs_nutrients/metrics.json`.
- Temporal external validation: frozen 2005–06 pipelines and thresholds applied to 2007–08, labels rebuilt from that cycle's own recalls, no retraining.
- A stranger can rerun both evaluations with the commands in the README.

**Results.**

| Nutrient | Held-out ROC-AUC | External ROC-AUC (frozen) |
| --- | --- | --- |
| Iron | 0.773 | 0.765 |
| Folate | 0.762 | 0.753 |
| Vitamin B12 | 0.739 | 0.733 |
| Vitamin C | 0.785 | 0.767 |
| Vitamin A | 0.731 | 0.721 |
| Vitamin B6 | 0.786 | 0.795 |
| Calcium | 0.745 | 0.784 |
| Vitamin D | 0.664 | not possible (no 2005–06 intake variable) |

Seven of eight models are at or above 0.73 on the held-out split, and seven of eight keep 0.721–0.795 on the independent survey round. Thresholds transfer as well: recall stays above 0.90 for six models.

**What the result means.** The models provide a useful **ranking signal** for dietary screening. A high band means "this diet looks low in this nutrient and is worth a conversation" — not "this person is deficient".

**Scope and limits.** NutriGuard is a screening estimate from self-reported diet, not a diagnosis. It uses no blood test or biomarker, and the labels come from two 24-hour recalls. NHANES is a US sample with fortified foods, so performance in Pakistan and other settings may differ, and cross-population validation is our top next step. Vitamin D and B12 discriminate more weakly than the other six nutrients, and their bands are shown as rough signals. Sunlight, supplements and medical conditions are not captured. The model is not intended for children, pregnancy or people managing a diagnosed condition without clinician involvement, and survey weights are not applied, so the metrics describe these samples rather than national prevalence.

## Who benefits, and who could be harmed

**Who benefits.**

- Community health workers and primary-care teams who need a fast, food-based first screen before a referral or an expensive assessment.
- Students and researchers who need a transparent, reproducible dietary-risk pipeline built on public data.
- People who want early, practical feedback about the variety of foods they eat, without a blood test or a clinical appointment.

**Who could be harmed, and how we reduce that risk.**

- **False reassurance.** A high-intake result does not rule out a deficiency caused by malabsorption, illness, pregnancy or medication. The UI and PDF say this explicitly and never say "you are not deficient".
- **Anxiety or unnecessary action.** A high-risk band could worry someone or prompt self-prescribing. Every result is framed as a screening estimate, recommends foods rather than supplement doses, and points to a qualified professional for concerns.
- **Population mismatch.** A US-trained model may be wrong for South Asian diets and fortification patterns. This is stated in the app and model card, and cross-population validation is the top item for the next month.
- **Stigma and privacy.** Results are phrased as diet patterns to improve, not personal failure, and affordability is context rather than a risk label. Answers are processed in memory; there is no account, name, email or persistent storage.

## Challenges we ran into

- **Proving the label and the inputs measure the same thing.** The hardest problem was not training a classifier; it was building a label from reported diet and features the questionnaire could honestly collect, with no leakage and no laboratory data.
- **Turning food habits into trained features.** The questionnaire asks about foods, but the models expect NHANES food-group day counts. We had to define and document each mapping assumption, including a coarse portion-size proxy, instead of quietly guessing.
- **Deploying scikit-learn for free.** Our first serverless deployment failed because the inference path needed pandas, which was not available in the function. We rewrote inference to use a NumPy matrix and a small coercion helper, so all eight models load in the deployed function without a paid server or a laptop tunnel.
- **Keeping the claim honest.** It was tempting to report one "accuracy" number. We chose per-nutrient ROC-AUC plus temporal external validation, and we show the weak vitamin D and B12 results rather than hiding them.
- **Time and scope.** With a three-person student team we had to choose between more nutrients, more model families, or more careful evaluation. We chose careful evaluation.

## What we learned

- A small, interpretable model can still be useful when the label is defined carefully and the evaluation is honest.
- Temporal external validation is a much stronger claim than a random split, and it is cheap when the data already has two cycles.
- The weak nutrients are informative. Reporting vitamin D at 0.664 and saying it is weak is more credible than hiding it.
- "Screening, not diagnosis" is not just a disclaimer; it changes the product, the copy, the PDF and the threshold choice.

## What we would do with another month

**Model and evidence.**

- Collect or partner for a **South Asian / Pakistani dietary cohort** with consent, then rerun the frozen models and report the drop honestly. This is the biggest open question.
- Add **probability calibration** (Platt/isotonic) and decision-curve analysis, so a reported probability means what it says.
- Replace the two-recall label with **3+ non-consecutive recalls or a validated FFQ**.
- Improve the weak nutrients: add sunlight and supplement-dose questions for vitamin D, and a dietary B12 source breakdown.
- Apply **NHANES survey weights** and report confidence intervals.
- Test **fairness across age, sex and income groups** and publish subgroup metrics.

**Product and deployment.**

- Add uptime monitoring and a one-click judge demo mode to the permanent deployment.
- Run usability testing with community health workers and students.
- Add **Urdu and low-literacy** versions and a printable one-page counselling sheet.
- Add an explicit **"not for pregnancy / children / diagnosed conditions"** gate before the questionnaire.

## Full attribution

- **Dataset:** CDC / National Center for Health Statistics, *National Health and Nutrition Examination Survey (NHANES), 2005–2006 and 2007–2008*, public-use files. We downloaded the demographic, dietary recall, total nutrient intake, supplement and food-security modules only. We do not redistribute the raw `.xpt` files.
- **Reference standards:** Dietary Reference Intakes / Estimated Average Requirements from the National Academies of Sciences, Engineering, and Medicine; WHO/FAO dietary-diversity guidance (MDD-W, DDS/FCS); HFIAS food-security scale.
- **Software:** Python, scikit-learn, NumPy, pandas, joblib, FastAPI, Pydantic, React, Vite, Tailwind CSS, pdf-lib, framer-motion, lucide-react, Recharts. Open-source dependencies used under their respective licences. No hosted AI/model API is called at training or inference time.
- **Code and models:** Questionnaire, FastAPI backend, feature mapping, eight scikit-learn pipelines, evaluation scripts, frontend and PDF report were written by Team NutriGuard. No pre-trained model weights or third-party training code were used.
- **Team:** Umar Akhtar (frontend, backend, AI/ML pipeline, training and evaluation, deployment), Sahar Mushtaq (research, questionnaire design and wording review, demo videos), Khizar (dataset review, side analysis, consistency checks).
