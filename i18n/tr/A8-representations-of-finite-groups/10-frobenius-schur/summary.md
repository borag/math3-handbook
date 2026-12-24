---
title: "Özet"
source: content/A8-representations-of-finite-groups/10-frobenius-schur/summary.md
source_hash: "916f1c0a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir indirgenemez temsil, gerçek matrislerle veriliyorsa gerçek tipli, karakteri gerçek değerli değilse karmaşık tipli, öteki durumlarda kuaterniyonik tiplidir (@def:fsi-type).
- $\chi$ ancak ve ancak $V \cong V^*$ ise, ancak ve ancak $V$'nin sıfırdan farklı bir değişmez formu varsa gerçek değerlidir. Form bir skaler çarpan farkıyla tektir; gerçek tipte simetrik, kuaterniyonik tipte alternedir (@prop:fsi-self-dual, @prop:fsi-form-type, @thm:fsi-real-realizable).
- $\nu(\chi) = \frac{1}{|G|}\sum_g \chi(g^2)$ göstergesi üç tip için sırasıyla $1$, $0$ ya da $-1$'dir (@thm:fsi-indicator).
- $g$'nin kareköklerinin sayısı $\sum_\chi \nu(\chi)\chi(g)$'dir ve $S_n$'nin karesi $1$ olan $\sum_\lambda f^\lambda$ elemanı vardır (@thm:fsi-square-roots, @cor:fsi-symmetric-involutions).
- Gerçek değerli indirgenemez karakterlerin sayısı gerçek sınıfların sayısına eşittir (@prop:fsi-real-count, @cor:fsi-odd-order).
- $\mathbb{R}[G]$'nin, gerçek ya da kuaterniyonik tipli her karakter için ya da karmaşık tipli her çift için $\mathbb{R}$, $\mathbb{H}$ ya da $\mathbb{C}$ üzerinde bir çarpanı vardır. $m_{\mathbb{Q}}(\psi)$ Schur indeksi $Q_8$ için $2$'dir (@thm:fsi-real-wedderburn, @def:fsi-schur-index).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\nu(\chi)$ | bir $\chi$ karakterinin Frobenius-Schur göstergesi | @sec:fsi-indicator |
| $W_{\mathbb{C}}$ | gerçek bir $W$ temsilinin karmaşıklaştırması | @sec:fsi-real-algebra |
| $m_F(\chi)$ | $\chi$'nin $F$ cismi üzerindeki Schur indeksi | @sec:fsi-real-algebra |
