# portfolio-assets

Public image mirror for the FH Potsdam portfolio deck (private repo: `moinmoin23/portfolio`).

This repo exists so external collaborators / tools can read image assets without access to the private source repo. It contains the `images/` tree only — no application code.

## Usage

The deck consumes these via raw GitHub URLs of the form:

```
https://raw.githubusercontent.com/moinmoin23/portfolio-assets/main/images/<path>
```

…driven by an `MK_IMAGE_BASE` setting in the deck's `index.html`.

## What's not here

Source-only assets that the deck doesn't load are excluded: `*.mov`, `*.psd`, `*.tiff`. Those live in the private source repo only.
