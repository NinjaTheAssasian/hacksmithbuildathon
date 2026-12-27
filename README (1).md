# TeachBack AI

**Learn by explaining. Prove you understand it.**

TeachBack AI is a browser-based learning assistant built around one idea: reading an explanation is not the same as understanding it. A learner studies a focused concept, explains it in their own words, receives feedback about what they understood and where their reasoning breaks down, then answers a targeted follow-up question.

> **Project status:** Hackathon MVP. The application is a self-contained single-page web app built with HTML, CSS, and vanilla JavaScript.

## What makes it different

Most learning tools focus on delivering content. TeachBack AI focuses on checking whether the learner can reconstruct and explain the idea independently. Its core loop is:

1. **Learn:** generate or open a focused lesson.
2. **Explain:** teach the concept back in the learner's own words.
3. **Diagnose:** identify demonstrated understanding, knowledge gaps, and misconceptions.
4. **Improve:** answer a targeted follow-up and review the updated feedback.

The goal is to make understanding visible, not to reward memorisation or polished writing.

## Features

### Learning experience

- Guided four-step learning journey: Learn, Explain, Diagnose, Improve.
- Topic setup with education level, difficulty, and explanation-style choices.
- Quick-start topic suggestions for Machine Learning, Recursion, Eigenvalues, and Newton's Third Law.
- Structured lessons containing an introduction, detailed explanation, key principles, real-world examples, common misconceptions, and key takeaways.
- Teach-back response field with live word count and a self-reported confidence selector.

### Assessment and feedback

- Gemini-powered evaluation of conceptual accuracy, completeness, reasoning, relationships between ideas, missing foundations, and incorrect assumptions.
- Evidence-led strengths that quote or reference the learner's explanation.
- Separate sections for knowledge gaps and misconceptions.
- A corrective mini-lesson, practical next steps, and a targeted follow-up question.
- Follow-up assessment that compares the learner's newer explanation with the earlier diagnosis.
- Before/after mastery movement across assessment attempts.
- Mastery is presented as an **approximate AI-generated estimate**, not a validated test score or formal grade.

### Interactive offline demo

The Newton's Third Law demo now runs end-to-end without a Gemini API key or an internet connection:

- Loads a prepared example lesson immediately.
- Pre-fills a deliberately flawed sample explanation to demonstrate misconception detection.
- Uses a small, transparent keyword-based demonstration rubric for sample feedback.
- Offers a follow-up question and a second sample evaluation to demonstrate the improvement loop.
- Labels all offline feedback as **sample rubric-based feedback**, not a live Gemini assessment.

The offline demo is for demonstrating the product flow. Its keyword rubric is intentionally simple and must not be represented as equivalent to semantic AI evaluation.

### Dashboard and history

- Dashboard summary of unique topics, average estimated mastery, topics above the app's mastery threshold, and topics needing another pass.
- Progress chart for recent learning sessions.
- Recent-session shortcuts and a searchable-by-browsing learning history list.
- Reopen saved sessions in the same browser.
- Local session persistence using browser `localStorage`.

### Settings and privacy

- Gemini API connection test.
- Discovery of available Gemini models that support `generateContent`.
- Manual model-ID fallback.
- API key remains in JavaScript memory and is not written to browser storage.
- Responsive navigation and layouts for smaller screens.

## Tech stack

| Layer | Implementation |
|---|---|
| UI | HTML5, CSS3, vanilla JavaScript |
| AI integration | Google Gemini REST API (`v1beta`) |
| Generation endpoint | `models/{model}:generateContent` |
| Structured output | Gemini JSON response schemas |
| Local persistence | Browser `localStorage` |
| Build tooling | None required |

## Project structure

```text
.
├── index.html    # Complete application: markup, styles, and JavaScript
└── README.md
```

The supplied application file may be named `index(1).html` after downloading. Rename it to `index.html` for the commands below, or keep the original name and open that filename in your browser.

## Run locally

### Requirements

- A current browser such as Chrome, Edge, Firefox, or Safari.
- Python 3 or another static-file server.
- A Gemini API key and internet access for live AI generation. **The offline demo does not need either.**

### Start the app

1. Place `index.html` and `README.md` in the same project folder.
2. Open a terminal in that folder.
3. Start a local static server.

**Windows PowerShell:**

```powershell
py -m http.server 8000
```

**macOS / Linux:**

```bash
python3 -m http.server 8000
```

4. Visit [http://localhost:8000](http://localhost:8000).
5. Open `index.html` if the server displays a directory listing.

A local server is recommended instead of opening the file directly with a `file://` URL, particularly for the Gemini network requests.

## Configure Gemini for live sessions

1. Create an API key in [Google AI Studio](https://aistudio.google.com/apikey).
2. Open **API settings** in TeachBack AI.
3. Paste the key and choose **Connect & test API**.
4. The app attempts to discover models that support `generateContent` and selects a preferred available model.
5. Choose a different discovered model or enter a compatible model ID manually when needed.
6. Return to **Learning studio**, enter a topic, and generate a lesson.

A successful Gemini connection is required for live lesson generation, live diagnosis, and live follow-up evaluation. The Newton's Third Law offline demo remains available without connecting Gemini.

## Hackathon demo walkthrough

For the most reliable presentation, start with the offline demo so the complete user journey is not dependent on network access or API quota:

1. Open **Overview** and select **Explore interactive demo**.
2. Review the prepared Newton's Third Law lesson and the four-step progress indicator.
3. Select **Start teaching me**. The response field contains a deliberately flawed example.
4. Submit it to reveal the sample diagnosis, including the misconception about action-reaction forces cancelling on one object.
5. Select **Answer follow-up** and explain that the swimmer pushes water backward while the water pushes the swimmer forward, with the two forces acting on different objects.
6. Submit the revised explanation and show the updated sample feedback and before/after mastery movement.
7. Visit the dashboard and learning history to show the saved session.

For a live-AI demonstration, connect Gemini first and create a separate topic session. Rehearse with the same device, browser, and network expected at the event. Keep the offline demo as the fallback.

## Privacy and security notes

- **API key handling:** The key is held in JavaScript memory and is not written to `localStorage` or `sessionStorage`. It is cleared when the page is refreshed or the user disconnects.
- **Frontend API limitation:** Gemini is called directly from the browser. A key used in this prototype can be inspected by someone with access to the browser session or its network tools. Do not embed a shared or privileged key in a publicly deployed frontend.
- **Learning history:** Lessons, learner explanations, and assessment results are saved in the current browser's `localStorage`. They are not synced to an account or cloud database. Clearing browser site data may remove them.
- **Network use:** Live lesson generation and assessment send the topic, relevant lesson context, and learner response to Gemini for processing.
- **Demo feedback:** The offline demo runs locally with prepared content and a basic keyword rubric. It does not call Gemini and should not be described as live AI feedback.

Before public deployment, move Gemini requests to a backend or serverless function, store the key in server-side secrets, add rate limiting, and publish a clear data-retention policy.

## Current limitations

- No login, account system, cloud sync, or cross-device history.
- No backend or server-side API-key protection.
- Live AI features depend on Gemini availability, quota, network access, and model compatibility.
- Offline demo assessment is a scripted keyword rubric, not a semantic evaluator.
- Mastery scores are estimates and should not be treated as validated measurements.
- The app has not yet been through a full cross-browser or production accessibility audit.

## Suggested next steps

1. Add a secure backend proxy for Gemini calls and server-side secret management.
2. Add automated browser tests for lesson generation, assessment, follow-up, and history persistence.
3. Add a richer evidence comparison showing exactly which parts of the learner's explanation changed between attempts.
4. Add export of a learning report to Markdown or PDF.
5. Add opt-in account sync and an explicit data-retention/deletion flow.
6. Add spaced-repetition practice based on previously identified knowledge gaps.

---

Built as a hackathon MVP to make conceptual understanding more visible through explanation, evidence, and reflection.
