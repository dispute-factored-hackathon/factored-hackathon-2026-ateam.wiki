# Current user stories

## Phone customer

### Choose a consistent language

**As a caller, I want Izzy to use my registered language and regional accent, or ask my preference when my number is unknown, so that I can understand the process immediately.**

- A known phone loads profile preference but does not authenticate silently.
- An unknown phone uses the country code only as a hint.
- Language can change at any time without losing state.

### Authenticate for the demo

**As a caller, I want to choose automatic registered-phone lookup or enter my Factored ID on the keypad so that I can access only my synthetic transactions.**

- Izzy explains that phone lookup needs no typing.
- Factored ID is six digits and is never requested aloud.
- Failure exposes no transaction and can lead to a human.

### Find the purchase from imperfect memory

**As a customer, I want to describe whatever I remember so that Izzy can find the transaction without requiring an exact amount.**

- Merchant, approximate amount, date, place, currency and channel can be combined.
- Izzy says which filters are active and lets the customer edit, remove or clear them.
- Phone presents one candidate at a time, asks for a useful missing clue after rejection and stops after three failed guesses.

### Confirm the problem before action

**As a customer, I want Izzy to repeat whether it understood unauthorized use or duplicate processing so that a short “yes” or “no” changes the correct decision.**

- Jev receives the last agent question/proposition, phase and customer answer.
- Positive, negative, correction and unclear answers work in every supported language.
- No card block or complaint happens before confirmation.

### Protect and file

**As a customer reporting an unauthorized purchase, I want the linked synthetic card blocked and a complaint filed with the appropriate candidate Visa code.**

- Izzy states only the last four digits after authoritative success.
- Card-present maps to 10.3 and card-absent to 10.4 after backend validation.
- The result is explicitly synthetic and receives a reference.

**As a customer reporting duplicate processing, I want a complaint filed under candidate Visa 12.6.1 without an unnecessary card block.**

### Reach a person

**As a caller, I want to request a human during any phase and have my context transferred so that I do not repeat the story.**

- Availability is explained once near the start.
- The server owns and validates the destination.
- If transfer fails, Izzy says so and preserves the summary.

## Web customer

### Continue from a signed-in session

**As a signed-in customer, I want chat to use my profile and transaction scope so that I do not authenticate again.**

### Select rather than hear candidates

**As a GUI customer, I want to see up to three likely transactions with a “not found” path so that I can identify the purchase efficiently.**

### Continue after filing

**As a customer with a created complaint, I want the main next action to open the complaints page so that I can verify status instead of starting another case.**

## Human operator and operations

### Receive a useful handoff

**As an operator, I want language, assurance, original statement, confirmed transaction, filters, rejected candidates, allegation, actions and failures so that I can continue without rework.**

### Audit the decision

**As an operations or risk reviewer, I want one trace linking conversation, AI decisions, deterministic validations, state changes and complaint so that I can reconstruct what happened.**

### Measure outcomes safely

**As a product owner, I want cost, speed, accuracy, recovery, customer effort and fairness together so that lower handling time cannot hide worse decisions.**

## Demo operator

### Seed and repair Izzy

**As a demo operator, I want database bootstrap to idempotently ensure the canonical `AGENT-IZZY` service-agent row exists so that interactions and CSAT remain linked after redeployment.**

### Observe and recover

**As an engineer, I want correlated CloudWatch, LangSmith, Twilio, OpenAI and database records so that I can diagnose a failed call without exposing another customer.**

See [Dispute experience and journey](Dispute-Experience-and-Journey) and [Functional and non-functional requirements](Functional-and-Nonfunctional-Requirements).
