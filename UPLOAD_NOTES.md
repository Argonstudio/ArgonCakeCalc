# ArgonCakeCalc: files for manual GitHub upload

Replace these files in the repository root:

- README.md
- README.ru.md
- README.fr.md
- README.de.md
- README.nb.md
- README.es.md
- README.it.md
- README.zh.md
- README.ja.md
- LICENSE
- THIRD_PARTY.md (corrects the stale GPL-3.0-only statement so it agrees with LICENSE and ADDITIONAL_TERMS.md)

Also delete the obsolete provider-specific file `docs/ROBOKASSA.md` from the repository. The updated READMEs no longer link to it.

Before publishing, review `THIRD_PARTY.md`: the current repository wording reportedly identifies the application code as GPL-3.0-only, which conflicts with the custom commercial source-available `LICENSE`. This package does not alter `THIRD_PARTY.md`, because the intended licensing status needs to be confirmed by the copyright holder.
