---
title: "Füzyon"
source: content/A15-finite-group-theory/05-fusion/02-fusn-fusion.md
source_hash: "ec3a73a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde bütün gruplar sonludur, $p$ bir asaldır ve $P$, $G$'nin bir Sylow $p$-alt grubudur. $g \in G$ için $c_g$, $x \mapsto gxg^{-1}$ eşlemesi olsun. $A$, $P$'nin bir alt grubu ise $c_g$'yi sık sık $A$'ya kısıtlarız. O zaman farklı iki $g$ ve $h$ elemanı $A$ üzerinde aynı dönüşümü verebilir. Bu, ancak ve ancak $h^{-1}g \in C_G(A)$ ise olur.

## Tanım

::: definition def:fusn-fusion (Füzyon) {lean="none: Mathlib has the focal subgroup but no name for fused elements"}
$P$'nin iki $x, y$ elemanı, bir $g \in G$ için $y = gxg^{-1}$ ise $G$ içinde *kaynaşıktır*. $P$'nin iki $A, B$ alt grubu, bir $g \in G$ için $B = gAg^{-1}$ ise $G$ içinde kaynaşıktır. Şu dönüşümlerin hepsinin topluluğuna $G$'nin $P$'deki **füzyon**u (fusion) denir:
$$
c_g : A \to P, \quad a \mapsto gag^{-1}, \qquad A \le P, \ g \in G, \ gAg^{-1} \le P .
$$ {#eq:fusn-maps}
$P$'nin kaynaşık elemanlarının sınıfları *füzyon sınıflarıdır*.
:::

İkinci Sylow teoremi (@thm:syl-second) gereğince başka bir $hPh^{-1}$ Sylow $p$-alt grubunun füzyonu, $c_h$ izomorfizması farkıyla aynıdır. Demek ki füzyon yalnızca $G$'ye ve $p$'ye bağlıdır.

Tanım yalnızca eleman ikililerini değil, dönüşümleri kullanır ve bir dönüşüm daha çok bilgi içerir. $p = 3$ ve $A_7$ ile $S_7$ içinde $P = \langle (1\ 2\ 3), (4\ 5\ 6) \rangle$ alın. İki grubun füzyon sınıfları aynıdır. $S_7$ içinde $(4\ 5)$ transpozisyonu, $(1\ 2\ 3)$'ü sabit bırakan ve $(4\ 5\ 6)$'yı tersine götüren bir $P \to P$ dönüşümü verir. $A_7$'de hiçbir eleman bu dönüşümü vermez: $S_7$'nin bunu yapan elemanları, $u \in P$ olmak üzere $u(4\ 5)$ elemanlarıdır ve bunlar tek permütasyondur.

::: definition def:fusn-control (Füzyonun denetimi) {lean="none: not in Mathlib"}
$P \le H \le G$ olsun. @eq:fusn-maps içindeki her $c_g : A \to P$ dönüşümü için, bütün $a \in A$ için $hah^{-1} = gag^{-1}$ olacak biçimde bir $h \in H$ varsa $P$'de **füzyonun denetimi** (control of fusion) $H$ alt grubundadır ya da bu alt grup $P$'de *füzyonu denetler* denir.
:::

$H$ füzyonu denetliyorsa $P$'nin $G$ içinde kaynaşık olan iki elemanı $H$ içinde eşleniktir: $A = \langle x \rangle$ alın. $G$ grubu füzyonu her zaman denetler. Soru, $H$'nin ne kadar küçük olabileceğidir. Kısım 5.1'de $S_4$, onu içeren $S_5$ grubundaki füzyonu denetler.

## Değişmeli bir Sylow alt grubu

Burnside lemması (@lem:tnsf-burnside-fusion) $Z(P)$ merkezinin elemanlarını ele alır. $P$ değişmeli ise bu, $P$'nin tamamıdır. Aynı ispat alt gruplar için de geçerlidir.

::: theorem thm:fusn-abelian (Burnside) {lean="none: a step in the Mathlib proof of the transfer theorem, not stated in this form"}
$P$ değişmeli ise $N_G(P)$, $P$'de füzyonu denetler.
:::

::: proof
$A \le P$ ve $B = gAg^{-1} \le P$ olsun. $P$ değişmeli olduğundan $P$, $C_G(B)$'nin içindedir. $gPg^{-1}$ grubu değişmelidir ve $B$'yi içerir, dolayısıyla o da $C_G(B)$'nin içindedir. İkisi de $C_G(B)$'nin Sylow $p$-alt grubudur. @thm:syl-second gereğince $c\,gPg^{-1}c^{-1} = P$ olan bir $c \in C_G(B)$ vardır. $n = cg$ alın. O zaman $n \in N_G(P)$ olur. $a \in A$ için $nan^{-1} = c(gag^{-1})c^{-1} = gag^{-1}$'dir, çünkü $gag^{-1} \in B$'dir.
:::

@fig:fusn-control ispattaki grupları bir örnekte gösterir.

::: figure fig:fusn-control {fig=a15-fusn-control width=0.85}
$G = A_7$ ve $p = 3$ için ispat; $A = \langle x \rangle$, $x = (1\ 2\ 3)$ ve $y = (4\ 5\ 6)$'dır. $g$ elemanı $x$'i $y$'ye gönderir, ama $P$'yi yerinden oynatır. Hem $P$ hem de $gPg^{-1}$, $C_G(y)$'nin içindedir ve $c$, $gPg^{-1}$'i $P$'ye geri getirir.
:::

::: example ex:fusn-a7 (3 asalında $A_7$ grubu)
$|A_7| = 2520 = 9 \cdot 280$ olduğundan, mertebesi 9 olan $P = \langle (1\ 2\ 3), (4\ 5\ 6) \rangle$ grubu $A_7$'nin bir Sylow 3-alt grubudur. $g = (1\ 4\ 7\ 3\ 6\ 2\ 5)$ 7-devri $x = (1\ 2\ 3)$'ü $y = (4\ 5\ 6)$'ya gönderir. $P$'yi normallemez, çünkü $gyg^{-1} = (7\ 1\ 2)$'dir. Şimdi $c = (1\ 3\ 7)$, $y$ ile değişmelidir ve $c(7\ 1\ 2)c^{-1} = (1\ 3\ 2)$, $P$'nin içindedir. Demek ki $n = cg = (1\ 4)(2\ 5\ 3\ 6)$, $P$'yi normaller ve $x$'i $y$'ye gönderir, bkz. @fig:fusn-control.

$N_G(P)$ grubunun mertebesi 36'dır. $P$'nin mertebesi 3 olan sekiz elemanını iki sınıfta kaynaştırır: dört 3-devir ve iki 3-devrin dört çarpımı. @thm:fusn-abelian gereğince $A_7$'nin 2520 elemanı bundan fazlasını kaynaştırmaz.
:::

::: example ex:fusn-s3s3 (3 asalında $S_3 \times S_3$ grubu)
Burada $P = A_3 \times A_3$ normaldir, değişmelidir ve mertebesi 9'dur. Bir çarpandaki bir transpozisyonla eşleme o çarpanın elemanlarını, bir transpozisyon ikilisiyle eşleme ise iki çarpanın elemanlarını da terslerine götürür. Demek ki $(x, y)$, $(x^{\pm 1}, y^{\pm 1})$ ile kaynaşıktır. 1'den farklı elemanların sınıflarının büyüklükleri 2, 2 ve 4'tür. Mertebesi 9 olan aynı $P$ grubunun $A_7$ içindeki sınıflarının büyüklükleri ise 4 ve 4'tür. Orada mertebesi 4 olan bir eleman iki çarpanın yerlerini değiştirir.
:::

$P$ üzerindeki varsayım gereklidir. $S_4$ içinde $P$ Sylow 2-alt grubu kendi normalleyenidir ve $S_4$'ün füzyonu $P$'ninkinden fazladır.

## Zayıf kapalı alt gruplar

$P$ değişmeli değilse ne yapabiliriz? İspatta $P$, $B$'yi merkezler ve bu, $P$ ile $gPg^{-1}$'i $C_G(B)$'nin Sylow alt grupları yapar. Genel olarak $B$'yi yalnızca $P$'nin merkezi merkezler. $Z(P)$'nin $P$ içindeki eşlenikleri sorun çıkarmazsa ispat $P$ yerine $Z(P)$'yi kullanabilir.

::: definition def:fusn-weakly-closed (Zayıf kapalı alt grup) {lean="none: not in Mathlib"}
$G$ içinde $W$'nin başka hiçbir eşleniği $P$'nin içinde olmayacak biçimdeki bir $W \le P$ alt grubuna $P$'nin ($G$'ye göre) bir **zayıf kapalı alt grup**u (weakly closed subgroup) denir. $W$, $P$'de zayıf kapalıdır da deriz. Formülle: $g \in G$ ve $gWg^{-1} \le P$ ise $gWg^{-1} = W$'dir.
:::

Zayıf kapalı bir alt grup $P$ içinde, hatta $N_G(P)$ içinde normaldir: $g \in N_G(P)$ alın. Karşıtı doğru değildir. $S_4$ içinde $P$'nin $\langle r^2 \rangle$ merkezi $P$'de normaldir ama zayıf kapalı değildir, çünkü $rs$, $r^2$ ile eşleniktir. Zayıf kapalı olmak $P$ hakkında değil, $G$ hakkında bir ifadedir. Bazı alt gruplar her $G$ içinde zayıf kapalıdır.

::: example ex:fusn-thompson-closed (Thompson alt grubu)
$J(P)$ [[thompson-subgroup|Thompson alt grubu]] her $G$ grubu için $P$'de zayıf kapalıdır. $gJ(P)g^{-1} \le P$ olsun. Bu grubu, $A \in \mathcal{A}(P)$ olmak üzere $gAg^{-1}$ alt grupları üretir. Bunlar $P$'nin en büyük mertebeli değişmeli alt gruplarıdır, dolayısıyla $J(P)$'nin içindedir. Demek ki $gJ(P)g^{-1} \le J(P)$'dir ve ikisinin mertebesi aynıdır.
:::

::: theorem thm:fusn-grun (Grün) {lean="none: not in Mathlib"}
$W \le Z(P)$, $G$'ye göre $P$'de zayıf kapalı olsun. O zaman $N_G(W)$, $P$'de füzyonu denetler. Özel olarak, $Z(P)$ merkezi $P$'de zayıf kapalı ise $N_G(Z(P))$ füzyonu denetler.
:::

::: proof
$P$ grubu $W$'yi merkezler, dolayısıyla $P \le N_G(W)$'dir. $A \le P$ ve $B = gAg^{-1} \le P$ olsun ve $C = C_G(B)$ alın. $W$, $P$ içinde merkezî olduğundan $B$'yi merkezler. $A$'yı da merkezler, dolayısıyla $gWg^{-1}$, $B$'yi merkezler. Demek ki $W$ ve $gWg^{-1}$, $C$'nin $p$-alt gruplarıdır.

$S$, $C$'nin $W$'yi içeren bir Sylow $p$-alt grubu olsun. @thm:syl-second gereğince $cgWg^{-1}c^{-1} \le S$ olan bir $c \in C$ vardır. $n = cg$ alın. Önceki gibi, bütün $a \in A$ için $nan^{-1} = gag^{-1}$ olur. Geriye $n \in N_G(W)$ olduğunu göstermek kalır.

$S$ $p$-grubu, bir $h \in G$ için $hPh^{-1}$'in içindedir. Demek ki $h^{-1}Wh$ ve $h^{-1}nWn^{-1}h$, $W$'nin $P$'nin içindeki eşlenikleridir. $W$ zayıf kapalı olduğundan ikisi de $W$'ye eşittir. Demek ki $nWn^{-1} = hWh^{-1} = W$'dir.
:::

Değişmeli bir $P$ ve $W = P$ için bu, @thm:fusn-abelian teoremidir. $W = 1$ için hiçbir şey söylemez.

::: example ex:fusn-quaternion (Bir kuaterniyon Sylow alt grubu)
$P$ bir genelleştirilmiş kuaterniyon grubu olsun. Mertebesi 2 olan tek bir $z$ elemanı vardır (@prop:pgrp-two-groups). Demek ki $\langle z \rangle = Z(P)$ her $G$ grubunda $P$'de zayıf kapalıdır ve $N_G(\langle z \rangle) = C_G(z)$, $P$'de füzyonu denetler.

Örneğin $G = \mathbb{F}_5^2 \rtimes \mathrm{SL}_2(3)$ olsun; burada $\mathrm{SL}_2(3)$'ün $\mathrm{SL}_2(5)$ içindeki bir kopyası düzlem üzerinde etki eder. Böyle bir kopyayı şunlar üretir:
$$
i = \begin{pmatrix} 0 & 1 \\ 4 & 0 \end{pmatrix}, \qquad j = \begin{pmatrix} 2 & 0 \\ 0 & 3 \end{pmatrix}, \qquad w = \begin{pmatrix} 1 & 3 \\ 4 & 3 \end{pmatrix} .
$$
Burada $i$ ve $j$, bir $P \cong Q_8$ Sylow alt grubu üretir ve $w$'nin mertebesi 3'tür. $z = i^2$ elemanı $-I$'dır. Yalnızca sıfır vektörünü sabit bırakır, dolayısıyla $C_G(z)$, $\mathrm{SL}_2(3)$'ün kopyasıdır ve $G$'nin 600 elemanının 24'ünü içerir. $P$'deki bütün füzyon bu elemanlardan gelir. Özel olarak $P$'nin mertebesi 4 olan üç alt grubu eşleniktir, çünkü $w$ bunları döngüsel olarak permüte eder.
:::

$Z(P)$ zayıf kapalı değilse tek bir normalleyen sık sık yetmez. $\mathrm{GL}_3(2)$ ve $P = D_4$ için, füzyonu denetleyen bir alt grup hem $U$ hem de $V$ için mertebesi 3 olan elemanlar içerir. Kısım 5.5'te onun o zaman bütün grup olduğunu göreceğiz.

::: check chk:fusn-fusion
1. $P$, $A_5$'in bir Sylow 2-alt grubu olsun. Mertebesi 12 olan hangi alt grup $P$'de füzyonu denetler?
2. @eq:fusn-two-four-groups içindeki $V$ alt grubu $S_4$'e göre $P$'de zayıf kapalı mıdır? $U$ zayıf kapalı mıdır?
3. $P \le H \le K \le G$ olsun. $H$, $G$'nin $P$'deki füzyonunu denetliyorsa $K$ da onu denetler mi?
:::
