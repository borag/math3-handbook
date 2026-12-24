---
title: Özet
source: content/N20-geometric-measure-theory/03-area-coarea/summary.md
source_hash: "e0fe9e1c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir yüzeye yakın çokyüzlülerin alanları, yüzeyin alanına yakın olmak zorunda değildir (@ex:arco-lantern).
- Bir doğrusal dönüşümün Jacobi determinantı $J_L$, bir Gram determinantının ya da minörlerin karelerinin toplamının kareköküdür. $m \le N$ için bu sayı, $\mathcal{H}^m$ ölçüsünün çarpanıdır (@prop:arco-linear).
- *Alan formülü* (@thm:arco-area): $\int_A Jf$, $A$'nın $y$ üzerindeki noktalarının sayısının integralidir. Birebir $f$ için bu değer $\mathcal{H}^m(f(A))$ olur.
- Uzunluk, grafiklerin alanı, kürenin $\sigma$ ölçüsü ve altmanifoldların hacmi birer Hausdorff ölçüsüdür (@prop:arco-surfaces).
- *Eilenberg eşitsizliği* (@thm:arco-eilenberg), herhangi bir kümenin dilimlerini kümenin kendi ölçüsü cinsinden sınırlar.
- *Koalan formülü* (@thm:arco-coarea): $\int_A Jf$, $A \cap f^{-1}(y)$ dilimlerinin ölçülerinin integralidir. Ölçüsü $0$ olan bir kümenin hemen her $y$ üzerindeki dilimlerinin ölçüsü $0$'dır.
- Bir tüpün hacminin türevi, hemen her $r$ için $\mathcal{H}^{n-1}(\{d = r\})$ olur (@prop:arco-tubes).
- Bir dışbükey cismin alanı, ortalama gölgesinin $\frac{n \omega_n}{\omega_{n-1}}$ katıdır (@thm:arco-cauchy). Uzayda bu çarpan $4$'tür.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $J_L$ | bir $L$ doğrusal dönüşümünün Jacobi determinantı, $L^{\mathsf T} L$ ya da $L L^{\mathsf T}$ matrisinin determinantının karekökü | @sec:arco-jacobian |
| $Jf$ | bir $f$ Lipschitz dönüşümünün Jacobi determinantı, $f$'nin tanım kümesi üzerinde bir fonksiyon | @sec:arco-jacobian |
| $\int^* g$ | ölçülebilir olmayabilen bir fonksiyonun üst integrali | @sec:arco-eilenberg |
| $\pi_e$ | $e$ birim vektörüne ortogonal olan uzay üzerine ortogonal izdüşüm | @sec:arco-cauchy |
