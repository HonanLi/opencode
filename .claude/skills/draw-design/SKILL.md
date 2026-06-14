---
name: draw-design
description: >-
  Draw design class diagrams as Mermaid classDiagram in markdown design docs.
  Every class node and every relationship label must use HTML anchor links to source
  files (paths relative to repository root, with #L line anchors when pinpointing).
  Use when the user asks to draw, update, or extend design class diagrams, entity
  relationship charts, or architecture study documents from existing code.
---

# Draw Design — Mermaid Class Diagrams

Use this skill to create or update **design class diagrams** derived from **source code** in the current repository.

**Agent compatibility:** Use this skill in **Claude** to create or update source-linked Mermaid class diagrams from repository code.

## Non-negotiable: source-linked nodes and edges

**Every class node name and every relationship label on a connector MUST be an HTML anchor** pointing at the defining source file in **this repository**.

Mermaid does not support markdown links inside diagrams. Use raw HTML:

```text
<a href='{href}'>Visible label</a>
```

### Class nodes (type names)

The visible label is the type name; the href targets the **type declaration line**:

```text
class Order["<a href='{href-to-declaration}'>Order</a>"] {
    +string Id
    +string CustomerId
}
```

### Relationship labels (property / FK / discriminator)

The edge label is the **member name** (or short discriminator text) wrapped in the same anchor form, linking to the **property or relationship line** in source:

```text
Order "1" *-- "0..*" LineItem : <a href='{href-to-property}'>Items</a>
LineItem --> Product : <a href='{href-to-discriminator}'>Kind</a> = Physical
```

### When to add `#L{line}`

| Target | Anchor line |
| --- | --- |
| Class box title | Type/class/interface declaration |
| Collection / navigation edge | Property or field that declares the relationship |
| FK scalar edge | Foreign-key property or column |
| Polymorphic / enum edge | Discriminator property or enum field |
| Join / link table | ORM mapping, schema, or migration line when no domain type exists |

**Never** emit plain type names or plain property names on nodes or labeled edges when this skill applies. Pure inheritance lines (`<|--`) without a named member may stay unlabeled; if you add a label, it must also be linked.

### Path rules (repository root)

1. **Logical path** — identify files relative to the **repository root** using forward slashes only:
   - `{sourceRoot}/domain/Order.ts`
   - `{sourceRoot}/models/order.py`
   - `src/Order.cs`
2. **Href prefix** — prepend `../` segments so the link **resolves from the host markdown file** (not from repo root alone):

   ```text
   hrefPrefix = repeat("../", depthOfHostMarkdownDirFromRoot)
   fullHref   = hrefPrefix + logicalPathFromRoot + optional("#L" + lineNumber)
   ```

   Examples (host file → prefix):

   | Host markdown | Prefix |
   | --- | --- |
   | `docs/design/order.md` | `../` |
   | `docs/architecture/domain/order.md` | `../../` |
   | `design/order.md` (repo root child) | none — use logical path as-is |

3. **Never** use backslashes in hrefs.
4. **Prefer hand-written source** over generated artifacts (`*.g.cs`, `*.generated.*`, build output, minified bundles). Link generated code only when no authored definition exists and the user explicitly wants it.

## Adapt to the current project (first step)

Before drawing, discover conventions in **this** repo:

```text
Project discovery:
- [ ] Design doc folder — docs/design/, design/, openspec/detail-design/, or user-specified path
- [ ] Domain / model source — Domain/, models/, entities/, src/**/types/, etc.
- [ ] ORM / schema mapping — *DbContext*, migrations, schema.prisma, TypeORM entities, etc.
- [ ] Language & naming — classes, interfaces, structs, type aliases worth diagramming
- [ ] Existing diagram file to extend — if user @-mentions one, reuse its style and path prefix
```

Do **not** assume a fixed folder layout. Read what the user points at, or search the repo for entity/model definitions.

## Workflow

```text
Draw-design progress:
- [ ] 1. Scope — types, bounded context, target .md file
- [ ] 2. Read source — definitions and mappings; do not invent members
- [ ] 3. Model — classes, inheritance, cardinalities, discriminators
- [ ] 4. Draft mermaid — linked nodes + linked edge labels
- [ ] 5. Verify — anchors, href resolution, line numbers, diagram size
```

### Step 1 — Scope

- One **bounded context** per diagram; split when unreadable.
- Confirm output path with the user when unclear; otherwise pick or create under the repo's design-doc area.
- When extending an existing file, match its heading structure and href depth.

### Step 2 — Read source

Read actual type definitions. Typical locations by stack:

| Stack hint | Where to look |
| --- | --- |
| DDD / .NET | `*Domain*`, `Entities/`, `*DbContext*` |
| Node / TS | `models/`, `entities/`, `*.entity.ts`, Prisma schema |
| Java | `domain/`, `model/`, JPA `@Entity` classes |
| Python | `models.py`, SQLAlchemy models, dataclasses |

For many-to-many or implicit join tables, read ORM configuration or schema files.

### Step 3 — Model

Capture:

- **Types** in scope (classes, interfaces, enums as nodes when useful)
- **Inheritance** — bases and derived types (`<|--`)
- **Composition / aggregation** — owned collections (`*--`, `o--`)
- **Associations** — FK references, optional/required cardinalities
- **Discriminators** — enum, union tag, or single-table inheritance column

Use UML-style multiplicities: `"1"`, `"0..*"`, `"0..1"`.

### Step 4 — Draft Mermaid

Skeleton (replace `{prefix}`, `{logicalPath}`, `{line}`):

````markdown
# {Topic}

```mermaid
classDiagram
    direction TB

    class Example["<a href='{prefix}{logicalPath}#L{line}'>Example</a>"] {
        +Id id
        +Name name
    }

    Example "1" *-- "0..*" Child : <a href='{prefix}{logicalPath}#L{line}'>children</a>
```
````

### Step 5 — Verify

- [ ] Each `class` node uses `["<a href='...'>TypeName</a>"]`
- [ ] Each labeled relationship uses `: <a href='...'>MemberOrLabel</a>`
- [ ] Hrefs resolve from the output `.md` file location
- [ ] `#L` anchors match current source lines (re-read file if needed)
- [ ] No invented properties or relationships
- [ ] Run project markdown linter if one exists (e.g. `markdownlint-cli`)

## Mermaid conventions

| Element | Syntax |
| --- | --- |
| Diagram type | `classDiagram` (default for type design); use `flowchart` only if user asks for non-class views |
| Layout | `direction TB` unless horizontal layout aids readability |
| Generics | Mermaid tilde form: `List~Item~`, `ICollection~Order~` |
| Abstract | `<<abstract>>`, `<<interface>>`, or `<<enumeration>>` in class body |
| Join / link table | `<<join>>` in body; link href to mapping/schema line |
| Visibility | `+` / `#` / `-` when showing members; omit minor members on large types |
| Section title | `# {Topic}` above the fenced block |

**Include in class bodies:** identifiers, FK fields, key navigations, status/type fields, important collections.

**Omit unless relevant:** audit metadata, serialization attributes, private helpers, every scalar on large types.

**Same type in multiple diagrams:** trim properties to what that diagram needs; keep hrefs valid.

## Relationship patterns

```text
Parent "1" *-- "0..*" Child : <a href='...'>collectionNav</a>     %% composition
Parent "1" o-- "0..*" Child : <a href='...'>collectionNav</a>     %% aggregation
Parent "0..*" --> "1" Target : <a href='...'>referenceNav</a>    %% association
Parent "1" -- "0..1" Target : <a href='...'>optionalForeignKey</a>
Base <|-- Derived                                                  %% inheritance (no label OK)
Source --> Target : <a href='...'>discriminator</a> = Value    %% enum / tagged union
```

## Common mistakes

| Wrong | Right |
| --- | --- |
| `class Order["Order"]` | `class Order["<a href='.../Order.cs#L12'>Order</a>"]` |
| `Order *-- LineItem : Items` | `... : <a href='.../Order.cs#L40'>Items</a>` |
| `href='..\..\src\...'` | forward slashes; compute `../` from host `.md` depth |
| Repo-root path without prefix in nested doc | Add `../` prefix so click works from host file |
| Link without `#L` when targeting one member | Add `#L{line}` on that member |
| One diagram for entire codebase | Split by module, bounded context, or feature |
| Copying paths from another project | Re-discover paths in **current** repo |

## Minimal portable example

Host file: `docs/design/commerce.md` (one level below root → prefix `../`).

Logical paths from root: `src/orders/Order.ts`, `src/orders/LineItem.ts`.

```mermaid
classDiagram
    direction TB

    class Order["<a href='../src/orders/Order.ts#L8'>Order</a>"] {
        +string id
        +string customerId
    }

    class LineItem["<a href='../src/orders/LineItem.ts#L5'>LineItem</a>"] {
        +string orderId
        +int quantity
    }

    Order "1" *-- "0..*" LineItem : <a href='../src/orders/Order.ts#L15'>items</a>
```

When the user @-mentions an existing diagram in the repo, treat it as the **local style reference** for path depth, property density, and section layout — without hardcoding that project's paths into future repos.
