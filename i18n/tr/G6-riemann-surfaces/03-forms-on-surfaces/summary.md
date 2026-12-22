---
title: "Özet"
source: content/G6-riemann-surfaces/03-forms-on-surfaces/summary.md
source_hash: "a9fde773"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir Riemann yüzeyi üzerindeki her karmaşık $1$-form, yerel olarak $f \, dz$ olan $(1, 0)$ tipinde bir form ile yerel olarak $f \, d\bar{z}$ olan $(0, 1)$ tipinde bir formun toplamıdır. Pürüzsüz bir fonksiyon ancak ve ancak $\bar{\partial} f = 0$ ise holomorftur (@def:sdf-type, @def:sdf-dolbeault, @prop:sdf-holomorphic-dbar).
- Holomorf ya da meromorf bir diferansiyel, $f$ holomorf ya da meromorf olmak üzere yerel olarak $f \, dz$'dir. Bir noktadaki mertebesi haritaya bağlı değildir (@def:sdf-holomorphic-differential, @def:sdf-meromorphic-differential, @def:sdf-order).
- Cinsi $g \geq 1$ olan $y^2 = h(x)$ üzerinde $0 \leq j \leq g - 1$ olan $x^j \, dx/y$'ler holomorf ve bağımsızdır. Derecesi $d \geq 3$ olan pürüzsüz bir düzlem eğrisi üzerinde $\deg P \leq d - 3$ olan $P \, dx/f_y$ formları holomorftur; bunlar boyutu $(d - 1)(d - 2)/2$ olan bir uzaydır (@prop:sdf-hyperelliptic-differentials, @thm:sdf-plane-curve-differentials).
- Cinsi $g$ olan ve sabit olmayan bir meromorf fonksiyonu bulunan kompakt bir yüzey üzerinde, sıfırdan farklı her meromorf diferansiyelin derecesi $2g - 2$'dir (@thm:sdf-degree).
- $(1, 0)$ tipinde bir form ancak ve ancak holomorf ise kapalıdır. Kapalı bir formun periyodu yalnızca homoloji sınıfına bağlıdır ve form ancak ve ancak bütün periyotlar $0$ ise $X$ üzerinde $dF$'dir (@thm:sdf-closed, @thm:sdf-period-map, @def:sdf-period).
- $dz$'nin $\mathbb{C}/\Lambda$ üzerindeki periyotları $\Lambda$'dır. Üç gerçek kökü olan bir kübik üzerinde $dx/y$'nin bir gerçek periyodu $2 \pi/M(\sqrt{e_1 - e_3}, \sqrt{e_1 - e_2})$'dir (@ex:sdf-torus-periods, @eq:sdf-agm-period, @alg:sdf-agm, @alg:sdf-loop-integral).
- Bir diferansiyelin rezidüsü haritaya bağlı değildir ve kompakt bir yüzey üzerinde rezidülerin toplamı $0$'dır (@def:sdf-residue, @prop:sdf-residue-chart, @thm:sdf-residue-theorem).
- Yıldız operatörü kovektörleri bir dik açı döndürür ve yalnızca karmaşık yapıya bağlıdır. $\int \omega \wedge \star \bar{\eta}$ iç çarpımı kompakt destekli pürüzsüz $1$-formlar üzerinde tanımlıdır. İki tip birbirine ortogonaldir ve kompakt bir yüzey üzerinde sıfırdan farklı holomorf bir $\omega$ için $i \int \omega \wedge \bar{\omega} > 0$'dır (@def:sdf-star, @prop:sdf-star-conformal, @def:sdf-inner-product, @thm:sdf-positivity, @prop:sdf-orthogonal).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\omega^{1,0}$ | bir $\omega$ $1$-formunun $(1, 0)$ tipindeki parçası; $(0, 1)$ tipindeki parçası $\omega^{0,1}$'dir | @sec:sdf-forms |
| $\partial \omega$ | bir $f$ fonksiyonu için $\partial f$, $df$'nin $(1, 0)$ tipindeki parçasıdır; bir $1$-form için $\partial \omega = d(\omega^{0,1})$ | @sec:sdf-forms |
| $\bar{\partial} \omega$ | Dolbeault operatörü: bir $f$ fonksiyonu için $\bar{\partial} f$, $df$'nin $(0, 1)$ tipindeki parçasıdır; bir $1$-form için $\bar{\partial} \omega = d(\omega^{1,0})$ | @sec:sdf-forms |
| $\Omega(X)$ | $X$ üzerindeki holomorf diferansiyellerin vektör uzayı | @sec:sdf-holomorphic |
| $\operatorname{ord}_p \omega$ | meromorf bir $\omega$ diferansiyelinin $p$'deki mertebesi | @sec:sdf-holomorphic |
| $\deg(\omega)$ | $\omega$'nın mertebelerinin toplamı | @sec:sdf-degree |
| $\operatorname{per}_\omega$ | kapalı bir $\omega$ formunun $H_1(X, \mathbb{Z}) \to \mathbb{C}$ periyot dönüşümü | @sec:sdf-integration |
| $\operatorname{Res}_p \omega$ | $\omega$'nın $p$'deki rezidüsü | @sec:sdf-residues |
| $\star \omega$ | $1$-formlar üzerinde yıldız operatörü, $\star (P \, dx + Q \, dy) = - Q \, dx + P \, dy$ | @sec:sdf-star |
| $\langle \omega, \eta \rangle$ | kompakt destekli $1$-formların $\int_X \omega \wedge \star \bar{\eta}$ iç çarpımı | @sec:sdf-star |
