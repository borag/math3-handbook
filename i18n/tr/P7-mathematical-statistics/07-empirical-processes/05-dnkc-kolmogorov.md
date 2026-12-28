---
title: Kolmogorov dağılımı
source: content/P7-mathematical-statistics/07-empirical-processes/05-dnkc-kolmogorov.md
source_hash: "41da52fe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:dnkc-donsker-line gereğince $\sqrt n \, \sup_t \lvert F_n(t) - F(t) \rvert$ en büyük uzaklığının limit dağılımı, $F$ sürekliyse, $\sup \lvert B \rvert$'nin dağılımıdır. Bu dağılımı, büyüklükleri aynı olan iki örneklem için yolları sayarak buluruz. Sonra tek bir örneklem için ve büyüklükleri farklı olan örneklemler için limit dağılımları çıkar.

## Aynı büyüklükte iki örneklem

::: theorem thm:dnkc-two-samples (İki örneklem için kesin dağılım) {lean="none: no such count of paths"}
$X_1, \ldots, X_n, Y_1, \ldots, Y_n$ bağımsız olsun, dağılım fonksiyonları aynı ve sürekli olsun ve $D$, iki örneklemin ampirik dağılım fonksiyonları arasındaki en büyük uzaklık olsun. $1 \le k \le n$ olan $k$ doğal sayıları için şu sağlanır:
$$ P \Big( D \ge \frac kn \Big) = \frac{2}{\binom{2n}{n}} \sum_{j=1}^{\lfloor n/k \rfloor} (-1)^{j+1} \binom{2n}{n + jk} . $$ {#eq:dnkc-two-samples}
:::

::: proof
$1$ olasılıkla $2n$ değerin hepsi farklıdır. Onları artan sırada okuyun ve her $X_i$ için $+1$, her $Y_i$ için $-1$ adımı olan bir yol çizin. İki değer arasında yolun yüksekliği, iki ampirik dağılım fonksiyonunun farkının $n$ katıdır. Yol $2n$ adımda $0$'dan $0$'a gider ve böyle $\binom{2n}{n}$ yolun hepsinin olasılığı aynıdır. Demek ki $k$ yüksekliğindeki doğruya ya da $-k$'deki doğruya değen yolları sayarız.

*İçerme ve dışlama.* Her değme için doğrunun işaretini zaman sırasıyla yazın ve kendinden öncekini tekrarlayan her işareti atlayın. Bu, yolun *kelimesidir*. $j \ge 1$ için $A_j$, yüksekliklerin sırayla ve $k$ ile başlayarak $k, -k, k, \ldots$ olduğu $t_1 < \cdots < t_j$ zamanları bulunan yolların kümesi olsun. $B_j$, $-k$ ile başlayan aynı küme olsun. Kelimesinin uzunluğu $m \ge 1$ olan ve $+$ ile başlayan bir yol $A_1, \ldots, A_m$ ve $B_1, \ldots, B_{m-1}$ kümelerindedir ve bu kümelerin başka hiçbirinde değildir. $-$ ile başlayan bir kelime için $A$ ile $B$'nin yerini değiştirin. $m$ terimli $1 - 1 + 1 - \cdots$ toplamı, tek sayı olan $m$ için $1$ ve çift sayı olan $m$ için $0$'dır ve $m$ ile $m - 1$'in tam olarak biri tek sayıdır. Demek ki en az bir kez değen her yol için şu sağlanır:
$$ \sum_{j \ge 1} (-1)^{j+1} ( \mathbf{1}_{A_j} + \mathbf{1}_{B_j} ) = 1 , $$
ve hiç değmeyen bir yol için toplam $0$'dır. Bütün yollar üzerinden toplarız: değen yolların sayısı $\sum_j (-1)^{j+1} ( \lvert A_j \rvert + \lvert B_j \rvert )$'dir.

*Tekrarlanan yansıma.* $\lvert A_j \rvert$'nin, $0$'dan $2jk$ yüksekliğine giden $2n$ adımlı yolların sayısı olduğunu gösteriyoruz. $A_j$'deki bir yol için $\tau_1$, $k$ yüksekliğine ulaşılan ilk zaman olsun; $\tau_2$ ise $\tau_1$'den sonra $-k$'ye ulaşılan ilk zaman olsun ve $\tau_j$'ye kadar böyle sürsün. $i < j$ için $\tau_i$ ile $\tau_{i+1}$ arasındaki adımları $(-1)^i$ ile, $\tau_j$'den sonraki adımları $(-1)^j$ ile çarpın (@fig:dnkc-reflections). $\tau_i$'den $\tau_{i+1}$'e eski yol $(-1)^i \, 2k$ kadar değişir, dolayısıyla yeni yol $2k$ kadar yükselir. $\tau_j$'den sonra yeni yol $k$ kadar yükselir. Demek ki $\tau_i$'de, ilk kez, $(2i - 1) k$ yüksekliğindedir ve $2jk$'de biter. Tersine, $0$'dan $2jk$'ye giden bir yol $k, 3k, \ldots, (2j-1)k$'den bu sırayla geçer. Oralardaki ilk zamanlar $\tau_i$'lerdir ve aynı çarpma $A_j$'deki bir yolu geri verir.

$0$'dan $2jk$'ye giden bir yolun yukarı doğru $n + jk$ adımı vardır. Demek ki $\lvert A_j \rvert = \binom{2n}{n + jk}$'dir; bu, $jk > n$ için $0$'dır ve $+$ ile $-$ arasındaki simetriden $\lvert B_j \rvert = \lvert A_j \rvert$'dir.
:::

$j = 1$ için bu, yansıma ilkesidir (@thm:reflection-principle).

::: figure fig:dnkc-reflections {fig=p7-dnkc-reflections width=0.95}
$k = 3$'teki doğruya ve daha sonra $-3$'teki doğruya değen, $24$ adımlı bir yol (kalın). İnce düz çizgili yol, ilk değmeden sonra onun $3$ yüksekliğindeki doğruya göre ayna görüntüsüdür ve $2k = 6$'da biter. Kesikli yol, ikinci değmeden sonra ince yolun $9$ yüksekliğindeki doğruya göre ayna görüntüsüdür ve $4k = 12$'de biter.
:::

::: example ex:dnkc-five-sets (Beş kümede bulunan bir yol)
Kelimesi $+ - +$ olan bir yol $A_1, A_2, A_3, B_1, B_2$ kümelerindedir. Bunların işaretleri $+ - +$ ve $+ -$, toplamları $1$'dir.
:::

## Limit

::: theorem thm:dnkc-kolmogorov (Kolmogorov'un limit dağılımı) {lean="none: no Brownian bridge"}
$B$, $[0, 1]$ üzerinde bir Brown köprüsü olsun. $x > 0$ için şu sağlanır:
$$ P \big( \sup \lvert B \rvert > x \big) = P \big( \sup \lvert B \rvert \ge x \big) = 2 \sum_{j=1}^\infty (-1)^{j+1} e^{-2 j^2 x^2} . $$ {#eq:dnkc-kolmogorov}
$F$ sürekli bir dağılım fonksiyonu olsun ve $F_n$ ile $F_m'$, $F$'den alınan bağımsız örneklemlerin ampirik dağılım fonksiyonları olsun. O zaman şu sağlanır:
$$ \sqrt n \, \sup_t \lvert F_n(t) - F(t) \rvert \Rightarrow \sup \lvert B \rvert , \qquad \sqrt{\tfrac{nm}{n + m}} \, \sup_t \lvert F_n(t) - F_m'(t) \rvert \Rightarrow \sup \lvert B \rvert , $$
ikincisi, $n \to \infty$ ve $m \to \infty$ nasıl olursa olsun geçerlidir.
:::

::: proof
*Terimler için bir sınır.* $1 \le l \le n$ için şu sağlanır:
$$ \frac{\binom{2n}{n+l}}{\binom{2n}{n}} = \prod_{i=1}^l \Big( 1 - \frac{l}{n + i} \Big) \le \exp \Big( - \sum_{i=1}^l \frac{l}{n+i} \Big) \le e^{-l^2/(2n)} , $$ {#eq:dnkc-ratio}
çünkü $n + i \le 2n$'dir. $l^2/n \to c$ ise çarpımın logaritması $-\frac{l^2}{n} + O(l^3/n^2)$'dir, dolayısıyla oran $e^{-c}$'ye gider.

*Eşit örneklemler.* $m = n$ ve $D = \sup_t \lvert F_n(t) - F_n'(t) \rvert$ olsun. $x > 0$ ve $k = \lceil x \sqrt{2n} \rceil$ için $\sqrt{n/2} \, D \ge x$ ancak ve ancak $n D \ge k$ ise sağlanır. $k^2/n \to 2x^2$ olduğundan @eq:dnkc-two-samples içinde $l = jk$ olan oran $e^{-2 j^2 x^2}$'ye gider ve @eq:dnkc-ratio gereğince en çok $e^{-j^2 x^2}$'dir. Demek ki baskın yakınsaklık gereğince $P(\sqrt{n/2} \, D \ge x)$, @eq:dnkc-kolmogorov içindeki seriye gider.

*Köprü.* Düzgün dağılımlı veri alın. O zaman şu sağlanır:
$$ \sqrt{n/2} \, (F_n - F_n') = \tfrac1{\sqrt2} \sqrt n \, (F_n - F) - \tfrac1{\sqrt2} \sqrt n \, (F_n' - F) . $$
@cor:dnkc-slutsky sonucunun 2. maddesi ve @prop:dnkc-mapping gereğince bu, bağımsız $B$ ve $B'$ köprüleriyle $(B - B')/\sqrt2$'ye gider. Bu, yolları sürekli olan ve kovaryansı $B$'ninki olan bir Gauss sürecidir, dolayısıyla bir Brown köprüsüdür. Demek ki $\sqrt{n/2} \, D \Rightarrow \sup \lvert B \rvert$ olur. Dolayısıyla $x$'in bu fonksiyonunun sürekli olduğu her $x$'te seri $P(\sup \lvert B \rvert \ge x)$'tir. Bunlar, sayılabilir bir küme dışında, bütün $x > 0$'lardır. Seri süreklidir, çünkü $x_0 > 0$ için $[x_0, \infty)$ üzerinde düzgün yakınsar. Demek ki ikisi bütün $x > 0$ için aynıdır ve hiçbir $x > 0$'ın olasılığı pozitif değildir.

*Öteki büyüklükler.* Birinci limit dağılımı, @prop:dnkc-mapping ile birlikte @eq:dnkc-donsker-line sonucudur: $F$, $(0, 1)$'deki bütün değerleri alır, dolayısıyla $\sup \lvert B \circ F \rvert = \sup \lvert B \rvert$'dir. İkincisi için şunu yazın:
$$ \sqrt{\tfrac{nm}{n+m}} \, (F_n - F_m') = \sqrt{\tfrac{m}{n+m}} \sqrt n \, (F_n - F) - \sqrt{\tfrac{n}{n+m}} \sqrt m \, (F_m' - F) . $$
Her alt dizinin, boyunca $\frac{n}{n+m} \to \lambda \in [0, 1]$ olan bir alt dizisi vardır. Onun boyunca limit $(\sqrt{1 - \lambda} \, B - \sqrt\lambda \, B') \circ F$'dir ve bunun dağılımı her $\lambda$ için $B \circ F$'ninkidir.
:::

$\sup \lvert B \rvert$'nin dağılımına **Kolmogorov dağılımı** (Kolmogorov distribution) denir. Dağılım fonksiyonu, @eq:perm-kolmogorov içinde ispatsız ifade edildiği gibi, $K(x) = P(\sup \lvert B \rvert \le x)$'tir. Smirnov bunun bir tablosunu yayımladı [@smirnov1948].

::: example ex:dnkc-exact-limit (Kesin kuyruklar ve limit)
$x = \frac kn \sqrt{n/2}$ ile:

| $n$ | uzaklık | kesin olasılık | $x$ | limit $1 - K(x)$ |
| --- | --- | --- | --- | --- |
| $20$ | $9/20$ | $0.0335$ | $1.4230$ | $0.0348$ |
| $50$ | $14/50$ | $0.0392$ | $1.4$ | $0.0397$ |
| $200$ | $28/200$ | $0.0396$ | $1.4$ | $0.0397$ |

$1 - K(x) = 0.1$, $0.05$ ve $0.01$ olan noktalar $1.2238$, $1.3581$ ve $1.6276$'dır. @fig:dnkc-kolmogorov dağılımları gösteriyor.
:::

::: figure fig:dnkc-kolmogorov {fig=p7-dnkc-kolmogorov width=0.85}
İkisinin de büyüklüğü $n$ olan iki örneklem için $\sqrt{n/2} \, D$'nin, @eq:dnkc-two-samples ile hesaplanan dağılım fonksiyonu, $n = 10$ (ince basamaklar) ve $n = 100$ (kalın basamaklar) için; ayrıca $K$ limiti (pürüzsüz eğri).
:::

::: example ex:dnkc-mean (Ortalama)
Terimler azaldığı ve işaret değiştirdiği için serinin kısmi toplamları $0$ ile $2 e^{-2x^2}$ arasındadır. Demek ki terim terim integral alabiliriz:
$$ \begin{aligned} E \sup \lvert B \rvert &= \int_0^\infty P(\sup \lvert B \rvert > x) \, dx \\ &= 2 \sum_{j=1}^\infty (-1)^{j+1} \frac{\sqrt{\pi/2}}{2j} = \sqrt{\frac\pi2} \, \ln 2 = 0.8687 . \end{aligned} $$
:::

Tek bir yanda bir yansıma yeterlidir: $P(\sup B > x) = e^{-2x^2}$ (@exr:dnkc-one-side).

## Bantlar ve sıçramalı dağılımlar

$x_\alpha$, $1 - K(x_\alpha) = \alpha$ olan nokta olsun. O zaman $F_n(t) \pm x_\alpha / \sqrt n$ bandı, sürekli bir $F$'yi bütün $t$'ler için aynı anda, $1 - \alpha$'ya giden bir olasılıkla içerir. $F$'nin sıçramaları varsa $\sup \lvert B \circ F \rvert \le \sup \lvert B \rvert$'dir ve bu olasılığın limiti en az $1 - \alpha$'dır. Ama limit dağılımı başkadır ve @exr:dnkc-jump bir durumu hesaplar.

::: check chk:dnkc-kolmogorov
1. Kelimesi $- + - +$ olan bir yol $A_j$, $B_j$ kümelerinin kaçındadır ve bu kümelerin işaretlerinin toplamı nedir?
2. Neden önce tek bir örneklemi değil de aynı büyüklükte iki örneklemi ele alıyoruz?
3. Büyüklükleri $80$ ve $120$ olan iki örneklemin en büyük uzaklığı $0.2$'dir. $x$'i ve yaklaşık olasılığı bulun.
:::
