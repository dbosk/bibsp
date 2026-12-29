BibSP: Bibliographies and acronyms library in Security and Privacy
===============================================================================

Contains BibTeX bibliography databases for different areas in Security and 
Privacy. Also contains acronyms in these areas (bibsp.sty) with citations to 
the seminal papers, where relevant.

Selecting acronyms
------------------

By default, `bibsp` declares the whole library. For faster builds, list the
acronyms your document uses in the preamble.

```latex
\usepackage[acronyms={URL,URI,UX}]{bibsp}
```

IDs are case-sensitive. Compound entries bring in their dependencies.
Use `acronyms={}` to skip all built-in acronyms. You can still declare
your own with `\DeclareAcronym`.
