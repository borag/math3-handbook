---
title: "Özet"
source: content/A8-representations-of-finite-groups/06-mackey-theory/summary.md
source_hash: "1d34b75d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $HgK$ çift yan kümeleri $G$'nin bir bölüntüsünü oluşturur ve $|HgK| = |H|\,|K|/|H \cap gKg^{-1}|$ olur (@def:mck-double-coset, @prop:mck-double-coset-size).
- Mackey formülü: $K_s = K \cap sHs^{-1}$ olmak üzere $K \backslash G / H$ üzerinden $\operatorname{Res}_K\operatorname{Ind}_H\psi = \sum_{s}\operatorname{Ind}_{K_s}^K\operatorname{Res}_{K_s}{}^s\psi$ (@thm:mck-formula, @cor:mck-intertwining).
- $\operatorname{Ind}\psi$ ancak ve ancak $\psi$ indirgenemez ve $s \notin H$ için ${}^s\psi$ ile $\psi$, $H_s$ üzerinde ayrık ise indirgenemezdir. $H$ normal ise ikinci koşul ${}^s\psi \ne \psi$'dir (@thm:mck-criterion, @prop:mck-normal-criterion).
- Clifford: $t = [G : I_G(\theta)]$ olmak üzere $\operatorname{Res}_N\chi = e(\theta_1 + \dots + \theta_t)$ olur ve $I_G(\theta)$'dan indüksiyon, $\theta$'nın üzerindeki karakterler arasında birebir örten bir dönüşümdür (@thm:mck-clifford, @prop:mck-clifford-correspondence, @cor:mck-index-two).
- $A$ değişmeli olmak üzere $A \rtimes H$ için indirgenemez karakterler $\hat A$ üzerindeki yörüngelerden ve küçük gruplardan gelir (@thm:mck-little-group, @prop:mck-affine-group).
- $q$ elemanlı bir cisim üzerindeki $\mathrm{GL}_2$'nin $1$ ve $q$ derecelerinin her birinden $q - 1$ karakteri, derecesi $q + 1$ olan $(q - 1)(q - 2)/2$ karakteri ve derecesi $q - 1$ olan $q(q - 1)/2$ kuspidal karakteri vardır (@thm:mck-principal-series, @thm:mck-gl2-degrees).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $H \backslash G / K$ | HgK çift yan kümelerinin kümesi | @sec:mck-opening |
| ${}^s\psi$ | $\psi$'nin $s$ ile eşleniği; $sHs^{-1}$ üzerinde bir sınıf fonksiyonu | @sec:mck-formula |
| $K_s$ | $K$ ile $sHs^{-1}$'in kesişimi | @sec:mck-formula |
| $I_G(\theta)$ | normal bir alt grubun bir $\theta$ karakterinin eylemsizlik grubu | @sec:mck-clifford |
| $\operatorname{Irr}(G \mid \theta)$ | $G$'nin $\theta$'nın üzerindeki indirgenemez karakterleri | @sec:mck-clifford |
| $\operatorname{Aff}(F)$ | sonlu bir cismin $x \mapsto ax + b$ dönüşümlerinin afin grubu | @sec:mck-little-group |
| $\mathrm{St}$ | sonlu bir cisim üzerindeki GL2'nin Steinberg karakteri | @sec:mck-gl2 |
| $W(\alpha, \beta)$ | $B$'den indüklenmiş esas seri karakteri | @sec:mck-gl2 |
