---
title: Komütatörler ve değişmelileştirme
source: content/A3-groups/03-homomorphisms-quotients/07-hom-abelianization.md
source_hash: "c57cadd1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$S_3$ değişmeli değildir ama $S_3/A_3$ bölümü değişmelidir. $D_4$ değişmeli değildir ama $D_4/Z$ Klein dörtlü grubudur. Yeterince büyük bir normal alt gruba bölmek her grubu değişmeli yapar. Bu kısım bunu yapan en küçük normal alt grubu bulur.

## Komütatörler

::: definition def:hom-commutator-subgroup (Komütatör ve komütatör alt grubu)
Bir $G$ grubunun $a$ ve $b$ elemanları için $[a, b] = aba^{-1}b^{-1}$ elemanına bu iki elemanın **komütatör**ü (commutator) denir. Bütün komütatörlerin ürettiği $G'$ alt grubuna $G$'nin **komütatör alt grubu** (commutator subgroup) denir. $G/G'$ bölümüne $G$'nin **değişmelileştirme**si (abelianization) denir.
:::

::: lean def:hom-commutator-subgroup
:::

Komütatör, $a$ ve $b$'nin değişmeli olmaktan ne kadar uzak olduğunu ölçer: $ab = [a, b]\,ba$ olduğundan ancak ve ancak $[a, b] = e$ ise $ab = ba$ olur. Bir grup, ancak ve ancak $G' = \{e\}$ ise değişmelidir. Bir komütatörün tersi bir komütatördür, $[a, b]^{-1} = [b, a]$, ama iki komütatörün çarpımı komütatör olmak zorunda değildir. Bu yüzden $G'$, üretilen bir alt grup olarak tanımlanır.

::: example ex:hom-commutators (Komütatör alt grupları)
1. $S_3$ içinde $[(1\ 2), (1\ 3)] = (1\ 2)(1\ 3)(1\ 2)(1\ 3) = (1\ 3\ 2)(1\ 3\ 2) = (1\ 2\ 3)$. Demek ki $S_3'$, $A_3$'ü içerir. Her komütatör çifttir, çünkü $\operatorname{sgn}[a, b] = \operatorname{sgn} a \operatorname{sgn} b \operatorname{sgn} a \operatorname{sgn} b = 1$. Böylece $S_3' = A_3$.
2. $D_n$ içinde $[r, s] = rsr^{-1}s^{-1} = r^2 s s^{-1} = r^2$ olur. Bu, @sec:hom-automorphisms kısmındaki $rsr^{-1} = r^2 s$ hesabından gelir. Demek ki $D_n'$, $\langle r^2 \rangle$'yi içerir. @exr:hom-commutator-dn alıştırması $D_n' = \langle r^2 \rangle$ olduğunu gösterir. $D_4$ içinde bu alt grup $\{e, r^2\}$'dir.
3. $Q_8$ içinde $[i, j] = iji^{-1}j^{-1} = ij(-i)(-j) = ijij = k^2 = -1$ olur, dolayısıyla $Q_8' = \{1, -1\}$.
:::

::: proposition prop:hom-abelianization (En büyük değişmeli bölüm)
$G$ bir grup olsun. O zaman:

1. $G'$, $G$'nin normal alt grubudur ve $G/G'$ değişmelidir;
2. bir $N$ normal alt grubu için $G/N$ bölümü ancak ve ancak $G' \subseteq N$ ise değişmelidir;
3. $G$'den değişmeli bir $A$ grubuna giden her $\varphi$ homomorfizması, tek bir $\bar\varphi : G/G' \to A$ homomorfizması için $\bar\varphi \circ \pi$ biçimindedir.
:::

::: proof
1. Bir komütatörün eşleniği bir komütatördür, $g[a, b]g^{-1} = [gag^{-1}, gbg^{-1}]$, çünkü $c_g$ bir homomorfizmadır. Böylece $c_g$, $G'$'nin bir üreteç kümesini $G'$ içine gönderir. Bu yüzden $G'$'yi $G'$ içine gönderir ve @prop:hom-normal-test gereğince $G'$ normaldir. $G/G'$ grubunun değişmeli olması, 2. maddenin $N = G'$ durumudur.
2. $G/N$ içinde ancak ve ancak $abN = baN$, yani $[a, b] = ab(ba)^{-1} \in N$ ise $(aN)(bN) = (bN)(aN)$ olur. Demek ki $G/N$, ancak ve ancak $N$ her komütatörü içeriyorsa, yani $N \supseteq G'$ ise değişmelidir.
3. $A$ değişmeli olduğundan $\varphi([a, b]) = \varphi(a)\varphi(b)\varphi(a)^{-1}\varphi(b)^{-1} = e$ olur. Böylece $G' \subseteq \ker \varphi$ ve @prop:hom-universal, $\bar\varphi$'yi verir.
:::

::: lean prop:hom-abelianization
:::

Demek ki $G/G'$, $G$'nin en büyük değişmeli bölümüdür: üçüncü izomorfizma teoremine göre, değişmeli olan her $G/N$ bölümü onun bir bölümüdür. 3. maddeye göre $G$'den değişmeli bir gruba giden her dönüşüm $G/G'$ üzerinden ayrışır.

## Merkezler ve komütatörler yan yana

`quotient` paketi merkezi ve komütatör alt grubunu bir tablodan hesaplar. Paketin testleri aşağıdaki mertebeleri kontrol eder.

| Grup | Mertebe | $\lvert Z(G) \rvert$ | $\lvert G' \rvert$ | $G/G'$ |
| --- | --- | --- | --- | --- |
| $S_3$ | 6 | 1 | 3 | mertebesi 2 |
| $D_4$ | 8 | 2 | 2 | Klein dörtlü grubu |
| $Q_8$ | 8 | 2 | 2 | Klein dörtlü grubu |
| $D_5$ | 10 | 1 | 5 | mertebesi 2 |
| $A_4$ | 12 | 1 | 4 | mertebesi 3 |
| $D_6$ | 12 | 2 | 3 | mertebesi 4 |
| $S_4$ | 24 | 1 | 12 | mertebesi 2 |

$A_4$ içinde komütatör alt grubu $V$'dir ve $A_4/V$'nin mertebesi 3'tür. $S_4$ içinde komütatör alt grubu $A_4$'tür. Hem $D_4$ hem $Q_8$ içinde merkez ve komütatör alt grubu, mertebesi 2 olan aynı alt gruptur ve değişmelileştirme Klein dörtlü grubudur. Bölüm 10 komütatör alt grubu üzerine kurulur: $G'$ alınır, sonra $G''$ alınır ve bu böyle sürer. Bu zincir $\{e\}$'ye ulaştığında $G$ çözülebilir grup olarak adlandırılır.

::: check chk:hom-abelianization
1. Değişmeli bir grupta $[a, b]$'yi hesaplayın.
2. $S_3$'ten değişmeli bir gruba giden her homomorfizma $(1\ 2\ 3)$'ü neden birim elemana gönderir?
3. Değişmelileştirmesini kullanarak $Q_8$'den $\mathbb{Z}/2$'ye giden bütün homomorfizmaları bulun.
:::
