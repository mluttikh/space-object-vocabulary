# Space Object Vocabulary

What the words mean in a catalogue of satellites, rocket stages and debris, and of the launches that brought them to space.

**Status: words, classes and relations.** An AI helped to write the names and definitions, and nobody who works with space objects has checked
them yet. It answers its questions on a small example, and the
[Space object mart](https://github.com/mluttikh/space-object-mart) answers them for all objects.

| Module | What is in it |
|---|---|
| Objects | 10 terms: satellite, payload, rocket stage, fragment, space debris |
| Launches | 11 terms: launch, launch vehicle, launch vehicle type, launch site |
| Events and phases | 10 terms: phase, docking, break-up, re-entry |
| Orbits | 10 terms: orbit, and five types of orbit |
| Organizations | 4 terms: owner, change of owner, renaming |
| Catalogues | 6 terms: catalogue entry, catalogue number, piece designation |

31 of the terms are also a class, in an ontology on top of the [Basic Formal Ontology](https://github.com/BFO-ontology/BFO-2020) (BFO) and the
[Common Core Ontologies](https://github.com/CommonCoreOntology/CommonCoreOntologies) (CCO): each class got its
place there when it was made.

## Ten questions

The ten questions in [`questions`](questions) decide what belongs here. A class that no question needs stays out. They look simple, and each has
a trap that the ontology must keep us out of:

| Question | The trap |
|---|---|
| How many different space objects are there? | An object gets a new number at each launch, so entries are not objects |
| Which satellites are still in orbit, although they don't work any more? | "Stopped its work" and "went silent" are two moments |
| Which phases did an object go through? | A new phase starts with every docking, and also with a new owner |
| Which launch brought an object to space? | The launch in its code can be another one, as with all that is released from the International Space Station |
| Which launch vehicle type is the most reliable? | A type isn't launched, its rockets are |
| How many launches started from each site? | One site can have several names in the course of time |
| Which break-ups left the most fragments in orbit? | "Debris" means only fragments to one person, and all that has no use to another |
| Which spacecraft were docked to a station on a given day? | A ship docks to a module, and the module is part of the station |
| How many objects are there in each orbit type? | An orbit changes all the time, and the limits are agreements |
| Which satellites have outlived their owner? | Most owners that "ended" only got another name |

## Where it comes from

The words are those that people use for the data of [GCAT](https://planet4589.org/space/gcat), J. McDowell's General Catalog of Artificial Space
Objects (CC BY 4.0). The definitions are our own. GCAT doesn't endorse this vocabulary.

This vocabulary is under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) ([`LICENSE`](LICENSE)), except the folder
[`external`](external), which has the work of others.

This repository is the single source of truth for the vocabulary. It is stored as Turtle (RDF)
files, one term per file, and published as a website where anyone can browse it and give feedback.

## For domain experts

Open the website, find a term and use the buttons **Comment**, **Suggest a change** or
**Propose a narrower term**. No technical knowledge is needed. When a maintainer accepts your
suggestion (label `accepted`), a pull request makes the change, and the issue is closed once it is
published. If you may change the vocabulary
yourself, use **Edit this term** on a term's page.

A **review** asks you to check a set of terms: open it from *Reviews* on the website and click
**Looks good** or **Needs a change** for each term.

## For maintainers

```bash
pip install "termloom~=0.25.0"
termloom add module <id> --title "Title" --steward @github-user
termloom add term "Term" --module <id> --definition "..."
termloom sheet import glossary.csv --module <id>
termloom check --fix            # format the files, and find mistakes
termloom serve                  # build the website and open it locally
termloom edit                   # open the editor; changes are saved to the files here
termloom convert to protege -o ../all.ttl    # one file for Protégé etc.; then: termloom convert from ../all.ttl
```

A module that grows towards 800 terms should keep them in sub-folders by first letter, because GitHub
shows at most 1,000 files per folder: `termloom set <module> --layout by-letter` (`termloom check` warns in time).

**The editor.** `termloom edit` opens an editor in your browser: the terms of each module as a tree,
a form per term (name, synonyms, definition, place in the hierarchy, translations, status, links) and
a table to change many terms at once. It also moves terms to another module, deletes terms that were
never approved, and undoes saved changes. The **Ontology** tab has forms for classes (with their rules)
and properties, and checks while you type that every class can still have members. It writes the
same files as `termloom check --fix`.

The website has the same editor at `<site>/edit/`, for people without Python or Git: they sign in
with GitHub, each save is stored on their own branch, and *Submit for review* opens a pull request,
with the usual checks and preview website. They need write access to the repository.

To ask experts to review terms, add a file `reviews/<name>.yaml` and push it:

```yaml
title: Warehousing terms, first review
description: Please check that each term means what you'd expect.
deadline: 2027-01-31
reviewers: ["@alice", "@bob"]   # optional; they are mentioned in the tracking issue
terms:
  module: warehousing           # any of: module, status (e.g. draft), ids: [picking, packing]
```

The website then lists the terms with *Looks good* / *Needs a change* buttons, and a GitHub issue
tracks the progress; it is closed after the deadline. `termloom github reviews list` shows the campaigns.

## Setting up GitHub (once)

1. Create the repository on GitHub and push this folder to it.
2. Run `termloom github setup` (needs the GitHub CLI `gh`, logged in). It creates the labels the
   feedback forms use and serves GitHub Pages from the `gh-pages` branch, where the workflows put
   the website and a preview of every pull request.
3. Commit the change to `ontology.yaml`: `termloom github setup` stores the website's address in `site.url`.
4. Run `termloom doctor` to check that everything is in place; it explains what to change, and what
   to ask your GitHub administrators.

Later, for a newer termloom: install it on your computer and run `termloom upgrade` here. The website is built on GitHub, with
the version the workflows install, and this brings them along.

On company GitHub (Enterprise Cloud, `ghe.com` or your own server) see
<https://mluttikh.github.io/termloom/guides/admins/company-github/>: which branch rules work,
runner and package settings, and a checklist for the GitHub administrators.

Every change goes through a pull request. The checks format, validate and summarise the change in
plain language, and a preview website shows the proposal to reviewers; merging publishes the website. See `AGENTS.md` for the conventions.

## More about termloom

The documentation is at <https://mluttikh.github.io/termloom/>. Useful pages for this project:

- for the people you ask for feedback: [Taking part](https://mluttikh.github.io/termloom/guides/domain-experts/);
- for stewards: [Handle feedback](https://mluttikh.github.io/termloom/guides/stewards/feedback/) and
  [Accept suggestions](https://mluttikh.github.io/termloom/guides/stewards/suggestions/);
- if a check fails: [Validation rules](https://mluttikh.github.io/termloom/reference/validation-rules/).
