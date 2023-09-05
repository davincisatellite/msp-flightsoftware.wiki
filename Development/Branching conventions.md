# Branching naming convention

When creating a new branch for development, the name should look like `<category>/<component>[/reference]:`

### Category
For the category, pick one of the following:
* `feature` when adding, removing or generally working on a (new) feature.
* `<TBD>` when changing/updating code for performance, readability, etc. (e.g. removing useless code, applying improvement)
* `fix` when fixing a bug in already existing code.
* `hotfix` when applying a fast-tracked or emergency fix.
* `test` when working or experimenting with temporary solutions
* `doc` when working on documentation

### Component
Include the relevant component, e.g.:
* `eps`
* `adcs`
* `antenna`
* `bitflip`
* `dice`
* `<TBD> general?` (when working on general obc functionallity, e.g. state machine)

### Desciption
Include a short description of what you are working on

e.g.: `Add detumple command`, `Add support for checkerboard pattern`

### Reference (optional)
When there exists an issue that is relevant to your branch, please include the reference number

### Examples
* `feature/bitflip: Add write support`
* `fix/adcs/235: Add detumple command`
* `hotfix/antenna/23: Remove deploy command`
* `doc/eps: Explained design decisions`