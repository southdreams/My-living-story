# My-living-story
Autobiography/journal with AI

A personal digital autobiography and journaling app by Michael
Tietsworth (SouthDreams): journal entries, AI chat, life-story
building with Gemini, Firebase auth + Firestore storage.

## Status

Rescued prototype, not a finished runnable app yet.

- `src/App.jsx` — the complete single-file React prototype
  (1,066 lines), extracted 2026-12-30 from a Gemini Canvas
  conversation summary during the AI-DROP batch 1 sort.
  Original summary kept in `docs/Life-Story-Summary.md`.
- Imports: `react`, `firebase/app`, `firebase/auth`,
  `firebase/firestore`, `lucide-react`.
- It was built to run inside Gemini Canvas, which injected the
  Firebase config and auth token. Self-hosting still needs:
  1. A React scaffold (Vite) around `src/App.jsx`
  2. Your own Firebase project config
  3. Your own Gemini API key — the key slot in the code is empty,
     and real keys must never be committed to this repo
     (use a local `.env`, which `.gitignore` already excludes)
- Known gap from the summary: journal-entry delete only simulates
  deletion (`window.confirm` + log), it does not call Firestore
  `deleteDoc` yet.
- Untested outside Canvas as of the rescue. Existence is not the
  same as working — verify before building on it.

## Where things live

- Code: this repo, project folder `C:\Users\hello\My-living-story`
  on Michael's laptop (WSL2: `/mnt/c/Users/hello/My-living-story`)
- Notes/summary: SouthDreams vault `06_AI/AI-DROP/Batch-1/`
- Personal story/journal data: never in this repo.
