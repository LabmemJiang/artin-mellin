# Signed zero tables for Artin L-functions and oscillation of a reciprocal Dirichlet series

**Kenan Jiang** · Preprint

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [In the collection](https://github.com/LabmemJiang/math/tree/main/artin-mellin)

The two non-self-dual Artin functions of conductors 52 and 68 have 763 and 785 nontrivial zeros through absolute height 256. The paper certifies both signs of the ordinates and the complex derivatives. For the product of these functions and their duals, the reciprocal coefficient sum divided by $\sqrt{x}$ has upper limit greater than $41.45044$ and lower limit less than $-41.45044$.

## Reproduce the calculations

Use Python with [python-flint 0.9.0](https://pypi.org/project/python-flint/0.9.0/). The [guide to the shared tables](certificate/README.md) describes their integer encoding. The following commands cover this paper. The third verification round concerns the [companion paper on number fields](https://github.com/LabmemJiang/math/tree/main/multiple-zero-mertens). Run from the repository root.

```sh
python -B certificate/verify.py
python -B certificate/verify_round2.py
python -B certificate/frequency_check.py
```

## Build the paper

The source uses the AMS article class and includes the bibliography. With TeX Live, run the command twice from the repository root. Replace `OUTPUT_DIRECTORY` with an existing directory outside the repository.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
