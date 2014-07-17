## lang_update
Update lang files: adding new strings from reference locales, removing tags, etc.

#### General syntax
```
./scripts/lang_update filename [websiteid] [localecode]
```
#### Examples
```
./scripts/lang_update mozorg/home.lang 0 all
```
One file, all locales. 2nd and 3rd parameters are optional for mozilla.org, element 0 in $sites.

```
./scripts/lang_update mozorg/home.lang 0 fr
```
One file, one locale (French in this case).

```
./scripts/lang_update all 0 fr
```
All files, one locale (French in this case).

```
./scripts/lang_update all 0 all
```
All files, all locales.

## import_locamotion
Import data from Locamotion, using either local or remote.

#### General syntax
```
./scripts/import_locamotion [localecode] [filename] [importtype]
```
#### Examples
```
./scripts/import_locamotion
```
Import all locales, all files, from a local clone specified in ```config/settings.inc.php```.

```
./scripts/import_locamotion it
```
Import all files for *it* from a local clone.

```
./scripts/import_locamotion all mozorg/home.lang
```
Import one file for all locales from a local clone.

```
./scripts/import_locamotion it mozorg/home.lang
```
Import one file for *it* from a local clone

```
./scripts/import_locamotion it mozorg/home.lang remote
```
Import one file for *it* from remote. Remote address is set in ```config/settings.inc.php```.

## import_po
Import a local .po file into a .lang file
#### General syntax
```
./scripts/import_po po_filename lang_filename
```

## mark_active
#### General syntax
```
./scripts/mark_active filename
```
Mark active a file, if completely translated, for all locales. Supports only mozilla.org