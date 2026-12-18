<p align="center"><img src="assets/social.png" alt="seerr-issue-helper: fixes the movie and series problems your users report in Seerr" width="720"></p>

# seerr-issue-helper for Unraid

Unraid template for seerr-issue-helper: it reads the issues users report in Seerr, sorts them with a local AI model
(Ollama) and fixes what it can on its own, such as language or quality wishes and faulty files. The code lives in a
separate private repository; this one holds only the template Unraid needs.

- `templates/seerr-issue-helper.xml`: the container template. It holds no addresses and no API keys; in Unraid's form
  you fill in only the Discord webhook URL.
- `icons/seerr-issue-helper.png`: the container icon

The helper reads its addresses and API keys from a folder that a separate tool writes and the template mounts
read-only.

<p align="center"><img src="icons/seerr-issue-helper.png" alt="Container icon" width="96">&nbsp;&nbsp;&nbsp;<img src="assets/avatar.png" alt="Avatar" width="96"></p>
<p align="center"><sub>Container icon in Unraid · avatar for its Discord messages</sub></p>
