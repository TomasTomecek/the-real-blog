# Fonts

The site serves its fonts from here, so a page makes no request to a font
service. They are the variable woff2 files that Google Fonts serves, in the
`latin` and `latin-ext` subsets (the latter has the Czech and Slovak letters).
The `@font-face` rules are in `assets/css/fonts.css`.

| Font | Used for | License |
|---|---|---|
| Literata | text | [SIL OFL 1.1](licenses/Literata-OFL.txt) |
| Roboto Slab | titles and headings | [Apache 2.0](licenses/RobotoSlab-Apache-2.0.txt) |
| JetBrains Mono | code, dates, navigation | [SIL OFL 1.1](licenses/JetBrainsMono-OFL.txt) |
| IBM Plex Sans | sections an agent wrote itself (`.agent-part`) | [SIL OFL 1.1](licenses/IBMPlexSans-OFL.txt) |
