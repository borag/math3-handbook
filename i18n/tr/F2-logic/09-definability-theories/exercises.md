---
title: Alıştırmalar
source: content/F2-logic/09-definability-theories/exercises.md
source_hash: "985a853e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dfn-small-definable {level=1}
1. $\{0, 1, 2, 3\}$ kümesinin her alt kümesinin $(\{0, 1, 2, 3\}, <)$ yapısında tanımlanabilir olduğunu gösterin.
2. $C_4$, köşeleri $0, 1, 2, 3$ olan ve $i$ ile $i + 1$ arasında $4$ modülünde bir ayrıt bulunan çizge olsun. $C_4$ içinde tanımlanabilir alt kümelerin yalnızca $\emptyset$ ve $\{0, 1, 2, 3\}$ olduğunu gösterin. İpucu: @thm:dfn-automorphism.
3. $C_4$ köşelerinin hangi alt kümeleri, $0$ köşesi parametre olarak alındığında tanımlanabilir?
:::

::: exercise exr:dfn-which-complete {level=1}
Bu teorilerden hangileri tamdır? Her cevap için bir gerekçe verin.

1. $\operatorname{Th}(\mathbb{Z}, <)$.
2. Doğrusal sıralamaların teorisi.
3. Boş dilde $\operatorname{Cn}(\{ \forall x \, \forall y \, (x = y) \})$.
4. Boş dilde $\operatorname{Cn}(\emptyset)$.
5. $\mathrm{ACF}_3$.
6. Karakteristiği $0$ olan cisimlerin teorisi.
:::

::: exercise exr:dfn-two-rounds {level=1}
Ehrenfeucht-Fraïssé oyununu $(\mathbb{Z}, <)$ ve $(\mathbb{Q}, <)$ üzerinde oynayın.

1. $2$ turluk oyunu Kopyalayan'ın kazanmasını sağlayan bir strateji verin.
2. $3$ turluk oyunu Bozan'ın kazanmasını sağlayan bir strateji verin.
3. Bir yapıda doğru, ötekinde yanlış olan, niceleyici derecesi $3$ olan bir cümle bulun ve onu Bozan'ın hamleleriyle karşılaştırın.
:::

::: exercise exr:dfn-real-order {level=2}
$\{0\}$ ve $\{1\}$ kümelerinin ve $\{ (a, b) : a \leq b \}$ bağıntısının $(\mathbb{R}, +, \cdot)$ yapısında tanımlanabilir olduğunu gösterin. İpucu: bir gerçek sayı, ancak ve ancak bir kare olduğunda $\geq 0$ olur. $(\mathbb{R}, +, \cdot)$ yapısının her otomorfizmasının sıralamayı koruduğu sonucunu çıkarın.
:::

::: exercise exr:dfn-evens-z {level=2}
Çift sayılar kümesinin $(\mathbb{Z}, <)$ yapısında parametresiz tanımlanabilir olmadığını, $(\mathbb{Z}, +)$ yapısında ise parametresiz tanımlanabilir olduğunu gösterin. $\mathbb{Z}$'nin hangi alt kümeleri $(\mathbb{Z}, <)$ yapısında parametresiz tanımlanabilir?
:::

::: exercise exr:dfn-infinite-sets {level=2}
$\mathcal{L}$ boş dil olsun; böylece bir yapı boş olmayan bir küme olur ve formüller yalnızca $=$ kullanır. $T = \operatorname{Cn}(\{ \lambda_n : n \geq 1 \})$ olsun; burada $\lambda_n$, en az $n$ eleman bulunduğunu söyler. $T$'nin her sonsuz büyüklükte kategorik olduğunu ve $T$'nin tam olduğunu gösterin. Bu dilde $\operatorname{Th}(\mathbb{N})$ teorisini betimleyin.
:::

::: exercise exr:dfn-z-plus-z {level=2}
$\mathbb{Z} + \mathbb{Z}$, $\{0, 1\} \times \mathbb{Z}$ üzerinde, $i < j$ olduğunda ya da $i = j$ ve $a < b$ olduğunda $(i, a) < (j, b)$ olan sıralama olsun. Bu, $(\mathbb{Z}, <)$ yapısının arka arkaya gelen iki kopyasıdır. Her $n$ için $(\mathbb{Z}, <)$ ve $\mathbb{Z} + \mathbb{Z}$ üzerinde oynanan $n$ turluk oyunu Kopyalayan'ın kazandığını gösterin. İpucu: @prop:dfn-linear-orders-rank içindeki uzaklık stratejisini uyarlayın ve farklı kopyalardaki iki noktayı birbirinden uzak sayın. $(\mathbb{Z}, <) \equiv \mathbb{Z} + \mathbb{Z}$ sonucunu çıkarın.
:::

::: exercise exr:dfn-finite-structure {level=2}
$\mathcal{L}$ sonlu bir dil ve $\mathfrak{A}$ sonlu bir yapı olsun. Her $\mathfrak{B}$ yapısı için ancak ve ancak $\mathfrak{B} \cong \mathfrak{A}$ ise $\mathfrak{B}$ yapısı $\sigma$'yı sağlayacak biçimde bir $\sigma$ cümlesi bulun. $\operatorname{Th}(\mathfrak{A})$'nın her modelinin $\mathfrak{A}$'ya izomorf olduğunu ve elemanter denk olan iki sonlu yapının izomorf olduğunu çıkarın.
:::

::: exercise exr:dfn-z-not-categorical {level=2}
$\operatorname{Th}(\mathbb{Z}, <)$ teorisinin sayılabilir kategorik olmadığını gösterin. İpucu: @exr:dfn-z-plus-z alıştırmasını kullanın. Bu, $\operatorname{Th}(\mathbb{Z}, <)$ teorisinin tam olması ile neden çelişmez?
:::

::: exercise exr:dfn-compute {level=2 compute=true}
examples/F2/efgame içindeki `Winner`, `Rank` ve `Table` ile, $1 \leq m, k \leq 9$ için $L_m$ ve $L_k$ üzerinde oynanan $n$ turluk oyunu Kopyalayan'ın kazandığı en büyük $n \leq 4$ sayısını hesaplayın. Tabloyu yazdırın ve $m \neq k$ iken $(m, k)$ elemanı için bir formül bulun. Formülü @prop:dfn-linear-orders-rank ve @exr:dfn-linear-orders-sharp ile karşılaştırın. Sonra $4$ köşeli yol ile $C_4$ döngüsünü çizge olarak alıp bunlar üzerinde oynanan $2$ turluk oyunun kazananını hesaplayın.
:::

::: exercise exr:dfn-embed-q {level=3}
$(A, <)$ sayılabilir bir doğrusal sıralama olsun. Ancak ve ancak $h(a) < h(a')$ ise $a < a'$ olacak biçimde birebir bir $h \colon A \to \mathbb{Q}$ dönüşümü bulunduğunu gösterin. İpucu: @thm:dfn-cantor ispatının yalnızca ileri adımlarını kullanın.
:::

::: exercise exr:dfn-dlo-completions {level=3}
$T_0$, en az iki elemanlı yoğun doğrusal sıralamaların teorisi olsun; uç noktalar için hiçbir koşul yoktur.

1. $T_0$'ın sayılabilir bir modelinin $\mathbb{Q} \cap (0, 1)$, $\mathbb{Q} \cap [0, 1)$, $\mathbb{Q} \cap (0, 1]$ ve $\mathbb{Q} \cap [0, 1]$ sıralamalarından birine izomorf olduğunu gösterin.
2. $T_0$'ın tam olarak dört tam genişlemesi olduğunu çıkarın ve her birini ayıran bir cümle verin.
:::

::: exercise exr:dfn-linear-orders-sharp {level=3}
$L_m$, @prop:dfn-linear-orders-rank içindeki gibi $\{1, \dots, m\}$ sıralaması olsun. $m < 2^n - 1$ ve $m \neq k$ ise $L_m$ ve $L_k$ üzerinde oynanan $n$ turluk oyunu Bozan'ın kazandığını gösterin. İpucu: @prop:dfn-linear-orders-rank ispatındaki gibi $0$ ve $m + 1$ noktalarını ekleyin. $n$ üzerinde tümevarımla şunu ispatlayın: uçları eşleşmiş $[u, v]$ ve $[u', v']$ aralıklarının uzunlukları $g = v - u$ ve $g' = v' - u'$ olsun; $g \neq g'$ ve $\min(g, g') < 2^n$ ise, bu aralıkların içinde oynanan $n$ turluk oyunu Bozan kazanır. Tümevarım adımında Bozan daha uzun aralıkta oynasın.
:::

::: exercise exr:dfn-infinite-sets-qe {level=3}
$T$, @exr:dfn-infinite-sets alıştırmasındaki teori olsun. $T$'nin niceleyici eleme özelliğine sahip olduğunu gösterin. İpucu: @lem:dfn-qe-one içindeki gibi, $y = x_i$ ve $\neg y = x_i$ biçimindeki formüllerin bir tümel evetlemesinden $\exists y$'yi kaldırmak yeterlidir. Bir sonsuz kümenin parametreli tanımlanabilir alt kümelerinin sonlu kümeler ve onların tümleyenleri olduğunu çıkarın.
:::

::: exercise exr:dfn-ax-frobenius {level=3}
$p$ bir asal sayı olsun.

1. $\mathrm{ACF}_2$ içinde doğru, $\mathbb{C}$ içinde yanlış olan bir cümle bulun. Demek ki @lem:dfn-lefschetz içinde “sonsuz sayıda asal” ifadesi “bir asal” ile değiştirilemez.
2. $x \mapsto x^p$ dönüşümünün $K_p$'yi kendi içine götüren birebir bir dönüşüm olduğunu gösterin. İpucu: karakteristik $p$ iken $(a - b)^p = a^p - b^p$. @lem:dfn-ax-closure sonucundan, $K_p$'nin her elemanının bir $p$-inci kökü olduğunu çıkarın.
3. $\mathbb{F}_p(t)$, $t$ değişkenli ve katsayıları $\mathbb{F}_p$ içinde olan rasyonel fonksiyonların cismi olsun. $x \mapsto x^p$ dönüşümünün $\mathbb{F}_p(t)$ üzerinde birebir olduğunu ve $t$'nin bu dönüşümün görüntüsünde olmadığını gösterin.
:::

::: exercise exr:dfn-vaught {level=4 source=vaught1954}
[@vaught1954] içindeki testin ifadesini okuyun ve hipotezlerini @thm:dfn-vaught ile karşılaştırın. Testi kullanarak şunu ispatlayın. $\mathcal{L} = \{<, P\}$ olsun; $P$ tekli bir bağıntı sembolüdür ve $T$, $<$'nin uç noktası olmayan yoğun bir doğrusal sıralama olduğunu söylesin. $T$ ayrıca, herhangi iki eleman arasında $P$ içinde bir eleman ve $P$ içinde olmayan bir eleman bulunduğunu söylesin. $P$'yi koruyan bir ileri geri argümanıyla $T$'nin sayılabilir kategorik olduğunu ve $T$'nin tam olduğunu gösterin.
:::

::: exercise exr:dfn-ehrenfeucht {level=4 source=ehrenfeucht1961}
[@ehrenfeucht1961] elemanter denkliği oyunlarla ispatlar. @thm:dfn-ef kullanarak iki sonucu bu yolla ispatlayın.

1. Uç noktası olmayan herhangi iki yoğun doğrusal sıralama elemanter denktir; bunu @thm:dfn-cantor kullanmadan ispatlayın.
2. $\mathbb{N} + \mathbb{Z}$, bir $(\mathbb{N}, <)$ kopyasını bir $(\mathbb{Z}, <)$ kopyasının izlediği sıralama olsun. $(\mathbb{N}, <) \equiv \mathbb{N} + \mathbb{Z}$ olduğunu gösterin. Bu, aritmetiğin standart olmayan bir modelinin ilk sonsuz bloğuna kadar olan sıra tipidir ve Bölüm 10 ona geri dönecektir.
:::

::: exercise exr:dfn-langford {level=4 source=langford1926}
[@langford1926] yoğun sıralamalar için niceleyici eleme yapar. Yöntemi uç noktalı sıralamalara taşıyın. $T$, en küçük ve en büyük elemanı olan yoğun doğrusal sıralamaların teorisi olsun; dil $\{<, b, e\}$'dir ve $b$ ile $e$ iki uç nokta için sabitlerdir. $T$'nin niceleyici eleme özelliğine sahip olduğunu, @alg:dfn-dlo-qe yöntemini $b$ ve $e$ ek sınırlarıyla uygulayarak gösterin. Sabitler olmadan, $\forall y \, (x = y \vee x < y)$ formülünün $T$ içinde niceleyicisiz bir formüle denk olmadığını gösterin.
:::
