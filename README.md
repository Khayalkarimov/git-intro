![Git workflow](.github/cover.svg)

# Git Intro Project

This exercise follows a change from a feature branch through a pull request and into the main branch.

## Follow the changes

Compare [pull request #1](https://github.com/Khayalkarimov/git-intro/pull/1) and [pull request #2](https://github.com/Khayalkarimov/git-intro/pull/2) using **Files changed**, then inspect the [commit history](https://github.com/Khayalkarimov/git-intro/commits/main/).

| File | Purpose |
| --- | --- |
| [`greeting.txt`](greeting.txt) | Greeting text |
| [`message.txt`](message.txt) | Message text |
| [`improvement.txt`](improvement.txt) | Feature improvement text |
| [`.gitignore`](.gitignore) | Local files excluded from tracking |

## Inspect the history locally

```bash
git log --graph --oneline --all
```

---

**More coursework** · [Unix shell](https://github.com/Khayalkarimov/holbertonschool-unix) · [Jupyter & Python](https://github.com/Khayalkarimov/holbertonschool-intro_jupyter) · [Python foundations](https://github.com/Khayalkarimov/holbertonschool-higher_level_programming)
