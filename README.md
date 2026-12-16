# seerr-issue-helper for Unraid

Unraid template for seerr-issue-helper: it reads the issues users report in Seerr, sorts them with a local AI model
(Ollama) and fixes what it can on its own, such as language or quality wishes and faulty files. The code lives in a
separate private repository; this one holds only the template Unraid needs.

- `templates/seerr-issue-helper.xml`: the container template. Addresses and keys are empty; fill them in Unraid's form.
