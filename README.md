# Briefo by BriefReady

**Vague request in. Clear brief out.**

Briefo turns a vague client request into an editable brief that shows what is Confirmed, Unclear or Missing, with questions to ask the client.

- **Live site:** https://atharva3116.github.io/Briefready/
- **Team:** soloyolo
- **Developer:** Atharva Gaikwad (leader, sole member)

## The problem
Freelancers and small teams get requests like “Build a modern website quickly”. Pages, features, content and deadline are left open, and guessing leads to rework.

## How to use
1. Paste a client request, or load a sample.
2. Click **Analyse request**.
3. Review each label and its source quote, and correct anything wrong.
4. Edit the brief and checklist.
5. Copy the questions and send them to the client.

## Features
- Confirmed, Unclear and Missing labels across 8 brief fields
- Source quotes highlighted in the original request
- Two Readings: choices for selected vague English and Hinglish words
- Start gate with ranked open decisions and basic conflict checks
- Editable review cards, brief and deliverables checklist
- Client questions in list, email and WhatsApp formats
- Copy, text download, print, saved drafts, JSON export and import
- Light and dark mode, mobile layout

## How it works
The request is split into clauses with their character positions. Patterns sort each clause into fields, and negative, uncertain or vague wording is marked Unclear. Core fields with no match are marked Missing. Analysis is rule-based and uses no AI.

## Tech stack
HTML, CSS, vanilla JavaScript, Canvas, localStorage, Google Fonts and GitHub Pages. No framework or backend.

## Run locally
Download the repository and open `index.html` in a browser.

## Known limits
- Unusual phrasing can be missed or mislabelled.
- A sentence matching none of the 8 fields gets no review card.
- Choosing a Two Readings option marks the point Confirmed, so choose only after the client answers.
- Hinglish covers a limited word list; Devanagari Hindi is not supported.
- Conflict checks cover only a few common cases.
- Saved briefs stay in one browser.

## Planned for Round 3
1. **Scope change check:** compare a follow-up message with the brief.
2. **Client answer link:** the client answers and returns a response code, with no backend.
3. **Hindi support:** requirements and questions in Devanagari.

## AI disclosure
Claude helped with ideas, research, early code and the PDFs. Google AI Studio generated and revised the current website code and design.
