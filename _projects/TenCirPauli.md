---
layout: page
title: TenCirPauli
description: Rust-native Pauli algebra and structured quantum execution for TensorCircuit-NG
img: assets/img/tencirpauli_logo.png
importance: 3
category: work
related_publications: false
github_repos: ["tensorcircuit/TenCirPauli"]
---

<p style="text-align: justify;">
TenCirPauli moves Pauli-heavy quantum workflows from Python object graphs into compact native data and Rust execution. It is the TensorCircuit-NG-facing layer for Hamiltonians, measurement grouping, symmetry reduction, restricted sectors, structured operators, classical-shadow snapshots, and observable propagation.
</p>

<p style="text-align: justify;">
TenCirPauli is designed as a companion to TensorCircuit-NG rather than a replacement for its circuit frontend: TensorCircuit-NG circuits can be converted into native TenCirPauli circuits, and matrix-free Pauli operator plans can be called through TensorCircuit-NG's NumPy or JAX backend. Beyond Pauli operators, it also handles fermion, boson, qudit and Majorana operators, fermion-to-qubit mappings such as Jordan–Wigner and Bravyi–Kitaev, and static stabilizer-code analysis.
</p>

## Links

- <a href="https://github.com/tensorcircuit/TenCirPauli" target="_blank"><i class="fab fa-github"></i> Repo</a>: https://github.com/tensorcircuit/TenCirPauli

- <a href="https://tensorcircuit.github.io/TenCirPauli/" target="_blank"><i class="fas fa-book"></i> Documentation</a>: https://tensorcircuit.github.io/TenCirPauli/

- <a href="https://pypi.org/project/tencirpauli/" target="_blank"><i class="fab fa-python"></i> PyPI</a>: https://pypi.org/project/tencirpauli/

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for repo in page.github_repos %}
    {% include repository/repo.liquid repository=repo %}
  {% endfor %}
</div>
