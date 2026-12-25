---
title: "Çizgeler ve buketler"
source: content/G5-algebraic-topology/03-van-kampen/04-svk-graphs.md
source_hash: "9c875178"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1, bağlantılı sonlu bir çizgenin homotopi tipinin çemberlerin bir kama toplamınınki olduğunu ispatladı (@prop:htpy-graph-wedge). @prop:svk-wedge ile artık bu kama toplamının grubunu biliyoruz. Bu kısım, herhangi sayıda ayrıtı olan çizgeleri tanımlar ve bir çizgenin grubunu doğrudan bir maksimal ağaçtan, resimden okuyabileceğimiz serbest bir tabanla hesaplar.

## Çizgeler ve ağaçlar

::: definition def:svk-graph (Çizge) {lean="none: this library has no graphs as spaces yet"}
Bir köşeler kümesi $X^0$, bir ayrıtlar kümesi $E$ ve her $e$ ayrıtı için $X^0$'da, eşit olabilen bir başlangıç ve bir bitiş ile verilen $X$'e **topolojik çizge** (topological graph) denir. Uzay olarak $X$, $X^0$'ın ve her ayrıt için $I$'nın bir $I_e$ kopyasının ayrık birleşiminin bir bölüm uzayıdır. Bu uzayda $0 \in I_e$, $e$'nin başlangıcına, $1 \in I_e$ ise bitişine yapıştırılır. $I_e$'nin görüntüsü kapalı $e$ ayrıtıdır.
:::

Bölüm topolojisinin tanımı gereğince bir $W \subseteq X$ kümesi ancak ve ancak her $I_e$'deki ters görüntüsü açık ise ve $W \cap X^0$, ayrık $X^0$ uzayında açık ise açıktır; bu ikincisi bir koşul değildir. Aynısı kapalı kümeler için geçerlidir. Bir *alt çizge*, ayrıtlarının uçlarını içeren, köşelerin ve kapalı ayrıtların bir birleşimidir. Yukarıdaki ölçüt gereğince her alt çizge kapalıdır. Sonlu bir çizge, Bölüm 1'deki sonlu çizgedir. Bir çizge ancak ve ancak yol bağlantılı ise bağlantılıdır. Bunun nedeni şudur: her nokta bir köşeye giden bir yol üzerindedir ve bir yolun bir köşeden ulaşabildiği köşeler açık ve kapalı bir alt çizge gerer.

Bir *ağaç*, Bölüm 1'deki gibi, uzunluğu pozitif olan hiçbir kapalı yürüyüşün farklı ayrıtlardan geçmediği bağlantılı bir çizgedir. Sonlu bir ağaç büzülebilirdir (@lem:htpy-tree). Sonsuz sayıda ayrıtı olan bir ağaç da büzülebilirdir. @lem:htpy-tree lemmasındaki tümevarım artık sona ermez; @exr:svk-tree-contractible bütün ağaçlar için başka bir ispat verir [@hatcher2002, Kısım 1.A].

::: definition def:svk-maximal-tree (Maksimal ağaç) {lean="none: Mathlib has spanning trees only for simple graphs"}
Bir $X$ çizgesinin, ağaç olan ve $X$'in her köşesini içeren bir alt çizgesine **maksimal ağaç** (maximal tree) denir.
:::

$X$'te her köşeyi içeren bir $T$ ağacı, $X$'in ağaç olan alt çizgeleri arasında maksimaldir. $X$'in $T$ dışındaki bir ayrıtının iki ucu da $T$'dedir, bu yüzden onu $T$'ye eklemek farklı ayrıtlardan geçen kapalı bir yürüyüş oluşturur. Bunun karşıtı sonraki lemmadır; bu lemma maksimal ağaçların var olduğunu da ispatlar.

::: lemma lem:svk-maximal-tree (Maksimal ağaçlar vardır) {lean="none: Mathlib has spanning trees only for simple graphs"}
Her bağlantılı $X$ çizgesinin bir maksimal ağacı vardır.
:::

::: proof
$X$'in ağaç olan alt çizgelerini içermeyle sıralayın. Tek bir köşe bunlardan biridir. Ağaçlardan oluşan bir zincirin birleşimi bir ağaçtır. Bağlantılıdır, çünkü herhangi iki noktası zincirin bir ağacındadır. Döngüsü yoktur, çünkü farklı ayrıtlardan geçen kapalı bir yürüyüş sonlu sayıda ayrıt kullanır ve bunların hepsi zincirin bir ağacındadır. Zorn lemması (@thm:cho-zorn) gereğince içermeye göre maksimal olan bir $T$ ağacı vardır. $X$'in bir köşesinin $T$'de olmadığını varsayın. $X$ bağlantılı olduğundan bir $e$ ayrıtının bir ucu $T$'de, öteki $v$ ucu $T$'nin dışındadır. Öyle olmasaydı, $T$'nin köşeleri aralarındaki ayrıtlarla ve öteki köşeler aralarındaki ayrıtlarla, birleşimi $X$ olan, ikisi de kapalı, ayrık ve boş olmayan iki alt çizge olurdu. O zaman $T \cup e$, $T$'den büyük bir ağaçtır ve bu olamaz.
:::

Sonlu bir çizge için Bölüm 1, Zorn lemmasına gerek duymadan, her seferinde bir ayrıt ekleyerek bir maksimal ağaç kurar. $V$ köşesi olan sonlu bir ağacın $V - 1$ ayrıtı vardır. @fig:svk-maximal-tree, $5$ köşesi olan bir çizgede bir maksimal ağaç gösterir.

::: figure fig:svk-maximal-tree {fig=g5-svk-maximal-tree width=0.75}
$5$ köşesi ve $7$ ayrıtı olan bir çizge. Kalın dört ayrıt bir $T$ maksimal ağacı oluşturur. İnce üç ayrıt $e_1$, $e_2$ ve $e_3$, $T$'nin dışındadır. Her biri, $T$'de $x_0$'dan $e_i$'nin başlangıcına, sonra $e_i$ boyunca ve $T$'de geriye giden $\gamma_{e_i}$ ilmeğini verir. Çizgenin grubu bu üç ilmek üzerinde serbesttir.
:::

## Bir çizgenin grubu

$X$ bağlantılı bir çizge, $T$ bir maksimal ağaç ve $x_0$ bir köşe olsun. $T$'nin dışındaki her $e$ ayrıtı için $\gamma_e$, $x_0$'daki şu ilmek olsun. $T$'de $e$'nin başlangıcına, sonra $e$ boyunca, sonra da $T$'de $e$'nin bitişinden $x_0$'a geri gider. $T$'deki yollar, uçları sabit homotopi farkıyla tektir. Gerçekten, $T$ büzülebilirdir (@exr:svk-tree-contractible), dolayısıyla grubu aşikârdır (@thm:fgrp-homotopy-invariance). $T$'de uçları aynı olan $p$ ve $p'$ yolları için $p \cdot \bar{p}'$ ilmeği sıfıra homotoptur, dolayısıyla $p \simeq p'$ olur. Böylece $[\gamma_e]$ sınıfı yalnızca $e$'ye bağlıdır.

::: theorem thm:svk-graph-free (Bir çizgenin grubu serbesttir) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
$X$, bir $T$ maksimal ağacı olan bağlantılı bir çizge olsun. O zaman $\pi_1(X, x_0)$, $X$'in $T$'de olmayan $e$ ayrıtları için $[\gamma_e]$ tabanıyla serbest gruptur.
:::

::: proof
$T$'nin büzülebilir olduğunu kullanırız; @exr:svk-tree-contractible bunu sonsuz bir ağaç için ispatlar. Her ayrıt $T$'deyse $X = T$ büzülebilirdir ve grubu boş harf kümesi üzerindeki serbest gruptur. Değilse, $Y$ bütün köşeleri içeren bir alt çizge olsun. $N(Y)$, $Y$'nin ve öteki ayrıtların, bir uca $I_e$'de ölçülen uzaklığı $\frac13$'ten küçük olan noktalarının birleşimi olsun. Her $I_e$'deki ters görüntüsü açıktır, dolayısıyla $N(Y)$ açıktır. Bu ayrıtların kısa uç parçalarını uçlarına büzmek, $N(Y)$'nin $Y$ üzerine bir deformasyon retraksiyonudur. Bu, ayrık birleşimin yapıştırmaya uyan bir homotopisinden gelir. $N(Y)$'nin ters görüntüsü açık ve doymuştur. Bu yüzden bölüm dönüşümü, @ex:htpy-punctured-torus örneğindeki gibi $N(Y)$ üzerine bir bölüm dönüşümüne kısıtlanır ve @cor:htpy-quotient-homotopy uygulanır.

$T$'nin dışındaki her $e$ ayrıtı için $A_e = N(T \cup e) = N(T) \cup e$ olsun. Bu kümeler açıktır ve $X$'i örter, her biri $x_0$'ı içerir ve $e \neq f$ için her ikili ve her üçlü kesişim $N(T)$'dir. $N(T)$ kümesinin $T$ üzerine bir deformasyon retraksiyonu vardır, dolayısıyla yol bağlantılı ve basit bağlantılıdır. $A_e$ kümesinin $T \cup e$ üzerine bir deformasyon retraksiyonu vardır. @lem:htpy-graph-hep ispatı, tek $e$ ayrıtı için, $(T \cup e, T)$ çiftinin homotopi genişleme özelliğine sahip olduğunu gösterir. @thm:htpy-collapse gereğince $T \cup e \to (T \cup e)/T$ bölüm dönüşümü bir homotopi denkliğidir. Bölüm uzayı, iki ucu yapıştırılmış $e$ ayrıtıdır, yani bir çemberdir (@prop:spq-circle) ve bölüm dönüşümü $\gamma_e$'yi bir kez dolanan ilmeğe gönderir. Demek ki $\pi_1(A_e) \cong \mathbb{Z}$ olur ve bu grubu $[\gamma_e]$ üretir (@thm:fgrp-circle, @thm:fgrp-homotopy-invariance). $N$ aşikâr olmak üzere @thm:svk-van-kampen gereğince $\pi_1(X)$, $\mathbb{Z}$'nin bu kopyalarının serbest çarpımıdır ve bu, $[\gamma_e]$'ler üzerindeki serbest gruptur (@ex:svk-free-group).
:::

A3'ün notlarında söz verdiği ispat budur: bir çizgenin temel grubu serbesttir.

::: corollary cor:svk-graph-rank (Bir çizgenin rankı) {lean="none: the proof needs the group of a graph, which this library has not stated yet"}
$V$ köşesi ve $E$ ayrıtı olan bağlantılı sonlu bir çizgenin grubu $F_{E - V + 1}$'dir. Bağlantılı sonlu iki çizgenin homotopi tipi ancak ve ancak $E - V$ sayıları aynıysa aynıdır.
:::

::: proof
Bir maksimal ağacın $V - 1$ ayrıtı vardır, dolayısıyla $E - V + 1$ ayrıt onun dışındadır ve @thm:svk-graph-free uygulanır. İki çizgenin $E - V$ sayısı aynıysa, ikisinin de homotopi tipi $E - V + 1$ çemberin bir kama toplamınınkidir (@prop:htpy-graph-wedge). Homotopi tipleri aynıysa grupları izomorftur (@thm:fgrp-homotopy-invariance) ve bir serbest grubun rankını grup belirler (@prop:pres-rank).
:::

@fig:svk-maximal-tree içindeki çizgenin $7 - 5 + 1 = 3$ serbest üreteci vardır. $4$ köşeli tam çizgede $E = 6$ ve $V = 4$'tür, dolayısıyla grubu $F_3$'tür. Teta çizgesinde $E = 3$ ve $V = 2$'dir ve grubu, @ex:svk-figure-eight ile uyumlu olarak $F_2$'dir.

::: definition def:svk-bouquet (Çember buketi) {lean="none: Mathlib has no bouquet of circles"}
Bir $J$ kümesiyle indekslenmiş $\bigvee_{j \in J} S^1$ kama toplamına **çember buketi** (bouquet of circles) denir. Çizge olarak tek bir köşesi ve her $j \in J$ için, iki ucu da bu köşede olan bir ayrıtı vardır.
:::

Buketin grubu, tek köşeli ağaçla @thm:svk-graph-free ya da @prop:svk-wedge gereğince $F(J)$'dir. @prop:htpy-graph-wedge ispatı, @lem:htpy-graph-hep aynı anda bütün ayrıtlar üzerinde ve @exr:svk-tree-contractible ile kullanılarak, sonsuz bağlantılı bir $X$ çizgesi için de geçerlidir: $X$'in homotopi tipi, $T$'nin dışındaki ayrıtlar üzerindeki $X / T$ buketininkidir.

## Serbest grubun Cayley çizgesi

$F_2$'nin $a$ ve $b$ üreteçleri için $\Gamma$ Cayley çizgesi (@def:cos-cayley-graph), @def:svk-graph anlamında bir çizgedir. Köşeleri $F_2$'nin elemanlarıdır ve her $w$ için $w$'den $w a$'ya giden $a$ etiketli bir ayrıtı ve $w$'den $w b$'ye giden $b$ etiketli bir ayrıtı vardır. A3, $\Gamma$'nın bir ağaç olduğunu gösterdi: $1$'den çıkan ve geri dönmeyen bir yürüyüş indirgenmiş bir kelime okur ve farklı iki indirgenmiş kelime farklı elemanları belirtir. @fig:svk-cayley-tree, $1$'e uzaklığı en çok $4$ olan köşeleri çizer. Uzunluğu $n \ge 1$ olan indirgenmiş kelimelerin sayısı $4 \cdot 3^{n - 1}$'dir, çünkü ilk harf için $4$, sonraki her harf için $3$ seçenek vardır. Demek ki $4$ yarıçaplı yuvarın $1 + 4 + 12 + 36 + 108 = 161$ köşesi vardır.

::: figure fig:svk-cayley-tree {fig=g5-svk-cayley-tree width=0.75}
$F_2$'nin $4$ derinliğine kadar Cayley çizgesi. $1$ köşesi ortadadır. Yatay ayrıtlar $a$ harfini, dikey ayrıtlar $b$ harfini taşır ve ağaç kendisiyle kesişmesin diye ayrıtlar her adımda yarıya iner. $\Gamma$'nın her köşesinin dört komşusu vardır.
:::

$\Gamma$'nın her köşesini $S^1 \vee S^1$'in $x_0$ noktasına, $a$ etiketli her ayrıtı $a$ ilmeğinin çevresine bir kez ve $b$ etiketli her ayrıtı $b$ ilmeğinin çevresine bir kez gönderin. Bu $p \colon \Gamma \to S^1 \vee S^1$ dönüşümü, yukarıdaki açık kümeler ölçütü gereğince süreklidir. $S^1 \vee S^1$'de ilmeklerden bir kelimenin sırasıyla geçen bir yol, $\Gamma$'da $1$'den çıkan ve aynı kelimeyi okuyan yürüyüşe yükselir. Yükseltme ancak ve ancak kelime $1$'e indirgeniyorsa, yani yol sıfıra homotopsa bir ilmektir. Bölüm 4 bunu kesinleştirir: $p$, sekiz şeklinin evrensel örtüsüdür ve onun örtü çizgeleri Nielsen-Schreier teoreminin (@thm:pres-nielsen-schreier) bir ispatını verir.

::: check chk:svk-graphs
1. $6$ köşesi ve $9$ ayrıtı olan, üçgen prizmanın ayrıtlarının çizgesi için $E - V + 1$'i bulun.
2. @fig:svk-maximal-tree içinde ağacın yerine başka bir maksimal ağaç koyun. Serbest üreteçlerin sayısı değişir mi?
3. $F_2$'nin Cayley çizgesinde $1$'e uzaklığı tam olarak $3$ olan kaç köşe vardır ve $a$, $b$, $b^{-1}$, $a$ yürüyüşünün ulaştığı köşeyi hangi indirgenmiş kelime belirtir?
:::
