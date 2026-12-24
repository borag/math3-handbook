---
title: Talagrand eşitsizliği
source: content/P8-high-dimensional-probability/04-convex-distance/03-tcd-inequality.md
source_hash: "93501de1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısmın teoremi, olasılığı ne olursa olsun bütün kümeler için dışbükey uzaklığın bir üstel momentini sınırlar.

::: theorem thm:tcd-talagrand (Talagrand eşitsizliği) {lean="none: not in Mathlib; the induction needs measures on sections"}
$X = (X_1, \ldots, X_n)$ vektörünün koordinatları bağımsız olsun ve değerlerini $S_i \subseteq \mathbb{R}^d$ kapalı kümelerinde alsın. $A \subseteq S$ boş olmayan kompakt bir küme olsun. O zaman
$$ \mathbb{P}(A) \; \mathbb{E} \exp\Big( \frac{d_T(X, A)^2}4 \Big) \le 1 . $$ {#eq:tcd-talagrand}
:::

Buna **dışbükey uzaklık eşitsizliği** (convex distance inequality) denir. Markov eşitsizliği gereğince bu, $t \ge 0$ için $\mathbb{P}(A) \, \mathbb{P}(d_T(X, A) \ge t) \le e^{-t^2/4}$ verir.

Ortalama için ölçülebilir bir fonksiyon gerekir. Bunun için kompakt bir $A$ kümesi alırız.

::: lemma lem:tcd-measurable (Kompakt kümeler) {lean="none: it uses the convex distance"}
$A \subseteq S$ boş olmayan kompakt bir küme olsun. O zaman $\{ x \in S : d_T(x, A) \le a \}$ kümesi her $a \ge 0$ için kapalıdır. Özel olarak, $x \mapsto d_T(x, A)$ bir Borel fonksiyonudur.
:::

Bir limit, koordinatları yalnızca eşit hâle getirebilir; eşit koordinatları farklı hâle getiremez. Bu yüzden $d_T$ limitte aşağı sıçrayabilir ama yukarı sıçrayamaz. Bir örnek, $[0, 1]$ içindeki $A = \{0\}$ kümesi ve $\frac1k \to 0$ noktalarıdır. Adımlar @exr:tcd-measurable alıştırmasındadır.

## Sayılar için bir eşitsizlik

::: lemma lem:tcd-exponent (En iyi ağırlık) {lean="none: a new tie, planned for this chapter"}
Her $r \in (0, 1]$ için şunu sağlayan bir $\lambda \in [0, 1]$ vardır:
$$ r^{-\lambda} e^{(1 - \lambda)^2/4} \le 2 - r . $$ {#eq:tcd-exponent}
$r \le e^{-1/2}$ için $\lambda = 0$ alabiliriz, $r \ge e^{-1/2}$ için de $\lambda = 1 + 2 \log r$ alabiliriz.
:::

Bu iki seçim, sol tarafın en küçük olduğu yerlerdir. @exr:tcd-exponent lemmayı ispatlar, @fig:tcd-exponent ise iki tarafın birbirine ne kadar yakın olduğunu gösterir.

::: figure fig:tcd-exponent {fig=p8-tcd-exponent width=0.62}
$r^{-\lambda} e^{(1-\lambda)^2/4}$ ifadesinin $\lambda \in [0, 1]$ üzerindeki en küçük değeri (düz çizgi) ve $2 - r$ doğrusu (kesikli çizgi). $r \le e^{-1/2} = 0.607$ için (ince çizgi) en küçük değer $e^{1/4} = 1.284$ olur. İki eğri $r = 1$ noktasında birbirine değer (nokta).
:::

## İspat

İspat, $n$ üzerinde tümevarımladır. $A \subseteq S' \times S_{n+1}$ kümesini son koordinat olan $\omega$'da kesin. $A_\omega$ kesiti küçük olabilir. $A$'nın $S'$ üzerine $B$ izdüşümü daha büyüktür ama son koordinatta bir değişikliğe daha mal olur. $A_\omega$'ya $\lambda$ ağırlığıyla, $B$'ye $1 - \lambda$ ağırlığıyla gideriz. @fig:tcd-induction bu kümeleri gösteriyor.

::: figure fig:tcd-induction {fig=p8-tcd-induction width=0.72}
Bir $S' \times S_{n+1}$ çarpımında kompakt bir $A$ kümesi (boyalı), onun $\omega$ yüksekliğindeki $A_\omega$ kesiti (kalın) ve $S'$ üzerine $B$ izdüşümü (kalın, eksen üzerinde, kesikli çizgilerin altında). İnce yatay çizgi $\omega$ yüksekliğidir. $(x, \omega)$ noktasından, $\omega$ yüksekliğinde kalarak $A_\omega$'ya gidilebilir ya da son koordinat değiştirilip $A$'nın $B$ üzerindeki bir noktasına gidilebilir.
:::

::: proof (@thm:tcd-talagrand için ispat)
$\mathbb{P}(A) = 0$ ise ispatlanacak bir şey yoktur, çünkü $d_T^2 \le n$ olur. $\mathbb{P}(A) > 0$ olsun.

*Bir koordinat.* $n = 1$ için tek fiyat $\alpha_1 = 1$'dir, bu yüzden $d_T(x, A)$ uzaklığı $A$ üzerinde $0$, dışında $1$'dir. $p = \mathbb{P}(A)$ ve $e^{1/4} \le 2$ ile şunu elde ederiz:
$$ p \; \mathbb{E} \, e^{d_T(X, A)^2/4} = p \big( p + (1 - p) e^{1/4} \big) \le p (2 - p) \le 1 . $$

*Bir koordinatı daha olan bir çarpımda uzaklıklar.* Teoremin $n$ koordinat için geçerli olduğunu varsayalım. $S' = S_1 \times \cdots \times S_n$ olsun ve $A \subseteq S' \times S_{n+1}$ kompakt olsun. $\omega \in S_{n+1}$ için şunları tanımlayalım:
$$ A_\omega = \{ y \in S' : (y, \omega) \in A \} , \qquad B = \{ y \in S' : (y, \omega') \in A \text{ en az bir eleman için: } \omega' \in S_{n+1} \} . $$
Her iki küme de kompakttır, $B$ boş değildir ve $A_\omega \subseteq B$ olur. İddiamız şudur: $x \in S'$, $\omega \in S_{n+1}$ ve $0 \le \lambda \le 1$ için
$$ d_T((x, \omega), A)^2 \le (1 - \lambda)^2 + \lambda \, d_T(x, A_\omega)^2 + (1 - \lambda) \, d_T(x, B)^2 , $$ {#eq:tcd-step}
eğer $A_\omega \ne \emptyset$ ise. $A_\omega = \emptyset$ ise iddia, @eq:tcd-step eşitsizliğinin $\lambda = 0$ için ortadaki terim olmadan yazılmış hâlidir.

$u \in V(x, A_\omega)$ ve $w \in V(x, B)$, $0$'a en yakın noktalar olsun. $y \in A_\omega$ olmak üzere $(x, \omega)$ ile $(y, \omega)$'nın bir örüntüsü $(h(x, y), 0)$'dır, bu yüzden $(u, 0) \in V((x, \omega), A)$ olur. Her $y \in B$ için $(y, \omega') \in A$ olacak şekilde bir $\omega'$ vardır ve örüntü $(h(x, y), \mathbf{1}_{\omega \ne \omega'})$ olur. $w$'nin ağırlıklarıyla ortalama alalım. Bu ortalama, bir $s \in [0, 1]$ ile $(w, s) \in V((x, \omega), A)$ noktasıdır. Örtü dışbükeydir, bu yüzden $\lambda (u, 0) + (1 - \lambda)(w, s)$ noktasını içerir. @prop:tcd-hull ve $\lvert \cdot \rvert^2$ fonksiyonunun dışbükeyliği gereğince
$$ d_T((x, \omega), A)^2 \le \lvert \lambda u + (1 - \lambda) w \rvert^2 + (1 - \lambda)^2 s^2 \le \lambda \lvert u \rvert^2 + (1 - \lambda) \lvert w \rvert^2 + (1 - \lambda)^2 . $$
İddia budur ve $A_\omega = \emptyset$ için yalnızca $(w, s)$ noktasını kullanırız.

*İlk koordinatlar üzerinden ortalama.* $X'$, $X$'in ilk $n$ koordinatı olsun ve bunların dağılımını $\mathbb{P}'$ ile gösterelim. $\omega$'yı sabit tutalım ve $q = \mathbb{P}'(B)$ ve $p(\omega) = \mathbb{P}'(A_\omega)$ diyelim. @thm:fub-tonelli gereğince $p$ fonksiyonu ölçülebilirdir ve $\mathbb{P}(A) = \mathbb{E} \, p(X_{n+1}) \le q$ olur, dolayısıyla $q > 0$ olur. Şunu gösterelim:
$$ I(\omega) := \mathbb{E} \exp\Big( \frac{d_T((X', \omega), A)^2}4 \Big) \le \frac1q \Big( 2 - \frac{p(\omega)}q \Big) . $$ {#eq:tcd-section}
$p(\omega) = 0$ ise $\lambda = 0$ ile @eq:tcd-step ve $B$ için tümevarım varsayımı $I(\omega) \le e^{1/4}/q \le 2/q$ verir. $p(\omega) > 0$ olsun ve $0 < \lambda < 1$ olsun. @eq:tcd-step ile $\frac1\lambda$ ve $\frac1{1-\lambda}$ üsleriyle Hölder eşitsizliği (@thm:lsp-holder) gereğince
$$ I(\omega) \le e^{(1-\lambda)^2/4} \Big( \mathbb{E} \, e^{d_T(X', A_\omega)^2/4} \Big)^\lambda \Big( \mathbb{E} \, e^{d_T(X', B)^2/4} \Big)^{1-\lambda} \le e^{(1-\lambda)^2/4} \, p(\omega)^{-\lambda} \, q^{-(1-\lambda)} . $$
$\lambda = 0$ ve $\lambda = 1$ için aynı sınır Hölder eşitsizliği olmadan da geçerlidir. Sağ taraf, $r = p(\omega)/q \in (0, 1]$ olmak üzere $\frac1q r^{-\lambda} e^{(1-\lambda)^2/4}$ ifadesidir. Şimdi @lem:tcd-exponent bize @eq:tcd-section eşitsizliğini verir.

*Son koordinat üzerinden ortalama.* $X_{n+1}$ değişkeni $X'$'nden bağımsızdır. @thm:fub-tonelli gereğince $I(X_{n+1})$'in ortalaması teoremdeki ortalamadır. $r = \mathbb{P}(A)/q$ diyelim. O zaman
$$ \mathbb{P}(A) \, \mathbb{E} \exp\Big( \frac{d_T(X, A)^2}4 \Big) \le \frac{\mathbb{P}(A)}q \Big( 2 - \frac{\mathbb{P}(A)}q \Big) = r(2 - r) \le 1 . $$
:::

## Bütün Borel kümeleri

Eşitsizliğin sıradaki biçimi, ölçülebilir uzaklıklarla ilgili bütün sorulardan kaçınır.

::: corollary cor:tcd-borel (Aralarında uzaklık olan iki küme) {lean="none: rests on thm:tcd-talagrand"}
$A, B \subseteq S$ Borel kümeleri olsun, $A \ne \emptyset$ olsun ve $t \ge 0$ olsun. Her $x \in B$ için $d_T(x, A) \ge t$ ise
$$ \mathbb{P}(A) \, \mathbb{P}(B) \le e^{-t^2/4} . $$ {#eq:tcd-borel}
:::

::: proof
$\mathbb{P}(A) > 0$ olsun ve $0 < \delta < \mathbb{P}(A)$ olsun. $X$'in dağılımı, $\mathbb{R}^{nd}$ üzerinde toplam kütlesi $1$ olan bir Borel ölçüsüdür. Bu yüzden @thm:rmk-regular gereğince $\mathbb{P}(K) \ge \mathbb{P}(A) - \delta$ olacak şekilde kompakt bir $K \subseteq A$ vardır. $x \in B$ için $d_T(x, K) \ge d_T(x, A) \ge t$ olur. Böylece @thm:tcd-talagrand ve Markov eşitsizliği $\mathbb{P}(K) \, \mathbb{P}(B) \le e^{-t^2/4}$ verir. $\delta \to 0$ alalım.
:::

$\mathbb{P}(A) = \frac12$ için bu, $\mathbb{P}(B) \le 2e^{-t^2/4}$ demektir ve bu sınır $t \ge 4.61$ için $\%1$'in altındadır.

::: remark rem:tcd-general (Başka çarpımlar)
Talagrand, @eq:tcd-talagrand eşitsizliğini $S_i$ kapalı kümelerinin yerine keyfî olasılık uzayları için ve çarpımın her ölçülebilir $A$ kümesi için ispatladı [@talagrand1995, Kısım 4.1]. Orada $d_T(\cdot, A)$ ölçülebilir olmak zorunda değildir ve ortalamanın yerini bir üst integral alır.
:::

::: check chk:tcd-inequality
1. İspat, koordinatların bağımsız olduğunu nerede kullanıyor?
2. İspat neden her $\omega$ için $\lambda = 1$ almıyor ve neden $\lambda = 0$ almıyor?
:::
