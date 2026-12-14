<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
  <img src="docs/assets/banner-dark.svg" alt="VCC cohorts. Your projects, public and private, wired to your profile." width="100%">
</picture>

<p align="center">
  <code>status: setting up</code> &nbsp;.&nbsp; <code>0 cohorts</code> &nbsp;.&nbsp; <a href="https://github.com/indicaindependent/vcc"><code>VCC hub</code></a> &nbsp;.&nbsp; <code>VCC on discord</code>
</p>

## What a cohort is

A **cohort** is a VCC member who builds in the VCC workspace. Each cohort has a profile, and each of their
projects gets two homes on GitHub:

| Copy | Where | Who can see it | What's in it |
|---|---|---|---|
| Private | its own private repository | the cohort (and VCC admins) | everything, unsanitized, synced as they build |
| Public | `cohorts/<username>/<project>/` in this repository | everyone | a sanitized snapshot, only for projects the cohort has switched to public |

Projects are private by default. Nothing appears here until its cohort makes it public.

## How the mirror works

1. A cohort builds a project. Its private repository stays in sync as they work.
2. When the cohort switches the project to public, the mirror takes a fresh snapshot of the private repository,
   sanitizes it (below) and commits it to `cohorts/<username>/<project>/`.
3. Switching it back to private removes the public copy on the next run.

The public copy is always a new snapshot. Private history is never copied here, so something removed from the
private repository can't resurface through an old commit.

## Sanitization policy

Before anything is published, the mirror removes:

- environment files (`.env*`) and anything named `*.local`
- secrets, keys and tokens, found by pattern and by an entropy scan
- email addresses and phone numbers
- seed data from the project's database
- internal platform identifiers, such as app ids

**If it finds a secret, it publishes nothing.** That project's mirror stops and the cohort is told what was
found and where, so they can rotate it and fix the source. The mirror never "cleans and continues" past a secret.

## Layout

```
cohorts/
  <username>/
    README.md          the cohort's page, linked from their profile
    <project>/         sanitized public snapshot of one project
```

## Status

This repository is being set up. The automated mirror is not live yet, and there are no cohorts here yet.

```
VCC // ship it again.
```

---

<sub>Each project keeps its own licence, shown in its folder. Not affiliated with Discord or Base44; their names
only say what our tools work with. Maintained by <a href="https://github.com/indicaindependent">Indica Independent Media</a>.</sub>
