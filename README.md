# AeroLab Open Source Software Catalog

This repository is the public catalog of open-source software maintained by the
AeroLab Research Foundation. Each project has one Markdown file under
`catalog/`. The YAML front matter of that file is the machine-readable record
used by the foundation's website and by downstream packagers.

## Front matter fields

| Field       | Meaning                                                        |
|-------------|----------------------------------------------------------------|
| `title`     | Human-readable project name                                    |
| `slug`      | Stable short identifier used in URLs                           |
| `repo`      | Name of the project repository under the foundation account    |
| `category`  | Broad technical category                                       |
| `stage`     | Lifecycle stage: `concept`, `alpha`, `beta`, `stable`, `archived` |
| `version`   | Version shown for the project on the catalog page              |
| `license`   | SPDX license identifier                                        |
| `maintainer`| Person responsible for release announcements                   |

`STATUS.md` at the repository root is a generated snapshot of the catalog; it is
not part of the per-project front matter.
