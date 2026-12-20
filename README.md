# TrueFit — Honest Resume Aligner & Polisher

A single-page, browser-only web app that aligns your resume with a target job description while maintaining a strict **Zero-Invention Guarantee**—never fabricating skills, tools, metrics, or experiences not already in your resume.

## Features
- Upload PDF, Word (`.docx`), TXT, or Markdown resumes (or paste text directly).
- Paste a job description link or description text.
- **Offline Rules Mode:** Instant, fully local spelling/syntax fixes, action-verb polish, repetitive-verb variation, JD reordering, canonical skill deduplication, and experience-based model inference.
- **AI Rewrite Mode (Gemini Free Tier):** Optional bring-your-own-key mode using your own free Gemini API key from Google AI Studio (`gemini-3.8-flash`, `gemini-3.5-flash-lite`, or `gemini-3.6-flash`).
- **Transparent Review:** Full itemized **Changes Log**, **JD Alignment** report, click-to-add excluded skills, and inline editing directly on the resume preview.
- **Exports:** Save / Print PDF, Word (`.doc`), plain text (`.txt`), and Copy to Clipboard.

## Deploy to GitHub Pages (No Terminal Needed)
1. Sign in to GitHub and click **New repository**.
2. Name it (e.g., `truefit-resume`), choose **Public**, and click **Create repository**.
3. Click **Add file → Upload files**.
4. Drag `index.html`, `.nojekyll`, and `README.md` from this folder into the upload box and click **Commit changes**.
5. Open your repository's **Settings → Pages**.
6. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.
7. Wait ~1 minute and open your live URL: `https://<your-username>.github.io/<repo-name>/`.

## Deploy with Git CLI (Optional)
```bash
git init
git add index.html .nojekyll README.md
git commit -m "Initial deploy of TrueFit"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```
Then enable **Settings → Pages** as in steps 5–7 above.

## Privacy & API Key Note
- All resume parsing, rule-based alignment, editing, and exporting happen locally inside each visitor's browser.
- If a user turns on **AI Rewrite**, their own Gemini API key is sent directly from their browser to Google's Gemini API (`generativelanguage.googleapis.com`). Never hardcode a personal API key into `index.html` in a public repository.
