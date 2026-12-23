---
title: "Maksimum ilkesi"
source: content/N9-partial-differential-equations/05-heat-equation/05-pht-maximum.md
source_hash: "1a47f49f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## En büyük değer nerededir

Bir levhanın biçimi $U$'dur. Kenarındaki ve başlangıçtaki sıcaklığı en çok $M$'dir ve levhanın ısı kaynağı yoktur. İçerideki bir nokta herhangi bir anda $M$'den daha sıcak olabilir mi? Hayır: içerideki en sıcak bir noktada $\Delta u \le 0$'dır, dolayısıyla orada sıcaklık yükselmez. Bunu kesinleştirmek için, uzay ve zamandaki sınırın verilerin verildiği parçasına ihtiyacımız var.

::: definition def:pht-cylinder (Uzay-zaman silindiri)
$U \subset \mathbb{R}^n$ açık ve sınırlı, $T > 0$ olsun. $U_T = U \times (0, T]$ kümesine $U$ üzerindeki **uzay-zaman silindiri** (space-time cylinder) denir. Kapanışı $\overline U \times [0, T]$'dir.
:::

::: lean def:pht-cylinder
:::

::: definition def:pht-parabolic-boundary (Parabolik sınır)
$U_T$'nin **parabolik sınır**ı (parabolic boundary) şudur:
$$ \Gamma_T = \overline{U_T} \setminus U_T = \big( \overline U \times \{0\} \big) \cup \big( \partial U \times [0, T] \big) . $$ {#eq:pht-parabolic-boundary}
:::

::: lean def:pht-parabolic-boundary
:::

Üst yüz olan $U \times \{T\}$, $U_T$'ye aittir: son anda denklem hâlâ geçerlidir (@fig:pht-boundary).

::: figure fig:pht-boundary {fig=n9-pht-boundary width=0.7}
$T = 1$ ile, $U = (0, 1)$ aralığı üzerindeki $U_T$ uzay-zaman silindiri. $\Gamma_T$ parabolik sınırı kalın çizgidir: taban ve iki yan. Kesikli çizilen açık üst yüz $U_T$'ye aittir. Silindirin içindeki bir en büyük $P$ değerinde $u_t = 0$, üst yüzdeki bir en büyük $Q$ değerinde $u_t \ge 0$'dır.
:::

::: theorem thm:pht-maximum (Zayıf maksimum ilkesi) {lean="none: Mathlib has no weak maximum principle for the heat equation on a cylinder"}
$U$ sınırlı ve açık, $u$ da $\overline{U_T}$ üzerinde sürekli olsun. $u_t$, $u_{x_i}$ ve $u_{x_i x_j}$'nin $U_T$ üzerinde var ve sürekli olduğunu varsayalım; burada $t = T$ üst yüzünde $u_t$ soldan türevdir. $U_T$ üzerinde $u_t \le \Delta u$ ise şu geçerlidir:
$$ \max_{\overline{U_T}} u = \max_{\Gamma_T} u . $$ {#eq:pht-maximum}
$u_t \ge \Delta u$ ise, maksimum yerine minimum konarak aynı şey geçerlidir.
:::

::: proof
İki maksimum da vardır, çünkü $\overline{U_T}$ ve $\Gamma_T$ kompakttır. Plan: $u$'nun küçük bir değişikliğiyle eşitsizliği kesin eşitsizlik yaparız, en büyük bir noktaya bakarız ve değişikliği geri alırız.

$\varepsilon > 0$ ve $v(x, t) = u(x, t) - \varepsilon t$ olsun. O zaman $U_T$ üzerinde $v_t - \Delta v = u_t - \Delta u - \varepsilon < 0$'dır. $v$'nin, $\overline{U_T}$ üzerindeki maksimumunu bir $(x_0, t_0) \in U_T$ noktasında aldığını varsayalım. $v(\cdot, t_0)$ fonksiyonunun $U$ açık kümesi üzerinde $x_0$'da bir maksimumu vardır, dolayısıyla her $v_{x_i x_i}(x_0, t_0) \le 0$ ve $\Delta v(x_0, t_0) \le 0$'dır. $t < t_0$ için $v(x_0, t) \le v(x_0, t_0)$'dır, dolayısıyla soldan fark bölümleri $\ge 0$'dır ve $v_t(x_0, t_0) \ge 0$'dır. İkisi birlikte bu noktada $v_t - \Delta v \ge 0$ verir; bu bir çelişkidir.

Demek ki $v$ maksimumunu $\Gamma_T$ üzerinde alır. $\overline{U_T}$ üzerinde $u \le v + \varepsilon T \le \max_{\Gamma_T} v + \varepsilon T \le \max_{\Gamma_T} u + \varepsilon T$ elde ederiz. $\varepsilon \to 0$ olsun. Bu, @eq:pht-maximum içinde $\le$'yi verir; $\ge$ ise açıktır. Minimum için $-u$'yu kullanın.
:::

::: corollary cor:pht-uniqueness-bounded (Sınırlı bir küme üzerinde teklik ve kararlılık) {lean="none: needs the weak maximum principle for the heat equation, which Mathlib does not have"}
$u_1, u_2$, @thm:pht-maximum teoremindeki düzenlilik koşullarını sağlasın. $U_T$ üzerinde $\partial_t u_i = \Delta u_i + f_i$ ve $\Gamma_T$ üzerinde $u_i = g_i$ olduğunu, ayrıca $|f_1 - f_2| \le F$ olduğunu varsayalım.

1. $\displaystyle \max_{\overline{U_T}} |u_1 - u_2| \le \max_{\Gamma_T} |g_1 - g_2| + T F$.
2. $f_1 = f_2$ ve $g_1 = g_2$ ise $u_1 = u_2$'dir.
3. $f_1 \le f_2$ ve $g_1 \le g_2$ ise $u_1 \le u_2$'dir.
:::

::: proof
$w = u_1 - u_2$ olsun; o zaman $w_t - \Delta w = f_1 - f_2$'dir. $w - Ft$ fonksiyonu $(w - Ft)_t - \Delta (w - Ft) \le 0$ eşitsizliğini sağlar. Teorem gereğince $w - Ft \le \max_{\Gamma_T} (w - Ft) \le \max_{\Gamma_T} |g_1 - g_2|$'dir, dolayısıyla $w \le \max_{\Gamma_T} |g_1 - g_2| + TF$'dir. Aynısı $-w$ için de geçerlidir; bu, 1. maddeyi verir. Madde 2, verileri eşit olan $F = 0$ durumudur. 3\. maddede $w_t \le \Delta w$'dir ve $\Gamma_T$ üzerinde $w \le 0$'dır, dolayısıyla her yerde $w \le 0$'dır.
:::

Genel bir $U$ için bir çözümün varlığı başka araçlar gerektirir ve bunları Bölüm 7 verir. 3\. madde gereğince bilinmeyen bir çözümü, bildiğimiz bir çözümle karşılaştırabiliriz.

::: example ex:pht-rod (İki soğuk uç arasında bir çubuk)
Bir $0 < x < 1$ çubuğunun başlangıcı, $0 \le g \le M$ ve $g(0) = g(1) = 0$ olan $g$'dir ve uçları $0$'da kalır. Ne kadar hızlı soğur? Şu fonksiyon $w_t = w_{xx}$ denklemini çözer:
$$ w(x, t) = \sqrt2 \, M e^{-\pi^2 t/4} \cos\Big( \frac\pi2 \Big( x - \frac12 \Big) \Big) $$
$[0, 1]$ üzerinde açı en çok $\frac\pi4$'tür, dolayısıyla kosinüs en az $\frac{1}{\sqrt2}$'dir. Demek ki $t = 0$'da $w \ge M \ge g$, uçlarda ise $w \ge 0$'dır. 3\. madde gereğince her $u$ çözümü için $0 \le u \le w \le \sqrt2 \, M e^{-\pi^2 t/4}$'tür. $M = 1$ için çubuk $t \ge 2.01$ iken her yerde $0.01$'den daha soğuktur ve denklemi çözmemiz gerekmedi.

Gerçek hız daha iyidir. $\sin \pi x$ başlangıcı, $\frac{\pi^2}{4}$ yerine $\pi^2$ üssüyle, $e^{-\pi^2 t} \sin \pi x$ verir. Daha yavaş bir karşılaştırma fonksiyonu, uçlarda pozitif bir değerin bedeliydi.
:::

## Güçlü biçim

Güçlü biçim, $\Gamma_T$ üzerindeki en büyük bir değerin ne zaman içeride de alındığını söyler. Onu ispatsız ifade ediyoruz. Bir ispat, @exr:pht-mean-value alıştırmasındaki ortalama değer özelliğiyle, [@evans2010, Kısım 2.3] içindedir.

*Güçlü maksimum ilkesi.* $U$ sınırlı, açık ve bağlantılı, $u$, @thm:pht-maximum teoremindeki gibi ve $U_T$ üzerinde $u_t = \Delta u$ olsun. $u$, $\overline{U_T}$ üzerindeki maksimumunu bir $(x_0, t_0) \in U_T$ noktasında alıyorsa $u$, $\overline U \times [0, t_0]$ üzerinde sabittir.

İçeride maksimumu olan bir harmonik fonksiyon sabittir (@thm:plp-strong-maximum). Burada $u$ yalnızca $t_0$ zamanına kadar sabittir, çünkü kenardaki sıcaklık daha sonra düşebilir. Louis Nirenberg bu ifadeyi 1953'te parabolik denklemlerin geniş bir sınıfı için ispatladı [@nirenberg1953].

::: check chk:pht-maximum
1. $u(x, t) = 1 - x^2 - 2t$ fonksiyonu $u_t = u_{xx}$ denklemini çözer. $[-1, 1] \times [0, 1]$ üzerindeki maksimumunu ve minimumunu ve $\Gamma_T$ üzerinde bunların alındığı noktaları bulun.
2. $u$'nun $\overline{U_T}$ üzerinde sürekli olduğunu, ama $u_t = \Delta u$'nun yalnızca $0 < t < T$ için geçerli olduğunu varsayalım. @eq:pht-maximum hâlâ doğru mudur?
3. $(0, 1) \times (0, T]$ üzerinde $u_t = u_{xx} + 1$ ve $\Gamma_T$ üzerinde $u = 0$ olsun. Bütün $t$'ler için $u \le \frac{x(1 - x)}{2}$ olduğunu gösterin.
:::
