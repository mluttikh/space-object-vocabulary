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
| E3 | After we renamed a module by hand in `ontology.yaml`, `doctor` said that `.github/CODEOWNERS` is from an older version. It only had the old name | Ran `termloom codeowners` | Say what is really the matter |

Repaired after termloom 0.23.0: E1–E3.

What went well: `init --foundation cco` gave a project with BFO and the Common Core Ontologies in one command. 44 terms came in from one spreadsheet,
with their notes, examples and relations. The guide names the first classes to make, taken from the questions.

## Step 3: classes on the foundation

31 classes, each with a place from the first day, and 24 test sentences, which all hold. HermiT finds no problems.

**The help found the right class, or one just above it, for most words.** Where it didn't, or where we chose something else:

| Class | What the help said | What we chose, and why |
|---|---|---|
| Launch | *Act* | *Planned Act*, one step more precise |
| Collision | *process* | The same. Common Core has an *Act of Collision*, but that is something that somebody plans. Two dead satellites don't |
| End of operation, End of transmission | *Planned Act* and *temporal region*; nothing | *process boundary*: a moment in which something ends |
| Launch vehicle type | *Prescriptive Information Content Entity* | *Artifact Model*, which is a kind of it: a design that many rockets are built to |
| Component | *Component Role* | *Material Artifact*. The lens cap is a thing, being a part of something is its role |
| Rocket stage, Fragment | Nothing | *Material Artifact* for a stage. A fragment is only a *material entity*: nobody made it on purpose |
| Launch outcome, Orbit type | Nothing | No place. They are lists of kinds, and the help advises to leave those without one |

| | What happened | What we did here | What termloom could do |
|---|---|---|---|
| E4 | We have a *Spacecraft* and Common Core has one. Once ours exists, `--subclass-of Spacecraft` means ours, and the other one can only be named by its number | Made our class first, and named the other in the same command | Let `cco:Spacecraft` work, with the name after the prefix |
| E5 | No command says that two classes that exist already never overlap | Wrote `owl:disjointWith` in three files | An option for it, as the form in the editor has |
| E6 | *Component* gets a role as its only suggestion, though its definition begins with "a part of a spacecraft" | Chose for ourselves | Show a role only when the definition speaks of one |

**Payload, Space debris and Owner** are kinds of thing here, not roles. A satellite is debris because it stopped working, not because of what it is. So
in the next step they get a full definition, and termloom can work out itself what belongs to them.

## The data

Counted in GCAT's standard catalogue (release 1.8.9, read on 28 December 2026), to see whether the questions can be answered.

- **2,659 satellites in orbit have an owner that ended.** For all but 47 of them, the organization goes on under another name.
- **684 objects have the code of another launch** than the one that brought them. 563 of those have the code of the first part of the International Space
  Station.
- **Baikonur is in the list under two names**, *NIIP-5* and *GIK-5*, with 1,497 orbital launches together.
- **Only one reflight has been marked**: from the first flight of the Space Shuttle Columbia to its second. For other objects that flew
  more than once we have to use their serial number.
