---
id: extension-name # kebab-case: lowercase words joined by hyphens. Must be the name of this folder. Permanent once the extension is ACCEPTED
status: DRAFT # [DRAFT, WITHDRAWN, CANDIDATE, ACCEPTED, PUBLISHED, DEPRECATED]. Only a PUBLISHED extension can be claimed
title: <Extension name> # the name used in the Technical Overview, the scope and GovMarket
description: <What a solution claiming it can do that the core alone cannot, in one sentence>
role: <Role>, towards <Role> # optional: the role the Building Block performs through the extension
reference_architecture: <govstack:ra:identifier> # optional: the Domain Reference Architecture that describes the role
requires: [] # ids of other extensions a solution must also claim: the names of their folders under modules/extensions/
---

<!--
How to fill this file: see the Specification Framework, chapter "Functionalities and Extensions", section "Extensions".

The front matter declares the extension. Its id is written in kebab-case, unique in the specification and never reused, and this folder carries the same name: rename both from extension-name, or the specification fails to compile. The status follows the lifecycle of a requirement (ARCH-ADR-5), see the Specification Framework, chapter "Functionalities and Extensions", section "Status of an extension". The core has no id and no status. Every file in functionalities/ next to this one has conformance: EXTENSION and extension: <this folder's name>, or the specification fails to compile.

If the specification has no extensions, delete modules/extensions/ and its entries in toc.yml.

The "Core and extensions" section of introduction/technical_overview.md summarises this page; keep the two consistent.

Replace every <placeholder> and delete every comment before publication. Do not write requirements here.
-->

# <Extension name>

<!-- What a solution that claims the extension can do that the core alone cannot. Write it for a buyer deciding whether to require the extension. -->

<What the extension adds to the core.>

<!-- Why the extension is not core: some conformant products legitimately lack it, it is an obligation towards a domain role that not every deployment has, or it depends on infrastructure that not every deployment has. -->

<Why it is not core.>

<!-- Which combinations of extensions you expect buyers to ask for. -->

<Which solutions are expected to claim it.>

## Functionalities

<!-- One row per file in functionalities/, in the order of toc.yml, with the same title and the description field of the file. Realises names the capabilities the functionality realises, by title, and matches the realises field of the file. -->

| Functionality | Realises | Description |
|---|---|---|
| [\<Functionality name>](functionalities/extension-functionality-name.md) | \<Capability>, \<Capability> | \<One sentence> |
