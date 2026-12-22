---
title: Alıştırmalar
source: content/N5-complex-analysis/13-elliptic/exercises.md
source_hash: "ac422f57"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ell-periods-orders {level=1}
$\Lambda$ için şu eliptik fonksiyonların her birinin mertebesini bulun: (a) $\wp^2$; (b) $\wp'^2$; (c) $\wp(2z)$; (d) $\frac{1}{\wp - e_1}$; (e) $\wp(z) + \wp(z + \frac{\omega_1}{2})$. Her durumda bir temel paralelkenardaki kutupları verin.
:::

::: exercise exr:ell-laurent {level=1}
$\mathbb{Z} + \mathbb{Z} i$ kare kafesi için @chk:ell-differential-equation içindeki $g_2 = 4 e_1^2 \approx 189.07$ değerini ve $G_6 = 0$ eşitliğini kullanarak $\wp$ fonksiyonunun $0$ noktasındaki Laurent serisini $z^4$ terimine kadar yazın. $\wp(0.1)$ değerini tahmin edin ve bir sonraki terimi @exr:ell-g8 alıştırmasını kullanarak sınırlayın.
:::

::: exercise exr:ell-real-cubics {level=1}
Her kübik için $g_2^3 - 27 g_3^2$ değerini hesaplayın, bir eliptik eğri tanımlayıp tanımlamadığını söyleyin ve gerçek noktalarının kabaca bir çizimini yapın: (a) $y^2 = 4x^3 - 4x$; (b) $y^2 = 4x^3 - 4$; (c) $y^2 = 4x^3$. (c) için tekil noktayı bulun ve $t \mapsto (t^{-2}, -2t^{-3})$ dönüşümünün $\mathbb{C} \setminus \{ 0 \}$ kümesini eğrinin diğer noktalarının üzerine örten biçimde gönderdiğini gösterin.
:::

::: exercise exr:ell-half-period-shift {level=2}
Şunu gösterin:
$$ \wp \left( z + \frac{\omega_1}{2} \right) - e_1 = \frac{(e_1 - e_2)(e_1 - e_3)}{\wp(z) - e_1} . $$
İki tarafın sıfırlarını ve kutuplarını karşılaştırın ve $z = \frac{\omega_2}{2}$ noktasında değerlendirin.
:::

::: exercise exr:ell-duplication {level=2}
@eq:ell-duplication ve @eq:ell-wp-second kullanarak şunu gösterin:
$$ \wp(2z) = \frac{\wp^4 + \frac12 g_2 \wp^2 + 2 g_3 \wp + \frac{1}{16} g_2^2}{4 \wp^3 - g_2 \wp - g_3} , \qquad \wp = \wp(z) . $$
Her iki tarafın mertebesini @exr:ell-periods-orders alıştırmasını kullanarak kontrol edin.
:::

::: exercise exr:ell-agm-quadratic {level=2}
@eq:ell-agm-quadratic eşitliğini ispatlayın. $a = \sqrt 2$ ve $b = 1$ için $a_n - b_n \le 8 \, (\frac{\sqrt2 - 1}{8})^{2^n}$ olduğunu gösterin ve $M(\sqrt 2, 1)$ değerini $100$ basamağa kadar vermek için kaç adım gerektiğini bulun.
:::

::: exercise exr:ell-pendulum-90 {level=2}
Bir sarkaç $\theta_0 = 90^\circ$ açısına kadar salınıyor. @eq:ell-agm ile $M(1, \frac{1}{\sqrt 2})$ değerini elle altı basamağa kadar hesaplayın, sonra $K(\frac{1}{\sqrt 2})$ değerini ve $T/T_0$ oranını bulun. $L = 1$ m ve $g = 9.81$ m/s² için $T$ ve $T_0$ değerlerini verin.
:::

::: exercise exr:ell-g8 {level=2}
@eq:ell-wp-second eşitliğinin iki tarafındaki $z^4$ katsayılarını karşılaştırın ve $G_8 = \frac37 G_4^2$ olduğunu gösterin. $k \ge 4$ olan her $G_{2k}$ değerinin neden $G_4$ ve $G_6$ cinsinden rasyonel katsayılı bir polinom olduğunu açıklayın.
:::

::: exercise exr:ell-j-real {level=2}
(a) $g_2(\bar\Lambda) = \overline{g_2(\Lambda)}$ ve $g_3(\bar\Lambda) = \overline{g_3(\Lambda)}$ olduğunu gösterin; burada $\bar\Lambda$ eşleniklerin kümesidir. (b) Sanal eksen üzerindeki $\tau$ için ve $\operatorname{Re} \tau = \pm \frac12$ için $\bar\Lambda_\tau = \Lambda_\tau$ olduğunu, $|\tau| = 1$ için ise $\bar\Lambda_\tau = \tau^{-1} \Lambda_\tau$ olduğunu gösterin. (c) $j$ fonksiyonunun $F$ bölgesinin sınırında ve sanal eksen üzerinde gerçek olduğu sonucunu çıkarın.
:::

::: exercise exr:ell-legendre {level=3}
$\zeta(z) = \frac1z + \sum_{\omega \ne 0} \left( \frac{1}{z - \omega} + \frac{1}{\omega} + \frac{z}{\omega^2} \right)$ olsun; buna *Weierstrass zeta fonksiyonu* denir. (a) Serinin $\mathbb{C} \setminus \Lambda$ üzerinde yerel düzgün yakınsak olduğunu ve $\zeta' = -\wp$ olduğunu gösterin. (b) $k = 1, 2$ için $\zeta(z + \omega_k) - \zeta(z)$ farkının bir $\eta_k$ sabiti olduğunu gösterin. (c) $\operatorname{Im}(\omega_2/\omega_1) > 0$ iken @fig:ell-parallelogram-contour içindeki gibi $\zeta$ fonksiyonunun bir paralelkenar boyunca integralini alın ve Legendre bağıntısını ispatlayın: $\eta_1 \omega_2 - \eta_2 \omega_1 = 2\pi i$. (d) $\wp$ fonksiyonunun eliptik bir ilkeli olmadığı sonucunu çıkarın.
:::

::: exercise exr:ell-period-group {level=3}
$G$, $\mathbb{C}$ içinde ayrık bir alt grup olsun. $G$ grubunun $\{ 0 \}$, $\omega \ne 0$ için $\mathbb{Z} \omega$ grubu ya da bir kafes olduğunu ispatlayın. ($\omega_1 \in G \setminus \{ 0 \}$ elemanını modülü en küçük olacak şekilde seçin. $G \not\subseteq \mathbb{R}\omega_1$ ise $\omega_2 \in G \setminus \mathbb{R}\omega_1$ elemanını modülü en küçük olacak şekilde seçin ve $\omega_1$ ile $\omega_2$ tarafından gerilen paralelkenardaki bir $G$ noktasının bir köşe olduğunu gösterin.)
:::

::: exercise exr:ell-rectangle {level=3}
$\omega_1 > 0$ ve $\operatorname{Im} \omega_2 > 0$ olan $\omega_2 \in i\mathbb{R}$ için $R$, köşeleri $0$, $\frac{\omega_1}{2}$, $\frac{\omega_1 + \omega_2}{2}$, $\frac{\omega_2}{2}$ olan açık dikdörtgen olsun. $\wp$ fonksiyonunun $R$ kümesini alt yarı düzlemin üzerine birebir ve örten biçimde gönderdiğini gösterin. $\wp(\bar z) = \overline{\wp(z)}$, $\wp(-z) = \wp(z)$ eşitliklerini ve $\wp$ fonksiyonunun mertebesini kullanın. @alg:conf-schwarz-christoffel içindeki bir dikdörtgeni yarı düzleme gönderen dönüşümle karşılaştırın.
:::

::: exercise exr:ell-group-law {level=4 source=mckeanmoll1997}
(a) @eq:ell-group-law eşitliğini @thm:ell-addition teoreminin dışarıda bıraktığı durumlarda ispatlayın: teğet doğru ile $w \equiv z$, düşey doğru ile $w \equiv -z$ ve $w \equiv 0$ durumları. (b) Kiriş çiziminin $E$ kümesini değişmeli bir grup yaptığı sonucunu çıkarın. (c) $y^2 = 4x^3 - 4x + 4$ eğrisinde $P = (0, 2)$ ve $Q = (1, 2)$ olsun. Kiriş çiziminin formüllerinden $(P + P) + Q$ ve $P + (P + Q)$ değerlerini hesaplayın ve eşit olduklarını kontrol edin.
:::

::: exercise exr:ell-lemniscate {level=4 source=abel1827b}
$(x^2 + y^2)^2 = x^2 - y^2$ lemniskatının orijinden, orijine uzaklığı $r$ olan bir noktaya kadar olan yayının uzunluğu $u = \int_0^r \frac{dt}{\sqrt{1 - t^4}}$ değeridir. $[0, \frac{\varpi}{2}]$ aralığında ters fonksiyon için $r = \operatorname{sl}(u)$ yazın; burada $\varpi$ değeri @exr:conf-lemniscate içindedir. (a) $t = s^{-1/2}$ yerine koyun ve $\operatorname{sl}(u)^2 = 1/\wp(u)$ olduğunu gösterin; burada $\wp$ için $g_2 = 4$ ve $g_3 = 0$ alınır. (b) Bu $\wp$ fonksiyonunun kafesinin $\mathbb{Z}\varpi + \mathbb{Z} i\varpi$ olduğunu ve $\varpi = \pi / M(\sqrt2, 1)$ olduğunu gösterin. (c) @exr:ell-duplication alıştırmasını kullanarak $\operatorname{sl}(\frac{\varpi}{4})^2 = \sqrt 2 - 1$ olduğunu gösterin. Böylece ilk çeyreğin yayını ikiye bölen nokta cetvel ve pergelle çizilebilir.
:::

::: exercise exr:ell-wp-compute {level=2 compute=true}
@alg:ell-wp için yazılmış programı $\omega_1 = 1$, $\omega_2 = 0.4 + 1.1i$ ve $z = 0.3 + 0.2i$ için $n = 25, 50, 100, 200$ değerleriyle çalıştırın. $g_2$ ve $g_3$ değerlerini aynı kesme sınırıyla hesaplayın ve $|\wp'^2 - 4\wp^3 + g_2\wp + g_3|$ değerini yazdırın. Bu değer $n$ ile ne kadar hızlı azalıyor? $\wp'$ fonksiyonunun üç yarım periyotta neredeyse sıfır olduğunu kontrol edin.
:::

::: exercise exr:ell-lean {level=2 lean=true}
Mathlib'de bir kafes bir `PeriodPair` olan `L` ile verilir ve `L.weierstrassP` ile `L.derivWeierstrassP` sırasıyla $\wp$ ve $\wp'$ fonksiyonlarıdır. @prop:ell-distinct-roots ispatındaki gibi $\wp$ fonksiyonunun çift olduğunu ve $\wp'(\frac{\omega_1}{2}) = 0$ olduğunu ispatlayın. `PeriodPair.weierstrassP_neg`, `PeriodPair.derivWeierstrassP_neg` ve `PeriodPair.derivWeierstrassP_add_coe` ifadelerini kullanın.
:::

::: lean exr:ell-lean
:::
