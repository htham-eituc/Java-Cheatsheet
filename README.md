# Java Exam Cheatsheet (LaTeX)

## Build

With a LaTeX distribution that includes `latexmk`:

```powershell
latexmk -pdf main.tex
```

Or build with pdfLaTeX directly:

```powershell
pdflatex main.tex
```

The output is `main.pdf`. The starter uses standard LaTeX packages and a
shared `javacheatsheet.sty` so every document can use the same compact layout,
Java code styling, and helper commands.

## Multiple documents and topics

Add unlimited topic fragments under `topics/` and include them in `main.tex`
with `\input{topics/name}`. For a separate sheet or PDF, make another root-level
entry file (for example `collections.tex`) with its own document title and
selected topic inputs. Build it with `latexmk -pdf collections.tex`; it uses the
same shared style. See [topics/README.md](topics/README.md).

Available helpers: `\term{...}` highlights a term, `\code{...}` formats inline
code, `\gotcha{...}` labels an exam tip, and `lstlisting` typesets Java code.
