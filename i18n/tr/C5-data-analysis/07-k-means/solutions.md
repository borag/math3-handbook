---
title: "Çözümler"
source: content/C5-data-analysis/07-k-means/solutions.md
source_hash: "df4bf53f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:kmc-opening
1. $S(4, 2) = 7$. Bölüntüler $\{a\}, \{b, c, d\}$; $\{b\}, \{a, c, d\}$; $\{c\}, \{a, b, d\}$; $\{d\}, \{a, b, c\}$; $\{a, b\}, \{c, d\}$; $\{a, c\}, \{b, d\}$ ve $\{a, d\}, \{b, c\}$'dir.
2. Evet. İkisi de ilk iki noktayı bir araya, sonraki ikisini bir araya, son noktayı ise kendi başına bir kümeye koyar. Yalnızca kümelerin adları farklıdır.
3. En iyi eşleştirme büyük kümeyi Adelie kuşlarına, ötekini Gentoo kuşlarına verir. 68 Chinstrap kuşunun kendi kümesi yoktur, dolayısıyla 68 kuş yanlış yerleştirilmiştir.
:::

::: answer chk:kmc-problem
1. $\{0, 1\}$'in ortalaması $\frac12$'dir, dolayısıyla $W = \frac14 + \frac14 = \frac12$'dir ve $\{5\}$ 0 ekler. @eq:kmc-pairs gereğince $\{0, 1\}$'in sıralı ikililerinde uzaklıkların kareleri 1 ve 1'dir, dolayısıyla $W = \frac{1}{2 \cdot 2} \cdot 2 = \frac12$'dir.
2. $v$ ile öteleme her ortalamayı $v$ ile öteler, dolayısıyla her $x_i - \bar x_C$ farkı aynı kalır. Bir $a$ çarpanı her ortalamayı $a$ ile çarpar, dolayısıyla her fark $a$ ile, her normun karesi $a^2$ ile çarpılır.
3. $m_1$ ile $m_2$'nin orta dikmesi $x = 1$ doğrusudur. Demek ki $V_1$, $x \le 1$ yarı düzlemi, $V_2$ de $x \ge 1$ yarı düzlemidir. $(1, 5)$ noktası iki hücrede de bulunur ve Voronoi bölüntüsü onu indisi en küçük olan kümeye, $C_1$'e koyar.
:::

::: answer chk:kmc-lloyd
1. 4 ve 6, 0'dan çok 1'e yakın olduğundan atama adımı $\{0\}$ ve $\{1, 4, 6\}$ verir. Güncelleme adımı merkezleri 0'a ve $\frac{11}{3}$'e taşır. O zaman $W = 0 + \frac{64 + 1 + 49}{9} = \frac{114}{9}$'dur.
2. Kural olmasaydı iki merkeze aynı uzaklıktaki bir nokta hiçbir kazanç olmadan etiketini değiştirebilirdi. O zaman $W$ aynı kalırken etiketler değişir ve bir etiketleme geri gelebilirdi; dolayısıyla hiçbir etiketlemenin iki kez ortaya çıkmadığının ispatı geçersiz olurdu.
3. Hayır. Boş bir kümenin merkezi, $M$'nin yakınında $\varphi$'ye hiçbir şey eklemez, dolayısıyla $\varphi$ değişmeden her yönde biraz hareket edebilir. Demek ki $M$'ye yakın bir $M' \ne M$ için $\varphi(M') = \varphi(M)$'dir.
:::

::: answer chk:kmc-plusplus
1. En yakın merkeze uzaklıkların kareleri 1 noktası için 1, 4 noktası için 16, 9 noktası için 1'dir ve toplamları 18'dir. Demek ki olasılıklar $\frac{1}{18}$, $\frac{16}{18}$ ve $\frac{1}{18}$'dir. 0 ve 10 merkezlerinin olasılığı 0'dır.
2. Tohumlar, Lloyd algoritmasının ilk bölüntüsünü tohumların $\varphi$ maliyetiyle verir. @thm:kmc-lloyd-terminates teoreminin 1. maddesi gereğince maliyet bundan sonra hiçbir zaman yükselmez, dolayısıyla son maliyetin beklenen değeri de en çok $8 (\ln k + 2) W_k$'dir.
3. $\{0, \dots, 0, 1, \dots, 1\}, \{L\}$ bölüntüsü için $W = 2m \cdot \frac14 = \frac{m}{2}$'dir. $L$ noktasını başka noktalarla bir araya koyan herhangi bir bölüntünün maliyeti, büyük $L$ için $\frac{m}{2}$'den fazladır. Demek ki $W_2 = \frac{m}{2}$'dir. $2m + 1$ noktadan düzgün dağılımlı iki tohumun ikisi de $L$'yi $\frac{2m}{2m + 1} \cdot \frac{2m - 1}{2m} = \frac{2m - 1}{2m + 1}$ olasılığıyla kaçırır. O zaman iki tohum da $[0, 1]$ içindedir ve $L$ noktasının tek başına maliyeti en az $(L - 1)^2$'dir. Demek ki $W_2$'ye oran en az $2 (L - 1)^2 / m$'dir ve bu sınırsız büyür.
:::

::: answer chk:kmc-hierarchical
1. Tek bağlantı 0 ile 1'i 1 yüksekliğinde, sonra $\{0, 1\}$ ile 3'ü 2 yüksekliğinde, sonra da 7 noktasını 4 yüksekliğinde birleştirir. Tam bağlantı 0 ile 1'i 1 yüksekliğinde birleştirir. O zaman $d(\{0, 1\}, 3) = 3$ ve $d(3, 7) = 4$'tür; dolayısıyla $\{0, 1\}$ ile 3'ü 3 yüksekliğinde, sonra 7 noktasını $\max(7, 6, 4) = 7$ yüksekliğinde birleştirir.
2. @prop:kmc-ward gereğince benzemezlik $\frac{2 \cdot 3}{5} \cdot 25 = 30$'dur.
3. Son birleştirmenin yüksekliği en büyüktür ve @thm:kmc-single-mst gereğince bu, en küçük kapsayan ağacın en uzun ayrıtının uzunluğudur.
:::

::: answer chk:kmc-validity
1. $s = \frac{3 - 2}{3} = \frac13$.
2. Bir bölüntünün her kümesi ötekinin her kümesiyle tek bir noktada kesişir, dolayısıyla $I = 0$'dır. İki bölüntünün de iki noktalı iki kümesi vardır, dolayısıyla $R = K = 2$'dir. $\binom{4}{2} = 6$ ile beklenen değer $E = \frac{4}{6} = \frac23$'tür. Demek ki $\operatorname{ARI} = \frac{0 - 2/3}{2 - 2/3} = -\frac12$'dir.
3. $W_k$ noktaların $n$ sayısına, verinin aralığına ve boyuta bağlıdır ve hiçbir basit formül onun kümesiz verilerdeki değerini vermez. Aynı $n$ ve aynı kutuyla düzgün dağılımlı noktalardan oluşan bir referans kümesi bütün bu özellikleri taşır; dolayısıyla onun $\log W_k$'si karşılaştırma için doğru değerdir.
:::

::: answer chk:kmc-limits
1. Bütün uzaklıkları $\alpha > 0$ ile çarpmak sıralarını korur. Tek bağlantı yalnızca ayrıtların sırasına bakar, dolayısıyla aynı birleştirmeleri aynı sırayla yapar ve $k$ kümede durmak aynı bölüntüyü verir.
2. Hayır. Optimal bir bölüntü için @prop:kmc-voronoi önermesinin 2. maddesi, eşitlikler dışında, her kümenin kendi ortalamasının Voronoi hücresinde bulunduğunu söyler. Hücreler dışbükeydir, dolayısıyla bir kümenin dışbükey örtüsü hücresinde bulunur. İki hücre yalnızca orta dikmelerinde kesişir, dolayısıyla iki dışbükey örtü yalnızca orada birbirine değebilir ve örtüler örtüşmez. Aynısı Lloyd algoritmasının her duruşu için geçerlidir.
3. $n \ge 2$ ile, 1'den $n$'ye kadar her $j$ için $j$ kümeli bölüntüler vardır. Sabit $k$'li bir fonksiyon yalnızca en çok $k$ kümeye ya da tam olarak $k$ kümeye bölüntüler verir. Demek ki $k < n$ iken $n$ tek noktaya bölüntüyü, $k > 1$ iken bir kümeli bölüntüyü kaçırır.
:::

## Alıştırmalar

::: solution exr:kmc-lloyd-hand
Birinci atama adımı, $\lVert C - A \rVert = 2 < \sqrt 8$ olduğundan $C$'yi $A$ ile, $D$, $E$ ve $F$'yi $B$ ile bir araya koyar. Güncelleme adımı, ortalamaları $(0, 1)$ ve $(5.5, 1)$ olan $\{A, C\}$ ve $\{B, D, E, F\}$ kümelerini ve $W = 2 + 23 = 25$'i verir.

Sonraki atama adımı, uzaklığının karesi $(0, 1)$'e 5, $(5.5, 1)$'e 13.25 olan $B$'yi taşır. Güncelleme adımı, ortalamaları $(\frac23, \frac23)$ ve $(\frac{20}{3}, \frac43)$ olan $\{A, B, C\}$ ve $\{D, E, F\}$'yi ve $W = \frac{16}{3} + \frac{16}{3} = \frac{32}{3}$'ü verir. Üçüncü atama adımı hiçbir etiketi değiştirmez, dolayısıyla algoritma iki güncelleme adımından sonra durur.
:::

::: solution exr:kmc-wcss-hand
$\{1, 2, 3\}$ kümesinin ortalaması 2 ve $W = 2$'dir. $\{7, 8\}$ kümesi için $W = \frac12$, $\{12\}$ için $W = 0$'dır. Demek ki birinci bölüntü için $W = 2.5$'tir. $\{7, 8, 12\}$ kümesinin ortalaması 9 ve $W = 4 + 1 + 9 = 14$'tür, dolayısıyla ikinci bölüntü için $W = 16$'dır. @eq:kmc-pairs gereğince, $\{7, 8, 12\}$ içindeki çiftlerin uzaklıklarının 1, 25 ve 16 olan kareleri $W = \frac{2 \cdot 42}{2 \cdot 3} = 14$ verir.
:::

::: solution exr:kmc-silhouette-hand
3 noktası için $a = \frac{2 + 1}{2} = 1.5$ ve $b = \frac{4 + 5}{2} = 4.5$'tir, dolayısıyla $s = \frac{3}{4.5} = \frac23$'tür. 7 noktası için $a = 1$ ve $b = \frac{6 + 5 + 4}{3} = 5$'tir, dolayısıyla $s = \frac45$'tir.
:::

::: solution exr:kmc-mean-gradient
Her $\lVert y_i - c \rVert^2 = (y_i - c)^{\mathsf T} (y_i - c)$ teriminin $c$'ye göre gradyanı $2 (c - y_i)$'dir. Demek ki $\nabla f(c) = 2 \sum_i (c - y_i) = 2 m (c - \bar y)$'dir ve Hesse matrisi $2 m I$'dır. Hesse matrisi pozitif tanımlıdır, dolayısıyla $f$ kesin dışbükeydir ve tek kritik noktası $c = \bar y$ onun tek minimumudur. $f$ derecesi 2 olan bir polinom olduğundan $\bar y$'deki Taylor açılımı kesindir: $f(c) = f(\bar y) + 0 + \frac12 (c - \bar y)^{\mathsf T} (2 m I) (c - \bar y) = f(\bar y) + m \lVert c - \bar y \rVert^2$. Bu @eq:kmc-mean eşitliğidir.
:::

::: solution exr:kmc-move-point
1. $A' = A \setminus \{x\}$'in ortalaması $\bar a'$ olsun. O zaman $\bar a' - x = \frac{a \bar a - x}{a - 1} - x = \frac{a}{a - 1} (\bar a - x)$'tir. $A'$ ve $\{x\}$ için @prop:kmc-ward gereğince
$$ W(A) - W(A') = \frac{a - 1}{a} \lVert \bar a' - x \rVert^2 = \frac{a}{a - 1} \lVert x - \bar a \rVert^2 . $$
$B$ ve $\{x\}$ için @prop:kmc-ward gereğince $W(B \cup \{x\}) - W(B) = \frac{b}{b + 1} \lVert x - \bar b \rVert^2$'dir. $W$'deki değişim, ikinci değer eksi birinci değerdir.
2. Taşıma $A'$'yı boş bırakmaz, dolayısıyla yeni bölüntünün küme sayısı aynıdır. Optimal bir bölüntüde değişim en az 0'dır, dolayısıyla $x \ne \bar a$ olduğunda
$$ \lVert x - \bar b \rVert^2 \ge \frac{b}{b + 1} \lVert x - \bar b \rVert^2 \ge \frac{a}{a - 1} \lVert x - \bar a \rVert^2 > \lVert x - \bar a \rVert^2 $$
olur. Demek ki nokta kendi ortalamasına, başka herhangi bir ortalamadan kesin olarak daha yakındır.
:::

::: solution exr:kmc-ward-pairs
@eq:kmc-pairs gereğince $2 (a + b) W(A \cup B)$, $A \cup B$'nin sıralı ikilileri üzerinden uzaklıkların kareleri toplamıdır. $A$'nın içindeki ikililer $2 a W(A)$, $B$'nin içindekiler $2 b W(B)$ verir; aradaki ikililer ise $P = \sum_{i \in A} \sum_{l \in B} \lVert x_i - x_l \rVert^2$'nin iki katını verir. Sabit bir $l \in B$ için $c = x_l$ ile @eq:kmc-mean, $\sum_{i \in A} \lVert x_i - x_l \rVert^2 = W(A) + a \lVert \bar a - x_l \rVert^2$ verir. $l$ üzerinden toplayın ve @eq:kmc-mean eşitliğini $c = \bar a$ ile $B$'nin noktalarına yeniden uygulayın:
$$ P = b W(A) + a \bigl( W(B) + b \lVert \bar b - \bar a \rVert^2 \bigr) . $$
Demek ki $(a + b) W(A \cup B) = a W(A) + b W(B) + P = (a + b) \bigl( W(A) + W(B) \bigr) + a b \lVert \bar a - \bar b \rVert^2$'dir. $a + b$ ile bölün.
:::

::: solution exr:kmc-ari-self
$\mathcal{V} = \mathcal{U}$ için tablo köşegendir, dolayısıyla $I = R = K$'dir. O zaman $R - E$ payı $\frac12 (R + R) - E$ paydasına eşittir ve $\operatorname{ARI} = 1$'dir; payda 0 olduğunda da uzlaşım gereği böyledir.

Karşıtı için $N = \binom{n}{2}$ yazın. $R, K \le N$ olduğundan $\frac12 (R + K) \ge \sqrt{R K} \ge R K / N = E$'dir. Eşitlik $R = K$ ve $R \in \{0, N\}$ olmasını gerektirir, dolayısıyla payda yalnızca iki bölüntü de tek tek noktalardan oluştuğunda ya da ikisi de bir küme olduğunda 0'dır. Bu durumlarda $\mathcal{U} = \mathcal{V}$'dir. Öteki durumlarda $\operatorname{ARI} = 1$, $I = \frac12 (R + K)$ demektir. $I \le R$ ve $I \le K$ ile bu $I = R = K$ verir. Şimdi $\binom{x + y}{2} = \binom{x}{2} + \binom{y}{2} + x y$'dir, dolayısıyla $\sum_b \binom{n_{ab}}{2} \le \binom{u_a}{2}$'dir ve eşitlik yalnızca bir $n_{ab}$, $u_a$'ya eşitse sağlanır. Demek ki $I = R$, her $U_a$'nın bir $V_b$'nin içinde bulunduğu, $I = K$ ise her $V_b$'nin bir $U_a$'nın içinde bulunduğu anlamına gelir. Sonuç olarak $\mathcal{U} = \mathcal{V}$'dir.
:::

::: solution exr:kmc-lloyd-ties
1. $W(\mathcal{C}^t)$ maliyeti yalnızca bölüntüye bağlıdır ve etiketler değiştikçe kesin olarak düşer. Demek ki hiçbir bölüntü iki kez ortaya çıkmaz ve adımların sayısı en çok, boş olmayan en çok $k$ kümeye bölüntülerin sayısı, yani $\sum_{j=1}^{k} S(n, j)$ kadardır.
2. 0 noktası 1'e daha yakındır, 3 noktası 3 merkezidir ve 2 noktasının iki merkeze de uzaklığı 1'dir. Demek ki 2 noktası etiketini korur ve $\{0, 2\}, \{3\}$ bölüntüsünün ortalamaları yine 1 ve 3'tür. Şimdi $\varphi(1, 3) = 1 + 1 + 0 = 2$'dir ve $0 < \varepsilon < 1$ için
$$ \varphi(1, 3 - \varepsilon) = 1 + (1 - \varepsilon)^2 + \varepsilon^2 = 2 - 2 \varepsilon + 2 \varepsilon^2 < 2 . $$
2 noktasının iki en yakın merkezi vardır, dolayısıyla 3. maddenin varsayımı sağlanmaz.
3. 1 ve $3 - \varepsilon$'dan başlayınca 2 noktası ikinci merkeze katılır. Ortalamalar 0 ve 2.5 olur ve sonraki atama adımı hiçbir etiketi değiştirmez. Algoritma $\{0\}, \{2, 3\}$'te $W = \frac12$ ile, yani $W_2$ optimumunda durur.
:::

::: solution exr:kmc-first-centre-median
1. Üçgen eşitsizliği gereğince $\lVert x_i - x_a \rVert \le \lVert x_i - c^* \rVert + \lVert c^* - x_a \rVert$'dır. $a \in A$ üzerinden ortalama alın ve $i \in A$ üzerinden toplayın:
$$ \frac{1}{|A|} \sum_{a \in A} \sum_{i \in A} \lVert x_i - x_a \rVert \le \sum_{i \in A} \lVert x_i - c^* \rVert + \sum_{a \in A} \lVert c^* - x_a \rVert = 2 \sum_{i \in A} \lVert x_i - c^* \rVert . $$
2. $k = 1$ ile tohumlama düzgün dağılımla bir nokta seçer. Bütün noktaların kümesi için @lem:kmc-first-centre gereğince $E \, \varphi(M) = 2 W(\{1, \dots, n\}) = 2 W_1$'dir. Birinci atama adımı bütün noktaları bir kümeye koyar ve güncelleme adımı merkezi, maliyeti $W_1$ olan ortalamaya taşır.
:::

::: solution exr:kmc-single-spacing
$e_1, \dots, e_{n-1}$, @thm:kmc-single-mst teoreminin ispatındaki gibi, $F_{n-1}$ en küçük kapsayan ağacının artan sırada ayrıtları olsun. $\Gamma$, $F_{n-k} = \{e_1, \dots, e_{n-k}\}$'nin bileşenleri, yani tek bağlantının $k$ kümesi olsun. İspat, $e_{n-k+1}$'in $F_{n-k}$'nin iki bileşeni arasındaki en kısa ayrıt olduğunu gösterir. Demek ki $\Gamma$'nın ayrılma uzaklığı, $F_{n-1}$'in en uzun $(k - 1)$'inci ayrıtı olan $e_{n-k+1}$'in uzunluğudur.

$\Gamma' \ne \Gamma$, boş olmayan $k$ kümeye başka bir bölüntü olsun. $\Gamma$'nın her kümesi $\Gamma'$'nün bir kümesinin içinde bulunsaydı $\Gamma$, $\Gamma'$'nün bir inceltmesi olurdu ve küme sayıları aynı olduğundan $\Gamma = \Gamma'$ olurdu. Demek ki $\Gamma$'nın bir kümesi $\Gamma'$'nün iki kümesiyle kesişir. Bu küme, ayrıtları $F_{n-k}$'den gelen bir ağaçtır ve ayrıtlarından biri $\Gamma'$'nün iki kümesini birleştirir. Bu ayrıt $e_{n-k+1}$'den kısadır, dolayısıyla $\Gamma'$'nün ayrılma uzaklığı $\Gamma$'nınkinden küçüktür. Kleinberg ve Tardos bu argümanı kullanır [@kleinberg2006].
:::

::: solution exr:kmc-lance-williams
1. $s = d(A, C)$ ve $t = d(B, C)$ yazın. Tam bağlantı: $A \cup B$ ile $C$ arasındaki ikililer, $A$ ile $C$ arasındakiler ve $B$ ile $C$ arasındakilerdir, dolayısıyla $d(A \cup B, C) = \max(s, t) = \frac12 s + \frac12 t + \frac12 \lvert s - t \rvert$'dir. Ortalama bağlantı: $A \cup B$ ile $C$ arasındaki ikililer üzerinden toplam $a c \, s + b c \, t$'dir ve $(a + b) c$ ikili vardır. Demek ki $d(A \cup B, C) = \frac{a s + b t}{a + b}$'dir.
2. $m$, $A \cup B$'nin ortalaması olsun. @thm:kmc-lance-williams teoreminin ispatı şunu verir:
$$ \lVert m - \bar c \rVert^2 = \frac{a}{a + b} \lVert \bar a - \bar c \rVert^2 + \frac{b}{a + b} \lVert \bar b - \bar c \rVert^2 - \frac{ab}{(a + b)^2} \lVert \bar a - \bar b \rVert^2 , $$
bu, verilen katsayılarla @eq:kmc-lance-williams eşitliğidir.
3. Üç ikilinin hepsinde $d = 1$'dir, dolayısıyla ilk birleştirme 1 yüksekliğindedir; diyelim ki $A$ ile $B$ birleşsin. 2. madde gereğince $A \cup B$ ile $C$'nin benzemezliği $\frac12 + \frac12 - \frac14 = \frac34$'tür; bu, üçgenin yüksekliğinin karesidir. Demek ki ikinci birleştirme birinciden alçaktır ve yükseklikler, yükseklikleri artan bir ağaç olarak çizilemez.
:::

::: solution exr:kmc-plusplus
Örtülmemiş kümeler üzerinden $W(U) = \sum_{A \subseteq U} W(A)$, $\varphi = \varphi_C(M) + \varphi_U(M)$ ve $\varphi_A = \varphi_A(M)$ yazın. Merkez eklemek bir maliyeti hiçbir zaman yükseltmediğinden, aşağıdaki bütün maliyetler en çok $M$ için olan değerleri kadardır.

$t = 0$ için iddia $\varphi \le \varphi_C + 8 W(U) + \varphi_U$ olur ve bu doğrudur. $t = u = 1$ için yeni merkez örtülmemiş kümede $\varphi_U / \varphi$ olasılığıyla bulunur ve o zaman @lem:kmc-uncovered-cluster beklenen maliyeti $\varphi_C + 8 W(U)$ ile sınırlar. Değilse maliyet en çok $\varphi$'dir. Demek ki beklenen maliyet en çok $\varphi_C + 8 W(U) + \frac{\varphi_C}{\varphi} \varphi \le 2 \bigl( \varphi_C + 8 W(U) \bigr)$'dir ve $1 + H_1 = 2$'dir.

Tümevarım adımı için iddiayı $(t - 1, u)$ ve $(t - 1, u - 1)$ için varsayın. Birinci yeni merkez $\varphi_C / \varphi$ olasılığıyla $C$'dedir. O zaman $u$ aynı kalır ve $(t - 1, u)$ için iddia en çok $\bigl( \varphi_C + 8 W(U) \bigr) (1 + H_{t-1}) + \frac{u - t + 1}{u} \varphi_U$ verir. Birinci yeni merkez $\varphi_A / \varphi$ olasılığıyla örtülmemiş $A$ kümesindedir. O zaman $A$ örtülmüş olur, @lem:kmc-uncovered-cluster gereğince beklenen yeni maliyeti en çok $8 W(A)$'dır ve örtülmemiş noktaların maliyeti en çok $\varphi_U - \varphi_A$'dır. $(t - 1, u - 1)$ için iddia en çok $\bigl( \varphi_C + 8 W(U) \bigr) (1 + H_{t-1}) + \frac{u - t}{u - 1} (\varphi_U - \varphi_A)$ verir. Kuvvet ortalamaları eşitsizliği gereğince $\sum_A \varphi_A^2 \ge \varphi_U^2 / u$'dur, dolayısıyla
$$ \sum_{A} \frac{\varphi_A}{\varphi} (\varphi_U - \varphi_A) \le \frac{\varphi_U^2}{\varphi} \cdot \frac{u - 1}{u} . $$
İki durumu toplayın. $\varphi_C + \varphi_U = \varphi$ ile sonuç en çok şudur:
$$ \bigl( \varphi_C + 8 W(U) \bigr) (1 + H_{t-1}) + \frac{u - t}{u} \varphi_U + \frac{\varphi_C \, \varphi_U}{u \, \varphi} . $$
Son terim en çok $\varphi_C / u \le \varphi_C / t$'dir ve $H_{t-1} + \frac1t = H_t$'dir. Bu, iddiayı ispatlar.

Teorem için, birinci merkez optimal $A$ kümesinde olsun. @lem:kmc-first-centre gereğince bu kümenin beklenen maliyeti $2 W(A)$'dır. İddiayı $t = u = k - 1$ ve $C = A$ ile uygulayın:
$$ E \, \varphi(M) \le \bigl( 2 W(A) + 8 W_k - 8 W(A) \bigr) (1 + H_{k-1}) \le 8 W_k (1 + H_{k-1}) . $$
Son olarak $H_{k-1} \le 1 + \ln k$, $8 (\ln k + 2) W_k$ verir.
:::

::: solution exr:kmc-kleinberg
$f$ ölçek değişmez ve tutarlı olsun. $\Gamma_0 = f(d_0)$'ın $\Gamma_1 = f(d_1)$'in has bir inceltmesi olduğunu varsayın. $i \ne j$ çiftleri üzerinden $0 < \varepsilon \le \min d_0 / \max d_0$ olan bir $\varepsilon$ ve $L \ge \max d_1 / \min d_1$ seçin. $\Gamma_0$'ın aynı kümesindeki $i$ ve $j$ için $d(i, j) = \varepsilon$ olsun. $\Gamma_1$'in aynı kümesinde, ama $\Gamma_0$'ın farklı kümelerinde olan $i$ ve $j$ için $d(i, j) = 1$ olsun. $\Gamma_1$'in farklı kümelerindeki $i$ ve $j$ için $d(i, j) = L$ olsun.

Ölçek değişmezliği gereğince $\beta = 1 / \max d_0$ ile $f(\beta d_0) = \Gamma_0$'dır ve $\beta d_0$'ın bütün değerleri $[\varepsilon, 1]$ içindedir. $\Gamma_0$'ın kümelerinin içinde $d = \varepsilon \le \beta d_0$, aralarında $d \ge 1 \ge \beta d_0$'dır. Demek ki tutarlılık $f(d) = \Gamma_0$ verir.

Ayrıca $\alpha = 1 / \min d_1$ ile $f(\alpha d_1) = \Gamma_1$'dir ve $\alpha d_1$'in bütün değerleri $[1, L]$ içindedir. $\Gamma_1$'in kümelerinin içinde $d \le 1 \le \alpha d_1$, aralarında $d = L \ge \alpha d_1$'dir. Demek ki tutarlılık $f(d) = \Gamma_1 \ne \Gamma_0$ verir; bu bir çelişkidir.

$n \ge 2$ ile, tek tek noktalara bölüntü, bir kümeli bölüntünün has bir inceltmesidir. Zengin bir fonksiyonun görüntü kümesinde ikisi de bulunurdu; ilk kısım bunu olanaksız kılar.
:::

::: solution exr:kmc-seeding-compute
Program $W^* = 130.36$ ve $\Delta = 18.13$ bulur, dolayısıyla $\Delta^2 = 328.82 > 2 W^* = 260.72$'dir. Düzgün dağılımlı tohumlar 63.56 ortalama oran ve 176.34 en kötü oran verir; 4 çalıştırma $W^*$'a ulaşır. k-ortalamalar++ tohumları 2.160 ortalama oran ve 22.57 en kötü oran verir; 94 çalıştırma $W^*$'a ulaşır. Lloyd algoritmasından önce tohumların ortalama oranı düzgün dağılımlı tohumlar için 243.65, k-ortalamalar++ için 4.286'dır. `TestKnownOptimum` testi bu sayıları kontrol eder.
:::

::: solution exr:kmc-iris-kmeans
Tablonun setosa, versicolor ve virginica'ya karşı satırları $(50, 0, 0)$, $(0, 48, 14)$ ve $(0, 2, 36)$'dır, dolayısıyla 16 çiçek yanlış yerleştirilmiştir. Düzeltilmiş Rand indeksi 0.7302'dir ve $W = 78.85$, $W = 79.30$ olan Ward kesiminin altındadır. `TestIris` testi bu sayıları kontrol eder.
:::

::: solution exr:kmc-raw-penguins
Tablonun Adelie, Chinstrap ve Gentoo'ya karşı satırları $(112, 52, 1)$, $(39, 16, 52)$ ve $(0, 0, 70)$, büyüklükler 165, 107 ve 70'tir. Demek ki 144 kuş yanlış yerleştirilmiştir ve düzeltilmiş Rand indeksi 0.3191'dir. Ortalama vücut kütleleri 3518, 4449 ve 5435 g'dır. Vücut kütlesinin varyansı $6.43 \cdot 10^5$'tir, öteki sütunlarınki ise en çok 198'dir; dolayısıyla uzaklıkların karelerinin neredeyse tamamı ondan gelir. Kümeler vücut kütlesinin üç şerididir ve türleri enine keser. `TestPenguinExercises` testi bu sayıları kontrol eder.
:::

::: solution exr:kmc-penguins-two
Tablonun Adelie, Chinstrap ve Gentoo'ya karşı satırları $(151, 68, 0)$ ve $(0, 0, 123)$'tür. Adelie ve Chinstrap kuşları bir kümeyi paylaşır, dolayısıyla 68 kuş yanlış yerleştirilmiştir. Düzeltilmiş Rand indeksi 0.6551, $W = 564.05$ ve siluet katsayısı 0.5315'tir; bu katsayı $k = 2, \dots, 8$ üzerinde en büyüktür. `TestPenguinExercises` testi ilk üç sayıyı kontrol eder.
:::

::: solution exr:kmc-lean-midpoint
```lean
import Mathlib.Tactic.Ring
import Mathlib.Basic.Real.Basic

theorem kmc_midpoint (a b c : ℝ) :
    (a - c) ^ 2 + (b - c) ^ 2 = (a - (a + b) / 2) ^ 2 + (b - (a + b) / 2) ^ 2 + 2 * ((a + b) / 2 - c) ^ 2 := by
  ring
```
İki yan da $a$, $b$ ve $c$'ye göre rasyonel katsayılı polinomlardır ve aynı normal forma açılırlar. `ring` taktiği bu normal formları, 2'ye bölmenin 2'nin tersiyle çarpma olduğu $\mathbb{R}$ cisminde hesaplar. $2 (m - c)^2 \ge 0$ olduğundan ve eşitlik yalnızca $c = m$'de sağlandığından, özdeşlik $m$'nin en küçük toplamı verdiğini gösterir; bu, @prop:kmc-mean önermesinin iki noktalı durumudur.
:::
