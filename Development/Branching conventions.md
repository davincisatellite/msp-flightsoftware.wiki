# Branching naming convention

When creating a new branch for development, the name should look like `<category>/<component>[/reference]/<description>`

### Category
For the category, pick one of the following:
* `feature` when adding, removing or generally working on a (new) feature.
* `refactor` when changing/updating code for performance, readability, etc. (e.g. removing useless code, applying improvement)
* `fix` when fixing a bug in already existing code.
* `hotfix` when applying a fast-tracked or emergency fix.
* `test` when working or experimenting with temporary solutions
* `doc` when working on documentation

> [!WARNING]
> Developing for solutions that will be run on the MSP (i.e. making changes to `src/main.c`) should be done in a `test` branch. Only changes to `src/main.c` should be merged into the `master` branch when it concerns changes to the actual functionality of the MSP software.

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

e.g.: `detumple-command`, `checkerboard-pattern-write`

> [!NOTE]
> A branch name cannot contain whitespaces

### Reference (optional)
When there exists an issue that is relevant to your branch, please include the reference number

### Examples
* `feature/bitflip/write-support`
* `fix/adcs/235/detumple-command-flipped-axis`
* `hotfix/antenna/23/remove-deploy-command`
* `doc/eps/explaining-design-decisions`

# How to branch
[git-scm.com: Basic branching and merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)

Create new branch<br>
```bash
git checkout -b <branchname>
``````

Merge branch A into branch B<br>
```bash
git checkout B
```
```bash
git merge A
``````

Delete branch
```bash
git branch -d <branchname>
``````