---
title: "Matroid birleşimi: paketleme ve örtme"
source: content/C7-combinatorial-optimization/08-matroids/07-mati-union.md
source_hash: "3789413a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K_4$'ün ayrıtları iki kapsayan ağaca ayrılabilir: $1, 2, 3, 4$ yolu ve $3, 1, 4, 2$ yolu. Demek ki $K_4$ üzerindeki bir ağ, herhangi bir ayrıtının yitirilmesine en iyi biçimde dayanır: iki ağacın en az biri bütün kalır. Petersen çizgesi böyle ayrılabilir mi? 10 köşesi ve 15 ayrıtı vardır. İki kapsayan ağaç $2 \cdot 9 = 18$ ayrıt gerektirir, dolayısıyla cevap hayırdır. Ama aşağıda göreceğimiz gibi bütün ayrıtları örtmek için iki orman yeter.

İki soru da aynı anda birkaç bağımsız küme hakkındadır. Bunlardan bir matroid kurarız.

## Birleşim teoremi

::: theorem thm:mati-union (Matroid birleşimi) {lean="none: not in Mathlib; checked by the Go tests"}
$M_1, \dots, M_k$, $E$ üzerinde, rank fonksiyonları $r_1, \dots, r_k$ olan matroidler olsun. $I_i$, $M_i$'de bağımsız olmak üzere $I_1 \cup \dots \cup I_k$ kümeleri, $E$ üzerindeki bir matroidin bağımsız kümeleridir. Buna $M_1 \vee \dots \vee M_k$ **matroid birleşimi** (matroid union) denir. Rank fonksiyonu şudur:
$$ r(S) = \min_{T \subseteq S} \Big( \lvert S \setminus T \rvert + \sum_{i=1}^{k} r_i(T) \Big) . $$ {#eq:mati-union-rank}
:::

Değiştirme aksiyomu iyi bir seçim gerektirir. Formül kesişim teoreminden çıkar: her $M_i$'ye $E$'nin kendi kopyasını veririz ve bir bölüntü matroidi, bir elemanı iki kez kullanmayı yasaklar.

::: proof
*Bir matroid.* İlk iki aksiyom açıktır. Değiştirme için $I$ ve $J$, $\lvert I \rvert < \lvert J \rvert$ olan böyle iki küme olsun. $I_i$ ve $J_i$, $M_i$'de bağımsız olmak üzere $I$'yı ayrık $I_1, \dots, I_k$ kümelerinin, $J$'yi ayrık $J_1, \dots, J_k$ kümelerinin birleşimi olarak yazın. Bütün bu yazılışların arasından $\sum_i \lvert I_i \cap J_i \rvert$ değeri en büyük olan birini seçin. Bir $i$ için $\lvert I_i \rvert < \lvert J_i \rvert$'dir. Demek ki $I_i + e$, $M_i$'de bağımsız olacak biçimde bir $e \in J_i \setminus I_i$ vardır. $e \notin I$ ise $I + e$ aradığımız kümedir. $e \in I$ ise bir $j \ne i$ için $e \in I_j$'dir. $e$'yi $I_j$'den $I_i$'ye taşıyın. Bu, $I$'nın başka bir yazılışıdır. $e \in J_i$ ve $e \notin J_j$ olduğundan toplam bir artar. Bu, seçimle çelişir.

*Rank.* $S = E$ almak yeter, çünkü bütün matroidleri $S$'ye kısıtlayabiliriz. $P$, $e \in E$ ve $1 \le i \le k$ olan bütün $(e, i)$ ikililerinin kümesi olsun. $N_1$ matroidinde bir ikililer kümesi, her $i$ için $(e, i)$ ikililerinin $e$ elemanları $M_i$'de bağımsızsa bağımsızdır. $N_2$ bölüntü matroidinde her $e$ en çok bir ikilide geçebilir. Bir ortak bağımsız küme, $I_i$'si $M_i$'de bağımsız olan ayrık $I_1, \dots, I_k$ kümeleriyle aynı şeydir. Demek ki $r(E)$, bir ortak bağımsız kümenin en büyük büyüklüğüdür ve @thm:mati-intersection şunu verir:
$$ r(E) = \min_{Q \subseteq P} \Big( \sum_{i=1}^{k} r_i(Q_i) + \lvert \{ e : (e, i) \notin Q \text{, en az bir sayı için: } i \} \rvert \Big) , \qquad Q_i = \{ e : (e, i) \in Q \} . $$
$T = Q_1 \cap \dots \cap Q_k$ olsun. İkinci terim $\lvert E \setminus T \rvert$'dir. Her $Q_i$'nin yerine $T$ koyarsak ikinci terim aynı kalır, birinci terim büyümez. Demek ki böyle $Q$'lara bakmak yeter ve bu, $S = E$ için @eq:mati-union-rank formülüdür.
:::

::: corollary cor:mati-pack-cover (Tabanları paketleme ve bağımsız kümelerle örtme) {lean="none: two cases of the union theorem"}
$M$, $E$ üzerinde, rank fonksiyonu $r$ olan bir matroid ve $k \ge 1$ olsun.

1. $M$'nin, hiçbir ikisinin ortak elemanı olmayan $k$ tabanı ancak ve ancak her $T \subseteq E$ için $\lvert E \setminus T \rvert \ge k \, (r(E) - r(T))$ ise vardır.
2. $E$, ancak ve ancak her $T \subseteq E$ için $\lvert T \rvert \le k \, r(T)$ ise $k$ bağımsız kümenin birleşimidir.
:::

::: proof
$M$'nin $k$ kopyasının birleşimini alın. Birinci iddia, onun rankının $k \, r(E)$, ikincisi ise rankının $\lvert E \rvert$ olduğunu söyler. Rank hiçbir zaman bu sayılardan büyük değildir. @eq:mati-union-rank gereğince ancak ve ancak her $T$ için $\lvert E \setminus T \rvert + k \, r(T)$ en az $k \, r(E)$, ya da ikinci durumda en az $\lvert E \rvert$ ise o kadar büyüktür.
:::

## Kapsayan ağaçları paketleme

::: theorem thm:mati-tree-packing (Tutte ve Nash-Williams: ayrık kapsayan ağaçlar) {lean="none: not in Mathlib; checked by the Go tests"}
$G = (V, E)$, paralel ayrıtlara izin verilen bir çizge ve $k \ge 1$ olsun. $G$'nin, hiçbir ikisinin ortak ayrıtı olmayan $k$ kapsayan ağacı ancak ve ancak şu durumda vardır: $V$'nin $p \ge 1$ sınıfa her bölüntüsü için en az $k(p - 1)$ ayrıtın uçları farklı sınıflardadır.
:::

::: proof
Ağaçlar var olsun. Bunların her biri $p$ sınıfı birleştirir, dolayısıyla farklı sınıflar arasında en az $p - 1$ ayrıtı vardır. Hiçbir ayrıt iki kez sayılmaz.

Tersine, koşul sağlansın. İki sınıfa bölüntüler $G$'nin bağlantılı olduğunu gösterir. $n = \lvert V \rvert$ olsun; demek ki $G$'nin matroidinde $r(E) = n - 1$'dir. $T \subseteq E$ için $(V, T)$'nin bileşenlerini sınıflar olarak alın ve $p$ bunların sayısı olsun. O zaman $r(T) = n - p$'dir. $T$'nin hiçbir ayrıtı iki sınıfı birleştirmez. Demek ki $\lvert E \setminus T \rvert \ge k(p - 1) = k(r(E) - r(T))$'dir ve @cor:mati-pack-cover ortak elemanı olmayan $k$ taban verir.
:::

@fig:mati-packing, böyle iki ağacı olan bir çizge gösterir. Daha önce $S$ kümesinin olduğu gibi, bölüntü bir sertifikadır: iki kutuya bölüntü üç ağacı yasaklar.

::: figure fig:mati-packing {fig=c7-mati-packing width=0.8}
$K_4$'ün iki ayrıtla birleştirilmiş iki kopyası. Düz çizgili ayrıtlar ve kesikli ayrıtlar iki kapsayan ağaçtır ve 14 ayrıtın hepsini kullanırlar. Ortak ayrıtı olmayan üç kapsayan ağaç yoktur: iki kutu arasında yalnızca 2 ayrıt vardır ve üç ağaç böyle 3 ayrıt gerektirir.
:::

Bütün ayrıtları saymak yetmez. $K_5$'in tek bir ayrıtla birleştirilmiş iki kopyasının 10 köşesi ve 21 ayrıtı vardır ve iki kapsayan ağaç yalnızca 18 ayrıt gerektirir. Ama o tek ayrıt iki ağaçta da olurdu. İki kopyaya bölüntü bunu gösterir: $1 < 2 \cdot 1$. Öte yandan, her kesimde çok ayrıtı olan bir çizgenin her zaman çok ağacı vardır. $G$, $2k$-ayrıt-bağlantılıysa ortak ayrıtı olmayan $k$ kapsayan ağacı vardır (@exr:mati-edge-connected).

Yönlü çizgeler için bu teoremin bir kardeşini biliyoruz: @thm:spst-disjoint-arborescences. Orada kesimlere bakmak yetiyordu. Yönsüz çizgeler için ikiden çok sınıflı bölüntüler gerekir. 3 köşeli bir döngünün her kesimde 2 ayrıtı vardır, ama ortak ayrıtı olmayan iki kapsayan ağaç içermez.

## Ormanlarla örtme

::: definition def:mati-arboricity (Ağaçsallık)
$G$ ilmeksiz bir çizge olsun. $G$'nin ayrıtlarının $k$ ormanın birleşimi olduğu en küçük $k$ sayısına $G$'nin **ağaçsallık** (arboricity) sayısı denir.
:::

::: theorem thm:mati-arboricity (Nash-Williams: orman sayısı) {lean="none: not in Mathlib; checked by the Go tests"}
$G = (V, E)$, ilmeksiz ve en az bir ayrıtı olan bir çizge olsun. Paralel ayrıtlara izin verilir. Ağaçsallığı şudur:
$$ \max_{U \subseteq V, \ \lvert U \rvert \ge 2} \left\lceil \frac{\lvert E[U] \rvert}{\lvert U \rvert - 1} \right\rceil , $$
burada $E[U]$, iki ucu da $U$'da olan ayrıtların kümesidir.
:::

::: proof
Bir ormanın $E[U]$'da en çok $\lvert U \rvert - 1$ ayrıtı vardır. Demek ki $k$ orman bunların en çok $k(\lvert U \rvert - 1)$ tanesini örter ve ağaçsallık en az maksimum kadardır.

Şimdi $k$ maksimum olsun. $T \subseteq E$ olsun ve $U_1, \dots, U_q$, $(V, T)$'nin en az iki köşesi olan bileşenlerinin köşe kümeleri olsun. İlmek olmadığından $T$'nin her ayrıtı bir $E[U_j]$'dedir. Demek ki
$$ \lvert T \rvert \le \sum_{j=1}^{q} \lvert E[U_j] \rvert \le \sum_{j=1}^{q} k \, (\lvert U_j \rvert - 1) = k \, r(T) , $$
olur ve @cor:mati-pack-cover gereğince $E$, $k$ ormanın birleşimidir.
:::

::: example ex:mati-petersen (Petersen çizgesi)
Dış döngünün köşeleri $1, \dots, 5$, iç yıldızın köşeleri $1', \dots, 5'$ olsun. Ayrıtlar $12, 23, 34, 45, 51$ dış ayrıtları, beş $ii'$ ayrıtı ve $1'3', 2'4', 3'5', 4'1', 5'2'$ iç ayrıtlarıdır. Bütün köşelerin $U$ kümesi $\lceil 15 / 9 \rceil = 2$ verir, dolayısıyla bir orman yetmez. İki orman yeter. Birincisi bir kapsayan ağaçtır: beş $ii'$ ayrıtı, $1, 2, 3, 4$ yolu ve $5'2'$ ayrıtı. Öbür altı ayrıt $4, 5, 1$ yolu ve $2', 4', 1', 3', 5'$ yoludur. Demek ki ağaçsallık 2'dir. On sınıfla @thm:mati-tree-packing gereğince, $15 < 18$ olduğundan ortak ayrıtı olmayan iki kapsayan ağaç yoktur.
:::

Orman sayısı, bir çizgenin en yoğun kısmında ne kadar yoğun olduğunun iyi bir ölçüsüdür. Küçük bir $U$ kümesi ayrıtların çoğunu içeriyorsa bir çizgenin toplamda az ayrıtı, ama büyük bir ağaçsallığı olabilir. $\lvert U \rvert \ge 3$ için $\lvert E[U] \rvert \le 3 \lvert U \rvert - 6$ olduğundan, ilmeksiz ve paralel ayrıtsız her düzlemsel çizgenin ağaçsallığı en çok 3'tür.

Birleşim teoreminin ispatı aynı zamanda bir algoritmadır. @alg:mati-intersection algoritmasını $k \lvert E \rvert$ ikili üzerinde çalıştırırız. Sonuç, birleşimi en büyük olan $k$ ayrık küme ve formülün $T$ kümesidir. Çizgeler için $T$, daha çok ağacı yasaklayan bölüntüyü verir. Kısım 8.9 programı gösterir.

::: check chk:mati-union
1. Aynı küme üzerinde $M_1 = U_{1,4}$ ve $M_2 = U_{2,4}$ olsun. $M_1 \vee M_2$ hangi matroiddir?
2. Hangi bölüntü, $K_4$'ün ortak ayrıtı olmayan üç kapsayan ağacı olmadığını gösterir?
3. Bir çizgenin 7 köşesi ve 13 ayrıtı vardır. Neden iki ormanın birleşimi olamaz?
4. @thm:mati-arboricity ilmekleri neden dışlar ve @thm:mati-tree-packing bunu neden gerektirmez?
:::
