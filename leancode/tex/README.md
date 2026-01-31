# GroupAction LaTeX Files

Copyright (c) 2026 Frankie Feng-Cheng WANG. All rights reserved.
Repository: https://github.com/FrankieeW/GroupAction

## Directory Structure

This directory contains LaTeX files for two different document types:

### 📄 Report (`report/`)
Academic paper/report using `assignment.cls` document class.

**Contents:**
- `report.tex` - Main report document
- `references.bib` - Bibliography
- `figures/` - Report-specific figures
- `out/` - Build artifacts (PDF, logs, etc.)

**Usage:**
```bash
cd report
latexmk -pdf report.tex
```

### 📊 Presentation (`presentation/`)
Beamer slide presentation using `presentation.cls` document class.

**Contents:**
- `presentation.tex` - Presentation slides
- `figures/` - Presentation-specific figures (shared with report/)

**Usage:**
```bash
cd presentation
latexmk -pdf presentation.tex
```

## Document Classes

### `assignment.cls` (Report)
Custom document class for academic reports with:
- University branding and headers
- Student information fields (ID, email, GitHub)
- Integrated bibliography support
- Code highlighting with minted
- GitHub URL integration

### `presentation.cls` (Presentation)
Custom document class for slide presentations with:
- Beamer-based with custom theme
- Professional color scheme
- Code highlighting blocks
- Theorem/Definition/example blocks
- Speaker information fields

## Resource Directories

### `figures/`
Shared figure directory containing:
- `DUT logo.png` - Delft University logo
- `Imperial_College_London_new_logo.png` - Imperial College logo
- `UoL logo.png` - University of Liverpool logo

### `fonts/`
Reserved for custom fonts (currently empty).

## Build Instructions

### For Report:
```bash
cd report
latexmk -pdf report.tex
# Or: pdflatex report.tex
```

### For Presentation:
```bash
cd presentation
latexmk -pdf presentation.tex
# Or: pdflatex presentation.tex
```

## Clean Build Artifacts

```bash
# Remove build artifacts
cd report
rm -rf out/

cd presentation  
rm -rf out/
```

## File Naming Convention

Following Imperial College London template patterns:

- **Document classes**: `<Purpose>.cls`
  - `assignment.cls` - Academic reports
  - `presentation.cls` - Presentations

- **Template files**: `<document_type>.tex`
  - `report.tex` - Report document
  - `presentation.tex` - Presentation slides

- **Metadata**: Updated in each document's preamble

## Dependencies

All documents use:
- **minted**: Code highlighting (requires `-shell-escape`)
- **beamer**: For presentations
- **amsmath, amssymb, amsthm**: Mathematics
- **hyperref**: Hyperlinks
- **booktabs**: Professional tables

## Troubleshooting

### Minted Errors
If you get "Package minted Error: You must invoke LaTeX with -shell-escape":

```bash
latexmk -pdf -shell-escape report.tex
# Or add to latexmkrc:
$latex = 'pdflatex -shell-escape -synctex=1 %O %S'
```

### Missing Fonts
If custom fonts don't load, check:
1. Font files exist in `fonts/` directory
2. Filenames match class file expectations
3. Font files have proper permissions

### Figure Path Issues
All figures should be referenced as:
```latex
\includegraphics{figures/logo.png}  % Correct
% NOT: \includegraphics{../figures/logo.png}  % Wrong
```

## Inspiration

This structure is based on Imperial College London's LaTeX templates:
https://github.com/ImperialCollegeLondon/imperial_latex_templates

Key patterns adopted:
- Flat root directory with `.cls` files
- Dedicated resource directories (`figures/`, `fonts/`)
- Separate document types (report, presentation)
- Consistent naming conventions
