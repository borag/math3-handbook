---
title: Alıştırmalar
source: content/D7-extremal-combinatorics/11-graph-limits/exercises.md
source_hash: "f9998a7d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:glim-two-blocks {level=1}
$W$, uzunluğu $\frac{1}{2}$ olan iki bloklu ve değerleri $w_{11} = 1$, $w_{12} = w_{21} = \frac{1}{2}$ ve $w_{22} = 0$ olan basamak fonksiyonu olsun. $t(K_2, W)$ ve $t(K_3, W)$ değerlerini bulun.
:::

::: exercise exr:glim-constant {level=1}
$0 \le p \le 1$ olsun. $W = p$ sabiti ve her $H$ çizgesi için $t(H, W)$ değerini bulun. Hangi $H$ için bu değer bütün $p$'ler için aynı sayıdır?
:::

::: exercise exr:glim-path-c5 {level=1}
$P$ iki ayrıtlı yol olsun. $P$'den $C_5$ döngüsüne giden kaç dönüşüm ayrıtları ayrıtlara götürür? Bunların kaçı birebirdir? $t(P, C_5)$ değerini bulun.
:::

::: exercise exr:glim-complete-bipartite {level=1}
Bir tarafın bütün köşeleri öbür tarafın köşelerinden önce geldiğinde $K_{n,n}$ çizgesinin grafonunu çizin. İki köşeli hangi çizgenin grafonu aynıdır? $K_2$, $C_4$ ve $K_3$ yoğunluklarını bulun.
:::

::: exercise exr:glim-cut-l1 {level=2}
1. Her sınırlı simetrik $U$ fonksiyonu için $\lVert U \rVert_\square \le \lVert U \rVert_1$ olduğunu ve $U \ge 0$ için eşitlik bulunduğunu gösterin.
2. $n = 2^k$ olsun. $u$ matrisinin satırlarının ve sütunlarının adları $k$ uzunluğundaki 0-1 vektörleridir ve $i \cdot j = i_1 j_1 + \dots + i_k j_k$ olmak üzere $u_{ij} = (-1)^{i \cdot j}$ olur. $U$, aynı uzunlukta $n$ bloklu ve bu değerleri alan basamak fonksiyonu olsun. $\lVert U \rVert_1 = 1$ ve $\lVert U \rVert_\square \le \frac{1}{\sqrt{n}}$ olduğunu gösterin.
:::

::: exercise exr:glim-cut-functions {level=2}
1. $f$ ve $g$, $[0, 1]$ üzerinde değerleri $[-1, 1]$ içinde olan Borel fonksiyonları olsun. Her sınırlı simetrik $U$ fonksiyonu için $\big\lvert \int f(x) \, U(x, y) \, g(y) \, dx \, dy \big\rvert \le 4 \lVert U \rVert_\square$ olduğunu gösterin.
2. Eşitliği sağlayan $U \ne 0$, $f$ ve $g$ bulun.
:::

::: exercise exr:glim-distance-zero {level=2}
1. $[0, \frac{1}{2}]^2$ ve $[\frac{1}{2}, 1]^2$ üzerinde $U = 1$, başka yerlerde $U = 0$ olsun. $x$ ve $y$'nin ikinci ikili basamakları eşitse $W(x, y) = 1$, değilse $W(x, y) = 0$ olsun. $\delta_\square(U, W) = 0$ olduğunu gösterin ve $\lVert U - W \rVert_1$ değerini bulun.
2. $U(x, y) = xy$ ve $W(x, y) = \{2x\}\{2y\}$ olsun; burada $\{z\}$, $z$'nin kesirli kısmıdır. $\delta_\square(U, W) = 0$ olduğunu, ama her $\varphi$ yeniden düzenlemesi için $\lVert U - W^\varphi \rVert_\square > 0$ olduğunu gösterin. ($[0, 1]$ aralığını $2n$ eşit aralığa bölün ve bunların yerlerini değiştirin.)
:::

::: exercise exr:glim-stars {level=2}
$K_{1,r}$, $r \ge 1$ ayrıtlı yıldız olsun.

1. $t(K_{1,r}, W) = \int_0^1 d_W(x)^r \, dx$ olduğunu gösterin.
2. $r \ge 2$ için, $t(K_{1,r}, W) = t(K_2, W)^r$ eşitliğinin ancak ve ancak $d_W$ hemen her yerde sabit ise sağlandığını gösterin.
3. $x + y \ge 1$ için $W(x, y) = 1$ ve diğer durumlarda 0 olan grafon için $t(K_{1,r}, W)$ değerini bulun.
:::

::: exercise exr:glim-c4-equality {level=2}
$W$, $p = t(K_2, W)$ olmak üzere $t(C_4, W) = p^4$ eşitliğini sağlayan bir grafon olsun. Hemen her yerde $W = p$ olduğunu gösterin. (@eq:glim-four-cycle içindeki her iki adımda eşitliği kullanın ve $U = W - p$ için $t(C_4, U)$ değerini hesaplayın. Sonra $t(C_4, U) = 0$ olmasının $U = 0$ olmasını gerektirdiğini gösterin.)
:::

::: exercise exr:glim-triangle-fails {level=2}
$W$, uzunluğu $\frac{1}{2}$ olan iki bloklu, iki köşegen blokta $a$ ve öbür ikisinde $b$ değerini alan basamak fonksiyonu olsun ve $p = \frac{a+b}{2}$ olsun. $t(K_3, W) = p^3 + \left( \frac{a - b}{2} \right)^3$ olduğunu gösterin. $0 < p < 1$ olan hangi $p$ için, ayrıt yoğunluğu $p$ olan ve $p$ sabitinden daha az üçgen içeren böyle bir grafon vardır?
:::

::: exercise exr:glim-bipartite {level=2}
Sidorenko özelliğini taşıyan bir çizgenin iki parçalı olduğunu gösterin. Ayrıca $e(H) \ge 1$ olan her $H$ çizgesi için, $W(x, y) = \mathbf{1}_S(x) \mathbf{1}_S(y)$ biçimindeki her $W$ grafonunun @eq:glim-sidorenko eşitsizliğini sağladığını gösterin.
:::

::: exercise exr:glim-c6 {level=2}
$G$, $n$ köşeli bir çizge olsun ve $\lambda_1 \ge \dots \ge \lambda_n$ onun komşuluk matrisinin özdeğerleri olsun (@thm:spectral-real).

1. $t(C_6, G) = \frac{1}{n^6} \sum_i \lambda_i^6$ ve $t(C_4, G) = \frac{1}{n^4} \sum_i \lambda_i^4$ olduğunu gösterin.
2. $\lambda_1 \ge n \, t(K_2, G)$ olduğunu gösterin ve $C_6$'nın Sidorenko özelliğini taşıdığı sonucuna varın.
3. Her $W$ grafonu için $t(C_6, W)^2 \le t(C_4, W)^3$ olduğunu gösterin.
:::

::: exercise exr:glim-weak {level=3}
@lem:glim-weak ifadesini şu adımlarla ispatlayın. $[0, 1]$ aralığının Borel kümelerine ayrıldığı sonlu bir $\mathcal{P}$ bölüntüsü için $q(\mathcal{P}) = \int W_{\mathcal{P}}^2$ olsun.

1. $\mathcal{P}'$, $\mathcal{P}$'nin bir inceltmesi olsun. $q(\mathcal{P}') = q(\mathcal{P}) + \int (W_{\mathcal{P}'} - W_{\mathcal{P}})^2$ olduğunu gösterin.
2. Bazı $S$ ve $T$ kümeleri için $\lvert \int_{S \times T} (W - W_{\mathcal{P}}) \rvert > \varepsilon$ olduğunu varsayın. $\mathcal{P}$'nin her parçasını $S$ ile ve $T$ ile bölün. $q$'nun $\varepsilon^2$'den fazla arttığını gösterin.
3. İspatı bitirin. @thm:glim-compactness bu lemmayı kullandığı hâlde neden bir kısır döngü yoktur?
:::

::: exercise exr:glim-not-l1-compact {level=3}
Öyle $W_1, W_2, \dots$ grafonları bulun ki hiçbir $(W_{n_j})$ alt dizisi için $\lVert W_{n_j}^{\varphi_j} - U \rVert_1 \to 0$ olacak şekilde bir $U$ grafonu ve $\varphi_j$ yeniden düzenlemeleri bulunmasın. (@exr:glim-cut-l1 sonucunu ve yalnızca 0 ve 1 değerlerini alan grafonları kullanın.)
:::

::: exercise exr:glim-disjoint-copies {level=3}
1. $kH$, $H$'nin $k \ge 1$ kopyasının ayrık birleşimi olsun. $kH$'nin Sidorenko özelliğini ancak ve ancak $H$ bu özelliği taşıyorsa taşıdığını gösterin.
2. $H$, $e(H) \ge 1$ olan bir çizge olsun ve öyle bir $c > 0$ bulunduğunu varsayın ki en az bir köşesi olan bütün $G$ çizgeleri için $t(H, G) \ge c \, t(K_2, G)^{e(H)}$ olsun. $H$'nin Sidorenko özelliğini taşıdığını gösterin. ($G$ ve $G'$ çizgeleri için $G \times G'$ çizgesinin köşe kümesi $V(G) \times V(G')$ olsun ve $uv$ ile $u'v'$ birer ayrıt ise $(u, u')$ köşesi $(v, v')$ köşesine komşu olsun. $t(H, G \times G')$ değerini bulun.)
:::

::: exercise exr:glim-growing {level=3}
$s > 0$ olsun. $1, 2, 3, \dots$ köşeleri birbiri ardına gelir ve $j$ köşesi, kendinden eski her $i < j$ köşesine $\left( \frac{i}{j} \right)^s$ olasılıkla bağlanır; bütün seçimler bağımsızdır. $G_n$ ilk $n$ köşe üzerindeki çizge olsun ve $x, y > 0$ için $W(x, y) = \left( \frac{\min(x, y)}{\max(x, y)} \right)^s$, başka yerlerde 0 olsun.

1. Hemen hemen kesin olarak $\lVert W_{G_n} - W \rVert_\square \to 0$ olduğunu gösterin. (@thm:glim-sampling ispatının (a) kısmındaki gibi, $W_{G_n}$'yi olasılıkların basamak fonksiyonuyla karşılaştırın.)
2. $t(K_2, G_n)$'nin limitini bulun. Hangi $s$ için bu limit $\frac{1}{2}$ olur? $s \to 0$ ve $s \to \infty$ için ne olur?
:::

::: exercise exr:glim-cube {level=4 source=hatami2010}
$Q_3$ 3-küpünün köşeleri $000, 001, \dots, 111$'dir ve bunlardan ikisi, bir basamakta farklıysa komşudur. Hatami bütün hiperküplerin Sidorenko özelliğini taşıdığını ispatladı [@hatami2010]. Bunu $Q_3$ için ispatlayın. $W$, $p = t(K_2, W) > 0$ olan bir grafon olsun. $R$, köşeleri $a, b, c, a', b', c'$ ve 7 ayrıtı $ab, bc, a'b', b'c', aa', bb', cc'$ olan çizge olsun: ortak bir ayrıtı olan iki kare.

1. İlk iki basamağın yerlerini değiştiren dönüşüm $Q_3$'ün bir simetrisidir. Bu dönüşüm $000, 001, 110, 111$ köşelerinin dördünü de sabit bırakır. Bu köşelerin noktalarını sabit tutun ve $k$ iki değişken üzerinden bir integral olmak üzere $t(Q_3, W) = \int_{[0,1]^4} W(x_1, x_2) W(x_3, x_4) \, k(x_1, x_2, x_3, x_4)^2 \, dx$ olduğunu gösterin.
2. Cauchy ve Schwarz eşitsizliğiyle $t(Q_3, W) \ge \dfrac{t(R, W)^2}{p^2}$ sonucuna varın.
3. Aynı yolla $t(R, W) \ge \dfrac{t(C_4, W)^2}{p}$ olduğunu gösterin ve ispatı bitirin.
4. @thm:glim-cfs neden $Q_3$'e uygulanamaz?
:::

::: exercise exr:glim-ten-graphs {level=2 compute=true}
`examples/D7/limits` içindeki `Sample`, `Product` ve `Density` öğelerini kullanın. $W(x, y) = xy$ grafonundan 100 noktalı $G$ örneklemleri alın ve 1, 2 ve 3 ayrıtlı yollar, $K_{1,3}$, $K_3$, $C_4$, $C_5$, $C_6$, $K_4$ ve $K_{2,3}$ için $t(H, G)$ değerini hesaplayın. @eq:glim-product-density ile karşılaştırın. Birçok örneklem üzerinden alınan ortalama limite eşit midir?
:::

::: exercise exr:glim-lean-walks {level=2 lean=true}
Sonlu bir çizgede *bir ayrıtlı yürüyüş*, komşu köşelerden oluşan bir sıralı ikilidir; *iki ayrıtlı yürüyüş* ise $uv$ ve $vw$ birer ayrıt olmak üzere bir $(u, v, w)$ üçlüsüdür. $n$ köşeli bir çizge için, bir ayrıtlı yürüyüşlerin sayısının karesinin, iki ayrıtlı yürüyüşlerin sayısının en çok $n$ katı olduğunu Mathlib ile Lean'de ispatlayın. Bu, @exr:glim-stars sonucundan nasıl çıkar?
:::

## Konuşalım

- Yalnızca siyah ve beyaz noktalardan oluşan bir fotoğrafın nasıl gri görünebildiğini ve bunun rastgele çizgelerin limitiyle ne ilgisi olduğunu bir arkadaşınıza açıklayın.
- Kesim uzaklığı noktaların adlarını göz ardı eder. $\delta_\square(U, W)$ yerine $\lVert U - W \rVert_\square$ konsaydı bu bölümdeki teoremler nerede yanlış olurdu?
- *Öğretin.* Her öğrenciye 0 ile 1 arasında rastgele bir sayı verin. Sayıları $x$ ve $y$ olan her ikili, üçüncü bir rastgele sayı $xy$'den küçükse el sıkışsın. El sıkışmaları ve üçgenleri sayın; bunları bütün öğrenci ikililerinin sayısının $\frac{1}{4}$'i ve bütün öğrenci üçlülerinin sayısının $\frac{1}{27}$'si ile karşılaştırın.
- Proje: Gerçek bir ağ alın. Köşelerini derecelerine göre sıralayın ve matrisinin ortalamalarını 10 satırlı bir ızgara üzerinde çizin. Resme yakın bir grafon yazın, ondan örneklemler alın ve küçük çizgelerin yoğunluklarını karşılaştırın.
