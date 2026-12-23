---
title: "Zamanda geriye doğru"
source: content/N9-partial-differential-equations/08-energy-methods/07-pne-backward.md
source_hash: "df3065a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sıcaklığı her yerde $0$ olan bir cisim buluyorsunuz. Yüzeyi hep $0$'da tutulmuş. Bir saat önce ılık olmuş olabilir mi? Bir ısı akışının geçmişi, şimdiye sürekli bağlı değildir (@ex:pht-backward). Şimdiki küçük hatalar o zamanki büyük hatalardır. Ama soru teklik hakkındadır ve burada cevap iyidir.

::: definition def:pne-backward (Geriye doğru teklik)
Bir evrim probleminin, $T$ anında uyuşan $[0, T]$ üzerindeki herhangi iki çözümü bütün $0 \le t \le T$ anlarında uyuşuyorsa, problem **geriye doğru teklik** (backward uniqueness) özelliğini taşır.
:::

::: lean def:pne-backward
:::

::: theorem thm:pne-backward (Isı için geriye doğru teklik) {lean="none: needs the log-convexity of the L2 norm along the heat flow on a bounded domain with the Green identity, which Mathlib does not have"}
$U$ sınırlı ve sınırı pürüzsüz olsun, $T > 0$ olsun ve $u_1$ ile $u_2$, $\bar U \times [0, T]$ üzerinde $C^2$ sınıfından olsun. $U \times [0, T]$'de $\partial_t u_1 - \Delta u_1 = \partial_t u_2 - \Delta u_2$ ve $\partial U \times [0, T]$ üzerinde $u_1 = u_2$ olsun. $t = T$'de $u_1 = u_2$ ise $\bar U \times [0, T]$ üzerinde $u_1 = u_2$'dir.
:::

::: proof
Plan: $w = u_1 - u_2$ farkı için $y(t) = \int_U w(x, t)^2 \, dx$ olsun. $y > 0$ olan yerde $\log y$'nin dışbükey olduğunu gösteririz. Dışbükey bir fonksiyon sonlu bir sürede $-\infty$'a düşemez.

*Adım 1: iki türev.* $U$'da $w_t = \Delta w$ ve bütün $t$'ler için $\partial U$ üzerinde $w = 0$'dır, dolayısıyla $\partial U$ üzerinde $w_t = 0$ da geçerlidir. @eq:pne-heat-energy gereğince şu geçerlidir:
$$ y' = 2 \int_U w \, \Delta w \, dx = -2 \int_U |\nabla w|^2 \, dx . $$ {#eq:pne-first-derivative}
$w$ fonksiyonu $\bar U \times [0, T]$ üzerinde $C^2$ sınıfındandır, dolayısıyla son integralin sürekli bir türevi vardır ve @eq:pne-by-ut şunu verir:
$$ y'' = 4 \int_U w_t \, \Delta w \, dx = 4 \int_U (\Delta w)^2 \, dx . $$ {#eq:pne-second-derivative}

*Adım 2: dışbükeylik.* $y'$'nün birinci biçimi ve Cauchy-Schwarz eşitsizliği gereğince şu geçerlidir:
$$ (y')^2 = 4 \Big( \int_U w \, \Delta w \, dx \Big)^2 \le 4 \int_U w^2 \, dx \int_U (\Delta w)^2 \, dx = y \, y'' . $$ {#eq:pne-log-convex}
Demek ki $y > 0$ olan her aralıkta $L = \log y$ fonksiyonu $L'' = \frac{y y'' - (y')^2}{y^2} \ge 0$'ı sağlar.

*Adım 3: ilk sıfır.* Bir $t_1 \in [0, T)$ için $y(t_1) > 0$ olduğunu varsayalım. $y$'nin $[t_1, T]$'deki sıfırlarının kümesi kapalıdır ve $T$'yi içerir. $t_2 > t_1$ onun en küçük elemanı olsun. $[t_1, t_2)$ üzerinde $y > 0$'dır, dolayısıyla $L$ orada dışbükeydir ve $t_1$'deki teğetinin üstünde kalır:
$$ \log y(t) \ge \log y(t_1) + \frac{y'(t_1)}{y(t_1)} (t - t_1) , \qquad t_1 \le t < t_2 . $$ {#eq:pne-tangent}
$t \to t_2$ iken sağ tarafın sonlu bir limiti vardır. Ama $y(t) \to y(t_2) = 0$'dır, dolayısıyla sol taraf $-\infty$'a ıraksar. Bu bir çelişkidir. Demek ki $[0, T]$ üzerinde $y = 0$ ve $w = 0$'dır.
:::

İspat sınır üzerinde $\partial_\nu w$'yi ve $U$'da $\nabla w_t$'yi kullanır; $\partial U$'ya kadar ve $t = 0$'a kadar $C^2$ sınıfını bu yüzden isteriz. Sınıf yalnızca $t > 0$ için, $t = 0$'da süreklilikle verilmişse teoremi $[\varepsilon, T]$ üzerinde uygulayın.

@eq:pne-tangent teğeti teklikten fazlasını söyler. @eq:pne-first-derivative gereğince onun $t_1 = 0$'daki eğimi $-2Q$'dur; burada $Q = D(w) / \lVert w \rVert^2$, başlangıcın Rayleigh bölümüdür. Demek ki bir ısı akışı $e^{-Qt}$'den daha hızlı sönmez:
$$ e^{-Qt} \, \lVert w(\cdot, 0) \rVert \le \lVert w(\cdot, t) \rVert \le e^{-\lambda_1 t} \, \lVert w(\cdot, 0) \rVert . $$ {#eq:pne-two-sided}
$L' = -2 D(w)/\lVert w \rVert^2$ arttığından Rayleigh bölümü zamanla düşer (@fig:pne-log-convex).

::: figure fig:pne-log-convex {fig=n9-pne-log-convex width=0.8}
Isı denkleminin $(0, 1)$ üzerinde, uçlarda değerleri $0$ olan üç çözümü için $\lVert u(\cdot, t) \rVert$'nin logaritması. Her başlangıcın normu $1$'dir: $\sqrt2 \sin \pi x$, $\sqrt2 \sin 3\pi x$ ve $\sqrt2 \, (0.1 \sin \pi x + \sqrt{0.99} \sin 3\pi x)$ karışımı. Doğruların eğimleri $-\pi^2$ ve $-9\pi^2$'dir.
:::

Dışbükeylik ayrıca $L$'yi $t = 0$'dan $t = T$'ye olan kirişinin altına koyar, yani şu geçerlidir:
$$ \lVert w(\cdot, t) \rVert \le \lVert w(\cdot, 0) \rVert^{1 - t/T} \, \lVert w(\cdot, T) \rVert^{t/T} . $$ {#eq:pne-interpolation}
Bir $\lVert w(\cdot, 0) \rVert \le M$ sınırını bildiğimizi ve şimdiyi $\lVert w(\cdot, T) \rVert \le \delta$ hatasıyla ölçtüğümüzü varsayalım. O zaman $t > 0$ anındaki geçmiş, $M^{1 - t/T} \delta^{t/T}$ farkıyla bilinir. Bu, $\delta$ ile birlikte $0$'a yakınsar, ama küçük $t$ için yavaşça ve $t = 0$'da hiçbir şey vermez. Demek ki geriye doğru problem, cismin ne kadar sıcak olmuş olabileceğini bilir bilmez, zayıf bir anlamda, kararlı olur. Bu, @ex:pht-backward ile çelişmez: şimdi küçük olan ve o zaman çok büyük olan kısa bir dalga $M$ sınırını bozar.

::: check chk:pne-backward
1. $(0, 1)$ üzerinde $w = e^{-\pi^2 t} \sin \pi x$ olsun. $y$, $y'$ ve $y''$'nü hesaplayın ve @eq:pne-log-convex eşitsizliğini kontrol edin.
2. İspat, $\partial U$ üzerinde $u_1 = u_2$ yerine $\partial_\nu u_1 = \partial_\nu u_2$ ile işler mi?
3. $M = 1$, $T = 1$ ve $\delta = 10^{-6}$ olsun. Geçmiş $t = \frac12$'de ve $t = \frac{1}{10}$'da ne kadar iyi bilinir?
:::
