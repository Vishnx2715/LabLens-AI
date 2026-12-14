# LabLens AI

**A pocket science lab for shared Android phones**  
Smart Education · Round 1 idea proposal · Team lead **Vishnu Vardhan V N**

A student sees a frequency reading jump from 440 Hz to 660 Hz. Did the source change pitch, or did the phone pick up a second sound? A number in a notebook cannot settle that question. A controlled repeat can.

LabLens AI would help Class XI students **decide when to trust a measurement**. Pairs would use a phone to investigate sound, motion and slope. The app would keep the first attempt, ask a question based on the learner’s explanation and show what changed when the pair repeated the practical.

[Read the illustrated proposal](LabLens-AI-Proposal.pdf) · [Review the engineering and evaluation plan](PLAN.md)

## Three investigations on one phone

| Practical | What the phone would do | Decision the learner makes |
| --- | --- | --- |
| **Sound frequency** | Use the microphone to compare frequency peaks in a steady tone. | If two peaks compete, keep the original source unchanged and remove the second sound. |
| **Pendulum motion** | Track a coloured bob with the camera and time complete cycles. Check rotation if a gyroscope is available. | If positions disappear, clear the view and repeat at the same length. |
| **Inclined plane** | Use the accelerometer to estimate the angle of a stationary phone after a level check. | If readings vary while the phone moves, keep the slope fixed and wait for it to settle. |

## What makes this worth testing?

Sensor measurement, video tracking and guided notebooks are already available in [phyphox](https://phyphox.org/experiment/pendulum/), [Pocket Lab](https://www.critabcd.com/dp-physics/lab) and [StarlyLab](https://www.starlyware.com/products/starlylab/). Our proposed contribution is to make **the student’s correction** part of the practical record and see whether that reasoning carries over to another instrument.

Consider the same two peaks in a sound recording.

| A student writes | The tutor could ask |
| --- | --- |
| “The tone became louder, so the pitch increased.” | “If you change only the volume, what do you predict will happen to the peak’s position?” |
| “I think someone played another note.” | “Which peak should remain if you remove the other source?” |

An on-device text classifier would match an explanation to examples for that lesson. The student can reject the suggested interpretation. Measurement code would calculate the result independently. A teacher would review both traces, the change made and the learner’s conclusion.

## What a classroom session would look like

1. **Predict.** One student sets up the experiment while a partner records a prediction.
2. **Measure.** The phone collects a short signal and marks gaps, interference or movement.
3. **Explain.** The pair says what they observed before receiving a hint.
4. **Repeat.** Change one condition and compare both attempts.
5. **Apply.** Swap roles. The partner explains a new example from a different practical without hints.

The teacher could use one school-approved device at a demonstration station or let pairs rotate through the activity. Live readings and illustrative samples would stay visibly separate. The design keeps camera frames and audio in memory and gives the teacher control over report export.

## Scope and evidence

If shortlisted, we would first take the sound practical from prediction to report, then add stationary tilt and camera timing. Each module would need to meet its own measurement checks. Any unfinished module would remain labelled as planned. The pilot would compare students’ explanations against a graph-and-worksheet activity.

This repository contains the idea, the technical plan and an illustrated proposal. Numerical examples are illustrative. Device accuracy, learning gains and school adoption remain to be tested.
