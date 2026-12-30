# Git learning sandbox

A historical repository created to practice Git. At present, it contains this README; it is not an application.

## A safe experiment

To practise the branch/merge lifecycle without changing this repository, initialise a fresh disposable directory on your own machine:

```bash
mkdir git-sandbox
cd git-sandbox
git init
printf '# experiment\n' > notes.md
git add notes.md
git commit -m "Initial note"
git switch -c practice
printf 'An experiment.\n' >> notes.md
git diff
git status --short
```

Use `git diff` and `git log --oneline --graph --all` to inspect history before merging. Avoid experimenting with destructive history rewriting in repositories shared with other people.
