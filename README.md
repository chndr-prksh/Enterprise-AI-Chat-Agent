# Enterprise AI Chat: chat with your team's documents using Google Gemini

**Enterprise AI Chat** (the app calls itself *Shape AI Chat*) is a React + TypeScript knowledge-base chatbot: upload your team's documents, then ask questions and get answers grounded in those files, with optional Google Search grounding and a thumbs-up feedback loop that teaches the assistant your team's preferred answers.

There is no hosted demo at the moment (the earlier Cloud Run deployment is offline). Running it locally takes about a minute: see [Quick start](#quick-start). You only need a Gemini API key.

## Contents

- [What it does](#what-it-does)
- [Key features](#key-features)
- [Quick start](#quick-start)
- [How to use it](#how-to-use-it)
- [How it works](#how-it-works)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Limitations](#limitations)
- [License](#license)

## What it does

Static documents such as brand guidelines, product docs and persona maps are hard to search when you need an answer fast. Enterprise AI Chat turns them into a conversational knowledge base: you create a knowledge base, upload files to it, and chat with it. Each answer uses the documents in that knowledge base as its main source of truth, so responses reflect your team's own material rather than generic web knowledge.

## Key features

- **Document chat (long-context grounding):** every file in the active knowledge base is sent to Gemini alongside your question, so answers are based on your documents. Supported uploads: `.txt`, `.md`, `.csv`, `.pdf`, `.html`, `.jpg`, `.png` (up to 50 MB per file).
- **Multiple knowledge bases:** create and delete separate knowledge bases (for example one per product or team), each with its own file list.
- **Multi-user sign-in with private chats:** users register with a username; each user's chat history is kept separately, while knowledge bases are shared.
- **Shared learning loop:** a thumbs-up on an answer saves that question and the start of the answer as a "Shared Insight". Up to 10 saved insights are added to the assistant's instructions for every user, so it picks up team terminology and corrections over time.
- **Fast or Reasoning mode:** switch between Gemini 2.5 Flash (Fast) and Gemini 3 Pro preview (Reasoning) per message.
- **Web search toggle:** turn on Google Search grounding when your documents don't cover the question; web sources appear as citations under the answer.
- **Chat attachments:** attach images or files to a single message for one-off analysis without adding them to the knowledge base.
- **Formatted answers:** responses render as Markdown (GitHub Flavored Markdown, including tables) in a dark UI built with Tailwind CSS and Lucide icons.

## Quick start

Requirements: [Node.js](https://nodejs.org/) and a [Google Gemini API key](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/chndr-prksh/Enterprise-AI-Chat-Agent.git
cd Enterprise-AI-Chat-Agent
npm install
npm run dev
```

Open http://localhost:3000, create a username, and paste your Gemini API key when asked. The key is stored in your browser (IndexedDB) and the browser calls the Gemini API directly. No `.env` file is needed: `vite.config.ts` reads `GEMINI_API_KEY` if one exists, but the app itself only uses the key you enter in the UI.

Other scripts:

| Command | What it does |
| :--- | :--- |
| `npm run dev` | Start the Vite dev server on port 3000 |
| `npm run build` | Build a production bundle into `dist/` |
| `npm run preview` | Serve the production build locally |

## How to use it

1. **Sign in:** choose *Create Account* with a username, or *Sign In* with an existing one.
2. **Add your API key:** enter your Gemini key in the dialog (you can change it later under *API Key Settings*).
3. **Create a knowledge base** from the sidebar and give it a name.
4. **Upload documents** in the knowledge base manager (several files at once is fine).
5. **Chat:** ask questions, pick Fast or Reasoning, and toggle Web search if needed.
6. **Give feedback:** thumbs-up good answers so they become Shared Insights for everyone.

## How it works

- **Storage:** all data lives in the browser's IndexedDB (`ShapeAIChatDB_MultiUser`): users, knowledge bases and their files (Base64), per-user chat history, shared insights and the API key. There is no server-side database.
- **Answering:** [`services/gemini.ts`](services/gemini.ts) builds one request containing the knowledge-base files, any message attachments, your question and the chat history. A system instruction tells the model to treat the documents as the shared source of truth, apply the Shared Insights, and format answers with headings, lists and summary tables.
- **Citations:** when web search is on, Google Search grounding results are shown as sources under the answer.
- **Backend stub:** [`backend/server.ts`](backend/server.ts) is an optional Express proxy (`/chat`, `/upload-file`, `/list-databases`, port 3001) for teams that prefer not to call Gemini from the browser. The app does not use it by default; you would need to point `services/gemini.ts` at it, and the upload and list endpoints are placeholders.

## Tech stack

- **Frontend:** React 19, TypeScript, Vite
- **AI:** Google Gemini via `@google/genai` (Gemini 2.5 Flash and Gemini 3 Pro preview), with Google Search grounding
- **Persistence:** IndexedDB (client-side)
- **Styling:** Tailwind CSS, Inter font, Lucide icons
- **Rendering:** React-Markdown with `remark-gfm`
- **Optional backend:** Node.js, Express, Multer

## Project structure

```text
App.tsx                  App state, sign-in flow, message sending, feedback
components/
  ApiKeyInput.tsx        Gemini API key dialog
  ChatArea.tsx           Chat UI, model picker, web search toggle, attachments
  DatabaseManager.tsx    Knowledge base file upload and management
  Login.tsx              Username sign-in and registration
  Sidebar.tsx            Knowledge base list and navigation
services/gemini.ts       Gemini request, system instruction, citations
utils/storage.ts         IndexedDB storage for users, bases, chats, insights
backend/server.ts        Optional Express proxy (not used by default)
types.ts                 Shared TypeScript types
```

## Limitations

- **Single-browser data:** "multi-user" means multiple usernames on the same browser. Accounts have no passwords, and nothing syncs between devices or teammates unless you add a backend.
- **No vector search:** documents are sent in full with each question rather than chunked and retrieved, so very large knowledge bases are bounded by the model's context window and cost more per request.
- **API key in the browser:** fine for personal use and demos; use the backend proxy pattern for a shared deployment.

## License

This repository does not include a license file yet, so default copyright applies. Open an issue if you would like to reuse the code.
