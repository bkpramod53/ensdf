[README.md](https://github.com/user-attachments/files/37004145/README.md)
# ENSDF editor

A single-file, column-aware editor for ENSDF format data. Open `ensdf-editor.html` in a web browser; no installation or server is needed.

## Features

- 80-column ruler, overwrite mode and colour-coded field blocks
- Field boxes for editing records by name
- Format and level/gamma consistency checks
- Level and gamma table, and a basic level scheme
- GTOL-style least-squares fit of level energies, with recoil correction and chi-square

## Limits

- This is not the official GTOL code, and the checks do not replace FMTCHK.
- No intensity balance or feeding calculation.
- One comparison with GTOL 7.2h (56Fe): fitted level energies and total chi-square agreed. GTOL reported 4 degrees of freedom, this tool 3, and some uncertainties differed in the last digit.
