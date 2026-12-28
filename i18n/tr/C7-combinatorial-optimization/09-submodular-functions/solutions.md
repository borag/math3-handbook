---
title: "Çözümler"
source: content/C7-combinatorial-optimization/09-submodular-functions/solutions.md
source_hash: "ebb04500"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:subm-opening
1. 3 numaralı projenin ek maliyeti $\emptyset$'den sonra 9, $\{1\}$'den sonra 5, $\{2\}$'den sonra 9 ve $\{1, 2\}$'den sonra 5'tir.
2. Kesimde kapasitesi 5 olan $(s, 2)$ yayı ile A, B, C makinelerinin $6 + 4 + 5$ kapasiteli yayları vardır. Toplam $20 = 17 + 3$'tür.
3. $\{1, 2\}$'den sonraki ek maliyet 5'tir. Demek ki getiri en az 5 olmalıdır.
4. Hayır. Ek maliyet 4'ten 5'e yükselir, atölyede ise yalnızca düşebilir.
:::

::: answer chk:subm-submodular
1. Yalnızca $n \le 2$ için. $n = 1$ için her fonksiyon alt modülerdir ve $n = 2$ için $1 + 1 \ge 0 + 0$'dır. $n \ge 3$ için eşitsizlik $\{1, 2\}$ ve $\{2, 3\}$'te geçersizdir: $0 + 0 < 1 + 1$.
2. Birincisi ve üçüncüsü. İkincisi süpermodülerdir ve yalnızca $f$ modüler ise alt modülerdir.
3. $f(S \cup T) \le f(S) + f(T) - f(\emptyset) \le f(S) + f(T)$'dir.
4. $\emptyset$, 1, 2, 12 üzerindeki değerleri $0, 1, 0, 1$ ve $0, 0, 1, 1$ olan modüler fonksiyonları alın. Minimum $0, 0, 0, 1$'dir ve $0 + 0 < 1 + 0$'dır.
:::

::: answer chk:subm-base
1. 2 numaralı proje 6, sonra 1 numaralı proje 4, 3 numaralı proje 5 öder. Demek ki $x = (4, 6, 5)$'tir.
2. Ağırlıklar 2, 3, 1 sırasında artar. Açgözlü vektör $(1, 3, 2)$'dir ve $wx = 5 + 3 + 8 = 16$'dır.
3. Tam olarak $f(\emptyset) = 0$ olan modüler fonksiyonlar. $B(f)$ bir $x$ noktasıysa bütün sıralar $x$'i verir. Her $S$ kümesi bir sıranın başlangıcıdır, dolayısıyla $f(S) = x(S)$'dir.
4. Azalan bir sıranın açgözlü vektörünü alın ve ağırlığı negatif olan elemanların yerine 0 koyun. Ağırlığı en az 0 olan elemanlar önce gelir. Demek ki değer, bu elemanlar üzerinden $w_e x_e$'lerin toplamıdır ve polimatroidin hiçbir noktası daha fazlasını veremez.
:::

::: answer chk:subm-lovasz-extension
1. $(0.2, 0.9, 0.5)$ için sıra 2, 3, 1'dir ve ek değerler $2, -1, -1$'dir, dolayısıyla değer $1.8 - 0.5 - 0.2 = 1.1$'dir. $(-1, 2, 0)$ için sıra aynıdır ve değer $4 - 0 + 1 = 5$'tir.
2. $w \mapsto wx$ doğrusal fonksiyonu.
3. @eq:subm-support gereğince $\hat f(w + w') = (w + w') x = wx + w'x \le \hat f(w) + \hat f(w')$ olan bir $x \in B(f)$ vardır.
4. Değeri 1 olan $\{3\}$ kümesi ile değeri 0 olan $\emptyset$ ve $\{1, 2, 3\}$ kümeleri. $\{1, 3\}$ kümesinin değeri 2'dir.
:::

::: answer chk:subm-minimization
1. Sınır $-5$'tir. En küçük değer $-3$'tür, dolayısıyla sınır ondan 2 uzaktadır.
2. Monoton bir $f$ için @eq:subm-box gereğince $B(f)$'nin bütün noktalarının elemanları en az 0'dır. Demek ki her biri için $x^-(E) = 0$'dır. Maksimum $0 = f(\emptyset)$'dir ve her nokta ona ulaşır.
3. Onu $f - 4$'e uygulayın ve iki yana 4 ekleyin.
4. O zaman @thm:subm-greedy teoreminin açgözlü algoritması uygulanamazdı, çünkü $\emptyset$'de 0 değerini gerektirir. $\emptyset$ için olan eşitsizlik $x$ hakkında hiçbir şey söylemez, dolayısıyla değişikliğin zararı yoktur.
:::

::: answer chk:subm-minimum-norm
1. $(2, 2, 2)$ noktası. Her köşeyle çarpımı $2 \cdot 6 = 12$'dir ve bu, uzunluğunun karesidir. Bütün elemanlar pozitiftir, dolayısıyla tek en küçük küme $\emptyset$'dir.
2. Artan sıra 2, 3, 1'dir ve açgözlü vektörü $s = (-8, 1, 5)$'tir. Demek ki $\varepsilon = xx - xs = 30 + 16 = 46$'dır. Sıranın kümelerinin değerleri $0, 1, 6, -2$'dir ve $x^-(E) = -5$'tir, dolayısıyla $\delta = 3$'tür. Sınır $\sqrt{3 \cdot 46/2} = \sqrt{69} \approx 8.3$'tür.
3. O zaman $S^- = S^0$'dır ve tam olarak bir en küçük küme vardır.
4. $t \ge \tfrac32$ için. $t = \tfrac32$ için $\{1, 2\}$ kümesinin değeri $-3 + 3 = 0$'dır, yani $\emptyset$ kadar iyidir.
:::

::: answer chk:subm-two
1. $(2, 1)$ vektörüne izin verilir ve toplamı 3'tür. $S = \{1\}$ için $f_1(\{1\}) + f_2(\{2\}) = 2 + 1 = 3$'tür, dolayısıyla hiçbir toplam daha büyük değildir.
2. $x(E)$'nin $P(f)$ üzerindeki maksimumu $f(E)$'dir. Sağ yan en küçük $f(S) + f(E \setminus S)$'dir ve alt modülerlik gereğince en az $f(E) + f(\emptyset) = f(E)$'dir.
3. $x_1 = x_2 = a$ ile $1 \le a \le 2$ ve $3 \le 2a \le 4$ gerekir. Demek ki $\tfrac32 \le a \le 2$ olan bütün $a$'lar koşulları sağlar ve $(2, 2)$ tam sayılıdır.
4. Kesişim teoremi, $f$ ve $h$'nin alt modüler olmasını gerektirir. $g$ süpermodüler olduğu için $h$ fonksiyonu alt modülerdir.
:::

::: answer chk:subm-maximization
1. Sınır $1 - (\tfrac23)^3 = \tfrac{19}{27}$'dir. Demek ki optimum en çok 27'dir.
2. En büyük $k$ elemanı alır, dolayısıyla optimaldir.
3. $f(O) \le f(S_i \cup O)$ eşitsizliği ve ayrıca $f(S_{i+1}) \ge f(S_i)$.
4. Rank $r$'den küçük olduğu sürece bir eleman onu 1 artırır. Demek ki açgözlü seçim bir taban bulur.
:::

::: answer chk:subm-computing
1. Tam sayılarla yuvarlama hatası olmaz, dolayısıyla optimalliğin ispatı kesindir.
2. $f$'yi, değerlerin ortak bir paydasıyla çarpın. En küçük kümeler aynı kalır.
3. 1 numaralı turda değerler 1 ve $-1$'dir. Demek ki $s = z = (1, -2)$, $T = 1$ ve $S = \{1, 2\}$'dir. Test $-1 + 2 < 1$ der ve bu yanlıştır. Yeni sıra 2, 1'dir. 2 numaralı turda değerler $-1$ ve $-1$'dir, dolayısıyla $s = (0, -1)$, $z = (1, -4)$ ve $T = 3$'tür. Şimdi $-3 + 4 < 3$'tür ve algoritma, $x = (\tfrac13, -\tfrac43)$ ile $\{1, 2\}$'yi döndürür.
4. $41/50 = 0.82$'ye ulaşır, sınır ise $0.75$'tir.
:::

## Alıştırmalar

::: solution exr:subm-three-elements
@prop:subm-diminishing önermesinin 3. maddesini kullanın. $f$ ve $A = \emptyset$ için üç eşitsizlik $3 + 2 \ge 4$, $3 + 2 \ge 4$ ve $2 + 2 \ge 3$'tür. $A = \{1\}$, $\{2\}$, $\{3\}$ için $4 + 4 \ge 4 + 3$, $4 + 3 \ge 4 + 2$ ve $4 + 3 \ge 4 + 2$'dir. Demek ki $f$ alt modülerdir. $g$ fonksiyonu değildir: $A = \{3\}$ için $3 + 3 < 5 + 2$'dir.
:::

::: solution exr:subm-concave-size
$\lvert A \rvert = i$ için @prop:subm-diminishing önermesinin 3. maddesi $2g(i + 1) \ge g(i + 2) + g(i)$ der; bu $g(i + 2) - g(i + 1) \le g(i + 1) - g(i)$ demektir. 0'dan $n - 2$'ye kadar her $i$, dışında iki eleman bulunan bir $A$'nın eleman sayısıdır. Demek ki bütün bu eşitsizlikler birlikte, farkların hiçbir zaman büyümediğini söyler.
:::

::: solution exr:subm-two-corners
1, 2 sırası $(a, c - a)$'yı, 2, 1 sırası $(c - b, b)$'yi verir. Politop, $x_1 + x_2 = c$ doğrusu üzerinde bunların arasındaki doğru parçasıdır. Verilen sayılar için $(2, -2)$'den $(-1, 1)$'e gider. İki köşe ancak ve ancak $a + b = c$ ise eşittir ve o zaman $f$ modülerdir.
:::

::: solution exr:subm-extension-size
$\lvert S \rvert$ fonksiyonu, bütün elemanları 1 olan modüler bir fonksiyondur, dolayısıyla genişlemesi $w_1 + \dots + w_n$'dir. $\min(1, \lvert S \rvert)$ için sıranın ilk elemanının ek değeri 1, öbürlerininki 0'dır. İlk elemanın ağırlığı en büyüktür. Demek ki genişleme $\max_e w_e$'dir.
:::

::: solution exr:subm-minimizers
$m$ en küçük değer olsun. O zaman $2m = f(S) + f(T) \ge f(S \cup T) + f(S \cap T) \ge 2m$'dir. Demek ki eşitlik vardır ve sağdaki iki değer de $m$'dir.
:::

::: solution exr:subm-entropy
$S = \emptyset$ için olasılığı 1 olan bir ortak değer vardır, dolayısıyla $H(\emptyset) = 0$'dır. @prop:subm-diminishing önermesinin 3. maddesini ispatlıyoruz. $z$, $A$'daki değişkenlerin ortak değerini, $x$, $X_a$'nın değerini, $y$ de $X_b$'nin değerini göstersin. Olasılıklar için $p(x, y, z)$, $p(x, z)$, $p(y, z)$ ve $p(z)$ yazın. O zaman
$$ H(A + a + b) + H(A) - H(A + a) - H(A + b) = \sum_{p(x,y,z) > 0} p(x, y, z) \log \frac{p(x, z) \, p(y, z)}{p(x, y, z) \, p(z)} . $$
$\log t \le t - 1$ ile bu en çok şudur:
$$ \sum_{p(z) > 0} \sum_{x, y} \frac{p(x, z) \, p(y, z)}{p(z)} - 1 = \sum_{p(z) > 0} \frac{p(z) \, p(z)}{p(z)} - 1 = 0 . $$
:::

::: solution exr:subm-largest-entries
$f(S) = \min(k, \lvert S \rvert)$ olsun. @exr:subm-concave-size gereğince alt modülerdir, çünkü farklar $k$'ye kadar 1, sonra 0'dır. $w$'nin azalan bir sırasında ilk $k$ elemanın ek değeri 1, öbürlerininki 0'dır. Demek ki $\hat f(w) = s_k(w)$'dir; bu, negatif elemanlar için de geçerlidir. @thm:subm-convex gereğince dışbükeydir. $B(f)$'nin köşeleri $\lvert K \rvert = k$ olan $\chi^K$ vektörleridir, dolayısıyla @eq:subm-support $s_k(w) = \max \{w(K) : \lvert K \rvert = k\}$ der.
:::

::: solution exr:subm-uniform
$B(f) = \{x : 0 \le x_e \le 1 \text{, bütün elemanlar için: } e, \ x(E) = r\}$ olduğunu iddia ediyoruz. Sağdaki kümenin bir $x$'i için $x(S) \le \lvert S \rvert$ ve $x(S) \le x(E) = r$'dir, dolayısıyla $x \in B(f)$'dir. Tersine, @eq:subm-box $x_e \le 1$ ve $x_e \ge r - \min(r, n - 1) \ge 0$ verir. Açgözlü algoritma gereğince köşeler $\lvert K \rvert = r$ olan $\chi^K$ vektörleridir. $x^* = (\tfrac{r}{n}, \dots, \tfrac{r}{n})$ noktası $B(f)$'dedir ve her $z \in B(f)$ için $x^* z = r^2/n = \lVert x^* \rVert^2$'dir. Demek ki en küçük normlu nokta odur.
:::

::: solution exr:subm-matroid-base
$B$ bir taban olsun. O zaman $\chi^B(S) = \lvert B \cap S \rvert \le r(S)$ ve $\chi^B(E) = r(E)$'dir, dolayısıyla $\chi^B \in B(r)$'dir. Şimdi $B(r)$'nin bir köşesini alın. Bir sıranın açgözlü vektörüdür. Elemanları 0 ya da 1'dir, çünkü rank en çok 1 artar. Demek ki $\lvert B \rvert = r(E)$ olan bir $B$ kümesi için $\chi^B$'dir ve $\lvert B \rvert = \chi^B(B) \le r(B)$'dir. O hâlde $B$ bağımsızdır ve eleman sayısı bir tabanınki kadardır. Bir politop köşelerinin dışbükey örtüsüdür ve iddia çıkar.
:::

::: solution exr:subm-symmetric
$2f(S) = f(S) + f(E \setminus S) \ge f(E) + f(\emptyset) = 2f(\emptyset)$'dir. Demek ki $\emptyset$ ve $E$ her zaman en küçük kümelerdir. İlginç soru, bir çizgenin en küçük kesiminde olduğu gibi, öbür kümelerin en küçük değeridir (@exr:subm-queyranne).
:::

::: solution exr:subm-pair-order
Tek köşelerin değerleri $6, 5, 8, 5$'tir. $W_1 = \{1\}$ için sayılar, $v = 2, 3, 4$ olmak üzere $f(\{1, v\}) - f(\{v\}) = 0, 2, 4$'tür. Demek ki $v_2 = 2$ ve $f(\{1, 2\}) = 5$'tir. $v = 3$ ve $v = 4$ için sayılar $-3$ ve $3$'tür. Sıra 1, 2, 3, 4'tür. 4'ü içeren ve 3'ü içermeyen kümeler $\{4\}$, $\{1, 4\}$, $\{2, 4\}$ ve $\{1, 2, 4\}$'tür; değerleri $5, 9, 10, 8$'dir ve en küçüğü $\{4\}$'tür.

Bir kesim fonksiyonu için $f(W + v) - f(\{v\}) = f(W) - 2u(W, v)$'dir; burada $u(W, v)$, $W$ ile $v$ arasındaki ayrıtların kapasitesidir. Demek ki en küçük sayı, $W$'ye bağlantısı en güçlü olan köşeye aittir. Bu, Stoer ve Wagner'in algoritmasındaki sıradır ve kontrol, @lem:fcut-last-two lemmasının bir durumudur.
:::

::: solution exr:subm-costs
$O$ optimal bir küme olsun. $O$'nun hiçbir elemanı elenmezse sonunda $O \subseteq S$'dir ve $S$ optimaldir. Aksi hâlde bir $o \in O$'nun elendiği ilk ana bakın. $a_1, \dots, a_l$ ondan önce eklenen elemanlar, $a_{l+1} = o$ ve $S_i = \{a_1, \dots, a_i\}$ olsun. $d_i = \operatorname{opt} - f(S_i)$ koyun. $a_i$ seçildiğinde $O \setminus S_{i-1}$'in bütün elemanları hâlâ oradadır ve hiçbirinin oranı daha büyük değildir. Demek ki
$$ d_{i-1} \le \sum_{e \in O \setminus S_{i-1}} \bigl( f(S_{i-1} + e) - f(S_{i-1}) \bigr) \le \sum_{e \in O} c_e \cdot \frac{f(S_i) - f(S_{i-1})}{c_{a_i}} \le \frac{b}{c_{a_i}} (d_{i-1} - d_i) . $$
O hâlde $d_i \le (1 - c_{a_i}/b) \, d_{i-1} \le e^{-c_{a_i}/b} d_{i-1}$'dir. $o$ elemanı sığmadı, dolayısıyla $a_1, \dots, a_{l+1}$'in maliyetlerinin toplamı $b$'den büyüktür. Bu $d_{l+1} \le e^{-1} \operatorname{opt}$ verir, dolayısıyla $f(S_l + o) \ge (1 - \tfrac1e) \operatorname{opt}$'tur. Ama $f(S_l + o) \le f(S_l) + f(\{o\})$'dur. İki sayıdan biri toplamın en az yarısıdır ve döndürülen küme en az ikisi kadar iyidir.

Tek eleman gereklidir: $f$, maliyetleri 1 ve $b$ olan iki eleman için 2 ve $b$ değerlerini alan modüler bir fonksiyon olsun; burada $b > 2$'dir. Birincisinin oranı daha büyüktür ve sonra ikincisi sığmaz. Son karşılaştırma olmadan sonuç 2'dir, optimum ise $b$'dir.
:::

::: hint exr:subm-lattice
$S$ ve $T$'nin en iyi bölüntülerini bir araya getirin. İki küme kesişiyor ve hiçbiri öbürünü içermiyorsa yerlerine birleşimlerini ve kesişimlerini koyun. Sonunda en büyük kümeler neyi örter?
:::

::: solution exr:subm-lattice
*Madde 1.* $S$ ve $T$, ayrık $S_i$ ve $T_j$ üyelerinin birleşimleri olsun. Boş olmayan $S_i \cap T_j$ kümeleri üyedir, ayrıktır ve birleşimleri $S \cap T$'dir. $S \cup T$ için bütün $S_i$ ve $T_j$'leri alın. Kümelerden ikisinin ortak bir elemanı olduğu sürece yerlerine, bir üye olan birleşimlerini koyun. Sonunda birleşimi $S \cup T$ olan ayrık üyelerimiz olur. Demek ki $\mathcal{L}$ kapalıdır.

Şimdi bölüntüler $g(S)$ ve $g(T)$ için en iyileri olsun ve bütün kümeleri bir listeye koyun. Değerlerinin toplamı $g(S) + g(T)$'dir. $S \cap T$'nin her elemanı listenin iki kümesinde, $S \cup T$'nin öbür her elemanı bir kümesindedir. Listenin $A$ ve $B$ kümelerinin ortak bir elemanı varsa ve hiçbiri öbürünü içermiyorsa yerlerine $A \cup B$ ve $A \cap B$'yi koyun. Bu hiçbir sayımı değiştirmez ve değerlerin toplamı büyümez. Bütün $\lvert A \rvert^2$'lerin toplamı büyür ve sonlu sayıda liste vardır, dolayısıyla bu durur. O zaman listenin herhangi iki kümesi ya ayrıktır ya da biri öbürünü içerir.

Listenin maksimal kümelerini alın; bir küme iki kez geçiyorsa yalnızca bir kopyasını alın. Ayrıktırlar ve birleşimleri $S \cup T$'dir. Listenin öbür kümeleri $S \cap T$'nin her elemanını bir kez örter ve başka hiçbir şeyi örtmez. Demek ki $S \cap T$'nin bir bölüntüsüdürler. O hâlde $g(S \cup T) + g(S \cap T) \le g(S) + g(T)$'dir.

*Madde 2.* $V(F)$, $F$'deki ayrıtların uçlarının kümesi olsun; o zaman $f(F) = \lvert V(F) \rvert - 1$'dir. Ortak bir ayrıtı olan $F$ ve $F'$ kümeleri $V(F \cap F') \subseteq V(F) \cap V(F')$ koşulunu sağlar, dolayısıyla eşitsizlik onlar için geçerlidir. Bir bölüntünün bir $F_i$ parçasının rankı, çizgenin matroidinde en çok $\lvert V(F_i) \rvert - 1$'dir. Demek ki $F$'nin bir bölüntüsünün toplamı en az rankların toplamı kadardır, bu da en az $r(F)$'dir. Bileşenlerin ayrıt kümelerine bölüntünün toplamı $r(F)$'dir. O hâlde $g$, çizgenin matroidinin rank fonksiyonudur.
:::

::: solution exr:subm-random-quarter
*Madde 1.* $A$'nın elemanlarını $a_1, \dots, a_m$ olarak sıralayın ve $A_i$ ilk $i$ elemanın kümesi olsun. $A(p)$'yi bu sırayla kurun. $a_i$, $A(p)$'deyse $A_{i-1}$'in bir alt kümesine eklenir, dolayısıyla ek değeri en az $h(A_i) - h(A_{i-1})$'dir. Bu, $p$ olasılıkla olur. Demek ki $h(A(p)) - h(\emptyset)$'nin ortalaması en az $\sum_i p \, (h(A_i) - h(A_{i-1})) = p \, (h(A) - h(\emptyset))$'dir.

*Madde 2.* $O$ değeri en büyük olan bir küme olsun. $X = R \cap O$ ve $Y = R \setminus O$ kümeleri bağımsızdır. Sabit bir $Y$ için madde 1'i, $O$'nun alt kümeleri üzerinde $h(X) = f(X \cup Y)$'ye uygulayın. $f \ge 0$ olduğundan ortalama en az $\tfrac12 f(Y) + \tfrac12 f(O \cup Y) \ge \tfrac12 f(O \cup Y)$'dir. Şimdi madde 1'i, $E \setminus O$'nun alt kümeleri üzerinde $h(Y) = f(O \cup Y)$'ye uygulayın. $f(O \cup Y)$'nin ortalaması en az $\tfrac12 f(O) + \tfrac12 f(E) \ge \tfrac12 f(O)$'dur. Birlikte bu, $\tfrac14 f(O)$ verir.

$a$'dan $b$'ye bir yay için $a \in S$ ve $b \notin S$ ise $f(S) = 1$, aksi hâlde $f(S) = 0$ olsun. Bu alt modülerdir, maksimum 1'dir ve ortalama $\tfrac14$'tür.
:::

::: hint exr:subm-orientation
Her ayrıt uçlarından birine bir birim göndersin ve @prop:flw-circulation önermesini kullanın.
:::

::: solution exr:subm-orientation
Ayrıtlar yönlendirilmişse her yay bir köşeye girer, dolayısıyla $d(V) = \lvert E \rvert$'dir. İki ucu da $U$'da olan her ayrıt $U$'nun bir köşesine girer, dolayısıyla $d(U) \ge \lvert E[U] \rvert$'dir.

Tersine, her ayrıt ve her köşe için bir düğümü ve her ayrıttan uçlarının her birine kapasitesi 1 olan bir yayı bulunan bir yönlü çizge kurun. Her ayrıta $-1$ talebini, her $v$ köşesine $d(v)$ talebini verin. Bütün taleplerin toplamı 0'dır. @prop:flw-circulation gereğince, bütün $U \subseteq V$ ve $F \subseteq E$ için $d(U) - \lvert F \rvert$ sayısı en çok $E \setminus F$'den $U$'ya giden yayların sayısı kadarsa tam sayılı bir dolaşım vardır. $k(U)$, en az bir ucu $U$'da olan ayrıtların sayısı olsun. Bunların her biri ya $F$'dedir ya da $E \setminus F$'den $U$'ya bir yayı vardır. Demek ki $\lvert F \rvert$ artı bu yayların sayısı en az $k(U)$'dur ve $d(U) \le k(U)$ olduğunu bilmek yeter. Ama $k(U) = \lvert E \rvert - \lvert E[V \setminus U] \rvert$ ve $d(U) = \lvert E \rvert - d(V \setminus U)$'dur, dolayısıyla bu, $V \setminus U$ için olan koşuldur. Dolaşım her ayrıttan uçlarından birine bir birim gönderir. Ayrıt bu uca girsin.

$k$ bir kapsama fonksiyonudur, dolayısıyla alt modülerdir. Koşullar $d(U) \le k(U)$ ve $d(V) = k(V)$'dir. Demek ki $d$ vektörleri $B(k)$'nin tam sayı noktalarıdır.
:::

::: hint exr:subm-queyranne
Madde 2'de iki durum vardır. $v_{i-1} \in X$ ise tümevarımı $W_{i-1} \setminus X$ ve $v_i$ köşesi için, sonra da $v_i$'nin seçimini kullanın.
:::

::: solution exr:subm-queyranne
*Madde 1.* $h(S, T') - h(S, T) = \bigl( f(T') - f(T) \bigr) - \bigl( f(S \cup T') - f(S \cup T) \bigr)$'dir. Aynı elemanlar $T$'ye ve daha büyük olan $S \cup T$ kümesine eklenir. Demek ki fark en az 0'dır. Sıra, $h(W_{i-1}, \{v\})$'si en büyük olan bir $v$ alır.

*Madde 2.* $X = \emptyset$ için iki yan eşittir. $i = 1$ durumu budur. $i \ge 2$ olsun ve iddianın $i - 1$ için geçerli olduğunu varsayın.

*$v_{i-1} \notin X$ durumu.* O zaman $X \subseteq W_{i-2}$'dir ve $i - 1$ için iddia $f(W_{i-1}) + f(\{u\}) \le f(W_{i-1} \setminus X) + f(X + u)$ der. $v_i$'nin $W_{i-1} \setminus X$ için ek değeri en az $W_{i-1}$ için olan kadardır, dolayısıyla $f(W_i) - f(W_{i-1}) \le f(W_i \setminus X) - f(W_{i-1} \setminus X)$'dir. İki eşitsizliği toplayın.

*$v_{i-1} \in X$ durumu.* O zaman $X' = W_{i-1} \setminus X$, $W_{i-2}$'nin bir alt kümesidir. $i - 1$, $X'$ ve $v_i$ için iddia şunu söyler:
$$ f(W_{i-1}) + f(\{v_i\}) \le f(X) + f(W_i \setminus X) . $$
$v_i$'nin seçimi gereğince $f(W_i) + f(\{u\}) \le f(W_{i-1} + u) + f(\{v_i\})$'dir. $u$'nun ek değeri $X$'ten $W_{i-1}$'e geçerken düşer, dolayısıyla $f(W_{i-1} + u) \le f(W_{i-1}) + f(X + u) - f(X)$'tir. Üç eşitsizlik birlikte iddiayı verir.

*Madde 3.* $i = n - 1$ ve $u = v_n$ alın. O zaman $W_{n-1}$, $\{v_n\}$'nin tümleyeni ve $W_{n-1} \setminus X$, $X + v_n$'nin tümleyenidir. $f$ simetrik olduğundan iddia, bütün $X \subseteq W_{n-2}$ için $2f(\{v_n\}) \le 2f(X + v_n)$ demektir. Bu $X + v_n$'ler, $v_n$'yi içeren ve $v_{n-1}$'i içermeyen bütün kümelerdir.

Algoritma sırayı bulur ve $f(\{v_n\})$'yi not eder. $v_{n-1}$ ile $v_n$'yi ayıran kümeler arasında en iyi değer budur, çünkü bir küme ile tümleyeninin değeri aynıdır. Öbür kümeler için iki elemanı bir elemanda birleştirebiliriz. Yeni fonksiyon yine simetrik ve alt modülerdir. Bir eleman kalana kadar bunu yineleyin ve not edilen en küçük değeri döndürün. $m$ elemanın bir sırası $O(m^2)$ soru gerektirir ve $n - 1$ sıra vardır, dolayısıyla $O(n^3)$ soru yeter.

*Madde 4.* Bir çizgenin kesim fonksiyonu için bu, @exr:subm-pair-order gereğince @thm:fcut-stoer-wagner teoreminin algoritmasıdır. Orada $u(W, v)$ sayısı soru sorulmadan güncel tutulur, dolayısıyla her sıra daha az adım gerektirir.
:::

::: solution exr:subm-random-cuts
`TestMinimizeTable`, her büyüklükten bir çizge için aşağıdaki tabloyu verir. En küçük kümenin eleman sayısı dördüncü satırdadır.

| $n$ | 10 | 20 | 40 | 80 |
| --- | --- | --- | --- | --- |
| Ayrıtlar | 16 | 45 | 83 | 158 |
| En küçük değer | $-1$ | $-23$ | $-91$ | $-69$ |
| Kümenin eleman sayısı | 1 | 19 | 33 | 50 |
| Turlar | 9 | 28 | 49 | 193 |
| Sorular | 90 | 560 | 1960 | 15 440 |

Karşılaştırma için Kısım 9.1'deki gibi bir ağ kurun. Elemanı $m_v < 0$ olan bir $v$ köşesi, kapasitesi $-m_v$ olan $(s, v)$ yayını, $m_v > 0$ olan bir köşe ise kapasitesi $m_v$ olan $(v, t)$ yayını alır. Her ayrıt iki yay verir. $s$'nin tarafında $S$ köşeleri olan bir kesimin kapasitesi, $f(S)$ eksi bütün negatif elemanların toplamıdır. Değerler bütün durumlarda eşittir. Turların sayısı @prop:subm-rounds önermesinin sınırının çok altındadır.
:::

::: solution exr:subm-lean-forms
Soldan sağa, eşitsizliği $A + e$ ve $B$ için kullanın. Sağdan sola, $S \setminus T$'nin elemanlarını birer birer $S \cap T$'ye ve $T$'ye ekleyin. Tümevarım, $T$'nin dışındaki elemanlardan oluşan bir $D$ kümesi üzerindendir.

```lean
import Mathlib

/-- The inequality for two sets and the falling extra value say the same. -/
theorem submodular_iff_extra {α : Type*} [DecidableEq α] (f : Finset α → ℝ) :
    (∀ S T, f (S ∪ T) + f (S ∩ T) ≤ f S + f T) ↔
      ∀ A B, A ⊆ B → ∀ e ∉ B, f (insert e B) - f B ≤ f (insert e A) - f A := by
  constructor
  · intro h A B hAB e he
    have h₁ := h (insert e A) B
    rw [Finset.insert_union, Finset.union_eq_right.mpr hAB,
      Finset.insert_inter_of_notMem he, Finset.inter_eq_left.mpr hAB] at h₁
    linarith
  · intro h S T
    have step : ∀ D : Finset α, Disjoint D T →
        f (T ∪ D) - f T ≤ f (S ∩ T ∪ D) - f (S ∩ T) := by
      intro D
      induction D using Finset.induction_on with
      | empty => simp
      | insert e D he ih =>
        intro hD
        rw [Finset.disjoint_insert_left] at hD
        have h₁ := ih hD.2
        have h₂ := h (S ∩ T ∪ D) (T ∪ D)
          (Finset.union_subset_union_left Finset.inter_subset_right) e
          (by simp [hD.1, he])
        rw [Finset.union_insert, Finset.union_insert]
        linarith
    have h₃ := step (S \ T) Finset.sdiff_disjoint
    have hU : T ∪ S \ T = S ∪ T := by
      rw [Finset.union_sdiff_self_eq_union, Finset.union_comm]
    have hS : S ∩ T ∪ S \ T = S := by
      rw [Finset.union_comm, Finset.sdiff_union_inter]
    rw [hU, hS] at h₃
    linarith
```
:::
