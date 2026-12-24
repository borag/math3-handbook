---
title: Bir kare matrisin en küçük tekil değeri
source: content/P8-high-dimensional-probability/06-random-matrices/07-rmn-square.md
source_hash: "ce8f612c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$m = n$ için @thm:rmn-two-sided ile verilen alt sınır negatiftir ve hiçbir şey söylemez. Bu kısımda $G$, elemanları bağımsız ve $N(0, 1)$ dağılımlı olan bir $n \times n$ matristir. $G$ tersinir midir ve $\lVert G^{-1} \rVert = 1/s_n(G)$ ne kadar büyüktür?

::: theorem thm:rmn-smallest (En küçük tekil değer) {lean="none: not in Mathlib"}
Her $n \ge 1$ ve her $\varepsilon > 0$ için
$$ \mathbb{P}\Big( s_n(G) \le \frac{\varepsilon}{\sqrt n} \Big) \le C \varepsilon . $$ {#eq:rmn-smallest}
$C = 4 \sqrt{2/\pi} = 3.19\ldots$ sabiti yeterlidir.
:::

Kürenin bir ağı burada fazla pahalıdır. Ağ o kadar ince olmalıdır ki birleşim sınırının kaybettirdiği, tek bir $x$ için olasılığın küçük olmasının kazandırdığından fazladır. İspat ters matrise bakar: önce sabit bir yönde, sonra rastgele bir yönde.

::: lemma lem:rmn-inverse (Bir yönde ters matris) {lean="none: not in Mathlib"}
$G$ hemen hemen kesin olarak tersinirdir. Sabit bir $x \in \mathbb{R}^n$ birim vektörü için $1 / \lvert G^{-1} x \rvert$ değişkeni $\lvert g_1 \rvert$ ile aynı dağılıma sahiptir; burada $g_1$'in dağılımı $N(0, 1)$'dir. Dolayısıyla $r > 0$ için
$$ \mathbb{P}( \lvert G^{-1} x \rvert \ge r ) = \mathbb{P}\Big( \lvert g_1 \rvert \le \frac1r \Big) \le \sqrt{\frac2\pi} \; \frac1r . $$ {#eq:rmn-inverse}
:::

::: proof
*Tersinirlik.* $G$ tekilse satırlarından biri, $G_i$, diğerlerinin gerdiği $H$ uzayındadır. $e_j \notin H$ olan ilk vektörün $H$'nin ortogonal tümleyenine izdüşümünü alın ve uzunluğuna bölün. Bu $\nu$ birim vektörü, diğer satırlar bağımlı olsa da $H$'ye ortogonaldir. Bu vektör o satırların ölçülebilir bir fonksiyonudur: $M$ bu satırların matrisi ise izdüşüm, $I - M^{\mathsf T} (M M^{\mathsf T} + \delta I)^{-1} M$ matrisinin $\delta \to 0$ için limitidir. $G_i$ satırı $\nu$'den bağımsızdır, bu yüzden $\langle G_i, \nu \rangle$ değişkeninin dağılımı $N(0, 1)$'dir ve bu değişken $0$ olasılıkla $0$ olur.

*Bir yön.* $U$, $Ux = e_1$ olan bir ortogonal matris olsun. $UG$'nin sütunları bağımsız standart Gauss vektörleridir (@prop:lind-gaussian-linear), bu yüzden $UG$ ile $G$ aynı dağılıma sahiptir. $G^{-1} x = (UG)^{-1} e_1$ olduğundan $x = e_1$ alabiliriz. $z = G^{-1} e_1$ olsun. O zaman $Gz = e_1$ şunu söyler:
$$ \langle G_1, z \rangle = 1 , \qquad \langle G_i, z \rangle = 0 \quad \text{şu değerler için: } i \ge 2 . $$
$H$, $G_2, \ldots, G_n$ satırlarının gerdiği uzay olsun; boyutu hemen hemen kesin olarak $n - 1$'dir. $\nu$ yukarıdaki birim vektör olsun; bu vektör yalnızca bu satırların bir fonksiyonudur. O zaman $z = \pm \lvert z \rvert \nu$ olur, dolayısıyla $1 = \lvert z \rvert \, \lvert \langle G_1, \nu \rangle \rvert$ ve
$$ \frac{1}{\lvert G^{-1} e_1 \rvert} = \lvert \langle G_1, \nu \rangle \rvert = \operatorname{dist}(G_1, H) . $$ {#eq:rmn-row-distance}
$\nu$ vektörü $G_1$'den bağımsızdır. Bu yüzden $\langle G_1, \nu \rangle$ değişkeninin dağılımı $\nu$'nün her değeri için $N(0, 1)$'dir ve koşul olmadan da böyledir. Yoğunluğu en çok $1/\sqrt{2\pi}$'dir ve $[-\frac1r, \frac1r]$ aralığının uzunluğu $\frac2r$'dir.
:::

::: proof (@thm:rmn-smallest için ispat)
$\theta$, $S^{n-1}$ üzerinde düzgün dağılımlı ve $G$'den bağımsız olsun. Önce tersinir bir $G$'yi sabit tutalım. $\lvert (G^{-1})^{\mathsf T} y \rvert = \lVert G^{-1} \rVert$ olan bir $y$ birim vektörü vardır ve bir $z$ birim vektörüyle $(G^{-1})^{\mathsf T} y = \lVert G^{-1} \rVert z$ yazarız. O zaman
$$ \lvert G^{-1} \theta \rvert \ge \lvert \langle G^{-1} \theta, y \rangle \rvert = \lvert \langle \theta, (G^{-1})^{\mathsf T} y \rangle \rvert = \lVert G^{-1} \rVert \, \lvert \langle \theta, z \rangle \rvert . $$
$\theta$ üzerinden en az $\frac12$ olasılıkla $\lvert \langle \theta, z \rangle \rvert \ge \frac{1}{2 \sqrt n}$ olur. $n \ge 3$ için $\sqrt n \langle \theta, z \rangle$ değişkeninin yoğunluğu $0.4$'ün altındadır (@eq:rvd-density-bound), bu yüzden diğer durumun olasılığı en çok $0.4$'tür. $n = 2$ için bu olasılık $\frac2\pi \arcsin \frac{1}{2 \sqrt2} < 0.24$, $n = 1$ için ise $0$'dır.

Şimdi $G$ yeniden rastgele olsun. Son kestirim gereğince
$$ \mathbb{P}\Big( \lvert G^{-1} \theta \rvert \ge \frac{1}{2 \varepsilon} \Big) \ge \frac12 \, \mathbb{P}\Big( \lVert G^{-1} \rVert \ge \frac{\sqrt n}{\varepsilon} \Big) = \frac12 \, \mathbb{P}\Big( s_n(G) \le \frac{\varepsilon}{\sqrt n} \Big) . $$
$\theta$'nın her sabit değeri için @lem:rmn-inverse sol tarafı $\sqrt{2/\pi} \cdot 2 \varepsilon$ ile üstten sınırlar. Dolayısıyla bu sınır rastgele $\theta$ için de geçerlidir.
:::

$\sqrt n$ çarpanı rastgele yönden gelir; bu yön $\lVert G^{-1} \rVert$ değerinin yalnızca $1/\sqrt n$ mertebesinde bir kısmını görür. @thm:rmn-upper ile birlikte, $s_1(G)/s_n(G)$ oranı, yani $G$'nin koşul sayısı, en az $1 - C\varepsilon - 2e^{-n}$ olasılıkla en çok $n/\varepsilon$ mertebesindedir. Edelman limit dağılımını buldu [@edelman1988]; bunu ispatsız ifade ediyoruz:
$$ \lim_{n \to \infty} \mathbb{P}\big( \sqrt n \, s_n(G) \le \varepsilon \big) = 1 - e^{-\varepsilon - \varepsilon^2/2} . $$ {#eq:rmn-edelman}
Küçük $\varepsilon$ için bu yaklaşık $\varepsilon$'dur, bu yüzden @eq:rmn-smallest içindeki mertebe doğrudur. @fig:rmn-smallest limiti örneklemlerle karşılaştırır.

::: figure fig:rmn-smallest {fig=p8-rmn-smallest width=0.85}
$\sqrt n \, s_n(G)$ değişkeninin, her biri için $2000$ örneklemden elde edilen dağılım fonksiyonu: $n = 2$ (noktalı), $n = 10$ (kesikli) ve $n = 100$ (düz). Kalın gri çizgi @eq:rmn-edelman ile verilen limittir. Soldaki doğru $4 \sqrt{2/\pi} \, \varepsilon$ sınırıdır.
:::

Rastgele işaretler için @eq:rmn-row-distance içindeki uzaklık, @cor:rmn-distance sonrasında olduğu gibi, büyük bir olasılıkla $0$ olabilir. Bir işaret matrisinin iki satırı $2^{1-n}$ olasılıkla eşit ya da ters işaretlidir, bu yüzden sabit bir $n$ için $\varepsilon$ ile birlikte $0$'a giden bir sınır yanlıştır. Doğru biçimi Mark Rudelson ve Roman Vershynin ispatladı.

::: theorem thm:rmn-signs (Rudelson ve Vershynin) {lean="none: far from Mathlib; the statement is quoted"}
$A$, elemanları, beklenen değeri $0$, varyansı $1$ ve $\psi_2$ normu en çok $K$ olan bir değişkenin bağımsız kopyaları olan bir $n \times n$ matris olsun. Yalnızca $K$'ye bağlı öyle $C > 0$ ve $c \in (0, 1)$ vardır ki
$$ \mathbb{P}\Big( s_n(A) \le \frac{\varepsilon}{\sqrt n} \Big) \le C \varepsilon + c^n \qquad \text{her sayı için: } \varepsilon \ge 0 . $$ {#eq:rmn-signs-bound}
:::

İspat [@rudelsonvershynin2008b] bu kitabın kapsamını aşar. İspat, $\nu$ normal vektörünün tam sayı koordinatlı bir vektörün yakınına gelmesi için ne kadar büyük bir katının alınması gerektiğini ölçer. İşaretler ve $\varepsilon = 0$ için teorem, matrisin en çok $c^n$ olasılıkla tekil olduğunu söyler. Konstantin Tikhomirov bu olasılığın $\big( \frac12 + o(1) \big)^n$ olduğunu ispatladı [@tikhomirov2020]. Bu, eşit ya da ters işaretli satırların ve sütunların hızıdır.

::: check chk:rmn-square
1. $n = 1$ için $G$ ve $s_n(G)$ nedir? Kesin olasılığı @eq:rmn-smallest ile karşılaştırın.
2. $\nu$ neden $G_1$'e bağlı olmamalıdır?
3. Teorem $\mathbb{E} \lVert G^{-1} \rVert$ için bir sınır vermez. @lem:rmn-inverse yardımıyla bu beklenen değerin sonsuz olduğunu gösterin.
:::
