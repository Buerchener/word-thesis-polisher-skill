# Word Thesis Polisher

A Codex skill for turning messy `.docx` thesis and report drafts into clean, submission-ready Word documents.

This skill is built for the painful part of academic writing that normal prompt instructions do not reliably fix: inherited Word template styles, mixed fonts, broken table geometry, awkward page breaks, duplicate page numbers, malformed lists, and documents that look fine in XML but ugly when rendered.

## Why This Exists

Word documents are deceptively hard for AI agents to edit well. A paragraph can *look* like Times New Roman while still inheriting a bad style. A table can pass text extraction while clipping or stretching when opened in Word. A page number can be duplicated because the template already had a footer. A list can wrap incorrectly because it is not using real Word numbering.

`word-thesis-polisher` gives Codex a repeatable workflow for treating `.docx` polishing as an engineering task:

1. inspect the template,
2. preserve the original file,
3. normalize styles with code,
4. control tables and lists explicitly,
5. render the document to page images,
6. inspect the output,
7. iterate until the layout is clean.

## What It Helps With

- Thesis and partial-thesis drafts
- Final-year project reports
- Academic report templates
- Supervisor-provided `.docx` templates
- Word files with inconsistent fonts or spacing
- Ugly tables, broken lists, and strange indentation
- Generated `.docx` files that need visual QA before delivery

## What The Skill Teaches Codex To Do

- Use a human/Codex split before editing:
  - humans confirm school-specific requirements;
  - Codex handles repetitive formatting and visual QA.
- Preserve the original `.docx` and write a clearly named output file.
- Inspect template structure before rewriting content.
- Explicitly set Word styles instead of trusting inherited defaults.
- Normalize:
  - body font,
  - heading hierarchy,
  - paragraph indentation,
  - line spacing,
  - list geometry,
  - table borders,
  - table widths,
  - cell margins,
  - footer/page-number behavior.
- Render the `.docx` to PNG pages and inspect representative pages before final delivery.

## Installation

Clone this repository into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/Buerchener/word-thesis-polisher-skill.git ~/.codex/skills/word-thesis-polisher
```

Then start a new Codex session so the skill list refreshes.

If you already cloned it and want to update:

```bash
cd ~/.codex/skills/word-thesis-polisher
git pull
```

## Example Prompts

Use natural language. The skill is designed to trigger on requests like:

```text
This Word thesis draft looks ugly. Can you clean up the layout?
```

```text
Use this school template and write a first version of my partial thesis.
Please keep the original file and create a polished .docx output.
```

```text
The tables, fonts, and headings in this report are inconsistent.
Fix the Word formatting and render-check it.
```

```text
Can you make this .docx look like a formal academic thesis?
```

## Default Academic Formatting

When the template does not specify stricter rules, the skill uses a conservative academic default:

| Area | Default |
|---|---|
| Body font | Times New Roman, 12 pt |
| Body alignment | Justified |
| Body line spacing | 1.15 |
| Paragraph spacing | 6 pt after |
| First-line indent | About 0.63 cm |
| Heading 1 | Times New Roman, 16 pt, bold |
| Heading 2 | Times New Roman, 14 pt, bold |
| Heading 3 | Times New Roman, 12 pt, bold |
| Tables | Fixed width, explicit columns, light borders, readable padding |
| Lists | Real Word numbering definitions |
| QA | Render to PNG pages and inspect |

These defaults are intentionally conservative. The point is not to create a decorative document; it is to produce a clean academic file that survives Word rendering.

## Workflow

The skill instructs Codex to follow this sequence:

```text
Input .docx template or draft
        |
        v
Inspect paragraphs, styles, tables, sections, headers, footers
        |
        v
Create a copy or named output file
        |
        v
Normalize Word styles and direct formatting with code
        |
        v
Fix tables, lists, headings, page breaks, and footers
        |
        v
Render .docx into page images
        |
        v
Inspect layout visually
        |
        v
Iterate until clean
        |
        v
Return final .docx only
```

## Common Problems It Handles

| Problem | Fix Strategy |
|---|---|
| Mixed fonts | Set both run font and East Asian font in OOXML |
| Body text has weird hanging indentation | Reset left/right indent and apply first-line indent only to body paragraphs |
| Headings inherit body indentation | Give headings their own zero-indent style |
| Lists wrap incorrectly | Use real numbering and separate list indentation |
| Tables look cramped or misaligned | Set explicit widths, borders, margins, alignment, and font sizes |
| Duplicate page numbers | Inspect inherited footer before adding a new field |
| Title appears near page bottom | Insert page breaks or adjust heading flow |
| References spill awkwardly | Reduce reference spacing carefully without shrinking body text |

## Repository Contents

```text
.
└── SKILL.md
```

`SKILL.md` is the actual Codex skill. This README explains what the skill is for and how to install it.

## Safety And Limitations

- The skill is a workflow instruction file, not a Word processor by itself.
- It expects Codex to have tools capable of editing `.docx` files and rendering them for visual QA.
- It does not guarantee academic correctness of citations, scientific claims, or school-specific formatting rules unless those are checked in the current task.
- It should preserve the original input document and write a separate output file.
- For third-party documents, inspect generated output before submission.

## Design Principle

Do not guess that a Word document is good because the text extraction looks right.

Render it. Inspect it. Fix it. Render again.

That is the difference between a generated `.docx` and a document you can actually send.
