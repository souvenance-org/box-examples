# Box examples

Example Boxes for [Souvenance](https://sunshine-it.eu/souvenance/). A Box is a `.mem` file: a knowledge graph of
items (people, places, events, notes, links, records) and the relations between them. Open one on an iPhone, iPad or
Mac with Souvenance and it unpacks as a Box you can browse, connect and change.

| Box | What |
|---|---|
| `about-box.mem` | This box documents the box format itself, opens in Souvenance Stack view |
| `Birds.mem` | Fifty birds, each with a picture and a sound: how it looks and sings, where it lives and what it eats |
| `Heritage.mem` | A template to start a family history in: the templates, the family's relation words and two starter records |
| `Windsor.mem` | The House of Windsor as a family history: members, places and how they are related |
| `Statistics.mem` | Statistics 1 for business students, a course: describing data, sampling, confidence intervals and testing, and what rests on what |
| `Painters.mem` | Painters of the Golden Age: who taught whom, who painted what, and where it hangs |
| `Elements.mem` | The periodic table as records: every element with its mass, melting point and year of discovery |
| `GrandPrix.mem` | Grand Prix racing, 2021-2025: drivers, circuits and every race |
| `Apollo.mem` | The Apollo Moon flights, a teaching Box: classes of missions, astronauts, places, and what each must have |
| `Kubernetes.mem` | Kubernetes: its concepts and how they relate, with links to the sources |
| `US-Presidents.mem` | Fourteen US presidents, with events and a table each |

## Souvenance

[Souvenance](https://sunshine-it.eu/souvenance/) is the app, for iPhone, iPad and Mac. It keeps what you share into
it in Boxes, private and on your device: no account, and every item is a plain file. You relate items to each other
and look at a Box as shelves, a story, a map, a graph (Connect) or a table (Data). All but Kubernetes and US Presidents also come with the app. The examples here are yours to
amend: add items, correct facts, draw new relations, then export the Box again to pass it on.

## box-maker

[box-maker](https://github.com/souvenance-org/box-maker) is an AI skill for Claude that makes a Box like these about
any topic. It asks who the Box is for, shows you the model (the kinds of things, the words that relate them, the
values they carry), and then fills it from the web and from pages you give it, with every fact cited. The result is a
knowledge graph in a `.mem`, a starting point: open it in Souvenance, check the facts and amend it.

A Box carries its knowledge graph as an [RO-Crate](https://www.researchobject.org/ro-crate/)
(`ro-crate-metadata.json`, JSON-LD), so other tools can read it without Souvenance. Souvenance puts it in every Box
it exports; for a Box straight from box-maker, `box-cli export --in-place` adds it.

## box-cli

[box-cli](https://github.com/souvenance-org/box_cli) is the command-line tool for Boxes (Python 3.9+, standard library
only). It works on any computer, without the app:

    pip install box-cli                          install it, once

    box-cli info Statistics.mem                  what a Box holds
    box-cli ls Statistics.mem                    one line per item
    box-cli show Statistics.mem <item>           an item's fields, properties and relations
    box-cli validate *.mem                       check Boxes
    box-cli export Statistics.mem --in-place     add the RO-Crate and a preview page to the Box
    box-cli unpack Statistics.mem <dir>          extract the Box folder, to edit it or keep it in git
    box-cli diff old.mem new.mem                 what changed between two Boxes

An unpacked Box with its export has an `index.html`: double-click it to view the Box in a browser.

More for developers: <https://sunshine-it.eu/souvenance/developers/>
