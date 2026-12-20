---
title: Çözümler
source: content/G1-topology/04-connected-spaces/solutions.md
source_hash: "76f70dac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tcon-connected
1. İlki ayrıktır ve $\{ 0 \}$ açık-kapalıdır, bu yüzden bağlantılı değildir. İkincisi, noktalarının adı değiştirilmiş Sierpiński uzayıdır ve bağlantılıdır: boş olmayan tek öz açık küme $\{ 0 \}$ kapalı değildir.
2. $f(X)$ kümesi @thm:tcon-image gereğince bağlantılıdır ve $\mathbb{R}$'nin bağlantılı alt kümeleri aralıklardır.
3. Her çember, $[0, 1]$'in sürekli görüntüsü olarak bağlantılıdır ve iki çemberin ortak bir noktası vardır. @thm:tcon-union sonucunu uygulayın.
:::

::: answer chk:tcon-products
1. İki çarpan da bağlantılıdır, bu yüzden çarpım @thm:tcon-products gereğince bağlantılıdır.
2. $X$ boş değilse hayır. $X \times \{ a \}$ ve $X \times \{ b \}$ kümeleri bir ayrışım oluşturur.
3. Çarpım topolojisinin bir temel açık kümesi sonlu sayıda koordinatı kısıtlar ve bu koordinatlarda verilen noktayla örtüşüp bunlardan sonra $0$ olan bir dizi bu kümenin içindedir. Kutu topolojisinde $\prod_n (1, 2)$ kutusu böyle bir dizi içermez.
:::

::: answer chk:tcon-components
1. Bileşenler $[0, 1]$, $(2, 3)$ ve $\{ 4 \}$'tür, yani kümedeki en büyük aralıklardır.
2. $\{ 1, 2 \}$ kümesi açık-kapalıdır ve alt uzay olarak açık kümeleri $\varnothing$, $\{ 1 \}$, $\{ 1, 2 \}$'dir, bu yüzden bağlantılıdır. Bileşenler $\{ 1, 2 \}$ ve $\{ 3 \}$'tür.
3. $h \colon X \to Y$ bir homeomorfizma ve $C$, $X$'in bir bileşeni olsun. O zaman $h(C)$ bağlantılıdır, bu yüzden bir $D$ bileşeninin içindedir. $h^{-1}(D)$ kümesi bağlantılıdır ve $C$'yi içerir, dolayısıyla $C$'ye eşittir ve $h(C) = D$ olur.
:::

::: answer chk:tcon-paths
1. $t \mapsto (\cos 2\pi t, \sin 2\pi t)$ dönüşümü $[0, 1]$'den $S^1$ üzerine sürekli bir örten dönüşümdür, bu yüzden $S^1$, @thm:tcon-paths gereğince yol bağlantılıdır.
2. Eksenlerin birleşimi orijin üzerinden yol bağlantılıdır. Açık yarı doğruların birleşimi bağlantılı değildir: her yarı doğru bir açık yarı düzlemin izidir, bu yüzden ikisi bir ayrışım oluşturur.
3. Ayrık bir uzayda bir yol sabittir, çünkü görüntüsü bağlantılıdır ve bileşenler noktalardır.
:::

::: answer chk:tcon-local
1. Hayır. $0$ çevresindeki her açık küme $1/n$ noktalarını içerir ve alt uzayın $0$'ı ve bir $1/n$'i içeren bir kümesi bağlantılı değildir, çünkü $\{ 1/n \}$ onun içinde açık-kapalıdır.
2. $\mathbb{Q}$'nun bağlantılı bir alt kümesinin en çok bir noktası vardır, çünkü iki rasyonel sayı arasında bir irrasyonel $c$ vardır ve $c$'nin iki yanındaki kümeler onları ayırır. $\mathbb{Q}$'nun boş olmayan bir açık kümesi sonsuzdur, bu yüzden bağlantılı değildir.
3. $X$ kendi içinde açıktır, bu yüzden bileşenleri @thm:tcon-open-path-connected gereğince yol bileşenleridir. Tek bir bileşen vardır, dolayısıyla tek bir yol bileşeni vardır.
:::

::: answer chk:tcon-invariants
1. $0$ çıkarılınca $[0, 1)$ bağlantılı kalır. $(0, 1)$'in herhangi bir noktası çıkarılınca iki bileşen kalır. Bir homeomorfizma $0$'ı, çıkarılınca tek bir bileşen kalan bir noktaya götürürdü.
2. L harfi, yani kırık bir doğru parçası, kesim noktalarına sahiptir. O harfi, yani bir çember, hiç kesim noktasına sahip değildir.
3. $\mathbb{R}$'nin her noktası bir kesim noktasıdır ve $0$, $[0, 1]$'in kesim noktası değildir.
:::

## Alıştırmalar

::: solution exr:tcon-plane-sets
1. Yol bağlantılı. $x$'i rasyonel olan bir nokta, kendisinden geçen düşey doğru üzerindedir, $y$'si rasyonel olan bir nokta da yatay doğru üzerindedir. Bu doğrular kümenin içindedir ve $x$'i rasyonel olan her düşey doğru, $y$'si rasyonel olan her yatay doğruyla kesişir.
2. Bağlantılı değil: $x = \sqrt{2}$ düşey doğrusu onu ayırır.
3. Bağlantılı değil: iki açık daire ayrıktır, açıktır ve boş değildir.
4. Yol bağlantılı: iki daireden birinin bir noktasından $(1, 0)$'a giden doğru parçası, uç noktası dışında dairenin içindedir.
:::

::: solution exr:tcon-q-cantor
1. @chk:tcon-local gereğince $\mathbb{Q}$'nun bağlantılı alt kümeleri noktalardır. Yarı bileşenler için, $c$ irrasyonel olmak üzere $\mathbb{Q} \cap (-\infty, c)$ kümesi açık-kapalıdır, bu yüzden herhangi iki rasyonel sayı farklı açık-kapalı kümelerin içindedir.
2. Cantor kümesinin $x < y$ olan iki noktası, kümenin kurulumundaki bir adımın farklı aralıklarında bulunur. Cantor kümesinin bu aralıklardan birindeki noktaları, açık-kapalı bir küme oluşturur.
:::

::: solution exr:tcon-sorgenfrey
$[a, b)$ kümesi bir temel açık kümedir ve tümleyeni $(-\infty, a) \cup [b, \infty)$ temel kümelerin birleşimidir. $x < y$ için $[x, y)$ kümesi açık-kapalıdır, $x$'i içerir, $y$'yi içermez, bu yüzden hiçbir bağlantılı küme ikisini birden içermez. Doğru yerel bağlantılı değildir, çünkü $x$ çevresindeki bir açık küme bir $[x, y)$ içerir ve bu küme bağlantılı değildir.
:::

::: solution exr:tcon-union-proof
$B_n = A_1 \cup \dots \cup A_n$ olsun. $B_n$ bağlantılıysa $B_n$ ve $A_{n + 1}$ bağlantılıdır ve kesişir, bu yüzden madde 1 gereğince $B_{n+1}$ bağlantılıdır. Bütün $B_n$ kümeleri $A_1$'i içerir. $A_1$ boşsa birleşimin tamamı da boştur. Değilse kümelerin ortak bir noktası vardır ve madde 1 $\bigcup_n B_n$'in bağlantılı olduğunu gösterir.
:::

::: solution exr:tcon-cofinite
1. Boş olmayan iki açık kümenin tümleyenleri sonludur, bu yüzden $X$ sonsuz olduğundan kesişirler. Yani $X$'in ayrışımı yoktur. Sonsuz bir alt kümedeki alt uzay topolojisi yine sonlu tümleyenler topolojisidir.
2. Sonlu tümleyenler topolojisiyle $\mathbb{N}$ sayılabilir ve bağlantılıdır, Sierpiński uzayı da öyledir.
:::

::: solution exr:tcon-path-relation
Yansıma ve simetri metindeki gibidir. $\alpha$, $x$'ten $y$'ye; $\beta$, $y$'den $z$'ye giden yollar olsun. $t \le \tfrac12$ için $\gamma(t) = \alpha(2t)$, $t \ge \tfrac12$ için $\gamma(t) = \beta(2t - 1)$ olsun. İki formül $t = \tfrac12$'de örtüşür ve ikisi de $y$'yi verir. Formüller $[0, \tfrac12]$ ve $[\tfrac12, 1]$ kapalı kümelerinde süreklidir, bu yüzden $\gamma$ @thm:tmap-pasting gereğince süreklidir ve $x$'ten $z$'ye gider.
:::

::: solution exr:tcon-interval-square
1. $\tfrac12$ noktası $[0, 1]$'in bir kesim noktasıdır. Bir noktası çıkarılmış kare yol bağlantılıdır: iki noktası bir doğru parçasıyla birleşir, doğru parçası çıkarılan noktayı içeriyorsa üçüncü bir nokta üzerinden iki doğru parçasıyla birleşir.
2. Çemberin iki noktası onu iki açık yaya ayırır ve her yay bir açık yarı düzlemin izidir. Teta eğrisinde iki yayın her birinden bir iç nokta çıkarın. Geriye kalan kısım, iki köşesiyle birlikte üçüncü yayı içerir ve artan her parça bir köşeye bağlanır. Yani çemberde onu bağlantılı bırakan bir nokta çifti yoktur, teta eğrisinde vardır.
3. İki noktası çıkarılmış çember bağlantılı değildir. İki noktası çıkarılmış küre, bu noktalardan birinden yapılan stereografik izdüşümle yol bağlantılıdır: bir noktası çıkarılmış düzleme homeomorftur.
:::

::: solution exr:tcon-sine-local
1. $N$, eğrinin $(0, 0)$'a uzaklığı $\tfrac12$'den küçük olan noktalarının kümesi olsun ve $V \subseteq N$, $(0, 0) \in V$ olan bir açık küme olsun. O zaman $V$, grafiğin bir $(x_0, \sin(1/x_0))$ noktasını içerir. $\sin(1/c) = 1$ olacak şekilde $c \in (0, x_0)$ alın. Eğrinin $x = c$ doğrusu üzerindeki tek noktası $(c, 1)$'dir ve bu nokta $N$'de değildir. Dolayısıyla $V$'nin bu doğrunun iki yanındaki noktaları $V$'nin bir ayrışımını oluşturur.
2. $U = X$ için @thm:tcon-open-path-connected gereğince her bileşen açıktır. @prop:tcon-components-partition gereğince kapalıdır.
:::

::: solution exr:tcon-lean
Mathlib iki olguyu da `IsConnected.image` ve `isConnected_univ_pi` olarak verir:

```lean
example {X Y : Type*} [TopologicalSpace X] [TopologicalSpace Y] (s : Set X)
    (hs : IsConnected s) (f : X → Y) (hf : Continuous f) : IsConnected (f '' s) :=
  hs.image f hf.continuousOn

example {ι : Type*} {X : ι → Type*} [∀ i, TopologicalSpace (X i)] (s : ∀ i, Set (X i))
    (hs : ∀ i, IsConnected (s i)) : IsConnected (Set.univ.pi s) :=
  isConnected_univ_pi.mpr hs
```
:::

::: solution exr:tcon-products-proof
1. $X$ boş olmadığından her izdüşüm süreklidir ve örtendir. @thm:tcon-image sonucunu uygulayın.
2. $y \in \prod_{i \in F} X_i$ noktasını, $i \in F$ için $x_i = y_i$ ve öteki durumlarda $x_i = a_i$ olan $x$ noktasına gönderin. Bu dönüşümün her koordinatı bir izdüşüm ya da bir sabittir, bu yüzden dönüşüm @thm:spq-product-universal gereğince süreklidir. Tersi, $F$ içindeki koordinatlara yapılan izdüşümün kısıtlamasıdır, bu yüzden o da süreklidir.
3. Sonsuz sayıda $i$ için $x_i \ne a_i$ olan bir $x$ seçin. O zaman $x \notin D$ ama $x \in \overline{D} = X$.
:::

::: solution exr:tcon-quasi-proof
Yarı bileşenler metindeki bağıntının sınıflarıdır, bu yüzden $X$'i bölüntüler. Her biri kapalı kümelerin kesişimidir, bu yüzden kapalıdır. Madde 2 için $W$, $x \in W$ olan açık-kapalı bir küme olsun. O zaman $W \cap C(x)$, bağlantılı $C(x)$ kümesinde açık-kapalıdır ve $x$'i içerir, dolayısıyla $C(x)$'e eşittir. Böylece böyle her $W$ için $C(x) \subseteq W$ olur ve $C(x) \subseteq Q(x)$ elde edilir.
:::

::: solution exr:tcon-local-quotient
1. $x \in q^{-1}(C)$ olsun ve $K$, $x$'in $q^{-1}(W)$ içindeki bileşeni olsun. O zaman $q(K)$ bağlantılıdır, $W$'nin içindedir ve $q(x) \in C$'yi içerir, bu yüzden $q(K) \subseteq C$ ve $K \subseteq q^{-1}(C)$ olur.
2. Madde 1 ve $X$ için @thm:tcon-open-path-connected gereğince $q^{-1}(C)$ kümesi açık kümelerin birleşimidir. $q$ bir bölüm dönüşümü olduğundan $C$ açıktır ve $Y$, aynı teorem gereğince yerel bağlantılıdır.
:::

::: solution exr:tcon-cofinite-paths
Sonlu tümleyenler topolojisinde noktalar kapalıdır, bu yüzden $\gamma^{-1}(n)$ kümeleri kapalıdır. Bunlar ayrıktır, sayılabilir çoklukta olup $[0, 1]$'i örter ve ikisi, yani $\gamma(0)$ ve $\gamma(1)$ için olanlar boş değildir. @exr:mcon-sierpinski bunun olamayacağını gösterir.
:::

::: solution exr:tcon-compact-quasi
$x \in Q$ olsun ve $x \in A$ diyelim. Kompakt $X \setminus (U \cup V)$ kümesinin her $y$ noktası $Q$'nun dışındadır, bu yüzden $x$ çevresinde $y$'yi içermeyen açık-kapalı bir $W_y$ kümesi vardır. $W_y$ kümelerinin tümleyenleri $X \setminus (U \cup V)$'yi örter, bu yüzden bunların sonlu tanesi de örter. $W$, bu sonlu sayıdaki $W_y$ kümelerinin kesişimi olsun. O zaman $W$ açık-kapalıdır, $x$'i içerir ve $W \subseteq U \cup V$ olur. $W \cap U$ kümesi açıktır ve $W \setminus V$'ye eşittir, bu yüzden kapalıdır. $x$'i içerir, bu yüzden $Q \subseteq W \cap U$ olur. Ama $B \subseteq Q$ kümesi, $U$ ile kesişmeyen $V$'nin içindedir. Yani $Q$ bağlantılıdır. @prop:tcon-quasi gereğince $C(x)$'i içerir ve $x$ çevresinde bağlantılı bir kümedir, bu yüzden $Q = C(x)$.
:::

::: solution exr:tcon-sura-bura
1. Bağlantılı $C$ kümesiyle kesişen açık-kapalı bir küme onu içerir, bu yüzden $C$'nin bir $x$ noktası çevresindeki açık-kapalı kümeler, $C$'yi içeren açık-kapalı kümelerdir. Bunların kesişimi $Q(x) = C(x) = C$'dir.
2. @exr:tcon-compact-quasi alıştırmasındaki gibi, $U \cup V$ yerine $U$ ile: kompakt $X \setminus U$ kümesi, $C$'yi içeren sonlu sayıda açık-kapalı kümenin tümleyenleriyle örtülür ve bunların kesişimi $W$'dir.
3. Bileşenler noktalardır. Açık bir $U$ kümesindeki $x$ için madde 2, $x \in W \subseteq U$ olan açık-kapalı bir $W$ verir.
:::

::: solution exr:tcon-lennes
1. $A = P \cup Q$ olsun, $P, Q$ ayrılmış ve boş olmasın. O zaman $P = A \setminus \overline{Q}$ ve $Q = A \setminus \overline{P}$ kümeleri $A$'da açıktır ve bir ayrışım oluştururlar. Tersine, $(P, Q)$, $A$'nın bir ayrışımı olsun. O zaman $P$, $A$'da kapalıdır, bu yüzden $P = A \cap \overline{P}$ ve $Q \cap \overline{P} = \varnothing$ olur. Aynı şekilde $P \cap \overline{Q} = \varnothing$.
2. Ayrık kapalı kümeler kendi kapanışlarıdır. $(0, 1)$'in kapanışı $[0, 1]$, $(1, 2)$ ile kesişmez ve $(1, 2)$'nin kapanışı $[1, 2]$, $(0, 1)$ ile kesişmez. $(1, 2)$'nin kapanışı $1 \in (0, 1]$'i içerir.
:::
