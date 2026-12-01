# 🐇 SNow Bunny Study Buddy™

**Live App:** [https://snow-bunny-sb.github.io/snow-bunny-study-buddy/](https://snow-bunny-sb.github.io/snow-bunny-study-buddy/)

**SNow Bunny Study Buddy™** is a dark-mode, bring-your-own-notes flashcard and mock exam engine built for ServiceNow certification prep (CSA, CAD, CIS-ITSM, CIS-CSM, CIS-Discovery, CIS-HR, and general platform study).

---

## ✨ Key Features

* **3D Flip Flashcards (Batches of 25):** Self-test on single-choice and multi-select prompts before flipping to see the answer key, explanation, and a **"What NOT to Choose"** distractor note.
* **Auto-Flip & Review Tracking:** Incorrect attempts automatically flip the card to reinforce the concept and flag the item under **Needs Review** so you can filter and drill weak areas.
* **Custom Mock Exam Builder:** Launch timed or untimed practice exams sampled proportionally across your loaded domains, complete with question flagging, a grid/list navigator, and a domain-by-domain pass/fail scorecard.
* **One-Click Topic Lookups:** Verify concepts or missed exam items against official documentation directly from any card or review report.
* **100% Local & Private (`localStorage`):** Zero backend servers, zero accounts, and zero data collection. Your study decks and stats stay strictly in your own browser, with one-click **Save / Restore (`.json`)** backups for moving between devices or surviving cache clears.

---

## 🚀 Quick Start for Testers

1. **Open the Live App:** Visit [https://snow-bunny-sb.github.io/snow-bunny-study-buddy/](https://snow-bunny-sb.github.io/snow-bunny-study-buddy/) in your desktop or mobile browser.
2. **Try the Starter Cards or Load Your Own CSV:** Test the 3 built-in demo cards, or click **Import CSV** in the top-right corner to upload your own study deck (download the blank template inside the modal or Help menu if needed).
3. **Back Up Your Progress:** Progress saves automatically in your current browser. Before clearing browser site data or switching devices, click **💾 Save / Restore** in the top bar to download a `.json` save file.
4. **Report Bugs or Feedback:** Click **? Help → 2. Setup, Exports & Bug Reports** to copy non-sensitive browser diagnostics and open an issue in this repository.

---

## 📄 CSV Import Format

Your CSV file only needs `Question` and `Choices` (or separate `OptionA`–`OptionD` columns) to import, though including the optional columns unlocks domain filtering and rich back-of-card study notes:

```csv
Question_Number,Exam,Domain,Question,Choices,Answer,Explanation,Trap,SourceURL
1,CSA,Database Management,"Which base table is extended by Incident, Problem, and Change?","A. cmdb_ci | B. task | C. sys_user | D. incident",B,"Task [task] is the core base table extended by ITIL process tables.","Do not confuse Task [task] with Configuration Item [cmdb_ci].",[https://www.servicenow.com/docs/](https://www.servicenow.com/docs/)
