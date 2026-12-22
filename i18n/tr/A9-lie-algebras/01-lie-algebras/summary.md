---
title: "Özet"
source: content/A9-lie-algebras/01-lie-algebras/summary.md
source_hash: "64ec26af"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir Lie cebirinin, $[x, x] = 0$ olan ve Jacobi özdeşliğini sağlayan çift doğrusal bir parantezi vardır (@def:lalg-lie-algebra); bu özdeşlik bir taban üzerinde test edilebilir (@prop:lalg-jacobi-basis). Birleşmeli cebirler Lie cebirleri verir (@prop:lalg-associative) ve boyut $2$'de iki Lie cebiri vardır (@prop:lalg-dim-two).
- $\mathfrak{gl}_n$, $\mathfrak{sl}_n$, $\mathfrak{so}_n$ ve $\mathfrak{sp}_{2n}$ klasik cebirlerinin boyutları $n^2$, $n^2 - 1$, $n(n - 1)/2$ ve $n(2n + 1)$'dir (@prop:lalg-classical-dimensions). Gerçek $\mathfrak{so}_3$, vektörel çarpımla birlikte $\mathbb{R}^3$'tür (@prop:lalg-so3-cross).
- $[\mathfrak{gl}_n, \mathfrak{gl}_n] = \mathfrak{sl}_n$ ve $Z(\mathfrak{gl}_n) = kI$'dır (@prop:lalg-derived-gl). $\mathfrak{sl}_2$, karakteristik $2$ dışında basittir (@thm:lalg-sl2-simple).
- İzomorfizma teoremleri geçerlidir (@thm:lalg-isomorphism). $\mathbb{C}$ üzerinde $\mathfrak{so}_3 \cong \mathfrak{sl}_2$ ve $\mathfrak{so}_4 \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2$'dir (@prop:lalg-so4).
- Türetmeler bir Lie cebiri oluşturur (@prop:lalg-der-subalgebra). $\operatorname{ad}$ bir temsildir (@prop:lalg-adjoint) ve modüllerin dualleri ve tensör çarpımları vardır (@prop:lalg-new-modules).
- Klasik cebirler matris gruplarının teğet vektörleridir (@prop:lalg-det-exp) ve grup komütatörü, $t^3$ mertebesine kadar $I + t^2 [X, Y]$'dir (@prop:lalg-group-commutator).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $[x, y]$ | bir Lie cebirinin parantezi | @sec:lalg-definition |
| $c_{ij}^{k}$ | bir tabanın yapı sabitleri | @sec:lalg-definition |
| $\mathfrak{gl}(V)$, $\mathfrak{gl}_n$ | genel doğrusal Lie cebiri | @sec:lalg-classical |
| $\mathfrak{sl}_n$ | izi $0$ olan matrisler | @sec:lalg-classical |
| $\mathfrak{so}(V, \beta)$, $\mathfrak{so}_n$ | ortogonal Lie cebiri | @sec:lalg-classical |
| $\mathfrak{sp}(V, \beta)$, $\mathfrak{sp}_{2n}$ | simplektik Lie cebiri | @sec:lalg-classical |
| $\mathfrak{b}_n$, $\mathfrak{n}_n$ | üst üçgen ve kesin üst üçgen matrisler | @sec:lalg-classical |
| $e$, $h$, $f$ | $\mathfrak{sl}_2$'nin, $[h, e] = 2e$, $[h, f] = -2f$ ve $[e, f] = h$ olan standart tabanı | @sec:lalg-classical |
| $\hat{\mathbf{v}}$ | $\mathfrak{so}_3$'ün, $\hat{\mathbf{v}} \mathbf{w} = \mathbf{v} \times \mathbf{w}$ olan matrisi | @sec:lalg-classical |
| $L/I$ | bölüm Lie cebiri | @sec:lalg-ideals |
| $Z(L)$ | $L$'nin merkezi | @sec:lalg-ideals |
| $\operatorname{Der} L$ | $L$'nin türetmeleri | @sec:lalg-derivations |
| $\operatorname{ad} x$ | $y \mapsto [x, y]$ dönüşümü | @sec:lalg-derivations |
