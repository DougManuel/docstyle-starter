# docstyle starter

Starter template for [docstyle](https://github.com/DougManuel/docstyle) — CSS-styled Word documents from Quarto.

## Quick start

1. **Install the R package:**
   ```r
   # install.packages("remotes")
   remotes::install_github("DougManuel/docstyle")
   ```

2. **Create your project** (choose one):
   ```bash
   # Option A: Use this template
   quarto use template DougManuel/docstyle-starter

   # Option B: From R
   docstyle::init()
   ```

3. **Render:**
   ```bash
   quarto render template.qmd
   ```

## What's included

| File | Purpose |
|------|---------|
| `_quarto.yml` | Project configuration |
| `styles.css` | Document styling (fonts, margins, colours) |
| `template.qmd` | Sample document |
| `_docstyle/pre-render.R` | Auto-installs the extension before render |
| `_docstyle/post-render.R` | Applies field codes and finalizes after render |
| `.gitignore` | Keeps generated files out of version control |

## Customization

Edit `styles.css` to change fonts, margins, colours, and more. See the [docstyle documentation](https://github.com/DougManuel/docstyle) for available CSS properties.

## Presets

docstyle includes built-in presets for common document types:

```r
docstyle::init(preset = "formal")    # Reports, proposals
docstyle::init(preset = "academic")  # Journal manuscripts
```
