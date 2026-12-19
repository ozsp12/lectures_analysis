# Bibliography

[`analysis.bib`](analysis.bib) contains the references for further reading in the subjects covered by the lecture collection.

| Subject | References | BibTeX keys |
| --- | --- | --- |
| Real and multivariable analysis | Rudin for real analysis, Lima for vector analysis and integration, and Spivak and Munkres for calculus on manifolds. | `rudin1976`, `lima2020`, `spivak1965`, `munkres1991` |
| Functional analysis | Kreyszig for Banach and Hilbert spaces, Brezis for Sobolev spaces and PDEs, and Reed and Simon for applications to mathematical physics. | `kreyszig1989`, `brezis2011`, `reedSimon1980` |
| PDEs and conservation laws | Evans for PDE theory, Chorin and Marsden for fluid mechanics, Dafermos for hyperbolic conservation laws, and LeVeque for finite-volume methods. | `evans2010`, `chorinMarsden1993`, `dafermos2016`, `leveque2002` |
| Spectral methods | Trefethen for computational examples and Canuto et al. for the foundations of spectral approximation in single domains. | `trefethen2000`, `canutoEtAl2006` |
| Lie symmetries | Hydon and Ibragimov for introductions to symmetry methods, Olver and Bluman and Kumei for Lie groups and invariant solutions, and Bluman, Cheviakov, and Anco for symmetry and conservation laws in PDEs. | `hydon2000`, `ibragimov1999`, `olver1993`, `blumanKumei1989`, `blumanEtAl2010` |

For a LaTeX document compiled from a lecture directory at the repository root, cite an entry with `\cite{kreyszig1989}` and include the shared bibliography with

```latex
\bibliographystyle{unsrt}
\bibliography{../bibliography/analysis}
```
