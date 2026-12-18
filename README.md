<p align="center"><img src="assets/social.png" alt="seerr-issue-helper: fixes the movie and series problems your users report in Seerr" width="720"></p>

# seerr-issue-helper for Unraid

Unraid template for seerr-issue-helper: it reads the issues users report in Seerr, sorts them with a local AI model
(Ollama) and fixes what it can on its own, such as language or quality wishes and faulty files. The code lives in a
separate private repository; this one holds only the template Unraid needs.

- `templates/seerr-issue-helper.xml`: the container template. It holds no addresses and no API keys; in Unraid's form
  you fill in only the Discord webhook URL.
- `icons/seerr-issue-helper.png`: the container icon

The addresses and keys come from the folder `/mnt/user/appdata/gaia`, which the template mounts read-only as `/gaia`.
gaia-butler creates it and both files in it, owned by root: `gaia.env` (`KEY=VALUE` lines; the helper reads
`SEERR_API_KEY`, `RADARR_API_KEY`, `SONARR_API_KEY` and `OLLAMA_ADDRESS`, a private IPv4 with a port) and
`addresses.json` (`host` and `port` of `seerr`, `radarr` and `sonarr`). The container starts as root just long enough
to read the two files, then switches to `99:100` (`nobody:users`) without capabilities and runs the helper, which
cannot open `gaia.env` itself. The template's Extra Parameters (`--cap-drop=ALL --cap-add=SETUID --cap-add=SETGID
--cap-add=SETPCAP --security-opt=no-new-privileges`) allow that switch and nothing more; leave them as they are.

<p align="center"><img src="icons/seerr-issue-helper.png" alt="Container icon" width="96">&nbsp;&nbsp;&nbsp;<img src="assets/avatar.png" alt="Avatar" width="96"></p>
<p align="center"><sub>Container icon in Unraid · avatar for its Discord messages</sub></p>
