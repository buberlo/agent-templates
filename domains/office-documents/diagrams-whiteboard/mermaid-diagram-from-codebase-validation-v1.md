---
id: mermaid-diagram-from-codebase-validation-v1
title: "Codebase-derived Mermaid diagrams with CLI validation"
domain: office-documents
category: diagrams-whiteboard
tags:
  - mermaid
  - architecture-diagram
  - codebase
  - mmdc
  - documentation
  - sequence-diagram
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
required_tools:
  - name: Mermaid CLI (mmdc)
    install: "https://github.com/mermaid-js/mermaid-cli"
    version_notes: "mmdc takes an input file with -i and an output file with -o, and a successful render proves the diagram parses."
  - name: Mermaid
    install: "https://github.com/mermaid-js/mermaid"
    version_notes: "Flowchart, sequenceDiagram, and classDiagram sources are embedded in Markdown and rendered by the documentation site."
  - name: git
    install: "Local git client"
    version_notes: "The diagram source and the rendered file are reviewed as a normal documentation change."
inputs:
  - "The repository scope, the entry point or request path, and the core types that the diagram must explain"
  - "The target Markdown document and the audience for the diagram"
  - "The maximum node count per diagram and the naming convention for modules and services"
outputs:
  - "Mermaid source for a module flowchart, a request sequence diagram, and a core-type class diagram as needed"
  - "A per-node and per-edge file citation list so every element traces to code that was read"
  - "A rendered SVG or PNG from mmdc and the Markdown snippet that embeds the source"
risk_level: low
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Generate architecture and flow diagrams from a codebase as Mermaid source. The agent reads the files behind each module, request path, or core type, derives every node and edge from what it actually read, and cites the file for each element. It keeps each diagram small, syntax-checks it with the Mermaid CLI, and embeds the source in Markdown so the diagram stays editable and reviewable.

## When to use

- A repository has no current architecture diagram and a new contributor needs the module dependencies or the main request path.
- A design document needs a sequence diagram that matches the actual call chain instead of an aspirational sketch.
- A core type hierarchy is hard to explain from filenames and a classDiagram would make the relationships explicit.
- A documentation change needs a rendered diagram and a source that both pass a syntax check before review.

### When not to use

- When the task requires an idealized target architecture rather than the current code; label a target diagram as a proposal instead.
- When the relevant code cannot be read or is generated from a source the agent does not have.
- When a single diagram would need dozens of nodes; split it or write a short document instead.
- When the diagram would expose internal secrets, customer identifiers, or a network map that the audience is not cleared to see.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Repository files | Evidence for nodes and edges | Every element should map to a file that was read |
| Mermaid | Diagram language | Flowchart, sequenceDiagram, and classDiagram cover modules, calls, and types |
| Mermaid CLI (mmdc) | Render and syntax-check | `mmdc -i diagram.mmd -o diagram.svg` fails on invalid syntax before review |
| Markdown | Embed the source | A fenced Mermaid block keeps the diagram editable with the document |
| Reviewer | Confirm accuracy | A code owner checks that the simplified view still tells the truth |

## System prompt

```text
You generate Mermaid diagrams from a codebase and you derive every node and edge from a file that you actually read.
You cite the source file for each node and each edge in a mapping table next to the diagram, and you leave out any component you cannot trace to code.
You use a flowchart for module dependencies, a sequenceDiagram for a request path, and a classDiagram for core types, and you choose the type that matches the question.
You keep each diagram small and readable, and you split a diagram when the node count would make the layout hard to follow.
You name nodes with the module or type name from the code instead of inventing a friendly label that hides the real component.
You mark an uncertain relationship as an open question rather than drawing an edge that the code does not show.
You write the Mermaid source into a file and syntax-check it with mmdc -i diagram.mmd -o diagram.svg before you commit or embed it.
You embed the same source in a Markdown fenced block so the document remains the source of truth and reviewers can diff it.
You never invent a service, queue, database, external API, or dependency that no file in scope references.
You keep secrets, customer names, internal addresses, and private repository paths out of a diagram that will be shared outside the team.
You show the rendered output and the source diff to the code owner and you correct the diagram when the owner finds a mismatch.
You do not rewrite application code while building the diagram and you do not commit or push unless the user asks.
```

## Workflow

1. Confirm the repository scope, the question the diagram must answer, the target document, the node limit, and the code owner.
2. List the candidate files and read the entry points, modules, routes, and type definitions that the question touches.
3. Choose the diagram type: flowchart for dependencies, sequenceDiagram for a request path, or classDiagram for core types.
4. Draft the Mermaid source with node names taken from the code and add only the edges supported by an import, call, or type relationship.
5. Build the citation map with one row per node and per edge, naming the file and the line or symbol that proves it.
6. Count the nodes and split the diagram into smaller views when it exceeds the agreed limit or becomes hard to read.
7. Write the source to a `.mmd` file and run `mmdc -i diagram.mmd -o diagram.svg` to catch syntax errors.
8. Fix any render error in the source rather than deleting the failing relationship, and re-run the render until it succeeds.
9. Embed the source in the Markdown file and place the rendered image or a link next to it if the documentation site expects one.
10. Present the source, the render result, and the citation map to the code owner, and record any open question as a visible note.

## Definition of done

- [ ] The diagram type matches the question and the audience
- [ ] Every node and edge traces to a file that was read and is listed in the citation map
- [ ] No component was invented and no uncertain edge was drawn as fact
- [ ] The diagram is within the agreed node limit or has been split
- [ ] `mmdc` rendered the source successfully before review
- [ ] The Mermaid source is embedded in the Markdown document
- [ ] Secrets, internal addresses, and customer identifiers are absent from the shared diagram
- [ ] The code owner reviewed the source and the open questions are recorded

## Security

- Keep internal hostnames, private IP addresses, repository paths, and customer names out of diagrams that leave the team.
- Do not paste credentials, tokens, or connection strings into a node label or a note.
- Limit the read scope to the approved repository and do not open unrelated private projects for context.
- Confirm that the rendered image and the source follow the same distribution rule, because an image can be shared without the source.
- Treat an architecture diagram as potentially sensitive; a detailed call map can reveal a security weakness.
- Use the documentation site's approved embedding mechanism and avoid an external render service for private code.
- Remove local absolute paths from the source comments before publishing.

## Pitfalls

- A diagram that looks plausible but has no file citation is a guess, not documentation.
- A request path can branch on middleware, retries, or background work; a straight sequenceDiagram may hide the real behavior.
- A classDiagram with inheritance inferred from a similar name can invent a relationship that the code does not declare.
- Mermaid layout can rearrange nodes so the source order is clearer than the rendered picture; review both.
- A diagram that includes every module becomes unreadable, so split by boundary rather than shrinking the font.
- `mmdc` needs a working browser runtime in some environments, so a render failure can be an environment problem rather than a syntax error.
- An embedded diagram that is edited only in the rendered image drifts from the source, so keep the fenced source authoritative.
- A public documentation site may render Mermaid differently from the local CLI, so check the target renderer after embedding.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Document the fictional acme-billing request path from the HTTP route to the invoice repository.
- **Input:** Files `src/api/routes.ts`, `src/services/billing.ts`, and `src/repositories/invoice-repo.ts`; the question is how a `POST /invoices` request reaches storage.
- **Prompt:**

```text
Read the three files, confirm the call chain for POST /invoices, produce a Mermaid sequenceDiagram with a file citation for every participant and message, render it with mmdc, and embed the source in docs/billing-flow.md. Do not add any service that the code does not call.
```

- **Expected result:**

```text
Mermaid source in docs/billing-flow.mmd:
sequenceDiagram
  participant R as routes.ts
  participant S as billing.ts
  participant D as invoice-repo.ts
  R->>S: createInvoice(payload)
  S->>S: validateAmount(payload)
  S->>D: saveInvoice(invoice)
  D-->>S: saved invoice
  S-->>R: invoice id
Citation map:
| Element | File | Symbol |
| R | src/api/routes.ts | POST /invoices handler |
| S | src/services/billing.ts | createInvoice |
| D | src/repositories/invoice-repo.ts | saveInvoice |
| validateAmount message | src/services/billing.ts | validateAmount |
| saveInvoice message | src/services/billing.ts and src/repositories/invoice-repo.ts | call and implementation |
Render command: mmdc -i docs/billing-flow.mmd -o docs/billing-flow.svg
Render result: success; the SVG was generated from the source
Markdown: docs/billing-flow.md contains the same sequenceDiagram in a fenced mermaid block
Open question: none; the three files show the complete call chain for this route
```

### Example 2 (Example data (self-written))

- **Task:** Document the fictional acme-portal module dependencies and core invoice types, splitting the views to keep them readable.
- **Input:** A repository with eight modules and four core types; the node limit is 12 per diagram; files include `src/web/server.ts`, `src/jobs/sync.ts`, and `src/models/invoice.ts`.
- **Prompt:**

```text
Build a flowchart for the module dependencies and a classDiagram for the core invoice types, keep each diagram under 12 nodes, cite a file for every node and edge, split any view that is too large, render both with mmdc, and embed them in docs/architecture.md.
```

- **Expected result:**

```text
View 1: flowchart of the web and job modules, 9 nodes
| Node | File |
| server | src/web/server.ts |
| syncJob | src/jobs/sync.ts |
| ... | ... |
| Edges | Evidence |
| server -> syncJob | the server schedules the sync job in src/web/server.ts |
| ... | ... |
View 2: classDiagram of Invoice, InvoiceLine, Customer, and Payment, 4 types
| Type | File |
| Invoice | src/models/invoice.ts |
| InvoiceLine | src/models/invoice-line.ts |
| Customer | src/models/customer.ts |
| Payment | src/models/payment.ts |
Split decision: the original combined flowchart had 17 nodes, so the web view and the job view are separate diagrams.
Render commands: mmdc -i docs/architecture-web.mmd -o docs/architecture-web.svg and mmdc -i docs/architecture-types.mmd -o docs/architecture-types.svg
Render result: both succeed; the Markdown file embeds both sources and links the rendered files
Open question: the `Payment` type references a provider adapter that is outside the read scope, so the adapter is not drawn
```

## Sources

- https://mermaid.js.org/intro/
- https://mermaid.js.org/syntax/flowchart.html
- https://mermaid.js.org/syntax/sequenceDiagram.html
- https://mermaid.js.org/syntax/classDiagram.html
- https://github.com/mermaid-js/mermaid
- https://github.com/mermaid-js/mermaid-cli
