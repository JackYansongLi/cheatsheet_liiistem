# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a LaTeX project that generates a keyboard shortcuts cheatsheet for the Liii STEM editor (https://liiistem.cn/). The cheatsheet documents keyboard shortcuts and their equivalent LaTeX commands for mathematical notation.

## Build Commands

To compile the LaTeX document to PDF:

```bash
pdflatex main.tex
```

Or use latexmk for automatic compilation (recommended):

```bash
latexmk -pdf main.tex
```

To clean auxiliary files:

```bash
latexmk -c
```

## Project Structure

- `main.tex` - Main LaTeX document that defines the three-column table structure and includes all sections
- `preamble.tex` - LaTeX preamble with package imports, custom commands, and styling
- `docs/` - Directory containing individual LaTeX files for different mathematical categories, each adding rows to the main table

## Key LaTeX Packages Used

- `geometry` - Page layout (A4, 1cm margins)
- `xcolor` - Color support
- `pgfpages` - 2-on-1 layout (two pages per A4 sheet, landscape)
- `fontawesome5` - Icon fonts (Windows, Mac, Linux logos)
- `booktabs`, `makecell`, `xltabular` - Advanced table formatting with page breaks
- `menukeys` - Keyboard shortcut display with OS-specific formatting
- `hyperref` - Hyperlinks
- `amsmath`, `amssymb`, `amsfonts`, `amsthm` - Math typesetting

## Document Architecture

The document uses a single `xltabular` table that spans multiple pages:
- Column 1: Windows/Linux shortcuts (uses `\setmenukeyswin`)
- Column 2: Mac shortcuts (uses `\setmenukeysmac`)
- Column 3: Equivalent LaTeX commands and rendered output

### Platform-Specific Key Display

The `menukeys` package is configured for OS-specific key styling:
- `\setmenukeyswin` - Windows-style key display
- `\setmenukeysmac` - Mac-style key display

These are applied per-column in the table preamble via `>{\setmenukeyswin}c` and `>{\setmenukeysmac}c`.

### Row Formatting Pattern

Each row in the docs files follows this pattern:

```latex
\makecell{%
    \keys{shortcut}} &

\makecell{%
    \keys{shortcut}} &
$output$ (\tex{command})
\\*
\midrule
```

Note: `\makecell` from the `makecell` package is used in columns 1 and 2 to allow multi-line shortcuts. The `\\*` prevents page breaks between rows.

### Section Headers

Section headers are created as table rows with:
```latex
\makecell{\textbf{Section Name}} \\
\midrule
```

## Custom Commands

- `\tex{command}` - Displays a LaTeX command with backslash in monospaced font
- `\inputrow{win-keys}{mac-keys}{csname}{context}` - Used for consistent formatting (defined in preamble but rarely used in practice)

## Conventions

- Shortcuts without `+` between keys mean press in sequence
- Shortcuts with `+` between modifier keys (ctrl, shift, alt, option, cmd) mean hold the modifier while pressing the next key
- `\keys{tab}` variants cycle through related symbols (e.g., `\keys{v tab}` → psi, `\keys{v tab tab}` → Psi)
- Capital letters are distinguished from lowercase (use `\keys{\shift j}` instead of `\keys{J}`)

## Output Format

The document produces a landscape PDF with two pages per sheet (2-on-1 layout), designed for printing as a compact reference guide.
