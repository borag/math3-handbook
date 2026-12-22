---
title: Çözümler
source: content/G1-topology/09-tychonoff/solutions.md
source_hash: "bf9094bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tych-statement
1. Çarpım topolojisiyle değil: bir noktayı içeren her temel açık küme bir $n$ koordinatını serbest bırakır, bu yüzden $x_n = 0$ olan bir nokta içerir ve bu nokta $\prod_n (0, 1)$ dışındadır. Kutu topolojisiyle ise küme açıktır, çünkü bir kutudur.
2. $[0, 1]^{\mathbb{N}} = [0, 1] \times Y$ yazmak $Y$'nin kompakt olmasını gerektirir ve $Y$ yine sayılabilir çoklukta aralığın bir çarpımıdır. Yani adım, ispatlaması gereken ifadeyi kullanır.
3. Hayır. Boş olmayan bir temel açık küme yalnızca sonlu sayıda koordinatı sabitler, bu yüzden sonsuz sayıda nokta içerir ve hiçbir tek noktalı küme açık değildir.
:::

::: answer chk:tych-proof
1. Karşıt yönde: $B$ temel açık kümesi, $n$ tane $p_{i_k}^{-1}(U_{i_k})$ kümesinin kesişimidir ve bir filtre sonlu kesişimler altında kapalıdır. Sonsuz sayıda üyenin kesişimi filtrede olmak zorunda değildir.
2. Aşikâr topolojili bir uzayda her filtre her noktaya yakınsar. Bu yüzden $X_i$'nin her noktası $p_i(\mathcal{U})$'nun bir limitidir ve ispat çarpımın herhangi bir $x$ noktasını seçebilir.
3. @thm:fil-closure-filters teoreminin 3. maddesi gereğince bir Hausdorff uzayında bir filtrenin en çok bir limiti vardır. Yani her $x_i$ tektir ve $x$ de tektir.
:::

::: answer chk:tych-choice
1. İspat, bütün $i$ için $x_i$'yi $X_i \setminus \bigcup \mathcal{C}_i$ içinden aynı anda seçer. Bu kümeler boş değildir ama hiçbir kural her birinden bir nokta seçmez, dolayısıyla bu seçim sonsuz bir aile için bir seçim fonksiyonudur.
2. Yalnızca $n$ tane vardır. Mantık kuralları boş olmayan tek bir kümeden bir eleman seçer ve $n$ üzerinde tümevarım sonlu sayıda seçim verir.
3. Kapalı kümeler açık kümelerin tümleyenleridir: $\varnothing$'nin tümleyeni $Y_i$, $\{ \infty \}$ kümesinin tümleyeni $X_i$, tümleyeni sonlu olan kümelerin tümleyenleri ise sonlu kümelerdir. Her tek noktalı küme sonludur, bu yüzden kapalıdır.
:::

::: answer chk:tych-uses
1. $0$'ı içeren ve $2$'yi içermeyen kümeler, örneğin $\{ 0 \}$ ve $\{ 0, 1 \}$.
2. Varsayım gereğince $F$ üzerindeki alt çizgenin bir $k$-boyaması vardır ve $F$ dışındaki herhangi değerler onu $C_F$'nin bir noktasına genişletir.
3. Üç köşeden oluşan $F$ kümesi: köşelerden ikisi aynı rengi alır.
:::

::: answer chk:tych-stone-cech
1. $X$ uzayının kendisi, birim dönüşümle birlikte. @thm:sax-compact-normal gereğince tam regülerdir ve $f \colon X \to K$ için $\bar{f} = f$ özelliği sağlar. @thm:tych-stone-cech teoreminin teklik kısmı gereğince $X$'in her Stone-Čech kompaktlaştırması $X$'e homeomorftur.
2. Evet. $\{ 0 \} \cup \{ 1 \} \cup \{ 2 \}$ kümesini içeren bir ultrafiltre üç parçadan birini içerir, bu yüzden esas ultrafiltredir. Böylece $\hat{A} = \{ \iota(0), \iota(1), \iota(2) \}$ olur.
3. Görüntü ultrafiltresi $x(\mathcal{U})$ çift sayıların görüntüsünü, yani $\{ 1 \}$ kümesini içerir. Bu yüzden $1$ noktasındaki esas ultrafiltredir ve $\bar{x}(\mathcal{U}) = 1$.
:::

## Alıştırmalar

::: solution exr:tych-basic-open
1. Açık: $p_0^{-1}([0, \tfrac12)) \cap p_3^{-1}((\tfrac13, 1])$ temel açık kümesidir.
2. Açık değil. $0$ noktasını içerir ve $0$ etrafındaki her temel açık küme bir $n$ koordinatını serbest bırakır, bu yüzden $x_n = 1$ olan bir nokta içerir.
3. Açık: $p_n^{-1}((0, 1])$ kümelerinin birleşimidir.
:::

::: solution exr:tych-no-subcover
$k = 1, 2, \dots$ için $U_k = p_0^{-1}((-k, k))$ olsun. Bu açık kümeler $\mathbb{R}^{\mathbb{N}}$'yi örter. Bunlardan oluşan sonlu bir ailede $k$ değerlerinin en büyüğü vardır ve bu aile $x_0 = k$ olan, diğer bütün koordinatları $0$ olan noktayı örtmez. Bozulma, $0$ koordinatındaki kompakt olmayan $\mathbb{R}$ çarpanından gelir. Aynı yöntem her çarpan için işler.
:::

::: solution exr:tych-cantor-words
Uzunluğu 4 olan her kelime için bir tane olmak üzere $2^4 = 16$ böyle küme vardır. Her biri kapalıdır, çünkü tümleyeni diğer 15 kümenin birleşimidir ve bu açıktır. $0110$ kelimesi için $h(a) = \tfrac29 + \tfrac{2}{27} + \sum_{k \ge 4} 2 a_k 3^{-(k + 1)}$ olur. İlk kısım $\tfrac{8}{27} = \tfrac{24}{81}$ eder ve toplam, $C$'nin $[0, 3^{-4}]$ içine ölçeklenmiş değerlerini alır. Yani görüntü $C \cap [\tfrac{24}{81}, \tfrac{25}{81}]$ olur.
:::

::: solution exr:tych-factors-compact
$p_i$ izdüşümü süreklidir. Örtendir: $t \in X_i$ verilsin, çarpımın bir $y$ noktasını alın ve onun $i$ koordinatını $t$ ile değiştirin. Böylece $X_i = p_i(\prod_j X_j)$, @thm:tcpt-image gereğince kompakttır. $y$ noktası vardır, çünkü çarpım boş değildir. Bu olmadan argüman bozulur: başka bir çarpan boşsa çarpım boştur ve dolayısıyla kompakttır, $X_i$ ne olursa olsun.
:::

::: solution exr:tych-cantor-set
$h(a)$'nın 3 tabanındaki basamakları $2 a_0, 2 a_1, \dots$ olup hepsi $\{ 0, 2 \}$ içindedir. @prop:cpt-cantor-digits önermesinin 2. maddesi gereğince $C$'nin noktaları tam olarak bu biçimdeki toplamlardır ve basamaklar tektir. Yani $h$, $C$ üzerine birebir örtendir. $a$ ve $b$, $0, \dots, n - 1$ koordinatlarında aynıysa $|h(a) - h(b)| \le \sum_{k \ge n} 2 \cdot 3^{-(k + 1)} = 3^{-n}$ olur. $\varepsilon > 0$ verilsin, $3^{-n} < \varepsilon$ olacak şekilde $n$ seçin. İlk $n$ koordinatta $a$ ile aynı olan noktaların temel açık kümesi $(h(a) - \varepsilon, h(a) + \varepsilon)$ içine gider, bu yüzden $h$ süreklidir. Küp kompakttır ve $C$ bir Hausdorff uzayıdır, bu yüzden $h$, @thm:tcpt-homeomorphism gereğince bir homeomorfizmadır.
:::

::: solution exr:tych-decreasing
Her $n$ için $x \mapsto x_n - x_{n + 1}$ dönüşümü süreklidir, çünkü $p_n$ ve $p_{n + 1}$ süreklidir. Bu yüzden $\{ x : x_n \ge x_{n + 1} \}$, $[0, \infty)$'nin ters görüntüsü olarak kapalıdır. Azalan dizilerin kümesi bu kapalı kümelerin kesişimidir, dolayısıyla küpte kapalıdır. Küp @thm:tych-tychonoff gereğince kompakttır, bu yüzden küme @thm:tcpt-closed-subset gereğince kompakttır.
:::

::: solution exr:tych-pointwise
$x < 1$ için $x^n \to 0$ olur ve $1^n = 1$ olur. Yani $(f_n)$ noktasal olarak, dolayısıyla $[0, 1]^{[0, 1]}$ içinde, $x < 1$ için $f(x) = 0$ ve $f(1) = 1$ olan $f$ fonksiyonuna yakınsar. Her $f_n$ süreklidir, $f$ değildir. Bir kümenin noktalarından oluşan bir dizinin limiti kümenin kapanışındadır (@thm:fil-closure-nets), bu yüzden sürekli fonksiyonlar kümesi kapalı değildir.
:::

::: solution exr:tych-hausdorff-needed
$g_1$ sabit $1$ olsun, $g_2(0) = 0$ ve $x > 0$ için $g_2(x) = 1$ olsun. $\{ 1 \}$ kümesinin $g_2$ altındaki ters görüntüsü $(0, 1]$'dir ve bu $[0, 1]$ içinde açıktır, bu yüzden $g_2$ süreklidir. İki dönüşüm yoğun $(0, 1]$ kümesinde eşittir ve $0$'da farklıdır. @thm:tych-stone-cech teoreminin ispatı, ilk açıklamasında Hausdorff özelliğine ihtiyaç duyar; bu açıklama iki dönüşümün eşit olduğu kümeyi kapalı yapar. Bu açıklama $\bar{f}$'nin tekliğini ve $\beta X$'in tekliğini verir.
:::

::: solution exr:tych-lean
```lean
import Mathlib

theorem tychonoff_univ {ι : Type*} {X : ι → Type*} [∀ i, TopologicalSpace (X i)]
    {s : ∀ i, Set (X i)} (h : ∀ i, IsCompact (s i)) : IsCompact (Set.pi Set.univ s) :=
  isCompact_univ_pi h

example {ι : Type*} {X : ι → Type*} [∀ i, TopologicalSpace (X i)] [∀ i, CompactSpace (X i)] :
    CompactSpace (∀ i, X i) := inferInstance

#print axioms tychonoff_univ
```

Son satır şunu yazdırır:

```text
'tychonoff_univ' depends on axioms: [propext, Classical.choice, Quot.sound]
```

İspat `Classical.choice` kullanır. @thm:tych-kelley gereğince genel önermenin hiçbir ispatı seçim aksiyomundan kaçınamaz.
:::

::: solution exr:tych-alexander-proof
1. $\mathcal{P}$, $X$'in sonlu alt örtüsü olmayan açık örtülerinin kümesi olsun ve içerme ile sıralansın. $X$ kompakt olmadığı için $\mathcal{P}$ boş değildir. $\mathcal{P}$ içindeki bir zincirin birleşimi bir açık örtüdür. Sonlu bir alt örtüsü olsaydı, sonlu sayıdaki üyesinin hepsi zincirin tek bir örtüsünde yer alırdı ve bu örtünün sonlu alt örtüsü yoktur. Yani birleşim $\mathcal{P}$ içindedir ve Zorn lemması maksimal bir $\mathcal{C} \in \mathcal{P}$ verir.
2. $\mathcal{C} \cap \mathcal{S}$, $X$'i örtseydi $\mathcal{S}$'nin üyelerinden oluşan bir örtü olurdu. Varsayım gereğince sonlu bir alt örtüsü olurdu ve bu aynı zamanda $\mathcal{C}$'nin de sonlu bir alt örtüsü olurdu.
3. $\mathcal{S}$'nin $x$'i içeren kümeleri $\mathcal{C}$'de değildir, bu yüzden hiçbir $S_k$ $\mathcal{C}$'de değildir. Maksimallik gereğince $\mathcal{C} \cup \{ S_k \}$'nin sonlu bir alt örtüsü vardır, yani $X = S_k \cup A_k$ olur ve $A_k$, $\mathcal{C}$'nin üyelerinin sonlu bir birleşimidir. O zaman $X = (S_1 \cap \dots \cap S_n) \cup A_1 \cup \dots \cup A_n \subseteq U \cup A_1 \cup \dots \cup A_n$ olur. Bu, $\mathcal{C}$'nin sonlu bir alt örtüsüdür ve bu yanlıştır. Demek ki $X$ kompakttır.
:::

::: solution exr:tych-beta-n-extension
$\mathcal{U} \in \beta \mathbb{N}$ olsun, $y = \bar{f}(\mathcal{U})$ alın ve $V$, $y$'yi içeren bir açık küme olsun. $K$ uzayı @thm:sax-compact-normal gereğince normaldir, dolayısıyla regülerdir ve @prop:sax-regular-nbhd, $y$'nin $W \subseteq V$ olan kapalı bir $W$ komşuluğunu verir. $f(\mathcal{U}) \to y$ olduğundan $W \in f(\mathcal{U})$, yani $A = f^{-1}(W) \in \mathcal{U}$ ve $\mathcal{U} \in \hat{A}$. $\mathcal{V} \in \hat{A}$ olsun ve limiti $z = \bar{f}(\mathcal{V})$ olsun. O zaman $W \in f(\mathcal{V})$ olur. $z \notin W$ olsaydı $K \setminus W$, $z$'nin bir komşuluğu olurdu, dolayısıyla $f(\mathcal{V})$ içinde olurdu ve $W$ ile ayrık olurdu, bu yanlıştır. Böylece $\bar{f}(\hat{A}) \subseteq W \subseteq V$ ve $\bar{f}$, $\mathcal{U}$ noktasında süreklidir.
:::

::: solution exr:tych-linear-extension
$X = \{ 0, 1 \}^{P \times P}$ uzayının bir $R$ noktası, $P$ üzerinde bir bağıntıdır ve $R(p, q) = 1$ olduğunda $p \mathrel{R} q$ yazılır. Uzay @thm:tych-cantor-cube gereğince kompakttır. Sonlu bir $F \subseteq P$ için $C_F$, $F$ üzerindeki kısıtlaması $F$ üzerinde $\le$ bağıntısını içeren bir tam sıralama olan bağıntıların kümesi olsun. Koşul yalnızca $F \times F$ içindeki koordinatları kullanır, bu yüzden $C_F$ kapalıdır. Boş değildir: sonlu bir kümedeki kısmi sıralama bir tam sıralamaya genişletilebilir, bu tam sıralama tekrar tekrar bir minimal eleman alınarak kurulur ve $F \times F$ dışındaki herhangi değerler onu tamamlar. $C_{F_1 \cup \dots \cup F_n} \subseteq C_{F_1} \cap \dots \cap C_{F_n}$ olduğundan bu kümeler sonlu kesişim özelliğine sahiptir. @thm:tcpt-fip gereğince bir $R$ hepsinin içindedir. Herhangi $p, q, r \in P$ için $R \in C_{\{ p, q, r \}}$ bu üç nokta üzerinde bir tam sıralamanın yasalarını verir ve $p \le q$ iken $p \mathrel{R} q$ olur. Yani $R$, $\le$ bağıntısını genişleten bir tam sıralamadır.
:::

::: solution exr:tych-not-sequential
$n_0 < n_1 < \dots$ olsun ve $A = \{ n_k : k \text{ çift} \}$ alın. O zaman çift sayı olan $k$ için $f_{n_k}(A) = 1$ ve tek sayı olan $k$ için $0$ olur. $A$ koordinatına izdüşüm süreklidir, bu yüzden $(f_{n_k})$ yakınsasaydı ayrık $\{ 0, 1 \}$ uzayında $(f_{n_k}(A))$ da yakınsardı. Yakınsamaz, çünkü iki değeri de tekrar tekrar alır. $X$ uzayı @thm:tych-cantor-cube gereğince kompakttır.
:::

::: solution exr:tych-bounded-sequences
$g \colon \beta \mathbb{N} \to \mathbb{R}$ sürekli olsun. Görüntüsü @thm:tcpt-image gereğince kompakttır, dolayısıyla sınırlıdır ve $g \circ \iota$ da sınırlıdır. Yoğun $\iota(\mathbb{N})$ kümesinde eşit olan iki sürekli fonksiyon, @thm:tych-stone-cech ispatındaki açıklama gereğince eşittir, bu yüzden $g \mapsto g \circ \iota$ birebirdir. $|x_n| \le M$ olan sınırlı bir dizi için $n \mapsto x_n$ dönüşümü kompakt Hausdorff $[-M, M]$ uzayına gider. @thm:tych-beta-n teoreminin 3. maddesi onu sürekli bir $\bar{x} \colon \beta \mathbb{N} \to [-M, M]$ dönüşümüne genişletir, bu yüzden dönüşüm örtendir.
:::

::: solution exr:tych-tychonoff-papers
Yönerge. Makale kompakt için “bicompact” der ve bir fonksiyon uzayına çarpım topolojisi olan bir topoloji verir. Bu bölümün sözcükleriyle çarpımlar hakkındaki ifade @thm:tych-tychonoff teoremidir. Bir $J$ kümesinden kompakt bir $K$ uzayına giden bütün fonksiyonların uzayı, bu topolojiyle $K^J$ çarpımıdır, bu yüzden teorem gereğince kompakttır. Tychonoff'un ispatı doğrudan çarpımın noktalarıyla çalışır. Onu, Kısım 2'deki ultrafiltreler kullanan ispatla karşılaştırın.
:::

::: solution exr:tych-kelley-note
Yönerge. Kelley'nin uzaylarının açık ve kapalı kümelerini yazın. @thm:tych-kelley ispatı üç olguyu kullanır: her $Y_i$ uzayı kompakttır, $X_i$ kümesi onda kapalıdır ve $Y_i$ uzaylarının çarpımı seçim gerektirmeyen bir nokta içerir. Bu üç olguyu iki topolojinin her biri için kontrol edin. Sonra ispatın geri kalanı aynıdır.
:::

::: solution exr:tych-cech
Yönerge. $x \in X$ olsun. $X$ yerel kompakt olduğundan $x \in U \subseteq K$ olacak şekilde bir $U$ açık kümesi ve bir $K$ kompakt kümesi vardır. $\iota(K)$ kümesi kompakttır, bu yüzden $\beta X$ içinde kapalıdır. $\iota$ bir gömme olduğundan $\beta X$'in bir $V$ açık kümesi için $\iota(U) = V \cap \iota(X)$ olur. $\iota(X)$ yoğun olduğundan $V$'nin her noktası $V \cap \iota(X) \subseteq \iota(K)$ kümesinin kapanışındadır, yani $V \subseteq \iota(K) \subseteq \iota(X)$. Böylece $V$, $\beta X$'in $\iota(x)$'i içeren ve $\iota(X)$ içinde kalan bir açık kümesidir ve $\iota(X)$ açıktır.
:::
