# Computational files and reproducibility

This repository contains the Python scripts and input data used for the computational experiments in Subsection 2.5 of the paper:

**“New Results on \(k\)-Roudneff’s Conjecture.”**


The files allow the reproduction of the computational results.

## Repository contents

- `Representative_matrices.py`: defines the representative matrices and the indices of their variable entries.
- `Lawrence_k_neighborly.py`: main program for computing the number of \(k\)-neighborly reorientations.
- `korthogonal4.py`: auxiliary functions used by the main program.
- `data_r*_n*.txt`: input files containing all sign configurations for the variable entries of the corresponding representative matrices.

Each line in a data file represents one sign configuration, encoded using `+` and `-`. The file `data_r9_n13.txt` is stored using Git LFS.

## Representative matrices

The computations consider one representative from each reorientation class of LOMs. The representative matrices are normalized so that

\[
a_{1j}=+ \quad (1\leq j\leq n-r+1),
\]

and

\[
a_{ii}=a_{i,n-r+i}=+ \quad (2\leq i\leq r).
\]

This normalization can be obtained by the following reorientations:

1. Reorient columns \(1,\ldots,n-r+1\) so that all entries in the first row are positive.
2. For each row \(i=2,\ldots,r\), reorient row \(i\) so that \(a_{ii}=+\), and then reorient column \(n-r+i\) so that \(a_{i,n-r+i}=+\).

The prescribed matrix structure leaves exactly

\[
(r-1)(n-r-1)
\]

variable entries. Thus, there are \(2^{(r-1)(n-r-1)}\) possible representative matrices.

In `Representative_matrices.py`, the function `get_configuration(r,n)` returns the corresponding matrix and the list of indices of its variable entries. These indices are zero-based and follow NumPy's row-major order. The data files provide the signs assigned to these positions; all other entries remain fixed.

## Requirements

- Python 3.12
- NumPy
- Git LFS (to download `data_r9_n13.txt`)

Install NumPy with:

```bash
pip install numpy
```

## Running the computations

Clone the repository and download the data files:

```bash
git clone https://github.com/Rangel-h/Lawrence-k-neighborly.git
cd Lawrence-k-neighborly
git lfs install
git lfs pull
```

In `Lawrence_k_neighborly.py`, set the desired values of `r`, `n`, and `k_neighborly`, and run:

```bash
python Lawrence_k_neighborly.py
```

The program automatically selects the corresponding input file `data_r{r}_n{n}.txt`. It processes each sign configuration, computes the number of \(k\)-neighborly reorientations for the corresponding reorientation class, and writes one result per line to:

```text
results_r{r}_n{n}_k{k_neighborly}.txt
```

The number of lines in the output file equals the number of configurations processed from the input file.