---
title: Fasetler
source: content/C7-combinatorial-optimization/02-polyhedra-duality/05-pldy-facets.md
source_hash: "7e431bf4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir politopun betimlemesinde hiçbir iş yapmayan satırlar olabilir. $x_1 \ge 0$, $x_2 \ge 0$ ve $x_1 + x_2 \le 2$ satırlı üçgen, $x_1 \le 2$'yi ya da $x_1 + 2x_2 \le 5$'i eklersek değişmez. Hangi satırlar bulunmak zorundadır? Cevap, olabildiğince büyük olan yüzlerdir.

## Boyut

Boş olmayan bir $P$ çokyüzlüsünün *boyutu*, [[affine-hull-rn|afin örtü]]sünün boyutudur. $P$, $k + 1$ afin bağımsız nokta içeriyor ve daha fazlasını içermiyorsa bu sayı $k$'dir. Boş kümenin boyutu $-1$'dir. Bir noktanın boyutu 0'dır ve $P \subseteq \mathbb{R}^n$, boyutu $n$ ise *tam boyutlu*dur. Boyut, her zaman sıkı olan satırlardan okunabilir.

::: lemma lem:pldy-dimension (Bir çokyüzlünün boyutu) {lean="none: not stated in this form in Mathlib"}
$P = \{x \in \mathbb{R}^n : Ax \le b\}$ boş olmasın ve $I$, $P$'nin her noktasında sıkı olan satırların kümesi olsun.

1. Her $i \notin I$ satırı için $a_i x_0 < b_i$ olan bir $x_0 \in P$ noktası vardır.
2. $P$'nin afin örtüsü $\{x : A_I x = b_I\}$'dir ve $\dim P = n - \operatorname{rank} A_I$'dir.
:::

::: proof
1. Her $i \notin I$ için $a_i x^i < b_i$ olan bir $x^i \in P$ noktası vardır. $x_0$ bu noktaların ortalaması olsun. Bu nokta $P$'dedir ve $i$ satırı $x_0$'da kesin eşitsizliktir, çünkü $x^i$'de kesin eşitsizliktir ve öbür noktalarda sağlanır. Bütün satırlar $I$'deyse herhangi bir $x_0 \in P$ alın.
2. Afin örtü $\{x : A_I x = b_I\}$'de bulunur, çünkü bu küme afindir ve $P$'yi içerir. Tersine, $A_I z = b_I$ ve $z \ne x_0$ olsun. Küçük bir $\varepsilon > 0$ için $p = x_0 + \varepsilon (z - x_0)$ noktası $I$'nin satırlarını eşitlikle, öbür satırları $<$ ile sağlar. Demek ki $p \in P$'dir ve $z$, $P$'nin $x_0$ ve $p$ noktalarından geçen doğru üzerindedir.
:::

Dört kasabanın mükemmel eşlemeleri için (@ex:pldy-k4) dört denklemin $\mathbb{R}^6$'daki rankı 4'tür ve hiçbir $x_e \ge 0$ eşitsizliği her zaman sıkı değildir. Demek ki, @fig:pldy-hull içindeki üçgenin gösterdiği gibi, boyut $6 - 4 = 2$'dir.

## Fasetler ve en küçük sistem

::: definition def:pldy-facet (Faset)
Bir $P$ çokyüzlüsünün, $\dim F = \dim P - 1$ olan boş olmayan bir $F$ yüzüne $P$'nin bir **faset**i (facet) denir.
:::

Bir çokgenin fasetleri kenarlarıdır, piramidin fasetleri ise iki boyutlu beş yüzüdür. Bir $Ax \le b$ sisteminin bir satırına, o satır olmadan sistemin çözüm kümesi aynıysa *gereksiz* deriz.

::: theorem thm:pldy-facets (Fasetler ve en küçük betimleme) {lean="none: not in Mathlib"}
$P = \{x \in \mathbb{R}^n : Ax \le b\}$ tam boyutlu, yani $n$ boyutlu olsun ve hiçbir $a_i$ satırı sıfır olmasın.

1. $P$'nin her $F$ faseti için $F = \{x \in P : a_i x = b_i\}$ olan bir $i$ satırı vardır.
2. Hiçbir satır gereksiz değilse her satır bir faset tanımlar ve farklı satırlar farklı fasetler tanımlar.
3. Hiçbir satır gereksiz değilse sistem tektir: $P$'nin gereksiz satırı olmayan başka her sisteminin satırları, sıraları ve pozitif çarpanlar farkıyla, aynıdır.
:::

::: proof
Hiçbir satır $P$'nin bütün noktalarında sıkı değildir, çünkü $a_i \ne 0$'dır ve $P$ tam boyutludur. Demek ki @lem:pldy-dimension gereğince bütün $i$'ler için $a_i x_0 < b_i$ olan bir $x_0$ noktası vardır.

1. $F = \{x \in P : cx = \delta\}$ bir faset olsun. @thm:pldy-faces gereğince $F = \{x \in P : A_I x = b_I\}$ de geçerlidir ve $F \ne P$ olduğundan $I \ne \emptyset$'dir. $i \in I$ alın. $F$'nin afin örtüsünün boyutu $n - 1$'dir. Bu örtü $\{x : a_i x = b_i\}$ hiperdüzleminde ve $\{x : cx = \delta\}$ hiperdüzleminde bulunur; burada $\emptyset \ne F \ne P$ olduğundan $c \ne 0$'dır. Demek ki üçü de eşittir ve $F = P \cap \{x : cx = \delta\} = P \cap \{x : a_i x = b_i\}$'dir.
2. $i$ satırı gereksiz değildir. Demek ki $a_i z > b_i$ ve bütün $j \ne i$ için $a_j z \le b_j$ olan bir $z$ noktası vardır. $x_0$'dan $z$'ye giden doğru parçasında $a_i w = b_i$ olan bir $w$ noktası vardır ve $w \ne z$'dir. $j \ne i$ için $j$ satırı $x_0$'da kesin eşitsizliktir ve $z$'de sağlanır, dolayısıyla $w$'de kesin eşitsizliktir. O zaman $a_i x = b_i$ hiperdüzleminin $w$'ye yakın bütün noktaları $P$'dedir. Demek ki $i$ satırının tanımladığı yüzün boyutu $n - 1$'dir. $w$ noktası bu yüzdedir ve başka hiçbir $\{x \in P : a_j x = b_j\}$ yüzünde değildir. Demek ki fasetler farklıdır.
3. Boş olmayan $P$ kümesinin bir sisteminde bir $0x \le \beta$ satırı her zaman gereksizdir, dolayısıyla böyle bir sistemde sıfır satırı yoktur. Madde 1 ve 2 gereğince satırları $P$'nin fasetlerine, her faset için bir satır olmak üzere, karşılık gelir. Bir fasetin afin örtüsü $\{x : a_i x = b_i\}$ hiperdüzlemidir. Bu, $(a_i, b_i)$ ikilisini 0 olmayan bir çarpan farkıyla belirler. $a_i x_0 < b_i$ olduğundan çarpanın işareti de belirlenir.
:::

Bir sistemde gereksiz satırlar varsa birini silin ve yeniden bakın. Sonlu sayıda adımdan sonra hiçbir satır gereksiz değildir. Madde 1 gereğince $P$'nin *her* sisteminde her faset için en az bir satır vardır. Demek ki fasetler, hiçbir betimlemenin onlarsız yapamayacağı eşitsizliklerdir ve birlikte yeterlidirler. İki satır tek tek gereksiz olup birlikte gereksiz olmayabilir: $x_1 \le 1$, $2x_1 \le 2$'de her biri çıkarılabilir, ama ikisi birden çıkarılamaz. Bu yüzden birbiri ardına sileriz. @fig:pldy-facets iki gereksiz satır gösterir.

::: figure fig:pldy-facets {fig=c7-pldy-facets width=0.7}
Fasetleri $x_1 = 0$, $x_2 = 0$ ve $x_1 + x_2 = 2$ olan üçgen. $x_1 = 2$ kesikli doğrusu gereksiz bir satıra aittir. Üçgene $(2, 0)$ köşesinde, yani 0 boyutlu bir yüzde değer. $x_1 + 2x_2 = 5$ noktalı doğrusu, boş yüzü tanımlayan gereksiz bir satıra aittir.
:::

## Bir eşitsizliğin faset olduğu nasıl ispatlanır

$P \subseteq \mathbb{R}^n$ tam boyutlu olsun ve $c \ne 0$ olmak üzere $cx \le \delta$ geçerli olsun. Bir faset tanımladığını göstermek için $P$'nin $cx = \delta$ olan $n$ afin bağımsız noktasını bulun. Bir faset tanımlamadığını göstermek için onu, kendisinin katı olmayan iki geçerli eşitsizliğin toplamı olarak yazın. O zaman iki toplanan da bütün yüzde sıkıdır. Yüz bir faset olsaydı afin örtüsü $cx = \delta$ hiperdüzlemi olurdu ve her toplanan $cx \le \delta$'nın bir katı olurdu.

::: example ex:pldy-edge-facet (Faset olmaktan çıkan bir eşitsizlik)
Kısım 2.1'in $Q$ politopunda $x_1 + x_2 \le 1$ satırı $(1, 0, 0)$, $(0, 1, 0)$ ve $(1/2, 1/2, 1/2)$'de sıkıdır. Bu üç nokta afin bağımsızdır, dolayısıyla satır $Q$'nun bir fasetini tanımlar. Onarılmış politopta üçüncü nokta artık yoktur. Orada satır, $x_1 + x_2 + x_3 \le 1$ ile $-x_3 \le 0$'ın toplamıdır ve tanımladığı yüz, $(1, 0, 0)$ ile $(0, 1, 0)$ arasındaki ayrıttır. Daha iyi bir eşitsizlik onu gereksiz yaptı.
:::

::: example ex:pldy-clique (Bağımsız kümeler ve klikler)
$G$, köşeleri $1, \dots, n$ olan bir çizge ve $P$, bağımsız kümelerinin, yani ayrıt içermeyen köşe kümelerinin politopu olsun. $P$ tam boyutludur, çünkü 0'ı ve $n$ birim vektör $e_v$'yi içerir. $K$, ikişer ikişer birleşik köşelerden oluşan bir küme olsun. Bir bağımsız küme bunların en çok birini içerir, dolayısıyla $x(K) \le 1$ geçerlidir.

*$K$ dışındaki hiçbir köşe $K$'nin bütün köşeleriyle birleşik değilse $x(K) \le 1$ bir faset tanımlar.* Bunu ispatlamak için $P$'nin bu yüzde bulunan $n$ afin bağımsız noktasına ihtiyacımız vardır. $u \in K$ için $e_u$'yu alın. $v \notin K$ için, $v$ ile birleşik olmayan bir $u(v) \in K$ köşesi vardır. Demek ki $\{v, u(v)\}$ bağımsızdır ve $e_v + e_{u(v)}$'yi alırız. $n$ noktanın hepsi $x(K) = 1$'i sağlar. Doğrusal bağımsızdırlar: köşeleri önce $K$ gelecek biçimde sıralayın; noktaların matrisi, köşegeni 1 olan bir üçgensel matristir. Demek ki afin bağımsızdırlar.

Bir $v \notin K$, $K$'nin hepsiyle birleşikse $x(K) + x_v \le 1$ geçerlidir ve $x(K) \le 1$, bununla $-x_v \le 0$'ın toplamıdır. O zaman hiçbir faset tanımlamaz. Üçgen çizge için $K = \{1, 2, 3\}$, Kısım 2.1'in onarımını verir.
:::

## Boyut tam olmadığında

Tam boyut olmadan teklik bozulur. Dört kasabanın mükemmel eşlemelerinin üçgeni $\mathbb{R}^6$'da 2 boyutludur. Fasetleri üç kenarıdır. $\alpha = 0$ kenarını $x_{12} \ge 0$ tanımlar. Ama onu, politop üzerinde $x_{12} = x_{34}$ olduğundan $x_{34} \ge 0$ da, $x_{13} + x_{14} \le 1$ de tanımlar. Bunların hiçbir ikisi birbirinin katı değildir. Aralarındaki farklar, bütün politop üzerinde geçerli olan denklemlerdir.

Bu durumda afin örtü için denklemler alın ve koordinatların $\dim P$ tanesini kullanarak öbürlerini ifade edin. Bu $\dim P$ koordinatta çokyüzlü tam boyutludur ve @thm:pldy-facets uygulanır. Demek ki her faset için bir eşitsizlik ve $n - \dim P$ bağımsız denklem yeterlidir. Her faset eşitsizliği, pozitif bir çarpan ve denklemlerin katlarının eklenmesi farkıyla tektir.

::: check chk:pldy-facets
1. $P = \{x \in \mathbb{R}^2 : x \ge 0, \ x_1 + x_2 \le 2, \ x_1 \le 1, \ x_1 + 2x_2 \le 4\}$ olsun. Hangi satırlar faset tanımlar ve hangi satır gereksizdir?
2. $0 < k < n$ için, $\{1, \dots, n\}$'nin tam olarak $k$ elemanlı bütün alt kümelerinin politopunun boyutu nedir? $k = 0$ için nedir?
3. @ex:pldy-clique içinde neden $-x_v \le 0$ her $v$ köşesi için bir faset tanımlar?
:::
