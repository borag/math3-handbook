---
title: Her iki yandan
source: content/P8-high-dimensional-probability/06-random-matrices/04-rmn-two-sided.md
source_hash: "8c5e2f3b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

En küçük tekil değer için $\lvert Ax \rvert$ uzunluğunun kendisine ihtiyacımız var. Artık satırların koordinatlarının bağımsız olması gerekmez. $A_1, \ldots, A_m$ satırlarının bağımsız izotrop vektörler olmasını isteriz (@def:rvd-isotropic). O zaman $\lvert Ax \rvert^2 = \sum_i \langle A_i, x \rangle^2$ bağımsız terimlerin bir toplamıdır ve beklenen değeri, bir $x$ birim vektörü için, $m$'dir.

::: theorem thm:rmn-two-sided (Her iki yandan tekil değerler) {lean="none: the sub-Gaussian norm is not in Mathlib"}
$A$, satırları $A_i$ bağımsız ve izotrop olan bir $m \times n$ matris olsun ve her $i$ için $\lVert A_i \rVert_{\psi_2} \le K$ olsun. O zaman her $t \ge 0$ için, en az $1 - 2e^{-t^2}$ olasılıkla, şu geçerlidir:
$$ \sqrt m - C K^2 ( \sqrt n + t ) \le s_n(A) \le s_1(A) \le \sqrt m + C K^2 ( \sqrt n + t ) . $$ {#eq:rmn-two-sided}
Daha kesin olarak, $\delta = C K^2 ( \sqrt n + t ) / \sqrt m$ ile ve aynı olasılıkla şu geçerlidir:
$$ \Big\lVert \frac1m A^{\mathsf T} A - I_n \Big\rVert \le \max(\delta, \delta^2) . $$ {#eq:rmn-gram}
$C = 12$ sabiti yeterlidir.
:::

::: proof
$\eta = \max(\delta, \delta^2)$ ve $S = \frac1m A^{\mathsf T} A - I_n$ olsun.

*Adım 1: @eq:rmn-gram eşitsizliği @eq:rmn-two-sided eşitsizliğini verir.* $x$ bir birim vektör ve $z = \lvert Ax \rvert / \sqrt m \ge 0$ olsun. @eq:rmn-gram gereğince $\lvert z^2 - 1 \rvert = \lvert \langle Sx, x \rangle \rvert \le \eta$ olur. $\lvert z - 1 \rvert > \delta$ ise $\lvert z^2 - 1 \rvert = \lvert z - 1 \rvert (z + 1) \ge \lvert z - 1 \rvert \max(1, \lvert z - 1 \rvert) > \eta$ olur, bu bir çelişkidir. Demek ki bütün $x$ birim vektörleri için $\big\lvert \lvert Ax \rvert - \sqrt m \big\rvert \le \delta \sqrt m$ olur ve @eq:rmn-extreme iddiayı verir.

*Adım 2: bir yön.* Bir $x$ birim vektörü için $Y_i = \langle A_i, x \rangle^2 - 1$ olsun. Bu değişkenler bağımsızdır. Satırlar izotrop olduğu için beklenen değerleri $0$'dır. @lem:sgv-product gereğince karenin $\psi_1$ normu en çok $K^2$'dir ve merkezleme bu normu en çok iki katına çıkarır (@sec:sgv-psi1), bu yüzden $\lVert Y_i \rVert_{\psi_1} \le 2K^2$ olur. Ayrıca $K \ge 1$ olur, çünkü $1 = \mathbb{E} \langle A_i, x \rangle^2 \le K^2$ (@prop:sgv-norm). Bernstein eşitsizliği @eq:sgv-bernstein-weights, $\frac1m$ ağırlıklarıyla, $u \ge 0$ için şunu verir:
$$ \mathbb{P}\big( \lvert \langle Sx, x \rangle \rvert \ge u \big) \le 2 \exp\Big( - \min\Big( \frac{m u^2}{16 K^4} , \frac{mu}{4 K^2} \Big) \Big) \le 2 \exp\Big( - \frac{m}{16 K^4} \min(u^2, u) \Big) . $$ {#eq:rmn-one-direction}

*Adım 3: bütün yönler.* $\mathcal N$, $S^{n-1}$ küresinin en çok $9^n$ noktalı bir $\frac14$-ağı olsun. @eq:rmn-net-symmetric gereğince, bütün $x \in \mathcal N$ için $\lvert \langle Sx, x \rangle \rvert < \eta/2$ olması yeterlidir. $u = \eta/2$ için, $\delta \le 1$ ve $\delta > 1$ durumlarının her ikisinde de $\min(u^2, u) \ge \frac14 \min(\eta^2, \eta) = \frac14 \delta^2$ olur. Demek ki koşulun sağlanmaması olasılığı en çok şudur:
$$ 9^n \cdot 2 \exp\Big( - \frac{m \delta^2}{64 K^4} \Big) = 2 \exp\Big( n \log 9 - \frac{C^2}{64} (\sqrt n + t)^2 \Big) \le 2 e^{-t^2} \quad \text{şu değer için: } C = 12 , $$
çünkü $144/64 = 2.25 > \log 9 > 1$.
:::

Teorem $s_n(A)$ hakkında ancak $m$, $C^2 K^4 n$'den büyükse bir şey söyler. $m$ bundan çok daha büyükse $A / \sqrt m$ hiçbir uzunluğu küçük bir çarpandan fazla değiştirmez. $\delta = C K^2 (\sqrt n + t)/\sqrt m$ eşitliğini $m$ için çözeriz.

::: corollary cor:rmn-isometry (Uzun rastgele matrisler neredeyse izometridir) {lean="none: rests on thm:rmn-two-sided"}
$A$, @thm:rmn-two-sided içindeki gibi olsun, $0 < \delta \le 1$ ve $t \ge 0$ olsun. $m \ge 144 K^4 (\sqrt n + t)^2 / \delta^2$ ise en az $1 - 2e^{-t^2}$ olasılıkla şu geçerlidir:
$$ (1 - \delta) \lvert x \rvert \le \frac{1}{\sqrt m} \lvert Ax \rvert \le (1 + \delta) \lvert x \rvert \qquad \text{şu bütün vektörler için: } x \in \mathbb{R}^n . $$ {#eq:rmn-isometry}
:::

Bölüm 3'teki rastgele izdüşümlerden farkı “bütün” sözcüğüdür: orada sonlu sayıda uzunluk korunur (@cor:cms-few-dimensions), burada ise $n$ boyutlu bütün bir uzayın uzunlukları korunur. Cilt C5, alt uzayların böyle gömmelerini hızlı en küçük kareler için kullanır. @fig:rmn-ellipse içindeki birim çember, etkiyi $n = 2$ için gösterir.

::: figure fig:rmn-ellipse {fig=p8-rmn-ellipse width=0.85 panels=2}
Beş bağımsız $m \times 2$ Gauss matrisi $A$ için birim çemberin $A/\sqrt m$ altındaki görüntüsü. Esas eksenler düzleme geri döndürülmüştür, yani görüntü $(\frac1m A^{\mathsf T} A)^{1/2}$ matrisi altındadır. Kesikli çizgi birim çemberdir. (a) $m = 10$. (b) $m = 200$.
:::

Gauss elemanlar ve $m \ge n$ için sabitler $1$'dir. En az $1 - 2e^{-t^2/2}$ olasılıkla bütün tekil değerler $\sqrt m - \sqrt n - t$ ile $\sqrt m + \sqrt n + t$ arasındadır [@davidsonszarek2001]. Bunun arkasındaki $\mathbb{E} s_1 \le \sqrt m + \sqrt n$ ve $\mathbb{E} s_n \ge \sqrt m - \sqrt n$ sınırları, Gauss süreçlerinin Bölüm 8'deki karşılaştırmasını gerektirir.

$K$ normu dışarıda bırakılamaz.

::: example ex:rmn-coupon (Bir tabandan satırlar)
Satırlar, @ex:rvd-basis içindeki gibi, $J$'nin $\{1, \ldots, n\}$ üzerinde düzgün dağıldığı $\sqrt n \, e_J$ vektörünün bağımsız kopyaları olsun. Bunlar izotroptur ve $K^2 = n/\log(n + 1)$ olur. Hiçbir satır $\sqrt n \, e_k$ değilse $A e_k = 0$ ve $s_n(A) = 0$ olur. Böyle $k$'lerin sayısının beklenen değeri $n (1 - \frac1n)^m$'dir. İki sayının her ikisinin de eksik kalması olasılığı $(1 - \frac2n)^m \le (1 - \frac1n)^{2m}$'dir, bu yüzden varyans en çok beklenen değer kadardır. Chebyshev eşitsizliği (@thm:chebyshev-inequality) gereğince $s_n(A) > 0$ olayının olasılığı en çok beklenen değerin tersidir. $m = an$ için bu yaklaşık $e^a/n$'dir. Demek ki $n$'nin hiçbir sabit katı bütün izotrop dağılımlar için yeterli değildir.
:::

::: check chk:rmn-two-sided
1. Teoremi $n = 1$ için yazın. Bu, önceki bir bölümün hangi eşitsizliğidir?
2. $A$'nın satırları bağımsızdır ve yarıçapı $\sqrt n$ olan küre üzerinde düzgün dağılmıştır. Hangi $K$'yi kullanabilirsiniz?
3. Satırlar izotrop olsun, ama hepsi aynı $X$ rastgele vektörüne eşit olsun. $A$'nın tekil değerleri nelerdir?
:::
