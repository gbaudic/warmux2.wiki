Since WarMUX version 0.7, WarMUX speaks Unicode (using UTF-8 encoding) and uses TTF font! So you can use Chinese, Slovak, or other language anywhere ;-) And for a long time, WarMUX has been using gettext, a great tool to translate the game: it allows anyone to translate WarMUX without reading the source code.

## Tasks relative to i18n / l10n

(i18n: internationalization, l10n: localization)

You are already a translator and want to check translation status ? You are new and want to contribute to the project translation ? Check these pages:

  *  [Translation status](https://github.com/gbaudic/warmux2/trunk/po/)
  *  [Bidirectional text rendering](https://web.archive.org/web/20120513123150/https://gna.org/task/index.php?func=detailitem&item_id=2783)
    
## Gettext


Gettext is a great tool to easily translate any project without having to read the code. It uses ".po" files which are compiled into ".mo" files so that the game loads them quickly. The compiled files are copied to `/usr/share/locale/<language>/LC_MESSAGES/warmux.mo`.

You can use one of our po files (see our po/ subdirectory), or, better, `po/warmux.pot` if you have downloaded source code.

To edit a ".po" file, you can use any classic text editor (vi / emacs for example), in spite of some editors having problems with UTF-8. But some tools are dedicated to this task like poedit or KBabel.

## Software to translate the game


  *  **poedit**
    Screenshot of poedit with spanish translation
    [See poedit website (poedit.net)](http://www.poedit.net/)
    Tip for poedit: use ALT+up/down to move into strings.
  *  **KBabel**
    Another interesting tool is KBabel.
    [See KBabel website](http://i18n.kde.org/tools/kbabel/)


## List of WarMUX translations


1.   bg: 293 translated, 66 fuzzy, 82 untranslated.
1.   bs: 161 translated, 118 fuzzy, 162 untranslated.
1.   ca: 251 translated, 94 fuzzy, 96 untranslated.
1.   cpf: 173 translated, 116 fuzzy, 152 untranslated.
1.   cs: 235 translated, 109 fuzzy, 97 untranslated.
1.   da: 253 translated, 95 fuzzy, 93 untranslated.
1.   de: 441 translated messages.
1.   el: 293 translated, 66 fuzzy, 82 untranslated.
1.   eo: 245 translated, 98 fuzzy, 98 untranslated.
1.   es: 292 translated, 66 fuzzy, 83 untranslated.
1.   et: 251 translated, 95 fuzzy, 95 untranslated.
1.   fa: 166 translated, 112 fuzzy, 163 untranslated.
1.   fi: 441 translated messages.
1.   fr: 441 translated messages.
1.   gl: 441 translated messages.
1.   he: 173 translated, 112 fuzzy, 156 untranslated.
1.   hu: 248 translated, 97 fuzzy, 96 untranslated.
1.   it: 295 translated, 66 fuzzy, 80 untranslated.
1.   ja_JP: 293 translated, 67 fuzzy, 81 untranslated.
1.   kw: 253 translated, 95 fuzzy, 93 untranslated.
1.   lv: 146 translated, 124 fuzzy, 171 untranslated.
1.   nb: 214 translated, 99 fuzzy, 128 untranslated.
1.   nl: 292 translated, 66 fuzzy, 83 untranslated.
1.   nn: 291 translated, 66 fuzzy, 84 untranslated.
1.   pl: 438 translated, 3 fuzzy.
1.   pt: 284 translated, 68 fuzzy, 89 untranslated.
1.   pt_BR: 292 translated, 66 fuzzy, 83 untranslated.
1.   ro: 284 translated, 73 fuzzy, 84 untranslated.
1.   ru: 275 translated, 83 fuzzy, 83 untranslated.
1.   sk: 290 translated, 66 fuzzy, 85 untranslated.
1.   sl: 308 translated, 53 fuzzy, 80 untranslated.
1.   sv: 283 translated, 69 fuzzy, 89 untranslated.
1.   tr: 84 translated, 119 fuzzy, 238 untranslated.
1.   ua: 344 translated, 14 fuzzy, 83 untranslated.
1.   zh_CN: 441 translated messages.
1.   zh_TW: 253 translated, 95 fuzzy, 93 untranslated.

Get translators name in our authors list. This list may be out of date, check on this page which languages are currently supported.

## Run WarMUX on a specific language


You can test a language using following command:

    LANGUAGE=<language code> warmux

Example given:

    LANGUAGE=pl warmux # Run WarMUX in polish

## Send us your translation


After having created/updated the .po file, please open a pull request with the updated .po file.