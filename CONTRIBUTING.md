# How we work together

## The rules

1. **Never push to `main`.** All work goes on your own branch and gets in through a pull request (PR).
2. **Only Chinaza merges.**
3. **Only edit files you own.** Owners are listed in the [README](README.md#folder-structure). Need a change in someone else's file? Ask them.
4. **Keep PRs small.** One class or one feature. Open one as soon as a piece works; don't save up a week of code.
5. **`main` must always run.** Run `python -m pytest` before you open a PR. If your PR breaks something, fix it before it is merged.
6. **Game rules live only in `oware/core/`.** The CLI, API, AI and React app never re-implement them.
7. **Use classes.** If your code is mostly loose functions, ask in the group.
8. **Write your own code.** Use AI and Google to understand ideas, then write it yourself. You should be able to explain every line you submit.

## Branch names

`what-you-are-doing`, in lowercase with dashes:

- `board-sowing`
- `easy-ai`
- `pit-component`

Make a new branch for each piece of work. Once it is merged, stop using it.

## Every time you start something new

```
git switch main
git pull
git switch -c what-you-are-doing
```

## Saving and sharing your work

```
git status
git add path/to/your_file.py
git commit -m "Add sowing to Board"
git push -u origin yourname/what-you-are-doing
```

Add files by name. `git add .` often picks up files you didn't mean to include.

Then open the repo on GitHub, click **Compare & pull request**, say what you did and how you tested it, and tell Chinaza in the group.

## If your branch is behind `main`

Commit your work first, then:

```
git switch main
git pull
git switch yourname/what-you-are-doing
git merge main
```

If Git reports a conflict and you aren't sure which version is right, stop and ask in the group. Never use `git push --force`.

## Locked after Dec 31

- [docs/class-design.md](docs/class-design.md): board format and the Board, Player and Game classes
- [docs/api-contract.md](docs/api-contract.md): endpoints and JSON

Everyone builds on these two. Changing them in January needs agreement in the group first.

## Dates

| When | What |
|---|---|
| By Dec 31 | Research goes in your file in `docs/` |
| Jan 1–7 | Build |
| Jan 8 | Freeze: bug fixes only |
| Jan 9 | Rehearse |
| Jan 10 | Present |

## First task for everyone

Prove your setup works before Jan 1: clone the repo, make a branch, add your research to your file in `docs/`, push it and open a PR.
