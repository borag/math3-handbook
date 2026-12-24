---
title: "Özet"
source: content/A9-lie-algebras/02-sl2-representations/summary.md
source_hash: "922c1aa9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathfrak{sl}_2$'nin bir modülünde $e$, $h$'nin özdeğerini $2$ yükseltir ve $f$ onu $2$ alçaltır (@prop:sltw-raise-lower). $[e, f^k]$ kuralı @lem:sltw-commutation lemmasıdır.
- $\mathbb{C}$ üzerinde sonlu boyutlu ve sıfırdan farklı her modülün bir ilkel vektörü vardır (@prop:sltw-primitive-exists). Bu vektör, @eq:sltw-action etkisiyle bir merdiven üretir.
- $\mathfrak{sl}_2(\mathbb{C})$ üzerinde sonlu boyutlu indirgenemez modüller, $m \ge 0$ için, $\dim V(m) = m + 1$ olan $V(m)$ modülleridir (@thm:sltw-classification).
- Ağırlıklar tam sayıdır ve katlılıkları simetriktir ve her paritede tek tepelidir (@prop:sltw-symmetric). $V(m)$, $\dim V_m - \dim V_{m+2}$ kez bulunur ve $\dim V_0 + \dim V_1$ toplam terimi vardır (@cor:sltw-count).
- Bir sl2-üçlüsü, $L$ içinde $\mathfrak{sl}_2$'nin bir kopyasıdır (@def:sltw-triple). $\mathfrak{sl}_3$ içindeki iki üçlü, onun adjoint modülünü iki biçimde parçalarına ayırır (@prop:sltw-sl3-restrictions).
- $V(m) \otimes V(n)$'nin, $\lvert m - n \rvert$'den $m + n$'ye kadar $2$'lik adımlarla her $k$ için yalnız bir $V(k)$ toplam terimi vardır (@thm:sltw-clebsch-gordan). $S^kV(1) \cong V(k)$'dir (@prop:sltw-symmetric-powers).
- $c = ef + fe + \tfrac12 h^2$ operatörü $\mathfrak{sl}_2$ ile değişmelidir ve $V(m)$ üzerinde $m(m + 2)/2$'dir (@prop:sltw-c-central, @prop:sltw-c-scalar). $\mathfrak{sl}_2(\mathbb{C})$ üzerinde sonlu boyutlu her modül yarı basittir (@prop:sltw-complete-reducibility).
- Yarı basitlik karakteristik $3$'te ve sonsuz boyutta geçersiz olur (@prop:sltw-infinite) ve $\mathfrak{so}_3(\mathbb{R})$ hiçbir sl2-üçlüsü içermez.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $V_{\lambda}$ | $\mathfrak{sl}_2$'nin bir $V$ modülünde $h$'nin $\lambda$ özdeğeri için özuzayı, yani $\lambda$'nın ağırlık uzayı | @sec:sltw-weights |
| $V(m)$ | $\mathfrak{sl}_2$'nin boyutu $m + 1$ olan indirgenemez modülü | @sec:sltw-irreducible |
| $c$ | $\mathfrak{sl}_2$'nin bir modülü üzerinde, $e$, $h$ ve $f$ ile değişmeli olan $ef + fe + h^2/2$ operatörü | @sec:sltw-casimir |
