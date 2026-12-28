---
title: "Alıştırmalar"
source: content/C8-classical-mechanics/10-liouville-arnold/exercises.md
source_hash: "2fdc8cb7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:larn-two-oscillators {level=1}
$H = \frac12(p_1^2 + p_2^2) + \frac12(q^1)^2 + 2(q^2)^2$ olsun. İnvolüsyonda iki integral verin ve bağımlı oldukları bütün noktaları bulun. $f_1 > 0$ ve $f_2 = 0$ için $M_f$ seviye kümesini betimleyin.
:::

::: exercise exr:larn-oscillator-action {level=1}
$H = p^2/(2m) + \frac12m\nu^2q^2$ osilatörünün $I(E)$ etkisini ve periyodunu bulun. Sonra bağlaşık olmayan $n$ osilatör için etkileri ve $E(I)$'yı bulun.
:::

::: exercise exr:larn-closed-orbits {level=1}
$T^2$ üzerindeki bir hareket için $\nu = (1, \frac12)$'dir. Periyodik olduğunu doğrudan gösterin ve periyodunu bulun. Her açı kaç kez dolanır? $\nu' = (\frac12, 0)$ olan $\varphi' = A\varphi$ açılarını bulun.
:::

::: exercise exr:larn-central-involution {level=1}
Düzlemde, $(q^1, q^2, p_1, p_2)$ koordinatlarında, $H = \frac1{2m}(p_1^2 + p_2^2) + U(r)$ ve $M_z = q^1p_2 - q^2p_1$ olsun. $\{M_z, H\}$'yi kısmi türevlerden hesaplayın ve $0$ olduğunu gösterin.
:::

::: exercise exr:larn-commuting {level=2}
@prop:larn-commuting önermesini ispatlayın.
:::

::: exercise exr:larn-open-orbit {level=2}
@lem:larn-open-orbit lemmasını ispatlayın. $Y$'nin bağlantılı olmasını tam olarak nerede, $\dim Y = n$'yi nerede kullandığınızı söyleyin.
:::

::: exercise exr:larn-lagrangian {level=2}
@prop:larn-lagrangian önermesini ispatlayın.
:::

::: exercise exr:larn-period {level=2}
@cor:larn-period sonucunu iki yolla ispatlayın: @lem:larn-actions-independent lemmasından ve @thm:larn-action-angle teoreminden.
:::

::: exercise exr:larn-separatrix {level=2}
$H = \frac12p^2 - \nu^2\cos q$ sarkacının ayırıcı eğrisinin içindeki alanı ve oradaki etkiyi hesaplayın. Bunu, dibin $2\nu^2$ yukarısındaki enerji için, dipte aynı frekanslı doğrusal osilatörün etkisi olan $E/\nu$ ile karşılaştırın.
:::

::: exercise exr:larn-central-actions {level=2}
Düzlemde $k > 0$ ile $U = -k/r + c/r^2$ olsun ve $M > 0$, $M^2 + 2mc > 0$ olsun. @prop:larn-kepler-degenerate ile şunu gösterin:
$$ I_r = k\sqrt{\frac m{-2E}} - \sqrt{M^2 + 2mc} . $$
$E(I_r, I_\theta)$'yı ve $\nu_\theta/\nu_r$'yi bulun. $c \ne 0$ ise sistemin dejenere olmadığını gösterin.
:::

::: exercise exr:larn-discrete-second {level=3}
@prop:larn-discrete-subgroups önermesine izdüşüm kullanmayan ikinci bir ispat verin. $u_1, \dots, u_d \in \Gamma$, $d$ olabildiğince büyük olmak üzere, bağımsız olsun. Her $j$ için, $\Gamma$'nın, $c_1, \dots, c_{j - 1} \in [0, 1]$ ve $c_j \in (0, 1]$ olan $\sum_{i \le j}c_iu_i$ elemanlarını ele alın. $c_j$'si en küçük olan birini seçin ve ona $v_j$ deyin.
:::

::: exercise exr:larn-tori-second {level=3}
@thm:larn-tori teoremine diferansiyel formlarla ikinci bir ispat verin. $\alpha^1, \dots, \alpha^n$, $Y$ üzerinde $\alpha^i(X_j) = \delta_{ij}$ olan $1$-formlar olsun. Kapalı olduklarını gösterin. $x \mapsto \int_{x_0}^x(\alpha^1, \dots, \alpha^n)$'nin iyi tanımlı bir $Y \to \mathbb{R}^n/\Gamma$ dönüşümü olduğunu ve yörünge dönüşümünün tersi olduğunu gösterin.
:::

::: exercise exr:larn-two-degrees {level=3}
$n = 2$ olsun. @thm:larn-liouville-arnold teoreminin 1. ve 2. iddialarına, @prop:larn-discrete-subgroups ve @thm:larn-tori olmadan, Kısım 10.2-10.4'ten ikinci bir ispat verin. $\Gamma$'nın en kısa bir $v \ne 0$ vektörünü, $C = \{g^{sv}(x_0)\}$ kapalı eğrisini ve $v$'den bağımsız bir $w$ vektörünü alın. $C$'nin noktalarını, ilk kez $C$'ye dönünceye kadar $g^{rw}$ akışı boyunca izleyin.
:::

::: exercise exr:larn-action-angle-one {level=3}
@thm:larn-action-angle teoremini $n = 1$ için, Kısım 10.6'nın lemmaları olmadan ispatlayın. Düzeylere enine bir $\sigma(E)$ eğrisiyle başlayın ve bu eğriden ölçülen $t$ zamanını ve $E$'yi koordinat olarak kullanın. $\omega = dt \wedge dE$ olduğunu gösterin. Sonra $\varphi$'yi ve $I$'yı bulun.
:::

::: exercise exr:larn-top {level=3}
Lagrange topacının Liouville anlamında integrallenebilir bir sistem olduğunu gösterin. $0 < \theta < \pi$ olan yerde Euler açılarını, başka yerlerde sürekliliği kullanın. Sonra uyuyan topacın durumlarında $dM_3 = dM_z$ olduğunu gösterin.
:::

::: exercise exr:larn-delaunay {level=3}
@prop:hjac-delaunay gereğince, Kepler probleminin durumlarından oluşan bir açık küme üzerinde, $\ell, g, h$ açıları $2\pi$ modülünde olan, $\omega = d\ell \wedge d\Lambda + dg \wedge dM + dh \wedge dM_3$ ve $H = -mk^2/(2\Lambda^2)$ eşitliklerini sağlayan $(\ell, g, h, \Lambda, M, M_3)$ koordinatları vardır. $(\Lambda, M, M_3)$'ün değerleri $\lvert M_3\rvert < M < \Lambda$ kümesini doldurur. Bunların etki-açı değişkenleri olduğunu gösterin. Frekans dönüşümünü, bütün $z$ rezonanslarını ve torlar üzerinde bir yörünge içeren en küçük kapalı kümeleri bulun. $\Lambda$, $M$ ve $M_3$'ün, sabitler farkıyla, $\frac1{2\pi}\oint\lambda$ integralleri olduğunu gösterin.
:::

::: exercise exr:larn-liouville-note {level=4 source=liouville1855}
Bu, $t$'ye bağlı olmayan $H$ için, Liouville'in notundaki teoremdir. $F_1, \dots, F_n$, $T^*Q$'nun bir noktasının yakınında $\det(\partial F_i/\partial p_j) \ne 0$ ile, $H = E(F_1, \dots, F_n)$'nin involüsyondaki integralleri olsun. (a) Bu noktanın yakınında $F = a$'nın $p_i = w_i(q, a)$ için çözülebildiğini ve sabit tutulan $a$ için $\sum_iw_i\,dq^i$'nin tam olduğunu gösterin. (b) $S(t, q, a)$, $a$'ya göre pürüzsüz olmak üzere, sabit tutulan $a$ için $dS = \sum_iw_i\,dq^i - E(a)\,dt$'yi sağlasın. $\partial S/\partial a_j$'nin her hareket boyunca sabit olduğunu gösterin. (c) $\partial S/\partial a_j = b_j$ denklemlerinin noktanın yakınında $q(t)$'yi belirlediğini gösterin.
:::

::: exercise exr:larn-ellipsoid {level=4 source=jacobi1866}
$0 < a_1 < a_2 < a_3$, $B = \operatorname{diag}(1/a_1, 1/a_2, 1/a_3)$ olsun ve $\mathcal{E}$, $\mathbb{R}^3$'te $\langle Bx, x\rangle = 1$ elipsoidi olsun. $\mathcal{E}$ üzerindeki serbest bir birim kütle jeodezikler boyunca hareket eder. (a) $x'' = -\mu Bx$ olduğunu gösterin ve $\mu$'yü bulun. (b) $J = \langle Bx, Bx\rangle\langle Bx', x'\rangle$'nin hareket boyunca sabit olduğunu gösterin. (c) Sistemin Liouville anlamında integrallenebilir olduğunu gösterin. Seviye kümelerinin regüler bileşenleri nasıl görünür?
:::

::: exercise exr:larn-compute-period {level=2 compute=true}
$K(1/\sqrt2)$'yi @alg:larn-agm ile ve genliği $\pi/2$ olan sarkacın periyodunu hesaplayın. Sonra aynı periyodu @alg:larn-action ve @alg:larn-frequency ile, $h = 10^{-2}, 10^{-3}, 10^{-4}$ için hesaplayın. Hata $h$'ye nasıl bağlıdır?
:::

::: exercise exr:larn-lean {level=2 lean=true}
$\mathbb{R}$'nin ayrık bir alt grubu devirlidir ($n = 1$ ile @prop:larn-discrete-subgroups). $\mathbb{R}$'nin devirli olmayan bir alt grubunun yoğun olduğunu Lean'de ispatlayın. Mathlib'de `AddSubgroup.dense_or_isCyclic`'i arayın.

```lean
example (G : AddSubgroup ℝ) (h : ¬ IsAddCyclic G) : Dense (G : Set ℝ) := by
  sorry
```
:::

::: lean exr:larn-lean
:::
