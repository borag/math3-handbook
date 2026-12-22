---
title: Dirac ve Ore
source: content/D3-graph-theory/04-hamiltonicity/01-ham-ore.md
source_hash: "20d97bee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1'de Hamilton döngüsü, bütün köşelerden geçen bir döngü olarak tanımlandı (@def:hamiltonian-cycle). Şimdi böyle bir döngüsü olan çizgelere ve aynı işi geri dönmeden yapan yollara ad veriyoruz.

::: definition def:ham-hamiltonian-path (Hamilton yolları ve çizgeleri)
$G$ çizgesinin bir **Hamilton yolu** (Hamiltonian path), $G$'nin her köşesini içeren bir yoldur. Hamilton döngüsü olan bir çizgeye **Hamilton çizgesi** (Hamiltonian graph), Hamilton yolu olan bir çizgeye **izlenebilir çizge** (traceable graph) denir.
:::

::: lean def:ham-hamiltonian-path
:::

Bir Hamilton çizgesi izlenebilirdir: döngünün bir ayrıtını silin. Bunun karşıtı doğru değildir. $P_n$ yolu izlenebilirdir ve $n \ge 3$ için hiç döngüsü yoktur. İki soru birbirine yakındır ve bir numara ikinci soruyu birinciye çevirir. $G \vee K_1$ *katılımı*, $G$ çizgesine, $G$'nin her köşesine komşu olan yeni bir $y$ köşesi eklenerek elde edilen çizgedir.

::: proposition prop:ham-traceable (Döngülerden yollara)
En az iki köşesi olan bir $G$ çizgesi, ancak ve ancak $G \vee K_1$ bir Hamilton çizgesi ise izlenebilirdir.
:::

::: proof
$v_1, \dots, v_n$, $G$'nin bir Hamilton yolu olsun. O zaman $y, v_1, \dots, v_n, y$, $G \vee K_1$ çizgesinin bir Hamilton döngüsüdür. Tersine, $G \vee K_1$ çizgesinin bir Hamilton döngüsünden $y$'yi silin. Geriye $G$'nin bütün köşelerinden geçen bir yol kalır.
:::

::: lean prop:ham-traceable
:::

## Kesişme argümanı

D1'deki Dirac teoremi ispatında asıl işi yapan bir adım vardır: bazı köşelerden geçen bir yol, iki ucunun çok sayıda komşusu olduğunda aynı köşelerden geçen bir döngüye kapanır. Bu adımı ayrıca ele alıyoruz.

::: lemma lem:ham-crossing (Kesişme lemması) {lean="none: the crossing argument on a Hamiltonian path is long; the D1 proof of Dirac's theorem has about 200 lines"}
$G$'nin $n \ge 3$ köşesi olsun ve $v_1, \dots, v_n$, $G$'nin bir Hamilton yolu olsun. $v_1$ ile $v_n$ komşu değilse ve $\deg(v_1) + \deg(v_n) \ge n$ ise $G$ bir Hamilton çizgesidir.
:::

::: proof
$A$, $v_1 v_{i+1} \in E(G)$ olan $i$ indislerinin kümesi, $B$ de $v_i v_n \in E(G)$ olan $i$ indislerinin kümesi olsun. $v_1 v_n$ bir ayrıt olmadığından $v_1$'in her komşusu, $1 \le i \le n - 2$ olmak üzere bir $v_{i+1}$ köşesidir. Aynı biçimde $v_n$'nin her komşusu, $2 \le i \le n - 1$ olmak üzere bir $v_i$ köşesidir. Dolayısıyla $A$ ve $B$, $\{1, \dots, n - 1\}$ kümesinin alt kümeleridir ve şu eşitsizlik sağlanır:
$$ \lvert A \rvert + \lvert B \rvert = \deg(v_1) + \deg(v_n) \ge n > n - 1 . $$
Bu yüzden bir $i$ indisi iki kümede de bulunur. O zaman $v_1 v_{i+1}$ ve $v_i v_n$ birer ayrıttır ve şu dizi
$$ v_1, v_2, \dots, v_i, v_n, v_{n-1}, \dots, v_{i+1}, v_1 $$
bir Hamilton döngüsüdür.
:::

@fig:ham-crossing içindeki resim sayımı gösteriyor. $v_1$'e değen ayrıtlar doğrunun üstünden, $v_n$'ye değen ayrıtlar altından geçer. Bunlardan ikisi aynı $v_i v_{i+1}$ aralığının üzerinden geçer ve döngü bu aralığı atlar.

::: figure fig:ham-crossing {fig=d3-ham-crossing width=0.8}
$n = 9$ için kesişme lemması. $v_1$ köşesinin komşuları $v_2, v_3, v_5, v_7, v_8$'dir, yani $A = \{1, 2, 4, 6, 7\}$. $v_9$ köşesinin komşuları $v_3, v_4, v_6, v_8$'dir, yani $B = \{3, 4, 6, 8\}$. $4$ indisi iki kümede de bulunur ve döngü, kesikli $v_4 v_5$ ayrıtı yerine $v_1 v_5$ ve $v_4 v_9$ ayrıtlarını kullanır.
:::

## Ore teoremi

Dirac her köşede büyük bir derece ister. Ore, ispatın yalnızca yolun iki ucunda büyük derece gerektirdiğini ve bu uçların komşu olmadığını gördü [@ore1960].

::: theorem thm:ham-ore (Ore teoremi) {lean="none: rests on the crossing lemma"}
$G$'nin $n \ge 3$ köşesi olsun ve komşu olmayan her $u$, $v$ köşe çifti için $\deg(u) + \deg(v) \ge n$ olsun. O zaman $G$ bir Hamilton çizgesidir.
:::

::: proof
$G$'nin Hamilton çizgesi olmadığını varsayalım. Çizge Hamilton çizgesi olmadığı sürece $G$'ye tek tek ayrıt ekleyin ve son çizgeye $H$ deyin. Ayrıt eklemek hiçbir dereceyi küçültmez, bu yüzden $H$ de koşulu sağlar. $K_n$ tam çizgesi bir Hamilton çizgesidir, dolayısıyla $H \ne K_n$. $u$ ve $v$, $H$'de komşu olmayan iki köşe olsun. $H$'nin seçimi gereğince $H + uv$ çizgesinin bir Hamilton döngüsü vardır ve bu döngü $uv$ ayrıtını kullanır. Bu döngüden $uv$ ayrıtını silin. Sonuç, $H$'nin $u$'dan $v$'ye giden bir Hamilton yoludur. $\deg_H(u) + \deg_H(v) \ge n$ olduğundan @lem:ham-crossing gereğince $H$ bir Hamilton çizgesidir. Bu bir çelişkidir.
:::

Dirac teoremi bundan çıkar: her derece en az $n/2$ ise her köşe çiftinin derece toplamı en az $n$'dir. Ore koşulu daha zayıftır. $n \ge 5$ için $K_{n-1}$ çizgesini alın ve köşelerinden ikisine komşu olan bir $x$ köşesi ekleyin. $x$'e komşu olmayan bir $w$ köşesinin derecesi $n - 2$'dir, yani $\deg(x) + \deg(w) = n$. Ore teoremi uygulanır, Dirac teoremi ise uygulanmaz, çünkü $\deg(x) = 2 < n/2$.

$n$ sınırı $n - 1$'e indirilemez. Bir $w$ köşesini paylaşan iki $K_{k+1}$ tam çizgesi alın. Bu çizgenin $n = 2k + 1$ köşesi vardır. Komşu olmayan iki köşe farklı bloklarda bulunur ve her birinin derecesi $k$'dir, yani derece toplamı $2k = n - 1$'dir. Çizgenin bir $w$ kesim köşesi vardır ve $G - w$ çizgesinin iki bileşeni vardır, bu yüzden @prop:conn-hamilton-components gereğince $G$'nin Hamilton döngüsü yoktur. @exr:ham-ore-edges alıştırması, Hamilton döngüsü olmayan bir çizgenin en çok kaç ayrıtı olabileceğini bulmak için Ore teoremini kullanır.

Aynı yöntem Hamilton yolları için de işe yarar. Komşu olmayan herhangi iki köşe için $\deg(u) + \deg(v) \ge n - 1$ ise $G \vee K_1$ çizgesinin $n + 1$ köşesi vardır ve bu çizgedeki derece toplamları en az $n + 1$'dir. Ore teoremi ve @prop:ham-traceable, $G$'nin izlenebilir olduğunu gösterir.

::: check chk:ham-ore
1. Ore teoremi $K_{3,3}$ için uygulanır mı? $K_{3,4}$ için?
2. @lem:ham-crossing ispatında $i = n - 1$ indisi neden $A$ kümesinde olamaz?
3. $K_5$'e, her biri $K_5$'in aynı iki $a$ ve $b$ köşesine komşu olan $x$ ve $y$ köşelerini ekleyin. Ore teoremi uygulanır mı? Çizge bir Hamilton çizgesi midir?
:::
