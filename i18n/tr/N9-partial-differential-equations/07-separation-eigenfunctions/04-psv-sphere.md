---
title: "Küre ve yuvar"
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/04-psv-sphere.md
source_hash: "00532b19"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Küre üzerinde harmonik polinomlar

$S$, $\mathbb{R}^3$'ün birim küresi ve $r = |x|$ olsun. Düzlemde $r^m \cos m\theta$ ve $r^m \sin m\theta$ fonksiyonları homojen harmonik polinomlardır. Bunların uzaydaki akrabalarını arıyoruz. $\mathcal{P}_l$, $x_1, x_2, x_3$'ün $l$ dereceli homojen polinomlarının, $0$ da dahil olmak üzere, uzayı ve $\mathcal{H}_l$ bunların harmonik olanlarının alt uzayı olsun.

::: definition def:psv-spherical-harmonic (Küresel harmonik)
$l$ dereceli bir **küresel harmonik** (spherical harmonic), bir $p \in \mathcal{H}_l$ polinomunun $S$'ye kısıtlamasıdır.
:::

::: lean def:psv-spherical-harmonic
:::

$p(x) = r^l p(x/r)$ olduğundan polinom ve kısıtlaması birbirini belirler. $l = 2$ için bağımsız beş tane vardır (@ex:plp-degree-two).

::: proposition prop:psv-dimension (Boyut, özdeğer, ortogonallik) {lean="none: Mathlib has no spaces of spherical harmonics with their dimension and the eigenvalue of the Laplacian on the sphere"}
$l \ge 0$ bir tam sayı ve $\mathcal{P}_{-1} = \mathcal{P}_{-2} = 0$ olsun.

1. Her $p \in \mathcal{P}_l$, $q \in \mathcal{H}_l$ ve $s \in \mathcal{P}_{l-2}$ olmak üzere tek bir biçimde $p = q + r^2 s$ olarak yazılır. $\mathcal{H}_l$'nin boyutu $2l + 1$'dir.
2. $p \in \mathcal{H}_l$ olsun. Işınlar üzerinde sabit olan $Y(x) = p(x/r)$ fonksiyonu $S$ üzerinde $-\Delta Y = l(l+1) \, Y$ eşitliğini sağlar.
3. Farklı dereceli küresel harmonikler $L^2(S)$'de ortogonaldir.
:::

@exr:psv-dimension ispatı ister.

::: theorem thm:psv-spherical-harmonics (Küre üzerinde tamlık) {lean="none: Mathlib has no completeness of spherical harmonics in L2 of the sphere"}
1. $S$ üzerinde sürekli her $g$ ve her $\varepsilon > 0$ için, küresel harmoniklerin $S$ üzerinde $|g - Y| < \varepsilon$ olan sonlu bir $Y$ toplamı vardır.
2. Her $l = 0, 1, 2, \dots$ derecesi için, $l$ dereceli küresel harmoniklerin bir ortonormal tabanını seçin. Bütün bu fonksiyonlar birlikte $L^2(S)$'nin bir tam ortonormal sistemini oluşturur.
:::

::: proof
*Madde 1.* Stone-Weierstrass teoreminden gelen @cor:sw-several-variables gereğince, $S$ üzerinde $|g - p| < \varepsilon$ olan bir $p$ polinomu vardır. $p$'yi homojen kısımlara ayırın. @prop:psv-dimension önermesinin 1. maddesi, yinelenerek kullanıldığında, $l$ dereceli bir kısmı $q_i \in \mathcal{H}_i$ ile $q_l + r^2 q_{l-2} + r^4 q_{l-4} + \cdots$ olarak yazar. $S$ üzerinde $r = 1$'dir, dolayısıyla orada bu kısım $q_l + q_{l-2} + \cdots$, yani küresel harmoniklerin bir toplamıdır.

*Madde 2.* @prop:psv-dimension önermesinin 3. maddesi gereğince sistem ortonormaldir. Sürekli fonksiyonlar $L^2(S)$'de yoğunsa sistem 1. madde gereğince tamdır. $f \in L^2(S)$ ve $1 < r < 2$ kabuğu üzerinde $F(x) = f(x/r)$ olsun. O zaman $F$'nin karesi integrallenebilirdir. @thm:lsp-dense gereğince şunu sağlayan sürekli bir $h$ vardır:
$$ \varepsilon > \int_{1 < r < 2} |F - h|^2 \, dx = \int_1^2 r^2 \int_S |f(\omega) - h(r\omega)|^2 \, dS(\omega) \, dr . $$
Demek ki bir $r \in (1, 2)$ için içteki integral $\varepsilon$'dan küçüktür ve $h(r\omega)$, $f$'ye yakın sürekli bir fonksiyondur.
:::

## Yuvardan gelen Legendre denklemi

Hangi küresel harmonikler yalnızca yüksekliğe bağlıdır? $c = x_3/r$, eksenle yapılan açının kosinüsü olsun. $\Delta r = \frac2r$, $|\nabla c|^2 = \frac{1 - c^2}{r^2}$, $\Delta c = -\frac{2c}{r^2}$ ve $\nabla r \cdot \nabla c = 0$'dır. Demek ki $r$ ve $c$'nin bir fonksiyonu için şu geçerlidir:
$$ \Delta u = u_{rr} + \frac2r u_r + \frac{1}{r^2} \big( (1 - c^2) u_c \big)_c . $$ {#eq:psv-axial}
$u = r^l P(c)$ çarpımı ancak ve ancak $\big( (1 - c^2) P' \big)' + l(l+1) P = 0$ ise harmoniktir. Bu, $\lambda = l(l+1)$ ile @eq:frob-legendre Legendre denklemidir. Bunun $c = 1$'deki değeri $1$ olan polinom çözümü $P_l$ Legendre polinomudur (@def:frob-legendre-poly).

::: lemma lem:psv-legendre (Potansiyelin açılımı) {lean="none: Mathlib has no Legendre polynomials as coefficients of the generating function of the potential"}
$y \in S$, $0 < r = |x| < 1$ ve $c = \frac{x \cdot y}{r}$ olsun. O zaman bütün $l$'ler için $|P_l(c)| \le 1$'dir ve şunlar geçerlidir:
$$ \frac{1}{|x - y|} = \sum_{l=0}^\infty r^l P_l(c) , \qquad \frac{1 - r^2}{|x - y|^3} = \sum_{l=0}^\infty (2l + 1) \, r^l P_l(c) . $$ {#eq:psv-generating}
$y$ sabit tutulduğunda $x$'in $r^l P_l(c)$ fonksiyonu $\mathcal{H}_l$'nin bir polinomudur.
:::

::: proof
$|x - y|^{-1} = \big( 1 - (2 x \cdot y - r^2) \big)^{-1/2}$'dir. $|x| < \sqrt2 - 1$ için binom serisi, bütün çarpımlar açıldıktan sonra da, mutlak yakınsar. $x$'e göre derecesi aynı olan terimleri toplayın. $l$ dereceli kısım, bir $Q_l$ polinomuyla $p_l(x) = r^l Q_l(c)$ polinomudur, çünkü yalnızca $i + 2j = l$ olan $(2x \cdot y)^i r^{2j}$ çarpımlarını içerir. $|x - y|^{-1}$ fonksiyonu $x \ne y$ için harmoniktir. Bir kuvvet serisinin terim terim türevi alınabilir ve $\Delta p_l$, $l - 2$ dereceli homojendir. Demek ki her $l$ için $\Delta p_l = 0$'dır. Eksen olarak $y$ alınırsa, @eq:psv-axial gereğince $Q_l$ Legendre denklemini çözer. $x = ry$ için seri $\frac{1}{1 - r} = \sum r^l$'dir, dolayısıyla $Q_l(1) = 1$ ve $Q_l = P_l$'dir.

Sınır için $c = \cos\varphi$ koyun. O zaman $|x - y|^2 = (1 - r e^{i\varphi})(1 - r e^{-i\varphi})$'dir. $(1 - z)^{-1/2} = \sum \alpha_j z^j$ serisinin katsayıları pozitiftir ve seri $|z| < 1$ için yakınsar. İki seriyi çarpın:
$$ \frac{1}{|x - y|} = \sum_{l=0}^\infty r^l \sum_{j + k = l} \alpha_j \alpha_k \cos (j - k)\varphi \qquad (r < 1) . $$
Demek ki içteki toplam $P_l(\cos\varphi)$'dir. Mutlak değeri $\varphi = 0$ için en büyüktür; orada $P_l(1) = 1$'dir. Bu, sınırı ve bütün $r < 1$ için birinci seriyi ispatlar. İkincisi için iki tarafa da $1 + 2r \frac{\partial}{\partial r}$'yi uygulayın. $w = 1 - 2rc + r^2$ ile sol taraf $w^{-1/2} + 2r(c - r) w^{-3/2} = (1 - r^2) w^{-3/2}$ olur.
:::

$2l + 1$ harmoniğin tamamı, $0 \le m \le l$ için, $r^{l-m} P_l^{(m)}(c)$ ile $(x_1 + i x_2)^m$'nin gerçek ya da sanal kısmının çarpımlarıdır. Bunların harmonik olduğunu kontrol etmek için Legendre denkleminin $m$ kez türevini alın. @fig:psv-harmonics bunları $l \le 3$ için gösteriyor.

::: figure fig:psv-harmonics {fig=n9-psv-harmonics width=0.85}
$l = 0, 1, 2, 3$ (satırlar) ve $m = 0, \dots, l$ (sütunlar) için $P_l^{(m)}(x_3) \, \mathrm{Re} \, (x_1 + i x_2)^m$ küresel harmonikleri. Koyu parçalar pozitif, açık renkli parçalar negatiftir. Düğüm kümesinde, yüksekliği sabit olan $l - m$ çember ve kutuplardan geçen $m$ çember vardır.
:::

## Laplace serisi

::: proposition prop:psv-laplace-series (Laplace serisi) {lean="none: needs the completeness of spherical harmonics on the sphere, which Mathlib does not have"}
$g$, $S$ üzerinde sınırlı ve ölçülebilir olsun ve $u$, birim yuvar üzerinde onun @eq:pgn-poisson-general Poisson integrali olsun. O zaman şu geçerlidir:
$$ u(r\omega) = \sum_{l=0}^\infty r^l Y_l(\omega) , \qquad Y_l(\omega) = \frac{2l+1}{4\pi} \int_S P_l(\omega \cdot y) \, g(y) \, dS(y) \qquad (\omega \in S, \ r < 1) , $$ {#eq:psv-laplace-series}
ve her $\rho < 1$ için yakınsama $r \le \rho$ üzerinde düzgündür. Burada $Y_l$, $g$'nin $l$ dereceli küresel harmonikler üzerine ortogonal izdüşümüdür. $g(y) = G(y_3)$ yalnızca yüksekliğe bağlıysa, $a_l = \frac{2l+1}{2} \int_{-1}^1 G P_l \, dt$ ile $Y_l(\omega) = a_l P_l(\omega_3)$'tür.
:::

::: proof
Çekirdek, @eq:psv-generating içindeki ikinci serinin $\frac{1}{4\pi}$ katıdır. Terimleri en çok $(2l+1) \rho^l$'dir, dolayısıyla terim terim integrali alınabilir ve yakınsama düzgündür. Lemma gereğince $r^l Y_l(\omega)$, $\mathcal{H}_l$'nin, katsayıları $y$'ye göre sürekli olan polinomlarının bir integralidir. Demek ki $\mathcal{H}_l$'dedir ve $Y_l$, $l$ dereceli bir küresel harmoniktir.

Şimdi $g$, $p \in \mathcal{H}_k$'den gelen, $k$ dereceli bir küresel harmonik olsun. @thm:pgn-dirichlet-ball gereğince Poisson integrali $p$'dir, dolayısıyla bütün $r < 1$ için $r^k g(\omega) = \sum_l r^l Y_l(\omega)$'dir. Buradan $Y_k = g$ ve $l \ne k$ için $Y_l = 0$'dır. Genel $g$ ve $l$ dereceli bir $Z$ harmoniği için $P_l(\omega \cdot y)$ çekirdeği simetriktir, dolayısıyla $\int_S Y_l Z \, dS = \int_S g Z \, dS$'dir. Böylece $g - Y_l$, $l$ dereceli bütün harmoniklere ortogonaldir.

$g$ yalnızca yüksekliğe bağlıysa $Y_l$ de öyledir, çünkü $\omega$ ve $y$ eksen çevresinde döndüğünde çekirdek değişmez. $r^l Y_l$, $p \in \mathcal{H}_l$'den gelsin. O zaman $Q(c) = p(\sqrt{1 - c^2}, 0, c)$ ile $Y_l = Q(c)$'dir. Yarım dönme $p$'yi değiştirmez, dolayısıyla karekökün yalnızca çift kuvvetleri geçer ve $Q$ bir polinomdur. @eq:psv-axial gereğince $P_l$'nin bir katıdır, yani $a_l P_l$'dir. $S$'nin $t$ ve $t + dt$ yükseklikleri arasındaki şeridinin alanı $2\pi \, dt$'dir. Demek ki izdüşüm, @eq:frob-legendre-norm gereğince $\int_{-1}^1 G P_l \, dt = a_l \int_{-1}^1 P_l^2 \, dt = \frac{2 a_l}{2l+1}$ verir.
:::

::: example ex:psv-hemisphere (Seri olarak sıcak üst yarı)
$S$'nin üst yarısında $g = 1$, alt yarısında $g = 0$ olsun. O zaman $a_l = \frac{2l+1}{2} \int_0^1 P_l \, dt$'dir ve şu geçerlidir:
$$ u = \frac12 + \frac34 \, r P_1(c) - \frac{7}{16} \, r^3 P_3(c) + \frac{11}{32} \, r^5 P_5(c) - \frac{75}{256} \, r^7 P_7(c) + \cdots . $$ {#eq:psv-hemisphere}
Eksen üzerinde, $\frac12$ yüksekliğinde bütün $P_l$'ler $1$'dir. Kısmi toplamlar $0.5$, $0.875$, $0.8203$, $0.8311$, $0.8288$'dir ve @ex:pgn-hemisphere örneğinin kesin değeri $0.8292$'dir. Kürenin kendisi üzerinde $r^l$ çarpanı yoktur ve @fig:psv-laplace-series toplamların orada hâlâ salındığını gösteriyor. $L^2(S)$'de $g$'ye yakınsarlar, ama düzgün yakınsamazlar, çünkü $g$'nin bir sıçraması vardır.
:::

::: figure fig:psv-laplace-series {fig=n9-psv-laplace-series width=0.9}
@eq:psv-hemisphere serisinin $l = 1$, $3$ ve $15$ derecelerine kadarki kısmi toplamları, eksenle yapılan $\varphi$ açısına göre, $0 \le \varphi \le \pi$. (a) Kürenin üzerinde, $r = 1$'de, $g$ verisiyle birlikte. (b) $l = 3$ ve $l = 15$ toplamlarının neredeyse çakıştığı $r = \frac12$'de.
:::

::: check chk:psv-sphere
1. Derecesi en çok $3$ olan kaç bağımsız küresel harmonik vardır?
2. $S$ üzerinde $x_3^2$'yi küresel harmoniklerin bir toplamı olarak yazın.
3. Birim küre üzerindeki sıcaklık $x_1 x_2$'dir. Onu yuvarın bir $x$ noktasında bulun.
4. @eq:psv-hemisphere serisi neden, çift sayı olan hiçbir $l \ge 2$ için $P_l$ içermez?
:::
