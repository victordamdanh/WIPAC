# WIPAC

**Write your idea once. Get the slides, the speech, the handout and the report.**

*A product case study by Victor Dam.*

WIPAC started as a tool for everyday file work: PDFs, images and slide decks. It is now built around ideas. You write an idea once, and WIPAC turns it into the files each purpose needs, whether the idea is for work, school or entertainment. Today that means a themed slide deck with speaker notes, a timed speech, a handout PDF and a Word report.

**My role:** Independent project lead (2026). I defined the requirements and acceptance criteria, built the app with AI coding assistants across Next.js, FastAPI and Supabase, and reviewed every change before accepting it.

*This repository is a case study. The source code and product plan are private.*

## Try the live demo

**[Open the DocFlow demo](https://wipac-demo.vercel.app)**

DocFlow is a public demo of WIPAC's Idea Kit. Pick one of three sample notes, let the AI draft an outline, then name it and get the slides, the speech, the handout and the report. Sign up with an email to keep your ideas.

- **Sample notes only:** the AI drafts from prepared notes, so nothing you type is sent to the AI model. The precision guard still runs and shows what it removed.
- **Limits:** 3 new ideas per account per week, and a daily cap on AI drafts. The demo runs on free hosting, so the first visit after a quiet period can take up to a minute to wake up. Demo data can be cleared at any time, so please don't enter private information.
- **Not in the demo:** the file tools (PDF, images, deck restyle) and slide preview pictures. Slides download as PowerPoint files.

## The problem

Sharing an idea usually means writing the same content again for every format and audience: a pitch at work, a report for a class, a talk for a club or an event. Each version needs its own slides, script, handout or written report. The copies drift apart, and every change has to be repeated by hand. The file tools in between, such as converters, PDF editors and compressors, add more steps and more chances to share the wrong version.

## What WIPAC does today

| Layer | What is built |
| --- | --- |
| **Idea Kit** (core) | Saved ideas with version history and protection against two browser tabs overwriting each other. One idea produces four outputs: themed slides with speaker notes, a timed speech with printable speech cards, a handout PDF and a Word report. Outputs are stored with the idea, and users can edit the report and the slides. |
| **File tools** (base layer) | PDF form filling, secure redaction, e-signatures, compression, and images to PDF and back. An image library that removes hidden data such as GPS location. Restyling of uploaded slide decks with WIPAC themes and rendered previews. |
| **Home flow** | One upload box. WIPAC offers only the actions that fit the file, suggests next steps, and checks a PDF for email addresses and phone numbers before you share it. |

```mermaid
flowchart TD
    A["Write or paste an idea"] --> B["Optional: Draft with AI"]
    B --> C["Precision guard removes invented details"]
    A --> D["Save the idea"]
    C --> D
    D --> E["Generate slides, speech, handout and report"]
    E --> F["Review and edit"]
    F --> G["Download or share"]
```

## Draft with AI

You paste rough notes, and an AI model turns them into a WIPAC outline. The current demo uses Gemini as a stand-in model; the drafting feature does not depend on one provider. One outline feeds four outputs, so a single made-up fact would spread to all of them. To prevent that, I designed a **precision guard**: after the model drafts the outline, WIPAC removes any numbers, names, quotes, links or citations that are not in your notes, and it tells you what it removed. Nothing is saved until you name the outline and click Save. An evaluation log records counts and timings, never the notes themselves, so the feature can be measured without storing what users write.

**Status:** live in the public demo with Gemini as the demo model, drafting from sample notes.

## Design decisions

1. **One source of truth.** Every output is generated from the saved idea, so the slides, speech, handout and report start from the same content.
2. **AI may reword, not invent.** The precision guard keeps only facts that appear in the user's own notes, and it shows what was removed.
3. **Nothing changes without review.** AI drafts are not saved until the user names and saves them. In the file tools, a rendered preview and an explicit confirmation come before every download.
4. **Protect what users share.** WIPAC removes hidden image data, uses secure redaction for PDFs, and flags contact details before a file is shared.

## How I checked AI-written code

- **Acceptance criteria first:** I wrote what each feature must do before asking an assistant to build it, then reviewed each change against those criteria.
- **Automated checks:** Tests cover version conflicts, output generation, the precision guard and file handling. For example, untouched Word files are compared byte for byte.
- **Document renders:** Synthetic files went through real document writers and renderers. I checked the rendered pages and reopened exported files to check layout and content.
- **Live review:** I kept results from tests with mocked services separate from live browser checks, and I only treat a feature as done after a live check.

## Example: verifying a precise edit

This demo comes from the file tools layer. I uploaded a synthetic Word report and changed the Saturday opening time from 9:00 a.m. to 10:00 a.m. After confirming the preview, I downloaded and reopened the DOCX. Only the selected sentence changed, and all 17 unrelated parts of the Word file were byte-identical.

| Requirement | Acceptance criterion |
| --- | --- |
| Keep the original | Downloading a DOCX with no requested edit yields the exact uploaded bytes. |
| Edit only what the user selects | A one-paragraph text edit changes that paragraph. Other text and unrelated parts of the Word file stay intact. |
| Confirm the current result | Changing the file or edit after review clears confirmation. The updated version must be reviewed before download. |

**1. Edit one paragraph.**

![WIPAC Custom mode showing the selected paragraph and the replacement text](https://github.com/user-attachments/assets/87b70881-f601-4c0b-810a-887240968530)

**2. Compare the original and edited text.**

![WIPAC comparing the original 9:00 a.m. sentence with the edited 10:00 a.m. sentence](https://github.com/user-attachments/assets/6c2764e2-3b21-4784-ac84-e0383208b47e)

**3. Confirm the preview and unlock the download.**

![WIPAC showing Preview confirmed and an enabled Download DOCX button](https://github.com/user-attachments/assets/f6cb9092-49df-44c2-bcae-ebae5b4357c7)

## What's next

Measure Draft with AI on real use, keep every output in sync when the idea changes, and add support for sources and citations.
