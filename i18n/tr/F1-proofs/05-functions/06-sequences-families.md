---
title: Diziler ve aileler
source: content/F1-proofs/05-functions/06-sequences-families.md
source_hash: "b99d5bd4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$1, \tfrac12, \tfrac13, \tfrac14, \dots$ listesi sonsuza kadar sürer. Bir birinci terimi, bir ikinci terimi, bir üçüncü terimi vardır ve böyle devam eder. Listeyi bilmek, her $n$ için $n$ numaralı terimini bilmek demektir ve bu bir fonksiyondur. Bu kısımda diziler, sonlu listeler ve Bölüm 4'teki indisli aileler fonksiyon olarak okunur ve iki sonlu küme arasındaki fonksiyonlar sayılır.

## Diziler

::: definition def:sequence (Dizi)
Bir $a \colon \mathbb{N} \to A$ fonksiyonuna $A$ kümesinde bir **dizi** (sequence) denir. $a(n)$ değerini, yani $n$ indisli terimi, $a_n$ ile yazarız ve diziyi $(a_n)$ ya da $(a_n)_{n \in \mathbb{N}}$ biçiminde yazarız.
:::

::: lean def:sequence
:::

Bu kitapta $\mathbb{N} = \{0, 1, 2, \dots\}$ kümesi 0'dan başlar. Bazı diziler, $(\tfrac1n)_{n \geq 1}$ gibi, 1 indisinden başlar. Böyle bir dizi $\{1, 2, 3, \dots\}$ kümesi üzerinde bir fonksiyondur ve başka hiçbir şey değişmez.

::: example ex:fun-sequences (Fonksiyon olarak diziler)
1. $a_n = \tfrac{1}{n + 1}$ dizisi, $\mathbb{N}$'den $\mathbb{R}$'ye giden $n \mapsto \tfrac{1}{n + 1}$ fonksiyonudur. Terimleri $1$, $\tfrac12$, $\tfrac13$ ve böyle devam eder.
2. $b_n = (-1)^n$ dizisi, $\mathbb{N}$'den $\{-1, 1\}$'e giden bir fonksiyondur. Terimleri $1, -1, 1, -1, \dots$ olur ve görüntü kümesinin yalnızca iki elemanı vardır.
3. Fibonacci dizisinde $F_0 = 0$, $F_1 = 1$ ve $F_{n+2} = F_{n+1} + F_n$ olur. Terimleri $0, 1, 1, 2, 3, 5, 8$ ve böyle devam eder. Kural, her terimi kendinden önceki iki terimden verir. Bölüm 7, böyle bir kuralın $\mathbb{N}$ üzerinde tek bir fonksiyon tanımladığını gösteriyor.
:::

Bir dizinin grafiği, her doğal sayının üstünde bir tane olmak üzere $(n, a_n)$ noktalarından oluşan ayrı noktalar kümesidir. @fig:sequence-function içindeki resim bunu birinci örnek için gösteriyor. Noktalar arasında bir eğri yoktur: fonksiyonun $n = \tfrac12$ noktasında değeri yoktur.

::: figure fig:sequence-function {fig=f1-sequence-function width=0.65}
$a_n = \tfrac{1}{n + 1}$ dizisi, $\mathbb{N}$ üzerinde bir fonksiyon olarak. Grafiği $(n, a_n)$ noktalarının kümesidir ve $n$ büyüdükçe değerler 0'a doğru azalır.
:::

Bir dizi, $(-1)^n$ gibi, değerleri tekrar edebilir. Bu yüzden bir dizi, değerler kümesinden farklıdır. $1, 2, 1, 2, \dots$ ve $2, 1, 2, 1, \dots$ dizilerinin değerler kümesi aynıdır, $\{1, 2\}$. Ama 0 indisli terimleri farklı olduğu için bunlar farklı fonksiyonlardır.

## Sonlu listeler ve aileler

Bir $A$ kümesinde $n$ uzunluğunda bir $(x_1, x_2, \dots, x_n)$ listesi, $\{1, 2, \dots, n\}$ kümesinden $A$'ya giden bir fonksiyondur ve $i$ noktasındaki değeri $x_i$'dir. İki liste, uzunlukları aynıysa ve her yerdeki bileşenleri aynıysa eşittir. Bu, tanım kümesi $\{1, \dots, n\}$ olan fonksiyonlar için @prop:fun-equal-functions önermesindeki kuraldır. Özellikle bir $(a, b)$ sıralı ikilisi, $\{1, 2\}$ üzerinde bir fonksiyondur ve $A^n$ Kartezyen çarpımı, $\{1, \dots, n\}$'den $A$'ya giden fonksiyonların kümesidir.

@def:indexed-union tanımındaki indisli aileler de fonksiyondur. Bir $(A_i)_{i \in I}$ küme ailesi, $I$ indis kümesinin her $i$ indisine bir $A_i$ kümesi karşılık getirir. Yani tanım kümesi $I$ olan ve değerleri küme olan bir fonksiyondur. İndis kümesinin $\mathbb{N}$ ya da bir sayılar kümesi olması gerekmez. Örneğin başkentleri ülkelerle indisleyebiliriz.

## Fonksiyonları saymak

Sonlu bir $A$ kümesinden sonlu bir $B$ kümesine kaç fonksiyon vardır? $A = \{1, 2, 3\}$ ve $B = \{a, b\}$ alın. Bir fonksiyon 1 için bir değer, 2 için bir değer ve 3 için bir değer seçer ve her seçim $a$ ya da $b$'dir. Böylece $2 \cdot 2 \cdot 2 = 8$ fonksiyon vardır. Aynı sayım genel kuralı verir.

::: proposition prop:fun-count-functions (Fonksiyonların sayısı)
$\lvert A \rvert = m$ ve $\lvert B \rvert = n$ ise $A$'dan $B$'ye $n^m$ fonksiyon vardır.
:::

::: proof
$A = \{a_1, \dots, a_m\}$ yazın ve $a_i$'lerin hepsi birbirinden farklı olsun. @prop:fun-equal-functions gereğince bir $f \colon A \to B$ fonksiyonu, değerlerinin $(f(a_1), \dots, f(a_m))$ listesiyle aynı şeydir. Listenin $m$ bileşeninden her biri $B$'nin $n$ elemanından biridir. Böylece $n \cdot n \cdots n = n^m$ liste vardır ve $n^m$ fonksiyon vardır.
:::

::: lean prop:fun-count-functions
:::

Bu nedenle $A$'dan $B$'ye bütün fonksiyonların kümesi çoğunlukla $B^A$ diye yazılır. $m = 0$ durumu $n^0 = 1$ verir: boş kümeden $B$'ye tek bir fonksiyon vardır: grafiği boş küme olan boş fonksiyon. Her $a \in A$ için kontrol edilecek bir şey yoktur.

Kural, @prop:sets-power-set-size önermesindeki alt küme sayısını da açıklar. $A$'nın bir $S$ alt kümesi, $a \in S$ için $\chi_S(a) = 1$ ve $a \notin S$ için $\chi_S(a) = 0$ olan $\chi_S \colon A \to \{0, 1\}$ fonksiyonunu verir. Bu, $S$'nin gösterge fonksiyonudur. Farklı alt kümeler farklı fonksiyonlar verir ve her $\chi \colon A \to \{0, 1\}$ fonksiyonu $\chi^{-1}(\{1\})$ alt kümesinden gelir. Böylece $S \mapsto \chi_S$ kuralı, $\mathcal{P}(A)$ kümesinden, $A$'dan $\{0, 1\}$'e giden fonksiyonların kümesine birebir örten bir fonksiyondur. Bu kümenin $2^m$ elemanı vardır, dolayısıyla $\mathcal{P}(A)$'nın da $2^m$ elemanı vardır. @fig:power-set-cube içindeki resimde küpün köşeleri, değerlerinin listesi olarak yazılmış bu fonksiyonlardır.

Birebir fonksiyonları da sayabiliriz. $\{a_1, \dots, a_m\}$ kümesinden $B$'ye giden birebir bir fonksiyonda $f(a_1)$ için $n$ seçim vardır. Sonra $f(a_2)$, $f(a_1)$'den kaçınmak zorunda olduğu için $n - 1$ seçim vardır ve böyle devam eder. Böylece $n (n - 1) \cdots (n - m + 1)$ birebir fonksiyon vardır. $m > n$ ise güvercin yuvası ilkesi gereğince hiç yoktur.

::: check chk:fun-sequences
1. $c_n = n^2 - n$ dizisinin ilk beş terimini yazın ve $\mathbb{N}$'den $\mathbb{N}$'ye giden $n \mapsto n^2 - n$ fonksiyonunun birebir olup olmadığına karar verin.
2. $\{1, 2\}$ kümesinden $\{a, b, c\}$ kümesine kaç fonksiyon vardır? Bunların kaçı birebirdir? Kaçı örtendir?
3. $\{1, 2, 3, 4\}$ kümesinin hangi alt kümesinin gösterge fonksiyonunun değerler listesi $(0, 1, 1, 0)$'dır?
:::
