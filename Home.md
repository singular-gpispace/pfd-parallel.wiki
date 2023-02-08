# pfd‐parallel: Massively‐Parallel Partial Fraction Decomposition

## Overview

This package provide a massively parallel framework for partial fraction decomposition of
rational functions based on the [Singular/GPI-Space framework](https://www.mathematik.uni-kl.de/~boehm/singulargpispace/).

Our implementation is based on a combination of the following two algorithms:

1) the approach described in the paper

Janko Boehm, Marcel Wittmann, Zihao Wu, Yingxuan Xu, and Yang Zhang:
IBP reduction coefficients made simple, JHEP 12 (2020) 054,

which has been implemened in [Singular](https://www.singular.uni-kl.de) in the library
[pfd.lib](https://github.com/Singular/Singular/blob/spielwiese/Singular/LIB/pfd.lib).

2) MultivariateApart algorithm

Matthias Heller, Andreas von Manteuffel, Comput.Phys.Commun. 271 (2022) 108174 

Although applicable in general, its primary aim is the partial fraction
decomposition of integration-by-parts coefficients in high energy physics.

Our package relies on code developed in the  repository
[framework](https://github.com/singular-gpispace/framework)
implemented primarily by Lukas Ristau.

Since most useful in applications in high energy physics, the main function of our framework applies the partial fraction decoposition
function to a specified subset of entries of a two-dimensional array of rational functions.

## Installation

To use the framework, it is required to install Singular, GPI-Space,
some of their dependencies and the project code itself. The preferable way is the use the supercomputing package manager Spack, which will take
care of all dependencies automatically. 
We also provide an instruction for a manual installation of all components, which can be used in case the installation with Spack is not possible on the target system.

**[[Installation of pfd‐parallel using Spack]]**

[[Appendix: Manual installation from sources]]

## Example and user guide

We provide an example how to use pfd-parallel. We also discuss the options of the implementation, e.g. input formats, output formats, choice of parallelization strategy, and algorithmic options available. In the appendix section, we provide some scripts which are useful to run computations in an automatic manner.

**[[How to use pfd‐parallel]]**

[[Appendix: Convenient scripts to run a computation in pfd parallel]]


## How to cite

If you use pfd-parallel in your research, please cite the software package:

* Bibitem Format:

  ```bash
  D. Bendle, J. Boehm, M. Heymann, R. Ma, M. Rahn, L. Ristau, M. Wittmann, Z. Wu, Y. Zhang: pfd-parallel, a Singular/GPI-Space package for massively parallel multivariate partial fractioning, [https://github.com/singular-gpispace/pfd-parallel](https://github.com/singular-gpispace/pfd-parallel) (2022). 
  ```

* Bibtex Format:

  ```bash
  @misc{pfd,
	author = {Boehm, Janko and Heymann, Murray and Ma, Rourou and Rahn, Mirko and Ristau, Lukas and Wittmann, Marcel and Wu, Zihao and Zhang, Yang},
	title = {pfd-parallel, a Singular/GPI-Space package for massively parallel multivariate partial fractioning},
	url = {https://github.com/singular-gpispace/pfd-parallel},
	year = {2022}
  ```

and the paper

* Bibitem Format:

  ```bash
  Boehm, J., Wittmann, M., Wu, Z. et al. IBP reduction coefficients made simple. J. High Energ. Phys. 2020, 54 (2020). https://doi.org/10.1007/JHEP12(2020)054
  J. Boehm, M. Wittmann, Z. Wu, Y. Xu, Y. Zhang: IBP reduction coefficients made simple, JHEP (2020) 54, 39 pp
  ```
* Bibtex Format:

  ```bash
  @article{pfd,
	author = {Boehm, Janko and Wittmann, Marcel and Wu, Zihao and Xu, Yingxuan and Zhang, Yang},
	da = {2020/12/09},
	date-added = {2023-02-08 14:08:48 +0100},
	date-modified = {2023-02-08 14:08:48 +0100},
	doi = {10.1007/JHEP12(2020)054},
	id = {Boehm2020},
	isbn = {1029-8479},
	journal = {Journal of High Energy Physics},
	number = {12},
	pages = {54},
	title = {IBP reduction coefficients made simple},
	ty = {JOUR},
	url = {https://doi.org/10.1007/JHEP12(2020)054},
	volume = {2020},
	year = {2020},
	Bdsk-Url-1 = {https://doi.org/10.1007/JHEP12(2020)054}}
  ```

## Funding

The project is supported by [Project B5](https://www.computeralgebra.de/sfb/projects/singular-a-new-level-of-abstraction-and-performance/) of [SFB-TRR 195](https://www.computeralgebra.de/sfb/). Gefördert durch die Deutsche Forschungsgemeinschaft (DFG) - Projektnummer 286237555 - TRR 195 (Funded by the Deutsche Forschungsgemeinschaft (DFG, German Research Foundation) - Project-ID 286237555 - TRR 195). The project is also supported by [SymbTools](https://rptu.de/forschung/forschungsinitiative-rlp/symbtools) of [Forschungsinitiative RLP](https://mwg.rlp.de/de/themen/wissenschaft/forschung-transfer-und-innovation/forschung-und-innovation/forschungsinitiative-des-landes-rlp/).





