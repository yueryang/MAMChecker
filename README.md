# MAMChecker

This is an implementation for checking LaTeX source files using [multiple typesetting styles for one manuscript](https://github.com/BatchClayderman/onePaperMultipleTypesettingStyles) (formerly ``LaTeXChecker``). 

> **声明**：自 ``v4.0`` 起，MAMChecker（原名 LaTeXChecker）由反重力的 Gemini 4 Helium (High) + Gemini 4 Hydrogen (Medium) 接管编写与维护，少量代码由人工编写或修改。

Legacy versions (``check*`` and ``LaTeXChecker*``) have been archived in the ``histories/`` directory. 

| Version range | Major feature | Recommended version |
| --- | --- | --- |
| [``v0.0``, ``v1.0``] | The input is a folder while the script runs in read-only mode. | ``v1.0`` |
| (``v1.0``, ``v3.0``) | The input is the main TEX file while the script runs in read-only mode. | ``v2.8`` |
| [``v3.0``, ``v4.0``) | The input is the main TEX file while the script has modification behaviors. | ``v3.5`` |
| [``v4.0``, ...) | Renamed to ``MAMChecker`` with stability and parser bug fixes. | ``v4.0`` |

## checkCite.py (LaTeXChecker v1.0)

This version of the script is used to check the LaTeX files without understanding them. 

The version will parse them using string search and regular expressions after reading all the TEX files in the target folder. 

Since this version will no longer be under maintenance, it is recommended to use the latest version where the input is the main TEX file. 

You can still use this version of the script that may contain potential errors to handle the situation where the input is a folder if you wish to. 

## checkLaTeX.py (LaTeXChecker (``v1.0``, ``v2.0``))

These versions of the script are used to check the LaTeX files with the main TEX file as the input, supporting complex structures. 

Starting from these versions, the input should be the main TEX file instead of a folder. 

Here are some incomplete implementations based on some baseline ideas. 

### v1.3

In this version, some functions are accomplished. 

However, it is not an optimal way to handle LaTeX checking tasks. 

This version of the script cannot run. It acts as a thought provider here. 

### v1.5

The ``Pointer`` and the ``Structure`` are separated. 

Compared with ``v1.3``, the codes are more readable and the thought is more feasible. 

This version of the script cannot run. It acts as a thought provider here. 

### v1.7

This is the last version before v2.0, which leads to the mature structure-building idea. 

The active mode is used in the parsing with the character-by-character reading. 

## LaTeXChecker (LaTeXChecker [``v2.0``, ``v3.0``))

Start to be a mature checker with file tracking and structure recognition. 

### v2.0

This is the initial version of ``LaTeXChecker.py`` that supports complex structures with understanding the LaTeX files. 

### v2.1

Interaction is accomplished in this version. 

Initial support to command definitions is added. 

More complex situations are considered during the resolution. 

### v2.3 (20241111)

Add support for label and citation checking, covering parts of the functions in LaTeXChecker v1.0. 

### v2.4 (20241112)

Cover all the checking functions in LaTeXChecker v1.0. 

Add support to check whether all the structures are closed. 

Fix bugs in the stack of the pointer. 

Support more commands. 

### v2.5 (20241116)

Adjust the style of the connection lines. 

Fix some bugs. 

Change the behaviors for ``.gv`` files. Revise the extension ``.gz`` to ``.gv``. 

Change the option recognition mode to the non-case-sensitive one. 

### v2.6 (20241124)

Fix the bug of using ``\end{document}`` to end sections and subsections. 

Print the information on the leaving structure node mentioned above for debugging information via a queue. 

Add support for newly defined environments. 

### v2.7 (20241130)

Formalize the main body ``\xxx{yyy}`` recognition. 

### v2.8 (20241227)

Merry Christmas! 

The calculation of the number of references per paper, section, subsection, and subsubsection is added. 

Thanks to [@yiyistudy](https://github.com/yiyistudy) for providing the idea of adding an extendable dictionary to accomplish the calculation. 

This update is debugged once and successfully passed after it was written, marking the implementation of all features in ``v1.0``. 

The logic of selecting a main TEX file in a folder containing multiple TEX files is adjusted. 

## LaTeXChecker (LaTeXChecker [``v3.0``, ``v4.0``))

Starting from ``v3.0``, the script will have some functions that may modify the LaTeX source files. 

If you are afraid of the modification, please use the versions earlier than ``v3.0``. 

### v3.0 (20241228)

Happy New Year! 

Added the compilation operations. 

Detecting and modifying ``cas-common.sty`` are supported, which can uniform the font of the text in figure captions and tables to "Times New Roman". 

The ``bytes`` type is used to replace all the b"\\sffamily" with b"\\rmfamily" to ignore the encoding and decoding issue. 

### v3.1 (20250116)

The logic of some functions was updated. 

### v3.2 (20250317)

Supported multiple typesetting styles for one paper in a more friendly way. 

Supported preset workflows and manual pausing. 

Supported ``\let`` and ``\orignewcommand`` commands by making one command equal to another one already adapted. 

Fixed some potential bugs. 

### v3.3 (20250524)

Supported checking non-English characters during parsing. 

Fixed some potential bugs. 

### v3.5

Switched ``import os`` to explicit imports from ``os`` and ``os.path``, and renamed internal path helpers (``__baseFolderPath`` to ``__baseDirectoryPath`` and ``__handleFolder`` to ``__handleDirectory`` using ``makedirs(..., exist_ok=True)``). 

Added the ``N`` option (``__doCreateNewTeX``) to create a new TeX file, reassigned ``O`` (``Open``) to switch/open another main TeX file, and added the ``I`` (``Independence``) menu entry placeholder. 

Extended automatic building (``A``) directory detection to support ``ACMConferences``, ``ACMJournals``, ``IEEEConferences``, ``IEEEJournals``, and ``Nature``. 

Extended auxiliary file cleanup during PDF compilation (``B``) to also remove ``.synctex(busy)``, and wrapped compilation subprocess calls in ``try ... except``. 

## MAMChecker ([``v4.0``, ...))

Starting from ``v4.0``, the product is renamed to ``MAMChecker`` (``MAMChecker_v4.0.py``), and all legacy ``LaTeXChecker*`` and ``check*`` scripts are archived under ``histories/``. 

### v4.0

Fixed bugs inherited from ``v3.5``:

- **Missing import & runtime crashes**: Added missing ``exists`` import from ``os.path`` (used by ``__doCreateNewTeX`` and ``__doPrintTree``); defined ``length`` before formatting duplicate BibTeX citation warnings (3+ duplicates); fixed ``.self`` typo to ``.format()`` in ``\newcommand`` default-value error reporting; fixed ``UnboundLocalError`` (``citation`` -> ``label``) in multi-line ``\label``/``\ref``/``\eqref``/``\bibitem`` scanning; fixed ``KeyError`` from unescaped ``{thebibliography}`` in ``.format()`` error strings; fixed ``TypeError`` from passing ``None`` inside ``isinstance(..., (...))`` in ``Structure.getMedia``; fixed ``choice[int(choice) - 1]`` bug and unguarded ``self.__pointer`` access in ``__setup`` exception handlers; guarded ``self.__pointer`` in ``__doBuildPDF``.
- **Parser accuracy & infinite loops**: Fixed ``__fetchBraces`` to return ``(False, mainBody)`` instead of bare ``False``, advance onto the closing ``}`` before breaking (fixing ``\begin{thebibliography}{99}`` and stray ``}`` handling), and ``continue`` after line breaks following ``%`` or ``\``; checked the ``flag`` returned by ``__fetchBraces``; removed the stray ``nextChar()`` before ``\begin{thebibliography}`` placeholder parsing and added missing ``return False`` returns; changed ``\bibliography`` to try ``.bib`` first and ``continue`` resolving the rest of the file instead of breaking out of ``__resolve`` early; added missing EOF ``break`` in ``\bibitem`` scanning; fixed ``\)``/``\]`` to consume the closing delimiter and report it accurately; stored escaped non-letter commands (e.g., ``\%``, ``\$``) via ``addPlainText`` instead of ``addStructureNode``; fixed ``characterChecker`` lambda to test parameter ``x`` instead of outer ``ch``; fixed ``\newenvironment`` duplicate check to include ``\renewenvironment``, handle EOF cleanly, and read ``getCurrentChar()`` for single-letter names; stripped whitespace from BibTeX keys and stored duplicate ``\bibitem`` content consistently with BibTeX; fixed ``StructureNode.isFooterAccepted`` prefix checks for ``\subsubsection{``/``\subsubsection*{`` and ``StructureNode.setFooter`` to check ``self.__type`` instead of ``self.__header``.
- **Cross-platform, CLI & minor fixes**: Replaced ``"ANSI"`` encoding fallback with platform-aware encodings and caught ``LookupError`` in ``PointerNode.__getTxt``; replaced mutable default argument ``leavingQueue=[]`` with ``None`` in ``Structure.leaveCurrentStructureNode``; ensured ``__skipSpaces`` returns ``False`` explicitly; ensured ``__doAutomaticBuilding`` checks ``isdir(objectPath)`` and skips folders with zero ``.tex`` files; fixed empty default tree output path in ``__doPrintTree`` (``pointer.gv`` / ``structure.gv``); fixed ``__printStatistics`` reporting ``0`` commands as ``1``; removed misplaced ``Prompt`` argument in ``self.__input`` calls and leftover debug comments; added a warning handler for the unimplemented ``I`` (``Independence``) option; fixed ``main()`` to return the actual exit code from ``checker.mainBoard()``.

## Screenshot(s)

![screenshot.png](screenshot.png)

## Citation

If you wish to cite this work, please use the following BibTeX. 

```
@inproceedings{liu2024efficient,
  title={An efficient information retrieval and tracking algorithm for multiple typesetting styles of the same paper},
  author={Liu, Yingying and Li, Yuan and Tang, Jiyue and Ji, Tong and Xu, Xiaoyu and Luo, Yuxin and Lin, Yifeng and Yang, Yuer and Wu, Yubing},
  booktitle={2024 7th International Conference on Data Science and Information Technology (DSIT)},
  pages={1--6},
  year={2024},
  organization={IEEE}
}
```
