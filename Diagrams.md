# Diagrams

*(since 5.1)* A ` ```mermaid ` block is drawn as its diagram: laid out by RayoMD and drawn as
vector graphics in the document's font, with no browser, Node.js or Mermaid CLI. It works in
the standard and the Unicode renderer, in quotes and list items, in PDF/A-3b and PDF/UA-1 (a
figure whose alternate text is the diagram's source), and in the desktop app's preview.

````markdown
```mermaid
flowchart LR
    A[Write Markdown] --> B{Diagrams?}
    B -->|yes| C[Drawn natively]
    B -->|no| D[Code block]
```
````

## What is drawn

| Type | Supported |
|---|---|
| Flowcharts (`flowchart`, `graph`) | `TB`/`TD`/`BT`/`LR`/`RL`; the 12 classic shapes; every link type (`-->`, `---`, `-.->`, `==>`, `--x`, `--o`, `<-->`, `~~~`, longer links); labels `-- text -->` and `-->\|text\|`; chains and `&`; quoted labels and `<br>`; `subgraph … end` (nested, with `direction`); `classDef`, `class`, `:::` and `style` for fill, stroke, stroke width, text colour and dashes; `%%` comments |
| Sequence diagrams | participants and actors with aliases; the eight arrow types; messages to oneself; activations (`activate`, `+`/`-`); notes left of, right of and over; `loop`, `alt`/`else`, `opt`, `par`/`and`, `critical`/`option`, `break` and `rect` frames; `autonumber`; `title` |
| Pie charts | slices with labels and values, `showData`, `title` |
| State diagrams (`stateDiagram-v2`, `stateDiagram`) *(since 6.0)* | states with their descriptions; transitions with labels; `[*]` start and end; composite states (nested, with `direction`); `<<choice>>`, `<<fork>>` and `<<join>>`; notes left of and right of a state; `classDef`, `class` and `:::` |
| Class diagrams (`classDiagram`) *(since 6.0)* | classes with attributes and methods (static ones underlined, abstract ones marked), generics (`~T~`), labels and `<<annotations>>`, the class name in bold; inheritance, composition, aggregation, association, dependency, realization and links, with cardinalities and labels; namespaces; notes; `direction`; `style`, `classDef`, `cssClass` and `:::` |
| ER diagrams (`erDiagram`) *(since 6.0)* | entities with labels and attributes (type, name, `PK`/`FK`/`UK` keys, comment); identifying and non-identifying relationships with crow's-foot cardinalities at both ends; `direction`; `style`, `classDef`, `class` and `:::` |
| XY charts (`xychart-beta`, `xychart`) *(since 6.0)* | bar and line series, named ones in a legend; categories or a number range on the x-axis, numbered values without one; a y-axis range; axis titles; `horizontal`; `title` |
| Gantt charts (`gantt`) *(since 6.0)* | tasks in sections from dates, durations, the previous task or `after` other tasks; `done`, `active`, `crit` and milestones; `dateFormat`, `axisFormat`, `tickInterval`, `weekday`; `excludes` (weekends, day names, dates) and `inclusiveEndDates`; `title` |
| Timelines (`timeline`) *(since 6.0)* | periods with their events, sections, `title` |
| Quadrant charts (`quadrantChart`) *(since 6.0)* | the four quadrants' texts; x-axis and y-axis texts (the y-axis's turned); points from 0 to 1 with their own `radius`, `color`, `stroke-color` and `stroke-width`, or a `classDef` class's; `title` |
| User journeys (`journey`) *(since 6.0)* | tasks with a score of 1 to 5, drawn as a face as high as the score, and the actors in them (a dot each, a legend); sections; `title` |
| Kanban boards (`kanban`) *(since 6.0)* | columns and their cards by indentation; a card's `ticket`, `assigned` and `priority` (`Very High`, `High`, `Low`, `Very Low`, a bar on its edge) and `label` in `@{ … }` |
| Packet diagrams (`packet-beta`, `packet`) *(since 6.0)* | fields of bit ranges (`0-15`), single bits and bit counts (`+8`), 32 bits a row with the bit numbers over each field; `title` |
| Mind maps (`mindmap`) *(since 6.0)* | the tree by indentation; plain, square, rounded, circle, bang, cloud and hexagon nodes; long text wrapped |
| Git graphs (`gitGraph`) *(since 6.0)* | commits with ids, tags and the `NORMAL`, `REVERSE` and `HIGHLIGHT` types; branches (with `order:`), checkouts, merges and cherry-picks; `LR`, `TB` and `BT` |

`linkStyle`, `click`, `accTitle`, `accDescr` and front matter are read and draw nothing.

## What shows as code

Other diagram types (`sankey-beta`, C4 diagrams, `requirementDiagram`, `block-beta`,
`architecture-beta`, `radar-beta`, …), the newer syntax (`@{ shape: … }`, `create`, `box`), forms
a type's subset leaves out, malformed diagrams and diagrams past the limits (128 KiB of source,
1,000 nodes, 2,000 edges, 64 participants, 64 slices, among others) show their source as a code
block, exactly as before 5.1. `--no-diagrams` (`PdfOptions::diagrams = false`; *Mermaid diagrams*
in the desktop app's options) shows every block that way.

## Look

Colours follow Mermaid's default theme; a [[Themes|theme]]'s `accent-color` colours the node
borders and the first pie slice, and *(since 6.0)* its Rayo palette (the `--rayo-*` keys, see
[[Themes]]) colours every type: text, lines, nodes, groups, notes and the series of pies, charts,
sections, branches and mind map branches. With `--black-text` diagrams are drawn in a grey
palette whose series are eight distinct greys, so neighbouring slices and bars stay apart.

The layout is RayoMD's own (a layered layout for flowcharts, state, class and ER diagrams, lanes
and rows for sequence diagrams, time axes for gantt charts, a tidy tree for mind maps), close to
Mermaid's but not identical: long edges in dense graphs can pass near nodes, an edge leaving a
subgraph can cross its title, and edges into a namespace or a composite state can bend at its
border.

The complete contract, with every limit, is
[`docs/development/native_mermaid.md`](https://github.com/Butterski/rayomd/blob/master/docs/development/native_mermaid.md).
