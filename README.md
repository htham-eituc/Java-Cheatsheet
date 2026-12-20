# Java Exam Cheatsheet (LaTeX)

## Build

Install MiKTeX (or another LaTeX distribution with XeLaTeX) and the
Times New Roman font. Allow MiKTeX to install missing packages when prompted.
Build twice from the project directory so the table of contents is up to date:

```powershell
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

In VS Code, install the LaTeX Workshop extension and use its Build command;
the workspace recipe runs XeLaTeX twice. Alternatively, with `latexmk` and
Perl installed:

```powershell
latexmk -xelatex main.tex
```

The output is `main.pdf`. The starter uses standard LaTeX packages and a
shared `javacheatsheet.sty` so every document can use the same compact layout,
Java code styling, and helper commands.

## Multiple documents and topics

Add unlimited topic fragments under `topics/` and include them in `main.tex`
with `\input{topics/name}`. For a separate sheet or PDF, make another root-level
entry file (for example `collections.tex`) with its own document title and
selected topic inputs. Build it with `latexmk -xelatex collections.tex`; it uses the
same shared style. See [topics/README.md](topics/README.md).

Available helpers: `\term{...}` highlights a term, `\code{...}` formats inline
code, `\gotcha{...}` labels an exam tip, and `lstlisting` typesets Java code.
