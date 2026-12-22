---
title: Çözümler
source: content/G1-topology/03-subspaces-products-quotients/solutions.md
source_hash: "d15072e9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:spq-subspaces
1. Her $1/n$ noktası, çevresindeki küçük bir aralığın izi olarak $A$ içinde açıktır. $A$ içinde $0$'ı içeren bir açık küme, belli bir $n$'den sonraki bütün $1/n$ noktalarını içerir. Yani $A$'nın açık kümeleri, $0$'ı içermeyen kümeler ile $0$'ı ve sonlu sayıda nokta dışındaki bütün $1/n$ noktalarını içeren kümelerdir.
2. $\varnothing$ ve $X$'in izleri $\varnothing$ ve $A$'dır, bu yüzden $A$ aşikâr topolojiye sahiptir.
3. Açık değildir: $1$ çevresindeki her açık aralık $(1, 2)$ içinde rasyonel sayılar içerir. Kapalıdır, çünkü kapalı bir kümenin $A \cap [0, 1]$ izidir.
:::

::: answer chk:spq-products
1. Temel açık kümeler, $U, V \in \{ \varnothing, \{ 1 \}, S \}$ olmak üzere $U \times V$ çarpımlarıdır. $\varnothing$ ve $S \times S$ dışında bunlar $\{ (1, 1) \}$, $\{ 1 \} \times S$ ve $S \times \{ 1 \}$ kümeleridir.
2. $\mathbb{R} \times \mathbb{R}$ çarpım topolojisi, düzlemin metrik topolojisidir ve $|(x + y) - (x' + y')| \le |x - x'| + |y - y'|$ olur.
3. Kutu topolojisinde bir kutu olarak açıktır. Çarpım topolojisinde açık değildir: $0$ çevresindeki her temel açık küme bir koordinatı serbest bırakır, bu yüzden o koordinatı $2$ olan bir nokta içerir.
:::

::: answer chk:spq-quotients
1. $\{ 0 \}$ ve $\{ 1 \}$ kümelerinin ters görüntüleri $(-\infty, 0)$ ve $[0, \infty)$ kümeleridir. Yalnızca ilki açıktır, bu yüzden açık kümeler $\varnothing$, $\{ 0 \}$ ve $\{ 0, 1 \}$ olur: bir Sierpiński uzayı.
2. $Y$ boş olmadığından izdüşüm sürekli bir örten dönüşümdür ve @prop:spq-projection-open gereğince açıktır. @prop:spq-closed-surjection uygulanır.
3. Bir aralık. $[0, 1]$ kompakt olduğundan, $[0, 1]$'den $[0, \tfrac12]$ üzerine giden $t \mapsto \max(0, t - \tfrac12)$ dönüşümü sürekli ve kapalıdır ve tam da $[0, \tfrac12]$'nin noktalarını yapıştırır.
:::

::: answer chk:spq-gluing
1. Taban noktaları $0$ ve $0$ ise evet. Birinci kopyada $t$'yi $-t$'ye, ikincide $t$'yi $t$'ye gönderin: bu, $[-1, 1]$ üzerine giden, yalnızca iki sıfırı yapıştıran, kapalı ve sürekli bir örten dönüşümdür. Taban noktaları $1$ ve $0$ ise kama toplamı $[0, 2]$ olur, bu da bir aralıktır.
2. Tepe noktasında birleşen iki doğru parçası: ortasında tepe noktası bulunan bir $[-1, 1]$ kopyası.
3. $q$ bölüm dönüşümü, @prop:spq-two-origins ispatı gereğince açıktır; $X \setminus \{ (0, 1) \}$ de açıktır ve sınıfların birleşimidir. Bu yüzden görüntüsü, yani $\{ 0_1 \}$ kümesinin tümleyeni açıktır.
:::

::: answer chk:spq-groups
1. $\mathbb{Z} \setminus \{ 0 \}$ kümesinin toplama altındaki ters görüntüsü, $\{ (m, -m) \}$ kümesinin tümleyenidir. $F$ ve $F'$ sonlu olmak üzere, boş olmayan her temel açık küme $(\mathbb{Z} \setminus F) \times (\mathbb{Z} \setminus F')$, $(m, -m)$ biçiminde noktalar içerir. Bu yüzden ters görüntü boş olmayan hiçbir açık küme içermez ve açık değildir.
2. $\mathbb{R}$'den $[0, \infty)$ üzerine giden $x \mapsto |x|$ dönüşümü süreklidir, $\{ x, -x \}$ yörüngeleri üzerinde sabittir ve başka hiçbir şeyi yapıştırmaz. Açık aralıkları $[0, \infty)$ içinde açık olan aralıklara gönderir, bu yüzden açıktır ve bir bölüm dönüşümüdür. @thm:spq-quotient-universal uygulanır.
3. $U A$, $U a$ kümelerinin birleşimidir ve $x \mapsto x a$ bir homeomorfizmadır (@exr:spq-translations).
:::

## Alıştırmalar

::: solution exr:spq-subspace-examples
1. $\{ n \} = \mathbb{Z} \cap (n - \tfrac12, n + \tfrac12)$ kümesi $\mathbb{Z}$ içinde açıktır, bu yüzden her alt küme açıktır.
2. $\{ 2 \} = A \cap (\tfrac32, \tfrac52)$ ve $[0, 1] = A \cap (-1, \tfrac32)$ kümeleri açıktır ve her biri ötekinin $A$ içindeki tümleyenidir. $\{ 1 \}$ kümesi $A$ içinde açık değildir: $1$ çevresindeki her açık aralık $[0, 1)$ içinden noktalar içerir.
:::

::: solution exr:spq-open-subspace
$B$, $X$ içinde açıksa $B = B \cap A$ kümesi $A$ içinde açıktır. $U$, $X$ içinde açık olmak üzere $B = U \cap A$ ise $B$, $X$'in iki açık kümesinin kesişimidir. $\mathbb{R}$ içindeki $A = [0, 1]$ için $B = A$ kümesi $A$ içinde açıktır ama $\mathbb{R}$ içinde açık değildir.
:::

::: solution exr:spq-three-factors
1. $U$, $V$, $W$ sırasıyla $X$, $Y$, $Z$ içinde açık olmak üzere $U \times V \times W$ kümeleri.
2. Dönüşüm birebir örtendir. Her $U \times V \times W$ temel kümesini $(X \times Y) \times Z$ uzayının $(U \times V) \times W$ temel kümesine gönderir ve $(U \times V) \times W$ kümeleri orada bir taban oluşturur. Bu yüzden dönüşüm ve tersi açık kümeleri açık kümelere gönderir.
:::

::: solution exr:spq-edge-words
1. Simit ve Klein şişesi için $V = 1$ ve $E = 2$ olduğundan $V - E + F = 0$ olur. Projektif düzlem için $V = 2$ ve $E = 2$ olduğundan sonuç $1$'dir. Möbius şeridi için $V = 2$ ve $E = 3$ olup iki serbest kenar vardır, sonuç $0$'dır.
2. Köşeler üç sınıf oluşturur, bu yüzden $V - E + F = 3 - 2 + 1 = 2$ olur. $a a^{-1}$ fermuarını kapatmak, tabanı çevresinde $b b^{-1}$ kenarı bulunan bir koni yapar. O fermuarı da kapatmak bir küre verir.
:::

::: solution exr:spq-product-closure
$x$ çevresindeki temel açık kümeler $x$ noktasında bir taban oluşturur ve $x$ çevresindeki her açık küme bunlardan birini içerir. Bu, ilk iddiayı verir. $x \in \prod_i \overline{A_i}$ olsun ve $\prod_i U_i$, $x$ çevresinde bir temel küme olsun. Her $U_i$, $x_i \in \overline{A_i}$ çevresinde açık bir kümedir, bu yüzden $A_i$ ile bir $a_i$ noktasında kesişir ve $(a_i)$, $\prod_i U_i \cap \prod_i A_i$ içinde yer alır. Yani $x$ kapanıştadır. $x \notin \prod_i \overline{A_i}$ ise bir $x_j \notin \overline{A_j}$ vardır ve $x_j$ çevresinde $A_j$ ile kesişmeyen açık bir $U_j$ bulunur. O zaman $p_j^{-1}(U_j)$, $x$ çevresinde açıktır ve $\prod_i A_i$ ile kesişmez.
:::

::: solution exr:spq-subspace-of-subspace
$B$'nin $A$ içindeki açık kümeleri, $U$, $X$ içinde açık olmak üzere $(U \cap A) \cap B$ kümeleridir. $B \subseteq A$ olduğundan bunlar $U \cap B$ kümeleridir, yani $B$'nin $X$ içindeki açık kümeleridir.
:::

::: solution exr:spq-hausdorff-product
1. $U$ ve $V$, $a$ ile $b$'yi $X$ içinde ayırıyorsa, $U \cap A$ ve $V \cap A$ onları $A$ içinde ayırır.
2. $\prod_i X_i$ içinde $x \ne y$ ise bir $j$ için $x_j \ne y_j$ olur. $x_j$ ve $y_j$ çevresindeki ayrık açık $U$ ve $V$ kümeleri, $x$ ve $y$ çevresinde ayrık açık $p_j^{-1}(U)$ ve $p_j^{-1}(V)$ kümelerini verir.
3. $x \ne y$ olmak üzere $(x, y)$ noktası, ancak ve ancak çevresindeki bir $U \times V$ temel kümesi köşegenle kesişmiyorsa, yani $U \cap V = \varnothing$ ise köşegenin kapanışının dışındadır.
:::

::: solution exr:spq-r-mod-q
$V$, $\mathbb{R}/\mathbb{Q}$ içinde boş olmayan açık bir küme olsun. O zaman $q^{-1}(V)$ açıktır, boş değildir ve yan kümelerin birleşimidir; bu yüzden bir aralığı ve onun rasyonel sayılarla bütün ötelemelerini içerir. Her $y$ gerçek sayısı böyle bir ötelemededir, çünkü $\mathbb{Q}$ yoğun olduğundan aralıktaki bir $x$ için $y - x \in \mathbb{Q}$ olur. Bu yüzden $q^{-1}(V) = \mathbb{R}$ ve $V$ bütün uzaydır.
:::

::: solution exr:spq-cone-suspension
1. $S^1 \times [0, 1]$'den $D^2$ üzerine giden $(p, t) \mapsto (1 - t) p$ dönüşümü, tanım kümesi kompakt olduğundan sürekli ve kapalıdır. $S^1 \times \{ 1 \}$ çemberinin tamamını $0$'a gönderir ve başka yerde birebirdir, çünkü $p$ ve $1 - t$, sıfırdan farklı bir noktanın yönü ve uzunluğudur. @thm:spq-quotient-universal uygulanır.
2. $S^1 \times [-1, 1]$'den $S^2$ üzerine giden $(p, t) \mapsto (\sqrt{1 - t^2}\, p, t)$ dönüşümünü kullanın. Üst ve alt çemberi iki kutba gönderir ve başka yerde birebirdir.
:::

::: solution exr:spq-translations
1. $x \mapsto x g$ dönüşümü süreklidir ve sürekli tersi $x \mapsto x g^{-1}$ dönüşümüdür. Ters alma dönüşümü süreklidir ve kendi tersidir.
2. $m(x, y) = x y^{-1}$ dönüşümü süreklidir ve $m(H \times H) \subseteq H$ olur. @prop:spq-product-closure ve @exr:tmap-closure-image gereğince $m(\overline{H} \times \overline{H}) = m(\overline{H \times H}) \subseteq \overline{H}$ olur. Yani $\overline{H}$ bir alt gruptur.
:::

::: solution exr:spq-lean
Mathlib, çarpımın evrensel özelliğini `continuous_pi_iff` olarak, bölüm dönüşümünün sürekliliğini ise `continuous_quot_mk` olarak verir:

```lean
example {Z : Type*} [TopologicalSpace Z] {ι : Type*} {X : ι → Type*}
    [∀ i, TopologicalSpace (X i)] (f : Z → ∀ i, X i) :
    Continuous f ↔ ∀ i, Continuous fun z => f z i :=
  continuous_pi_iff

example {X : Type*} [TopologicalSpace X] (r : X → X → Prop) :
    Continuous (Quot.mk r : X → Quot r) :=
  continuous_quot_mk
```
:::

::: solution exr:spq-quotient-universal
$f$ örten olduğundan her $y \in Y$, bir $x$ için $f(x)$ biçimindedir ve $g$, $f^{-1}(y)$ üzerinde sabit olduğundan $h(y) = g(x)$ değeri $x$ seçimine bağlı değildir. $h \circ f = g$ olan tek dönüşüm budur. $Z$ içinde açık bir $W$ için $f^{-1}(h^{-1}(W)) = g^{-1}(W)$ açıktır, bu yüzden $f$ bir bölüm dönüşümü olduğundan $h^{-1}(W)$ açıktır. Son kısımda, ilk kısmın $g$ ve $f$ için uygulanması, $k \circ g = f$ olan sürekli bir $k \colon Z \to Y$ verir. O zaman $k \circ h \circ f = f$ ve $h \circ k \circ g = g$ olur ve $f$ ile $g$ örten olduğundan $k \circ h$ ve $h \circ k$ birim dönüşümlerdir.
:::

::: solution exr:spq-box-fails
1. Bir $y$ noktası çevresindeki bir temel açık küme, sonlu sayıda $n_1, \dots, n_m$ koordinatını açık aralıklarla kısıtlar. Her koordinat dizisi yakınsıyorsa, $k$-inci nokta $k$ yeterince büyükken bu aralıkların her birinde, dolayısıyla temel kümede yer alır. Karşıtı, izdüşümler sürekli olduğundan geçerlidir. Burada $x_k$'nin her koordinatı $1/k \to 0$ olur.
2. $\prod_n (-1/n, 1/n)$ kutusu hiçbir $x_k$ içermez, çünkü $x_k$'nin $n = k$ koordinatı $1/k$'dir. $x_k$ kutu topolojisinde $y$'ye yakınsarsa daha kaba olan çarpım topolojisinde de yakınsar, bu yüzden madde 1 gereğince $y = 0$ olur. Dolayısıyla limit yoktur.
:::

::: solution exr:spq-projective-plane
$x \in S^2$ için $P(x) = x x^{T}$ olsun; bu, $x$'ten geçen doğru üzerine izdüşümün matrisidir. $P$ süreklidir ve ancak ve ancak $y = \pm x$ ise $P(x) = P(y)$ olur. Yani $P$, kompakt $S^2$'den $3 \times 3$ matrisler uzayındaki görüntüsü $M$ üzerine giden sürekli, kapalı bir örten dönüşümdür ve tam da yörüngeleri yapıştırır: $\mathbb{R}P^2 \cong M$. Şimdi $s(u, v) = (u, v, \sqrt{1 - u^2 - v^2})$, $D^2$'den $S^2$'nin kapalı üst yarısı üzerine giden dönüşüm olsun. Her $\{ x, -x \}$ yörüngesi bu yarıyla tek bir noktada ya da ekvatorun iki antipodal noktasında kesişir. Bu yüzden $P \circ s$, $D^2$'den $M$ üzerine giden sürekli, kapalı bir örten dönüşümdür ve tam da sınır çemberinin $x \sim -x$ ikililerini yapıştırır, dolayısıyla $D^2/{\sim} \cong M$ olur. Sınır çemberini dört yaya bölün: antipodal yaylar yapıştırılır ve $a b a b$ kelimesine sahip bir kare kenarlarını aynı biçimde yapıştırır.
:::

::: solution exr:spq-closed-subgroup
1. $(x, y) \mapsto x^{-1} y$ dönüşümü süreklidir ve $R$, kapalı $H$ kümesinin ters görüntüsüdür.
2. $q$, @prop:spq-orbit-open gereğince açıktır ve $U \times V$ temel açık kümesinin $q \times q$ altındaki görüntüsü açık olan $q(U) \times q(V)$ kümesidir.
3. $q(x) \ne q(y)$ olsun. O zaman $(x, y) \notin R$ olur ve $R$ kapalı olduğundan $(x, y)$ çevresinde $R$ ile kesişmeyen bir $U \times V$ vardır. Bu yüzden $q(U) \times q(V)$, $G/H$'nin köşegeniyle kesişmez, yani $q(U)$ ve $q(V)$ ayrıktır.
:::

::: solution exr:spq-two-origins
1. @prop:spq-two-origins gereğince $q(\mathbb{R} \times \{ 1 \})$ ve $q(\mathbb{R} \times \{ 2 \})$, $L$'yi örten açık $\mathbb{R}$ kopyalarıdır. $q$ açık olduğundan, iki kopyadaki rasyonel uçlu aralıkların görüntüleri sayılabilir bir taban oluşturur.
2. $0_1$'in her komşuluğu, @prop:spq-two-origins gereğince $0_2$'nin her komşuluğuyla kesişir.
3. İki dönüşüm de $q$'nun iki kopyanın sürekli içerme dönüşümleriyle bileşkesidir. Hausdorff bir uzaya giden iki sürekli $f$ ve $g$ dönüşümü bir $x$ noktasında farklıysa, $f(x)$ ve $g(x)$ çevresindeki ayrık açık kümeler, $x$ çevresinde $f \ne g$ olan açık bir küme verir. Yani ikisinin eşit olduğu küme kapalıdır ve yoğunsa ikisi her yerde eşittir.
:::

::: solution exr:spq-tychonoff
1. Bu, @exr:spq-box-fails alıştırmasındaki madde 1'dir; koordinatlar $S$ ile indekslenir.
2. $f_k(x) = x^k$ dönüşümleri süreklidir ve her noktada, $[0, 1)$ üzerinde $0$, $1$ noktasında $1$ olan dönüşüme yakınsar; bu dönüşüm sürekli değildir.
3. $\prod_n [0, 1/n)$ kutusu kutu topolojisinde açıktır ve hiçbir $f_k$ içermez, çünkü $f_k(k) = 1/k$ olur; @exr:spq-box-fails alıştırmasındaki gibi tek olası limit $0$'dır. Yani kutu topolojisi her noktadaki yakınsamayı betimlemez, madde 1 gereğince çarpım topolojisi ise betimler. Her noktadaki yakınsamaya çarpım topolojisinde yakınsama da denmesinin nedeni budur.
:::
