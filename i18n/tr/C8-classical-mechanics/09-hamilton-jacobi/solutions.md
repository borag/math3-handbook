---
title: "Çözümler"
source: content/C8-classical-mechanics/09-hamilton-jacobi/solutions.md
source_hash: "0f4aef31"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hjac-opening
1. $p = 2P$ ve $Q = 2q$'dur, dolayısıyla dönüşüm $(q, p) \mapsto (2q, \frac12p)$'dir.
2. $p = Pq$ ve $Q = \frac12q^2$'dir. Demek ki dönüşüm $(q, p) \mapsto (\frac12q^2, p/q)$'dur ve $dQ \wedge dP = q\,dq \wedge \bigl( \frac1qdp - \frac p{q^2}dq \bigr) = dq \wedge dp$'dir. Bu, $h(q) = \frac12q^2$'nin kotanjant yükseltmesidir.
3. $Q^i - q^i = \varepsilon\,\partial G/\partial P_i$ ve $p_i - P_i = \varepsilon\,\partial G/\partial q^i$'dir. Birinci mertebeden, $G$'yi $(q, p)$'de alabiliriz. Demek ki $Q - q = \varepsilon\,\partial G/\partial p$ ve $P - p = -\varepsilon\,\partial G/\partial q$'dur. Bu, $X_G$ alanı boyunca, yani $G$ için Hamilton denklemleri boyunca, $\varepsilon$ uzunluğunda bir adımdır.
:::

::: answer chk:hjac-equation
1. $\frac12\bigl( (\partial_xS)^2 + (\partial_yS)^2 \bigr) - 1/\sqrt{x^2 + y^2} = E$.
2. Hayır. Bir birim kütle için $K = P_1^2$ ile denklemi çözer, ama $P_2$'ye bağlı değildir. Karışık türevlerin matrisinin sıfırlardan oluşan bir sütunu vardır.
3. $K = P$ için $\frac12(S')^2 = P$ gerekir, dolayısıyla $P > 0$ ile $S = \pm\sqrt{2P}\,q$'dur. O zaman $Q = \pm q/\sqrt{2P}$'dir. Hızı $K'(P) = 1$'dir, dolayısıyla $Q$, noktanın $0$'da olmasından beri geçen süredir. $K = \frac12P^2$ için $S = qP$ alın. O zaman $Q = q$ konumdur ve hızı, $P$ hız vektörüdür. $S$'ye $P$'nin bir fonksiyonunu ekleyebiliriz. Bu, her hareket üzerinde $Q$'yu yalnızca bir sabit kadar kaydırır.
:::

::: answer chk:hjac-principal
1. Hız vektörü $(q - q_0)/(t - t_0)$'dır, dolayısıyla $\mathcal{S} = m\lvert q - q_0 \rvert^2/(2(t - t_0))$'dır. O zaman $\frac1{2m}\lvert \partial\mathcal{S}/\partial q \rvert^2 = m\lvert q - q_0 \rvert^2/(2(t - t_0)^2) = -\partial\mathcal{S}/\partial t$'dir.
2. $\partial\mathcal{S}/\partial q = \nu(q\cos\nu t - q_0)/\sin\nu t$'dir. Hareket, $p_0 = \nu(q - q_0\cos\nu t)/\sin\nu t$ ile $q(s) = q_0\cos\nu s + \frac{p_0}\nu\sin\nu s$'dir. Son momentumu $-\nu q_0\sin\nu t + p_0\cos\nu t = \nu\bigl( q\cos\nu t - q_0(\cos^2\nu t + \sin^2\nu t) \bigr)/\sin\nu t$, yani aynı değerdir.
3. Her $q$ için tek bir tane, çünkü $\sin\frac{3\pi}2 = -1$ ve dolayısıyla $p_0 = -q$'dur. Hareketler $t = \pi$'de kesişir, ama sonra yeniden ayrılır. İlk momentum, $\pi < t < 2\pi$ için de $(q, t)$'nin pürüzsüz bir fonksiyonudur ve orada $\mathcal{S}$ aynı formülle tanımlıdır. Ama etkinin bu hareketlerde bir minimumu yoktur.
:::

::: answer chk:hjac-separation
1. $P_j$'yi $j$ numaralı osilatörün enerjisi olarak alın. O zaman $w_j = \pm\sqrt{2P_j - \nu_j^2(q^j)^2}$ ve $K = P_1 + P_2$'dir.
2. $w_x = P_1$ ve $w_y = \pm\sqrt{2(E - by) - P_1^2}$'dir. $b \ne 0$ ve üstteki işaret için, $(P_1, E)$ parametreleri ve $K = E$ ile, $S = P_1x - \frac1{3b}\bigl( 2(E - by) - P_1^2 \bigr)^{3/2}$'dir.
3. Kapalı fonksiyon teoremi, $w_j$'ye göre çözmek için buna gerek duyar. Bir dönüş noktasında $\partial H/\partial p_r = p_r/m = 0$'dır. Orada iki $\pm\sqrt{\dots}$ çözümü birleşir ve ikisi de $r$'nin ve parametrelerin pürüzsüz bir fonksiyonu değildir.
:::

::: answer chk:hjac-kepler
1. Çembersel bir yörünge için $a = r_0$'dır. Demek ki $\Lambda = \sqrt{r_0}$ ve $\ell' = r_0^{-3/2}$'dir. $\Lambda = M$ ve $M_3$ momentumları vardır; $\lvert M_3 \rvert < M$ ise $h$ de vardır. $\ell$ ve $g$ açıları yoktur.
2. $M^2 = mka(1 - e^2) = \Lambda^2(1 - e^2)$'dir, dolayısıyla $e = \sqrt{1 - M^2/\Lambda^2}$'dir.
3. $M_3 = 0$, $\mathbf{M}$'nin $x_3$ eksenine ortogonal olduğu anlamına gelir, dolayısıyla yörünge düzlemi bu ekseni içerir. Biçim, odağı $\mathbf{0}$ olan herhangi bir koniktir. $0 < M$ olduğundan $0 < e < 1$ olan elipsler $\mathcal{D}$'dedir. $\vartheta$, $\varphi$ koordinatları böyle bir yörüngenin ekseni kestiği yerde bozulur, ama Delaunay değişkenleri bozulmaz.
:::

::: answer chk:hjac-two-centers
1. $(0, y)$'de durgun hâldeyken @eq:hjac-two-centers-f içindeki iki terim de $0$'dır, dolayısıyla $F = 0$'dır. $x$ ekseni üzerinde $xp_y - yp_x = 0$'dır, dolayısıyla $F = \frac12c^2p_x^2 + cx\bigl( \frac{k_1}{x + c} - \frac{k_2}{x - c} \bigr)$'dir.
2. $H = (p_\xi^2 + p_\eta^2)/(2c^2(\cosh^2\xi - \cos^2\eta))$ eliptik koordinatlardaki serbest parçacıktır ve $F = \frac12\bigl( (xp_y - yp_x)^2 + c^2p_x^2 \bigr)$'dir. Burada açısal momentum ve $p_x$'in ikisi de sabittir.
3. Doğru parçası üzerinde $\xi = 0$'dır, dolayısıyla $\cosh\xi = 1$'dir. Ama hareket boyunca $\cosh\xi \ge 1.926074$'tür.
:::

::: answer chk:hjac-fronts
1. Cepheler $0$ etrafındaki çemberlerdir. Işınlar $q' = \sqrt{2E}\,q/\lvert q \rvert$'yu çözer, dolayısıyla $\sqrt{2E}$ hızıyla dışarı doğru katedilen yarıçaplardır.
2. Alışılmış yarıçap yaklaşık $0.1/\sqrt{2(1 - y)}$'dir. Bu, $y = 0$'da $0.070711$, $y = \frac12$'de $0.1$'dir.
3. $S$, iki kutbu çıkarılmış küre üzerinde pürüzsüzdür. $U = 0$ ve $E = \frac12$ ile Jacobi metriği alışılmış metriktir. 3\. madde, iki nokta arasındaki bir meridyen yayının, $V$'de bu noktalar arasındaki başka her eğriden kısa olduğunu söyler. Farklı meridyenler üzerindeki iki nokta için uzunluğa yalnızca $S(q_1) - S(q_0)$ alt sınırını verir.
:::

## Alıştırmalar

::: solution exr:hjac-identity
$p_i = \partial S/\partial q^i = P_i$ ve $Q^i = \partial S/\partial P_i = q^i$'dir. İkinci fonksiyon için $p = P$ ve $Q = q + a$'dır; bu, konumların bir ötelemesidir.
:::

::: solution exr:hjac-swap
@prop:hjac-types gereğince $p = \partial S_1/\partial q = Q$ ve $P = -\partial S_1/\partial Q = -q$'dur. Bu dönüşüm için $\partial Q/\partial p = 1$, $\partial P/\partial p = 0$, $\partial Q/\partial q = 0$ ve $\partial P/\partial q = -1$'dir. Demek ki $S_1$ ve $S_4$ tipleri vardır. $P = -q$ ve $Q = p$ olduğundan $S_2(q, P)$ ya da $S_3(p, Q)$ fonksiyonu yoktur: bu çiftler koordinat değildir. $S_4(p, P) = pP$ fonksiyonu $q = -P$ ve $Q = p$ verir.
:::

::: solution exr:hjac-free
Denklem $\frac{\partial S}{\partial t} + \frac1{2m}\bigl\lvert \frac{\partial S}{\partial q} \bigr\rvert^2 = 0$'dır. Burada $\frac{\partial S}{\partial t} = -m\lvert q - P \rvert^2/(2t^2)$ ve $\frac{\partial S}{\partial q} = m(q - P)/t$'dir, dolayısıyla denklem sağlanır. Karışık türevlerin matrisi tersinir olan $-\frac mtI$'dır. Şimdi $Q = \partial S/\partial P = -m(q - P)/t$'dir. Demek ki $q(t) = P - \frac1mQt$'dir: $P$ parametresi $t = 0$'daki konum, $-Q$ ise momentumdur. Bu $S$, başlangıcı $q_0 = P$ olan baş fonksiyondur.
:::

::: solution exr:hjac-generating
1. $A = (\partial^2S/\partial q^i\,\partial P_j)$ olsun. $\alpha(q, P) = (q, \partial S/\partial q)$'nun türevinin determinantı $\det A$, $\beta(q, P) = (\partial S/\partial P, P)$'nin türevinin determinantı $\det A^{\mathsf T}$'dir. İkisi de $0$ değildir. @thm:inverse-function gereğince iki dönüşüm de $(q_0, P_0)$'ın bir komşuluğundan açık kümeler üzerine difeomorfizmalardır. Demek ki $\Phi = \beta \circ \alpha^{-1}$, $(q_0, p_0)$'ın bir komşuluğundan $(Q_0, P_0)$'ın bir komşuluğu üzerine bir difeomorfizmadır ve @eq:hjac-generating tam olarak $\Phi(\alpha(q, P)) = \beta(q, P)$ olduğunu söyler. @eq:hjac-ds denklemi $dS$'nin tanımıdır. Türevi $\alpha^*\bigl( \sum dq^i \wedge dp_i \bigr) = \beta^*\bigl( \sum dQ^i \wedge dP_i \bigr)$ verir. $\alpha$ bir difeomorfizma olduğundan $\Phi$ kanoniktir.
2. Şimdi $\alpha$, $D$ üzerinde birebirdir. Bir yerel difeomorfizmadır, dolayısıyla $\alpha(D)$ açıktır ve $\alpha^{-1}$ onun üzerinde pürüzsüzdür. O zaman $\Phi = \beta \circ \alpha^{-1}$, $\alpha(D)$'nin tamamı üzerinde tanımlıdır ve aynı hesapla kanoniktir. (Ancak $\beta$ birebirse birebirdir.)
3. $(q, p) \mapsto (q, P(q, p))$'nin türevinin determinantı $\det(\partial P/\partial p) \ne 0$'dır. Demek ki $(q, P)$, noktanın yakınında koordinatlardır. Bunlarda $\theta = p\,dq + Q\,dP$ formu için $d\theta = -\sum dq^i \wedge dp_i + \sum dQ^i \wedge dP_i = 0$'dır. @thm:drc-poincare-lemma gereğince $(q_0, P_0)$ etrafındaki bir yuvar üzerinde $dS = \theta$ olan bir $S$ vardır ve bu, @eq:hjac-generating demektir. Matrisi, $q$ sabit tutularak alınan $\partial p/\partial P$, yani $\partial P/\partial p$'nin tersidir, dolayısıyla tersinirdir. Böyle iki fonksiyonun diferansiyeli aynıdır, dolayısıyla bir yuvar üzerinde bir sabit kadar farklıdırlar.
:::

::: solution exr:hjac-oscillator
$E = \nu I$ koyun. O zaman $\lvert q \rvert < \sqrt{2I/\nu}$ için
$$ S(q, I) = \int_0^q\sqrt{2\nu I - \nu^2s^2}\,ds , \qquad Q = \frac{\partial S}{\partial I} = \int_0^q\frac{\nu\,ds}{\sqrt{2\nu I - \nu^2s^2}} = \arcsin\Bigl( q\sqrt{\frac{\nu}{2I}} \Bigr) , \qquad K(I) = \nu I . $$
$\varphi = Q$ ile $q = \sqrt{2I/\nu}\sin\varphi$ ve $p = \sqrt{2\nu I - \nu^2q^2} = \sqrt{2\nu I}\cos\varphi$ elde ederiz. Yeni denklemler $I' = 0$ ve $\varphi' = \nu$'dür. $\nu = 1$ için bunlar @ex:cano-polar örneğinin formülleridir. Üreteç fonksiyon yalnızca $p > 0$ olan $\lvert\varphi\rvert < \frac\pi2$ parçasını verir. $q$ ve $p$ formülleri bütün $\varphi$'ler için kanoniktir.
:::

::: solution exr:hjac-falling
Denklem $\frac12\bigl( (\partial_xS)^2 + (\partial_yS)^2 \bigr) + by = E$'dir. $2(E - by) > P_1^2$ kümesi üzerinde, hareketin yükselen parçası için,
$$ S = P_1x - \frac1{3b}\bigl( 2(E - by) - P_1^2 \bigr)^{3/2} . $$
$w = \sqrt{2(E - by) - P_1^2}$ olsun. O zaman $\partial S/\partial y = w$'dir ve $(P_1, w)$'nin $(P_1, E)$'ye göre türevlerinin matrisinin determinantı $1/w \ne 0$'dır. Burada $K = E$'dir. @thm:hjac-jacobi gereğince
$$ \frac{\partial S}{\partial E} = -\frac wb = t - t_0 , \qquad \frac{\partial S}{\partial P_1} = x + \frac{P_1w}b = Q^1 . $$
Demek ki $x = Q^1 + P_1(t - t_0)$'dır. $w^2 = b^2(t - t_0)^2$'den $y = \frac1b\bigl( E - \frac12P_1^2 \bigr) - \frac b2(t - t_0)^2$ elde ederiz. $P_1 \ne 0$ için $t - t_0 = (x - Q^1)/P_1$ koyun. Yörünge $y = \frac1b\bigl( E - \frac12P_1^2 \bigr) - \frac b{2P_1^2}(x - Q^1)^2$ parabolüdür. $-w$ ile, düşen parça onun öteki yarısını verir.
:::

::: solution exr:hjac-central
1. $w_r > 0$ olan yerde $r$, $t$'ye göre artandır, dolayısıyla hareketin değişkeni olarak $r$'yi kullanabiliriz. O zaman $\dfrac{d\theta}{dr} = \dfrac{\theta'}{r'} = \dfrac{M}{mr^2}\cdot\dfrac m{w_r} = \dfrac M{r^2w_r}$'dir. $r$'ye göre integral alın.
2. $M_3 = M\cos\iota$ ve $\sin^2\vartheta = 1 - \sin^2\iota\sin^2\psi$'dir. Demek ki $\sin^2\vartheta - \cos^2\iota = \sin^2\iota\cos^2\psi$'dir ve kök şudur:
$$ \sqrt{M^2 - \frac{M_3^2}{\sin^2\vartheta}} = \frac{M\sin\iota\cos\psi}{\sin\vartheta} . $$
$-\sin\vartheta\,d\vartheta = \sin\iota\cos\psi\,d\psi$'den $-d\vartheta/\text{kök} = d\psi/M$ elde ederiz. $s = \vartheta$ ve $s = \frac\pi2$ sınırları $\psi$ ve $0$'a karşılık gelir. Demek ki $M$'ye göre türev şudur:
$$ \int_\vartheta^{\pi/2}\frac{M\,ds}{\sqrt{M^2 - M_3^2/\sin^2s}} = \int_0^\psi d\psi' = \psi , $$
$M_3$'e göre türev ise $-\int_0^\psi\dfrac{\cos\iota}{\sin^2\vartheta}\,d\psi'$'dür. Hareket boyunca $mr^2\sin^2\vartheta\,\varphi' = M_3$ ve $mr^2\psi' = M$'dir. Demek ki $d\varphi/d\psi = \cos\iota/\sin^2\vartheta$'dır. Bu, büyük çember hakkında bir olgudur ve cismin onu nasıl katettiğine bağlı değildir. Düğümde $\varphi = h$ ve $\psi = 0$'dır. Demek ki integral $-(\varphi - h)$'dir.
:::

::: solution exr:hjac-running
$E = \frac12 \cdot 1.44 - 1 = -0.28$ ve $a = 1/0.56 = 25/14 = 1.785714$'tür. Demek ki $\Lambda = \sqrt a = 1.336306$ ve $\ell' = \Lambda^{-3} = 0.419066$'dır. $\mathbf{x} \cdot \mathbf{p} = 0$ ve $1 < a$ olduğundan cisim en yakın noktadan başlar. Demek ki $t = T/4 = 3.748330$'da $\ell = \pi/2$'dir. Bu anda $u - 0.44\sin u = \pi/2$'dir, dolayısıyla $u > \pi/2$'dir. Cisim en uzak noktaya daha yakındır: eksen boyunca $a(\cos u - e)$ koordinatı negatiftir (@sec:nwtn-kepler-equation), dolayısıyla $f > \pi/2$'dir. Cisim merkezin etrafındaki turun dörtte birinden fazlasını almıştır.
:::

::: solution exr:hjac-compute
| $N$ | $2t - T$ | $2\theta - 2\pi$ |
| --- | --- | --- |
| 1 | $0$ | $2.62 \cdot 10^{-3}$ |
| 2 | $0$ | $-7.60 \cdot 10^{-4}$ |
| 4 | $0$ | $-2.35 \cdot 10^{-6}$ |
| 8 | $0$ | $-2 \cdot 10^{-11}$ |

Burada $0$, $10^{-12}$'den küçük demektir. $U = -1/r$ için $s$ değişkeni eksantrik anomalidir ve $dt/ds = \sqrt a\,r = \sqrt a\,a(1 - e\cos s)$'dir. Bütün parçaların Gauss noktaları birlikte $s = \pi/2$'ye göre simetriktir ve $\cos s$ ona göre tek fonksiyondur. Demek ki kosinüs $0$ verir ve sabitin integrali kesin olarak alınır. Bu yalnızca $s_1 = \pi$ için olur. Açı için $d\theta/ds$, bir sabit çarpı $1/(1 - e\cos s)$'dir ve hata $N$ ile hızla azalır, ama $0$ değildir. Paketteki fonksiyon `examples/C8/hamjac` içindeki `Quadrature`'dır.
:::

::: solution exr:hjac-lean
Lemma üç olgu ister: $f$ aralık üzerinde integrallenebilirdir, $f$, $x$'in yakınında ölçülebilirdir ve $f$, $x$'te süreklidir. Hepsi $f$'nin sürekliliğinden çıkar.

```lean
example (f : ℝ → ℝ) (hf : Continuous f) (x : ℝ) :
    HasDerivAt (fun u => ∫ s in (0 : ℝ)..u, f s) (f x) x :=
  intervalIntegral.integral_hasDerivAt_right (hf.intervalIntegrable 0 x)
    (hf.stronglyMeasurableAtFilter _ _) hf.continuousAt
```
:::

::: solution exr:hjac-time
$(q, P, t)$'yi durumlar ve zamanlar uzayının koordinatları olarak kullanın. @eq:hjac-mixed gereğince bu, tanım kümesinin her noktasının yakınında mümkündür. O zaman $dS = p\,dq + Q\,dP + \frac{\partial S}{\partial t}dt$'dir. İki tarafın $d$'sini alın ve $d\frac{\partial S}{\partial t} = dK - dH$'yi kullanın. Sonuç şudur:
$$ \sum_i dq^i \wedge dp_i + dH \wedge dt = \sum_i dQ^i \wedge dP_i + dK \wedge dt . $$
Bu forma $\Omega_H$ deyin. Teğet vektörü $V$ olan bir $(q(t), p(t), t)$ eğrisi, ancak ve ancak $i_V\Omega_H = 0$ ise $H$ için Hamilton denklemlerini çözer. Gerçekten de $V$'nin bileşenleri $q'$, $p'$ ve $1$'dir, dolayısıyla
$$ i_V\Omega_H = \sum_i \Bigl( q'^i - \frac{\partial H}{\partial p_i} \Bigr) dp_i - \sum_i \Bigl( p_i' + \frac{\partial H}{\partial q^i} \Bigr) dq^i + c\,dt $$
burada $c$ bir sayıdır. $i_V\Omega_H = 0$ ise parantezlerin hepsi $0$'dır. Parantezler $0$ ise $c = i_V\Omega_H(V) = \Omega_H(V, V) = 0$'dır, dolayısıyla $i_V\Omega_H = 0$'dır. Birinci denklemin sağ tarafı, $(Q, P)$ ve $K$ ile aynı biçimdedir. Demek ki aynı eğri üzerindeki aynı koşul, $(Q(t), P(t))$'nin $K$ için Hamilton denklemlerini çözdüğünü söyler.
:::

::: solution exr:hjac-jacobi
$S$'nin bütün türevleri $(q(t), P, t)$'de, $H$'ninkiler $(q(t), p(t), t)$'de alınır.

1. @eq:hjac-jacobi denkleminin $t$'ye göre, @eq:hjac-time denkleminin $P_i$'ye göre türevini alın:
$$ \sum_j\frac{\partial^2S}{\partial P_i\,\partial q^j}q'^j + \frac{\partial^2S}{\partial P_i\,\partial t} = 0 , \qquad \frac{\partial^2S}{\partial P_i\,\partial t} + \sum_j\frac{\partial H}{\partial p_j}\frac{\partial^2S}{\partial P_i\,\partial q^j} = 0 . $$
Çıkarın. O zaman bütün $i$'ler için $\sum_j\frac{\partial^2S}{\partial P_i\,\partial q^j}\bigl( q'^j - \frac{\partial H}{\partial p_j} \bigr) = 0$'dır. Matris tersinirdir, dolayısıyla $q'^j = \partial H/\partial p_j$'dir. Sonra $p_i(t) = \partial S/\partial q^i$'nin $t$'ye göre, @eq:hjac-time denkleminin $q^i$'ye göre türevini alın:
$$ p_i' = \sum_j\frac{\partial^2S}{\partial q^i\,\partial q^j}q'^j + \frac{\partial^2S}{\partial q^i\,\partial t} , \qquad \frac{\partial^2S}{\partial q^i\,\partial t} + \frac{\partial H}{\partial q^i} + \sum_j\frac{\partial H}{\partial p_j}\frac{\partial^2S}{\partial q^i\,\partial q^j} = 0 . $$
$q'^j = \partial H/\partial p_j$ ile ikisi $p_i' = -\partial H/\partial q^i$ verir.
2. $Q^i = \frac{\partial S}{\partial P_i}(q_0, P, t_0)$ koyun. @eq:hjac-complete ve @thm:implicit-function gereğince @eq:hjac-jacobi denklemlerinin $t_0$'ın yakınında, $\tilde{q}(t_0) = q_0$ olan pürüzsüz bir $\tilde{q}(t)$ çözümü vardır. 1\. madde gereğince $\tilde{q}(t)$ ve $\tilde{p}(t) = \frac{\partial S}{\partial q}(\tilde{q}(t), P, t)$ Hamilton denklemlerini çözer. Başlangıç değerleri $q_0$ ve $p_0$'dır. Bir çözümü başlangıç değerleri belirler, dolayısıyla bu, sözü edilen harekettir.
3. @eq:hjac-kp gereğince yeni koordinatlarda $H$, $K(P)$'dir. Dönüşüm $t$'ye bağlı değildir, dolayısıyla @prop:hjac-time gereğince hareketler $K$ için Hamilton denklemlerini çözer. Bunlar $P_i' = -\partial K/\partial Q^i = 0$ ve $Q'^i = \partial K/\partial P_i$'dir. $P$ sabit olduğundan sağ taraf sabittir. Demek ki $Q^i(t) = Q^i(0) + \frac{\partial K}{\partial P_i}t$ ve $Q^i = \frac{\partial S}{\partial P_i}(q(t), P)$'dir.
:::

::: solution exr:hjac-principal-function
Hamilton denklemlerinin çözümü $s$'ye ve ilk momentuma pürüzsüz bağlıdır; ilk momentum da $(q, t)$'nin pürüzsüz bir fonksiyonudur. Demek ki $\gamma_{q, t}(s)$, $(q, t, s)$'ye göre pürüzsüzdür ve $\mathcal{S}$ pürüzsüzdür.

*$q$'ya göre türev.* $t$'yi sabit tutun ve $q^i$'yi $\varepsilon$ kadar değiştirin. $\gamma_{q + \varepsilon e_i, t}$ eğrileri, $[t_0, t]$ üzerinde $\gamma = \gamma_{q, t}$'nin bir varyasyonudur. Uçlar $q_0$ ve $q + \varepsilon e_i$ olduğundan $h = \partial_\varepsilon\gamma$ alanı için $h(t_0) = 0$ ve $h(t) = e_i$'dir. @thm:varp-first-variation gereğince etkinin türevi, $t$'deki $L_v \cdot h$ uç teriminden $t_0$'daki çıkarılıp bir hareket için $0$ olan bir integral eklenerek elde edilir. Demek ki $\partial\mathcal{S}/\partial q^i = p_i$'dir.

*$t$'ye göre türev.* $q$'yu sabit tutun ve $h(s) = \partial_t\gamma_{q, t}(s)$ olsun. Yine $h(t_0) = 0$'dır. $\gamma_{q, t}(t) = q$'nun $t$'ye göre türevini alın. Bu, $\gamma_{q, t}'(t) + h(t) = 0$ verir, dolayısıyla $v$ son hız vektörü olmak üzere $h(t) = -v$'dir. @eq:hjac-principal içinde hem üst sınır hem de eğri $t$'ye bağlıdır. Demek ki
$$ \frac{\partial\mathcal{S}}{\partial t} = L(q, v, t) + p \cdot h(t) = L - p \cdot v = -H(q, p, t) . $$
Bunlar birlikte @eq:hjac-dprincipal eşitliğidir. Son formülde $p = \partial\mathcal{S}/\partial q$ koyun. Sonuç @eq:hjac-time denklemidir.
:::

::: solution exr:hjac-turning
@lem:li-differentiate-under gereğince, pürüzsüz $h = \int_0^1\frac{\partial g}{\partial r}(\rho + \tau(s - \rho), P)\,d\tau$ fonksiyonuyla $g(s, P) = (s - \rho)\,h(s, P)$'dir. $h = \partial g/\partial r$ olan $s = \rho$'da ve $g > 0$ olan $\rho < s < R$ için $h > 0$'dır. $s = \rho + y^2$ koyun. O zaman $F = G(\sqrt{r - \rho(P)}, P)$'dir; burada
$$ G(x, P) = \int_0^x2y^2\sqrt{h(\rho + y^2, P)}\,dy . $$
$G$ pürüzsüzdür, dolayısıyla $F$, $r > \rho$ için pürüzsüzdür. $r_1$, $\rho(P)$ ile $r$ arasında olsun. $[r_1, r]$ üzerinde integralin içinde türev alabiliriz, dolayısıyla $\partial_{P_j}F(r, P) - \partial_{P_j}F(r_1, P)$, $\frac{\partial g/\partial P_j}{2\sqrt g}$'nin $r_1$'den $r$'ye integralidir. $r_1 \to \rho(P)$ olsun ve $x = \sqrt{r_1 - \rho}$ koyun. O zaman
$$ \partial_{P_j}F(r_1, P) = \partial_{P_j}G - \frac{\partial_{P_j}\rho}{2x}\,\partial_xG \to 0 , $$
çünkü $\partial_{P_j}G = O(x^3)$ ve $\partial_xG = O(x^2)$'dir. İntegral $\rho$'da yakınsaktır, çünkü integrand en çok bir sabit çarpı $1/\sqrt{s - \rho}$'dur.
:::

::: solution exr:hjac-two-centers
1. $\cosh(\xi + i\eta) = \cosh\xi\cos\eta + i\sinh\xi\sin\eta$ formülü $x + iy = c\cosh(\xi + i\eta)$'yı verir. Türevi $c\sinh(\xi + i\eta)$'dır ve mutlak değerinin karesi $D = c^2(\cosh^2\xi - \cos^2\eta)$'dır. Demek ki $dx^2 + dy^2 = D(d\xi^2 + d\eta^2)$'dir ve kinetik enerji $(p_\xi^2 + p_\eta^2)/(2D)$'dir. @eq:hjac-elliptic-distances gereğince $D = r_1r_2$'dir. Demek ki
$$ -\frac{k_1}{r_1} - \frac{k_2}{r_2} = -\frac{k_1r_2 + k_2r_1}D = \frac{-c(k_1 + k_2)\cosh\xi + c(k_1 - k_2)\cos\eta}D . $$
2. Bu, @prop:hjac-separation önermesinin şunlarla 2. durumudur:
$$ \begin{gathered} A_1 = \tfrac12p_\xi^2 - c(k_1 + k_2)\cosh\xi , \quad A_2 = \tfrac12p_\eta^2 + c(k_1 - k_2)\cos\eta , \\ B_1 = c^2\cosh^2\xi , \quad B_2 = -c^2\cos^2\eta . \end{gathered} $$
$\beta = -F$ ile @eq:hjac-quotient denklemleri @eq:hjac-two-centers-momenta denklemleridir.
3. Doğru parçasının dışında $F = -(A_1 - HB_1) = A_2 - HB_2$ olsun. $A_1$ ve $B_1$ fonksiyonları yalnızca $(\xi, p_\xi)$'ye, $A_2$, $B_2$ ise yalnızca $(\eta, p_\eta)$'ya bağlıdır. Demek ki $HD = A_1 + A_2$ ve $D = B_1 + B_2$ olmak üzere $\{A_1, HD\} = \{A_1, A_1 + A_2\} = 0$ ve $\{B_1, HD\} = \{B_1, A_1\}$'dir. Çarpım kuralı gereğince
$$ D\{A_1, H\} = -H\{A_1, B_1\} , \qquad D\{B_1, H\} = \{B_1, A_1\} . $$
Demek ki $D\{A_1 - HB_1, H\} = -H\{A_1, B_1\} - H\{B_1, A_1\} = 0$'dır ve $F$ her hareket boyunca sabittir.

   Şimdi $F = \frac12p_\eta^2 + c(k_1 - k_2)\cos\eta + Hc^2\cos^2\eta$'yı $x$, $y$ cinsinden hesaplayın. $p_\eta = -c\cosh\xi\sin\eta\,p_x + c\sinh\xi\cos\eta\,p_y$'den ve @eq:hjac-elliptic formüllerinden, çarpımları açarak, şu elde edilir:
$$ p_\eta^2 + c^2\cos^2\eta\,(p_x^2 + p_y^2) - (xp_y - yp_x)^2 = c^2p_x^2\bigl( \cos^2\eta + \cosh^2\xi\sin^2\eta - \sinh^2\xi\sin^2\eta \bigr) = c^2p_x^2 . $$
Geri kalan $c\cos\eta\bigl( k_1(1 - \frac{c\cos\eta}{r_1}) - k_2(1 + \frac{c\cos\eta}{r_2}) \bigr)$'dir. $r_1 - c\cos\eta = r_2 + c\cos\eta = c\cosh\xi$ olduğundan bu, $c\cos\eta \cdot c\cosh\xi\,(k_1/r_1 - k_2/r_2) = cx(k_1/r_1 - k_2/r_2)$'dir. Bu, @eq:hjac-two-centers-f formülüdür. Formül iki merkezin dışında pürüzsüzdür; $\{F, H\}$ de öyle. Bu parantez, doğru parçasının dışındaki bütün durumlarda $0$'dır. Bu durumlar yoğundur, dolayısıyla parantez doğru parçası üzerinde de $0$'dır.
:::

::: solution exr:hjac-parabolic
Burada $x + iy = \frac12(\sigma + i\tau)^2$'dir, dolayısıyla $dx^2 + dy^2 = (\sigma^2 + \tau^2)(d\sigma^2 + d\tau^2)$'dir. $x = \frac12(\sigma^4 - \tau^4)/(\sigma^2 + \tau^2)$ ve $1/r = 2/(\sigma^2 + \tau^2)$ ile
$$ H = \frac{\frac12p_\sigma^2 + \frac12p_\tau^2 - 2k + \frac b2(\sigma^4 - \tau^4)}{\sigma^2 + \tau^2} . $$
Bu, @prop:hjac-separation önermesinin 2. durumudur. $-2k$'nin yarısını her parçaya koyarız. Momentumlar şunlardır:
$$ \tfrac12p_\sigma^2 = E\sigma^2 + k - \tfrac b2\sigma^4 + \beta , \qquad \tfrac12p_\tau^2 = E\tau^2 + k + \tfrac b2\tau^4 - \beta . $$
@exr:hjac-two-centers alıştırmasındaki gibi $\beta$ hareket boyunca sabittir. $E$'yi kaldırmak için birinci denklemi $\tau^2$ ile, ikincisini $\sigma^2$ ile çarpın ve çıkarın:
$$ (\sigma^2 + \tau^2)\beta = \tfrac12(\tau^2p_\sigma^2 - \sigma^2p_\tau^2) + k(\sigma^2 - \tau^2) + \tfrac b2\sigma^2\tau^2(\sigma^2 + \tau^2) . $$
$p_\sigma = \sigma p_x + \tau p_y$ ve $p_\tau = -\tau p_x + \sigma p_y$'den $\tau p_\sigma + \sigma p_\tau = (\sigma^2 + \tau^2)p_y$ ve $\tau p_\sigma - \sigma p_\tau = 2\sigma\tau p_x - (\sigma^2 - \tau^2)p_y = -2M$ elde ederiz. Demek ki $\beta = -p_yM + kx/r + \frac12by^2$'dir. Dolayısıyla $p_yM - kx/r - \frac12by^2 = -\beta$ sabittir. $b = 0$ için bu, bir birim kütlenin Runge-Lenz vektörünün birinci bileşenidir. Koordinatlar $\sigma = \tau = 0$ merkezinde bozulur.
:::

::: solution exr:hjac-optics
1. Birinci varyasyonda başlangıç da hareket eder ve $-p_0 \cdot h(t_0)$ uç terimini verir. Demek ki iki ucun baş fonksiyonu için $d\mathcal{S} = p\,dq - p_0\,dq_0 - E\,dt$'dir. $W = \mathcal{S} + Et$ ile $dW = p\,dq - p_0\,dq_0 + t\,dE$ elde ederiz. İki uçtaki enerji $E$'dir, dolayısıyla
$$ \frac1{2m}\Bigl\lvert \frac{\partial W}{\partial q} \Bigr\rvert^2 + U(q) = E , \qquad \frac1{2m}\Bigl\lvert \frac{\partial W}{\partial q_0} \Bigr\rvert^2 + U(q_0) = E . $$
2. Jacobi metriğindeki uzunluk $\int\sqrt{2m(E - U)}\,d\lvert q \rvert$'dur. @thm:varp-jacobi-metric gereğince $E$ enerjili hareketler, $U < E$ olan yerde, parametre farkıyla, onun durağan eğrileridir. Demek ki $\mathsf{n} = \sqrt{2m(E - U)}$'dur. $\mathsf{n}$'nin sabit bir katının ışınları aynıdır.
3. $A = \sqrt{s + b\rho}$, $B = \sqrt{s - b\rho}$ olsun, $e$, $y$ ekseninin birim vektörü ve $n = (q - q_0)/\rho$ olsun. O zaman $\partial s/\partial q = -be$ ve $\partial\rho/\partial q = n$'dir, dolayısıyla
$$ \frac{\partial W}{\partial q} = \tfrac12A(n - e) + \tfrac12B(n + e) . $$
Şimdi $(n - e) \cdot (n + e) = 0$, $\lvert n - e \rvert^2 = 2 - 2n \cdot e$ ve $\lvert n + e \rvert^2 = 2 + 2n \cdot e$'dir. Demek ki
$$ \Bigl\lvert \frac{\partial W}{\partial q} \Bigr\rvert^2 = \tfrac12(A^2 + B^2) - \tfrac12(A^2 - B^2)\,n \cdot e = s - b\rho\,n \cdot e = s - b(y - y_0) = 2(E - by) . $$
$q$ ile $q_0$ yer değiştirdiğinde $W$ formülü değişmez. Demek ki ikinci denklem de geçerlidir.
:::

::: solution exr:hjac-ellipsoid
1. $\phi(\mu) = \sum x_i^2/(a_i - \mu) - 1$ olsun. Kutuplar arasındaki her aralıkta artandır ve $(a_3, a_2)$ üzerinde ve $(a_2, a_1)$ üzerinde $-\infty$'dan $+\infty$'a gider. Demek ki bunların her birinde tek bir kök vardır. $(-\infty, a_3)$ üzerinde $-1$'den $+\infty$'a artar ve, nokta elipsoit üzerinde olduğundan, kökü $0$'dır. Payın derecesi $3$'tür, dolayısıyla başka kök yoktur ve
$$ 1 - \sum_i\frac{x_i^2}{a_i - \mu} = \frac{\mu(\mu - \mu_1)(\mu - \mu_2)}{\prod_i(\mu - a_i)} , \qquad x_i^2 = \frac{a_i(a_i - \mu_1)(a_i - \mu_2)}{\prod_{j \ne i}(a_i - a_j)} . $$
İkinci formül $\mu = a_i$'deki rezidüleri karşılaştırır.
2. $x_i^2$ formülünün logaritması $\partial x_i/\partial\mu_k = -\frac12x_i/(a_i - \mu_k)$ verir. Demek ki
$$ \begin{gathered} \frac{\partial x}{\partial\mu_1} \cdot \frac{\partial x}{\partial\mu_2} = \frac14\sum_i\frac{x_i^2}{(a_i - \mu_1)(a_i - \mu_2)} = \frac{\phi(\mu_1) - \phi(\mu_2)}{4(\mu_1 - \mu_2)} = 0 , \\ \Bigl\lvert \frac{\partial x}{\partial\mu_k} \Bigr\rvert^2 = \tfrac14\sum_i\frac{x_i^2}{(a_i - \mu_k)^2} = \tfrac14\phi'(\mu_k) . \end{gathered} $$
1\. maddenin birinci formülünün sıfırlarında türevini alın: $\phi'(\mu_1) = -\mu_1(\mu_1 - \mu_2)/\prod_i(\mu_1 - a_i) = -\mu_1(\mu_2 - \mu_1)/\prod_i(a_i - \mu_1)$. Demek ki $\lvert\partial x/\partial\mu_1\rvert^2 = (\mu_2 - \mu_1)/A(\mu_1)$'dir. Aynı yolla $\lvert\partial x/\partial\mu_2\rvert^2 = -(\mu_2 - \mu_1)/A(\mu_2)$'dir. $A(\mu_1) > 0 > A(\mu_2)$ olduğundan ikisi de pozitiftir. Koordinatlar ortogonaldir, dolayısıyla $H$, $p_k^2$'lerin bu karelere bölümlerinin toplamının yarısıdır; bu da verilen formüldür.
3. Bu, $B_1 = -\mu_1$ ve $B_2 = \mu_2$ ile @prop:hjac-separation önermesinin 2. durumudur. İki parça da, $(\mu_1, p_1)$ için ve $(\mu_2, p_2)$ için, aynı $\frac12A(\mu)p^2 + E\mu = \beta$ denklemini verir. Demek ki
$$ S = \sum_{k = 1}^2\int\sqrt{\frac{2(\beta - E\mu_k)}{A(\mu_k)}}\,d\mu_k = \sum_{k = 1}^2\int\sqrt{\frac{\mu_k(E\mu_k - \beta)}{2\prod_i(a_i - \mu_k)}}\,d\mu_k , $$
burada her kökün bir işareti vardır. Jeodezikler $\partial S/\partial\beta = \text{sabit}$'tir ve $\partial S/\partial E = t + \text{sabit}$ zamanı verir. İntegraller, $\mu$'ye göre $5$'inci dereceden bir polinomun karekökünü içerir.
:::
