Unicode support is required in several parts of the project, that includes characters properties recognition (`QChar`), fonts loading based on scripts (`QFontDatabase`) and text shaping (`QTextEngine`, `QTextlayout` and Harfbuzz). Characters properties and fonts loader currently support Unicode v12.1 however the text shaper (Harfbuzz) supports only up to v5.0 lacking support for line, grapheme, word and sentence breaks introduced in later versions of the standard.

References:
* https://home.unicode.org/
* https://docs.microsoft.com/en-us/typography/opentype/spec/scripttags
* https://docs.google.com/spreadsheets/d/1Y90M0Ie3MUJ6UVCRDOypOtijlMDLNNyyLk36T6iMu0o (v9.0)
* http://www.alphabettes.org/buginese-script/