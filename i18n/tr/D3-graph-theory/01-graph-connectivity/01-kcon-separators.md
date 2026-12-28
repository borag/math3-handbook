---
title: Ayırıcı kümeler ve bağlantılılık
source: content/D3-graph-theory/01-graph-connectivity/01-kcon-separators.md
source_hash: "5df78cf5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$G$ çizgesinde herhangi iki köşe bir yürüyüşle birleştirilebiliyorsa $G$ [[connected-graph|bağlantılıdır]] (@def:connected). Çizgenin ne kadar iyi bağlandığını ölçmek için, parçalanmadan önce çıkarılması gereken köşeleri ya da ayrıtları sayarız. $S$ köşe kümesi için $G - S$, $S$'nin köşeleri ve bu köşelerdeki bütün ayrıtlar çıkarılınca kalan çizgedir. $F$ ayrıt kümesi için $G - F$ bütün köşeleri tutar ve $F$'nin ayrıtlarını çıkarır.

## Bağlantılılık

::: definition def:kcon-separating-set (Ayırıcı küme)
$G - S$ çizgesinin birden fazla [[connected-component|bileşeni]] varsa $S \subseteq V(G)$ kümesine $G$'nin bir **ayırıcı küme**si (separating set) denir. $S$'nin dışındaki $x$ ve $y$ köşeleri için, bu iki köşe $G - S$'nin farklı bileşenlerinde bulunuyorsa $S$, $x$'i $y$'den [ayırır]{.idx}.
:::

::: lean def:kcon-separating-set
:::

$x$'i $y$'den ayıran bir küme, $x$'ten $y$'ye giden her yolu keser ve bunun karşıtı da doğrudur. $x$ ve $y$ komşuysa, diğer köşelerden oluşan hiçbir küme onları ayıramaz. @fig:kcon-opening içinde $\{d\}$ kümesi $a$'yı $e$'den, $\{a, c\}$ kümesi $b$'yi $d$'den ayırır.

::: definition def:kcon-connectivity (Bağlantılılık)
$G - S$ bağlantısız olacak ya da yalnızca bir köşesi kalacak biçimdeki $S \subseteq V(G)$ kümelerinin en küçük büyüklüğüne $G$ çizgesinin **bağlantılılık** (connectivity) sayısı denir ve bu sayı $\kappa(G)$ ile gösterilir.
:::

::: lean def:kcon-connectivity
:::

İkinci seçenek tam çizgeler için vardır. Hiçbir köşe kümesi $K_n$'yi bağlantısız yapmaz, çünkü $K_n - S$ yine bir tam çizgedir ve $n - 1$ köşe çıkınca $K_n$ tek köşeye iner. Bu yüzden $\kappa(K_n) = n - 1$ olur. Diğer her $G$ çizgesinde komşu olmayan iki köşe $x, y$ vardır ve $V(G) \setminus \{x, y\}$ onları ayırır. Böylece $\kappa(G) \le n - 2$ olur ve $\kappa(G)$, bir ayırıcı kümenin en küçük büyüklüğüdür.

::: definition def:kcon-k-connected (k-bağlantılı çizge)
$G$ çizgesinin $k$'den fazla köşesi varsa ve $k$'den az köşeli her $S$ kümesi için $G - S$ bağlantılıysa $G$'ye bir **k-bağlantılı çizge** (k-connected graph) denir.
:::

::: lean def:kcon-k-connected
:::

Yani $G$ ancak ve ancak $\kappa(G) \ge k$ ise $k$-bağlantılıdır ve $\kappa(G)$, $G$'nin $k$-bağlantılı olduğu en büyük $k$'dir. Bir çizge, en az üç köşesi varsa ve çıkarılınca onu bağlantısız yapan bir köşesi yoksa 2-bağlantılıdır.

## Ayrıt bağlantılılığı

Kasabalar gibi yollar da kapanabilir. $\varnothing \ne X \ne V(G)$ olan bir $X$ köşe kümesi için [ayrıt kesimi]{.idx} $[X, \overline{X}]$, bir ucu $X$'te, öbür ucu $\overline{X} = V(G) \setminus X$ tümleyeninde olan ayrıtların kümesidir. $[X, \overline{X}]$ çıkarılınca $X$ ile $\overline{X}$ arasında hiçbir ayrıt kalmaz, bu yüzden $G$ bağlantısız olur.

::: definition def:kcon-edge-connectivity (Ayrıt bağlantılılığı)
En az iki köşesi olan bir $G$ çizgesinin **ayrıt bağlantılılığı** (edge connectivity) $\kappa'(G)$, $G - F$ bağlantısız olacak biçimdeki $F$ ayrıt kümelerinin en küçük büyüklüğüdür. Bir çizge, en az iki köşesi varsa ve $k$'den az ayrıtlı her $F$ kümesi için $G - F$ bağlantılıysa bu çizgeye **k-ayrıt-bağlantılı çizge** (k-edge-connected graph) denir.
:::

::: lean def:kcon-edge-connectivity
:::

$G$'yi bağlantısız yapan en küçük $F$ kümesi bir ayrıt kesimidir: $X$, $G - F$'nin bir bileşeninin köşe kümesiyse $[X, \overline{X}] \subseteq F$ olur ve $F$'nin seçiminden dolayı eşitlik sağlanır. [[bridge|Köprü]], büyüklüğü 1 olan bir ayrıt kesimidir. Bu yüzden en az iki köşeli bağlantılı bir çizge ancak ve ancak köprüsü yoksa 2-ayrıt-bağlantılıdır.

## Whitney eşitsizliği

$\delta(G)$ en küçük derece olsun. Derecesi $\delta(G)$ olan bir köşedeki ayrıtlar bir ayrıt kesimi oluşturur ve bu ayrıtlar çıkarılınca o köşe yalıtılmış kalır. Bu yüzden $G$'nin en az iki köşesi varsa $\kappa'(G) \le \delta(G)$ olur. Whitney'in aşağıdaki teoremine göre [@whitney1932], bir köşe kesimi en çok bir ayrıt kesimi kadar büyüktür.

::: theorem thm:kcon-whitney-inequality (Whitney eşitsizliği) {lean="none: this library has only the bound of the edge connectivity by the least degree, not the bound of the connectivity by the edge connectivity"}
En az iki köşesi olan her $G$ çizgesi için
$$ \kappa(G) \le \kappa'(G) \le \delta(G) . $$ {#eq:kcon-whitney}
:::

::: proof
İkinci eşitsizlik yukarıda gösterildi. Birincisi için $[X, \overline{X}]$, büyüklüğü $k = \kappa'(G)$ olan bir ayrıt kesimi olsun. $X$'in her köşesi $\overline{X}$'in her köşesine komşuysa $a = \lvert X \rvert$ için $k = a(n - a)$ olur ve $a(n - a) - (n - 1) = (a - 1)(n - a - 1) \ge 0$ bulunur. Böylece $k \ge n - 1 \ge \kappa(G)$ olur.

Aksi durumda, komşu olmayan $x \in X$ ve $y \in \overline{X}$ vardır. Kesimin her ayrıtı için bir köşe alarak bir $S$ kümesi kuralım. $x$'teki bir ayrıt için onun $\overline{X}$'teki ucunu, diğer her ayrıt için onun $X$'teki ucunu alın. Bu durumda $\lvert S \rvert \le k$ olur. $xy$ bir ayrıt olmadığı için ne $x$ ne de $y$, $S$'nin içindedir. $x$'ten $y$'ye giden bir yol kesimi $u \in X$ olan bir $uv$ ayrıtıyla geçer ve $u \ne x$ ise $u \in S$, $u = x$ ise $v \in S$ olur. Böylece $S$, $x$'i $y$'den ayırır ve $\kappa(G) \le \lvert S \rvert \le k$ olur.
:::

İki eşitsizlik de kesin olabilir. @fig:kcon-whitney-strict içindeki çizgede $v$ köşesi tek başına bir ayırıcı kümedir, yani $\kappa = 1$ olur. Her ayrıt kesiminin en az iki ayrıtı vardır, yani $\kappa' = 2$ ve $\delta = 3$ olur.

::: figure fig:kcon-whitney-strict {fig=d3-kcon-whitney-strict width=0.8}
$K_4$'ün iki kopyası ve her birinde iki komşusu olan bir $v$ köşesi. $v$ çıkarılınca çizge bağlantısız olur, bu yüzden $\kappa = 1$'dir. Kesikli ayrıtlar en küçük bir ayrıt kesimi oluşturur, bu yüzden $\kappa' = 2$'dir. Her köşenin derecesi en az 3'tür, bu yüzden $\delta = 3$'tür.
:::

## Bazı değerler

::: example
$C_n$ döngü çizgesi bir köşe çıkınca bağlantılı kalır ve üzerinde komşu olmayan iki köşe onu ayırır. Bu yüzden $C_3 = K_3$ için de $\kappa(C_n) = 2$ olur ve Whitney eşitsizliği $\kappa'(C_n) = 2$ verir. $n \ge 3$ için $P_n$ yol çizgesinde $\kappa(P_n) = \kappa'(P_n) = 1$ olur.
:::

::: example
$1 \le m \le n$ ve $n \ge 2$ olmak üzere $G = K_{m,n}$ olsun ve parçaları $A$ ile $B$ olsun. $S$, bir $a \in A$ ve bir $b \in B$ köşesini içermiyorsa $G - S$ bağlantılıdır, çünkü her köşe $a$'ya ya da $b$'ye komşudur. Bu yüzden bir ayırıcı küme $A$'yı ya da $B$'yi içerir ve $A$, $B$'nin köşelerini ayırır. Dolayısıyla $\kappa(K_{m,n}) = m$ olur ve $\delta = m$ olduğundan @eq:kcon-whitney ile $\kappa'(K_{m,n}) = m$ bulunur.
:::

[[hypercube-graph|Küp]] $Q_d$ ve [[petersen-graph|Petersen çizgesi]] için eşitsizlik $\kappa(Q_d) \le d$ ve $\kappa \le 3$ verir. İkisinde de eşitlik vardır. Kısım 5 bunu Petersen çizgesi için, @exr:kcon-cube ise $Q_d$ için ispatlar. Bir makine her $S$ kümesini büyüklük sırasıyla deneyebilir, ama bu yaklaşık $2^n$ test gerektirir.

::: check chk:kcon-separators
1. İki üçgenin tek bir köşeyi paylaşmasıyla oluşan çizgenin $\kappa$ ve $\kappa'$ değerlerini bulun.
2. İki köşeli kümeleri deneyerek $\kappa(Q_3)$ değerini bulun: böyle hiçbir küme $Q_3$'ü neden bağlantısız yapmaz?
3. $k$-bağlantılı bir çizgenin neden en az $k + 1$ köşesi ve en az $k(k + 1)/2$ ayrıtı vardır?
:::
