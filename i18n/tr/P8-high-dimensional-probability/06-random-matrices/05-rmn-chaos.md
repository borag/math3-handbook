---
title: Kuadratik formlar
source: content/P8-high-dimensional-probability/06-random-matrices/05-rmn-chaos.md
source_hash: "81ced801"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Önceki kısımdaki $\lvert Ax \rvert^2$ karesi, bağımsız terimlerin bir toplamıdır. Bağımsız değişkenlerdeki genel bir $\langle X, AX \rangle = \sum_{i,j} a_{ij} X_i X_j$ kuadratik formu ise böyle değildir, çünkü her $X_i$, $2n - 1$ terimde bulunur. Bernstein eşitsizliği $a_{ii} X_i^2$ terimlerini ele alır. $i \ne j$ olan terimler için $X$'in iki kopyasından birinin yerine bağımsız bir kopya koyarız. Buna **bağımsızlaştırma** (decoupling) denir.

::: lemma lem:rmn-decoupling (Bağımsızlaştırma) {lean="none: not in Mathlib"}
$X = (X_1, \ldots, X_n)$ vektörünün koordinatları bağımsız, ortalamaları $0$ ve varyansları sonlu olsun. $X'$, $X$'in bağımsız bir kopyası olsun ve $B$, köşegeninde sıfırlar bulunan gerçek bir $n \times n$ matris olsun. O zaman her dışbükey $F: \mathbb{R} \to \mathbb{R}$ fonksiyonu için şu geçerlidir:
$$ \mathbb{E} F( \langle X, BX \rangle ) \le \mathbb{E} F( 4 \langle X, BX' \rangle ) . $$ {#eq:rmn-decoupling}
:::

İspat, her indisi $\frac12$ olasılıkla içeren rastgele bir $I$ indis kümesi alır. Bir $i \ne j$ ikilisi için $i \in I$ ve $j \notin I$ olması olasılığı $\frac14$'tür ve $4$ çarpanının kaynağı budur. $I$'yı sabit tutalım. Birinci çarpanların indisi $I$'nın içinde, ikincilerinki $I$'nın dışındadır. Bu yüzden iki aile bağımsızdır ve $X_j$ yerine $X_j'$ konabilir. Adımlar @exr:rmn-decoupling alıştırmasındadır.

::: theorem thm:rmn-hanson-wright (Hanson-Wright eşitsizliği) {lean="none: the sub-Gaussian norm is not in Mathlib"}
$X = (X_1, \ldots, X_n)$ vektörünün koordinatları bağımsız, ortalamaları $0$ olsun ve $K > 0$ olmak üzere $\lVert X_i \rVert_{\psi_2} \le K$ sağlansın. $A \ne 0$ gerçek bir $n \times n$ matris olsun. O zaman her $t \ge 0$ için şu geçerlidir:
$$ \mathbb{P}\big( \lvert \langle X, AX \rangle - \mathbb{E} \langle X, AX \rangle \rvert \ge t \big) \le 2 \exp\Big( - c \min\Big( \frac{t^2}{K^4 \lVert A \rVert_F^2} , \frac{t}{K^2 \lVert A \rVert} \Big) \Big) . $$ {#eq:rmn-hanson-wright}
:::

Buna **Hanson-Wright eşitsizliği** (Hanson-Wright inequality) denir. Matrisin simetrik olması gerekmez ve $c$ evrensel bir sabittir.

::: proof
$B$, $A$'nın köşegenine sıfırlar konarak elde edilen matris olsun ve $M$, @eq:rmn-hanson-wright eşitsizliğindeki minimum olsun. $t = 0$ için sınır $2$'dir, bu yüzden $t > 0$ olsun. $A$'nın köşegeni ya da $B$ matrisi sıfırsa, formun ona ait parçası $0$'dır ve o parça için ispatlanacak bir şey yoktur.

*Adım 1: köşegen.* $X_i^2 - \mathbb{E} X_i^2$ değişkenleri bağımsızdır ve $\psi_1$ normları en çok $2K^2$'dir (@lem:sgv-product, @sec:sgv-psi1). Ayrıca $\sum_i a_{ii}^2 \le \lVert A \rVert_F^2$ ve $\lvert a_{ii} \rvert = \lvert \langle A e_i, e_i \rangle \rvert \le \lVert A \rVert$ sağlanır. Buna göre @eq:sgv-bernstein-weights eşitsizliği şunu verir:
$$ \mathbb{P}\Big( \Big\lvert \sum_i a_{ii} (X_i^2 - \mathbb{E} X_i^2) \Big\rvert \ge \frac t2 \Big) \le 2 \exp\Big( - \min\Big( \frac{t^2}{64 K^4 \lVert A \rVert_F^2} , \frac{t}{8 K^2 \lVert A \rVert} \Big) \Big) \le 2 e^{-M/64} . $$ {#eq:rmn-diagonal}

*Adım 2: köşegen dışındaki üstel moment.* $\lambda \in \mathbb{R}$ olsun. @lem:rmn-decoupling gereğince $\mathbb{E} e^{\lambda \langle X, BX \rangle} \le \mathbb{E} e^{4 \lambda \langle X, BX' \rangle}$ olur. $X'$'yü sabit tutalım. Üs, bağımsız $4 \lambda (BX')_i X_i$ terimlerinin bir toplamıdır. @thm:sgv-equivalence gereğince her biri için $\mathbb{E} e^{s X_i} \le e^{K^2 s^2}$ sağlanır, bu yüzden $X$ üzerinden ortalama en çok $e^{16 K^2 \lambda^2 \lvert BX' \rvert^2}$ olur. Şimdi $X'$'den bağımsız bir standart Gauss vektörü $g$, üssü $X'$'ye göre doğrusal yapar. $a^2 = 32 K^2 \lambda^2$, $a \ge 0$ ile şunu elde ederiz:
$$ \mathbb{E} e^{16 K^2 \lambda^2 \lvert BX' \rvert^2} = \mathbb{E} e^{a \langle g, BX' \rangle} = \mathbb{E} e^{a \langle B^{\mathsf T} g, X' \rangle} \le \mathbb{E} e^{K^2 a^2 \lvert B^{\mathsf T} g \rvert^2} . $$
Son adım, $g$ sabit tutularak önce $X'$ üzerinden ortalama alır. Bütün integrandlar pozitiftir, bu yüzden Tonelli teoremi (@thm:fub-tonelli) her sıraya izin verir.

*Adım 3: Gauss integrali.* $s_1 \ge \cdots \ge s_n$, $B$'nin tekil değerleri olsun. Tekil değer ayrışımı ve Gauss dağılımının dönme altında değişmezliği gereğince $\lvert B^{\mathsf T} g \rvert^2$, $\sum_k s_k^2 g_k^2$ ile aynı dağılıma sahiptir. $b < \frac12$ için $\mathbb{E} e^{b g_k^2} = (1 - 2b)^{-1/2}$ olur ve $(1 - y)^{-1/2} \le e^y$ eşitsizliği $0 \le y \le \frac12$ için geçerlidir. Buna göre $64 K^4 \lambda^2 \lVert B \rVert^2 \le \frac12$ için şu geçerlidir:
$$ \mathbb{E} e^{\lambda \langle X, BX \rangle} \le \prod_k \big( 1 - 64 K^4 \lambda^2 s_k^2 \big)^{-1/2} \le e^{64 K^4 \lambda^2 \lVert B \rVert_F^2} . $$ {#eq:rmn-chaos-moment}

*Adım 4: köşegen dışındaki kuyruk.* $B \ne 0$ ise $u = t/2$ ve $\lambda = \min\big( \frac{u}{128 K^4 \lVert B \rVert_F^2} , \frac{1}{12 K^2 \lVert B \rVert} \big)$ alalım. Bu $\lambda$'ya Adım 3'te izin vardır. Markov eşitsizliği $\mathbb{P}( \langle X, BX \rangle \ge u ) \le e^{-\lambda u + 64 K^4 \lambda^2 \lVert B \rVert_F^2} \le e^{-\lambda u/2}$ verir ve $-B$ için de aynı sınır geçerlidir. Burada $\lVert B \rVert_F \le \lVert A \rVert_F$ ve $\lVert B \rVert \le \lVert A \rVert + \max_i \lvert a_{ii} \rvert \le 2 \lVert A \rVert$ sağlanır. Buradan şunu buluruz:
$$ \mathbb{P}\Big( \lvert \langle X, BX \rangle \rvert \ge \frac t2 \Big) \le 2 \exp\Big( - \min\Big( \frac{t^2}{1{,}024 K^4 \lVert A \rVert_F^2} , \frac{t}{96 K^2 \lVert A \rVert} \Big) \Big) \le 2 e^{-M/1{,}024} . $$

*Adım 5: toplam.* $\mathbb{E} \langle X, BX \rangle = 0$ olduğundan @eq:rmn-hanson-wright eşitsizliğindeki olasılık en çok $4 e^{-M/1024}$ olur. Bir olasılık aynı zamanda en çok $1$'dir ve $\min(1, 4 e^{-y}) \le 2 e^{-y/2}$ eşitsizliği $y \ge 0$ için geçerlidir. Bu yüzden $c = 1/2048$ yeterlidir.
:::

Sınır, $t = K^2 \lVert A \rVert_F^2 / \lVert A \rVert$ değerine kadar Gauss tipindedir, oradan sonra üsteldir. @fig:rmn-chaos bir örnek gösterir.

::: figure fig:rmn-chaos {fig=p8-rmn-chaos width=0.85}
$\mathbb{P}( \langle g, Ag \rangle - \mathbb{E} \langle g, Ag \rangle \ge t )$ olasılığının logaritması; burada $g$, $\mathbb{R}^{101}$ içinde bir standart Gauss vektörü, $A$ ise bir elemanı $10$ ve $100$ elemanı $1$ olan köşegen matristir: kesin dağılımdan elde edilen düz çizgi. Kesikli çizgi, Gauss hızı olan $-t^2/(4 \lVert A \rVert_F^2)$ ifadesidir. Noktalı çizginin eğimi, üstel hızın eğimi olan $-1/(2 \lVert A \rVert)$ değeridir.
:::

::: example ex:rmn-chi-squared (Ki-kare dağılımına dönüş)
$A = I_n$ ve $X = g$ olsun. O zaman $\lVert A \rVert_F^2 = n$ ve $\lVert A \rVert = 1$ olur ve @eq:rmn-hanson-wright eşitsizliği $\mathbb{P}( \lvert \lvert g \rvert^2 - n \rvert \ge t )$ olasılığını $2 \exp(-c' \min(t^2/n, t))$ ile üstten sınırlar. Bu, @eq:sgv-chi-squared eşitsizliğidir; orada $c' = \frac18$ alınmıştır. Boyutu $k$ olan bir alt uzaya $P$ ortogonal izdüşümü için sayılar $\lVert P \rVert_F^2 = \operatorname{tr} P = k$ ve $\lVert P \rVert = 1$ olur. O zaman sınır, $n$ koordinatın hepsi yer aldığı hâlde, $k$ karenin bir toplamı için olan sınırdır.
:::

::: corollary cor:rmn-distance (Bir alt uzaya uzaklık) {lean="none: rests on thm:rmn-hanson-wright"}
$X$, @thm:rmn-hanson-wright içindeki gibi olsun ve her $i$ için $\mathbb{E} X_i^2 = 1$ sağlansın. $H$, $\mathbb{R}^n$'nin $n - k$ boyutlu sabit bir alt uzayı olsun; burada $k \ge 1$'dir. O zaman her $t \ge 0$ için şu geçerlidir:
$$ \mathbb{P}\big( \big\lvert \operatorname{dist}(X, H) - \sqrt k \big\rvert \ge t \big) \le 2 e^{-c t^2/K^4} . $$ {#eq:rmn-distance}
:::

İspat @exr:rmn-distance alıştırmasıdır. $k = n$ için bu sonuç @thm:rvd-norm ile aynıdır. Küçük $k$ için az şey söyler: bir işaret vektörünün $H = \{ x_1 = x_2 \}$ alt uzayına uzaklığı $\frac12$ olasılıkla $0$'dır.

::: check chk:rmn-chaos
1. $n = 1$ ve $F(x) = x^2$ alarak, $\mathbb{E} X_1^4$ büyükse @eq:rmn-decoupling eşitsizliğinin köşegeni sıfırdan farklı olan bir matris için yanlış olduğunu gösterin.
2. $X$ rastgele işaretlerden oluşan bir vektör ve $A$ bir köşegen matris olsun. @thm:rmn-hanson-wright ne söyler ve doğru olan nedir?
3. Ortalaması $0$ ve varyansı $1$ olan koordinatlar için $\mathbb{E} \langle X, AX \rangle$ değerini hesaplayın.
:::
