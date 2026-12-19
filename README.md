# Solvarr for Unraid

**Solves the issues your Plex users report in Seerr by itself, with a local LLM, so you don't have to.**

![Solvarr: fixes the movie and series problems your users report in Seerr](assets/social.png)

## What it does

Solvarr reads the issues your users report in Seerr and sorts them with a local LLM. It fixes what it can on its own,
such as language or quality wishes and faulty files. The code lives in a separate private repository; this one holds
only the template Unraid needs.

## Install

- `templates/seerr-issue-helper.xml`: the container template. Addresses and keys are empty; fill them in Unraid's
  form.
- `icons/seerr-issue-helper.png`: the container icon. Nothing to fill in.

<p align="center"><img src="icons/seerr-issue-helper.png" alt="Container icon" width="96">&nbsp;&nbsp;&nbsp;<img src="assets/avatar.png" alt="Avatar" width="96"></p>
<p align="center"><sub>Container icon in Unraid · avatar for its Discord messages</sub></p>

`seerr-issue-helper-unraid`
