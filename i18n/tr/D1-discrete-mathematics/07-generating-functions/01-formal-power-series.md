---
title: Dizilerin kuvvet serisi olarak yazılması
source: content/D1-discrete-mathematics/07-generating-functions/01-formal-power-series.md
source_hash: "918b44ba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Binom teoremine (@prop:bin-expansion) göre $(1 + x)^n$ polinomu, Pascal üçgeninin $n$. satırının tamamını taşır: $x^k$'nin katsayısı $\binom{n}{k}$'dir. Böylece polinomlarla yapılan cebir, sayılar hakkında olgular verir. Örneğin $(1 + x)^m (1 + x)^n = (1 + x)^{m+n}$ olur. Soldaki $x^k$ katsayısı $\binom{m}{j}\binom{n}{k-j}$ çarpımlarını toplar, sağdaki katsayı ise $\binom{m+n}{k}$'dir. Bu, hiç sayma yapmadan elde edilen Vandermonde özdeşliğidir (@thm:vandermonde). Bir polinomun yalnızca sonlu sayıda katsayısı vardır. Sonsuz bir diziyi tutmak için sonsuz terimli toplamlara ihtiyacımız var.

## Formal kuvvet serileri

::: definition def:formal-power-series (Formal kuvvet serisi)
Gerçek sayılardan oluşan bir $(a_0, a_1, a_2, \dots)$ dizisine **formal kuvvet serisi** (formal power series) denir ve dizi şöyle yazılır:
$$ A(x) = \sum_{n \ge 0} a_n x^n = a_0 + a_1 x + a_2 x^2 + \dots . $$
$a_n$ sayısı, $A(x)$ içinde $x^n$'nin katsayısıdır ve onu $[x^n] A(x)$ diye yazarız. İki formal kuvvet serisinin $x^n$ katsayıları her $n \ge 0$ için aynıysa bu iki seri eşittir.
:::

::: lean def:formal-power-series
:::

$x$ harfi, katsayıların yerlerini işaretleyen bir semboldür. Bir sayı değildir ve bu bölümde, Kısım 7'deki Bağlantı dışında, yerine hiçbir sayı koymayız. Bu yüzden yakınsaklık sorusu ortaya çıkmaz: $\sum_{n \ge 0} n! \, x^n$, hiçbir $x \ne 0$ için yakınsamasa da diğerleri kadar geçerli bir formal kuvvet serisidir. Polinom, sıfırdan farklı katsayısı sonlu sayıda olan bir formal kuvvet serisidir. Katsayılar karmaşık sayılar da olabilir; aşağıdaki bütün kurallar aynı kalır. Karışıklık olmadığında “formal kuvvet serisi” yerine “seri” deriz.

::: definition def:ordinary-generating-function (Sıradan üreteç fonksiyon)
$\sum_{n \ge 0} a_n x^n$ formal kuvvet serisine $(a_n)_{n \ge 0}$ dizisinin **sıradan üreteç fonksiyon**u (ordinary generating function) denir.
:::

::: lean def:ordinary-generating-function
:::

Yani bir dizi ile üreteç fonksiyonu, iki biçimde yazılmış aynı nesnedir. “Sıradan” sözü onu Kısım 6'daki üstel üreteç fonksiyonlardan ayırır ve karışıklık olmadığında onu yazmayız. Bazı ilk örnekler:

- $1, 1, 1, \dots$ dizisinin üreteç fonksiyonu $\sum_{n \ge 0} x^n = 1 + x + x^2 + \dots$ serisidir;
- $\binom{n}{0}, \binom{n}{1}, \dots, \binom{n}{n}, 0, 0, \dots$ dizisinin üreteç fonksiyonu $(1 + x)^n$'dir;
- Fibonacci sayılarının $0, 1, 1, 2, 3, 5, 8, \dots$ dizisinin üreteç fonksiyonu $F(x) = \sum_{n \ge 0} F_n x^n$'dir; Kısım 3 bunu bir kesir olarak yazar;
- $\{0, 1\}$ alfabesi üzerinde, yan yana iki tane 1 içermeyen $n$ uzunluklu kelimelerin sayısı $a_n$, $1 + 2x + 3x^2 + 5x^3 + \dots$ serisini verir.

## Toplamlar ve çarpımlar

Seriler terim terim toplanır ve sayılarla çarpılır: $A(x) + B(x)$ içinde $x^n$'nin katsayısı $a_n + b_n$, $c A(x)$ içinde ise $c a_n$'dir. Çarpım, polinomların çarpımını taklit eder. $\sum a_i x^i$ ile $\sum b_j x^j$'yi çarpmak için her terimi her terimle çarpın ve aynı kuvvetleri bir araya getirin: $a_i x^i \cdot b_j x^j = a_i b_j x^{i+j}$. $i + j = n$ olan terimler sonlu sayıdadır, bu yüzden $x^n$'nin katsayısı sonlu bir toplamdır.

::: proposition prop:convolution-product (Konvolüsyon olarak çarpım)
$A(x) = \sum a_n x^n$ ile $B(x) = \sum b_n x^n$ serilerinin çarpımını, katsayıları şöyle olan $A(x) B(x) = \sum c_n x^n$ serisi olarak tanımlayın:
$$ c_n = \sum_{k=0}^{n} a_k b_{n-k} = a_0 b_n + a_1 b_{n-1} + \dots + a_n b_0 . $$ {#eq:gf-convolution}
Bu çarpım, polinomların çarpımıyla uyumludur; değişmeli ve birleşmelidir. Toplama üzerine dağılır ve $1 = 1 + 0x + 0x^2 + \dots$ serisi onun birim elemanıdır.
:::

::: proof
Polinomlarda çarpımdaki $x^n$ katsayısı aynı toplamdır; yalnızca büyük indisler için $a_k = 0$ ya da $b_{n-k} = 0$ olur. @eq:gf-convolution toplamı, $i + j = n$ olan $i, j \ge 0$ tam sayı ikilileri $(i, j)$ üzerinden $a_i b_j$ değerlerinin toplamıdır. $A$ ile $B$'nin yerlerini değiştirdiğimizde bu tanım değişmez, bu yüzden çarpım değişmelidir. $(A(x) B(x)) C(x)$ içinde $x^n$'nin katsayısı şudur:
$$ \sum_{k + l = n} \Bigl( \sum_{i + j = k} a_i b_j \Bigr) c_l = \sum_{i + j + l = n} a_i b_j c_l , $$
Bu, $i + j + l = n$ olan $i, j, l \ge 0$ tam sayı üçlüleri $(i, j, l)$ üzerinden alınan bir toplamdır. $A(x) (B(x) C(x))$ için aynı hesap aynı toplamı verir, bu yüzden çarpım birleşmelidir. $A(x)(B(x) + C(x))$ içinde $x^n$'nin katsayısı $\sum a_k (b_{n-k} + c_{n-k})$'dır ve bu, $A(x) B(x) + A(x) C(x)$ içindeki katsayıdır. Son olarak, $1$ ile çarpımda $c_n = 1 \cdot a_n$ olur.
:::

::: lean prop:convolution-product
:::

@eq:gf-convolution ile $(a_n)$ ve $(b_n)$ dizilerinden yapılan $(c_n)$ dizisi, iki dizinin konvolüsyonudur. @fig:gf-convolution içindeki resim, terimlerinin nereden geldiğini gösterir. $a_i b_j$ çarpımlarını bir tabloya yazın: $i$ sütunlar boyunca, $j$ satırlar boyunca olsun. O zaman $c_n$, $i + j = n$ köşegenindeki tablo elemanlarının toplamıdır.

::: figure fig:gf-convolution {fig=d1-convolution width=0.85}
$a_i b_j$ çarpımları bir tabloda; $i$ sütunlar boyunca, $j$ satırlar boyunca. $A(x) B(x)$ içinde $x^n$'nin $c_n$ katsayısı, $i + j = n$ köşegeni boyunca alınan toplamdır; boyalı köşegen $c_4$'ü verir. $a_i = i + 1$ ve $b_j = 1$ için toplamlar $c_n = 1 + 2 + \dots + (n + 1)$ olur.
:::

$x^m$ ile çarpmak bir seriyi kaydırır: $x^m A(x) = \sum_{n \ge m} a_{n-m} x^n$. Özel olarak, $x^m A(x)$ içinde $n < m$ için $x^n$'nin katsayısı 0'dır.

## Çarpımın sayma anlamı

Üreteç fonksiyonların saymaya yaramasının nedeni konvolüsyondur. Bir $\mathcal{A}$ sınıfının her nesnesinin $\{0, 1, 2, \dots\}$ içinden bir sayı olan bir büyüklüğü olsun ve büyüklüğü $k$ olan nesne sayısı tam olarak $a_k$ olsun. $\mathcal{B}$ de bu türden ikinci bir sınıf olsun ve büyüklüğü $k$ olan $b_k$ nesnesi olsun. $\alpha$ nesnesi $\mathcal{A}$'dan, $\beta$ nesnesi $\mathcal{B}$'den olmak üzere, büyüklüklerinin toplamı $n$ olan $(\alpha, \beta)$ ikililerini sayın. $\alpha$'nın $k$ büyüklüğü üzerinden toplama ilkesiyle ve her $k$ için çarpma ilkesiyle bunların sayısı $\sum_{k} a_k b_{n-k}$'dır. Demek ki ikililerin, büyüklüklerin toplamına göre sayılan üreteç fonksiyonu, iki üreteç fonksiyonun çarpımıdır. Kural, @prop:convolution-product ile üçlülere ve daha uzun demetlere genişler. İki örnek bunun işleyişini gösterir.

::: example ex:gf-dice (İki zar)
Bir zar $1, \dots, 6$ değerlerinden birini gösterir, her birini tek bir yolla. Bu yüzden nokta sayısına göre üreteç fonksiyonu $x + x^2 + \dots + x^6$'dır. Bir kırmızı ve bir mavi zarın toplam $n$ nokta göstermesinin yollarının sayısı, şu ifadede $x^n$'nin katsayısıdır:
$$ (x + x^2 + \dots + x^6)^2 = x^2 + 2x^3 + 3x^4 + 4x^5 + 5x^6 + 6x^7 + 5x^8 + 4x^9 + 3x^{10} + 2x^{11} + x^{12} . $$
Böylece 7 nokta, 36 yolun 6'sında gelir. @exr:gf-sicherman, aynı toplam tablosunu veren iki başka zar ister.
:::

::: example ex:gf-binary-words (Yan yana iki tane 1 içermeyen kelimeler)
Yukarıdaki listedeki gibi, $a_n$, $\{0, 1\}$ üzerinde yan yana iki tane 1 içermeyen $n$ uzunluklu kelimelerin sayısı olsun. Böyle bir kelimeyi her 0'dan sonra kesin. Her parça $0$ ya da $10$ olur; yalnızca son parça boş ya da $1$ olabilir. Yani bir kelime, büyüklükleri 1 ve 2 olan parçaların bir dizisi ve onu izleyen büyüklüğü 0 ya da 1 olan bir kuyruktan oluşur. Toplam büyüklüğü $m$ olan, büyüklükleri 1 ve 2 olan parça dizileri, Bölüm 6'daki bir şeridin döşemeleridir ve $F_{m+1}$ ile sayılır (@prop:rec-square-domino). Kuyruğun üreteç fonksiyonu $1 + x$'tir. Üreteç fonksiyonlar için çarpma ilkesiyle $a_n = F_{n+1} + F_n = F_{n+2}$ bulunur.
:::

## Türevler

Analizde $x^n$'nin türevi $n x^{n-1}$'dir. Bu kuralı, limit kullanmadan bir tanım olarak kopyalarız.

$A(x) = \sum_{n \ge 0} a_n x^n$ serisinin türevi şu formal kuvvet serisidir:
$$ A'(x) = \sum_{n \ge 1} n a_n x^{n-1} = \sum_{n \ge 0} (n + 1) a_{n+1} x^n . $$

::: proposition prop:gf-derivative (Türev için kurallar)
$A(x)$ ve $B(x)$ formal kuvvet serileri ve bir $c$ sayısı için şunlar doğrudur:
$$ (A + B)' = A' + B' , \qquad (cA)' = c A' , \qquad (AB)' = A'B + AB' . $$
Bir serinin türevi, ancak ve ancak seri bir $a_0$ sabiti ise 0'dır.
:::

::: proof
İlk iki kural her katsayıda ayrı ayrı geçerlidir. Çarpım için, $(AB)'$ içinde $x^n$'nin katsayısı, $AB$ içindeki $x^{n+1}$ katsayısının $(n + 1)$ katıdır, yani şudur:
$$ (n + 1) \sum_{k=0}^{n+1} a_k b_{n+1-k} = \sum_{k=0}^{n+1} k \, a_k b_{n+1-k} + \sum_{k=0}^{n+1} (n + 1 - k) \, a_k b_{n+1-k} . $$
İlk toplamda $k = 0$ terimi sıfırdır ve $k \ge 1$ için terim $(k a_k) b_{n-(k-1)}$'dir; yani ilk toplam, $A' B$ içindeki $x^n$ katsayısıdır. Aynı biçimde ikinci toplam, $A B'$ içindeki $x^n$ katsayısıdır. Son olarak, $A' = 0$ her $n \ge 0$ için $(n + 1) a_{n+1} = 0$ demektir, yani her $m \ge 1$ için $a_m = 0$.
:::

::: lean prop:gf-derivative
:::

Tümevarımla, çarpım kuralı her $k \ge 1$ için $(A^k)' = k A^{k-1} A'$ verir. Türev, $a_n$ ve $n a_n$ gibi diziler arasında geçiş yapmamızı sağlar ve Kısım 4 onu Catalan sayılarını bulmak için kullanır.

::: check chk:gf-formal
1. $(1 + 2x + 3x^2 + 4x^3)(1 - x + x^2 - x^3)$ çarpımında $x^3$'ün katsayısını bulun.
2. $x^2 (1 + x)^4$ içinde $x^5$'in katsayısı nedir?
3. $\sum_{n \ge 0} x^n$ serisinin türevini bulun ve katsayılarını yazın.
:::
