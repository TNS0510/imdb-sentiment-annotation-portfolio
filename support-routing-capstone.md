# Support-routing Dataset — AI Data Annotation & Evaluation Capstone

**Learner:** Abubakar Jibrin  
**Result:** 100/100  
**Assessment:** Graded and completed  
**Dataset:** Fictional training messages

## What I did

- Applied four support-routing labels: Billing, Delivery, Account and General.
- Annotated eight original fictional messages.
- Created 12 additional synthetic practice messages and marked them separately.
- Prepared annotation guidelines and an edge-case log.
- Completed two adjudications following the Scenario Update.
- Reviewed model predictions and calculated accuracy and per-class recall.

## Evaluation results

| Measure | Result |
|---|---:|
| Correct predictions | 6 / 8 |
| Accuracy | 75% |
| Billing recall | 50% |
| Delivery recall | 100% |
| Account recall | 50% |
| General recall | 100% |

The evaluation used only the eight original messages. The 12 synthetic examples were kept separate and were not included in the model metrics.

## Scenario Update decisions

- **M3 — Account:** Kept as Account because the actual request was to reset a password; the subscription reference was incidental context.
- **M5 — Billing:** Kept as Billing because the refund request came first. The parcel enquiry was recorded as a secondary intent and the message was flagged as multiple-intent.

Neither original label changed after adjudication, so the model accuracy remained 75%.

## Feedback

The instructor awarded **100 out of 100** and praised the message annotations, handling of the Scenario Update, synthetic test set, edge-case notes, metrics and error analysis. The improvement note was to keep formatting alignment consistent across text and spreadsheet files.

## Tools and disclosure

ChatGPT assisted with organising the work, checking calculations and drafting explanations. The examples were fictional; no real customer information was used. This was a training capstone, not paid client work.

## Scope

This page records the capstone result and methodology. It does not publish real customer data or claim production deployment experience.
