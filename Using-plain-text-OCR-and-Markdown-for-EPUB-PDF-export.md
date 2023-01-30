I have seen a feature request in the issues page for exporting to epub. This can be done quite easy using the Markdown format, it is very easy to learn and does not involve much coding. Here is a [cheat sheet](https://www.markdownguide.org/cheat-sheet).

I use these workflows in Linux, so Windows users may have to adapt a bit.

* ### [Pandoc](https://pandoc.org/)

Here are some examples:

https://jdhao.github.io/2019/05/30/markdown2pdf_pandoc/  
https://learnbyexample.github.io/customizing-pandoc/  
https://keleshev.com/my-book-writing-setup/

* ### LaTeX or ConTeXT

[CTAN/markdown package](https://www.ctan.org/pkg/markdown). With this, you can either embed Markdown syntax in your latex files, or embed .md files themself. I don't recommend LaTeX or ConTeXT for ePub exporting.

* ### [RStudio Desktop](https://posit.co/downloads/) 

This IDE has a nice addon called [bookdown](https://pkgs.rstudio.com/bookdown/) and allows you to export Markdown and r-markdown to PDF/ePub.

* ### [Quarto](https://quarto.org/)

Pandoc on steroids. Can export to various formats.

* ### ePub fine tuning

The ePub format is mostly HTML/CSS code, if you export your OCR Markdown text to Ppub, you can use [Sigil](https://sigil-ebook.com/sigil/) to edit your ePub, like cover picture, ToC, CSS etc.