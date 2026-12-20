# Adding topics

Create as many topic files as you need under `topics/`, for example
`topics/collections.tex`. Each file is a LaTeX fragment: do not add a
`\documentclass`, package imports, or `\begin{document}` / `\end{document}`.
Include it from `main.tex` with `\input{topics/collections}`.

For an independent PDF, copy `main.tex` to a new root-level entry file and
change its `\input` lines. All documents can share `javacheatsheet.sty`.
