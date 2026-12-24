---
title: "Özet"
source: content/A8-representations-of-finite-groups/09-young-tableaux/summary.md
source_hash: "42d1c794"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir Young tablosu bir diyagramı $1, \dots, n$ sayılarıyla doldurur; satırları ve sütunları artıyorsa standarttır. $R_t$ satır grubu $\{t\}$ tabloidini sabit bırakır, $C_t$ sütun grubunun $R_t$ ile kesişimi $1$'dir (@def:ytab-tableau, @def:ytab-standard, @def:ytab-row-column-groups).
- $e_t = \sum_{q \in C_t}\varepsilon(q)\{qt\}$ politabloidi $\sigma e_t = e_{\sigma t}$ eşitliğini sağlar; $S^\lambda$ Specht modülü, politabloitlerin $M^\lambda$ içinde gerdiği uzaydır (@def:ytab-polytabloid, @lem:ytab-polytabloid-action, @def:ytab-specht).
- $M^\lambda$'nın her alt modülü ya $S^\lambda$'yı içerir ya da ona ortogonaldir. Dolayısıyla $S^\lambda$ indirgenemezdir, karakteri $\chi^\lambda$'dır ve rasyonel matrislerle yazılabilir (@lem:ytab-submodule, @thm:ytab-irreducible, @cor:ytab-rational).
- Standart tabloların politabloitleri, tabloitlerin baskınlığı ve Garnir bağıntıları sayesinde $S^\lambda$'nın bir tabanını oluşturur. Dolayısıyla $\chi^\lambda(1) = f^\lambda$'dır ve matrislerin elemanları tam sayıdır (@lem:ytab-dominance-tabloids, @prop:ytab-garnir, @thm:ytab-standard-basis, @cor:ytab-dimension).
- $\chi^\lambda$'nın $S_{n - 1}$'e kısıtlaması, $\lambda$'nın örttüğü $\mu$'ler için $\chi^\mu$'lerin toplamıdır ve $\sum_\lambda (f^\lambda)^2 = n!$'dir (@thm:ytab-branching, @prop:ytab-sum-squares).
- $\xi^\mu = \sum_\lambda K_{\lambda\mu}\chi^\lambda$'dır; burada Kostka sayısı, içeriği $\mu$ olan, satırları zayıf biçimde ve sütunları kesin biçimde artan doldurmaları sayar (@def:ytab-kostka, @thm:ytab-young-rule).
- $f^\lambda = n!/\prod h(i, j)$'dir; bu, kanca yürüyüşüyle ispatlanır (@def:ytab-hook, @thm:ytab-hook-length).
- $\chi^\lambda$'nın bir sınıftaki değeri, sınır şeritleri üzerinden işaretli bir toplamdır; bir $n$-devirdeki değeri $(n - k, 1^k)$ kancalarında $(-1)^k$, başka her yerde $0$'dır (@def:ytab-border-strip, @thm:ytab-murnaghan-nakayama, @prop:ytab-n-cycle).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $t(i, j)$ | bir $t$ tablosunun $(i, j)$ kutusundaki sayı | @sec:ytab-opening |
| $R_t$, $C_t$ | bir $t$ tablosunun satır grubu ve sütun grubu | @sec:ytab-opening |
| $\kappa_t$ | $t$'nin sütun grubunun grup cebirindeki işaretli toplamı | @sec:ytab-specht |
| $e_t$ | bir $t$ tablosunun politabloidi | @sec:ytab-specht |
| $S^\lambda$ | $\lambda$ bölüntüsünün Specht modülü | @sec:ytab-specht |
| $K_{\lambda\mu}$ | Kostka sayısı | @sec:ytab-rules |
| $h(i, j)$ | $(i, j)$ kutusunun kanca uzunluğu | @sec:ytab-hooks |
| $\operatorname{ht}(\gamma)$ | bir sınır şeridinin yüksekliği, satır sayısının bir eksiği | @sec:ytab-mn |
