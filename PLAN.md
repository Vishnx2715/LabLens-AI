# LabLens AI | Engineering and classroom plan

[Overview](README.md) · [Illustrated proposal](LabLens-AI-Proposal.pdf)

**Decision to test** — Can a student use a fault in one practical to reason about a different instrument, once the tutor stops giving hints?

This is a proposed Android design for a shared classroom phone. The numerical thresholds below are initial acceptance targets. They have not been established by device trials.

## 1. Classroom design

A physics teacher sets up a station with one shared Android phone, a stable support, a ruler, string, a coloured bob, a steady tone source such as a tuning fork, and a board with a measured incline. A second device or a classroom speaker can provide a known tone where available. The student phone stays on the support during motion tracking.

**Example 15-minute activity**

| Time | Student action | Evidence for the teacher |
| --- | --- | --- |
| 0–2 min | A pair predicts whether volume changes frequency and selects a steady source. | Prediction in the students’ own words |
| 2–5 min | Record a short tone with a second tone present. Explain the two peaks. | Frequency spectrum, quality flag and first explanation |
| 5–8 min | Remove only the second source. Record again from the same position. | Linked before-and-after spectra and chosen correction |
| 8–12 min | Switch roles. Inspect a separate inclination example with the phone moving. | Unaided explanation and the proposed repeat |
| 12–15 min | Write a conclusion and discuss what remains uncertain. | One observation sheet for the pair |

The second instrument can use an explicitly labelled practice trace when a live station is unavailable. A learner can complete the activity with a teacher’s device and a paper answer sheet if personal phones are restricted.

## 2. Technical architecture

| Layer | Proposed choice | Responsibility |
| --- | --- | --- |
| Android interface | Kotlin and Jetpack Compose | Show apparatus setup, permission explanations, prediction, evidence, retry and notebook. |
| Acquisition | CameraX, AudioRecord and SensorManager | Check hardware availability and timestamp short captures. Activate only the selected sensor. |
| Measurement | Local Kotlin functions and a frequency transform | Calculate quantities, detect unusable intervals and report the evidence behind a warning. |
| Tutor | Small, local English text classifier plus a reviewed question bank | Suggest a topic from a short answer, request confirmation and retrieve a question relevant to the current observation. |
| Records | Room and Android PDF export | Link attempts, retain the student’s words, show the teacher a summary and support deletion. |

**Data flow.** The phone would collect a signal, extract a trace and check its quality. A failed check preserves the available evidence and withholds an unreliable result. A passed check produces a value with units and assumptions. Both paths invite an explanation. The pair can then repeat a trial, link a correction and export a report.

**Proposed trial record**

| Field group | Contents |
| --- | --- |
| Identity | Anonymous session code, experiment, attempt ID and previous attempt ID |
| Provenance | Live or simulated, sensor availability, algorithm version, calibration check and units |
| Observation | Relative timestamps, compact derived values, missing intervals, quality flags and optional result |
| Learning | Prediction, initial explanation, suggested topic, student confirmation, prompt, single change and conclusion |

Keep raw video and audio out of the database. Store illustrative examples separately from live observations. Exclude sample runs from teacher counts of live work. Do not replace original measurements when a student corrects an input.

## 3. Measurement methods and failure handling

### Sound frequency

- **Question.** Does turning up the volume change the frequency of a steady tone?
- **Method.** Start with a short steady sound. Use the actual sample rate and successive Hann-windowed fast Fourier transforms. For a transform of length N at sample rate fₛ, bin k represents k × fₛ / N Hz. Compare strong peaks across windows and report a median frequency only for a stable, dominant tone.
- **Decision.** Flag clipping, weak signals, drifting peaks or competing frequencies. Multiple peaks can arise from harmonics or interference. Ask the learner to test a possible cause before drawing a conclusion.
- **Example.** A 440 Hz reference and a separate 660 Hz tone produce two peaks. Muting the second source while keeping the first fixed should leave a peak near 440 Hz. This is an illustrative prediction.

### Pendulum motion

- **Question.** Does doubling the length double the period?
- **Method.** Fix the camera, use a small release angle and measure from the pivot to the bob’s centre. Track horizontal marker position against frame timestamps. Use 11 successive centre crossings in one direction to time 10 full cycles. Estimate the mean period as elapsed time divided by 10.
- **Decision.** Exclude runs that span missing observations or contain too few crossings. A gyroscope can flag rotation. It cannot establish that the support never translated. Without a gyroscope, mark rotation as unchecked.
- **Example.** Ten cycles in 14.20 seconds give 1.42 seconds per cycle. For small swings, the model T = 2π√(L/g) predicts about 2.01 seconds after doubling length. Clear an obstructed view before changing length so the tests remain separate.

### Inclined plane

- **Question.** Can movement change a calculated angle when the board stays fixed?
- **Method.** Check the phone face up on a level table, then place it flush against a stable board. For the mean stationary acceleration vector, estimate unsigned slope from horizontal as atan2(√(ax² + ay²), |az|), where az is the component perpendicular to the screen. Convert radians to degrees.
- **Decision.** Withhold the estimate during unstable readings or a failed level check. A case or camera bump can bias a steady reading. Compare with a mechanical reference.
- **Example.** A board with 10 cm vertical rise over 20 cm horizontal run has an angle of approximately 26.6°. Compare the phone reading to that independent geometric estimate.

## 4. What the AI should decide

The tutor’s task is narrow. Given the practical, an observed signal condition and a student’s words, which follow-up question would help that student reason about the evidence?

1. Prepare teacher-reviewed examples of common explanations for each practical. Start with English and support selectable topics for accessibility.
2. Represent each answer using weighted words and short character sequences. Compare it with labelled examples using cosine similarity. Only consider prompts compatible with the practical and the observation.
3. If the best topic is weak, ambiguous or contradicted by a negation, ask the student to clarify. Offer the original explanation for editing and an “Other” choice.
4. Have the student confirm a suggested topic. Retrieve a reviewed prompt. The model never invents sensor readings, grades a student or certifies a physical cause.
5. Compare these prompts against a fixed hint for each warning. Keep the simpler hint where it performs equally well.

A later multilingual version would need separate teacher-reviewed Tamil and English examples and evaluation with mixed-language answers. Do not infer multilingual performance from English tests.

## 5. Five-day prototype plan if shortlisted

| Date in December 2026 | Priority | Evidence needed before moving on |
| --- | --- | --- |
| 16 | Agree on the trial record, set up Android, verify permissions and test the riskiest camera assumption early. | Spot one marker on a plain background. Record a reference tone and a level reading. List unavailable sensors. |
| 17 | Complete sound measurement, flag competing peaks and connect a repeat to its original trial. | Show two spectra, a student explanation and a report on one phone. |
| 18 | Add gravity-based inclination and test the first tutor examples. | Compare a stable board with moving-phone samples. Confirm a topic and reject a poor match. |
| 19 | Complete camera timing, merge the notebook and review offline behaviour. | Compare a clean swing with a blocked marker. Freeze measurement thresholds and the prompt bank. |
| 20 | Run held-out checks, profile the devices, record the team demo and prepare the submission. | Publish measured results, unavailable cases and known failures separately. |

**Scope control.** Protect one complete, live sound investigation first. If camera tracking is unreliable, keep it in the roadmap and use a labelled practice trace for explanation only. Defer cloud accounts, school-wide dashboards, additional subjects and large generative models.

**Work allocation.** The work can be split among Android and sensor integration, measurement and tutor logic, and classroom design and validation. A smaller team should reduce the number of live modules before reducing measurement checks.

## 6. Acceptance tests

Use separate development and evaluation examples. Fix thresholds before scoring. Test on two Android phones where available. Record model, OS version, sensor availability and rejected trials. Any missing observations count as missing results.

| Area | Held-out check | Proposed threshold |
| --- | --- | --- |
| Sound | 250, 440 and 880 Hz reference tones × 2 phones × 5 repeats | Median absolute relative error ≤2% on usable trials. Report availability by frequency. |
| Inclination | 0°, 15° and 30° reference surfaces × 2 phones × 5 repeats | Median absolute error ≤3°. Log error direction and failed level checks. |
| Motion | 0.50, 0.75 and 1.00 m × 2 phones × 5 repeats | Median absolute relative period error ≤3% against manual video timing of the same cycles. |
| Reliability | Per module, test 15 deliberate faults and count false alarms among the 30 clean trials. | At least 12 correct flags in 15 faulty trials and at most 3 false alarms in 30 clean trials per module. |
| Tutor | 30 unseen explanations balanced across the three practicals, including ambiguous answers. Hide whether prompts came from the classifier or the fixed baseline. | At least 24 suitable prompts and more suitable selections than the baseline. Report abstentions separately. |
| Offline use | Enable airplane mode. Run capture, retry, notebook, PDF export and deletion. Deny each permission in turn. | No network dependency, silent substitution of sample data or loss of earlier work. |

For each practical, test five instances of three faults. Sound faults are weak tone, clipping and a competing source. Motion faults are hidden marker, early stop and camera rotation on supported phones. Tilt faults are motion, failed level check and insufficient samples.

The full matrix covers 90 clean and 45 faulty recordings. It is a validation programme. If the prototype window permits only a subset, prioritise the sound module and report exact sample counts. Never extrapolate one phone’s results to all devices.

## 7. Learning impact and school adoption

**Exploratory pilot.** With school approval and appropriate consent, invite one teacher and 12 pairs. Randomly allocate six pairs to a graph and worksheet and six to LabLens. Use the same equipment, activity time and final unfamiliar example. Hide group labels from the teacher.

**Scoring.** Give one point each for identifying relevant evidence, proposing a controlled change and stating how to check the outcome. Compare group scores out of three, completion, review time and requests for help. Check whether weaker readers need a simpler prompt. A pilot this size would guide redesign rather than establish a general learning effect.

**Adoption.** Start with one science department. Offer the basic practical at no charge during the pilot. Ask five teachers whether they would schedule a second session. Explore annual school licences for curated activity packs, class summaries and training only after a department identifies a budget. No pricing or customer commitments are assumed.

**Costs.** Track teaching time, consumables, shared equipment, support, translation, device testing and content review. Divide total session cost by completed pair activities. Calculate annual contribution per school as licence revenue less onboarding and ongoing delivery costs. Estimate the number of schools needed to cover fixed development costs only after observing both figures.

## 8. Scaling and safeguards

| Stage | What expands | Condition for expansion |
| --- | --- | --- |
| One phone | Shared pair sessions, local records and print export | Stable readings and clear withdrawal of permissions |
| One school | Multiple stations, teacher review and curriculum packs | Repeat use with less review effort and no confusion between live and sample data |
| Multiple schools | Additional device profiles, regional language packs and teacher training | Independent calibration checks, language evaluation and school approval |
| New experiments | Add a sensor adapter, measurable question, known reference, failure examples and reviewed prompts | Separate tests for each instrument and each supported condition |

Use anonymous pair codes and local deletion by default. Do not require logins or automatic uploads. Let the school choose when to export a report and clear the device after review. Stop sensors when leaving an activity. Communicate quality flags with words and symbols so colour is never the only cue. Where student phones are prohibited, run a teacher-led station.

## 9. References

- [CBSE Physics curriculum 2026–27](https://cbseacademic.nic.in/web_material/CurriculumMain27/SecPart2/Physics_SecP2_2026-27.pdf#page=8) · Class XI practical work and the pendulum example.
- [ASER 2024, rural India, Table 10](https://asercentre.org/wp-content/uploads/2022/12/India-2.pdf#page=4) · Household phone access and availability for a task.
- [Holmes, Wieman and Bonn, 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4568696/) · Repeated comparisons in university physics. The school application needs separate evaluation.
- [phyphox](https://phyphox.org/experiment/pendulum/), [Pocket Lab](https://www.critabcd.com/dp-physics/lab) and [StarlyLab](https://www.starlyware.com/products/starlylab/) · Existing approaches to phone-based measurement and guided practicals.
- [CameraX](https://developer.android.com/media/camera/camerax/analyze), [AudioRecord](https://developer.android.com/reference/android/media/AudioRecord) and [Android motion sensors](https://developer.android.com/develop/sensors-and-location/sensors/sensors_motion) · Proposed Android acquisition interfaces.
