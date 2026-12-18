# Spring 2027 workshop posters

 The `_openfonts` version uses free fonts under the SIL Open Font License, so it looks the same on any system once the fonts are installed.

## Fonts

| Used for | Font | Download |
|---|---|---|
| Headline, small labels | Barlow Condensed (Black, SemiBold) | [Fontsource](https://fontsource.org/fonts/barlow-condensed) · [GitHub (author)](https://github.com/jpt/barlow) · [tribby.com](https://tribby.com/fonts/barlow/) |
| Handwritten "want to" | Caveat (Bold) | [Fontsource](https://fontsource.org/fonts/caveat) · [GitHub (source)](https://github.com/googlefonts/caveat) |
| Band text, button, URL | Figtree (SemiBold, Bold) | [Fontsource](https://fontsource.org/fonts/figtree) · [GitHub (author)](https://github.com/erikdkennedy/figtree) |

Install the `.ttf` or `.otf` files as usual for your system, then restart Inkscape.

## Exporting for print

Export a PDF with the text converted to paths, so the print shop doesn't need the fonts:

```bash
inkscape fancy_poster_spring27_openfonts.svg --export-type=pdf --export-text-to-path \
  --export-filename=fancy_poster_spring27_openfonts.pdf
```

In the Inkscape GUI: *File → Save a Copy… → PDF*, then choose *Convert text to paths*.

The word cloud is an embedded PNG. It uses the word weights from [`../wordcloud/cr-wordcloud.py`](../wordcloud/cr-wordcloud.py), recoloured with colours from the CodeRefinery logo.
