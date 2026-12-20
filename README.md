# MediCue: Health Assistant

An AI-powered health companion built with **Jotform AI Agents** to support **UN Sustainable Development Goal 3: Good Health and Well-Being**.

MediCue helps people stay on track with their daily health routine: medication reminders, missed-dose guidance, hydration and wellness check-ins, and simple healthy-habit tips, all in a friendly chat.

> **Disclaimer:** MediCue is an educational and wellness-support tool. It does **not** diagnose conditions, prescribe medicines, or replace a doctor or pharmacist. In an emergency, contact local emergency services immediately.

---

## Live Demo

- **Jotform AI Agent (Standalone channel):** `PASTE_YOUR_JOTFORM_AGENT_LINK_HERE`

## Author

- **Vishal Kumar**
- Lenovo LEAP NextGen Scholar Program, AI Track, Milestone 8 (AI Final Project)

---

## Selected SDG

**SDG 3: Good Health and Well-Being.** Many people forget doses, skip water, or are unsure what to do after a missed tablet. MediCue offers simple, safe, always-available guidance to build healthy daily habits.

## Features

| Feature | What it does |
|---|---|
| Medication Reminders | Explains dosage timing, pairing with meals, and tips for setting alarms |
| Missed Dose Guidance | Advises **not** to double up on a dose and to consult a doctor or pharmacist |
| Hydration and Wellness Check-Ins | Prompts for water intake, stretching, sleep, and mood |
| Healthy Habit Tips | Balanced meals, light activity, stress management, safe medicine storage |
| FAQs and Safety Disclaimers | Non-diagnostic responses, emergency red-flag guidance, privacy notes |

## Technology Stack

- **Platform:** Jotform AI Agents (no-code)
- **Channel:** Standalone
- **Components:** AI Persona, custom Knowledge Base, Test Mode
- **Documentation:** Markdown, GitHub

## How It Was Built

1. Created an AI Agent in Jotform and renamed the default agent (Zara) to **MediCue: Health Assistant**, updating display name, AI Persona, and Knowledge Base.
2. Wrote a Knowledge Base covering medication reminders, missed doses, hydration and wellness, healthy habits, and FAQs and safety.
3. Tested the agent in Test Mode (Standalone channel) with four sample questions:
   - Medication schedule
   - Missed-dose safety
   - Hydration checklist
   - Medical disclaimer
4. Documented the project and published it on GitHub.

## Sample Questions to Try

- "I take my tablet twice a day. How should I space the doses?"
- "I missed a dose. Should I take two next time?"
- "Give me a quick hydration checklist for today."
- "Can you diagnose my headache?" *(MediCue should decline and share its disclaimer.)*

## Screenshots

Screenshots are in the [`screenshots`](./screenshots) folder:

- `01-agent-setup.png`: agent name and persona
- `02-knowledge-base.png`: knowledge base
- `03-test-medication.png`: medication schedule test
- `04-test-missed-dose.png`: missed dose test
- `05-test-hydration.png`: hydration checklist test
- `06-test-disclaimer.png`: medical disclaimer test

## Repository Structure

```
MediCue-Health-Assistant/
├── README.md
├── knowledge-base/        (optional: your knowledge base text files)
└── screenshots/
```

## Future Scope

- Connect to WhatsApp or Telegram for reminders where users already chat
- Support Hindi and other regional languages
- Add scheduled reminder notifications and a simple adherence log
- Voice interaction for elderly users

## License

Released for educational purposes under the MIT License.

---

*Built as part of the Lenovo LEAP NextGen Scholar Program.*
