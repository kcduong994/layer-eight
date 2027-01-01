# Preface *(lời tựa)*

I did not come to security as a professional. I came to it as a self-taught web developer, working in VS Code with Node.js and PostgreSQL on a Windows 10 laptop protected by Microsoft Defender, and knowing just enough to be uneasy.

I knew fragments. I knew that a digital signature *(chữ ký số)* works like a manufacturer's seal, and that a modified file no longer matches it. I knew that cracked software *(phần mềm bẻ khóa)* either patches files, generates fake keys, or pretends to be a licensing server. I knew that an old virus called Grenam hid real programs by renaming them and taking their place. I knew that VirusTotal could tell me what dozens of antivirus engines thought of a file, given its hash *(mã băm)*. Fragments are not understanding. I could name these things, but I could not explain why they worked, why people fell for them, or what I should actually do differently.

This book is the attempt to close that gap.

## Why This Book, Why Now

We have reached a point where machines write code faster than most of us, and often better. It is tempting to conclude that the human part of computing is shrinking. In security, the opposite is true.

A machine can write a parameterized query *(truy vấn tham số hóa)* that is immune to SQL injection. It cannot stop you from running a "free" copy of Photoshop downloaded from a forum. It cannot stop you from approving a login prompt at two in the morning because you were half asleep, or from committing a `.env` file full of database passwords to a public repository. Attackers know this. The most successful attacks of the last decade did not break the strongest encryption. They went around it, through a person.

What remains human is judgment: knowing what to trust, recognizing deception, and asking, before anything else, *what could go wrong here, and who would take advantage of it?* That way of thinking cannot be delegated. It has to be learned.

## The Title

Network engineers describe a computer network in seven layers, from the physical cable at the bottom to the application at the top — the OSI model *(mô hình OSI)*. When a problem turns out to be caused by a person rather than a machine, engineers joke that it is a "layer eight problem".

The joke treats people as the weak link. This book takes the joke seriously and turns it around. Layer eight is the one layer that no software vendor, antivirus engine or code generator can defend on your behalf. If you understand it, it becomes the strongest layer instead of the weakest.

## How This Book Was Made

This book grew out of a long series of question-and-answer sessions. Each chapter began as a conversation: a question, an explanation, questions back to test understanding, my answers, and corrections where I was wrong. A topic was written into the book only after it had been discussed and understood, never before.

As a result, the chapters follow the questions a real learner asked, in the order they became important, rather than a syllabus designed in advance. The outline you see in the table of contents is a map. Its details will change as the conversations go deeper.

## How to Read This Book

Every chapter answers the same four questions:

1. **How does it work?** *(cơ chế hoạt động)*
2. **Why do people fall for it?** *(vì sao người ta mắc bẫy)*
3. **What are the warning signs?** *(dấu hiệu nhận biết)*
4. **How do you prevent it?** *(cách phòng)*

Each chapter then examines at least one real case *(vụ việc có thật)*, checked against published sources, and ends with review questions.

Every chapter also closes with a short language section, *English in Context*. I am learning English as well as security, and the most useful thing I have found is to learn it in chunks *(cụm từ)*: groups of words that belong together, short sentences that can be joined into longer ones. So each chapter collects the chunks and collocations *(kết hợp từ)* that carry its ideas, with translations, and shows how a short sentence grows into a long one. Vietnamese comes first; other widely spoken languages will follow. Try to answer them before moving on. If you cannot, the chapter has not done its job yet, or you have not.

Mechanisms are explained in words and everyday examples, not in attack code. You do not need to be a programmer to read Parts I to III. Parts IV and V assume some familiarity with building websites.

The book is written in English because English is the working language of the field: its documentation, its advisories and its tools. Key terms carry a Vietnamese note beside them the first time they appear, because I am Vietnamese, and because a new idea holds better when it is anchored in your own language.

## What This Book Is Not

This is not a hacking manual. It contains no tools for attacking other people's systems and no malware samples. Where the book explains how an attack works, it does so to show where the defense belongs.

Breaking into a computer or a website without permission is a crime in Vietnam and almost everywhere else, including when it is "just to see if it works" and including when the target attacked you first. The final part of the book describes how people do this work legally, as a profession.

## Who This Book Is For

- Anyone who uses a computer and is tired of being an easy target.
- Self-taught developers who can build a website but have never been taught to think about who might attack it.
- Readers who want to know whether a career in security might suit them, and where to begin.

## A Living Book

This is a draft. It will be corrected, extended and, in places, rewritten. Each revision is recorded in the changelog. If you find an error, it is most likely mine, and I would be grateful to hear about it.

— **Duong Kim Cuong**
January 2027

---

[← Copyright](01-copyright.md) · [Contents](03-table-of-contents.md) · [Chapter 1 →](../part-1-malware/ch01-types-of-malware.md)
