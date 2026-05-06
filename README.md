# KAIST Report / Proposal LaTeX Template

Single-author Korean/English academic report template for KAIST coursework.  
Tested with pdfLaTeX + kotex.

## Quick Start

1. Clone or download this repository.
2. Open `main.tex` and edit the **METADATA** block at the top.
3. Add your content to `sections/` (rename or add files as needed).
4. Run `pdflatex main.tex` twice (first pass generates structure, second pass resolves references).

## Structure

| Path                        | Purpose                                                                                |
| --------------------------- | -------------------------------------------------------------------------------------- |
| `main.tex`                  | Entry point. **Only this file needs editing** per document.                            |
| `preamble/packages.tex`     | All `\usepackage` calls, grouped by category.                                          |
| `preamble/layout.tex`       | Column types, line spacing, pgfplots compat, list styles.                              |
| `preamble/environments.tex` | Colors, `myNote` box, code style, theorem environments, link style.                    |
| `preamble/metadata.tex`     | Applies `\Doc*` macros from `main.tex` to headers/footers and title.                   |
| `sections/`                 | One `.tex` file per section — add, remove, or reorder freely.                          |
| `figures/`                  | Place `.pdf`, `.png`, or `.eps` figures here; reference with `\includegraphics{name}`. |

## Metadata Macros

Edit the block at the top of `main.tex`:

```latex
\newcommand{\DocCourse}{CS.XXXXX - Course Name}
\newcommand{\DocSemester}{2026S}
\newcommand{\DocType}{Term Project - Proposal}
\newcommand{\DocTitle}{Your Title Here}
\newcommand{\DocStudentID}{20XXXXXX}
\newcommand{\DocAuthor}{Your Name}
\newcommand{\DocInstitution}{KAIST}
```

These propagate automatically to the page header, footer, and title block.

## Custom Environments

**`myNote`** — left-bordered callout box:

```latex
\begin{myNote}
  This is a note with a gray left border.
\end{myNote}
```

**Theorem-like** (all unnumbered):

```latex
\begin{theorem} ... \end{theorem}
\begin{definition} ... \end{definition}
\begin{lemma} ... \end{lemma}
\begin{claim} ... \end{claim}
```

**Code listings**:

```latex
\begin{lstlisting}
your code here
\end{lstlisting}
```

## Dependencies

Requires a full TeX Live or MiKTeX installation including:
`kotex`, `pgfplots`, `mdframed`, `fancyhdr`, `enumitem`, `listings`, `algorithm`, `algpseudocode`.

## License

MIT — use freely for coursework.
