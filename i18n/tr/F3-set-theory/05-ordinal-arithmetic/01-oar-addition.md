---
title: Toplama
source: content/F3-set-theory/05-ordinal-arithmetic/01-oar-addition.md
source_hash: "5448b9dc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğal sayılar için $m + n$, $m$'den sonra $n$ adım daha saymanın sonucudur. Aynı fikir ordinaller için de işe yarar; yeter ki bir limit adımı, kendisinden önceki adımların supremumunu alsın. Bu kısım tanımı özyinelemeyle verir, bir toplamın, bir iyi sıralamanın ardına bir başkası konarak elde edilen sıralamanın sıra tipi olduğunu gösterir ve toplamanın yasalarını ispatlar.

## Tanım

Bir $\alpha$ ordinali sabitleyin. Bölüm 3'teki $\beta + 1 = \beta \cup \{\beta\}$ ardılı saymanın ilk adımıdır. $\beta$'yı $\alpha$'ya eklemek için $\alpha$'dan sonra $\beta$ adım atın.

::: definition def:oar-addition (Ordinal toplama)
$\alpha$ ve $\beta$ ordinalleri için $\alpha + \beta$ toplamı, $\beta$ üzerinde özyinelemeyle tanımlanır:

1. $\alpha + 0 = \alpha$;
2. $\alpha + (\beta + 1) = (\alpha + \beta) + 1$;
3. bir $\lambda$ limit ordinali için $\alpha + \lambda = \sup \{\alpha + \beta : \beta < \lambda\}$.

Bu işleme **ordinal toplama** (ordinal addition) denir.
:::

::: lean def:oar-addition
:::

Üç durum, @prop:wo-three-kinds içindeki durumlardır ve Bölüm 4'teki özyineleme teoremi @thm:tfr-recursion, her $\alpha$ için tek bir sınıf fonksiyonu $\beta \mapsto \alpha + \beta$ verir. 3. durumda $\{\alpha + \beta : \beta < \lambda\}$ kümesi değiştirme aksiyomuyla vardır ve @prop:wo-sup gereğince supremumu onun birleşimidir. $\beta = 0$ için 2. durum $\alpha + 1 = \alpha \cup \{\alpha\}$ verir, yani yeni gösterim eskisiyle uyumludur.

Doğal sayılar için 1. ve 2. durumlar F1, Bölüm 11'deki özyinelemedir, bu yüzden $m + n$ bilinen toplamdır. 3. durum yenidir. Şunu verir:

$$
1 + \omega = \sup \{1 + n : n < \omega\} = \sup \{1, 2, 3, \dots\} = \omega.
$$

Ama $\omega + 1$, $\omega$'nın ardılıdır ve $\omega$'dan büyüktür. Yani $1 + \omega \ne \omega + 1$ ve toplama değişmeli değildir.

## Sıra tipi olarak toplamlar

Özyineleme tümevarımla ispatlar için iyidir ama bir toplamın neye benzediğini gizler. Sıra tipi bir resim verir.

::: definition def:oar-ordered-sum (Sıralı toplam)
$(A, <_A)$ ve $(B, <_B)$ doğrusal sıralamalar olsun. Bunların *sıralı toplamı* $A \oplus B$, $(\{0\} \times A) \cup (\{1\} \times B)$ kümesidir. Bu küme, birinci parçanın her elemanı ikinci parçanın her elemanından önce gelecek ve her parça kendi sıralamasını koruyacak biçimde sıralanır.
:::

::: lean def:oar-ordered-sum
:::

$A \oplus B$'yi, $A$'nın bir kopyasını $B$'nin bir kopyasının izlemesi olarak düşünebilirsiniz. 0 ve 1 etiketleri, $A$ ile $B$ ortak elemanlar taşısa bile iki kopyayı ayrık yapar. $A$ ve $B$ iyi sıralamalar ise $A \oplus B$ de bir iyi sıralamadır. Boş olmayan bir alt küme birinci parçayla ya kesişir ya kesişmez. Kesişiyorsa en küçük elemanı $A$ içindeki parçasının en küçük elemanıdır, kesişmiyorsa $B$ içindekinin en küçük elemanıdır.

Önce tipler hakkında iki lemma var. İkisi de @sec:wo-segments içindeki olguları kullanır.

::: lemma lem:oar-embed (Gömmeler tipi küçültmez)
$A$ ve $B$ iyi sıralamalar olsun ve $f : A \to B$ artan olsun. O zaman $\operatorname{type}(A) \le \operatorname{type}(B)$.
:::

::: proof
Değilse $\operatorname{type}(B) < \operatorname{type}(A)$ olur ve @thm:wo-comparison gereğince $B$'den bir $A_a$ dilimine giden bir $g$ izomorfizması vardır. $g \circ f : A \to A$ dönüşümü artandır, bu yüzden @lem:wo-increasing gereğince $g(f(a)) \ge a$ olur. Ama $g(f(a)) \in A_a$, yani $g(f(a)) < a$. Bu bir çelişkidir.
:::

::: lean lem:oar-embed
:::

::: lemma lem:oar-union (Dilimlerin birleşimleri)
$W$ bir iyi sıralama olsun ve $S$, birleşimi $W$ olan, $W$'nin başlangıç dilimlerinden oluşan boş olmayan bir küme olsun. O zaman $\operatorname{type}(W) = \sup \{\operatorname{type}(I) : I \in S\}$.
:::

::: proof
$\gamma$ bu supremum olsun. Her $I \in S$, $W$'nin bir alt kümesidir, bu yüzden @lem:oar-embed gereğince $\operatorname{type}(I) \le \operatorname{type}(W)$ ve $\gamma \le \operatorname{type}(W)$ olur. Diğer yön için $f_I$, $I$'dan onun tipine giden izomorfizma olsun. $I \subseteq J$ ise $f_J$'nin $I$ üzerindeki kısıtlaması, $I$'dan $\operatorname{type}(J)$'nin bir başlangıç dilimine giden bir izomorfizmadır. Bu dilim @prop:wo-ordinal-elements gereğince bir ordinaldir. Bu yüzden @prop:wo-iso-unique gereğince kısıtlama $f_I$'ya eşittir. Böylece $f_I$ dönüşümleri, ikisinin birden tanımlı olduğu yerde örtüşür ve birleşimleri $W$'den $\gamma$'ya giden artan bir $f$ dönüşümüdür. @lem:oar-embed gereğince $\operatorname{type}(W) \le \gamma$.
:::

::: lean lem:oar-union
:::

::: proposition prop:oar-add-type (Sıra tipi olarak toplam)
$A$ ve $B$ iyi sıralamalar olsun. O zaman

$$
\operatorname{type}(A \oplus B) = \operatorname{type}(A) + \operatorname{type}(B).
$$ {#eq:oar-add-type}
:::

::: proof
Bir iyi sıralamanın tipi izomorfizma altında değişmez ve $A$ ile $B$ yerine izomorf sıralamalar alınırsa $A \oplus B$ de izomorf bir sıralamayla yer değiştirir. Bu yüzden $\alpha$ ve $\beta$ ordinalleri için $\operatorname{type}(\alpha \oplus \beta) = \alpha + \beta$ olduğunu ispatlamak yeter. $\beta$ üzerinde tümevarım (@thm:tfr-induction) kullanırız.

1. $\beta = 0$ için $\alpha \oplus 0$ sıralaması $\alpha$'nın bir kopyasıdır ve tipi $\alpha = \alpha + 0$'dır.
2. $\alpha \oplus (\beta + 1)$ sıralaması, $\alpha \oplus \beta$'nın ardına bir nokta, $(1, \beta)$, eklenmiş hâlidir. $\alpha \oplus \beta$'nın tipi $\alpha + \beta$ ise yeni sıralamanın tipi $(\alpha + \beta) + 1$'dir, bu da $\alpha + (\beta + 1)$'dir.
3. $\lambda$ bir limit olsun. Her $\beta < \lambda$ için $\alpha \oplus \beta$ kümesi $\alpha \oplus \lambda$'nın bir başlangıç dilimidir ve $\lambda$'nın her elemanı bir $\beta < \lambda$ içinde yer aldığından bu dilimlerin birleşimi $\alpha \oplus \lambda$'dır. @lem:oar-union ve hipotez gereğince $\operatorname{type}(\alpha \oplus \lambda) = \sup \{\alpha + \beta : \beta < \lambda\} = \alpha + \lambda$.
:::

::: lean prop:oar-add-type
:::

Şimdi $1 + \omega = \omega$ eşitliğinin bir resmi var. $1 \oplus \omega$ sıralaması, bir noktanın ardından gelen bir $\omega$ kopyasıdır. Bu yine ilk noktası olan, son noktası olmayan ve her noktanın bir sonrakinin bulunduğu bir nokta dizisidir ve $\omega$'nın bir kopyasıdır. $\omega \oplus 1$ sıralaması, $\omega$'nın bir kopyasının ardına bir nokta eklenmiş hâlidir. Bu noktanın altında sonsuz sayıda nokta vardır, bu yüzden sıralama $\omega$'nın bir kopyası değildir. @fig:oar-one-plus-omega içindeki resim ikisini de gösterir.

::: figure fig:oar-one-plus-omega {fig=f3-oar-one-plus-omega width=0.9}
$1 + \omega$ ve $\omega + 1$ toplamları. İlk satırda yeni nokta (dolu), bir $\omega$ kopyasının önünde durur ve bütün satır yine $\omega$'nın bir kopyasıdır. İkinci satırda yeni nokta, $\omega$'nın tamamının ardında, hiçbir doğal sayının ulaşamadığı bir yerde durur.
:::

::: example ex:oar-sums (Küçük toplamlar)
1. Her $n$ doğal sayısı için $n + \omega$ toplamı aynı resimle $\omega$'dır: bir $\omega$ kopyasının önündeki $n$ nokta, $\omega$'nın bir kopyasını verir.
2. $\omega + \omega$ ordinali, biri ötekinin ardından gelen iki $\omega$ kopyasının tipidir. Bu, @ex:wo-order-types içindeki madde 3'teki $\{0, 1\} \times \mathbb{N}$ sıralamasıdır ve Bölüm 3 onun tipine $\omega \cdot 2$ adını vermişti. @sec:oar-multiplication, $\omega \cdot 2 = \omega + \omega$ eşitliğinin doğru olduğunu gösterir.
3. $(\omega + 1) + \omega$ toplamı bir $\omega$ kopyası, bir nokta ve ikinci bir $\omega$ kopyasıdır. Tek nokta ile ikinci kopya birlikte $1 + \omega = \omega$ oluşturur, bu yüzden toplam $\omega + \omega$'dır. Bu, birazdan ispatlanacak birleşme özelliğinden de çıkar: $(\omega + 1) + \omega = \omega + (1 + \omega) = \omega + \omega$.
:::

## Toplamanın yasaları

::: proposition prop:oar-add-laws (Toplama yasaları)
Her $\alpha$, $\beta$ ve $\gamma$ ordinali için:

1. $0 + \alpha = \alpha$;
2. $(\alpha + \beta) + \gamma = \alpha + (\beta + \gamma)$;
3. $\beta < \gamma$ ise $\alpha + \beta < \alpha + \gamma$;
4. $\alpha + \beta = \alpha + \gamma$ ise $\beta = \gamma$ (soldan sadeleştirme);
5. $\beta \le \gamma$ ise $\beta + \alpha \le \gamma + \alpha$;
6. $\alpha \le \alpha + \beta$ ve $\beta \le \alpha + \beta$;
7. boş olmayan bir $S$ ordinaller kümesi için $\alpha + \sup S = \sup \{\alpha + \beta : \beta \in S\}$.
:::

::: proof
İspat boyunca @prop:oar-add-type kullanılır.

1. $0 \oplus \alpha$ sıralaması $\alpha$'nın bir kopyasıdır.
2. İki taraf da, önce $\alpha$'nın, sonra $\beta$'nın, sonra $\gamma$'nın bir kopyasından oluşan sıralamanın tipidir. Üç kopyayı, her birini kendisiyle eşleyen dönüşüm, $(\alpha \oplus \beta) \oplus \gamma$'dan $\alpha \oplus (\beta \oplus \gamma)$'ya giden bir izomorfizmadır.
3. $\beta < \gamma$ ise $\beta = \gamma_\beta$, $\gamma$'nın öz bir dilimidir. Bu yüzden $\alpha \oplus \beta$, $\alpha \oplus \gamma$'nın $(1, \beta)$ noktasının altındaki öz dilimidir. @prop:wo-no-segment-iso gereğince bir iyi sıralama, kendi öz dilimlerinden birine izomorf değildir. Bu yüzden iki tip farklıdır ve @lem:oar-embed gereğince küçük sıralamanın tipi daha küçüktür.
4. $\beta \ne \gamma$ ise biri daha küçüktür ve madde 3 $\alpha + \beta \ne \alpha + \gamma$ verir.
5. Birinci kopyada $\beta \subseteq \gamma$ içerme dönüşümü, ikinci kopyada birim dönüşüm olan dönüşüm, $\beta \oplus \alpha$'dan $\gamma \oplus \alpha$'ya giden artan bir dönüşümdür. @lem:oar-embed uygulanır.
6. Birinci kopya $\alpha \oplus \beta$'nın bir dilimidir, ikinci kopya ise bir alt kümesidir. Her birine @lem:oar-embed uygulanır.
7. $S$'nin bir en büyük elemanı $\delta$ varsa madde 3 gereğince iki taraf da $\alpha + \delta$'dır. Yoksa $\lambda = \sup S$ bir limit ordinaldir ve $S$ içinde değildir, ayrıca her $\beta < \lambda$, $S$'nin bir elemanının altındadır. Madde 3 gereğince $\{\alpha + \beta : \beta < \lambda\}$ ve $\{\alpha + \beta : \beta \in S\}$ kümelerinin üst sınırları aynıdır, bu yüzden supremumları da aynıdır ve bu, tanım gereğince $\alpha + \lambda$'dır.
:::

::: lean prop:oar-add-laws
:::

Madde 3, $\beta \mapsto \alpha + \beta$ dönüşümünün kesin artan olduğunu, madde 7 ise sürekli olduğunu söyler. Bölüm 4'ün sözleriyle bu, bir normal fonksiyondur (@def:tfr-normal). Madde 5, madde 3'ten daha zayıftır. Kesin olamaz: $0 < 1$ ama $0 + \omega = 1 + \omega$. Yani sağdan sadeleştirme de yoktur.

::: check chk:oar-addition
1. $2 + \omega$, $\omega + 2$ ve $(\omega + 2) + \omega$ değerlerini hesaplayın.
2. $\alpha + \omega = \beta + \omega$ olan, ikisi de doğal sayıdan farklı $\alpha \ne \beta$ ordinalleri bulun.
3. $\omega \oplus \omega$ sıralamasını, @fig:oar-one-plus-omega içindeki gibi $[0, 1]$ aralığındaki noktalar olarak çizin. İlk nokta dışında hangi noktanın hemen altında başka bir nokta yoktur?
:::
