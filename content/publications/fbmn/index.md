---
title: "Factorized basis modulation network: A flexible and efficient basis-utilization framework for solving multiscale PDEs"

authors:
  - me
  - Zihao Li
  - Wenbo Shen

date: 2027-01-01
publishDate: 2026-10-09

publication_types: ["article-journal"]

publication: "*Neurocomputing*, 709, 135308"
publication_short: "*Neurocomputing*"

abstract: |
  Multiscale partial differential equations (PDEs) arise widely in scientific computing and engineering applications. However, accurately approximating their solutions remains challenging for standard physics-informed neural networks (PINNs), since multiscale solutions often contain coupled localized structures and rapidly varying components. In this paper, we propose the Factorized Basis Modulation Network (FBMN), a flexible and efficient basis-utilization framework for solving multiscale PDEs. This framework improves the representation of multiscale solutions by embedding basis functions into neural feature representations through factorized basis modulation. Specifically, basis functions are organized into compact basis units and coupled by chained linear mappings and pointwise modulation, allowing localized and rapidly varying components to be captured efficiently without explicit multivariate basis enumeration. Furthermore, the modular nature of factorized basis modulation enables FBMN to exploit the complementary strengths of different basis families. When multiscale solutions require diverse representations, distinct basis types can be incorporated as separate branches and fused within a shared feature space to leverage their specific structural priors, such as oscillatory features from trigonometric bases and localized structures from radial basis functions. Numerical experiments on various multiscale PDEs demonstrate the effectiveness of FBMN, showing that it achieves high approximation accuracy and favorable convergence behavior.

summary: "A flexible and efficient basis-utilization framework for solving multiscale partial differential equations."

hugoblox:
  ids:
    doi: "10.1016/j.neucom.2026.135308"

projects: []
draft: false
---

Accepted in *Neurocomputing*, Volume 709 (January 2027), Article 135308.

## Citation

Xu, Y., Li, Z., & Shen, W. (2027). Factorized basis modulation network: A flexible and efficient basis-utilization framework for solving multiscale PDEs. *Neurocomputing, 709*, 135308. https://doi.org/10.1016/j.neucom.2026.135308
