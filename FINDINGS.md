# Findings

What building this vocabulary tells us about its tools, termloom and varda.

## Before: the small trial

A trial with 14 classes in a throwaway folder came first. It led to five repairs in termloom, all made for any project: the commands and the
test cards know the names in a foundation, better suggestions for a class's place, clearer questions about places, and a warning for a
relation that can never be used. They come after termloom 0.23.0.

## Step 2: questions and words

44 terms and 10 questions, before there is any class or table.

| | What happened | What we did here | What termloom could do |
|---|---|---|---|
| E1 | A module *catalogue* and a term *Catalogue* got the same identifier. `import-csv` wrote the term and said nothing. `validate` then gave three warnings, and none of them says what is wrong | Called the module *catalogues* | Refuse a term whose identifier is that of a module, and say so |
| E2 | *Component* and *Fragment* are related, and get the hint to explain the difference in the scope note. The scope note of *Component* already does | Nothing | Leave the hint out when a scope note names the other term |
| E3 | Right after `init` and `add-module`, `doctor` says that `.github/CODEOWNERS` is from an older version. It only lacked the new modules | Ran `termloom codeowners` | Let `add-module` renew the file, or say what is really the matter |

What went well: `init --foundation cco` gave a project with BFO and the Common Core Ontologies in one command. 44 terms came in from one spreadsheet,
with their notes, examples and relations. The guide names the first classes to make, taken from the questions.

## The data

Counted in GCAT's standard catalogue (release 1.8.9, read on 28 December 2026), to see whether the questions can be answered.

- **2,659 satellites in orbit have an owner that ended.** For all but 47 of them, the organization goes on under another name.
- **684 objects have the code of another launch** than the one that brought them. 563 of those have the code of the first part of the International Space
  Station.
- **Baikonur is in the list under two names**, *NIIP-5* and *GIK-5*, with 1,497 orbital launches together.
- **Only one reflight has been marked**: from the first flight of the Space Shuttle Columbia to its second. For other objects that flew
  more than once we have to use their serial number.
