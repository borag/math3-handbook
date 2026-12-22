---
title: İkililerin kümesi olarak bağıntılar
source: content/F1-proofs/06-relations/01-relations-as-pairs.md
source_hash: "812af78f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1'den 6'ya kadar olan sayıları alın ve her ikili için ilk sayının ikincisini bölüp bölmediğini sorun. 2 sayısı 6'yı böler ama 6 sayısı 2'yi bölmez. 1 sayısı altı sayının her birini böler. Bütün cevapları kaydetmek için, cevabın evet olduğu $(a, b)$ ikililerini sıralamak yeter. Bu liste bağıntının kendisidir.

## Tanım

::: definition def:relation (Bağıntı)
$A$ ve $B$ birer küme olsun. $A$'dan $B$'ye bir **bağıntı** (relation), $A \times B$ Kartezyen çarpımının bir $R$ alt kümesidir. $(a, b) \in R$ olduğunda $a \mathrel{R} b$ yazarız ve $a$'nın $b$ ile ilişkili olduğunu söyleriz. $A$'dan $A$'ya bir bağıntıya $A$ üzerinde bağıntı denir.
:::

::: lean def:relation
:::

Demek ki bir bağıntı sıralı ikililerin kümesidir, başka bir şey değildir. Tanım bir formül ya da kural istemez. $A \times B$'nin her alt kümesi bir bağıntıdır, boş küme ve çarpımın tamamı da öyle. Uygulamada bir bağıntıyı çoğu zaman bir koşulla veririz. O zaman $R$, koşulu sağlayan ikililerin kümesidir.

::: example ex:rel-divides (Altı sayıda bölünebilme)
$A = \{1, 2, 3, 4, 5, 6\}$ olsun ve $a \mathrel{D} b$, $a$'nın $b$'yi böldüğü anlamına gelsin. O zaman $D$, şu 14 ikilinin kümesidir:
$$ \begin{gathered} (1,1), (1,2), (1,3), (1,4), (1,5), (1,6), (2,2), (2,4), (2,6), \\ (3,3), (3,6), (4,4), (5,5), (6,6) . \end{gathered} $$
Örneğin $2 \mathrel{D} 4$ doğrudur, $4 \mathrel{D} 2$ ise doğru değildir.
:::

::: example ex:rel-everyday (Bildiğiniz bağıntılar)
1. $\mathbb{R}$ üzerindeki $<$ bağıntısı, $x < y$ olan $(x, y)$ ikililerinin kümesidir. Düzlemde bu, $y = x$ doğrusunun üstündeki yarı düzlemdir.
2. Bir $X$ kümesinin kuvvet kümesi $\mathcal{P}(X)$ üzerinde kapsama, $S \subseteq T$ olan $(S, T)$ ikililerinin bağıntısıdır.
3. $P$ bir kasabadaki insanların kümesi, $L$ da oradaki dillerin kümesi olsun. “$p$ kişisi $\ell$ dilini konuşur” $P$'den $L$'ye bir bağıntıdır. Bir kişi birkaç dil konuşabilir ya da hiç konuşmayabilir.
4. Herhangi bir $A$ kümesi üzerinde eşitlik, $\{(a, a) : a \in A\}$ bağıntısıdır. Ona $A$'nın köşegeni diyoruz ve $\Delta_A$ yazıyoruz.
:::

## Tablolar ve yönlü çizgeler

Küçük bir sonlu küme üzerindeki bağıntının iki iyi resmi vardır. Bir tabloda, $a$ satırı ile $b$ sütununun kesiştiği yere $a \mathrel{R} b$ ise 1, değilse 0 yazılır. @fig:relation-grid içindeki resim, @ex:rel-divides örneğindeki bağıntıyı bu biçimde gösterir.

::: figure fig:relation-grid {fig=f1-relation-grid width=0.42}
$\{1, \dots, 6\}$ üzerinde “$a$, $b$'yi böler” bağıntısı bir tablo olarak. $a$ satırı ile $b$ sütunundaki eleman, $a$ sayısı $b$'yi bölüyorsa 1'dir. Boyalı köşegende yalnızca birler vardır, çünkü her sayı kendisini böler.
:::

Yönlü bir çizgede her eleman bir noktadır ve $a \mathrel{R} b$ ise $a$'dan $b$'ye bir ok vardır. Bir $(a, a)$ ikilisi, $a$ noktasında küçük bir ilmek olur. @fig:relation-digraph içindeki resim aynı bağıntıyı yönlü bir çizge olarak çizer.

::: figure fig:relation-digraph {fig=f1-relation-digraph width=0.42}
$\{1, \dots, 6\}$ üzerinde “$a$, $b$'yi böler” bağıntısı yönlü çizge olarak. Oklar 1'den öbür bütün sayılara çıkar ve her sayının bir ilmeği vardır, çünkü her sayı kendisini böler.
:::

Üç biçim de aynı bilgiyi taşır. İkililerin listesi tanımdır. Tablo bilgisayar için iyidir ve daha sonra bir matris olur. Çizge göz için iyidir: sonraki kısmın özellikleri, okların oluşturduğu örüntüler olarak görünür hâle gelir.

## Fonksiyonlar bağıntılardır

@def:graph-of-function gereğince, bir $f \colon A \to B$ fonksiyonunun, $A \times B$'nin bir alt kümesi olan bir $\Gamma_f$ grafiği vardır. Yani her fonksiyonun grafiği $A$'dan $B$'ye bir bağıntıdır. Hangi bağıntılar fonksiyonlardan gelir? Tam da her $a \in A$ elemanının tek bir $b \in B$ ile ilişkili olduğu bağıntılar. Yönlü çizgede $A$'nın her elemanından tek bir ok çıkar. Bağıntılar fonksiyonlardan daha geneldir: bir elemandan birçok ok çıkabilir ya da hiç çıkmayabilir.

## Ters bağıntı

Her bağıntı tersinden okunabilir.

::: example ex:rel-inverse (Bir bağıntıyı tersinden okumak)
$A$'dan $B$'ye bir $R$ bağıntısı için ters bağıntı şudur:
$$ R^{-1} = \{(b, a) \in B \times A : (a, b) \in R\} . $$
Yani $b \mathrel{R^{-1}} a$, $a \mathrel{R} b$ demektir. $\mathbb{R}$ üzerinde $<$ bağıntısının tersi $>$'dir. “$a$, $b$'yi böler” bağıntısının tersi “$b$, $a$'nın katıdır” bağıntısıdır. “$p$, $\ell$ dilini konuşur” bağıntısının tersi “$\ell$ dili $p$ tarafından konuşulur” bağıntısıdır. Yönlü çizgede her oku ters çevirirseniz $R^{-1}$'i, tabloda satırlarla sütunların yerini değiştirirseniz yine $R^{-1}$'i elde edersiniz.
:::

Her bağıntının bir ters bağıntısı vardır ama bir fonksiyonun ters fonksiyonu yalnızca fonksiyon birebir örten olduğunda vardır (@thm:bijective-iff-inverse). Bir fonksiyonun grafiğinin ters bağıntısı her zaman bir bağıntıdır ama çoğu zaman bir fonksiyonun grafiği değildir.

::: check chk:rel-pairs
1. $A = \{1, 2, 3\}$ olsun ve $a \mathrel{R} b$, $a < b$ anlamına gelsin. $R$'yi ikililerin kümesi olarak yazın. $A \times A$'nın kaç ikilisi vardır ve bunlardan kaçı $R$'dedir?
2. 2 elemanlı bir küme üzerinde kaç bağıntı vardır?
3. $\{1, 2, 3\}$ üzerinde $R = \{(1, 2), (2, 2), (3, 1)\}$ olsun. $R^{-1}$'i yazın. $R$, $\{1, 2, 3\}$'ten kendisine bir fonksiyonun grafiği midir? $R^{-1}$ öyle midir?
:::
