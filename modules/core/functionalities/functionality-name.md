---
title: functionality name
description: |
   <description from the business PoV>
realises: [] # ids of capabilities declared in metadata.yml. At least one
conformance: CORE # Options: [CORE, EXTENSION]. CORE: every conformant solution meets it, and the file sits in modules/core/functionalities/. EXTENSION: only solutions that claim its extension, and the file sits in modules/extensions/<id>/functionalities/
extension: # id of the extension, as declared in modules/extensions/<id>/introduction.md. Only when conformance is EXTENSION. Must agree with the folder this file sits in, or the specification fails to compile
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
  # A variation point: a requirement a software solution meets by meeting at least select.min of its options. It has no interaction, api_operation_id or test. Delete it if the functionality offers no choice. See the Specification Framework, chapter "Requirements", section "Options"
  - id: # as above
    status: DRAFT
    level: REQUIRED # [RECOMMENDED, REQUIRED]
    observability: # [OBSERVABLE, AUDITABLE]
    mutability: EXTENSIBLE # an extending specification can narrow the choice only when it is EXTENSIBLE
    statement: <The choice, and how many options a software solution meets, in a single sentence.>
    select:
      min: 1 # how many options a software solution meets, from 1 to the number of options. In the core, every option may have an extension: a software solution then claims at least this many of them
    options: # at least two
      - id: # assigned when the option is ACCEPTED: the id of the variation point, a full stop and the option's own number, such as '30.1'. Never reused
        key: <option-key> # only when the option is named elsewhere, such as in a conformance declaration. Lowercase, unique across options and extensions, never changed once published
        status: DRAFT # its own, as for a requirement. Only PUBLISHED options count towards min
        level: OPTION
        observability: # [OBSERVABLE, AUDITABLE]
        interaction: # optional, as above
        statement: <What the software solution does when it meets this option, in a single sentence.>
        api_operation_id:
        test:
      - id:
        key: <another-option-key>
        status: DRAFT
        level: OPTION
        observability: # [OBSERVABLE, AUDITABLE]
        extension: # id of an extension, only when the option is met by claiming it. Use one when the option brings requirements of its own, and write them in the extension. Then delete interaction, api_operation_id and test
        interaction: # optional
        statement: <What the software solution does when it meets this option, in a single sentence.>
        api_operation_id:
        test:
---

<!-- Here goes the description and rendering of the functionality that goes into the technical sections. The front-matter title is the only top-level heading: sections use ##, and sub-sections, such as a component within the functionality, use ### -->
## Workflows

## Data structure
