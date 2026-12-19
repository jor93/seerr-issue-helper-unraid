# Solvarr

**Solves the issues your users report in Seerr by itself, with a local LLM, so you don't have to.**

![Solvarr: solves your users' Seerr issues by itself](assets/solvarr.png)

## What it does

Solvarr reads the issues your users report in Seerr and sorts them with a local LLM. It fixes what it can on its own,
such as language or quality wishes and faulty files. The code lives in a separate private repository; this one holds
only the template Unraid needs.

## Install

`templates/solvarr.xml` is the container template. It holds no addresses and no API keys: Solvarr reads them from a
folder that a separate tool writes and the template mounts read-only. In Unraid's form you fill in only the Discord
webhook URL.

<p align="center"><img src="icons/solvarr.png" alt="Container icon" width="96">&nbsp;&nbsp;&nbsp;<img src="assets/avatar.png" alt="Avatar" width="96"></p>
<p align="center"><sub>Container icon in Unraid · avatar for its Discord messages</sub></p>

`solvarr`
