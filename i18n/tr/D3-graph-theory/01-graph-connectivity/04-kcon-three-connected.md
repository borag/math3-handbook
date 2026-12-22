---
title: Daraltma ve 3-bağlantılı çizgeler
source: content/D3-graph-theory/01-graph-connectivity/04-kcon-three-connected.md
source_hash: "0404ab6d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kulak ayrışımı, 2-bağlantılı bir çizgeyi bir döngüden kurar. 3-bağlantılı çizgeler için de benzer bir aşağı iniş yolu vardır: çizge 3-bağlantılı kalacak biçimde bir ayrıtı daraltırız. Bölüm 12 bunu, Kuratowski teoremini tümevarımla ispatlamak için kullanır.

## Daraltma

::: definition def:kcon-contraction (Bir ayrıtın daraltılması)
$e = xy$, bir $G$ çizgesinin bir ayrıtı olsun. $e$'nin **daraltma** (contraction) işlemi $G/e$ çizgesini verir. Bu işlem $x$ ve $y$ köşelerini siler, yeni bir $v_e$ köşesi ekler ve $v_e$'yi, $G$'de $x$'e ya da $y$'ye komşu olan diğer her köşeye bağlar.
:::

::: lean def:kcon-contraction
:::

Böylece $G/e$ çizgesinin $n - 1$ köşesi ve $m - 1 - t$ ayrıtı olur. Burada $t$, $G$'nin $e$'yi içeren üçgenlerinin sayısıdır. Daraltma iki bileşeni birleştirmez, bu yüzden $G$ bağlantılı ise $G/e$ de bağlantılıdır. $G/e$ çizgesinin $v_e$ içermeyen bir $S$ köşe kümesi, aynı zamanda $G$'nin de bir köşe kümesidir ve $(G - S)/e = G/e - S$ olur.

Daraltma bağlantılılığı düşürebilir. @fig:kcon-contraction, $abc$ ve $a'b'c'$ üçgenlerinin $aa'$, $bb'$ ve $cc'$ ayrıtlarıyla bağlandığı [prizma]{.idx} çizgesini gösteriyor. Prizma 3-bağlantılıdır, $aa'$ ile daraltması da öyledir, ama $ab$ ile daraltması değildir.

::: figure fig:kcon-contraction {fig=d3-kcon-contraction width=1.0}
Solda: 3-bağlantılı olan prizma. Ortada: $aa'$ daraltması, merkezi $w$ ve dış döngüsü $b\,c\,c'\,b'$ olan, $\kappa = 3$ değerli tekerlek çizgesini verir. Sağda: $ab$ daraltması $c$ köşesini 2 dereceli bırakır, yani $\kappa = 2$ olur.
:::

İlk adım, kötü bir daraltmanın neye benzediğini bulur.

::: lemma lem:kcon-bad-contraction (Kötü bir daraltma ayırıcı bir üçlü verir) {lean="none: Mathlib has no edge contraction and no vertex connectivity; to move separating sets through a contraction is long"}
$G$, en az beş köşeli 3-bağlantılı bir çizge olsun. $e = xy$ de $G/e$ çizgesinin 3-bağlantılı olmadığı bir ayrıt olsun. O zaman $G$'de $\{x, y, z\}$ kümesinin $G$'nin bir ayırıcı kümesi olduğu bir $z \notin \{x, y\}$ köşesi vardır.
:::

::: proof
$G/e$ çizgesinin $n - 1 \ge 4$ köşesi vardır, bu yüzden en çok iki köşeli bir $S$ ayırıcı kümesi vardır. $v_e \notin S$ ise $G - S$ çizgesi, bağlantısız olan $G/e - S$ çizgesine daraltılır. Bu durumda $G - S$ bağlantısızdır ve bu imkânsızdır. Demek ki $v_e \in S$ olur. $S = \{v_e\}$ ise $G - \{x, y\} = G/e - v_e$ bağlantısızdır, bu da yine imkânsızdır. Demek ki $S = \{v_e, z\}$ olur ve $G - \{x, y, z\} = G/e - S$ bağlantısızdır.
:::

## Thomassen lemması

En çok dört köşeli 3-bağlantılı bir çizge $K_4$'tür ve $K_4$'ün her daraltması 3-bağlantılı olmayan $K_3$'ü verir. Diğer her 3-bağlantılı çizgenin iyi bir ayrıtı vardır [@thomassen1980].

::: theorem thm:kcon-contractible-edge (Thomassen lemması) {lean="none: needs edge contraction and 3-connectivity, which Mathlib does not have; the proof is long"}
$K_4$'ten farklı her 3-bağlantılı $G$ çizgesinin, $G/e$ çizgesini 3-bağlantılı yapan bir $e$ ayrıtı vardır.
:::

::: proof
Çizgenin en az beş köşesi vardır. Bir gözlemden yararlanırız: 3-bağlantılı bir çizgede $T$, 3 köşeli bir ayırıcı küme ise her $t \in T$ köşesinin, $G - T$ çizgesinin her bileşeninde bir komşusu vardır. Gerçekten, $t$ köşesinin $C$ bileşeninde komşusu yoksa $T \setminus \{t\}$ kümesi $C$'yi diğer bileşenlerden ayırır ve bu, 2 köşeli bir ayırıcı küme olur.

Hiçbir ayrıtın iyi olmadığını varsayalım. @lem:kcon-bad-contraction gereğince her $xy$ ayrıtı için $\{x, y, z\}$ kümesinin $G$'yi ayırdığı bir $z$ köşesi vardır. Bütün $xy$ ayrıtları ve bu tür $z$ köşeleri arasından, $G - \{x, y, z\}$ çizgesinin en az köşeli bir $C$ bileşeni olacak biçimde seçim yapalım. Gözlem gereğince $z$ köşesinin $C$ içinde bir $v$ komşusu vardır. $zv$ ayrıtı da kötüdür, yani $\{z, v, w\}$ kümesinin $G$'yi ayırdığı bir $w$ köşesi vardır.

$xy$ bir ayrıt olduğundan, $x$ ve $y$ köşelerinden $w$'den farklı olanlar $G - \{z, v, w\}$ çizgesinin aynı bileşeninde yer alır. Bu yüzden $G - \{z, v, w\}$ çizgesinin, ne $x$'i ne de $y$'yi içeren bir $D$ bileşeni vardır. Gözlem gereğince $v$ köşesinin $D$ içinde bir $u$ komşusu vardır. Bu $u$, $x$, $y$ ya da $z$ değildir, dolayısıyla $G - \{x, y, z\}$ içindedir ve $v \in C$ köşesine komşudur. Bu nedenle $u \in C$ olur. Şimdi $D$, $G - \{x, y, z\}$ çizgesinin $C$ ile kesişen bağlantılı bir alt çizgesidir, yani $D \subseteq C$ olur. Üstelik $v \in C$ köşesi $D$ içinde değildir. Böylece $D$, $C$'den daha az köşeye sahiptir ve bu, $C$'nin seçimiyle çelişir.
:::

Böylece iyi ayrıtları daraltmak, herhangi bir 3-bağlantılı çizgeden $K_4$'e iner. Yukarı çıkış yolu, daraltmanın tersi olan ve çizgeyi 3-bağlantılı tutan bir [köşe bölme]{.idx} işlemidir.

::: corollary cor:kcon-from-k4 (Her 3-bağlantılı çizge $K_4$'ten gelir) {lean="none: rests on thm:kcon-contractible-edge"}
Bir $G$ çizgesi ancak ve ancak, her $G_{i+1}$ çizgesinin iki ucunun da derecesi en az 3 olan ve $G_{i+1}/xy = G_i$ eşitliğini sağlayan bir $xy$ ayrıtı bulunacak biçimde bir $G_0 = K_4, G_1, \dots, G_k = G$ çizge dizisi varsa 3-bağlantılıdır.
:::

::: proof
$G$ 3-bağlantılı ise @thm:kcon-contractible-edge aşağıya doğru diziyi verir. 3-bağlantılı bir çizgenin iyi bir $xy$ ayrıtının iki ucu da, her köşe gibi, en az 3 derecelidir.

Karşıt yön için $G_i$ 3-bağlantılı olsun ve $H = G_{i+1}$, $H/xy = G_i$ olsun. $S$, $H$'nin en çok iki köşeli bir kümesi olsun. $H - S$ çizgesinin bağlantılı olduğunu gösterelim. $S$, $x$ ve $y$'yi içermiyorsa $(H - S)/xy = G_i - S$ bağlantılıdır, dolayısıyla $H - S$ bağlantılıdır. $S = \{x, y\}$ ise $H - S = G_i - v_{xy}$ bağlantılıdır. $S$, $x$'i içerip $y$'yi içermiyorsa $S'$, $S$'de $x$ yerine $v_{xy}$ konarak elde edilen küme olsun. O zaman $H - S$, $G_i - S'$ çizgesi ile $y$ köşesinin birleşimidir. İlk parça bağlantılıdır ve $y$'nin derecesi en az 3 olduğu için $y$'nin bu parçada bir komşusu vardır. $x$ yerine $y$'nin olduğu durum aynıdır.
:::

## Tekerlekler

::: definition def:kcon-wheel (Tekerlek)
$n \ge 3$ için $W_n$ **tekerlek** (wheel) çizgesi, [dış döngü]{.idx} adı verilen $C_n$ döngüsüne, [merkez]{.idx} adı verilen bir köşe daha eklenerek elde edilir. Merkez dış döngünün bütün köşelerine komşudur. Merkezdeki ayrıtlara [kol]{.idx} denir.
:::

::: lean def:kcon-wheel
:::

$W_3$ tekerleği $K_4$'tür ve @fig:kcon-contraction içindeki ortadaki çizge $W_4$'tür. Her tekerlek 3-bağlantılıdır: merkez çıkarılınca bir döngü kalır ve merkez bütün diğer köşelere bağlıdır. $n \ge 4$ için $W_n$'nin bir dış döngü ayrıtının daraltılması $W_{n-1}$'i verir. Bir kolun daraltılmasıyla elde edilen çizge 3-bağlantılı değildir.

Tutte daha fazlasını istedi: hiçbir ayrıtı birleştirmeyen, yani $e$'nin hiçbir üçgen üzerinde olmadığı bir daraltma. Tekerlekler, bunun mümkün olmadığı çizgelerdir. $n \ge 4$ olan $W_n$ içinde herhangi bir ayrıtın silinmesi 2 dereceli bir köşe bırakır ve her dış döngü ayrıtı merkezle bir üçgen üzerindedir.

::: theorem thm:kcon-tutte-wheel (Tutte tekerlek teoremi) {lean="none: needs wheels, edge contraction and 3-connectivity, which Mathlib does not have; the proof is long"}
$G$, tekerlek olmayan 3-bağlantılı bir çizge olsun. O zaman $G$'nin, $G - e$ çizgesini 3-bağlantılı yapan ya da hiçbir üçgen üzerinde olmayıp $G/e$ çizgesini 3-bağlantılı yapan bir $e$ ayrıtı vardır.
:::

Tutte'nin ispatı [@tutte1961] kaynağındadır. Böylece her 3-bağlantılı çizge, bir tekerlekten ayrıt ekleyerek ve köşeleri bölerek elde edilir. @cor:kcon-from-k4 yalnızca bölmelerle $K_4 = W_3$'ten başlar, ama bölmeleri aynı anda birkaç ayrıt ekleyebilir.

::: check chk:kcon-three-connected
1. $K_{3,3}$ çizgesinin bir ayrıtını daraltın. Sonuç 3-bağlantılı mıdır?
2. $Q_3$ küpünün hangi ayrıtları, @thm:kcon-contractible-edge anlamında iyidir?
3. $n \ge 4$ için $W_n$'nin bir kolunun daraltılması neden 2 dereceli iki köşe bırakır?
:::
