---
title: "Özet"
source: content/N11-elliptic-equations/12-elliptic-systems/summary.md
source_hash: "28210064"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Doğrusal bir sistemin katsayıları $A_{ij}^{\alpha\beta}$'dır; her bileşen çifti için bir matris vardır. Bütün matrisler için $A\xi : \xi \ge a_0 |\xi|^2$ ise güçlü anlamda, bu $p \otimes q$ matrisleri için geçerliyse zayıf anlamda eliptiktir (@def:esy-legendre). $|\xi|^2 + t \det \xi$ formu ikisini ayırır (@prop:esy-separate).
- Legendre-Hadamard koşulu ve sürekli katsayılarla enerji, $\int |u|^2$'nin bir katı farkıyla koersiftir (@thm:esy-garding).
- Elastik enerji yalnızca $e(u)$ gerinimini görür. Sıfır sınır değerleri için $\int |\nabla u|^2 \le 2 \int |e(u)|^2$'dir (@thm:esy-korn), dolayısıyla ankastre bir cismin, $\lambda$ ve $\mu$ sıçrasa da, yalnız bir yer değiştirmesi vardır (@cor:esy-elasticity).
- Enerjiye ve sabit katsayılara dayanan şeyler sistemler için geçerlidir: Caccioppoli eşitsizliği, Lipschitz katsayılar için $H^2$ ve Hölder sürekli katsayılar için $C^{1,\gamma}$ (@thm:esy-linear).
- Maksimum ilkesine ya da düzey kümelerine dayanan şeyler bozulur. $n = N \ge 3$ için katsayıları sınırlı olan doğrusal bir sistemin, $\gamma > 1$ ile $x \, |x|^{-\gamma}$ çözümü vardır ve bu sınırlı değildir (@thm:esy-de-giorgi).
- Pürüzsüz katsayılar, $u$'ya bağlıysalar yardım etmez. $\frac{x}{|x|}$ alanı, katsayıları pürüzsüz $A(u)$ olan bir sistemi çözer (@prop:esy-giusti-miranda).
- $E(x, r)$ ölçeklenmiş enerjisi küçük bir tek yarıçap için küçükse $r$'nin bir kuvveti gibi $0$'a yakınsar (@lem:esy-small-energy). Demek ki $\operatorname{div}(A(x, u) \nabla u) = 0$'ın bir çözümü, $\mathcal{H}^{n-2}(S) = 0$ olan kapalı bir $S$ kümesinin dışında Hölder süreklidir (@thm:esy-partial).
- Düzlemde $S$ boştur (@cor:esy-plane). Bir küreye, enerjiyi en küçük yapan dönüşümler için $S$ kümesinin boyutu en çok $n - 3$'tür ve $\mathbb{R}^3$'ün yuvarı üzerindeki $\frac{x}{|x|}$ bunun en iyi sınır olduğunu gösterir (@rem:esy-schoen-uhlenbeck).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $e(u)$ | gerinim, bir u yer değiştirmesinin gradyanının simetrik parçası, e(u) olarak | @eq:esy-strain |
| $\sigma(u)$ | yer değiştirmesi u olan elastik bir cismin gerilmesi, \sigma(u) olarak | @eq:esy-stress |
| $\lambda$ | birinci Lamé sabiti, gerilmede diverjansın çarpanı | @eq:esy-stress |
| $\mu$ | ikinci Lamé sabiti, gerilmede gerinimin çarpanının yarısı | @eq:esy-stress |
| $A_{ij}^{\alpha\beta}$ | eliptik bir sistemin katsayıları | @eq:esy-coefficients |
| $\xi : \eta$ | aynı boyuttaki iki matrisin elemanlarının çarpımlarının toplamı | @sec:esy-opening |
| $\operatorname{sym} \xi$ | bir kare matrisin simetrik parçası | @sec:esy-opening |
| $p \otimes q$ | R^N'nin bir p vektörü ve R^n'nin bir q vektörü için elemanları p^\alpha q_i olan matris, p \otimes q olarak | @sec:esy-ellipticity |
| $\omega$ | bir x noktasının x/\|x\| yönü | @sec:esy-counterexample |
| $E(x, r)$ | ölçeklenmiş enerji, r^(2-n) çarpı \|grad u\|^2'nin B_r(x) yuvarı üzerindeki integrali, E(x, r) olarak | @eq:esy-scaled-energy |
| $\chi$ | katsayıların süreklilik modülü, uzaklığın karesinin içbükey bir fonksiyonu | @eq:esy-modulus |
| $S$ | bir zayıf çözümün tekil kümesi, ölçeklenmiş enerjinin 0'a yakınsamadığı noktalar | @eq:esy-singular-set |
