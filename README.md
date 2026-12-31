# GovStack Building Block Template

The starting point for a GovStack Building Block specification. Create a repository from this template, replace every `<placeholder>`, and delete the guidance comments before publication.

The rules this template follows are set in two publications:

- [GovStack Process](https://github.com/GovStackWorkingGroup/govstack-process): repository layout, `metadata.yml`, `authors.yml`, `toc.yml`, compilation and releases.
- [Specification Framework](https://github.com/GovStackWorkingGroup/specification-framework): how to write the introduction, the functionalities, the core and extensions, and the requirements.

## Repository structure

```sh
.
├── .github
│   ├── CODEOWNERS                       # the Editorial Committee approves changes to metadata.yml
│   ├── ISSUE_TEMPLATE
│   ├── pull_request_template.md
│   └── workflows
│       └── compile.yml                  # checks every pull request with the GovStack compiler
├── ADR                                  # decision records of the Working Group
├── assets                               # images and other files the pages use
├── introduction
│   ├── purpose.md                       # the value of the Building Block and its capabilities
│   ├── scope.md                         # what the specification covers, and what conforms to it
│   ├── technical_overview.md            # market assessment, functionalities, core and extensions
│   ├── references.md
│   └── terminology.yml
├── modules
│   ├── core
│   │   ├── introduction.md              # what every conformant solution guarantees
│   │   └── functionalities
│   │       └── functionality-name.md    # conformance: CORE
│   └── extensions
│       └── extension-name               # the folder name is the id of the extension
│           ├── introduction.md          # declares the extension: id, status, title, description
│           └── functionalities
│               └── extension-functionality-name.md   # conformance: EXTENSION, extension: extension-name
├── resources
│   ├── api                              # the OpenAPI description of the Building Block's service APIs
│   └── test                             # test harnesses and examples
├── authors.yml
├── metadata.yml
├── toc.yml
├── CHANGELOG.md
├── RELEASE_NOTES.md
├── LICENSE
└── README.md
```

## Writing a specification

1. **Fill in `metadata.yml`:** the name, the publication identifier, the owner group and the version, and the capabilities named in `introduction/purpose.md`.
2. **Write the introduction:** `purpose.md`, `scope.md` and `technical_overview.md`. Each file explains in comments what goes in it.
3. **Write one functionality file per functionality** in the `functionalities/` folder of its module. Each file carries its requirements in its front matter, and its description, workflows and data structures in its body.
4. **Sort the functionalities into the core and extensions.** The core is what every conformant solution meets; an extension is a set of functionalities a solution may claim in addition to the core. See *Modules and Functionalities*, *Deciding the core and the extensions* in the Specification Framework.
5. **List every page in `toc.yml`,** with the core first under `modules`, then each extension, each opening with its `introduction.md`.

## The core and extensions

A functionality states its module twice: by the folder its file sits in, and by its `conformance` and `extension` fields. The two must agree, or the specification fails to compile.

| Module | Folder | Fields of each functionality file |
|---|---|---|
| Core | `modules/core/functionalities/` | `conformance: CORE` |
| Extension | `modules/extensions/<id>/functionalities/` | `conformance: EXTENSION`, `extension: <id>` |

Each extension is declared in the front matter of its `introduction.md`:

- `id`: in `kebab-case`, the same as the name of its folder. It is permanent once the extension is accepted: never changed, never reused.
- `status`: `DRAFT`, `CANDIDATE`, `ACCEPTED`, `PUBLISHED`, `DEPRECATED` or `WITHDRAWN`, as for a requirement. Only a `PUBLISHED` extension can be claimed.
- `title`, `description`, and optionally `role`, `reference_architecture` and `requires`.

The core has no id and no status.

To use the example extension, rename `extension-name` to the id of your extension, in the folder, the `id` field, the `extension` field of its functionality files and `toc.yml`. If the specification has no extensions, delete `modules/extensions/` and its entries in `toc.yml`.

## Options

When every software solution must do something but may choose how, write a variation point: a requirement with `select.min` and at least two `options`, each of level `OPTION`. `modules/core/functionalities/functionality-name.md` shows one; delete it if the functionality offers no choice. An option can also be met by claiming an extension, as long as at least `min` options of a core variation point need none. See *Requirements*, *Options* of the Specification Framework.

## Compiling

`.github/workflows/compile.yml` runs the GovStack compiler on every pull request and on every published release. On a pull request it only checks; on a release it also renders the book and records the release. See *Repository and Compilation*, *Compilation and Release* in the Specification Framework.
