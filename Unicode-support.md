Unicode support is required in several parts of the project, that includes characters properties recognition (`QChar`), string normalization and case folding (`QString`), URL from and to ACE/Puny encoding (`QUrl`), fonts loading based on scripts (`QFontDatabase`) , text shaping (`QTextEngine`, `QTextlayout` and bundled Harfbuzz), locales (`QLocale`) and UTF-8/UTF-16/UTF-32 text codecs (`QTextCodec`).

Fonts loader currently support Unicode v15.0 however the text shaper (Harfbuzz) supports only up to v5.0 lacking support for some line, grapheme, word and sentence break categories introduced in later versions of the standard. Locales data is based on CLDR v43.1. All other use [ICU](http://site.icu-project.org/) for manipulating and obtaining properties of characters.

If you want to test and possibly improve the Unicode support having the right fonts is essential. Installing [GNU Unifont Glyphs](https://ftp.gnu.org/gnu/unifont/) on your system will ensure most of the required glyphs will be loaded and rendered. [Unicode Common Locale Data Repository](https://unicode.org/Public/cldr/) provides data you can test any modifications you make and verify they are correct.

References:
* https://home.unicode.org/
* https://www.iana.org/assignments/character-sets/character-sets.xhtml
* https://www.iana.org/assignments/ianacharset-mib/ianacharset-mib
* https://unicode.org/iso15924/iso15924-codes.html
* https://docs.microsoft.com/en-us/typography/opentype/spec/scripttags
* https://docs.google.com/spreadsheets/d/1Y90M0Ie3MUJ6UVCRDOypOtijlMDLNNyyLk36T6iMu0o
* https://withblue.ink/2019/03/11/why-you-need-to-normalize-unicode-strings.html
* http://www.alphabettes.org/buginese-script/
* https://www.omniglot.com/