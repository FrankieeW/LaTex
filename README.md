# PACKAGES

A collection of LaTeX packages for mathematical formalization documentation, particularly supporting Lean code presentation with GitHub integration.

## PACKAGES OVERVIEW

| Package | Purpose | Status |
|---------|---------|--------|
| `leancode` | Lean code highlighting with GitHub links | ✅ Ready |
| `presentation` | Imperial beamer template | ✅ Ready |
| `assignment` | Imperial assignment class | ⏳ Planned |

## LEANCODE PACKAGE

**Location:** `tex/presentation/leancode/`

### Features

- Lean 4 syntax highlighting via `minted`
- GitHub URL integration with line-number links
- Inline code and code block environments
- Custom theorem/definition/example environments
- Imperial branding support

### Usage

```latex
\usepackage{../leancode/tex/presentation}
```

### Commands

| Command | Description |
|---------|-------------|
| `\leancodefile[options]{local/path.lean}{github_url}` | Import from file with hyperlinked lines |
| `\leancodeinline{code}` | Inline Lean code |
| `\begin{leancode}...\end{leancode}` | Code block environment |

### Options

- `firstline=N` - Start line
- `lastline=N` - End line
- `firstnumber=N` - Line number offset
- `linenos=true` - Show line numbers

### Example

```latex
\leancodefile[
  firstline=13,
  lastline=21,
  firstnumber=13
]{../lean/GroupAction/Defs.lean}
{https://github.com/FrankieeW/GroupAction/blob/main/lean/GroupAction/Defs.lean}
```

### Required Packages

```latex
\usepackage{minted}      % Code highlighting
\usepackage{xcolor}      % Colors
\usepackage{hyperref}    % Hyperlinks
\usepackage{fontspec}    % Fonts (XeLaTeX)
```

## ASSIGNMENT CLASS

**Location:** `tex/assignment.cls` (to be created)

### Features

- Imperial College London header
- Assignment metadata (title, author, email, GitHub)
- Theorem/proof environments
- Problem environment with framed styling

### Usage

```latex
\documentclass[12pt]{assignment}

\title{Your Title}
\author{Your Name}
\email{you@example.com}
\github{https://github.com/user/repo}
\institute{Department of Mathematics\\Imperial College London}
\course{Course Name}
\lecturer{Lecturer Name}
```

### Custom Commands

| Command | Purpose |
|---------|---------|
| `\title{}` | Assignment title |
| `\author{}` | Student name |
| `\email{}` | Contact email |
| `\github{}` | Repository URL |
| `\institute{}` | Department/institution |
| `\course{}` | Course name |
| `\lecturer{}` | Instructor |

## FILE STRUCTURE

```
LaTex/
├── leancode/
│   └── tex/
│       ├── presentation/          # Lean code package
│       │   ├── leancode.sty       # Main package file
│       │   ├── minted-lexers.py   # Custom lexer config
│       │   └── README.md
│       ├── cls/                   # Document classes
│       │   └── assignment.cls
│       ├── figures/               # Shared figures
│       └── fonts/                 # Custom fonts
├── presentation/                  # Beamer templates (from imperial_latex_templates)
└── README.md                      # This file
```

## COMPILATION

### XeLaTeX Required

All packages require XeLaTeX due to `fontspec`:

```bash
xelatex your_document.tex
```

### Python Prerequisites

For `minted` highlighting:

```bash
pip install pygments
```

## INSTALLATION

### Local (Recommended)

Copy packages to your project:

```latex
\usepackage{../leancode/tex/presentation}
```

### System-wide (Optional)

```bash
# Linux
sudo cp -r leancode/tex/* /usr/share/texmf/tex/latex/

# Update database
texhash
```

## GITHUB INTEGRATION

Each code block can link to GitHub:

```latex
\leancodefile{path/to/file.lean}
  {https://github.com/user/repo/blob/main/path/to/file.lean}
```

Line numbers become clickable links.

## DEVELOPMENT

### Adding New Packages

1. Create `.sty` or `.cls` file
2. Add documentation to this file
3. Update README.md
4. Commit with conventional message

### Testing

```bash
# Test leancode package
cd test
xelatex test_leancode.tex

# Test assignment class
xelatex test_assignment.tex
```

## TROUBLESHOOTING

| Issue | Solution |
|-------|----------|
| `fontspec` error | Use XeLaTeX, not PDFLaTeX |
| `minted` not found | Install Pygments: `pip install pygments` |
| GitHub links broken | Update URL in `\leancodefile` |
| Font not found | Install Imperial fonts or use system fonts |

## REFERENCES

- **leancode inspiration:** https://github.com/PatrickMassot/leanblue
- **minted documentation:** https://github.com/gpoore/minted
- **Imperial templates:** https://github.com/FrankieeW/imperial_latex_templates
