# Paginel plugins for Orca

The plugin catalog of [Paginel](https://paginel.com) for [Orca](https://onorca.dev), the agent development environment.
This repository holds the **built** plugins and the catalog file `orca-catalog.json`; their source code is not public.

## Paginel Text

Open Word (`.docx`) and Markdown (`.md`) files of your workspace in Paginel, right next to your agents:

- **four views**: Markdown, Web, Edit and PDF;
- **faithful Word saving**: Paginel writes your changes into the original `.docx`, keeping what it does not edit;
- **PDF export** (and PDF/A, Word, Markdown, plain text) through Orca's save dialog;
- a file changed by an agent or by git is reloaded, and Paginel tells you;
- French and English, light and dark, following Orca.

Everything runs on your computer: the plugin is a sandboxed editor **without network** and without access to your other
files. Orca reads and writes the file; ⌘S / Ctrl+S saves. Requires Orca 1.4.248 or later.

### Install

In Orca: **Settings → Plugins → Add marketplace**, URL `https://github.com/paginel/orca-plugins.git`, ref `main`; then
install **Paginel Text**. Or open [this link](https://onorca.dev/plugins/paginel.paginel-text?catalog=https://github.com/paginel/orca-plugins.git)
(it opens Orca on the plugin's page, after asking you to add the catalog). From a terminal:

```sh
orca plugin catalog add paginel/orca-plugins      # Orca asks you to approve the catalog
orca plugin install paginel.paginel-text           # Orca asks you to approve the plugin
```

Orca updates the plugin from this catalog. A `.docx` then opens in Paginel; for a `.md`, pick **Paginel** next to
**Source**.

## License

Free to use, proprietary: see [LICENSE](LICENSE). The third-party components the plugin includes keep their own licenses
(`editor/licences.json` in each plugin).

---

# Les plugins Paginel pour Orca

Le catalogue de plugins de [Paginel](https://paginel.com) pour [Orca](https://onorca.dev), l'environnement de
développement des agents. Ce dépôt contient les plugins **construits** et le catalogue `orca-catalog.json` ; leur code
source n'est pas public.

**Paginel Text** ouvre les fichiers Word (`.docx`) et Markdown (`.md`) de votre dossier de travail dans Paginel, à côté
de vos agents : vues Markdown, Web, Édition et PDF ; enregistrement fidèle dans le `.docx` d'origine ; export PDF (et
PDF/A, Word, Markdown, texte) ; un fichier changé par un agent est relu. Tout se passe sur votre ordinateur : un éditeur
isolé, **sans réseau**, sans accès à vos autres fichiers. Orca 1.4.248 ou plus récent.

**Installer** : dans Orca, **Réglages → Plugins → Add marketplace**, adresse `https://github.com/paginel/orca-plugins.git`,
branche `main`, puis installer **Paginel Text** ; ou les deux commandes ci-dessus. Orca met le plugin à jour depuis ce
catalogue.

**Licence** : gratuit, propriétaire : voir [LICENSE](LICENSE).
