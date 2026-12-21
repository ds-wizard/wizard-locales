# Wizard Locales

*Localization of DSW user interface and mail templates*

[![LICENSE](https://img.shields.io/github/license/ds-wizard/wizard-client-localization)](LICENSE)
[![CII Best Practices](https://bestpractices.coreinfrastructure.org/projects/4975/badge)](https://bestpractices.coreinfrastructure.org/projects/4975)

> [!IMPORTANT]
> This repository is archived and no longer updated. From DSW 5.0 on, translations live in the
> **[DSW Translations Hub](https://ds-wizard.org/translations-hub/)** ([repository](https://github.com/ds-wizard/translations-hub)),
> where you can download them and [contribute](https://github.com/ds-wizard/translations-hub/blob/main/CONTRIBUTING.md).
> The Weblate service at localize.ds-wizard.org has been retired.

Translations for DSW 4.24 to 4.35 stay here, with one branch per version. The `v5.0` branch holds the last state from Weblate, including drafts that are not in the hub.

## Repository Structure

We keep the directory structure as follows:

* `locales/`
  * `<lang-code>/` = directory for a single language
    * `locale.json` = locale metadata file
    * `mail.po` = locale messages (PO) file for mail templates of `mailer`
    * `wizard.po` = locale messages (PO) file for `wizard-client`
    * `README.md` = basic information about locale, contributors and changelog
* `LICENSE` = license text for all locales
* `README.md` = this file
* `mail.pot` = source (POT) file for mail templates messages
* `wizard.pot` = source (POT) file for `wizard-client` messages

Since Wizard 5.0, a locale is uploaded as plain PO files (`wizard.po` for the UI, `mail.po` for mail templates) and its metadata is read from the PO header. `scripts/package.py` produces upload-ready PO files and sets the header fields `Project-Id-Version` (from the POT file, e.g. `dsw-client:5.0.0`), `Language` (`code` from `locale.json`, e.g. `pt-BR`) and `X-Display-Name` (`name` from `locale.json`):

```bash
python scripts/package.py locales/cs -o out/
```

## References and Resources

* [GNU GetText](https://www.gnu.org/software/gettext/manual/index.html)
* [DSW Translations Hub](https://ds-wizard.org/translations-hub/)
* [DS Wizard](https://ds-wizard.org)
* [DSW Registry (Locales)](https://registry.ds-wizard.org/locales)

## License

This project is licensed under the [Creative Commons Attribution 4.0 (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/) - see the [LICENSE](LICENSE) file for more details.
