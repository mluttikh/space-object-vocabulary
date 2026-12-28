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

Repaired after termloom 0.23.0: E4–E6.

## Step 4: relations, rules and the first answers

36 relations and 7 individuals. 17 of the relations build on one of BFO or Common Core. HermiT finds no problems, also not together with the example.

**All ten questions have an answer** on a small example with real cases from GCAT ([`examples/space-objects.ttl`](examples/space-objects.ttl)). `termloom validate` asks them on
every change. The real tables come in the next step.

**What the reasoner works out itself**, from what is written down about one object:

| Case | What is written | What follows |
|---|---|---|
| A small satellite with the code of a launch in 1998 | It came from a ship, which a launch in 2026 brought | It was brought by the launch in 2026 |
| A fragment | It came from a break-up, which happened to a satellite | It came from that satellite, and with its launch. It is space debris |
| A ship docked to *Kvant* | *Kvant* is part of *Mir* | The ship is attached to *Mir* |
| A satellite in a phase in which it belongs to an organization | Nothing about an owner | The organization is an owner |

It also refused three mistakes that we made on purpose: launching a catalogue entry, a launch that starts from an organization, and a fragment that is a satellite.

**Choices**

- An owner belongs to a *phase*, so a sale is a new phase. *Owned by* follows, and also holds for earlier owners.
- The end of operation is a moment, a *process boundary* in BFO. So it can't be a kind of *has participant*, which is for processes only.
- *Launched from* builds on *occurs in* and not on *occurs at*, because Common Core keeps that one for a *site*, and our launch site is a *Facility*.
- There is no relation between a rocket stage and its rocket, because no question needs it.

| | What happened | What we did here | What termloom could do |
|---|---|---|---|
| E7 | The test *Every Fragment is a Space debris* "doesn't follow yet", and so do two others about a class with a full definition. HermiT does see it | Left the three sentences in, as a test for termloom | Let test cards read full definitions |
| E8 | A query of a question sees only what is written, not what follows. "Which launch brought it?" had to go from object to object itself, with `spaceo:cameFrom*` | Wrote the queries that way | Say so in the documentation, or offer the reasoner for them |
| E9 | No command adds a rule or a full definition to a class that exists. Rules need relations, and relations need classes, so this comes up in every new ontology | A script | A command to change a class |
| E10 | An expected answer in the short form, `spaceid:low-earth-orbit`, never matches, though the documentation says that it does | Wrote the whole address | Compare the short forms too |

Repaired after termloom 0.23.0: E7, E9 and E10. For E8 the documentation now says what a query sees, and how to let it take the steps itself.
All test sentences hold now.

## Step 5: the tables

The tables are in the repository `space-object-mart`, with real answers to all ten questions. Its `FINDINGS.md` has them, and finding E11. The tables
asked for five terms that weren't here yet: *Initial mass*, *Success share*, *Perigee*, *Apogee* and *Inclination*. So there are 49 now.

## The data

Counted in GCAT's standard catalogue (release 1.8.9, read on 28 December 2026), to see whether the questions can be answered.

The part of the catalogue with numbers from 100,000 isn't counted, so this is the state of about July 2026.

- **63 satellites in orbit have outlived their owner.** Of many more, only the name of the owner ended, and the organization goes on under another one.
- **681 objects have the code of another launch** than the one that brought them. Most of those have the code of the first part of the International Space
  Station.
- **Baikonur is in the list under two names**, *NIIP-5* and *GIK-5*, with 1,559 launches to orbit or farther together.
- **Only one reflight has been marked**: from the first flight of the Space Shuttle Columbia to its second. For other objects that flew
  more than once we have to use their serial number.
