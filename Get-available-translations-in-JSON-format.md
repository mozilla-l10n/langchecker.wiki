It's possible to use Langchecker to get translations in JSON format for the supported repositories.

## Single File
```
/?action=translate&file=FILEID&json
```
This view returns, in JSON format, all available translations for a specific file. For example, here are [all available translations](https://l10n.mozilla-community.org/~pascalc/langchecker/?website=0&file=download_button.lang&action=translate&json) for `download_buttons.lang`.

## Snippets
```
/?action=snippets&locale=LOCALEID
```
This view was specifically created for snippets: it returns, in JSON format, all strings ever translated for LOCALEID in the [engagement-l10n repository](https://github.com/mozilla-l10n/engagement-l10n/).
