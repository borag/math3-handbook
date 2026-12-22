---
title: Kümeler olarak fonksiyonlar
source: content/F3-set-theory/02-relations-naturals/03-zrel-functions.md
source_hash: "a31b2637"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, bir $f \colon A \to B$ fonksiyonunu, $A$'nın her elemanına $B$'den tek bir eleman karşılık getiren bir kural olarak anlattı (@def:function) ve kuralın grafiğini bir sıralı ikili kümesi olarak çizdi. ZFC'de kümelerden başka kural yoktur, bu yüzden fonksiyon kendi grafiğidir. Bu hiçbir şey kaybettirmez: aynı grafiğe sahip iki fonksiyon her noktada aynı değeri verir, dolayısıyla F1'de de aynı fonksiyondu.

::: definition def:zrel-function (Fonksiyon)
Her $x \in \operatorname{dom} f$ için $(x, y) \in f$ koşulunu sağlayan tek bir $y$ bulunan $f$ bağıntısına *fonksiyon* denir. Bu $y$'yi $f(x)$ ile gösteririz. $A$'dan $B$'ye bir fonksiyon, $f \colon A \to B$ diye yazılır ve $\operatorname{dom} f = A$ ile $\operatorname{ran} f \subseteq B$ koşullarını sağlayan bir $f$ fonksiyonudur.
:::

::: lean def:zrel-function
:::

Koşul şunu söyler: $f$'nin birinci koordinatları aynı, ikinci koordinatları farklı olan iki ikilisi yoktur. @fig:zrel-function-graph içindeki resim bunu küçük bir fonksiyon için gösterir: $A \times B$ ızgarasında her sütunda $f$'nin tek bir noktası vardır.

::: figure fig:zrel-function-graph {fig=f3-zrel-function-graph width=0.9}
Sıralı ikililer kümesi olarak bir fonksiyon. Solda: $f(1) = x$, $f(2) = y$ ve $f(3) = x$ olan $f \colon \{1, 2, 3\} \to \{x, y\}$ fonksiyonu, oklarla. Sağda: aynı fonksiyon, $f = \{(1, x), (2, y), (3, x)\}$ kümesi olarak, yani $A \times B$'nin altı noktasından üçü. Her sütunda tek bir dolu nokta vardır ve bu, @def:zrel-function içindeki koşuldur.
:::

$f$ kümesi $A$ tanım kümesini belirler ama $B$ değer kümesini belirlemez: yukarıdaki fonksiyon aynı zamanda $\{1, 2, 3\}$'ten $\{x, y, z\}$'ye bir fonksiyondur. Değer kümesi önem taşıdığında, örneğin $f$'nin örten olduğunu söylerken, onu fonksiyonla birlikte adlandırırız: “$f \colon A \to B$ örtendir” gibi.

$f$ ve $g$ fonksiyonları, küme olarak eşitse eşittir. Genişleme aksiyomu gereğince bu, tanım kümeleri aynı olduğunda ve bu kümedeki her $x$ için $f(x) = g(x)$ olduğunda gerçekleşir. Kısım 2.2'deki $g \circ f$ bileşkesi, bir birebir örten fonksiyonun tersi ve $f \restriction C$ kısıtlaması, $f$ ve $g$ fonksiyon olduğunda F1'deki değerlerle birlikte fonksiyondur.

## Bütün fonksiyonların kümesi

::: proposition prop:zrel-functions-set (A'dan B'ye fonksiyonlar bir küme oluşturur)
Her $A$ ve $B$ kümesi için, elemanları $A$'dan $B$'ye fonksiyonlar olan tek bir $B^A$ kümesi vardır.
:::

::: proof
Her $f \colon A \to B$ fonksiyonu, $x \in A$ ve $y \in B$ olan $(x, y)$ ikililerinden oluşan bir kümedir, bu yüzden $f \subseteq A \times B$ ve $f \in \mathcal{P}(A \times B)$ olur. “$f$, $A$'dan $B$'ye bir fonksiyondur” ifadesi, $A$ ve $B$ parametrelerini içeren bir formüldür. Ayırma aksiyomu şunu verir:
$$ B^A = \{f \in \mathcal{P}(A \times B) : f \text{ bir fonksiyon, tanım kümesi } A \text{, değerleri şu kümede: } B\} . $$
Tekliği genişleme aksiyomu verir.
:::

::: lean prop:zrel-functions-set
:::

::: example ex:zrel-small-exponents (Küçük fonksiyon kümeleri)
1. $A = B = \{0, 1\}$ olsun. $A$'dan $B$'ye dört fonksiyon vardır: $\{(0, 0), (1, 0)\}$, $\{(0, 0), (1, 1)\}$, $\{(0, 1), (1, 0)\}$ ve $\{(0, 1), (1, 1)\}$. Yani $B^A$'nın $2^2 = 4$ elemanı vardır.
2. Her $B$ için boş küme, $\emptyset$'den $B$'ye bir fonksiyondur: bir sıralı ikililer kümesidir, tanım kümesi $\emptyset$'dir ve elemanları olmadığı için elemanlarına konan koşul sağlanır. Tek fonksiyon odur, bu yüzden $B^{\emptyset} = \{\emptyset\}$.
3. $A \ne \emptyset$ için $A$'dan $\emptyset$'ye fonksiyon yoktur, çünkü $A$'nın bir elemanının değeri yoktur. Yani $\emptyset^A = \emptyset$.
:::

$B^A$ gösterimi F1'deki sayımla uyuşur: $A$'nın $m$, $B$'nin $n$ elemanı varsa $B^A$'nın $n^m$ elemanı vardır. Kısım 2.4'teki doğal sayılarla $2 = \{0, 1\}$ olduğundan, $2^A$ kümesi $A$'dan $\{0, 1\}$'e fonksiyonların kümesidir. Böyle bir fonksiyon, $\{x \in A : f(x) = 1\}$ alt kümesinin gösterge fonksiyonudur. Bu da F1'in alt kümeleri saymak için kullandığı, $2^A$ ile $\mathcal{P}(A)$ arasındaki birebir örten fonksiyonu verir.

## Aileler, birleşimler ve çarpımlar

F1'deki bir $(A_i)_{i \in I}$ indisli ailesi artık tanım kümesi $I$ olan bir $i \mapsto A_i$ fonksiyonudur. Birleşimi, fonksiyonun görüntü kümesinin birleşimidir:
$$ \bigcup_{i \in I} A_i = \textstyle\bigcup \{A_i : i \in I\} , $$
ve bu, birleşim aksiyomu gereğince bir kümedir. Çarpımı, her $A_i$'den bir eleman seçen fonksiyonların kümesidir:
$$ \prod_{i \in I} A_i = \{f \in (\textstyle\bigcup_{i \in I} A_i)^I : f(i) \in A_i \text{ şu değerlerin her biri için: } i \in I\} . $$
Bu, @prop:zrel-functions-set ve ayırma aksiyomu gereğince bir kümedir. $I = \{0, 1\}$ için çarpım, $f(0) \in A_0$ ve $f(1) \in A_1$ olan $f$ fonksiyonlarının kümesidir ve $f \mapsto (f(0), f(1))$ dönüşümü $A_0 \times A_1$ üzerine birebir örten bir fonksiyondur. Yani iki çarpım bu birebir örten fonksiyon aracılığıyla örtüşür. Bir $(a_0, a_1, \dots)$ dizisi, tanım kümesi $\omega$ olan bir fonksiyondur. Uzunluğu $n$ olan bir liste ise tanım kümesi $n = \{0, \dots, n - 1\}$ olan bir fonksiyondur.

Boş olmayan kümelerin çarpımı da boş olmayan bir küme midir? Sonlu sayıda küme için evet: her kümeden birer birer bir eleman seçin, aksiyomlar fonksiyonu verir. Sonsuz bir aile için çarpımın bir elemanı, her $A_i$'den hiçbir kural olmadan bir eleman seçen bir fonksiyondur ve ZF böyle bir fonksiyonun var olduğunu her zaman ispatlayamaz. Seçim aksiyomu (@def:zfc-choice) var olduğunu söyler.

Seçimle cevap evettir. $\mathcal{F} = \{A_i : i \in I\}$, boş olmayan kümelerden oluşan bir küme olsun. Seçim aksiyomu, tanım kümesi $\mathcal{F}$ olan ve her $X \in \mathcal{F}$ için $c(X) \in X$ olan bir $c$ fonksiyonu verir. O zaman
$$ f = \{(i, y) \in I \times \textstyle\bigcup_{i \in I} A_i : y = c(A_i)\} $$
kümesi, $f(i) = c(A_i) \in A_i$ olan bir fonksiyondur, dolayısıyla $f$ çarpımın bir elemanıdır.

Bölüm 7 karşıtını ispatlar: boş olmayan kümelerin hiçbir çarpımı boş değilse seçim aksiyomu geçerlidir. Yani “boş olmayan kümelerin hiçbir çarpımı boş değildir” önermesi, seçim aksiyomunun bir başka biçimidir.

## Formüllerle verilen fonksiyonlar

Uygulamada bir fonksiyon çoğunlukla bir formülle verilir: $f(x)$, $\psi(x, y)$ koşulunu sağlayan tek $y$'dir. Bütün değerleri içeren bir $B$ kümesi biliyorsak ayırma aksiyomu $f = \{(x, y) \in A \times B : \psi(x, y)\}$ kümesini verir. Böyle bir $B$ bilmiyorsak değiştirme aksiyomu (@def:zfc-replacement) değerlerin kümesini verir ve sonra aynı adım işler. Kısım 2.5'teki ve Bölüm 4'teki özyinelemelerin, değerleri önceden verilmiş bir kümede yer almadığında değiştirme aksiyomuna ihtiyaç duyması bu yüzdendir.

::: check chk:zrel-functions
1. $\{(0, 1), (1, 1), (0, 0)\}$ bir fonksiyon mudur? $\{(0, 1), (1, 1)\}$ bir fonksiyon mudur?
2. $\{0, 1, 2\}^{\{0, 1\}}$ kümesinin kaç elemanı vardır? Bunlardan ikisini sıralı ikililer kümesi olarak yazın.
3. $A_0 = \{0\}$ ve $A_1 = \{0, 1\}$ için $\prod_{i \in \{0, 1\}} A_i$ çarpımını yazın.
:::
