# Language Data *(dữ liệu cụm từ)*

Each chapter has one CSV file here, named after the chapter: `ch01-types-of-malware.csv`. It holds the chunks, collocations and sentence builds for that chapter's **English in Context** section.

The files are UTF-8 with a byte-order mark, so Excel opens Vietnamese, Chinese and Korean text correctly.

## Columns

| Column | Meaning |
|---|---|
| `id` | Unique within the chapter: `c01`, `c02` … for items, `b01-1`, `b01-2` … for build steps |
| `type` | `chunk`, `collocation`, `phrase`, `sentence` or `build` |
| `group` | For `build` only: the id shared by all steps of one build, e.g. `b01` |
| `step` | For `build` only: `1`, `2`, `3` … from shortest to longest |
| `en` | English text |
| `vi` | Vietnamese translation |
| `note` | Optional: usage, grammar, register, common mistakes |

## Types

- **chunk** *(cụm từ cố định)*: a group of words used together as one unit, e.g. *at the time of writing*.
- **collocation** *(kết hợp từ)*: words that naturally go together, e.g. *apply a patch*, not *do a patch*.
- **phrase**: a useful longer expression.
- **sentence**: a complete model sentence.
- **build** *(ghép câu)*: a short sentence grown step by step into a long one. Each step is one row.

## Adding a Language

Add a column whose header is the language code (`zh`, `es`, `ko`, `ja`, `fr` …) and fill it in. `tools/build_language.py` detects new columns by itself.

## Workflow

1. Edit the CSV.
2. Run `python tools/build_language.py`.
3. Run `python tools/build_toc.py`.

Entries are added only after the chapter has been discussed and the author has approved them.
