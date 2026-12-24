---
title: Bir ağda iki grup
source: content/P8-high-dimensional-probability/06-random-matrices/06-rmn-communities.md
source_hash: "acfef512"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n$ kişilik bir ağ bir tablodur: $i$ ile $j$ birbirini tanıyorsa $a_{ij} = 1$, tanımıyorsa $0$ olur. Kişilerin iki gruba ayrıldığını ve aynı gruptan iki kişinin birbirini daha sık tanıdığını varsayalım. Tabloyu görüyoruz, grupları görmüyoruz. Grupları bulabilir miyiz?

::: definition def:rmn-block-model (Aynı büyüklükte iki grup) {lean="none: a random graph with two groups is not in Mathlib"}
$n$ çift, $0 < q < p \le 1$ olsun ve $v \in \{-1, 1\}^n$ vektörünün toplamı $0$ olsun. İki grup $\{ i : v_i = 1 \}$ ve $\{ i : v_i = -1 \}$ kümeleridir. Elemanları $a_{ij} \in \{0, 1\}$, $i \le j$ için bağımsız olan ve $\mathbb{P}(a_{ij} = 1)$ olasılığı $i$ ile $j$ aynı gruptaysa $p$, değilse $q$ olan rastgele simetrik $A$ matrisine **stokastik blok modeli** (stochastic block model) denir.
:::

Köşegende de olasılık $p$'dir ve bu, beklenen değeri basitleştirir. Döngüsüz bir ağda köşegen $0$'dır. Bu, matrisi normu en çok $1$ olan bir köşegen matris kadar değiştirir.

$e = (1, \ldots, 1)$ ile beklenen değer şudur:
$$ \bar A = \mathbb{E} A = \frac{p + q}{2} \, e e^{\mathsf T} + \frac{p - q}{2} \, v v^{\mathsf T} . $$ {#eq:rmn-mean-matrix}
$e$ ve $v$ vektörleri ortogonaldir ve $\lvert e \rvert^2 = \lvert v \rvert^2 = n$ olur. Demek ki $\bar A$'nın özdeğerleri $n \frac{p+q}{2}$ ve $n \frac{p-q}{2}$'dir, diğerlerinin hepsi $0$'dır. İkinci özvektör $v / \sqrt n$'nin işaretleri iki grubu verir. Gördüğümüz tablo, $\bar A$ artı gürültüdür. $A$'nın bir özvektörü ne zaman $\bar A$'nınkine yakındır?

::: theorem thm:rmn-davis-kahan (Bir özvektör için Davis-Kahan teoremi) {lean="none: not in Mathlib"}
$S$ ve $T$ gerçek simetrik $n \times n$ matrisler olsun; $S$'nin özdeğerleri $\lambda_1 \ge \cdots \ge \lambda_n$, $T$'nin özdeğerleri $\lambda_1' \ge \cdots \ge \lambda_n'$ olsun. $k$'yi sabit tutalım ve $\gamma = \min_{j \ne k} \lvert \lambda_j - \lambda_k \rvert > 0$ olduğunu varsayalım. $x$ ve $y$, $Sx = \lambda_k x$ ve $Ty = \lambda_k' y$ koşullarını sağlayan birim vektörler olsun ve $\alpha \in [0, \frac\pi2]$, $x$'ten ve $y$'den geçen doğrular arasındaki açı olsun. O zaman şu sınırlar geçerlidir:
$$ \sin \alpha \le \frac{2 \lVert S - T \rVert}{\gamma} , \qquad \min_{s \in \{-1, 1\}} \lvert x - s y \rvert \le \frac{2 \sqrt2 \, \lVert S - T \rVert}{\gamma} . $$ {#eq:rmn-davis-kahan}
:::

Bu, **Davis-Kahan teoremi**nin (Davis-Kahan theorem) bir biçimidir. Bir özvektör yalnızca işaret farkıyla bilinir, bu yüzden ikinci sınırda iki işaretin en iyisi yer alır.

::: proof
Weyl eşitsizliği (@cor:man-weyl) gereğince $\lvert \lambda_k' - \lambda_k \rvert \le \lVert S - T \rVert$ olur. Buradan şunu elde ederiz:
$$ \lvert (S - \lambda_k) y \rvert \le \lvert (S - T) y \rvert + \lvert (T - \lambda_k') y \rvert + \lvert \lambda_k' - \lambda_k \rvert \le 2 \lVert S - T \rVert . $$
$y = \langle y, x \rangle x + h$ yazalım; burada $h$, $x$'e ortogonaldir. O zaman $\lvert \langle y, x \rangle \rvert = \cos \alpha$ ve $\lvert h \rvert = \sin \alpha$ olur. $h$ vektörü, $S$'nin diğer özdeğerlere ait özvektörlerinin bir bileşimidir (@thm:spectral-real), bu yüzden $\lvert (S - \lambda_k) y \rvert = \lvert (S - \lambda_k) h \rvert \ge \gamma \lvert h \rvert$ olur. Bu, birinci sınırdır. $s \langle x, y \rangle = \cos \alpha$ koşulunu sağlayan $s$ işareti için $\lvert x - s y \rvert^2 = 2 - 2 \cos \alpha \le 2 (1 - \cos^2 \alpha) = 2 \sin^2 \alpha$ olur.
:::

Boşluk gereklidir. $\gamma = 0$ için $x$ özvektörünün kendisi belirli değildir ve $S$'deki küçük bir değişiklik onu herhangi bir açıyla döndürebilir. @fig:rmn-angle içinde $\gamma = 1$ olan bir örnek vardır.

::: figure fig:rmn-angle {fig=p8-rmn-angle width=0.85 panels=2}
(a) $S = \operatorname{diag}(2, 1)$ matrisinin $x$ ve $T = S + E$ matrisinin $y$ birim özvektörleri, en büyük özdeğer için; burada $E$'nin köşegeninde sıfırlar, köşegenin yanında $0.3$ vardır. Açı $\alpha = 15.5$ derecedir ve gri çizgi birim çemberin bir parçasıdır. (b) Düz çizgi, $E$'nin elemanı $0.3$ yerine $r$ olduğunda, yani $\lVert E \rVert = r$ olduğunda $\sin \alpha$ değeridir. Kesikli çizgi $2r$ sınırıdır.
:::

::: theorem thm:rmn-communities (İki grubu bulma) {lean="none: rests on thm:rmn-upper"}
$A$, @def:rmn-block-model içindeki tablo olsun ve $\mu = \min(q, p - q)$ olsun. $w$, $A$'nın ikinci en büyük özdeğeri için bir birim özvektör olsun. Bir $s \in \{-1, 1\}$ işareti için, $s w_i$ sayısının $v_i$ ile aynı işareti taşımadığı $i$ kişilerini sayalım. En az $1 - 2e^{-n}$ olasılıkla bu sayı, iki işaretten biri için en çok $C / \mu^2$ olur. $C = 1152$ sabiti yeterlidir.
:::

::: proof
*Adım 1: gürültü.* $E = A - \bar A$ olsun ve $x$ bir birim vektör olsun. O zaman
$$ \langle Ex, x \rangle = \sum_i E_{ii} x_i^2 + \sum_{i < j} 2 E_{ij} x_i x_j $$
ifadesi, beklenen değeri $0$ olan bağımsız terimlerin bir toplamıdır. Her $E_{ij}$, uzunluğu $1$ olan bir aralıktadır. Ağırlıkların karelerinin toplamı $\sum_i x_i^4 + 4 \sum_{i<j} x_i^2 x_j^2 \le 2 \lvert x \rvert^4 = 2$ koşulunu sağlar. Hoeffding eşitsizliği (@thm:hoeffding) gereğince $\mathbb{P}( \lvert \langle Ex, x \rangle \rvert \ge u ) \le 2e^{-u^2}$ olur. @thm:rmn-upper ispatındaki gibi, ama şimdi $9^n$ noktalı bir ağ, $u^2 = n \log 9 + t^2$ ve @eq:rmn-net-symmetric ile şunu buluruz:
$$ \mathbb{P}\big( \lVert E \rVert \le 3 (\sqrt n + t) \big) \ge 1 - 2e^{-t^2} \qquad (t \ge 0) , $$ {#eq:rmn-noise}
çünkü $2 \sqrt{\log 9} < 3$. $t = \sqrt n$ ile bu, en az $1 - 2e^{-n}$ olasılıkla $\lVert E \rVert \le 6 \sqrt n$ demektir.

*Adım 2: boşluk.* $\bar A$'nın ikinci özdeğeri $n \frac{p-q}{2}$'nin birinci özdeğere uzaklığı $nq$, $0$'a uzaklığı $n \frac{p-q}{2}$'dir. Demek ki $\gamma \ge n \mu / 2$ ve $\gamma > 0$ olur.

*Adım 3: sayım.* @thm:rmn-davis-kahan gereğince $\big\lvert \frac{v}{\sqrt n} - s w \big\rvert \le 2 \sqrt2 \cdot \frac{6 \sqrt n}{n \mu/2} = \frac{24 \sqrt2}{\mu \sqrt n}$ koşulunu sağlayan bir $s$ işareti vardır. $\sqrt n$ ile çarpar ve kare alırız:
$$ \sum_{i=1}^n \big( v_i - s \sqrt n \, w_i \big)^2 \le \frac{1{,}152}{\mu^2} . $$
$s w_i$'nin işareti $v_i = \pm 1$ işareti değilse, $i$ numaralı terim en az $1$'dir. Demek ki böyle $i$'lerin sayısı en çok $1152/\mu^2$ olur.
:::

Sabit $p$ ve $q$ için hata sayısı $n$ ile büyümez. Sabitin değeri küçük ağlar için çok fazla büyüktür: $\mu = 0.1$ için sınır $115\,200$ kişidir. Gerçek bir örneklemde yöntem çok daha iyi sonuç verir.

::: example ex:rmn-network (Dört yüz kişi)
$n = 400$, $p = 0.3$ ve $q = 0.1$ olsun. $\bar A$'nın özdeğerleri $400 \cdot 0.2 = 80$ ve $400 \cdot 0.1 = 40$'tır. @fig:rmn-network içindeki örneklemde $A$'nın en büyük üç özdeğeri $81.3$, $41.3$ ve $15.2$'dir, gürültünün normu da $\lVert E \rVert = 15.3$'tür. İkinci özvektörün işaretleri iki grubu hatasız verir. @exr:rmn-errors daha küçük $p - q$ için hataları sayar.
:::

::: figure fig:rmn-network {fig=p8-rmn-network width=1.0 panels=3}
$n = 400$, $p = 0.3$ ve $q = 0.1$ olan bir tablo. (a) Tablonun ilk $100$ kişiye ait parçası; her $1$ için bir nokta vardır. (b) Bu kişiler ikinci özvektör $w$'nin elemanlarına göre sıralandıktan sonra aynı parça. (c) Bütün kişiler için $\sqrt n \, w$'nin sıralanmış elemanları. Kesikli çizgiler, $\bar A$ için değerler olan $-1$ ve $1$'dedir.
:::

Birçok büyük ağda $p$ ve $q$ olasılıkları, $n$ büyürken $0$'a yakınsar. Bu ağlar için @eq:rmn-noise sınırı fazla zayıftır, çünkü elemanların varyansının küçük olduğunu kullanmaz. Bölüm 7 bunu giderir.

::: check chk:rmn-communities
1. İspat $q > 0$ koşulunu nerede kullanıyor? $q = 0$ için hangi özvektör sorun çıkarır?
2. Teorem neden hangi grubun hangisi olduğunu söyleyemez?
3. $S = \operatorname{diag}(1, 1)$ olsun. Her $y$ birim vektörü için, $S$'ye yakın olan ve en büyük özdeğeri için özvektörü $y$ olan bir $T$ matrisi bulun.
:::
