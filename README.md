# Paper utilities

LaTeX utilities for papers, maintained by Jacopo Massa. Copy
[paper-utils.sty](paper-utils.sty) next to your main `.tex` file.

```latex
\documentclass{article}
\usepackage{paper-utils}
\addbibresource{references.bib}

\begin{document}
\cd{hello}: \SI{10}{\metre}.
\printbibliography
\end{document}
```

## Package options

Pass options in the optional argument of `\usepackage`:

```latex
\usepackage[
  language=british,
  minted=true,
  code/gobble=4,
  code/tabsize=4
]{paper-utils}
```

| Option | Default | Purpose |
| --- | --- | --- |
| `language` | `english` | Language loaded by babel |
| `verbatim` | `true` | Enable plain code environments through fvextra |
| `minted` | `false` | Enable highlighted Prolog environments; overrides verbatim |
| `code/gobble` | `4` | Number of leading characters removed from each code line |
| `code/tabsize` | `4` | Display width of tabs in code |
| `code/fontsize` | `\small` | Font size for code blocks |
| `box/border` | `black` | Border colour for `\framedbox` |
| `box/background` | `white` | Background colour for `\framedbox` |
| `biblatex` | `true` | Load biblatex with the default bibliography settings |
| `acro` | `true` | Enable acronyms and title-case commands |
| `changes` | `true` | Load revision commands |
| `todonotes` | `true` | Load margin notes and the list of todos |
| `caption` | `true` | Load caption with the default caption settings |
| `acro/reset-level` | empty | Heading command that resets acronym usage |

### Optional bibliography and acronyms

Set either option to `false` to skip that feature. For example:

```latex
\usepackage[biblatex=false,acro=false]{paper-utils}
```

With `biblatex=false`, you can load your own bibliography package or
configure biblatex separately. With `acro=false`, `paper-utils` skips
acro, its title-case commands and the reset configured by `acro/reset-level`.

### Acronyms

Declare your acronyms with `\DeclareAcronym` and use them with `\ac`.
Automatic resets are off by default. To reset acronym usage before each
section so that the next use takes the first-use form again, set
`acro/reset-level=section`:

```latex
\usepackage[acro/reset-level=section]{paper-utils}
```

### `language`

Use a babel language name, such as `english`, `british` or `italian`.
The package loads babel after biblatex when biblatex is enabled. This controls language-dependent behaviour
such as hyphenation, automatic headings and bibliography strings; it does not
translate your text.

```latex
\usepackage[language=italian]{paper-utils}
```

Omitting the option loads `english`. An empty value is not a switch to disable
babel. Avoid loading babel separately with different options; if your document
class already loads it, keep the language settings consistent.

### `verbatim` and `minted`

Both accept `true` or `false`. They select the implementation of `code` and
`codenum`, which display Prolog snippets without and with line numbers.
The verbatim implementation prints plain text; minted adds syntax highlighting.

| `verbatim` | `minted` | Result |
| --- | --- | --- |
| `true` | `false` | Plain code (default) |
| `false` | `false` | Neither code environment is defined |
| `true` | `true` | Minted |
| `false` | `true` | Minted |

`minted=true` wins regardless of option order, so it is enough to select minted.
To disable both, use `verbatim=false` and leave minted at its default.

Minted requires its external tools and the shell-escape configuration appropriate
to your TeX distribution. With minted 2, install Pygments and compile with
`-shell-escape`. To pass options to a single block across minted 2 and 3, use the
starred form, for example `\begin{codenum*}{firstnumber=1}`. With verbatim, use
`\begin{codenum}[firstnumber=1]`.

### `code/gobble`

Set the number of characters to remove from the start of every code line.
The default, `4`, removes four leading characters. Use `0` to preserve the
input, or `1` for one leading tab. This removes indentation added to
align code within the LaTeX source; indentation beyond that prefix remains.

```latex
\usepackage[code/gobble=4]{paper-utils}
% ...
\begin{code}
    application(AppId, [Functions], [Services]).
\end{code}
```

The four spaces before `application` are removed. Gobble counts characters,
not indentation levels: it can remove code if a line has less indentation than
expected. Use a non-negative integer supported by the selected backend.
The setting applies to both `code` and `codenum`, with either backend.

### `code/tabsize`

Set a positive integer for the display width of tabs, measured in character
spaces. The default is `4`. This changes how remaining tabs are displayed;
it does not remove indentation or change ordinary spaces.

```latex
\usepackage[code/gobble=1,code/tabsize=4]{paper-utils}
```

For input with one extra leading tab, this removes that tab and displays
remaining tabs with width four. Like `code/gobble`, the setting applies to both code
environments and both backends. Neither option affects inline `\verb` or `\texttt`.

### `code/fontsize`

Set the font size for `code` and `codenum` with either `verbatim` or
`minted`. The default is `\small`. To use a smaller size:

```latex
\usepackage[code/fontsize=\footnotesize]{paper-utils}
```

### `box/border` and `box/background`

These options set the two colours passed to `\fcolorbox`: border first,
background second. Defaults are `black` and `white`. Set either independently;
there is no automatic tint, and the text colour is unchanged.

```latex
\usepackage[
  box/border=babyblueeyes,
  box/background=aliceblue
]{paper-utils}
\definecolor{babyblueeyes}{HTML}{A1CAF1}
\definecolor{aliceblue}{HTML}{F0F8FF}
% ...
\framedbox{A definition or a short explanation.}
```

This uses the same colours as `\fcolorbox{babyblueeyes}{aliceblue}`.
Values accept xcolor colour names or expressions such as `blue!60!black`.
Custom names must be defined before the first `\framedbox`, as above.
Both options affect every framed box. These replace the former `box-color` option.

## Fonts, bibliography and editing

With XeLaTeX or LuaLaTeX, the package selects Inconsolata through fontspec.
With pdfLaTeX, it loads inconsolata. Install the Inconsolata fonts in your TeX
distribution. Document layout and the main text font remain your choice.

The bibliography uses Biber with the IEEE bibliography style and compact numeric
citations. Set your bibliography file with `\addbibresource` and print it with
`\printbibliography`. Load paper-utils after other packages that must precede
cleveref.

With `caption=true`, the package loads caption with smaller text, bold labels and left alignment,
including single-line captions. Change these settings with `\captionsetup{...}`
after loading paper-utils. If caption was already loaded, the options passed by
paper-utils do not change its existing settings; use `\captionsetup` explicitly.

The package defines `definition`, `lemma`, `theorem`, `proposition` and
`corollary`, sharing a counter that resets in each section. Do not redefine these
environments in your document.

For notes, use `\todo{Note}`, `\todo[inline]{Note}` and `\listoftodos`.
For revisions, use changes commands and define authors with `\definechangesauthor`.
Use `changes=false`, `todonotes=false` or `caption=false` to skip loading
the corresponding package. With `todonotes=false` and `changes=true`,
revision comments use footnotes. To hide revisions or notes while keeping
their commands available, pass these options before loading paper-utils:

```latex
\PassOptionsToPackage{final}{changes}     % Accept revisions in the output
\PassOptionsToPackage{disable}{todonotes} % Hide notes
\usepackage{paper-utils}
```

## Examples

Each file in `examples/` is a separate document:

| Example | Covers |
| --- | --- |
| [acro](examples/acro.tex) | Acronym forms, indefinite articles, section resets and acronym list |
| [biblatex](examples/biblatex.tex) | Citations and bibliography |
| [commands](examples/commands.tex) | Commands, units, references, theorems and framed text |
| [changes](examples/changes.tex) | Additions, deletions, replacements and comments |
| [todo-notes](examples/todo-notes.tex) | Margin notes, inline notes and a list of todos |
| [verbatim](examples/verbatim.tex) | Plain code and numbered lines |
| [minted](examples/minted.tex) | Highlighted Prolog code |

`examples/paper-utils.sty` links to the package in the repository root, so changes to that package
apply to the examples immediately. If your checkout does not preserve symlinks,
copy the root `paper-utils.sty` to `examples/paper-utils.sty` instead.
Compile from `examples/`, for example with XeLaTeX:

```sh
cd examples
latexmk -xelatex commands.tex
latexmk -xelatex biblatex.tex
```

Latexmk runs Biber when the bibliography needs updating. For a manual build of
`biblatex.tex`, run XeLaTeX, `biber biblatex`, then XeLaTeX twice. Use `latexmk -pdf`
for pdfLaTeX or `latexmk -lualatex` for LuaLaTeX. The minted example also needs the
external tools described above. Both code examples use `code/gobble=4,code/tabsize=4`.

## Contact

For questions or suggestions, contact the maintainer: [Jacopo Massa](https://pages.di.unipi.it/massa).
