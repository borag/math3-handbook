---
title: Alt çizgeler ve tümleyenler
source: content/D1-discrete-mathematics/09-graphs/05-subgraphs-complements.md
source_hash: "cd7c010e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çizge çoğu zaman, bir soru için önemli olan daha küçük bir çizge içerir: bir arkadaş üçgeni, iki kasaba arasındaki bir yol, bir sınıfın sınavları. Bu kısım “içerir” sözünü iki yoldan kesinleştirir, sonra bir çizgeyi tümleyeniyle tersine çevirir.

## Alt çizgeler

::: definition def:subgraph (Alt çizge)
$V(H) \subseteq V(G)$ ve $E(H) \subseteq E(G)$ olduğunda $H$ çizgesine $G$ çizgesinin bir **alt çizge**si (subgraph) denir. Bunu $H \subseteq G$ ile yazarız. $V(H) = V(G)$ olduğunda alt çizge [kapsayan]{.idx} bir alt çizgedir.
:::

::: lean def:subgraph
:::

Bir alt çizge bazı köşeleri ve bazı ayrıtları tutar. $H$ bir çizge olduğu için tuttuğu her ayrıt iki ucunu da tutmak zorundadır. Kapsayan bir alt çizge bütün köşeleri tutar ve bazı ayrıtları atar. Bölüm 11 ağaç olan kapsayan alt çizgeleri, Bölüm 12 ise her köşesinin derecesi 1 olan kapsayan alt çizgeleri arar.

::: definition def:induced-subgraph (Üretilmiş alt çizge)
$G = (V, E)$ bir çizge ve $S \subseteq V$ olsun. Köşe kümesi $S$ olan ve ayrıtları, $G$'nin iki ucu da $S$ içinde olan ayrıtlarının hepsi olan $G[S]$ çizgesine $S$ tarafından **üretilmiş alt çizge** (induced subgraph) denir.
:::

::: lean def:induced-subgraph
:::

Yani $G[S]$, $G$'nin köşe kümesi $S$ olan en büyük alt çizgesidir: tutabildiği her ayrıtı tutar. $G$'nin bir $H$ alt çizgesi, $H = G[V(H)]$ olduğunda bir [üretilmiş alt çizge]{.idx}dir. @fig:subgraph-induced içindeki resim farkı gösterir.

::: figure fig:subgraph-induced {fig=d1-subgraph-induced width=1.0}
Solda: beş köşeli ve yedi ayrıtlı bir $G$ çizgesi. Ortada: köşe kümesi $S = \{1, 2, 3, 4\}$ ve üç ayrıtı $12$, $23$, $34$ olan bir $H$ alt çizgesi. $G$'nin kesikli çizilen $14$ ve $13$ ayrıtları $S$'nin köşelerini birleştirir ama $H$'de yoktur, bu yüzden $H$ üretilmiş değildir. Sağda: $G$'nin $S$ içindeki beş ayrıtının hepsini tutan $G[S]$ üretilmiş alt çizgesi.
:::

İki işlem üretilmiş alt çizgeleri ve kapsayan alt çizgeleri verir. Bir $v$ köşesi için $G - v = G[V \setminus \{v\}]$ çizgesi, $v$'yi ve $v$'deki bütün ayrıtları siler. Bir $e$ ayrıtı için $G - e = (V, E \setminus \{e\})$ çizgesi, $e$'yi siler ve iki ucunu da tutar. Köşe sayısı üzerinden tümevarımla yapılan ispatlar, @thm:graph-havel-hakimi ispatında olduğu gibi, çoğu zaman bir köşe siler.

Bir $S$ köşe kümesi için $G[S]$ tam çizge ise $S$ bir [klik]{.idx}tir, $G[S]$'nin hiç ayrıtı yoksa $S$ bir [bağımsız küme]{.idx}dir. Arkadaşlardan oluşan bir çizgede klik, herkesin birbirini tanıdığı bir gruptur, bağımsız küme ise yabancılardan oluşan bir gruptur. Bölüm 14, her büyük çizgenin büyük bir klik ya da büyük bir bağımsız küme içerdiğini gösterir.

::: example ex:graph-subgraph-count (Kaç alt çizge var?)
$K_4$'ün kaç kapsayan alt çizgesi vardır? Kapsayan bir alt çizge, 6 ayrıtın bir alt kümesinin seçilmesidir, yani $2^6 = 64$ tanedir. $K_4$'ün en az bir köşeli kaç üretilmiş alt çizgesi vardır? Üretilmiş bir alt çizge, 4 köşenin boş olmayan bir alt kümesinin seçilmesidir, yani $2^4 - 1 = 15$ tanedir ve her biri bir tam çizgedir.
:::

## Tümleyen

::: definition def:complement-graph (Tümleyen)
Aynı $V$ köşe kümesine sahip olan ve iki farklı köşesi ancak ve ancak $G$'de komşu değilse komşu olan $\overline{G}$ çizgesine $G = (V, E)$ çizgesinin **tümleyen**i (complement) denir.
:::

::: lean def:complement-graph
:::

$G$ ve $\overline{G}$ çizgelerinin ayrıtları birlikte $\binom{n}{2}$ ikilinin hepsidir ve hiçbir ikili ikisinde birden yoktur. Bu yüzden her $v$ köşesi için şu eşitlikler geçerlidir:
$$ \lvert E(G) \rvert + \lvert E(\overline{G}) \rvert = \binom{n}{2} , \qquad \deg_G(v) + \deg_{\overline{G}}(v) = n - 1 $$ {#eq:graph-complement-counts}
Çünkü diğer $n - 1$ köşenin her biri, iki çizgeden yalnızca birinde $v$'nin komşusudur. Tümleyenin tümleyeni yine $G$'dir. @fig:complement içindeki resim, 6 ayrıtlı bir çizgeyi ve 4 ayrıtlı tümleyenini gösterir. $K_n$ çizgesinin tümleyeni $n$ köşeli boş çizgedir. $G$'nin bir kliği $\overline{G}$'nin bir bağımsız kümesidir ve karşıtı da doğrudur.

::: figure fig:complement {fig=d1-complement width=0.75}
Solda: $1, 2, 3, 4, 5$ döngüsü ve $13$ kirişi olan $G$ çizgesi. Sağda: tümleyeni $\overline{G}$; $14$, $24$, $25$, $35$ ayrıtları renkli, $G$'nin ayrıtları soluk çizilmiş. İki çizge birlikte 10 ikilinin hepsini içerir ve her köşenin iki çizgede toplam 4 komşusu vardır.
:::

@fig:complement içinde $1, \dots, 5$ köşelerinin $G$'deki dereceleri $3, 2, 3, 2, 2$, $\overline{G}$'deki dereceleri $1, 2, 1, 2, 2$'dir ve bu, @eq:graph-complement-counts eşitlikleriyle uyuşur. Bazı çizgeler tümleyenleriyle aynı biçimdedir. $C_5$ döngüsü bunlardan biridir: tümleyeni beş köşeli yıldızdır ve bu da yine 5 uzunluğunda bir döngüdür. Böyle bir çizge [kendi tümleyenine izomorf]{.idx}tir ve @exr:graph-self-complementary alıştırması hangi $n$ değerlerinde böyle bir çizge olabileceğini bulur.

::: example ex:graph-complement-bipartite ($K_{p,q}$ çizgesinin tümleyeni)
$K_{p,q}$ çizgesinin tümleyeninde iki taraf arasında hiç ayrıt yoktur, çünkü $K_{p,q}$ bunların hepsine sahiptir. Her tarafın içindeki her ayrıt tümleyendedir, çünkü $K_{p,q}$ çizgesinde bunlardan hiçbiri yoktur. Yani tümleyen, aralarında hiç ayrıt olmayan, yan yana duran bir $K_p$ ve bir $K_q$ çizgesidir.
:::

::: pitfall pit:graph-subgraph-not-induced (Bir alt çizge üretilmiş olmak zorunda değildir)
“$G$ çizgesi bir üçgen içerir” sözü, $K_3$'ün bir alt çizge olduğu anlamına gelir. “$G$ çizgesi $C_4$ içerir” sözü de bir alt çizge anlamına gelir, bu yüzden $K_4$, $C_4$ içerir; oysa $K_4$'ün hiçbir 4 köşesi bir $C_4$ üretmez. Bazı kitaplar “içerir” sözünü üretilmiş alt çizgeler için kullanır. Bir önermenin hangi anlamı kullandığını kontrol edin.
:::

::: check chk:graph-subgraphs
1. $G$, @fig:subgraph-induced içindeki çizge olsun. $G[\{3, 4, 5\}]$ ve $G - 3$ çizgelerini bulun.
2. $C_6$ çizgesinin tümleyeninin kaç ayrıtı vardır ve derece dizisi nedir?
3. İki parçalı bir çizgenin her üretilmiş alt çizgesi iki parçalı mıdır? Her alt çizgesi iki parçalı mıdır?
:::
