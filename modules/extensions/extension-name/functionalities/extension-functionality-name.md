---
title: extension functionality name
description: |
   <description from the business PoV>
realises: [] # ids of capabilities declared in metadata.yml. At least one
conformance: EXTENSION # Options: [CORE, EXTENSION]. CORE: every conformant solution meets it, and the file sits in modules/core/functionalities/. EXTENSION: only solutions that claim its extension, and the file sits in modules/extensions/<id>/functionalities/
extension: extension-name # id of the extension, as declared in modules/extensions/<id>/introduction.md. Only when conformance is EXTENSION. Must agree with the folder this file sits in, or the specification fails to compile
requirements:
  - id: # assigned when the requirement is ACCEPTED: the next free number, never reused. Empty while DRAFT or CANDIDATE
    status: DRAFT # [DRAFT, WITHDRAWN, CANDIDATE, ACCEPTED, PUBLISHED, DEPRECATED]
    level: RECOMMENDED # [RECOMMENDED, REQUIRED]. OPTION only for an option, under options
    observability: # [OBSERVABLE, AUDITABLE]. OBSERVABLE when left empty. For AUDITABLE, list in documentation the evidence a vendor produces
    mutability: # [IMMUTABLE, EXTENSIBLE, REPLACEABLE, INAPPLICABLE]
    interaction: # optional: fill it in when it is known and useful, for example to write test cases. Leave it empty rather than guess. [SERVICE_API, CONSUMED_API, PROTOCOL, EVENT, USER_INTERFACE, DEVICE, FILE, INTERNAL]. Where the requirement is exercised: across which boundary, or at none
    contract: # where the contract is defined, when it is defined elsewhere. With interaction CONSUMED_API, PROTOCOL, DEVICE or FILE, required when not defined in this specification
    statement: <The requirement statement is a single sentence that describes the requirement in a clear and concise manner.>
    documentation: >
      This is the text description of the requirement and can span multiple
      lines and even contain *markdown* _formatting_.
    api_operation_id: # operation in resources/api/. Required when interaction is SERVICE_API
    test: 
  # If software solutions that claim the extension choose between options, add a variation point, as in modules/core/functionalities/functionality-name.md. It binds only software solutions that claim the extension
---

<!-- Here goes the description and rendering of the functionality that goes into the technical sections. The front-matter title is the only top-level heading: sections use ##, and sub-sections, such as a component within the functionality, use ### -->
## Workflows

## Data structure
