---
aliases:
  - /notes/git-commands-i-always-forget/
title: "Git Commands I Always Forget"
date: 2026-04-25
draft: false
categories:
  - Reference
tags:
  - git
  - cli
  - productivity
description: "A personal cheatsheet of git commands that are too useful to keep googling."
---

These are the commands I reach for constantly but still google every single time.

## Undo the Last Commit (keep changes)

```bash
git reset --soft HEAD~1
```

## Undo the Last Commit (discard changes)

```bash
git reset --hard HEAD~1
```

## Stash Only Untracked Files

```bash
git stash -u
```

## Apply a Specific Commit from Another Branch

```bash
git cherry-pick <commit-hash>
```

## Find Which Commit Introduced a Bug

```bash
git bisect start
git bisect bad          # current commit is broken
git bisect good <hash>  # last known good commit
# git will checkout commits for you to test
git bisect reset        # done
```

## See All Branches (including remote)

```bash
git branch -a
```

## Delete a Remote Branch

```bash
git push origin --delete <branch-name>
```

## Rename the Current Branch

```bash
git branch -m <new-name>
```

## Show Log as a Pretty Graph

```bash
git log --oneline --graph --decorate --all
```

## Search Commit Messages

```bash
git log --grep="fix"
```

## Show Changes Introduced by a Commit

```bash
git show <commit-hash>
```

---

Keeping this here so I stop tabbing to Stack Overflow every five minutes.
