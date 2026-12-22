---
title: "Özet"
source: content/A7-commutative-algebra/11-regular-local-rings/summary.md
source_hash: "bb55aa6d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir yerel Noether halkasının $\mathfrak{m}/\mathfrak{m}^2$ kotanjant uzayı doğrusal terimleri barındırır. Boyutu olan $\operatorname{edim} A$, $\mathfrak{m}$'nin üreteçlerinin en az sayısıdır ve $\dim A \le \operatorname{edim} A$ olur (@prop:rlr-dim-edim).
- Orijinde $\operatorname{edim} A = n - r$'dir; burada $r$, denklemlerin doğrusal kısımlarının gerdiği uzayın boyutudur (@lem:rlr-linear).
- Bir yerel Noether halkası $\dim A = \operatorname{edim} A$ olduğunda düzenlidir. $k[x_1, \dots, x_n]$'nin maksimal ideallerdeki yerelleştirmeleri, her cisim üzerinde, düzenlidir ve boyutları $n$'dir (@prop:rlr-polynomial-local). Boyut $1$ iken düzenli olmak DVR olmak demektir (@prop:rlr-dimension-one).
- Düzenli bir yerel halka bir tamlık bölgesidir (@thm:rlr-domain).
- $A$ ancak ve ancak $\operatorname{gr}_{\mathfrak{m}}(A)$, $k$ üzerinde $d$ değişkenli bir polinom halkası ise düzenlidir ve boyutu $d$'dir (@thm:rlr-graded).
- Düzenli bir yerel halkayı düzenli bir parametre sisteminin bir parçasına bölmek düzenli bir yerel halka verir ve her düzenli bölüm halkası bu biçimde ortaya çıkar (@prop:rlr-quotient). $A$ ancak ve ancak $\hat A$ düzenli ise düzenlidir (@prop:rlr-completion).
- Koordinatları $k$ içinde olan bir $a$ noktasında, denklemlerin her ideali için $\operatorname{edim} A = n - \operatorname{rank} J(a)$ olur (@lem:rlr-rank).
- Cebirsel kapalı bir cisim üzerinde, boyutu $d$ olan indirgenemez bir $X$ varyetesi, $I(X)$'in üreteçleri için ancak ve ancak $\operatorname{rank} J(a) = n - d$ ise $a$'da düzenlidir (@thm:rlr-jacobian). Tekil noktaları kapalı bir küme oluşturur (@cor:rlr-singular-locus).
- Düzenli bir halka üzerindeki bir polinom halkası düzenlidir (@prop:rlr-polynomial). Yerelleştirmeler üzerine Serre teoremi ile Auslander ve Buchsbaum teoremi ispatsız ifade edilmiştir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{edim} A$ | bir $A$ yerel Noether halkasının $\dim_k \mathfrak{m}/\mathfrak{m}^2$ gömme boyutu | @sec:rlr-cotangent |
| $J(a)$ | $f_1, \dots, f_m$'nin $a$ noktasındaki Jacobi matrisi | @sec:rlr-jacobian |
