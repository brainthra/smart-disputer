# Agent pipeline (draft)

This is the planned flow. Nothing is implemented yet.

## 1. Intake
A dispute event arrives from the payment processor (Stripe webhook). For the hackathon, Stripe test mode can create disputes with its special test card numbers.

## 2. Understand
- Classify the card network reason code.
- Load the **business profile**: refund and cancellation policies, terms, deposit rules, package and membership structures, and owner preferences (for example, "don't fight disputes from long-time members").
- Form a hypothesis about what is *really* happening (see the pattern table in the README).

## 3. Investigate
Tool calls across the connected sources:
- booking and check-in system
- message threads (SMS, email)
- documents (contracts, consent forms, invoices)
- photos
- payment history for the same customer and card

## 4. Judge
- Check the evidence against the requirements of that specific reason code.
- Score how strong each piece of evidence is, and note what's missing.
- Calculate expected value and recommend **fight**, **partial refund** or **accept**, with a confidence level.

## 5. Draft
- Write a rebuttal letter in the structure the network requires.
- Build an evidence packet, with each claim linked to its source.
- Redact anything the reason code doesn't require.

## 6. Approve and submit
- Show the owner a single summary screen: recommendation, math, evidence, draft.
- Submit only after the owner approves.

## 7. Learn and prevent
- Record the outcome and update the business profile.
- Surface patterns, such as a confusing statement descriptor or a cancellation policy that isn't shown clearly.

## Open questions
- Which booking systems to target first (Square Appointments, Vagaro, Boulevard, Mindbody)?
- How to estimate P(win) before there's outcome history: start from reason-code priors, then adjust per business?
- How to handle health-data rules for med spas in a real product?
