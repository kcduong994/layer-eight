# Style Guide *(quy ước biên soạn)*

## 1. Editorial Workflow

1. A topic is **discussed** first.
2. The author decides when the discussion is settled and asks for the book to be updated.
3. Only then is the chapter **drafted** from that discussion.
4. The author **reviews** and approves the draft.

Nothing is written into a chapter ahead of the discussion. The outline is a map, not a commitment: headings may be added, merged or removed as the discussion develops.

### Chapter Status

Each chapter shows its status at the top:

| Status | Meaning |
|---|---|
| Outline *(khung)* | Headings only |
| In discussion *(đang thảo luận)* | Topic is being discussed; nothing drafted yet |
| Draft *(bản nháp)* | Written from the discussion, awaiting review |
| Approved *(đã duyệt)* | Reviewed and accepted by the author |

## 2. Heading Levels

| Markdown | HTML | Used for | Example |
|---|---|---|---|
| `#` | `<h1>` | Chapter title, one per file | `# Chapter 1. Types of Malware` |
| `##` | `<h2>` | Section | `## 1.2. How Malware Spreads` |
| `###` | `<h3>` | Subsection | `### 1.2.2. Worm *(sâu máy tính)*` |
| `####` | `<h4>` | Point within a subsection, unnumbered | `#### Why worms need no click` |

- Sections and subsections are numbered `chapter.section.subsection`.
- Never skip a level (no `###` directly under `#`).
- Every chapter has these fixed sections, in this order, after the topic sections: *Why People Fall for It*, *Warning Signs*, *Prevention*, *Real Cases*, *English in Context*, *Review Questions*, *Sources*. Part IV uses *Why Developers Get It Wrong* instead of *Why People Fall for It*. Chapter 11 uses only *English in Context*, *Review Questions* and *Sources*.
- After changing any heading, run `python tools/build_toc.py` to rebuild the table of contents.
- Never edit text between `<!-- LANG:START -->` and `<!-- LANG:END -->` by hand.

## 3. Language

- The book is written in **English**.
- Key technical terms get a **Vietnamese note** in italic parentheses the first time they appear in a chapter: `worm *(sâu máy tính)*`. Add the term to Appendix A.
- Everyday words get no note.
- Prefer plain words and everyday analogies over jargon.

## 4. English in Context *(học tiếng Anh qua bài)*

Every chapter ends with a language section, because the best way to learn English is in **chunks** *(cụm từ)*, not single words: learn short, reusable pieces, then combine them into longer sentences.

- **Chunks and collocations** *(cụm từ và kết hợp từ)*: groups of words that belong together, taken from the chapter itself. Example: *apply a patch*, *at the time of writing*, *fall for a scam*.
- **Building sentences** *(ghép câu ngắn thành câu dài)*: one short sentence grown step by step into a long one.
  1. *A worm spreads.*
  2. *A worm spreads across networks.*
  3. *A worm spreads across networks without any user action.*
- Entries come from the discussion of the chapter and are added only after the author approves them.
- The data lives in `language/<chapter>.csv`, one column per language. The section in the chapter and Appendix D are **generated**: edit the CSV, then run `python tools/build_language.py` and `python tools/build_toc.py`.
- Vietnamese (`vi`) is filled in first. Other languages — Chinese (`zh`), Spanish (`es`), Korean (`ko`) and more — are added later as new columns.

## 5. Real Cases and Sources

- Every real case is checked against at least one published source before it is written.
- Facts are **paraphrased**, never copied. Quotations are rare, short, and attributed.
- Every chapter lists its sources in its *Sources* section, and the same entries go into Appendix C.
- Time-sensitive facts (support dates, product features) carry the date they were checked.

## 6. Safety Rules

- Mechanisms are explained in words and examples, never as working attack code against other people's systems.
- No malware samples, no cracks, no exploit kits, anywhere in the repository.
- Example code in `code/` runs only against applications the reader builds themselves on `localhost`.
- No real passwords, tokens or `.env` files. Use `.env.example` with fake values.

## 7. Files and Folders

- File and folder names: lowercase English, words separated by hyphens, no diacritics: `ch03-hiding-and-persistence.md`.
- Chapters are numbered continuously across parts: `ch01` … `ch11`.
- Images go in `assets/images/`, named after their chapter: `ch01-three-questions.png`.

## 8. Commits

- Commits are made by the author.
- Message format: `ch01: draft section 1.2 after discussion`, `outline: add section 6.5`, `toc: rebuild`.
