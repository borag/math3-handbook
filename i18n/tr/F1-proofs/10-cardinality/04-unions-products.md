---
title: Birleşimler ve çarpımlar
source: content/F1-proofs/10-cardinality/04-unions-products.md
source_hash: "a5c9f65b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki gibi iki otelin her biri dolu olsun ve ikisi de kış için kapansın. Tek bir otel, ikisinin de bütün misafirlerini alabilir mi? Evet: birinci otelin misafirlerini çift numaralı odalara, ikincinin misafirlerini tek numaralı odalara yerleştirin. Peki her doğal sayı için bir tane olmak üzere sonsuz sayıda dolu otel olsaydı? Bu kısım cevabın yine evet olduğunu ve ispatın seçim aksiyomunun küçük bir parçasına ihtiyaç duyduğunu gösterir.

## Çarpımlar ve sonlu birleşimler

::: proposition prop:card-product-countable (Sayılabilir kümelerin çarpımları)
$A$ ve $B$ sayılabilir ise $A \times B$ sayılabilirdir.
:::

::: proof
@prop:countable-iff-injection gereğince $f \colon A \to \mathbb{N}$ ve $g \colon B \to \mathbb{N}$ birebir fonksiyonlarını alın. $h \colon A \times B \to \mathbb{N}$ fonksiyonunu, @prop:card-pairing içindeki $\pi$ eşlemesiyle $h(a, b) = \pi(f(a), g(b))$ olarak tanımlayın. $h(a, b) = h(a', b')$ ise $\pi$ birebir olduğu için $(f(a), g(b)) = (f(a'), g(b'))$ olur, yani $f(a) = f(a')$ ve $g(b) = g(b')$ olur, dolayısıyla $a = a'$ ve $b = b'$ bulunur. Demek ki $h$ birebirdir ve $A \times B$ sayılabilirdir.
:::

::: lean prop:card-product-countable
:::

$k$ üzerinden tümevarımla, sayılabilir kümelerin $A_1 \times \dots \times A_k$ çarpımı sayılabilirdir. Örneğin uzayda koordinatları tam sayı olan noktaların kümesi $\mathbb{Z}^3$ sayılabilirdir; her $k$ için $\mathbb{Q}^k$ de sayılabilirdir.

::: proposition prop:card-union-two (İki sayılabilir kümenin birleşimi)
$A$ ve $B$ sayılabilir ise $A \cup B$ sayılabilirdir.
:::

::: proof
$f \colon A \to \mathbb{N}$ ve $g \colon B \to \mathbb{N}$ birebir fonksiyonlarını alın. $h \colon A \cup B \to \mathbb{N}$ fonksiyonunu şöyle tanımlayın:
$$ h(x) = \begin{cases} 2 f(x) & \text{eğer } x \in A, \\ 2 g(x) + 1 & \text{eğer } x \in B \setminus A. \end{cases} $$
İki durum çakışmadığı için $A \cup B$ kümesinin her elemanı tek bir değer alır. $h(x) = h(y)$ olsun. Değer çift sayı ise $x, y \in A$ ve $2f(x) = 2f(y)$ olur, yani $x = y$ bulunur. Değer tek sayı ise $x, y \in B$ ve $2g(x) + 1 = 2g(y) + 1$ olur, yani $x = y$ bulunur. Demek ki $h$ birebirdir.
:::

::: lean prop:card-union-two
:::

İspat, iki otel için kış planıdır. Tümevarımla, sonlu sayıda sayılabilir kümenin birleşimi sayılabilirdir.

## Sayılabilir birleşimler

::: proposition prop:card-countable-union (Sayılabilir kümelerin sayılabilir birleşimleri)
$(A_k)_{k \in \mathbb{N}}$ sayılabilir kümelerden oluşan bir aile olsun. O zaman $\bigcup_{k \in \mathbb{N}} A_k$ birleşimi sayılabilirdir.
:::

::: proof
$U = \bigcup_{k} A_k$ ve $K = \{k \in \mathbb{N} \mid A_k \neq \varnothing\}$ olsun. $K$ boşsa $U$ boştur ve sayılabilirdir. Değilse her $k \in K$ için örten bir $g_k \colon \mathbb{N} \to A_k$ fonksiyonu seçin; @prop:countable-iff-injection gereğince böyle bir fonksiyon vardır. $G \colon K \times \mathbb{N} \to U$ fonksiyonunu $G(k, n) = g_k(n)$ olarak tanımlayın. Her $x \in U$ bir $A_k$ kümesinde yer alır, yani $k \in K$ ve bir $n$ için $x = g_k(n)$ olur. Demek ki $G$ örtendir. $K \times \mathbb{N}$ kümesi $\mathbb{N} \times \mathbb{N}$ kümesinin bir alt kümesidir, dolayısıyla @prop:card-pairing ve @cor:card-subset-countable gereğince sayılabilirdir. Bu yüzden @cor:card-image-countable gereğince $U$ sayılabilirdir.
:::

::: lean prop:card-countable-union
:::

Oteller için: $k$ numaralı otelin $n$ numaralı misafiri $\pi(k, n)$ numaralı odaya gider. Her odaya en çok bir misafir düşer ve bazı otellerde yalnızca birkaç misafir varsa bazı odalar boş kalır.

::: remark rem:card-countable-choice (Seçim aksiyomunun devreye girdiği yer)
İspat her $k$ için bir $g_k$ örten fonksiyonu seçer, yani sonsuz sayıda seçim yapar ve hangi örten fonksiyonun alınacağını söyleyen bir kural yoktur. Her $A_k$ kümesinin birçok listesi vardır ve hipotezde bunlardan birini seçen hiçbir şey yoktur. Böyle bir seçimler dizisinin yapılabileceğini söyleyen ilkeye sayılabilir seçim aksiyomu denir. Bu, Bölüm 5'teki seçim aksiyomunun zayıf bir biçimidir. 1963'te Solomon Feferman ve Azriel Lévy, seçimin hiçbir biçimi olmadan kümelerin olağan aksiyomlarının bu önermeyi ispatlayamadığını gösterdi. Bu aksiyomlar $\mathbb{R}$ kümesinin sayılabilir kümelerin sayılabilir bir birleşimi olma olasılığını bile dışlayamaz. Uygulamada kümeler genellikle listeleriyle birlikte gelir ve o zaman hiçbir seçime gerek kalmaz. Örneğin $\mathbb{Q} = \bigcup_{b \geq 1} \{\frac ab \mid a \in \mathbb{Z}\}$ olur ve her parçanın $a \mapsto \frac{z(a)}{b}$ listesi bir formülle verilir. Matematikçiler ve Lean'in Mathlib kütüphanesi seçim aksiyomunu kabul eder, bu kitap da öyle. Bir ispat onu kullandığında bunu söyleriz.
:::

## Sonlu listeler

::: proposition prop:card-finite-sequences (Doğal sayıların sonlu listeleri)
$L$, doğal sayılardan oluşan, uzunluğu $k \geq 0$ olan her türlü sonlu $(a_1, \dots, a_k)$ listesinin kümesi olsun. O zaman $L$ sayılabilir sonsuzdur.
:::

::: proof
$p_1 = 2$, $p_2 = 3$, $p_3 = 5, \dots$ asal sayıları artan sırayla yazın. $(a_1, \dots, a_k)$ listesini
$$ c(a_1, \dots, a_k) = p_1^{a_1 + 1} \, p_2^{a_2 + 1} \cdots p_k^{a_k + 1} , $$
sayısına, boş listeyi de $c() = 1$ sayısına gönderin. İki listenin aynı $N$ değerini aldığını varsayalım. Aritmetiğin temel teoremi (@thm:fundamental-theorem-arithmetic) gereğince $N$ sayısının asal çarpanlara tek bir ayrılışı vardır. Her $a_i + 1$ üssü en az 1 olduğu için listenin uzunluğu, $N$ sayısını bölen asalların sayısıdır ve bu asallar $p_1, \dots, p_k$ olur. $a_i$ bileşeni, $p_i$ asalının üssünden bir eksiktir. Demek ki iki liste eşittir ve $c$ birebirdir. Dolayısıyla $L$ sayılabilirdir ve uzunluğu 1 olan $(n)$ listeleri zaten $\mathbb{N}$ kümesinin bir kopyasını oluşturduğu için $L$ sonsuzdur.
:::

::: lean prop:card-finite-sequences
:::

Örneğin $c(2, 0, 1) = 2^3 \cdot 3^1 \cdot 5^2 = 600$ olur ve $90 = 2 \cdot 3^2 \cdot 5$ sayısı $c(0, 1, 0)$ değeridir. $10 = 2 \cdot 5$ sayısını 3 bölmediği için bu sayı $c$ fonksiyonunun bir değeri değildir ve buna izin vardır: $c$ birebirdir, örten değildir. Üsler $a_i$ değil $a_i + 1$ alınır, çünkü böylece sıfır olan bir bileşen de asalını çarpanlara ayrılışta bırakır ve $(1)$ ile $(1, 0)$ listeleri farklı sayılar, yani $4$ ve $12$ alır.

Önermenin birçok sonucu vardır. Her sonlu metin, harflerden oluşan sonlu bir listedir ve herhangi bir sonlu alfabenin harfleri numaralandırılabilir. Demek ki herhangi bir sonlu alfabede yazılmış bütün sonlu metinlerin kümesi sayılabilirdir. Buna, herhangi birinin herhangi bir zamanda yazabileceği bütün kitaplar, bütün ispatlar ve bütün bilgisayar programları dâhildir.

::: example ex:card-polynomials (Tam sayı katsayılı polinomlar)
Katsayıları tam sayı olan $c_0 + c_1 x + \dots + c_k x^k$ polinomu, katsayılarının $(c_0, \dots, c_k)$ listesiyle verilir. @ex:card-integers içindeki $z \colon \mathbb{N} \to \mathbb{Z}$ birebir örten fonksiyonuyla bu listeler doğal sayı listelerine karşılık gelir. Demek ki tam sayı katsayılı polinomların $\mathbb{Z}[x]$ kümesi sayılabilirdir. @exr:card-algebraic-countable, bu polinomların kökü olan sayıların sayılabilir bir küme oluşturduğunu göstermek için bunu kullanır.
:::

::: pitfall pit:card-infinite-product
Bu kısımdaki çarpımların sonlu sayıda çarpanı vardır. Doğal sayıların bütün sonsuz dizilerinin kümesi, yani $\mathbb{N} \times \mathbb{N} \times \cdots$ sonsuz çarpımı sayılabilir değildir; 0 ve 1'lerden oluşan sonsuz dizilerin kümesi de sayılabilir değildir. Bir sonraki kısım bunu ispatlar. Sonlu listeler sayılabilirdir, sonsuz diziler değildir.
:::

::: pitfall pit:card-union-uncountable-index
@prop:card-countable-union, $\mathbb{N}$ ile indislenmiş bir aile hakkındadır. Her birinin tek elemanı olan sayılamaz sayıda kümenin birleşimi sayılamaz olabilir: $\mathbb{R} = \bigcup_{x \in \mathbb{R}} \{x\}$.
:::

::: check chk:card-unions
1. Sayılabilir sonsuz sayıda otelin olduğu kış planında 3 numaralı otelin 2 numaralı misafirinin odasını hesaplayın.
2. $c(a_1, \dots, a_k) = 2^2 \cdot 3^4 \cdot 5 = 1620$ olacak şekilde $(a_1, \dots, a_k)$ listesini bulun.
3. Koordinatları rasyonel olan düzlem noktalarının kümesi neden sayılabilirdir?
:::
