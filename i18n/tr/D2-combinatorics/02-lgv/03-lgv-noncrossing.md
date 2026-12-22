---
title: Yalnızca birim permütasyonun kaldığı durum
source: content/D2-combinatorics/02-lgv/03-lgv-noncrossing.md
source_hash: "a163264d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her kesişmeyen aile birim permütasyona ait olduğunda lemma bir sayma formülüne dönüşür. Düzlemde bu, kaynaklar ve hedefler doğru sırada durduğunda olur, çünkü birbirini kesmek zorunda olan iki yol kesişmek zorundadır. Bu kısım bunu kafes yolları için ispatlar ve iki yola uygular. İki yol için determinant, binom katsayıları hakkında kesin bir eşitsizlik verir.

## Uyumlu kaynaklar ve hedefler

::: theorem thm:lgv-noncrossing-count (Determinantla sayma) {lean="none: rests on thm:lgv-lemma"}
@thm:lgv-lemma içindeki ortamda her kesişmeyen yol ailesinde $\sigma = \mathrm{id}$ olduğunu varsayın. O zaman şu eşitlik vardır:
$$ \det M = \sum_{\mathbf{P}} w(P_1) w(P_2) \cdots w(P_k) , $$
toplam, $a_i$'den $b_i$'ye giden ve kesişmeyen $P_i$ yollarının listeleri üzerinden alınır. Bütün ağırlıklar 1 ise $\det M$, bu tür listelerin sayısıdır.
:::

::: proof
@eq:lgv-lemma eşitliğinde her terimde $\operatorname{sgn} \mathrm{id} = 1$ olur.
:::

Bu koşul, uçları @fig:lgv-opening içindeki sırada duran kafes yolları için sağlanır. Noktaları sol üstten sağ alta doğru sıralarız. $\mathbb{Z}^2$ içindeki $p_1, \dots, p_k$ noktaları, her $p_{i+1}$ noktası $p_i$ noktasının zayıf anlamda sağında ve zayıf anlamda altında ise [güneydoğu sırası]{.idx}ndadır: $x(p_i) \le x(p_{i+1})$ ve $y(p_i) \ge y(p_{i+1})$.

::: lemma lem:lgv-crossing (Birbirini kesen yollar kesişir) {lean="none: needs planar lattice-path geometry"}
$A_1, \dots, A_k$ ve $B_1, \dots, B_k$, güneydoğu sırasında iki nokta listesi olsun. $i < j$ ve $l < m$ ise $A_i$ noktasından $B_m$ noktasına giden her kafes yolu, $A_j$ noktasından $B_l$ noktasına giden her kafes yoluyla kesişir. Dolayısıyla kaynakları ve hedefleri bunlar olan kafeste her kesişmeyen ailede $\sigma = \mathrm{id}$ olur.
:::

::: proof
$P$ yolu $A_i$ noktasından $B_m$ noktasına, $Q$ yolu $A_j$ noktasından $B_l$ noktasına gitsin. Her adım $s = x + y$ değerini 1 artırır, bu yüzden bir yolun, uçları arasındaki her $x + y = s$ doğrusu üzerinde tek bir noktası vardır. İki yolun da aralığında bulunan her $s$ için $d(s)$, $x - y$'nin $P$ yolunun bu doğrudaki noktasında aldığı değerden $Q$ yolunun noktasında aldığı değerin çıkarılmasıyla elde edilen sayı olsun. İki nokta da $x + y = s$ doğrusu üzerindedir, bu yüzden ikisinde de $x - y$, $s$ ile aynı paritededir ve $d(s)$ çifttir. Bir adım $x - y$ değerini $\pm 1$ değiştirir, bu yüzden $s$ değerinden $s + 1$ değerine geçerken $d$ değeri $-2$, $0$ ya da $2$ kadar değişir. Ayrıca $d(s) = 0$, iki yolun $x + y = s$ doğrusu üzerindeki noktayı paylaştığı anlamına gelir.

$s$ değerlerinin ortak aralığı boş değildir. $Q$ yolunun varlığından ve hedeflerin sırasından $x(B_m) \ge x(B_l) \ge x(A_j)$ bulunur. $P$ yolundan ve kaynakların sırasından $y(B_m) \ge y(A_i) \ge y(A_j)$ bulunur. Böylece $P$, $Q$ yolunun başladığı $x + y = s$ doğrusunda ya da daha sonraki bir doğruda biter. Aynı biçimde $Q$ da $P$ yolunun başladığı doğruda ya da daha sonra biter.

İlk ortak $s$ değerinde yollardan biri başlangıcındadır. Bunun $P$ olduğunu ve $A_i$ noktasında bulunduğunu varsayın. $Q$ yolunun orada bulunan $q$ noktası $A_j$ noktasının zayıf anlamda üstünde ve sağındadır, dolayısıyla $x(q) \ge x(A_j) \ge x(A_i)$ olur. Aynı $x + y = s$ doğrusu üzerindeki ve $x(q) \ge x(A_i)$ olan iki noktada, $x - y$ değeri $q$ noktasında daha büyük ya da eşittir, yani $d \le 0$ olur. İlk ortak $s$ değeri bunun yerine $Q$ yolunun başlangıcıysa, $y$ ile yapılan aynı akıl yürütme $d \le 0$ verir. Aynı biçimde, kaynaklar yerine hedefler alınırsa son ortak $s$ değerinde $d \ge 0$ olur. Böylece $d$, büyüklüğü en çok 2 olan adımlarla çift değerler üzerinden $d \le 0$ durumundan $d \ge 0$ durumuna gider ve bu arada 0 değerini alır.

İkinci iddia için $\sigma \ne \mathrm{id}$ olsun. O zaman $\sigma(i) > \sigma(j)$ olan $i < j$ vardır. $m = \sigma(i)$ ve $l = \sigma(j)$ alın: $P_i$ ve $P_j$ yolları kesişir.
:::

@fig:lgv-opening içindeki resimde kaynaklar ve hedefler güneydoğu sırasındadır. Bu yüzden @thm:lgv-noncrossing-count gereğince bu tür ailelerin sayısı, @eq:lgv-lattice-count içindeki binom katsayılarından oluşan $3 \times 3$ matrisin determinantıdır. Bu ailelerin neyi saydığını Kısım 4 gösterir.

## İki yol

$k = 2$ için teorem, $2 \times 2$ bir determinant hakkında bir önermedir.

::: proposition prop:lgv-two-paths (İki yol) {lean="none: rests on thm:lgv-lemma"}
$A_1, A_2$ ve $B_1, B_2$ güneydoğu sırasında olsun. Biri $A_1$'den $B_1$'e, öteki $A_2$'den $B_2$'ye giden ve kesişmeyen kafes yolu çiftlerinin sayısı şudur:
$$ m(A_1, B_1)\, m(A_2, B_2) - m(A_1, B_2)\, m(A_2, B_1) . $$
:::

::: proof
Bu, $k = 2$ için @thm:lgv-noncrossing-count ile @lem:lgv-crossing birlikte alındığında elde edilir. Elle kontrol için kesişen çiftleri sayın. İlk kesişme noktasındaki kuyruk değişimi, kesişen $A_1 \to B_1$, $A_2 \to B_2$ çiftlerinden bütün $A_1 \to B_2$, $A_2 \to B_1$ çiftlerine bir eşlemedir, çünkü @lem:lgv-crossing gereğince ikinci türdeki çiftler her zaman kesişir. Böylece kesişen çiftlerin sayısı $m(A_1, B_2)\, m(A_2, B_1)$ olur ve geri kalanı formüldür.
:::

Pozitif sayılardan oluşan $c_0, c_1, \dots, c_n$ dizisi, $0 < k < n$ için $c_k^2 \ge c_{k-1} c_{k+1}$ ise [log-içbükey]{.idx}dir. O zaman $c_k / c_{k-1}$ oranları azalır, yani dizi önce artar sonra azalır. Bu, D1'deki @prop:bin-unimodal önermesinin başka bir ispatını verir.

::: proposition prop:lgv-log-concave-binomial (Binom katsayılarının satırları log-içbükeydir)
$n \ge 1$ ve $0 \le k \le n$ için
$$ \binom{n}{k}^2 - \binom{n}{k-1} \binom{n}{k+1} $$
ifadesi, biri $(0, 1)$'den $(k, n - k + 1)$'e, öteki $(1, 0)$'dan $(k + 1, n - k)$'ye giden ve kesişmeyen kafes yolu çiftlerinin sayısıdır. Özellikle pozitiftir.
:::

::: proof
$A_1 = (0, 1)$, $A_2 = (1, 0)$, $B_1 = (k, n - k + 1)$ ve $B_2 = (k + 1, n - k)$ alın. İki liste de güneydoğu sırasındadır. Bir $A$ noktasından bir $B$ noktasına giden her yol $n$ adımlıdır ve @eq:lgv-lattice-count gereğince şunlar vardır:
$$ m(A_1, B_1) = m(A_2, B_2) = \binom{n}{k} , \quad m(A_1, B_2) = \binom{n}{k+1} , \quad m(A_2, B_1) = \binom{n}{k-1} . $$
Böylece @prop:lgv-two-paths sayıyı verir. Kesişmeyen bir çift, $A_1$'den çıkan $N^{n-k} E^k$ yolu ile $A_2$'den çıkan $E^k N^{n-k}$ yoludur. Birinci yolda $x \le k$ ve $y \ge 1$ olur. İkinci yol önce $y = 0$ boyunca, sonra $x = k + 1$ boyunca gider. Bu yüzden ortak noktaları yoktur ve sayı en az 1'dir.
:::

::: lean prop:lgv-log-concave-binomial
:::

@fig:lgv-two-paths içindeki resim iki tür çifti gösteriyor. İspat eşitsizlikten fazlasını verir: farkı sayar. Cebirle yapılan bir ispat $\binom{n}{k-1}\binom{n}{k+1} / \binom{n}{k}^2 = \frac{k (n - k)}{(k + 1)(n - k + 1)} < 1$ eşitsizliğini tek satırda yazar ama farkın neyi saydığını söylemez. Yollar sayarak bir ispat verir ve aynı yöntem, başka birçok dizinin log-içbükey olduğunu gösterir (@exr:lgv-log-concave).

::: figure fig:lgv-two-paths {fig=d2-lgv-two-paths width=1.0}
$n = 6$, $k = 3$ durumu. Solda: @prop:lgv-log-concave-binomial ispatındaki kesişmeyen çift. Sağda: $A_1$'den $B_2$'ye ve $A_2$'den $B_1$'e giden, kesişmek zorunda olan bir çift; daire kesişme noktasını gösterir. Birinci türden $20^2 - 15 \cdot 15 = 175$ çift vardır.
:::

::: check chk:lgv-noncrossing
1. $n = 2$ ve $k = 1$ için kesişmeyen yol çiftlerini elle sayın ve sonucu $\binom{2}{1}^2 - \binom{2}{0}\binom{2}{2}$ ile karşılaştırın.
2. $A_1 = (0, 0)$, $A_2 = (2, 0)$, $B_1 = (1, 2)$, $B_2 = (3, 1)$ alın. İki liste de güneydoğu sırasında mı? Kesişmeyen çiftlerin sayısını bulun.
:::
