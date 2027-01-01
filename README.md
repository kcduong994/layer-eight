# Layer Eight

### The Human Side of Security When Machines Write the Code

*Lớp Thứ Tám — phần con người trong an ninh mạng, khi máy đã biết viết code.*

> **Status:** Draft 0.1 *(bản thảo)* — outline complete, chapters in progress.
> **Author:** Duong Kim Cuong

---

Network engineers describe computer networks in seven layers. When something breaks and the cause turns out to be a person — a click, a reused password, a file that should never have been run — they joke that the problem is at *layer eight*.

This book is about that layer. Machines can now write the code. What they cannot do for you is decide what to trust, notice when you are being deceived, or understand how an attacker thinks. That part stays human.

Start with the [Preface](front-matter/02-preface.md), or go straight to the [full table of contents](front-matter/03-table-of-contents.md).

---

## Contents *(mục lục)*

**Front Matter**

- [Copyright](front-matter/01-copyright.md)
- [Preface *(lời tựa)*](front-matter/02-preface.md)
- [Table of Contents](front-matter/03-table-of-contents.md)

<!-- TOC:START -->
**[Part I. Malware *(mã độc)*](part-1-malware/README.md)**

- [Chapter 1. Types of Malware](part-1-malware/ch01-types-of-malware.md)
- [Chapter 2. How Malware Gets In](part-1-malware/ch02-how-malware-gets-in.md)
- [Chapter 3. Hiding and Persistence](part-1-malware/ch03-hiding-and-persistence.md)
- [Chapter 4. How Antivirus Detects Malware](part-1-malware/ch04-how-antivirus-detects.md)
- [Chapter 5. Updates, Backups and Incident Response](part-1-malware/ch05-updates-backups-response.md)

**[Part II. Attacking the Human *(tấn công vào con người)*](part-2-social-engineering/README.md)**

- [Chapter 6. Phishing and Impersonation](part-2-social-engineering/ch06-phishing-and-impersonation.md)

**[Part III. Identity and Authentication *(danh tính và xác thực)*](part-3-identity-auth/README.md)**

- [Chapter 7. Passwords and Two-Factor Authentication](part-3-identity-auth/ch07-passwords-and-2fa.md)

**[Part IV. Web Security *(bảo mật web)*](part-4-web-security/README.md)**

- [Chapter 8. How Websites Get Attacked](part-4-web-security/ch08-how-websites-get-attacked.md)
- [Chapter 9. Scraping and Paywalls](part-4-web-security/ch09-scraping-and-paywalls.md)
- [Chapter 10. Active Defense](part-4-web-security/ch10-active-defense.md)

**[Part V. The Profession *(nghề nghiệp)*](part-5-career/README.md)**

- [Chapter 11. Becoming a White-Hat Hacker](part-5-career/ch11-white-hat-career.md)

**Back Matter**

- [Appendix A. Glossary *(bảng thuật ngữ)*](back-matter/01-appendix-a-glossary.md)
- [Appendix B. Timeline of Real Cases *(dòng thời gian các vụ việc)*](back-matter/02-appendix-b-timeline.md)
- [Appendix C. Sources *(nguồn tham khảo)*](back-matter/03-appendix-c-sources.md)
- [Appendix D. Phrasebook *(sổ tay cụm từ)*](back-matter/04-appendix-d-phrasebook.md)
- [Acknowledgments *(lời cảm ơn)*](back-matter/05-acknowledgments.md)
- [About the Author *(về tác giả)*](back-matter/06-about-the-author.md)
<!-- TOC:END -->

---

## How Each Chapter Works

Every chapter answers four questions:

1. **How does it work?** *(cơ chế hoạt động)*
2. **Why do people fall for it?** *(vì sao người ta mắc bẫy)*
3. **What are the warning signs?** *(dấu hiệu nhận biết)*
4. **How do you prevent it?** *(cách phòng)*

It then examines **a real case**, checked against published sources, and closes with two learning sections:

- **English in Context** *(học tiếng Anh qua bài)* — the chunks, collocations and sentence patterns used in the chapter, with translations, plus short sentences built step by step into long ones. Vietnamese first; more languages to follow.
- **Review Questions** *(câu hỏi ôn tập)*.

Key English terms carry a Vietnamese note the first time they appear.

## Repository Layout

```
layer-eight/
├── front-matter/     copyright page, preface, table of contents
├── part-1-malware/   … part-5-career/   one folder per part, one file per chapter
├── back-matter/      glossary, timeline, sources, phrasebook, acknowledgments, about the author
├── language/         chunks, collocations and sentence builds per chapter (CSV, one column per language)
├── code/             example code (MIT)
├── tools/            build scripts: table of contents, language sections (MIT)
└── assets/images/    figures and diagrams
```

To rebuild generated sections after editing:

```
python tools/build_language.py
python tools/build_toc.py
```

See [STYLE-GUIDE.md](STYLE-GUIDE.md) for writing conventions and [CHANGELOG.md](CHANGELOG.md) for the revision history.

## License

- **Book content and language data:** [CC BY-NC-ND 4.0](LICENSES/CC-BY-NC-ND-4.0.txt) — share unmodified copies with credit, non-commercially.
- **Code in `code/` and `tools/`:** [MIT](LICENSES/MIT.txt).

Commercial use, translation or adaptation requires written permission. See [LICENSE](LICENSE).

## A Note on Ethics

This book explains mechanisms so readers can defend themselves and build safer software. It contains no attack tools and no malware samples. Accessing computers or systems without permission is a crime, including "just to try it".
