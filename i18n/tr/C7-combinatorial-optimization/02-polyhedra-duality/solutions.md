---
title: Çözümler
source: content/C7-combinatorial-optimization/02-polyhedra-duality/solutions.md
source_hash: "d66896a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pldy-opening
1. Örneğin $w = (2, 2, 1)$. $\{1\}$ ve $\{2\}$ kümelerinin ikisi de en büyük ağırlık olan 2'yi verir.
2. $x_2 \ge 0$, $x_3 \ge 0$, $x_1 + x_2 \le 1$ ve $x_1 + x_3 \le 1$ kısıtları eşitlikle sağlanır. İlk üçü bağımsızdır, dolayısıyla $(1, 0, 0)$ bir köşedir.
3. Değer 2'dir. Her köşe altı çiftin üçündedir. Demek ki altı kısıtın toplamı $3(x_1 + x_2 + x_3 + x_4) \le 6$'dır. Bütün koordinatları $1/2$ olan noktanın değeri 2'dir.
:::

::: answer chk:pldy-polytope
1. Vektörler $(1, 1, 0)$, $(1, 0, 1)$ ve $(0, 1, 1)$'dir. Sistem $x_1 + x_2 + x_3 = 2$ ve $x_1, x_2, x_3 \le 1$'dir. Kontrol etmek için $z_i = 1 - x_i$ alın. O zaman $z \ge 0$ ve $z_1 + z_2 + z_3 = 1$'dir, dolayısıyla $z$ birim vektörlerin, $x$ de verilen üç vektörün bir dışbükey bileşimidir.
2. $c_{12} + c_{34} = c_{13} + c_{24} = c_{14} + c_{23}$ olan maliyetler. Örneğin $12, 13, 14, 23, 24, 34$ yollarının $1, 2, 3, 4, 5, 6$ maliyetleri her eşleme için 7 maliyetini verir.
3. @prop:pldy-linear-over-hull önermesinin 1. maddesi gereğince $cx$'in $P_{\mathcal{F}}$ üzerindeki en küçük değeri $c(F)$ sayılarının en küçüğüdür ve bu en az 5'tir.
:::

::: answer chk:pldy-duality
1. Dual, $y_1 + y_2 \ge 1$ ve $2y_1 \le -1$ kısıtlarıyla, $y_1 \le 0$ ve $y_2$ serbest olmak üzere, $3y_1 + 4y_2$'yi minimize etmektir. Primalin olurlu noktası vardır, örneğin $x = (4, 0)$. Optimumu, $9/2$ değeriyle $x = (4, -1/2)$'dir ve $y = (-1/2, 3/2)$'nin değeri aynıdır.
2. $y = (2, -1)$ alın. O zaman $yA = (2 - 2, \ 6 - 5) = (0, 1) \ge 0$ ve $yb = 4 - 5 = -1 < 0$'dır. Demek ki hiçbir $x \ge 0$ çözümü yoktur. Denklemlerin tek çözümü $(5, -1)$'dir.
3. $x$'in üç koordinatı da pozitiftir. Demek ki üç dual kısıt da denklemdir: $y_{12} + y_{13} = y_{12} + y_{23} = y_{13} + y_{23} = 1$. Tek çözümleri $(1/2, 1/2, 1/2)$'dir.
:::

::: answer chk:pldy-faces
1. $x_1 \le 1$ eşitsizliği. Bir $c$ satırının şerit üzerinde ancak ve ancak $c_2 = 0$ ise sonlu bir maksimumu vardır, çünkü $x_2$ her değeri alabilir.
2. 8 köşe, 12 ayrıt, iki boyutlu 6 yüz, küp ve $\emptyset$, birlikte 28 yüz vardır. Bir satır kümesi ancak ve ancak aynı $j$ için $-x_j \le 0$ ve $x_j \le 1$'i birlikte içeriyorsa boş yüzü verir.
3. Küme bir afin alt uzaydır. Üzerinde üstten sınırlı olan doğrusal bir fonksiyon onun üzerinde sabittir. Demek ki yüzler yalnızca kümenin kendisi ve $\emptyset$'dir.
:::

::: answer chk:pldy-facets
1. $P$'nin köşeleri $(0, 0)$, $(1, 0)$, $(1, 1)$ ve $(0, 2)$'dir. Fasetler $x_1 \ge 0$, $x_2 \ge 0$, $x_1 \le 1$ ve $x_1 + x_2 \le 2$'den gelir. $x_1 + 2x_2 \le 4$ satırı gereksizdir: $x_1 + x_2 \le 2$'nin iki katı ile $-x_1 \le 0$'ın toplamıdır. Yalnızca $(0, 2)$ köşesinde sıkıdır.
2. $0 < k < n$ için boyut $n - 1$'dir. Bütün noktalar $x_1 + \dots + x_n = k$'yi sağlar. Bir değiştirme kadar farklı olan iki olurlu kümenin geliş vektörlerinin $e_i - e_j$ farkları, boyutu $n - 1$ olan bir uzay gerer. $k = 0$ için bir nokta vardır ve boyut 0'dır.
3. $0$ ve $u \ne v$ için $e_u$ olmak üzere $n$ nokta $P$'dedir, afin bağımsızdır ve $x_v = 0$'ı sağlar.
:::

::: answer chk:pldy-integral
1. Çokyüzlü bir doğrudur, yani kendi minimal yüzüdür. @lem:pldy-integer-farkas gereğince $4x_1 + 6x_2 = b$ denkleminin ancak ve ancak $b$ bir çift tam sayıysa tam sayılı bir çözümü vardır. 0 sayısı da çifttir.
2. $c = (0, 1)$ alın. Maksimum $1/2$'dir.
3. Hayır. Minimal yüz, tam sayı noktası olmayan $x_1 + x_2 = 3/2$ doğrusudur. Yarı düzlemin bir tam sayı noktasında $x_1 + x_2 \le 1$'dir, dolayısıyla tam sayı zarfı $x_1 + x_2 \le 1$ yarı düzlemidir.
:::

::: answer chk:pldy-tdi
1. Birinci sistem TDI değildir: $c = 1$ için tek dual çözüm $y = 1/2$'dir. İkincisi TDI'dır; her $c \ge 0$ tam sayısı için $y = c$'dir. İki sistemin çözümleri aynıdır.
2. Sayılar $z = (5, 4, 4)$, dolayısıyla $y = (1, 0, 4)$'tür. Değer $1 \cdot 2 + 0 \cdot 3 + 4 \cdot 7 = 30$'dur. $x = (2, 0, 5)$ noktası olurludur ve değeri $10 + 0 + 20 = 30$'dur.
3. Soru 1'in gösterdiği gibi, 2 ile çarptıktan sonra genel olarak hayır. Geçerli bir eşitsizlik ekledikten sonra yeni sistem TDI kalır: yeni satır için 0 çarpanıyla, eski bir tam sayılı dual çözüm hâlâ optimaldir.
:::

::: answer chk:pldy-separation
1. Küp için her koordinata bakın. $y_j > 1$ ise satır olarak $e_j$'yi, $y_j < 0$ ise $-e_j$'yi döndürün. İkisi de olmuyorsa $y$ küptedir. Yuvar için $|y|$'yi hesaplayın. $|y| > 1$ ise $c = y^{\mathsf{T}}$ satırını döndürün: $|x| \le 1$ için $cx \le |y| < |y|^2 = cy$'dir.
2. Burada $n = 2$, $M = I$ ve $cMc^{\mathsf{T}} = 1$'dir. Demek ki $z' = (0, -1/3)$'tür ve $M'$, elemanları $4/3$ ile $\frac{4}{3}(1 - \frac{2}{3}) = \frac{4}{9}$ olan köşegen matristir.
3. O zaman $z \in K$'dir ve yöntem $z$ ile durur. Maksimize etmek için $z$'yi ve değerini not edin ve sıradaki adımı, $cx \ge cz$ olan yarıyı tutan $-c$ satırıyla yapın.
:::

::: answer chk:pldy-computing
1. $s_3$'ün denkleminden $s_2 = \frac{4}{3} - \frac{1}{3} s_1 + \frac{5}{3} s_3$ elde ederiz. Yerine koyun: $x_1 = \frac{5}{3} + \frac{1}{3} s_1 - \frac{2}{3} s_3$ ve $x_2 = \frac{7}{3} - \frac{1}{3} s_1 - \frac{1}{3} s_3$. Amaç fonksiyonu $\frac{31}{3} - \frac{1}{3} s_1 - \frac{7}{3} s_3$'tür.
2. Dual simpleks yöntemi, katsayıları en çok 0 olan bir temel gerektirir ve sınırsız bir programın böyle bir temeli yoktur. Simpleks yöntemi, yordam için bir $x$ noktası değil, amaç fonksiyonunun büyüdüğü bir yön döndürürdü.
3. 2 ve 1 çarpanlarıyla $x_1 + x_2 \le 4$ ve $x_2 \le 2$ satırları. Toplamları $2x_1 + 3x_2 \le 8 + 2 = 10$'dur.
:::

## Alıştırmalar

::: solution exr:pldy-path
Bağımsız kümeler $\emptyset$, $\{1\}$, $\{2\}$, $\{3\}$ ve $\{1, 3\}$'tür. Sistem $x \ge 0$, $x_1 + x_2 \le 1$, $x_2 + x_3 \le 1$'dir. Beş geliş vektörünün hepsi onu sağlar.

Şimdi $x$ bir çözüm olsun. O zaman $0 \le x_2 \le 1$'dir ve $x_1$ ile $x_3$, 0 ile $1 - x_2$ arasındadır. $x_2 = 1$ ise $x = (0, 1, 0)$'dır. Aksi hâlde $[0, 1]^2$ karesinin bir $(u, v)$ noktasıyla $(x_1, x_3) = (1 - x_2)(u, v)$'dir, dolayısıyla
$$ x = x_2\, (0, 1, 0) + (1 - x_2)\, (u, 0, v) . $$
$(u, 0, v)$ noktası $(0, 0, 0)$, $(1, 0, 0)$, $(0, 0, 1)$ ve $(1, 0, 1)$'in bir dışbükey bileşimidir. Demek ki sistem doğrudur. Politop, tabanı kare olan, beş köşeli ve beş fasetli bir piramittir.
:::

::: solution exr:pldy-route-dual
*Zayıf dualite.* $A = v_0, v_1, \dots, v_k = G$ bir rota olsun. O zaman $\pi_G - \pi_A = \sum_{i=1}^{k} (\pi_{v_i} - \pi_{v_{i-1}}) \le \sum_{i=1}^{k} \ell_{v_{i-1} v_i}$'dir ve bu, rotanın uzunluğudur.

*Optimal çözümler.* $\pi_v$ olarak A'dan uzaklığı alın: $\pi_A = 0$, $\pi_B = \pi_H = 5$, $\pi_C = 6$, $\pi_E = 9$, $\pi_D = \pi_F = 11$, $\pi_G = 15$. AB, AC, AH, BC, BE, BH, CD, CF, DE, DG, EH, FG yolları boyunca farklar $5, 6, 5, 1, 4, 0, 5, 5, 2, 4, 4, 4$'tür. Her biri en çok kendi yolunun uzunluğudur. Demek ki hiçbir rota 15'ten kısa değildir. A, C, D, G rotasının uzunluğu $6 + 5 + 4 = 15$'tir.
:::

::: solution exr:pldy-prism
Köşeler $(u, h)$'dir; burada $u$, $(0, 0), (1, 0), (0, 1)$'den biri, $h$ ise 0 ya da 1'dir. Demek ki 6 köşe vardır. 9 ayrıt vardır: $x_3 = 0$ olan üçgende 3, $x_3 = 1$ olan üçgende 3 ve 3 düşey ayrıt. Her satır için bir tane olmak üzere 5 faset vardır: 2 üçgen ve 3 dikdörtgen. Prizmanın kendisi ve $\emptyset$ ile birlikte bu, $6 + 9 + 5 + 1 + 1 = 22$ yüz eder.

@thm:pldy-faces gereğince başka yüz yoktur: $x_3$'ün satırları “hiçbiri”, “$x_3 = 0$” ve “$x_3 = 1$” seçeneklerini verir, üçgenin üç satırı da onun boş olmayan 7 yüzünü verir. Bu, boş olmayan $3 \cdot 7 = 21$ yüz verir.
:::

::: solution exr:pldy-triangle-facet
$P$'nin köşeleri $0, e_1, e_2, e_3$'tür. Bir yüz, içindeki köşelerin örtüsüdür.

- $x_1 + x_2 + x_3 \le 1$; $e_1, e_2, e_3$'te sıkıdır. Yüz, 2 boyutlu bir üçgendir, yani bir fasettir.
- $x_1 + x_2 \le 1$; $e_1, e_2$'de sıkıdır. Yüz, 1 boyutlu bir ayrıttır.
- $x_1 \le 1$ yalnızca $e_1$'de sıkıdır. Boyut 0'dır.
- $-x_3 \le 0$; $0, e_1, e_2$'de sıkıdır. Boyut 2'dir, dolayısıyla bu bir fasettir.
- $x_1 + 2x_2 \le 3$ hiçbir yerde sıkı değildir, çünkü en büyük değer 2'dir. Yüz boştur ve boyutu $-1$'dir.
:::

::: solution exr:pldy-intersection
$cx \le \delta$ ve $dx \le \varepsilon$ geçerli eşitsizlikleriyle $F = \{x \in P : cx = \delta\}$ ve $G = \{x \in P : dx = \varepsilon\}$ olsun. $(c + d)x \le \delta + \varepsilon$ toplamı $P$ için geçerlidir. $x \in P$ için toplamda eşitlik ancak ve ancak iki eşitsizlikte de eşitlik varsa geçerlidir, çünkü ikisi de aşılamaz. Demek ki toplam $F \cap G$ yüzünü tanımlar. Bu boş olabilir ve o zaman toplam boş yüzü tanımlar.
:::

::: solution exr:pldy-integral-faces
$P$ tam sayılı ve $F$ bir yüz olsun. $F$ boşsa tam sayılıdır. Aksi hâlde @thm:pldy-faces teoreminin 2. maddesi gereğince $F$'nin yüzleri, $P$'nin $F$ içindeki yüzleridir. Demek ki $F$'nin bir minimal yüzü $P$'nin bir minimal yüzüdür ve bir tam sayı noktası içerir. Dolayısıyla $F$ tam sayılıdır.

Sorunun cevabı hayırdır. Köşeleri $(0, 0)$, $(2, 0)$ ve $(0, 1/2)$ olan üçgen tam sayılı değildir. $(0, 0)$ ile $(2, 0)$ arasındaki faseti tam sayılıdır.
:::

::: solution exr:pldy-no-corner
1. $A$'nın üç satırı $(1, -1, 0)$, $(0, 1, -1)$ ve $(-1, 0, 1)$'dir. Toplamları 0'dır ve ikisi bağımsızdır, dolayısıyla $\operatorname{rank} A = 2 < 3$'tür. @thm:pldy-faces gereğince köşe yoktur ve minimal yüzler $(1, 1, 1)$ yönünde doğrulardır. Üç satırın hepsi birlikte sıkı olamaz, çünkü toplamları $0 = 3$ verirdi. İlk ikisi sıkıysa $x_3 - x_1 = -2 \le 1$ sağlanır. Demek ki minimal yüzleri ikişer sıkı satır verir:
$$ (2, 1, 0) + t(1, 1, 1), \qquad (0, 2, 1) + t(1, 1, 1), \qquad (1, 0, 2) + t(1, 1, 1) \qquad (t \in \mathbb{R}) . $$
Her doğru bir tam sayı noktası içerir, dolayısıyla $P$ tam sayılıdır.
2. $P = \{x : Ax \le b\}$ boş olmasın. Köşesi yoksa $\operatorname{rank} A < n$'dir ve $Au = 0$ olan bir $u \ne 0$ vardır. $x \in P$ için $x + tu$ doğrusu $P$'dedir. Tersine, $u \ne 0$ olmak üzere $x + tu$ doğrusu $P$'de olsun. O zaman bütün $t$'ler için $a_i x + t\, a_i u \le b_i$'dir, dolayısıyla her satır için $a_i u = 0$'dır. Buradan $\operatorname{rank} A < n$ çıkar ve $P$'nin köşesi yoktur.
:::

::: solution exr:pldy-sum
1. Sonlu $S$ ve $T$ kümeleriyle $P = \operatorname{conv} S$ ve $Q = \operatorname{conv} T$ olsun. $P + Q$ kümesi dışbükeydir ve $S + T$'yi içerir. Tersine, $p = \sum_s \lambda_s s$ ve $q = \sum_t \mu_t t$ dışbükey bileşimler olsun. O zaman $p + q = \sum_{s, t} \lambda_s \mu_t (s + t)$, $S + T$'nin noktalarının bir dışbükey bileşimidir. Demek ki $P + Q = \operatorname{conv}(S + T)$ bir politoptur.

   $v = p + q$ bir köşe olsun. $p$, $p_1, p_2 \in P$'nin orta noktasıysa $v$, $p_1 + q$ ile $p_2 + q$'nun orta noktasıdır. Demek ki $p_1 + q = p_2 + q$ ve $p_1 = p_2$'dir. Dolayısıyla $p$, $P$'nin bir köşesidir; aynı şekilde $q$, $Q$'nun bir köşesidir. Ayrıca $v = p' + q'$ olsun. O zaman $v$, $P + Q$'da bulunan $p + q'$ ile $p' + q$'nun orta noktasıdır. Demek ki $p + q' = v = p + q$'dur ve $q' = q$, $p' = p$ olur.
2. Toplam $\{x : 0 \le x_1 \le 2, \ 0 \le x_2 \le 2, \ x_1 + x_2 \le 3\}$'tür. Köşeleri $(0, 0)$, $(2, 0)$, $(2, 1)$, $(1, 2)$ ve $(0, 2)$'dir. İki köşenin toplamı olan $(1, 1) = (1, 1) + (0, 0)$ bir köşe değildir.
:::

::: solution exr:pldy-tdi-equation
$P = \{x : Ax \le b\}$ olsun ve $P'$, $a_1 x = b_1$ olan $x \in P$'lerin kümesi olsun. Yeni sistem $Ax \le b$, $-a_1 x \le -b_1$'dir. $c$, $\omega = \max \{cx : x \in P'\}$'nün sonlu olduğu tam sayılı bir satır olsun. O zaman $P'$ ve $P$ boş değildir.

$(y, \mu)$, yeni sistem için, son satırın çarpanı $\mu$ olmak üzere, bir optimal dual çözüm olsun: $y \ge 0$, $\mu \ge 0$, $yA - \mu a_1 = c$ ve $yb - \mu b_1 = \omega$. $N a_1$'in bir tam sayı vektörü olduğu bir $N \ge \mu$ tam sayısı alın ve $c' = c + N a_1$ olsun. $y_1$'e $N - \mu$ eklenmiş $y$ çarpanları en az 0'dır ve $c'$'yü verir. Demek ki $x \in P$ için $c'x \le yb + (N - \mu) b_1 = \omega + N b_1$'dir. $cx = \omega$ olan bir $x \in P'$ noktasında $c'x = \omega + N b_1$'dir. Demek ki $\max \{c'x : x \in P\} = \omega + N b_1$'dir.

Eski sistem TDI'dır. Demek ki $y'A = c'$ ve $y'b = \omega + N b_1$ olan bir $y' \ge 0$ tam sayı vektörü vardır. Şimdi $(y', N)$, yeni sistemin duali için olurlu olan bir tam sayı vektörüdür, çünkü $y'A - N a_1 = c$'dir. Değeri $y'b - N b_1 = \omega$'dır, dolayısıyla optimaldir.
:::

::: solution exr:pldy-not-tdi
Çokyüzlü, köşeleri $(0, 0)$, $(3, 0)$ ve $(0, 1)$ olan üçgendir, dolayısıyla tam sayılıdır. $c = (0, 1)$ olsun. Maksimum 1'dir. Dual, $-y_1 + y_3 = 0$ ve $-y_2 + 3y_3 = 1$ olan bir $y \ge 0$ ister ve değeri $3y_3$'tür. 1 değeri $y_3 = 1/3$ gerektirir. Demek ki hiçbir optimal dual çözüm bir tam sayı vektörü değildir.

$x_2 \le 1$ satırını ekleyin. Bu satır gereksizdir. Köşelerdeki konileri @prop:pldy-tdi-cones ile test ederiz. $(0, 0)$'da sıkı satırlar $(-1, 0)$ ve $(0, -1)$, $(3, 0)$'da ise $(0, -1)$ ve $(1, 3)$'tür. İki ikilinin de determinantı 1'dir, dolayısıyla tam sayı vektörlerinin çarpanları tam sayıdır. $(0, 1)$'de sıkı satırlar $(-1, 0)$, $(1, 3)$ ve $(0, 1)$'dir. Koninin bir $(p, q)$ tam sayı vektöründe $q \ge 0$ ve $q \ge 3p$'dir. $p \le 0$ ise vektör $-p\,(-1, 0) + q\,(0, 1)$'dir. $p > 0$ ise $p\,(1, 3) + (q - 3p)(0, 1)$'dir. Demek ki yeni sistem TDI'dır.
:::

::: solution exr:pldy-hilbert
1. $0 \le \lambda_i \le 1$ olan toplamların kümesi sınırlıdır, dolayısıyla $H$ sonludur. $z$, koninin bir tam sayı noktası, $\lambda_i \ge 0$ olmak üzere $z = \sum_i \lambda_i d_i$ olsun. O zaman
$$ z = \sum_i \lfloor \lambda_i \rfloor d_i + h, \qquad h = \sum_i (\lambda_i - \lfloor \lambda_i \rfloor) d_i . $$
Birinci toplam bir tam sayı vektörüdür, dolayısıyla $h$ de bir tam sayı vektörüdür ve $h \in H$'dir. $d_i$ vektörleri de $H$'dedir. Demek ki $z$ istenen türden bir toplamdır.
2. Bir $\lambda (1, 0) + \mu (1, 3)$ noktası, $3\mu$ ve $\lambda + \mu$ tam sayı olduğunda bir tam sayı noktasıdır. Bu, $H = \{(0, 0), (1, 0), (1, 1), (1, 2), (1, 3), (2, 3)\}$ verir. $(2, 3) = (1, 0) + (1, 3)$ vektörü ve sıfır vektörü gerekli değildir. Öbür dördü gereklidir: koninin sıfırdan farklı iki tam sayı vektörünün toplamının birinci koordinatı en az 2'dir.
:::

::: solution exr:pldy-ellipsoid-volume
$|u| \le 1$ ve $0 \le a \le 1$ olmak üzere $a = u_1$ olsun. O zaman $u_2^2 + \dots + u_n^2 \le 1 - a^2$'dir. Demek ki $u \in E_t$ şundan çıkar:
$$ \frac{(a - t)^2}{(1 - t)^2} + \frac{(1 - a^2)(1 - 2t)}{(1 - t)^2} = \frac{(1 - t)^2 - 2t\, a (1 - a)}{(1 - t)^2} \le 1 . $$
Eşitliği kontrol etmek için sol tarafın payını açın: $a^2 - 2ta + t^2 + 1 - 2t - a^2 + 2ta^2 = (1 - t)^2 - 2ta(1 - a)$.

Hacim $g(t) = (1 - t)\, s^{n-1} = (1 - t)^n (1 - 2t)^{-(n-1)/2}$ ile orantılıdır. Şu geçerlidir:
$$ \frac{g'(t)}{g(t)} = -\frac{n}{1 - t} + \frac{n - 1}{1 - 2t} = \frac{(n + 1)t - 1}{(1 - t)(1 - 2t)} . $$
Bu, $t < 1/(n+1)$ için negatif, $t > 1/(n+1)$ için pozitiftir. Demek ki hacim $t = 1/(n+1)$'de en küçüktür. Orada yarı eksenler $n/(n+1)$ ve $n/\sqrt{n^2 - 1}$, yani @lem:pldy-ellipsoid-step içindekilerdir.
:::

::: solution exr:pldy-hermite
Algoritma sütunlar üzerinde üç adım kullanır: iki sütunun yerlerini değiştirin, bir sütunun işaretini değiştirin, bir sütunun bir tam sayı katını bir başkasından çıkarın. Her adım matrisi sağdan, tersi de tam sayılı olan tam sayılı bir matrisle çarpar. Bu matrislerin çarpımı olan $U$'nun da tam sayılı bir tersi vardır.

$i = 1, \dots, m$ satırlarını birbiri ardına işleyin ve $i$ satırı için, son adımına kadar, yalnızca $i, \dots, n$ sütunlarını kullanın. Önceki satırlar bu sütunlarda 0'dır, dolayısıyla değişmezler.

- $i$ satırının bu sütunlardaki iki elemanı 0'dan farklı olduğu sürece, Öklid algoritmasındaki gibi, mutlak değeri küçük olan sütunun bir katını öbüründen çıkarın. Mutlak değerlerin toplamı küçülür, dolayısıyla bu durur.
- O zaman bu sütunlardaki bir eleman 0 değildir. Aksi hâlde $i$ satırı önceki satırların bir bileşimi olurdu, çünkü bunlar ilk $i - 1$ sütunda tersinir bir üçgensel matris oluşturur. $A$'nın satırları bağımsız olduğundan bu olanaksızdır.
- Bu elemanı $i$ sütununa getirin ve pozitif yapın.
- $0 \le B_{ij} < B_{ii}$ olacak biçimde $i$ sütununun katlarını $j < i$ sütunlarından çıkarın. Önceki satırlar $i$ sütununda 0'dır, dolayısıyla değişmezler.

$m$ satırından sonra matris $(B \mid 0)$ biçimindedir.

Örnek için program şunu döndürür:
$$ \begin{pmatrix} 4 & 6 & 10 \\ 3 & 5 & 9 \end{pmatrix} U = \begin{pmatrix} 2 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}, \qquad U = \begin{pmatrix} 9 & -5 & -2 \\ -9 & 5 & 3 \\ 2 & -1 & -1 \end{pmatrix}, \qquad \det U = -1 . $$
$x = Uz$ koyun. Denklemler $2z_1 = 2$ ve $z_2 = 4$ olur ve $z_3 = k$ serbesttir. Demek ki bütün tam sayılı çözümler $k \in \mathbb{Z}$ olmak üzere $x = (-11 - 2k, \ 11 + 3k, \ -2 - k)$'dir. $k = -3$ için bu $(-5, 2, 1)$'dir ve gerçekten $-20 + 12 + 10 = 2$ ve $-15 + 10 + 9 = 4$'tür.
:::

::: solution exr:pldy-tdi-system
$P$ boşsa $0x \le -1$ sistemini alın. Hiçbir maksimum sonlu değildir, dolayısıyla sistem TDI'dır. Şimdi $P = \{x : Cx \le d\}$, tam sayılı bir $C$ matrisi ve rasyonel bir $d$ ile, boş olmasın. Her $F$ minimal yüzü için $I(F)$, $C$'nin $F$ üzerinde sıkı olan satırlarının kümesi olsun ve rasyonel bir $x_F \in F$ noktası seçin. $H_F$, $i \in I(F)$ olan $c_i$ vektörleri için @exr:pldy-hilbert alıştırmasının sonlu kümesi, $I(F) = \emptyset$ ise $\{0\}$ olsun. Yeni sistemin satırları şunlardır:
$$ ax \le a x_F \qquad \text{şunlar için: her } F \text{ minimal yüzü ve her } a \in H_F . $$

*$P$'yi betimler.* Her $a \in H_F$, $F$ üzerinde sıkı olan satırların negatif olmayan bir bileşimidir. Demek ki $ax \le a x_F$, $P$ üzerinde sağlanır ve $F$ üzerinde eşitlik vardır. Tersine, $x$ yeni sistemi sağlasın ve $c_i x \le d_i$ eskisinin bir satırı olsun. $c_i x$'in $P$ üzerindeki maksimumu sonludur, dolayısıyla ona bir $F$ minimal yüzünde ulaşılır. Tamamlayıcı gevşeklik gereğince $c_i$, $\operatorname{cone}\{c_j : j \in I(F)\}$'dedir. Demek ki $c_i$, $H_F$'nin elemanlarının negatif olmayan tam sayı çarpanlarla bir toplamıdır. O zaman yeni satırlar $c_i x \le c_i x_F \le d_i$ verir.

*TDI'dır.* Minimal yüzler $P$ kümesine aittir, dolayısıyla aynıdır. $F$ bunlardan biri ve $c$, $F$ üzerinde sıkı olan yeni satırların konisinde bir tam sayı vektörü olsun. O zaman $cx$, $F$ üzerinde en büyüktür. Yukarıdaki gibi $c \in \operatorname{cone}\{c_j : j \in I(F)\}$'dir ve $c$, $H_F$'nin elemanlarının negatif olmayan tam sayı çarpanlarla bir toplamıdır. Bu satırlar $F$ üzerinde sıkıdır. Demek ki @prop:pldy-tdi-cones önermesinin koşulu sağlanır.

*Sağ taraf.* $P$ tam sayılıysa her $x_F$'yi bir tam sayı noktası olarak seçin. O zaman bütün $a x_F$'ler tam sayıdır. $a$, $F$ üzerinde sabit olduğundan bu sayı seçime bağlı değildir. Tersine, bütün sağ taraflar tam sayıysa @thm:pldy-tdi gereğince $P$ tam sayılıdır.
:::

::: solution exr:pldy-feasibility
*Boş olmayan bir çokyüzlünün bir noktası.* $Bx \le d$, $k$ satırlı ve bir çözümü olan bir sistem olsun. $i = 1, \dots, k$ için, $i$ satırı bir denkleme dönüştüğünde sistemin hâlâ bir çözümü olup olmadığını sorun. Daha önce sabitlenen denklemleri koruyun. Cevap evetse $i$ satırını bir denklem olarak sabitleyin. Bir denklem iki eşitsizliktir, dolayısıyla algoritma cevap verebilir.

$I$ sondaki sabitlenmiş satırların kümesi, $F$ de çözümlerin kümesi olsun. Bu küme boş değildir. Bir $j \notin I$ satırı $F$'nin hiçbir noktasında sıkı değildir: onu daha az denklemle bile sıkı yapmak olanaksızdı. Şimdi $z$, $B_I z = d_I$ denklemlerinin *herhangi* bir çözümü olsun. $z$'nin bir satırı ihlal ettiğini varsayın. Bir $x \in F$ noktasından $z$'ye gidin. Denklemler yol boyunca sağlanır ve bütün satırları sağlayan son noktada bir $j \notin I$ satırı sıkıdır. Bu olanaksızdır. Demek ki $z$ sistemin bir çözümüdür. Onu yok etmeyle buluruz. Bu, sistemin bir çözümü olup olmadığını test eden bir çağrıdan sonra $k$ çağrı gerektirir.

*Optimum.* $x$ ve $y$ bilinmeyenleriyle şu sisteme bakın:
$$ Ax \le b, \qquad y \ge 0, \qquad yA = c, \qquad yb \le cx . $$
Dualite gereğince ancak ve ancak maksimum sonluysa bir çözümü vardır ve o zaman her çözümde $x$ optimaldir. $2m + 2n + 1$ eşitsizliği vardır, dolayısıyla bir çözüm bulmak için $2m + 2n + 2$ çağrı yeterlidir. İlk çağrı çözüm olmadığını söylerse $Ax \le b$ için bir çağrı daha karar verir: bunun çözümü yoksa programın olurlu noktası yoktur, aksi hâlde program sınırsızdır. Bütün sistemlerin verileri rasyoneldir.
:::

::: solution exr:pldy-polar
1. $P$ üzerinde $cx \le 1$ ve $dx \le 1$ ise $0 \le \lambda \le 1$ için $(\lambda c + (1 - \lambda) d) x \le 1$'dir. $|c| \le 1/R$ ve $x \in P$ ise $cx \le |c| |x| \le 1$'dir. $c \in P^\circ$ ve $c \ne 0$ ise $x = r c^{\mathsf{T}} / |c|$ noktası $B(0, r) \subseteq P$'dedir, dolayısıyla $cx = r|c| \le 1$'dir.
2. Verilen bir $c$ satırı için yordamı çağırın ve $cx^*$ değeri en büyük olan bir $x^* \in P$ noktası elde edin. $cx^* \le 1$ ise $c \in P^\circ$'dir. $cx^* > 1$ ise bütün $d \in P^\circ$ için $dx^* \le 1 < cx^*$'dır. Demek ki $x^*$ noktası, satırların doğrusal bir fonksiyonu olarak, $c$'yi $P^\circ$'den ayırır.
3. $P$ kapalı ve dışbükeydir ve $(1 - \varepsilon) y$'yi içermez. Demek ki bir $c_0$ satırı ve bir $\beta$ sayısı için, bütün $x \in P$'lerde $c_0 x \le \beta < (1 - \varepsilon) c_0 y$'dir. $B(0, r) \subseteq P$ ve $c_0 \ne 0$ olduğundan $\beta > 0$'dır ve $\beta$'ya bölebiliriz. Demek ki $c_0 \in P^\circ$ ve $c_0 y > 1/(1 - \varepsilon)$ olduğunu varsayabiliriz. $\eta = \varepsilon/2$ alın. $|d| \le 1/R$ olan her $d$ satırı için $c = (1 - \eta) c_0 + \eta d$ olsun. Madde 1 gereğince $c \in P^\circ$'dir. Ayrıca $dy \ge -|d||y| \ge -1$'dir. Demek ki
$$ cy > \frac{1 - \varepsilon/2}{1 - \varepsilon} - \frac{\varepsilon}{2} = 1 + \frac{\varepsilon/2}{1 - \varepsilon} - \frac{\varepsilon}{2} > 1 . $$
Bu $c$'ler, merkezi $(1 - \eta) c_0$ ve yarıçapı $\eta/R = \varepsilon/(2R)$ olan yuvarı oluşturur ve bu yuvar $K$'de bulunur.
4. $K$ dışbükeydir ve $B(0, 1/r)$'de bulunur. $K$ için bir ayırma yordamı önce $cy \ge 1$'i test eder. Bu sağlanmıyorsa bütün $d \in K$ için $dy \ge 1 > cy$'dir ve bir ayırma elde ederiz. Aksi hâlde madde 2'yi kullanır. @alg:pldy-ellipsoid-method algoritmasını $K$ üzerinde, $B(0, 1/r)$'den başlayarak, $N = \lfloor 2n(n+1) \ln \frac{2R}{r\varepsilon} \rfloor$ üst sınırıyla çalıştırın. Bir $c \in K$ noktası bulursa bütün $x \in P$ için $cx \le 1 \le cy$'dir. Bulmazsa, @thm:pldy-ellipsoid teoreminin ispatı gereğince $K$, yarıçapı $\varepsilon/(2R)$ olan hiçbir yuvar içermez. Madde 3 gereğince $(1 - \varepsilon) y \in P$'dir.

Rasyonel politoplar için kitap, küçük bir $\varepsilon$ ve yuvarlamayla devam eder ve kesin bir cevap elde eder.
:::

::: solution exr:pldy-c5
11 bağımsız küme vardır: $\emptyset$, 5 tek köşe ve birleşik olmayan 5 köşe çifti. Demek ki $P$'nin 11 köşesi vardır. `Facets` fonksiyonu 11 faset döndürür: 5 köşe için $x_v \ge 0$, 5 ayrıt için $x_u + x_v \le 1$ ve
$$ x_1 + x_2 + x_3 + x_4 + x_5 \le 2 . $$
Sonuncusu, döngünün en çok iki köşesinin seçilebileceğini söyler. Ayrıtlardan çıkmaz: bütün koordinatları $1/2$ olan nokta öbür 10 satırı sağlar ve toplamı $5/2$'dir. Son satır olmadan en büyük değer budur, çünkü beş ayrıt satırının toplamı $2(x_1 + \dots + x_5) \le 5$'tir. `TestIndependentSetPolytopes` testi bu sayıları hesaplar.
:::

::: solution exr:pldy-lean-hull-min
Boş olmayan sonlu bir kümede $f$'nin değerinin en küçük olduğu bir $s$ noktası vardır. $f(s) \le f(x)$ olan bütün $x$'lerin kümesi bir yarı uzaydır, dolayısıyla dışbükeydir. $S$'yi içerir, dolayısıyla $S$'nin dışbükey örtüsünü de içerir.

```lean
import Mathlib

theorem linear_min_on_hull {V : Type*} [AddCommGroup V] [Module ℝ V]
    {S : Set V} (hS : S.Finite) (hne : S.Nonempty) (f : V →ₗ[ℝ] ℝ) :
    ∃ s ∈ S, ∀ x ∈ convexHull ℝ S, f s ≤ f x := by
  obtain ⟨s, hs, hmin⟩ := Set.exists_min_image S f hS hne
  refine ⟨s, hs, fun x hx => ?_⟩
  exact convexHull_min (fun y hy => hmin y hy)
    (convex_halfSpace_ge f.isLinear (f s)) hx
```
:::
