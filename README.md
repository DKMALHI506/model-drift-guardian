# 🛡️ Model Drift Guardian — AI Monitoring with $ Impact Scoring

An n8n automation that monitors a prediction model's real-world accuracy, detects
statistical drift, translates that drift into an estimated dollar cost, and only
triggers automated action after human approval — with a full audit log of every
decision.

Built to demonstrate MLOps monitoring thinking, business-impact translation, and
human-in-the-loop AI design — not another "AI chatbot" tutorial project.

---

## 🎯 What it does

1. **Pulls real prediction vs. actual data** (crypto price, using a simple, honest
   baseline forecasting method — no fabricated numbers)
2. **Calculates drift** by comparing recent model error against a baseline period
3. **Translates that drift into a dollar cost** — because "12% error" means nothing to
   a business, but "$4,200/week at risk" gets attention
4. **Routes by severity** (low / medium / high) to avoid alert fatigue
5. **Alerts a human via Slack** for anything worth knowing about
6. **Requires human approval** before triggering any automated retraining action
7. **Logs every decision** for a full audit trail

---

## 🏗️ Architecture

```
Daily Trigger
      │
      ▼
Get Real Price Data (public API)
      │
      ▼
Calculate Drift & $ Cost Impact  ← the core logic
      │
      ▼
Route by Severity (low / medium / high)
      │
   ┌──┼──────────────┐
   ▼  ▼               ▼
 low  medium         high
      │                │
      ▼                ▼
  Slack Alert     Slack Alert + Approval
                       │
                       ▼
                 Trigger Retrain Job
                       │
                       ▼
                   Audit Log
```

---

## 🧠 Key concepts demonstrated

- **Model drift detection** using Mean Absolute Error (MAE) comparison between a
  recent window and a baseline window
- **Business impact translation** — converting a statistical metric into a dollar
  figure a non-technical stakeholder can act on
- **Severity-based alert routing** to reduce alert fatigue
- **Human-in-the-loop AI** — no consequential action happens without approval
- **Full audit logging** of every automated decision

---

## 🛠️ Tech stack

- **n8n** (self-hosted via Docker) — workflow orchestration
- **JavaScript** (n8n Code nodes) — drift calculation and cost modeling logic
- **Slack API** — human alerting and approval
- **Public price API** — real, live data (no fabricated numbers)

---

## 🚀 Setup

1. Run n8n locally:
   ```bash
   docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ```
2. Open `http://localhost:5678` and create your local account
3. Import `model-drift-guardian.json` (`Workflows → Import from File`)
4. Connect your own Slack credential (see `PROJECT-EXPLAINED.md` for the full walkthrough)
5. Click **Execute Workflow**

Full step-by-step setup (including Slack app creation) is in `PROJECT-EXPLAINED.md`.

---

## 📂 Files in this repo

| File | Purpose |
|---|---|
| `model-drift-guardian.json` | The n8n workflow — import this into n8n |
| `PROJECT-EXPLAINED.md` | Full explanation of the logic, design decisions, and concepts — useful if you want to understand or extend the project |
| `README.md` | This file |

---

## 🔭 Possible extensions

- Swap simple MAE comparison for a proper statistical test (Population Stability Index
  or Kolmogorov–Smirnov test)
- Connect the retrain trigger to a real training pipeline instead of a test endpoint
- Move logging into a proper database instead of a flat log
- Add a second drift dimension: input *data* drift, not just accuracy drift

---

## 📝 Notes

This project intentionally uses a simple, transparent baseline forecasting method (a
"naive forecast") rather than a full trained ML model, so that every number in the
pipeline is real and verifiable — nothing here is simulated or faked. The monitoring
and cost-translation logic is the same core skill you'd apply to any real deployed
model in production.

