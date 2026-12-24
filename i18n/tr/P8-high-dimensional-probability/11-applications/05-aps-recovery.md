---
title: Geri kazanım ve iniş konisi
source: content/P8-high-dimensional-probability/11-applications/05-aps-recovery.md
source_hash: "ea05ed79"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f$, $\mathbb{R}^n$ üzerinde bir norm, $x$ de sabit bir vektör olsun. $x$ ne zaman $f(z)$ değerinin $x + \ker A$ üzerinde en küçük olduğu biricik noktadır? Bu yalnızca $f$'nin $x$'te artmadığı yönlere bağlıdır.

::: definition def:aps-descent-cone (İniş konisi) {lean="none: not in Mathlib"}
$f$ normunun $x$ noktasındaki **iniş konisi** (descent cone) şudur:
$$ D_x = \{ h \in \mathbb{R}^n : f(x + \tau h) \le f(x) \text{ şu türden bir sayı için: } \tau > 0 \} . $$ {#eq:aps-descent-cone}
:::

$\tau$ sayısı $h$ için uygunsa, daha küçük her pozitif sayı da uygundur, çünkü $f$ dışbükeydir. Demek ki $D_x$ bir dışbükey konidir ve $0$'ı içerir. $x = 0$ için bu koni $\{0\}$ kümesidir. $x \ne 0$ için $-x$'i içerir. Koni her zaman kapalı değildir. Öklid normu ve $x \ne 0$ için koni, $\langle h, x \rangle < 0$ açık yarı uzayı ile $0$'ın birleşimidir.

$f = \lVert \cdot \rVert_1$ için $J$, $x$'in desteği olsun. Küçük $\tau > 0$ için $\lvert x_j + \tau h_j \rvert = \lvert x_j \rvert + \tau h_j \operatorname{sgn} x_j$ eşitliği $j \in J$ için geçerlidir. Bu yüzden şu elde edilir:
$$ D_x = \Big\{ h : \sum_{j \in J} h_j \operatorname{sgn} x_j + \sum_{j \notin J} \lvert h_j \rvert \le 0 \Big\} . $$ {#eq:aps-cone-l1}
Bu koni kapalıdır ve yalnızca $x$'in işaretlerine bağlıdır. $x = (1, 0)$ için koni, @fig:aps-cone içindeki $\lvert h_2 \rvert \le -h_1$ çeyrek düzlemidir.

::: proposition prop:aps-kernel (Geri kazanım ve çekirdek) {lean="none: Mathlib has no recovery by a convex program"}
$A$ bir $m \times n$ matris olsun. “$f(z)$'yi en küçük yapın, koşul: $Az = Ax$” programının bir çözümü vardır. $x$ vektörü ancak ve ancak $\ker A \cap D_x = \{0\}$ ise bu programın biricik çözümüdür.
:::

İspat @exr:aps-kernel alıştırmasındadır. @fig:aps-cone içindeki iki tür $x$ için $x$'teki açılar $90$ ve $180$ derecedir. Rastgele yönlü bir doğru birinci koniyi $\frac12$ olasılıkla ıskalar, ikincisini ise hiçbir zaman ıskalamaz.

::: figure fig:aps-cone {fig=p8-aps-cone width=0.85 panels=2}
$\lVert z \rVert_1 \le 1$ yuvarı, sınırı üzerindeki bir $x$ noktası, boyalı $x + D_x$ kümesi ve $x + \ker A$ doğrusu. Sınırsız kümelerin her birinin yalnızca bir parçası çizilmiştir. İnce doğrular eksenlerdir. (a) $x = (1, 0)$ için doğru, $x + D_x$ ile yalnızca $x$'te kesişir. (b) $x = (\frac12, \frac12)$ için koni bir yarı düzlemdir. Doğru yuvarın içinden geçer ve $x$ geri kazanılmaz.
:::

Daha büyük bir koniyi ıskalamak daha zordur. Bir Gauss matrisi için ölçümlerin sayısını, koninin küre üzerindeki genişliği belirler.

::: theorem thm:aps-escape-recovery (Gauss ölçümlerinden tam geri kazanım) {lean="none: rests on thm:gcp-escape"}
$x \ne 0$ olsun, $T$, $D_x$'in kapanışındaki birim vektörlerin kümesi olsun ve $t \ge 0$ olsun. $A$, elemanları bağımsız $N(0, 1)$ olan bir $m \times n$ matris olsun. Eğer
$$ m \ge ( w(T) + t )^2 + 1 , $$ {#eq:aps-measurements}
ise $x$, en az $1 - e^{-t^2/2}$ olasılıkla, @prop:aps-kernel içindeki programın biricik çözümüdür.
:::

::: proof
$t = 0$ için ispatlanacak bir şey yoktur. $t > 0$ olsun. $T$ kümesi kapalıdır ve $-x/\lvert x \rvert$ vektörünü içerir. $a_m \ge \sqrt{m - 1} \ge w(T) + t$ olduğundan @thm:gcp-escape şunu verir: $\mathbb{P}(\ker A \cap T \ne \emptyset) \le e^{-(a_m - w(T))^2/2} \le e^{-t^2/2}$. $\ker A \cap T = \emptyset$ ise $\ker A \cap D_x = \{0\}$ olur, çünkü her ikisi de pozitif katlar altında kapalıdır. Şimdi @prop:aps-kernel önermesini kullanın.
:::

Burada $x$, $A$ çekilmeden önce sabitlenir. Bir $x$ için iyi olan matris, bir başkası için başarısız olabilir. @sec:aps-isometry bütün seyrek vektörleri aynı anda ele alır.

::: lemma lem:aps-descent-width (Seyrek vektörler için genişlik) {lean="none: not in Mathlib"}
$x \in \mathbb{R}^n$ vektörünün sıfırdan farklı koordinatlarının sayısı tam olarak $s \ge 1$ olsun ve $T$, @eq:aps-cone-l1 ile verilen konideki birim vektörlerin kümesi olsun. O zaman her $\tau \ge 0$ için şu geçerlidir:
$$ w(T)^2 \le s (1 + \tau^2) + (n - s) \, \mathbb{E} ( \lvert g_1 \rvert - \tau )_+^2 , $$ {#eq:aps-width-tau}
burada $u_+ = \max(u, 0)$. Özel olarak şu geçerlidir:
$$ w(T)^2 \le 2s \log \frac ns + \frac54 s . $$ {#eq:aps-descent-width}
:::

::: proof
$h \in T$ olsun ve $z$, $z_j = \tau \operatorname{sgn} x_j$ ($j \in J$ için) ve $\lvert z_j \rvert \le \tau$ ($j \notin J$ için) koşullarını sağlayan bir vektör olsun. @eq:aps-cone-l1 gereğince $\langle z, h \rangle \le 0$ olur, dolayısıyla $\langle g, h \rangle \le \langle g - z, h \rangle \le \lvert g - z \rvert$. $j \notin J$ için $z_j$ olarak $[-\tau, \tau]$ aralığının $g_j$'ye en yakın noktasını alın. O zaman şu elde edilir:
$$ w(T)^2 \le \mathbb{E} \lvert g - z \rvert^2 = \sum_{j \in J} \mathbb{E} ( g_j - \tau \operatorname{sgn} x_j )^2 + \sum_{j \notin J} \mathbb{E} ( \lvert g_j \rvert - \tau )_+^2 , $$
bu da @eq:aps-width-tau eşitsizliğidir. $\tau^2 = 2\log(n/s)$ seçimi @eq:aps-descent-width eşitsizliğini verir, bkz. @exr:aps-width.
:::

::: example ex:aps-count (1000 koordinat arasında sıfırdan farklı on koordinat)
$n = 1000$ ve $s = 10$ için @eq:aps-descent-width sınırı $20 \log 100 + 12.5 = 104.6$ olur. $t = 3$ ile @eq:aps-measurements koşulu $m \ge 176$ için sağlanır ve olasılık en az $1 - e^{-9/2} > 0.988$ olur. @eq:aps-width-tau içindeki en iyi $\tau$, programın bulduğu değerle, $w(T)^2 \le 61.3$ verir ve o zaman $m = 119$ yeterlidir. Seyrek vektörün yalnızca $20$ serbest parametresi vardır: on yer ve on değer. Bilinmeyen yerlerin bedeli $2 \log(n/s)$ çarpanıdır.
:::

@fig:aps-success, $m$ büyürken geri kazanımın nasıl başladığını gösterir. Başarısızlıktan başarıya geçiş, @eq:aps-width-tau ile $w(T)^2$ için elde edilen en iyi sınırın yakınındadır ve @sec:aps-low-rank bunun nedenini söyler.

::: figure fig:aps-success {fig=p8-aps-success width=0.8}
Rastgele $50$ vektörden ($\mathbb{R}^{200}$ içinde) $m$ Gauss ölçümüyle geri kazanılanların payı; $s = 5$ (düz çizgi), $s = 10$ (kesikli çizgi) ve $s = 20$ (noktalı çizgi) için, @alg:aps-l1 algoritmasının en çok $1000$ adımıyla. Düşey doğru parçaları @eq:aps-width-tau sınırının en küçük değerlerindedir: $24.6$, $40.8$ ve $65.8$. Art arda üç kez $1$ payı çıktıktan sonra $1$ payı, çalıştırma yapılmadan çizilmiştir. Yatay eksen $10$'dan başlar.
:::

::: check chk:aps-recovery
1. $\lVert \cdot \rVert_1$ normu için $\mathbb{R}$ üzerinde ve $x = 1$ iken $D_x$'i bulun. @prop:aps-kernel kaç ölçüm gerektirir?
2. Teorem neden $D_x$'in kapanışını kullanır?
3. @eq:aps-descent-width, $s = n$ için ne söyler ve bu neden şaşırtıcı değildir?
:::
