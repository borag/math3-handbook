---
title: Çözümler
source: content/C7-combinatorial-optimization/07-total-unimodularity/solutions.md
source_hash: "ab0df093"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tuni-opening
1. 4\. saatin fiyatı 2'dir, dolayısıyla sınır $57 + 2 = 59$'dur. Bu sınıra ulaşılır: 2, 1, 0, 0, 3, 3 kişi alın. Bu, sekiz saatte $2, 2, 3, 6, 4, 4, 3, 3$ kişi verir ve maliyeti $18 + 8 + 12 + 21 = 59$'dur.
2. 1 ve 2 numaralı satırlar eşittir, 7 ve 8 numaralı satırlar da öyledir. 1. saati örten vardiyalar 2. saati de örter. Demek ki iki gereksinimden yalnızca büyük olanı önemlidir.
3. Değer $\frac{63}{4} + 30 = 45.75$'tir. Bütün tam sayı noktalarının değerleri tam sayıdır, dolayısıyla hiçbirinin değeri 45'ten büyük değildir. $(3, 3)$ noktasının değeri $21 + 24 = 45$'tir ve $15 + 27 = 42$ olduğundan iki koşulu da sağlar.
4. Doğrusal program $\frac{3k}{2}$ gerektirir: her kişi iki blok örter ve her vardiyada $\frac k2$ kişi yeter. Tam sayılı bir plan en az $\lceil \frac{3k}{2} \rceil$ kişi gerektirir. Bu yeterlidir: tek sayı olan bir $k$ için $\frac{k + 1}{2}$, $\frac{k + 1}{2}$ ve $\frac{k - 1}{2}$ alın.
:::

::: answer chk:tuni-integer-program
1. Tam sayı noktaları 1, 2, 3'tür, dolayısıyla $P_I = [1, 3]$'tür. $cx$'in en büyük değerleri $c > 0$ için $3c$ ve $\frac72 c$, $c < 0$ için $c$ ve $\frac12 c$'dir. Yalnızca $c = 0$ için eşittirler.
2. $(1 - x_u) + (1 - x_v) + (1 - x_w) \ge 1$, yani $x_u + x_v + x_w \le 2$.
3. Bir tam sayı noktasının değeri tam sayı olmayabilir. $x_1 \le 1$, $x_2 \le 0$ ve $x \ge 0$ için iki değer de $\frac12$'dir, ama $\lfloor \frac12 \rfloor = 0$'dır.
4. Yalnızca bir literalli ya da literalsiz tümceler için. $k$ literalli bir tümcenin sol tarafı $\frac k2$'dir ve bu, $k \ge 2$ için en az 1'dir.
:::

::: answer chk:tuni-unimodular
1. Birincisinin determinantı 2'dir, dolayısıyla değildir. İkincisinin elemanları 1, determinantı 0'dır, dolayısıyla öyledir.
2. $b = (1, 0)$ alın. İki satır da $(\frac12, \frac12)$'de eşitlikle sağlanır.
3. Sistem $Ax \le b$, $-Ax \le -b$, $x \le u$, $-x \le 0$'dır. Matrisi $A$'dan @lem:tuni-operations içindeki işlemlerle elde edilir ve sağ tarafı bir tam sayı vektörüdür. Demek ki @lem:tuni-integral uygulanır.
4. Cramer kuralında: paylar, bir sütunu $d$'nin elemanlarından oluşan matrislerin determinantlarıdır.
:::

::: answer chk:tuni-two-colors
1. Bu sırayla $+, -, +, -$ işaretleri. Satırların toplamı $a_1 - a_2 + a_5 - a_8 = (0, 1, 0, 0, 1, -1)$'dir.
2. $R$'nin bir taraftaki köşelerine 1, öbür taraftakilere $-1$ işaretini verin. Bir sütunun iki biri farklı taraflardadır. Demek ki $R$'deki toplam, ikisi de $R$'deyse 0, öbür durumlarda $\pm 1$ ya da 0'dır.
3. Evet. Her satırın, dört sütunun oluşturduğu bir döngüde $j$ ve $j + 1$ konumlarında iki biri vardır. Demek ki devriğin her sütununda iki tane bir vardır ve devrik, dört köşeli, yani iki parçalı bir döngüye aittir. İyi boyamaları 2. soru verir.
4. $yB \neq 0$'da ve $q \neq 0$'da, bir de $y = \varepsilon e_1 B^{-1}$'de $B$'ye böldüğümüzde.
:::

::: answer chk:tuni-network
1. Yol $6, 4, 5$'tir. $a_5$'i ve $a_4$'ü ileri yönde kullanır, dolayısıyla sütun $(0, 0, 0, 1, 1)$'dir.
2. Yol $a_1$'i geri, $a_2$'yi ileri yönde kullanır. 3'ten 2'ye, sonra 1'e gider. Demek ki yay $(3, 1)$'dir.
3. $1 + (-1)^4 = 2$.
4. Madde 1, $0 = 0$ der, çünkü $U = \{s\}$'nin yayı yoktur. Madde 2, boş eşlemenin ve boş örtünün büyüklüğünün 0 olduğunu söyler. Madde 3'te iki sayı da 0'dır: boş küme için hiç zincir gerekmez.
:::

::: answer chk:tuni-chvatal-gomory
1. $\frac13$ ile $x + \frac53 y \le \frac{11}{3}$ elde ederiz ve kesme $x + y \le 3$'tür. $\frac15$ ile kesme $0x + y \le 2$'dir.
2. $3x + 4y \le \lfloor 21.75 \rfloor = 21$ elde ederiz. Bu, $x + y \le 6$ ile $2x + 3y \le 15$'in toplamıdır.
3. Tek sayı olan $k$ için. Çift sayı olan $k$ için bütün köşe eşitsizliklerinin toplamının yarısı $x(E) \le \frac k2$ verir ve $\frac k2$ ayrıtlı eşleme, $\frac12 (k - 1)$'in geçerli olmadığını gösterir.
4. O zaman sınırlı bir $P$ için $P = P_I$ ve $P_I \subseteq P' \subseteq P$'dir. Genel olarak, $w$ tam sayılı olmak üzere geçerli bir $wx \le \delta$ eşitsizliğinin bir tam sayı noktasında maksimumu vardır, dolayısıyla maksimum bir tam sayıdır ve $\delta$'yı aşağı yuvarlamak hiçbir şey kesip atmaz.
:::

::: answer chk:tuni-valid
1. $\{1, 2, 3\}$ örtüsününkini: toplam $\frac{19}{7} > 2$'dir. $\{2, 3, 5\}$ için toplam 2'dir ve öbür örtüler için daha küçüktür.
2. 5 numaralı öğeyi alırsak 7 için yer kalır. O zaman 1, 2, 3 numaralı öğelerden en çok biri sığar, dolayısıyla katsayı $2 - 1 = 1$'dir. Sonuç $x_1 + x_2 + x_3 + x_5 \le 2$'dir.
3. $a_j > b$ ise $K$'nin bütün noktalarında $x_j = 0$'dır. O zaman boyut en çok $n - 1$'dir.
4. $k = 1$ olduğundan $x_1 + x_2 + x_3 \le 1$.
:::

::: answer chk:tuni-lagrangian
1. $L(2) = 77 - 2 = 75$; 1 ve 5 numaralı öğelerle.
2. Denklemler için $\lambda(b - Ax)$ terimi, $\lambda$'nın işareti ne olursa olsun her olurlu $x$ için 0'dır. Demek ki bütün $\lambda$'lar için $L(\lambda) \ge \operatorname{opt}$'tur.
3. Hayır. Küp tam sayılı bir çokyüzlüdür, dolayısıyla en iyi sınır $\operatorname{lp}$'dir.
4. Eğim $-1$'dir. Bu, $\{1, 5\}$ kümesinin kullanmadığı $7 - 8$ zamanıdır: bu küme bir saat fazla gerektirir.
:::

::: answer chk:tuni-computing
1. Tam sayılı çözümlerin değerleri tam sayıdır. Demek ki bu düğümün altındaki hiçbir çözüm $\lfloor v \rfloor$'den daha iyi değildir.
2. Birinci doğrusal programın çözümü $x_1 = \frac12$'dir. İki yeni düğümde $x_1 = 0$ ve $x_1 = 1$'dir ve ikisinin de çözümü yoktur. Demek ki liste boşalır ve cevap, çözüm olmadığıdır.
3. En iyi değer, $x_1 = 1$ olan düğümden zaten 77 idi. $\lfloor 75.75 \rfloor = 75 \le 77$ olduğundan 4. adım bu düğümü bitirir.
4. Evet, durabilir ve hiçbir iddia böyle bir arama gerektirmez. İspat yalnızca her kesmenin geçerli ve yeni olduğunu kullanır. Arama hiçbir şey bulmasa bile program doğrudur; o zaman bu, dal ve sınır yöntemidir.
:::

## Alıştırmalar

::: solution exr:tuni-three-by-four
Her sütunun en çok bir $1$ ve en çok bir $-1$ elemanı vardır. Demek ki her $R$ satır kümesi için bütün satırları birinci sınıfa koyun. Satırların toplamının yalnızca $0, 1, -1$ elemanları vardır.
:::

::: solution exr:tuni-cycle-det
12, 23, 34, 41 ayrıtlarıyla matris şudur:
$$ \begin{pmatrix} 1 & 0 & 0 & 1 \\ 1 & 1 & 0 & 0 \\ 0 & 1 & 1 & 0 \\ 0 & 0 & 1 & 1 \end{pmatrix} , $$
Determinantı $1 - 1 = 0$'dır. $+, -, +, -$ işaretleri 0 toplamını verir: her ayrıt, işaretleri farklı iki köşeyi birleştirir. Beş köşe için böyle işaretler, uzunluğu tek sayı olan bir döngü boyunca dönüşümlü olurdu ve bu olanaksızdır. Gerçekten determinant 2'dir, dolayısıyla satırlar doğrusal bağımsızdır.
:::

::: solution exr:tuni-hull-triangle
Tam sayı noktaları $(0,0), (1,0), (2,0), (3,0)$, $(0,1), (1,1), (2,1)$ ve $(0,2)$'dir. Örtünün köşeleri $(0, 0)$, $(3, 0)$, $(2, 1)$ ve $(0, 2)$'dir. Eşitsizlikler $x, y \ge 0$, $x + y \le 3$ ve $x + 2y \le 4$'tür. Yenilerin ikisi de kesmedir: $\frac12$ ağırlığı $x + \lfloor \frac32 \rfloor y \le \lfloor \frac72 \rfloor = 3$, $\frac23$ ağırlığı $\lfloor \frac43 \rfloor x + 2y \le \lfloor \frac{14}{3} \rfloor = 4$ verir. Demek ki bir tur yeter.
:::

::: solution exr:tuni-half-half
Toplam $3x + 5y \le 25.5$'tir ve kesme $3x + 5y \le 25$'tir. Köşede sol taraf $\frac{27}{4} + \frac{75}{4} = 25.5$'tir. Kesmenin doğrusu $x + y = 6$ ile $(\frac52, \frac72)$'de kesişir ve orada değer $\frac{25}{2} + 28 = 40.5$'tir. Bu optimumdur: $x + y \le 6$'nın yarısı artı $3x + 5y \le 25$'in $\frac32$'si $5x + 8y \le 3 + 37.5 = 40.5$'tir.
:::

::: solution exr:tuni-add-identity
$R$, $(A, I)$'nın bir satır kümesi olsun. $A$'nın aynı satırlarının iyi bir boyaması vardır. $I$'nın bir sütununda en çok bir 1 vardır, dolayısıyla işaretli toplamı her boyama için $0$ ya da $\pm 1$'dir. Demek ki boyama $(A, I)$ için de iyidir. İkinci soru için $A = (1, -1)$ alın. $(1, 1)$ satırıyla determinant $1 + 1 = 2$'dir.
:::

::: solution exr:tuni-two-ones
$A$ tümüyle unimodüler olsun. Bütün satırların iyi bir boyamasını alın. İki tane bir bulunan bir sütunda işaretli toplam $2$, $-2$ ya da $0$'dır ve yalnızca 0'a izin vardır. Demek ki iki bir, farklı sınıflardadır.

Şimdi $R_1$ ve $R_2$ sınıfları verilmiş olsun. Herhangi bir $R$ satır kümesi için $R \cap R_1$ ve $R \cap R_2$ sınıflarını kullanın. Her sütunda işaretli toplamın en çok bir $1$ terimi ve en çok bir $-1$ terimi vardır. Demek ki boyama iyidir ve @thm:tuni-ghouila-houri gereğince $A$ tümüyle unimodülerdir.
:::

::: solution exr:tuni-mixed-intervals
Devrik bir aralık matrisidir, dolayısıyla @cor:tuni-interval gereğince tümüyle unimodülerdir; o zaman @lem:tuni-operations gereğince matris de öyledir. İkinci kısım için üst matris olarak $(1, 1, 0)$ ve $(0, 1, 1)$ satırlarını, alttaki olarak $(1, 0, 1)$ satırını alın. Yalnızca bir satırı olan bir matrisin bütün sütunlarında aralıklar vardır. Determinant $1 \cdot 1 - 1 \cdot (0 - 1) = 2$'dir.
:::

::: solution exr:tuni-dilworth-matching
*Zincirler.* $M$, $k$ ayrıtlı bir eşleme olsun. $v'w'' \in M$ ise $w$, $v$'nin ardılı olsun. Her elemanın en çok bir ardılı vardır ve her eleman en çok bir elemanın ardılıdır. $v < w$ olduğundan döngü yoktur. Demek ki elemanlar zincirlere ayrılır. $M$'nin her ayrıtı iki parçayı birleştirir, dolayısıyla $n - k$ zincir vardır.

*Bir antizincir.* @thm:konig gereğince $k$ köşeli bir köşe örtüsü vardır. $Z$, ne $v'$'nün ne de $v''$'nün örtüde olduğu $v$ elemanlarının kümesi olsun. Örtünün her köşesi en çok bir elemanı dışarıda bırakır, dolayısıyla $\lvert Z \rvert \ge n - k$'dir. $Z$'de $v < w$ olsaydı $v'w''$ ayrıtı örtülmemiş olurdu. Demek ki $Z$ bir antizincirdir. Bir antizincirin $n - k$ zincirin her birinde en çok bir elemanı vardır, dolayısıyla $\lvert Z \rvert = n - k$'dir ve iki sayı da en iyidir.
:::

::: solution exr:tuni-clique-rounds
$t$ üzerinden tümevarımla şunu gösteririz: $P^{(t)}$ üzerinde, en çok $2^t + 1$ elemanlı her $S \subseteq Q$ için $x(S) \le 1$ eşitsizliği geçerlidir. $t = 0$ için bunlar $Q$'nun ayrıtları ve tek tek köşeleridir. Bir $u$ köşesi için, başka bir $v \in Q$ ile $x_u \le x_u + x_v \le 1$'dir.

$t$ için geçerli olsun ve $p = 2^t + 1$ alın. $S$'nin $p < s \le 2p - 1 = 2^{t + 1} + 1$ olan $s$ elemanı olsun. $p$ elemanlı $\binom{s}{p}$ alt kümenin hepsinin eşitsizliklerini toplayın. Her köşe bunların $\binom{s - 1}{p - 1}$'indedir. Bu sayıya bölün:
$$ x(S) \le \binom{s}{p} \Big/ \binom{s - 1}{p - 1} = \frac{s}{p} < 2 . $$
Katsayılar tam sayıdır, dolayısıyla bir tur daha $x(S) \le 1$ verir. Şimdi $S = Q$ alın: $q \le 2^t + 1$ olması yeter.
:::

::: solution exr:tuni-coloring-system
$x_{vi} = 1$, $v$ köşesinin renginin $i$ olduğu, $y_i = 1$ ise $i$ renginin kullanıldığı anlamına gelsin. Program şudur:
$$ \min \sum_{i=1}^k y_i, \qquad \sum_{i=1}^k x_{vi} = 1 \ (v \in V), \qquad x_{ui} + x_{vi} \le y_i \ (uv \in E), \qquad x_{vi} \le y_i , $$
burada bütün bilinmeyenler 0 ya da 1'dir. Son eşitsizlikler ayrıtı olmayan köşeler için gereklidir. En çok $k$ renkli bir boyama bir çözüm verir ve bir çözüm, $y_i = 1$ olan $i$ renkleriyle bir boyama verir.

Gevşetmede $x_{vi} = \frac1k$ ve $y_i = \frac2k \le 1$ alın. Bütün koşullar sağlanır ve değer 2'dir. Demek ki gevşetme, çok renk gerektiren çizgeler hakkında hemen hemen hiçbir şey söylemez.
:::

::: solution exr:tuni-two-parts
$Z = X \times Y$ olsun ve problemi $\max \{cx : x - y = 0, \ (x, y) \in Z\}$ olarak yazın. $Z$ kümesi sonludur ve örtüsü $\operatorname{conv} X \times \operatorname{conv} Y$'dir. Çünkü $x = \sum_i \alpha_i x_i$ ve $y = \sum_j \beta_j y_j$ ise $(x, y) = \sum_{i, j} \alpha_i \beta_j (x_i, y_j)$'dir. Bu örtü, köşeleri tam sayılı olan rasyonel bir $Q$ çokyüzlüsüdür, dolayısıyla $Q_I = Q$'dur. $Z$'den daha çok tam sayı noktası içerebilir, ama bunlar doğrusal bir fonksiyonun $L(\lambda)$ maksimumunu değiştirmez. Demek ki denklemler için @thm:tuni-geoffrion şunu verir:
$$ \min_\lambda L(\lambda) = \max \{cx : x = y, \ x \in \operatorname{conv} X, \ y \in \operatorname{conv} Y\} , $$
Bu, istenen iddiadır. Burada $L(\lambda) = \max_{x \in X} (c - \lambda)x + \max_{y \in Y} \lambda y$'dir: iki kolay problem.
:::

::: solution exr:tuni-ratio
$n \ge 2r$ ve $n \ge 2$ olsun ve bütün $i < j$ için $x_i + x_j \le 1$ kısıtlı $\max x_1 + \dots + x_n$'yi alın. Tam sayılı bir çözümde en çok bir 1 vardır, dolayısıyla $\operatorname{opt} = 1$'dir. Bütün elemanları $\frac12$ olan nokta $\operatorname{lp} \ge \frac n2 \ge r$ verir. Tümüyle unimodüler bir matris ve tam sayılı sağ taraflarla bu olamaz: o zaman @cor:tuni-both-integer gereğince $\operatorname{lp} = \operatorname{opt}$'tur.
:::

::: solution exr:tuni-inverse
$A$'nın $n$ satırı olsun. O zaman $\det A = \pm 1$'dir ve $(A, I)$ tümüyle unimodülerdir. $A^{-1}(A, I) = (I, A^{-1})$'dir. $S$, $A^{-1}$'in satırları $I_0$ ve sütunları $J_0$ olan alt matrisi olsun; burada $\lvert I_0 \rvert = \lvert J_0 \rvert = k$'dir. $(I, A^{-1})$'de $i \notin I_0$ olan $n - k$ birim sütun $e_i$'yi ve $A^{-1}$'in $J_0$ sütunlarını seçin. Bunlar bir $C$ kare matrisi oluşturur. Determinantını birim sütunlar boyunca açın. Geriye $\det C = \pm \det S$ kalır. $B$, $(A, I)$'nın aynı sütunlarından oluşan matris olsun. O zaman $C = A^{-1}B$'dir, dolayısıyla $\det S = \pm \det B / \det A$'dır. $\det B \in \{0, 1, -1\}$ ve $\det A = \pm 1$ olduğundan ispat biter.
:::

::: solution exr:tuni-odd-cycles
$C$, $2k + 1$ köşeli bir döngü olsun. Her köşe $C$'nin iki ayrıtındadır, dolayısıyla uzunluğu $(2k + 1) - 2x(V(C))$'dir. Bu, ancak ve ancak $x(V(C)) > k$ ise 1'in altındadır. Ayrıt eşitsizlikleri nedeniyle uzunluklar negatif değildir.

Her $v$ köşesi için iki $v^+$ ve $v^-$ köşesi ve her $uv$ ayrıtı için, uzunluğu $uv$'ninki olan $u^+v^-$ ve $u^-v^+$ ayrıtlarını alın. $v^+$'dan $v^-$'ye giden bir yol, $v$'den geçen, ayrıt sayısı tek olan bir kapalı yürüyüştür. Böyle bir yürüyüş, ayrıt sayısı tek olan bir döngü içerir: bir köşe iki kez gelirse yürüyüşü iki kapalı yürüyüşe böleriz ve bunların birinin ayrıt sayısı tek sayıdır. Öbür parçaların uzunluğu en az 0'dır, dolayısıyla bu döngü yürüyüşten uzun değildir. Tersine, $v$'den geçen, ayrıt sayısı tek olan bir döngü $v^+$'dan $v^-$'ye aynı uzunlukta bir yol verir. Demek ki her $v$ için $v^+$'dan $v^-$'ye bir en kısa yolu Dijkstra algoritmasıyla hesaplayın. En küçük uzunluk 1'in altındaysa yürüyüşü, eşitsizliği ihlal edilen bir döngü içerir. Aksi hâlde bütün tek döngü eşitsizlikleri geçerlidir.
:::

::: solution exr:tuni-long-triangle
$0 < x \le k$ için $P_k$'nin $(x, y)$ noktalarında $\frac{x}{2k} \le y \le 1 - \frac{x}{2k}$'dir, dolayısıyla $0 < y < 1$'dir. Demek ki $(0, 0)$ ve $(0, 1)$ dışında tam sayı noktası yoktur ve örtü, aralarındaki doğru parçasıdır.

Her kesme, $P_k$ üzerinde geçerli olan, $\alpha$ ve $\beta$'sı tam sayı olan bir $\alpha x + \beta y \le \delta$ eşitsizliğinden gelir. $(k - 1)\alpha + \frac{\beta}{2} \le \lfloor \delta \rfloor$ olduğunu göstermeliyiz. Köşelerden $\delta \ge 0$, $\delta \ge \beta$ ve $\delta \ge k\alpha + \frac{\beta}{2}$ olduğunu biliyoruz. $\alpha \ge 1$ ise sol taraf en çok $\delta - \alpha \le \delta - 1 < \lfloor \delta \rfloor$'dir. $\alpha \le 0$ ise en çok $\frac{\beta}{2} \le \max(0, \beta)$'dır ve bu, en çok $\delta$ olan bir tam sayıdır.

$(0, 0)$ ve $(0, 1)$ köşeleri bütün kapanışlarda kalır. Demek ki $P_k'$, $P_{k-1}$'i içerir. $P \subseteq Q$ ise $P' \subseteq Q'$'dür. Demek ki $i < k$ için $P_k^{(i)}$, $P_{k - i}$'yi içerir ve $P_k^{(k - 1)}$, örtüde olmayan $(1, \frac12)$'yi içerir. Dolayısıyla en az $k$ tur gerekir.
:::

::: solution exr:tuni-cube-rounds
*Madde 1.* $P$'nin bir kesmesi, $F$'nin bir kesmesi olarak $F$ üzerinde geçerlidir, dolayısıyla $F' \subseteq P' \cap F$'dir. $u$ tam sayılı bir satır olmak üzere $F$ üzerinde $ux \le \gamma$ geçerli olsun. Dualite gereğince ipucundaki gibi bir $\lambda$ vardır; $P$ üzerinde $wx \le \delta$ olduğundan daha büyük her $\lambda$ da iyidir, dolayısıyla bir tam sayı seçebiliriz. $F$ boşsa $\lambda$'yı, eşitsizlik herhangi bir $\gamma$ için geçerli olacak kadar büyük seçin. Yuvarladıktan sonra $P'$ üzerinde $(u + \lambda w)x \le \lfloor \gamma \rfloor + \lambda \delta$ geçerlidir. $P' \cap F$ üzerinde bu, $ux \le \lfloor \gamma \rfloor$ der.

*Madde 2.* $n = 1$ için bir $\varepsilon > 0$ ile $P$ üzerinde $\varepsilon \le x_1 \le 1 - \varepsilon$'dur ya da $P$ boştur. Bir tur $x_1 \ge 1$ ve $x_1 \le 0$ verir. $n \ge 2$ için $P$'nin $x_n = 0$ olan $F$ kısmı, $n - 1$ boyutlu bir küptedir ve tam sayı noktası yoktur. Demek ki $F^{(n-1)} = \emptyset$'dir ve $n - 1$ kez kullanılan madde 1 gereğince $P^{(n-1)}$'in $x_n = 0$ olan noktası yoktur. $x_n = 1$ için de aynısı geçerlidir. Demek ki $P^{(n - 1)}$ üzerinde $\varepsilon \le x_n \le 1 - \varepsilon$'dur ve bir tur daha onu boşaltır.

*Madde 3.* $F$, $P^{(s)}$'nin $ux = \delta$ olan kısmı olsun. $\delta > \gamma$ olduğundan tam sayı noktası yoktur. Madde 2 gereğince $n$ tur sonraki kapanışı boştur, dolayısıyla madde 1 gereğince $P^{(s + n)}$'de $ux = \delta$ olan nokta yoktur. Demek ki $ux$'in bu politop üzerindeki maksimumu $\delta$'nın altındadır ve bir tur daha $ux \le \delta - 1$ verir.

*Madde 4.* $P_I = \emptyset$ ise $t = n$ yeter. Aksi hâlde $P_I$'nın, verileri tam sayı olan sonlu sayıda $ux \le \gamma$ eşitsizliği vardır. Küp üzerinde $ux$ en çok, $u$'nun pozitif elemanlarının $u^+$ toplamıdır. Demek ki bu eşitsizlik için $(n + 1)(u^+ - \gamma)$ tur yeter ve $t$ bu sayıların en büyüğüdür.
:::

::: solution exr:tuni-random-tests
`examples/C7/integer` paketinin `ByDeterminants` ve `ByColors` fonksiyonları iki testi yapar. Çalıştırmamızda 1000 matrisin 117'si tümüyle unimodülerdi ve @thm:tuni-ghouila-houri teoreminin söylediği gibi testler hepsinde aynı sonucu verdi. Sizin sayınız buna yakın olacaktır. Daha büyük bir matriste daha çok kare alt matris vardır ve her biri koşulu bozabilir. Demek ki tümüyle unimodüler matrislerin payı küçülür.
:::

::: solution exr:tuni-lean-incidence
İspat, alt matrisin büyüklüğü üzerinden bir tümevarımdır. Bir sütunun 0'dan farklı en çok bir elemanı varsa o sütun boyunca açın. Aksi hâlde her sütunda bir $1$ ve bir $-1$ vardır, dolayısıyla satırların toplamı 0'dır ve determinant 0'dır.

```lean
import Mathlib

open Matrix in
/-- The incidence matrix of a directed graph, with -1 at the tail and 1 at the head. -/
theorem incidence_isTotallyUnimodular {V E : Type*} [DecidableEq V] (tail head : E → V) :
    (Matrix.of fun (v : V) (e : E) =>
      (if head e = v then (1 : ℤ) else 0) - (if tail e = v then 1 else 0)).IsTotallyUnimodular := by
  set A : Matrix V E ℤ := Matrix.of fun v e =>
    (if head e = v then (1 : ℤ) else 0) - (if tail e = v then 1 else 0) with hA
  intro k
  induction k with
  | zero => intro f g _ _; exact ⟨1, by simp⟩
  | succ k ih =>
    intro f g hf hg
    by_cases h : ∃ j, ∃ i₀, ∀ i, i ≠ i₀ → A (f i) (g j) = 0
    · -- a column with at most one entry that is not 0
      obtain ⟨j, i₀, h0⟩ := h
      rw [det_succ_column _ j, Finset.sum_eq_single i₀
        (fun i _ hi => by simp [h0 i hi]) (by simp)]
      obtain ⟨s, hs⟩ := ih (f ∘ i₀.succAbove) (g ∘ j.succAbove)
        (hf.comp Fin.succAbove_right_injective) (hg.comp Fin.succAbove_right_injective)
      have hm : ((A.submatrix f g).submatrix i₀.succAbove j.succAbove).det = s := by
        rw [submatrix_submatrix]; exact hs.symm
      rw [hm, submatrix_apply]
      have ha : A (f i₀) (g j) = 0 ∨ A (f i₀) (g j) = 1 ∨ A (f i₀) (g j) = -1 := by
        simp only [hA, of_apply]; split_ifs <;> simp
      rcases neg_one_pow_eq_or ℤ (i₀ + j : ℕ) with hp | hp <;> rw [hp] <;>
        rcases ha with ha | ha | ha <;> rw [ha]
      · exact ⟨0, by simp⟩
      · exact ⟨s, by simp⟩
      · exact ⟨-s, by simp⟩
      · exact ⟨0, by simp⟩
      · exact ⟨-s, by simp⟩
      · exact ⟨s, by simp⟩
    · -- each column has a 1 and a -1, and the sum of the rows is 0
      push Not at h
      have hd : (A.submatrix f g).det = 0 := by
        rw [← exists_vecMul_eq_zero_iff]
        refine ⟨fun _ => 1, fun h1 => by simpa using congrFun h1 0, ?_⟩
        funext j
        obtain ⟨i₁, -, h₁⟩ := h j 0
        obtain ⟨i₂, h₂₁, h₂⟩ := h j i₁
        have hne : f i₂ ≠ f i₁ := fun e => h₂₁ (hf e)
        have key : (∃ i, head (g j) = f i) ∧ ∃ i, tail (g j) = f i := by
          simp only [hA, of_apply] at h₁ h₂
          split_ifs at h₁ h₂ <;> simp_all
        obtain ⟨⟨a, ha⟩, ⟨b, hb⟩⟩ := key
        simp [vecMul, dotProduct, hA, ha, hb, hf.eq_iff, Finset.sum_sub_distrib]
      exact ⟨0, by simp [hd]⟩
```

Mathlib'deki tanım yalnızca satırları ve sütunları farklı olan alt matrisleri ister ve burada bunun önemi vardır: `hf`, satırların farklı olduğunu söyler.
:::
