```
/
```
Display a list of supported locales.
***
```
/?action=activation
```
Display files complete and ready to be activated.
***
```
/?action=api&file=FILEID
```
Display a list of strings available in *FILEID*. For each string is available a link to a JSON record of all available translations. Add ```&callback=FUNCTION``` to use a callback function.
***
```
/?action=count
```
Display number of untranslated strings for each locale. Add ```&json``` to get data in JSON format.
***
```
/?action=coverage&LOCALES_ARRAY
```
Percentage of the l10n user base covered by requested locales. Example URL: ```?action=coverage&locales[]=it&locales[]=fr``` to get the coverage of French and Italian.
***
```
/?action=errors
```
Display errors for all supported files.
***
```
?action=listlocales&website=SITEID&file=FILEID&json
```
List of supported locale for a specific *FILEID* in JSON format.
***
```
?action=listlocales&project=PROJECTID&json
```
List of supported locale for a specific *PROJECTID* in JSON format. Available projects: locamotion, marketplacebadge, slogans, snippets, snippets_main.
***
```
/?action=listpages
```
List of supported websites and pages. Add ```&website=XXX``` to display only pages for a specific website (e.g. ```&website=0``` to display only pages for mozilla.org. Add ```&json``` to get data in JSON format.
***
```
/?action=optin&locale=LOCALEID
```
Display the list of optional pages available on mozilla.org, if they have been already requested for this locale or a link to file a bug on Bugzilla to request them.
***
```
/?action=snippets&locale=LOCALEID
```
Display all snippets in JSON format for this locale.
***
```
/?action=translate&file=FILEID
```
Display a page with all available translations of *FILEID*. Add ```&json``` to get data in JSON format.
***
```
/?locale=LOCALEID
```
Display status of locale with code *LOCALEID*. Add ```&json``` to get data in JSON format.
***
```
/?website=SITEID&file=FILEID
```
Display global status of *FILEID*. Add ```&json``` to get data in JSON format, ```&json&locale=XXX``` to get only data for a specific locale.