# Crypto Price Drift Monitor — Full Explanation

Use this document to understand and explain the project. Read it once fully, then
use the "Likely Questions" section at the end to prep for anyone asking you about it.

---

## 1. The one-sentence pitch

"I built a monitoring system that watches whether a simple price-prediction model is
getting worse over time, calculates what that error would actually cost someone trading
on it, and only takes automated action after a human approves — with everything logged."

That's it. If someone asks "what does your project do," that sentence is your answer.
Everything else in this document is backup detail for follow-up questions.

---

## 2. The problem this solves (why anyone would build this)

In real companies, AI/ML models don't stay accurate forever. The world changes, so a
model trained on old patterns slowly gets worse — this is called **model drift**. The
dangerous part isn't that models drift (that's expected) — it's that **nobody notices
until something expensive goes wrong.**

Most portfolio projects show "I can call an AI model." This project shows something
more senior: "I can watch a model in production, notice when it's failing, and connect
that failure to a real cost — which is what actually gets a business to act on it."

---

## 3. The concrete example we used: Bitcoin price

We needed a "prediction vs. reality" pair that's genuinely real, not invented. We used:

- **The prediction:** a simple, honest forecasting method called a **naive forecast** —
  it just guesses "tomorrow's price will be the same as today's price." This is a real
  technique forecasters actually use as a *baseline* — the simplest possible model you
  try to beat with something smarter. Using it is honest, not naive in the "silly" sense.
- **The actual:** the real Bitcoin price the next day, pulled from a free public API
  (CoinGecko) — no fake numbers anywhere.
- **The cost:** if someone had, say, 1 Bitcoin and made a decision assuming yesterday's
  price would hold, the dollar difference between the prediction and reality IS the real
  cost of being wrong. No invented assumption needed — that's what makes this version
  "real" instead of simulated.

---

## 4. The full flow, step by step

```
1. Daily Trigger        → runs the workflow automatically once a day
2. Get Real Price       → calls CoinGecko's free API, gets today's actual BTC price
3. Compare to Yesterday → yesterday's stored price = "prediction," today's = "actual"
4. Calculate Drift+Cost → measures how wrong the prediction was, turns it into a $ figure
5. Route by Severity    → decides: low / medium / high, based on how bad it is
6. Alert (if needed)    → sends a Slack message if medium or high
7. Simulated Action     → if high, sends a request to a test endpoint pretending to be
                           "trigger model retraining" (in a real company this would call
                           the actual retraining pipeline)
8. Log the outcome      → every run's result gets recorded, so there's a full history
```

---

## 5. Concepts explained simply (for when someone asks "what does X mean")

**Drift**
The idea that a model's accuracy changes over time, usually getting worse, because the
real world it's predicting no longer matches the patterns it learned from.

**MAE (Mean Absolute Error)**
A standard way to measure "how wrong, on average." You take every prediction, measure
how far off it was from reality (ignoring whether it was too high or too low), and
average those differences. Lower MAE = more accurate model.

**Baseline period vs. recent period**
We don't just look at "is the model wrong right now" — we compare **recent** average
error against a slightly **older** average error. If recent error is meaningfully worse
than old error, that's drift. Comparing against your own past is more meaningful than
comparing against an arbitrary fixed number.

**Severity thresholds (low / medium / high)**
Simple business logic: small changes aren't worth bothering anyone about. Medium changes
deserve a heads-up. Big changes, especially ones costing real money, deserve an alert
and a proposed automated action.

**Human-in-the-loop**
A core AI-safety idea: don't let an automated system take a costly or risky action by
itself. A human should approve consequential decisions. In this project, that's modeled
by requiring approval before "retraining" happens (in the fullest version of this
project; the current simplified version sends the retrain request as a demonstration of
what *would* happen after approval).

**Audit trail / logging**
Every decision the system makes gets written down somewhere — so later, anyone can ask
"why did the system do that on March 3rd?" and get a real answer instead of a shrug.
This matters a lot once real money or real decisions are involved.

**Webhook / HTTP Request node**
A "webhook" is just a URL that, when something sends it a message, triggers an action.
An HTTP Request node in n8n is how we send that message — it's the same basic mechanism
real systems use to talk to each other over the internet (e.g., your bank notifying a
budgeting app when you spend money).

**n8n**
A visual tool for building automated workflows — each step is a box ("node"), and boxes
are connected to show what runs after what. It's used instead of hand-writing all the
glue code yourself.

---

## 6. Design decisions — the "why" behind choices (interviewers love this)

**Why Bitcoin instead of a "real" trained ML model?**
Building, training, and deploying an actual ML model is a much larger project on its
own. Using a live, real data feed with an honest baseline forecasting method lets the
project be fully truthful (nothing faked) while staying achievable in a reasonable
timeframe. This is a legitimate, common approach — plenty of real "MLOps" tooling demos
are built the same way.

**Why a naive forecast instead of something fancier?**
Two reasons: (1) it's completely transparent — anyone can verify the logic in one
sentence, no hidden complexity, and (2) real forecasting teams always compare a fancy
model against a naive baseline anyway, so using one is standard practice, not a shortcut.

**Why translate error into a dollar amount instead of just reporting % accuracy?**
Because a manager or stakeholder doesn't act on "12% error." They act on "$4,200 at
risk this week." Translating technical metrics into business impact is a skill that
separates junior technical work from senior technical work — this project is built to
demonstrate exactly that translation step.

**Why route by severity instead of always alerting?**
Constant alerts train people to ignore alerts ("alert fatigue"). Real monitoring systems
are designed to only interrupt a human when it matters, which is why there are three
tiers instead of one blanket notification.

**Why require approval before taking action?**
Because acting automatically on a costly decision (like retraining a model, which costs
compute time and money) without a human checking the reasoning first is risky. This
mirrors how real production ML systems are supposed to be governed.

---

## 7. Likely questions people might ask you — and how to answer them

**"Is this using a real trained AI model?"**
"No — deploying and training a real model is a separate, larger project. This one
monitors *accuracy over time* using a real, live data feed and an honest baseline
forecasting method, which is the same core skill (detecting drift and quantifying its
cost) that you'd apply to monitoring any real deployed model."

**"Why n8n instead of writing this in Python?"**
"n8n let me focus on the logic and business reasoning quickly, and it's a genuinely
used tool in real automation/ops teams. The core logic — drift detection and cost
calculation — is written in actual JavaScript inside the workflow, so it's not just
drag-and-drop, there's real code driving the decisions."

**"What would you change to make this production-ready?"**
"I'd swap the free weather/crypto API for a real internal model's logged predictions,
add a proper statistical drift test like Population Stability Index instead of simple
MAE comparison, connect the retrain trigger to an actual training pipeline instead of a
test endpoint, and move logging into a real database instead of a spreadsheet."

**"How do you decide the severity thresholds?"**
"Right now they're reasonable starting assumptions (e.g. >15% drift and >$500 impact =
high). In a real setting, you'd tune these with the actual team who owns the model,
based on what dollar amount genuinely warrants interrupting someone."

**"What was the hardest part?"**
Answer honestly, in your own words — e.g., "getting the Slack integration authenticated
correctly" is a completely normal and honest answer. Interviewers respect honesty about
real friction more than a suspiciously smooth story.

---

## 8. One more thing — say this part in your own words

Everything above is accurate, but don't recite it word-for-word out loud — that reads as
rehearsed. Read it, understand it, then explain it like you're telling someone what
you built and why, in your own natural phrasing. If you get a question this document
doesn't cover, it's completely fine to say "that's a good question, let me think about
that" — that's normal and better than guessing.
