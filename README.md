# WIPAC

**Write your idea once. Get the slides, the speech, the handout and the report.**

*A product case study by Victor Dam.*

WIPAC started as a tool for everyday file work: PDFs, images and slide decks. It is now built around ideas. You say or write an idea once, an AI asks a few questions to fill the gaps, and WIPAC turns it into the files each purpose needs, whether the idea is for work, school or entertainment. Today that means a themed slide deck with speaker notes, a timed speech, a handout PDF and a Word report.

**My role:** Independent project lead (2026). I defined the requirements and acceptance criteria, built the app with AI coding assistants across Next.js, FastAPI and Supabase, and reviewed every change before accepting it.

*This repository is a case study. The source code and product plan are private.*

## Try the live demo

**[Open the DocFlow demo](https://wipac-demo.vercel.app)**

DocFlow is a public demo of WIPAC's Idea Kit. Sign up with an email, take the short welcome tour, then:

1. **Say or type your idea.** Press *Speak your idea* and talk (Chrome, Edge or Safari). When you pause, the AI may ask about anything unclear, out loud, and you just answer. Say "delete that" to take something back, and "that's all" when you're done.
2. **Answer a few questions.** What it's for (a document, a presentation, a video script or a summary), who it's for, what to cover and how to end. Tap a suggested answer or say your own.
3. **Get the full outline.** Introduction, body and conclusion, a title, and a slide design picked for the content. Ask for a chart and say the numbers, and you get a real chart.
4. **Ask for changes.** Say or type "add a section about the risks", and the AI rewrites the outline. Undo is one click.
5. **Save.** The file for your purpose downloads on its own: a PowerPoint for a presentation, a Word report for a document, speech cards for a video script, or a handout for a summary. All four outputs stay available.

- **Your notes go to the AI model.** Typed or spoken notes are sent to the demo's AI model (Gemini), so please don't enter private information. Three sample ideas are there as quick starts.
- **Limits:** 20 new ideas per account per week, and a daily cap on AI drafts. The demo runs on free hosting, so the first visit after a quiet period can take up to a minute to wake up. Demo data can be cleared at any time.
- **Not in the demo:** the file tools (PDF, images, deck restyle), slide preview pictures and images in drafts. Slides download as PowerPoint files.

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
    A["Say or write an idea"] --> B["AI asks about unclear parts"]
    B --> C["AI questions: purpose, audience, focus, ending"]
    C --> D["Full outline: intro, body, conclusion"]
    D --> E["Precision guard removes invented details"]
    E --> F["Ask for changes, review and edit"]
    A --> G["Or write the outline yourself"]
    F --> H["Save the idea"]
    G --> H
    H --> I["Slides, speech, handout and report"]
    I --> J["Download or share"]
```

## Draft with AI

You say or paste rough notes, and an AI model turns them into a WIPAC outline through a short conversation. While you speak, it asks about anything it didn't catch. Then it asks what the work is for, who it's for, what to cover and how to end, with suggested answers. The outline it writes always has an introduction, a body and a conclusion. It also gets a title and a slide design suited to the content, plus real charts when you give the numbers. You can ask for changes by voice or text, and saving downloads the right file for the purpose.

One outline feeds four outputs, so a single made-up fact would spread to all of them. To prevent that, I designed a **precision guard**: after every draft or change, WIPAC removes any numbers, names, quotes, links or citations that are not in your notes or answers, and it tells you what it removed. A chart is kept only if every value came from you.

The demo uses Gemini as a stand-in model (Flash-Lite, with backups if it is busy); the drafting feature does not depend on one provider. Switching from Gemini Flash to Flash-Lite with minimal "thinking" cut a draft from about 10 seconds to 1–2.5 seconds on the live server. An evaluation log records counts and timings, never the notes themselves, so the feature can be measured without storing what users write.

**Status:** live in the public demo, with voice input, AI questions, change requests and automatic export.

## Design decisions

1. **One source of truth.** Every output is generated from the saved idea, so the slides, speech, handout and report start from the same content.
2. **AI may reword, not invent.** The precision guard keeps only facts that appear in the user's own notes and answers, and it shows what was removed.
3. **Nothing changes without review.** AI drafts are not saved until the user saves them, and every AI change can be undone. In the file tools, a rendered preview and an explicit confirmation come before every download.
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

Measure Draft with AI on real use, add images to AI drafts, keep every output in sync when the idea changes, and add support for sources and citations.
