# WIPAC

**A document workflow case study by Victor Dam**

WIPAC is a workspace for making deliberate changes to Word and PDF files. The workflow starts with an existing file and ends with a reviewed, downloadable copy.

## The problem

A small document change can turn into a reconstruction job. Formatting one paragraph can affect nearby content, and moving between editing and conversion tools makes it harder to tell which file is current. In a report with tables, links, and headings, even a simple edit can leave users checking the entire document again before sharing it.

## From requirements to a user flow

I turned “make this document easier to edit” into requirements I could verify. I mapped two Word paths: **Quick** for keeping the original or choosing a prepared suggestion, and **Custom** for choosing what to change and where. Both paths lead to a preview and explicit confirmation. I also defined what should happen when a user changes their mind or when the app cannot safely identify the selected content.

```mermaid
flowchart TD
    A["Upload a document"] --> B["Keep original or choose an edit"]
    B --> C["Review the prepared preview"]
    C --> D{"Confirm this version?"}
    D -->|Confirm| E["Download the file"]
    D -->|Revise| B
```

| Requirement | Acceptance criterion |
| --- | --- |
| Keep the original | Downloading a DOCX with no requested edit or template yields the exact uploaded bytes. |
| Edit only what the user selects | A one-paragraph text edit changes that paragraph. Other text and unrelated parts of the Word file stay intact. |
| Confirm the current result | Changing the file or edit after review clears confirmation. The updated version must be reviewed before download. |

## Three design decisions

1. **Preserve the original file bytes.** A Word file can look the same after export while its internal contents have changed. In the keep-original path, I made byte equality the acceptance test.
2. **Keep edits narrow.** A request to change one paragraph should have a predictable scope. When the app cannot reliably identify a target, it explains the limit so the user can choose what to do next.
3. **Confirm after preview.** Document changes can affect pagination and layout. A rendered preview lets users see the result, and explicit confirmation makes sure the approved result is still current.

## How I checked AI-written code

- **Automated checks:** I reviewed assistant-generated changes against the acceptance criteria. Tests compared untouched DOCX files byte for byte, checked that targeted edits preserved unrelated parts of the Word file, and exercised undo and stale-preview behavior.
- **Document renders:** Synthetic files went through real document writers and renderers. I checked the rendered pages and reopened exported files to check layout and content.
- **Regression review:** I distinguished automated tests with mocked services from live browser checks. In one live pass, a targeted DOCX edit preserved 17 unrelated parts of the Word file, and the DOCX and PDF versions showed matching edited content. Follow-up live checks verified that cancelling a discard prompt kept both the draft and the selected paragraph.

## What’s next

Test common editing tasks with more representative documents and use that feedback to improve how WIPAC previews changes and explains unsupported edits.
