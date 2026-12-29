---
name: document-tools
description: Inspect local PDFs, check figures against reports, and compare or crop existing screenshots. Find available readers and image utilities before writing a script.
---

# Documents and screenshots

Choose a reader that works in the environment where the files are stored.
Read the availability check before starting dependent work.
When checking and using a tool in one command, branch on the result
with `if command -v ...` or `&&`. A separate check followed by an
unconditional invocation still runs an absent program. A native PDF reader may
already supply both page images and text.

When available, Ghostscript can extract text or render a page. Work in a
temporary directory and keep the source files unchanged.

```sh
if command -v gs >/dev/null 2>&1; then
  gs -q -dSAFER -dNOPAUSE -dBATCH -sDEVICE=txtwrite -o report.txt input.pdf &&
  gs -q -dSAFER -dNOPAUSE -dBATCH -sDEVICE=png16m -r144 -dFirstPage=2 -dLastPage=2 -o page.png input.pdf
fi
```

For ImageMagick, check `command -v magick`. Inspect dimensions with
`magick identify image.png`. To examine a detail at native resolution,
use a crop such as `magick image.png -crop 800x500+100+60 +repage detail.png`.

Verify the actual output. Text extraction can preserve a value that
extends past the printed page. Check layout claims against the rendered
page and keep the units, period and source page with each reported figure.
