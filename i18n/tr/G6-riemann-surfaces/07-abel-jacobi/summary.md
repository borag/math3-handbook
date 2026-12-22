---
title: "Özet"
source: content/G6-riemann-surfaces/07-abel-jacobi/summary.md
source_hash: "7bd67943"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir kanonik homoloji tabanının kesişim sayıları $a_i \cdot b_j = \delta_{ij}$ ve $a_i \cdot a_j = b_i \cdot b_j = 0$'dır. Her kompakt yüzeyin böyle bir tabanı vardır ve $y^2 = h(x)$ üzerinde bu taban, $h$'nin kökleri arasındaki doğru parçalarının üzerindeki çevrimlerden gelir (@prop:ajac-intersection, @def:ajac-canonical-basis, @lem:ajac-crossing, @prop:ajac-hyperelliptic-basis).
- Kapalı formlar için $\int_X \theta \wedge \eta = \sum_i (A_i(\theta) B_i(\eta) - B_i(\theta) A_i(\eta))$'dır. Holomorf bir $\omega \neq 0$ için $\operatorname{Im} \sum_i \overline{A_i(\omega)} B_i(\omega)$ sayısı pozitiftir (@thm:ajac-bilinear).
- Holomorf diferansiyellerin $\int_{a_k} \omega_j = \delta_{kj}$ olan normalleştirilmiş bir tabanı vardır. $Z_{kj} = \int_{b_k} \omega_j$ periyot matrisi simetriktir ve sanal kısmı pozitif tanımlıdır (@prop:ajac-normalized, @def:ajac-period-matrix, @prop:ajac-symmetric, @prop:ajac-positive, @alg:ajac-periods).
- Periyot vektörleri $\mathbb{C}^g$'de bir $\Lambda$ kafesi oluşturur. Jacobi varyetesi $\mathbb{C}^g/\Lambda$ karmaşık torudur ve Abel-Jacobi dönüşümü diferansiyellerin bir başlangıç noktasından integralini alır (@thm:ajac-lattice, @def:ajac-jacobian, @def:ajac-abel-jacobi, @prop:ajac-torus-period).
- Abel teoremi: derecesi $0$ olan bir $D$ böleni ancak ve ancak $A(D) = 0$ ise bir fonksiyonun bölenidir. $g \geq 1$ için Abel-Jacobi dönüşümü $X$'i Jacobi varyetesine gömer (@prop:ajac-trace, @lem:ajac-weak-solution, @thm:ajac-abel, @thm:ajac-embedding).
- Jacobi ters çevirmesi: $g \geq 1$ için Jacobi varyetesinin her noktası $A(p_1) + \dots + A(p_g)$'dir. Demek ki derecesi $0$ olan bölen sınıfları Jacobi varyetesini oluşturur (@def:ajac-symmetric-power, @prop:ajac-symmetric-power, @thm:ajac-inversion, @prop:ajac-classes).
- Cinsi $1$ olan her kompakt Riemann yüzeyi bir $\mathbb{C}/\Lambda$ simidine biholomorftur (@thm:ajac-genus-one).
- Riemann teta fonksiyonu, $\operatorname{Im} Z$ pozitif tanımlı olduğu için yakınsar. $\mathbb{Z}^g$ altında periyodik, $Z\mathbb{Z}^g$ altında yarı periyodiktir. Cins $1$'de, kafes modülünde, tek bir basit sıfırı vardır (@def:ajac-theta, @prop:ajac-theta-converges, @prop:ajac-theta-periodicity, @prop:ajac-theta-zero, @alg:ajac-theta).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $a \cdot b$ | $H_1(X, \mathbb{Z})$'deki iki sınıfın kesişim sayısı | @sec:ajac-homology-basis |
| $A_i(\theta)$ | kapalı bir $\theta$ formunun $a_i$ çevrimi üzerindeki integrali | @sec:ajac-bilinear |
| $B_i(\theta)$ | kapalı bir $\theta$ formunun $b_i$ çevrimi üzerindeki integrali | @sec:ajac-bilinear |
| $Z$ | $Z_{kj} = \int_{b_k} \omega_j$ olan periyot matrisi | @sec:ajac-bilinear |
| $\Pi(c)$ | $\omega_1, \dots, \omega_g$'nin $c$ üzerindeki integrallerinin vektörü | @sec:ajac-jacobian |
| $\Lambda$ | $\mathbb{C}^g$'deki $\Pi(c)$ vektörlerinin kafesi | @sec:ajac-jacobian |
| $\operatorname{Jac} X$ | $X$'in $\mathbb{C}^g/\Lambda$ Jacobi varyetesi | @sec:ajac-jacobian |
| $A(p)$, $A(D)$ | Abel-Jacobi dönüşümü ve bölenlere genişlemesi | @sec:ajac-jacobian |
| $\operatorname{Sym}^d X$ | $d$. mertebeden simetrik kuvvet, yani derecesi $d$ olan efektif bölenler | @sec:ajac-inversion |
| $\theta(z, Z)$ | Riemann teta fonksiyonu | @sec:ajac-theta |
