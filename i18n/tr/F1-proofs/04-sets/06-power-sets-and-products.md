---
title: Kuvvet kümeleri ve çarpımlar
source: content/F1-proofs/04-sets/06-power-sets-and-products.md
source_hash: "e9dfc843"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, verilen kümelerden iki yeni küme yapar. Birincisi bir kümenin bütün alt kümelerini toplar. İkincisi, iki kümenin her birinden birer bileşen alan bütün ikilileri toplar. İkisi de başladığımız kümelerden çok daha büyüktür ve onların elemanlarını sayacağız.

## Kuvvet kümesi

::: definition def:power-set (Kuvvet kümesi)
$A$ kümesinin **kuvvet kümesi** (power set), $A$'nın bütün alt kümelerinin kümesidir:
$$ \mathcal{P}(A) = \{S \mid S \subseteq A\} . $$
:::

Yani $S \in \mathcal{P}(A)$ ile $S \subseteq A$ aynı anlama gelir. $\mathcal{P}(A)$'nın elemanları kümelerdir. @prop:sets-subset-basics gereğince boş küme ve $A$ her zaman bu elemanlardan ikisidir.

::: example ex:sets-small-power-sets (Küçük kuvvet kümeleri)
$\mathcal{P}(\{1, 2\}) = \{\varnothing, \{1\}, \{2\}, \{1, 2\}\}$ ve 4 elemanı vardır. $\mathcal{P}(\{1\}) = \{\varnothing, \{1\}\}$ ve 2 elemanı vardır. $\mathcal{P}(\varnothing) = \{\varnothing\}$ ve 1 elemanı vardır: boş kümenin tek bir alt kümesi vardır, o da kendisidir. $\mathcal{P}(\{1, 2, 3\})$ ise şu 8 elemana sahiptir:
$$ \varnothing, \ \{1\}, \ \{2\}, \ \{3\}, \ \{1, 2\}, \ \{1, 3\}, \ \{2, 3\}, \ \{1, 2, 3\} . $$
:::

1, 2, 4, 8 sayıları bir kural düşündürür ve bu kural doğrudur.

::: proposition prop:sets-power-set-size (Alt küme sayısı)
Sonlu bir $A$ kümesinin $n$ elemanı varsa $\mathcal{P}(A)$'nın $2^n$ elemanı vardır.
:::

::: proof
$A = \{a_1, a_2, \dots, a_n\}$ yazalım ve bütün $a_i$ farklı olsun. $A$'nın bir $S$ alt kümesini seçmek için $n$ soruyu yanıtlarız: $a_1$, $S$'de mi? $a_2$, $S$'de mi? Böyle $a_n$'ye kadar devam eder. Her sorunun iki yanıtı vardır: evet ya da hayır. Bu yüzden $2 \cdot 2 \cdots 2 = 2^n$ yanıt listesi vardır. Her yanıt listesi bir alt küme verir: yanıtı evet olan $a_i$'lerin kümesi. İki farklı liste farklı alt kümeler verir, çünkü bir $a_i$ için yanıtları farklıdır ve bu durumda $a_i$ alt kümelerden birindedir, ötekinde değildir. Her alt küme bir listeden gelir: kendi yanıtlarının listesinden. Böylece alt kümeler listelerle bire bir eşleşir ve $2^n$ tanedir.
:::

::: lean prop:sets-power-set-size
:::

İspat, okuldan bildiğiniz bir kuralla saydı: iki seçim, sonra yine iki seçim ve böyle devam edince $2^n$ sonuç çıkar. Bölüm 7, bu kurala dayanmayan bir tümevarım ispatı verir ve @exr:sets-power-set-induction onu hazırlar. @fig:power-set-cube içindeki resim, $n = 3$ için yanıt listelerini bir küpün köşeleri olarak gösterir. Evet için $x_i = 1$, hayır için $x_i = 0$ olan bir $(x_1, x_2, x_3)$ köşesi bir alt kümeyi temsil eder.

::: figure fig:power-set-cube {fig=f1-power-set-cube width=0.55}
$\{1, 2, 3\}$ kümesinin sekiz alt kümesi bir küpün köşeleri olarak. Her koordinat, bir elemanın alt kümede olup olmadığını söyler (1 ya da 0). Bir ayrıt, bir elemanda farklılaşan iki alt kümeyi birleştirir ve işaretli yol önce 1'i, sonra 2'yi, sonra 3'ü ekler.
:::

## Sıralı ikililer

Bir kümenin sırası yoktur: $\{1, 2\} = \{2, 1\}$. Çoğu zaman sıra önemlidir. Düzlemin $(1, 2)$ noktası, $(2, 1)$ noktası değildir.

::: definition def:sets-ordered-pair (Sıralı ikili)
Bir **sıralı ikili** (ordered pair) $(a, b)$, bir birinci bileşen $a$ ve bir ikinci bileşen $b$'den oluşur. İki sıralı ikili, birinci bileşenleri eşitse ve ikinci bileşenleri eşitse eşittir:
$$ (a, b) = (c, d) \quad\text{ancak ve ancak}\quad a = c \text{ ve } b = d . $$
:::

Yani $(1, 2) \neq (2, 1)$ iken $\{1, 2\} = \{2, 1\}$ olur. Ayrıca $(1, 1)$ iki bileşeni eşit olan bir ikilidir, $\{1, 1\} = \{1\}$ ise tek elemanlıdır. Aynı biçimde bir sıralı üçlü $(a, b, c)$'nin üç bileşeni vardır ve uzunluğu $n$ olan bir $(a_1, \dots, a_n)$ listesinin sırayla $n$ bileşeni vardır.

::: remark rem:sets-kuratowski
Bir ikili kümelerden yapılabilir. 1921'de Kazimierz Kuratowski $(a, b) = \{\{a\}, \{a, b\}\}$ tanımını önerdi. Bu küme hangi bileşenin önce geldiğini hatırlar: $a$ onun iki elemanında da vardır, $b$ ise yalnızca birinde vardır; $a = b$ ise durum farklıdır. Bu tanımla @def:sets-ordered-pair tanımındaki kural bir teorem olur ve @exr:sets-kuratowski sizden onu ispatlamanızı ister. Bu kitapta tanıma ihtiyacımız yok. Yalnızca kuralı kullanırız.
:::

## Kartezyen çarpım

::: definition def:cartesian-product (Kartezyen çarpım)
$A$ ve $B$ kümelerinin **Kartezyen çarpım**ı (Cartesian product), birinci bileşeni $A$'da, ikinci bileşeni $B$'de olan bütün sıralı ikililerin kümesidir:
$$ A \times B = \{(a, b) \mid a \in A \text{ ve } b \in B\} . $$
:::

Ad, düzlemin her noktasını bir sayı ikilisiyle anlatan René Descartes'ın anısına verilmiştir. Okul geometrisindeki düzlem $\mathbb{R} \times \mathbb{R}$'dir ve onu $\mathbb{R}^2$ yazarız. Aynı biçimde $A \times A$, $A^2$'dir ve $A_1 \times \dots \times A_n$, her $i$ için $a_i \in A_i$ olan $(a_1, \dots, a_n)$ listelerinin kümesidir.

::: example ex:sets-small-product (İki küçük kümenin çarpımı)
$A = \{1, 2, 3\}$ ve $B = \{p, q\}$ olsun. O zaman
$$ A \times B = \{(1, p), (2, p), (3, p), (1, q), (2, q), (3, q)\}, $$
ve $3 \cdot 2 = 6$ elemanı vardır. @fig:product-grid içindeki resim bunları noktalardan oluşan bir ızgara olarak çizer. $B \times A$ çarpımı $(p, 1)$, $(p, 2)$ gibi ikilileri içerir. Bunlar farklı ikililerdir, bu yüzden $A \times B \neq B \times A$.
:::

::: figure fig:product-grid {fig=f1-product-grid width=0.55}
$\{1, 2, 3\} \times \{p, q\}$ çarpımı bir ızgara olarak: $A$'nın elemanları yatay eksende, $B$'nin elemanları düşey eksende ve her ikili için bir nokta. Boyalı satır, ikinci bileşeni $q$ olan ikilileri, yani $A \times \{q\}$ kümesini içerir.
:::

Resimdeki ızgarada $B$'nin her elemanı için bir satır vardır ve her satır, $A$'nın her elemanı için bir ikili içerir. Bu sayım bütün sonlu kümeler için işler.

::: proposition prop:sets-product-size (İkili sayısı)
$A$'nın $m$ elemanı ve $B$'nin $n$ elemanı varsa $A \times B$'nin $mn$ elemanı vardır: $\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$.
:::

::: proof
Her $b \in B$ için ikinci bileşeni $b$ olan ikililer, $a \in A$ olmak üzere $(a, b)$ ikilileridir. Bunlardan $m$ tane vardır, her $a$ için bir tane, ve hepsi farklıdır, çünkü birinci bileşenleri farklıdır. $B$'nin iki farklı elemanı $b$ ve $b'$ için $b$ elemanının satırı ile $b'$ elemanının satırı ortak bir ikili içermez, çünkü ikinci bileşenleri farklıdır. $A \times B$'nin her ikilisi, ikinci bileşeninin satırında bulunur. Böylece $A \times B$, her biri $m$ ikiliden oluşan $n$ ayrık satırın birleşimidir ve $mn$ elemanı vardır.
:::

$A$ ya da $B$ boşsa hiç ikili yoktur: $A \times \varnothing = \varnothing \times B = \varnothing$. Bu, $m \cdot 0 = 0$ sayımıyla uyuşur.

::: check chk:sets-power-products
1. $\mathcal{P}(\{a, b, c\})$ içinde tam iki elemanı olan elemanları listeleyin. $\mathcal{P}(\mathcal{P}(\{1\}))$'in kaç elemanı vardır?
2. $\{0, 1\} \times \{0, 1\}$ kümesini listeleyin. $\{0, 1\}^3$'ün kaç elemanı vardır?
3. $(1, \{2\})$, $\{1, 2\} \times \mathcal{P}(\{2\})$ kümesinin bir elemanı mıdır?
:::
