# PhD notes

Every derivation is written once, as a session file, and pulled into
whichever documents need it with `\input`.

```
phd/
├── preamble.tex            packages and macros for every document
├── bibliography.bib        every source, for every document
├── topics/
│   ├── qhe/
│   │   ├── notebook.tex    all sessions on this topic in one PDF
│   │   └── sessions/
│   │       └── QHE-261217.tex
│   └── vortices/
│       ├── notebook.tex
│       └── sessions/
└── reports/
    └── 2026-27/
        ├── week-03.tex
        ├── annual-report.tex
        └── submitted/      the PDFs you hand in
```

---

## One-time setup (Windows)

### 1. Install TeX Live
1. Go to <https://tug.org/texlive/windows.html> and download `install-tl-windows.exe`.
2. Run it and keep the default, the full scheme, so no package is ever missing.
   It needs just over 8 GB and downloads thousands of packages, so it can take a
   few hours. Leave it running.
3. Check it worked: open **Command Prompt** and type `latexmk -v`. You should see a version number.

### 2. Install VS Code and LaTeX Workshop
1. Install VS Code from <https://code.visualstudio.com>.
2. In VS Code, open Extensions (`Ctrl+Shift+X`), search for **LaTeX Workshop**
   (by James Yu) and install it.

### 3. Install Git
1. Install Git for Windows from <https://git-scm.com/download/win>, keeping the defaults.
2. In VS Code open a terminal (`` Ctrl+` ``) and tell Git who you are:
   ```
   git config --global user.name "Atul Kumar"
   git config --global user.email "your-email@example.com"
   ```

### 4. Put this folder in place
Unzip it to a folder that OneDrive does **not** sync, for example
`C:\Users\<you>\phd`. Syncing tools lock files while LaTeX is writing them.

In VS Code: **File > Open Folder**, choose `phd`.

### 5. First build
Open `reports\2026-27\week-03.tex` and press `Ctrl+Alt+B` to build,
then `Ctrl+Alt+V` to view the PDF. LaTeX Workshop also rebuilds whenever you save.
Always build from a report or a notebook, not from a session file.

### 6. Back it up on GitHub (private)
1. Make a free account at <https://github.com>, then go to <https://github.com/new>.
   Name the repository `phd-notes`, choose **Private**, add nothing else, and create it.
2. In the VS Code terminal, inside the `phd` folder:
   ```
   git init
   git add .
   git commit -m "Start PhD notes"
   git branch -M main
   git remote add origin https://github.com/<your-username>/phd-notes.git
   git push -u origin main
   ```
   The first push opens a browser window to sign in to GitHub.

---

## Everyday use

### After a tutoring session
1. Run `appendix` in the tutor chat. Its reply ends with a line like
   `File as sessions/QHE-261219.tex`. If it's your second session on that topic
   today, say so ("appendix, second session today") and it adds a `b`.
2. In VS Code, right-click the topic's `sessions` folder, **New File**, give it that
   name, paste the code block and save.
3. Add it to the topic's `notebook.tex`:
   `\input{sessions/QHE-261219}`
   and to this week's report:
   `\input{../../topics/qhe/sessions/QHE-261219}`
4. Save to Git: open Source Control (`Ctrl+Shift+G`), type a message such as
   `Session QHE-261219`, click **Commit**, then **Sync Changes**.

### End of the week
1. Copy last week's file (`week-03.tex`) and rename the copy (`week-04.tex`).
2. Change the lines marked `FILL IN`, write the summary, and list the week's sessions.
3. Build and check the PDF.

### Handing in a report
1. Copy its PDF into `reports\2026-27\submitted\`.
2. Commit, then mark that exact version in the terminal:
   ```
   git tag week-04
   git push --tags
   ```
   To look at the sources behind a submitted report later:
   `git checkout week-04`, and `git switch main` to come back.

### Fixing a derivation
Edit the session file, rebuild the documents that use it, and commit with a
message like `Fix sign in QHE-261217`. The submitted PDFs stay exactly as you handed them in.

### Marking a derivation verified
When you have re-derived a subsection yourself, add a line under its `\subsection`:
```
% verified 2027-01-05
```
Search the folder (`Ctrl+Shift+F`) for `verified` to see what you can rely on.

### A new topic
Copy `topics\vortices`, rename the copy (for example `topics\bcs`), and change the
title and header lines in its `notebook.tex`.

### A new source
Paste its BibTeX entry into `bibliography.bib` (arXiv, Google Scholar and journals
all export one), then use its key in `\nocite{...}`, or `\cite{...}` in your text.

### A new academic year
Make `reports\2027-28`, and copy into it your last week file and `annual-report.tex`.

---

## When something goes wrong

- **`??` instead of a number:** build again; references settle on the second pass.
- **`Undefined control sequence` in a session file:** the block used a command your
  preamble doesn't define. The tutor's `appendix` command lists the allowed ones;
  ask it to redo the block, or add the definition to `preamble.tex`.
- **`File not found`:** check the `\input` path. Paths count from the folder of the
  document you are building.
- **VS Code asks which root file to build:** pick the report or notebook you want.
- **Missing package:** shouldn't happen with the full TeX Live. If it does, open
  Command Prompt as administrator and run `tlmgr install <package>`.

---

## Overleaf

Keep Overleaf for coursework and for papers written with coauthors. To use
derivations in an Overleaf paper, upload `preamble.tex` and the session files you need.
