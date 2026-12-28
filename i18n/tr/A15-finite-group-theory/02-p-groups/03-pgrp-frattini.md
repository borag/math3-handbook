---
title: Frattini alt grubu
source: content/A15-finite-group-theory/02-p-groups/03-pgrp-frattini.md
source_hash: "019b0969"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi eleman kümeleri bir grubu üretir? $\mathbb{Z}/12$'de $\{2, 3\}$ kümesi üretir ve hiçbir elemanı çıkarılamaz. $\{1\}$ kümesi de üretir. Demek ki gereksiz elemanı olmayan üreteç kümelerinin büyüklükleri farklı olabilir. Bir $p$-grubunda bu olamaz. Nedeni, işe yaramayan her şeyi toplayan bir alt gruptur.

## Hiçbir üreteç kümesinin ihtiyaç duymadığı elemanlar

::: definition def:pgrp-frattini (Frattini alt grubu) {lean="none: Mathlib has it as frattini, and the tie is not made yet"}
Sonlu bir $G$ grubunun $\Phi(G)$ **Frattini alt grubu** (Frattini subgroup), $G$'nin bütün maksimal alt gruplarının kesişimidir. $G = 1$ ise maksimal alt grup yoktur ve $\Phi(G) = 1$'dir.
:::

$G$'nin bir otomorfizması maksimal alt grupları permüte eder. Demek ki $\Phi(G)$, $G$'nin bir [[characteristic-subgroup|karakteristik alt grubudur]].

::: theorem thm:pgrp-nongenerators (İşe yaramayan elemanlar) {lean="none: Mathlib has the second part as frattini_nongenerating, and the tie is not made yet"}
$G$ sonlu bir grup olsun.

1. Bir $x$ elemanı ancak ve ancak her üreteç kümesinden çıkarılabiliyorsa, yani $\langle S, x \rangle = G$ olan her $S \subseteq G$ için $\langle S \rangle = G$ oluyorsa $\Phi(G)$'dedir.
2. $H \le G$ ve $H\,\Phi(G) = G$ ise $H = G$ olur.
:::

::: proof
$H \ne G$ olan bir $H \le G$ alınsın. $G$ sonlu olduğundan $H$ bir $M$ maksimal alt grubunun içindedir. $\Phi(G) \le M$ olduğundan $H\,\Phi(G) \subseteq M \ne G$ olur. Bu, 2. maddeyi ispatlar.

$x \in \Phi(G)$ ve $\langle S, x \rangle = G$ olsun. $\langle S \rangle \ne G$ ise bir $M$ maksimal alt grubu $S$'yi içerir ve $x$'i de içerir. O zaman $\langle S, x \rangle \le M$ olur ve bu yanlıştır. Tersine, $x \notin \Phi(G)$ olsun. O zaman bir $M$ maksimal alt grubu $x$'i içermez. Demek ki $\langle M, x \rangle = G$, ama $\langle M \rangle = M \ne G$'dir. Dolayısıyla $x$, $M \cup \{x\}$ üreteç kümesinden çıkarılamaz.
:::

::: theorem thm:pgrp-frattini-nilpotent (Frattini alt grubu nilpotenttir) {lean="none: Mathlib has the first statement as frattini_nilpotent, and the tie is not made yet"}
Sonlu bir $G$ grubunun Frattini alt grubu nilpotenttir. Daha genel olarak, $N \trianglelefteq G$, $\Phi(G)$'yi içeriyorsa ve $N/\Phi(G)$ nilpotentse $N$ nilpotenttir.
:::

::: proof
Birinci ifade, ikincisinin $N = \Phi(G)$ durumudur. @thm:solv-finite-nilpotent gereğince $N$'nin her $P$ Sylow alt grubunun $N$'de normal olduğunu göstermeliyiz. $\Phi = \Phi(G)$ yazalım.

$P\Phi/\Phi$ grubu, nilpotent $N/\Phi$ grubunun bir Sylow alt grubudur. Demek ki orada normaldir ve mertebesi kendisininki olan tek Sylow alt grubudur. Dolayısıyla $N/\Phi$'de karakteristiktir ve @lem:prim-characteristic gereğince $G/\Phi$'de normaldir. Demek ki $P\Phi \trianglelefteq G$ olur. $P$ grubu $P\Phi$'nin bir Sylow alt grubudur. Frattini argümanı, @prop:syl-frattini, şunu verir:
$$
G = P\Phi\,N_G(P) = \Phi\,N_G(P) ,
$$
burada son adım $P \le N_G(P)$ olduğunu ve $\Phi$'nin normal olduğunu kullanır. @thm:pgrp-nongenerators gereğince $N_G(P) = G$ elde ederiz.
:::

Frattini argümanı adını bu ispattan alır. Frattini onu 1885'te $\Phi(G)$'nin nilpotent olduğunu göstermek için kullandı [@frattini1885].

## Bir p-grubunun gölgesi

Bir $p$-grubu için Frattini alt grubunu hesaplamak kolaydır. $P^p$, $P$'nin elemanlarının bütün $p$. kuvvetlerinin ürettiği alt grubu göstersin. Bölüm 1'den, üssü $p$ olan bir [[elementary-abelian-group|elemanter değişmeli grubun]], $\mathbb{F}_p$ üzerindeki bir vektör uzayıyla aynı şey olduğunu hatırlayın.

::: theorem thm:pgrp-burnside-basis (Burnside'ın taban teoremi) {lean="none: not in Mathlib"}
$P$ bir $p$-grubu olsun ve $p^d$, $P/\Phi(P)$'nin mertebesi olsun.

1. $\Phi(P) = P'P^p$'dir. Demek ki $P/\Phi(P)$, $\mathbb{F}_p$ üzerinde boyutu $d$ olan bir vektör uzayıdır ve $P$'nin en büyük elemanter değişmeli bölüm grubudur.
2. $x_1, \dots, x_k$ elemanları ancak ve ancak sınıfları $P/\Phi(P)$ vektör uzayını geriyorsa $P$'yi üretir.
3. $P$'nin gereksiz elemanı olmayan her üreteç kümesinin tam olarak $d$ elemanı vardır.
:::

Bu, **Burnside taban teoremi**dir (Burnside basis theorem).

::: proof
1. @lem:pgrp-basic gereğince bir $M$ maksimal alt grubu normaldir ve indeksi $p$'dir. $P/M$ bölüm grubu değişmelidir ve mertebesi $p$'dir, bu yüzden $M$, $P'$ ve $P^p$'yi içerir. Bu, bütün $M$'ler için geçerlidir, dolayısıyla $P'P^p \le \Phi(P)$ olur. Tersine, $V = P/P'P^p$ değişmelidir ve bütün $v$ elemanları için $v^p = 1$'dir. Demek ki $\mathbb{F}_p$ üzerinde bir vektör uzayıdır. Bir vektör uzayında koboyutu 1 olan bütün alt uzayların kesişimi 0'dır. Bu alt uzayların ters görüntüleri $P$'nin maksimal alt gruplarıdır ve kesişimleri $P'P^p$'dir. Demek ki $\Phi(P) \le P'P^p$ olur. $P/N$ elemanter değişmeliyse $N$, $P'$ ve $P^p$'yi içerir, dolayısıyla $P/N$, $V$'nin bir bölüm grubudur.

2. $x_i$'ler $P$'yi üretiyorsa sınıfları bölüm grubunu gerer. Tersine, sınıflar geriyorsa $\langle x_1, \dots, x_k \rangle\,\Phi(P) = P$ olur. Demek ki @thm:pgrp-nongenerators gereğince $x_i$'ler $P$'yi üretir.

3. Madde 2 gereğince, gereksiz elemanı olmayan bir üreteç kümesi, $P/\Phi(P)$'nin gereksiz vektörü olmayan bir geren kümesini verir. Farklı iki elemanının sınıfları farklıdır, çünkü öyle olmasaydı biri gereksiz olurdu. Demek ki sınıflar bir taban oluşturur ve $d$ tanedir.
:::

$d$ sayısı için $d(P)$ yazarız. Bu, $P$'nin en küçük üreteç sayısıdır. $p = 2$ için kareler yeter, çünkü her komütatör üç karenin çarpımıdır:
$$
[x, y] = x^2\,(x^{-1}y)^2\,y^{-2} .
$$
Demek ki bir 2-grubu için $\Phi(P)$, karelerin ürettiği alt gruptur.

::: example ex:pgrp-frattini-small (Üç Frattini alt grubu)
$D_4$'ün elemanlarının kareleri 1 ve 180 derecelik $\rho^2$ dönmesidir. Demek ki $\Phi(D_4) = \langle \rho^2 \rangle$'dir. @fig:pgrp-frattini onu üç maksimal alt grubun kesişimi olarak gösterir. $Q_8$'deki kareler $1$ ve $-1$'dir, dolayısıyla $\Phi(Q_8) = \{1, -1\}$'dir. İki durumda da $P/\Phi(P)$'nin mertebesi 4'tür ve iki üreteç yeter.

$U = U_3(\mathbb{F}_p)$, büyüklüğü 3 olan birim üst üçgensel matrislerin grubu olsun ve $(a, b, c)$, köşegenin üstünde $a, b$, köşede $c$ olan matris olsun. O zaman
$$
(a, b, c)(a', b', c') = (a + a',\ b + b',\ c + c' + ab') .
$$
$(a, b, c) \mapsto (a, b)$ dönüşümü $\mathbb{F}_p^2$ üzerine bir homomorfizmadır ve çekirdeği $Z$, bütün $(0, 0, c)$'lerin kümesidir. $(1, 0, 0)$ ile $(0, 1, 0)$'ın komütatörü $(0, 0, 1)$'dir. Demek ki $Z \le U' \le \Phi(U) \le Z$ olur ve $\Phi(U) = Z$'nin mertebesi $p$'dir.
:::

::: figure fig:pgrp-frattini {fig=a15-pgrp-frattini width=0.9}
Bir karenin simetri grubu olan $D_4$'ün alt grupları; $\rho$ 90 derecelik dönme, $\sigma$ bir yansımadır. Bir çizgi bir alt gruptan daha büyük bir alt gruba yukarı doğru gider. Üç maksimal alt grubun çerçeveleri kalındır. Kesişimleri, içi dolu olan $\Phi(D_4) = \langle \rho^2 \rangle$ alt grubudur. Mertebesi 2 olan öbür dört alt grup, üçünün birden içinde değildir.
:::

Madde 1 gereğince $P$'nin maksimal alt grupları, $P/\Phi(P)$'nin koboyutu 1 olan alt uzaylarına karşılık gelir. $\mathbb{F}_p$ üzerinde boyutu $d$ olan bir vektör uzayında bunlardan $(p^d - 1)/(p - 1)$ tane vardır, çünkü her biri sıfırdan farklı, bir çarpan farkıyla tek olan bir doğrusal formun çekirdeğidir. Demek ki devirli olmayan bir $p$-grubunun en az $p + 1$ maksimal alt grubu vardır. $p = 2$ ve $d = 3$ için yedi tane vardır. @fig:pgrp-basis bunların nasıl yerleştiğini gösterir.

::: figure fig:pgrp-basis {fig=a15-pgrp-basis width=0.75}
Üç üreteci $x$, $y$, $z$ olan bir $P$ 2-grubu. Yedi nokta $P/\Phi(P)$'nin sıfırdan farklı vektörleridir ve her biri, $P$'nin kendi sınıfındaki bir elemanıyla adlandırılmıştır. Yedi doğru yedi maksimal alt gruptur: bir maksimal alt grup $\Phi(P)$'den ve doğrusu üzerindeki sınıflardan oluşur. $x$, $y$ ve $xy$'nin bulunduğu doğru kalındır. Üç nokta ancak ve ancak aynı doğru üzerinde değilse $P$'yi üretir.
:::

## Otomorfizmalar

$P$'nin bir otomorfizması $\Phi(P)$'yi kendisine götürür, bu yüzden $P/\Phi(P)$ vektör uzayı üzerinde etki eder. Bu, bir $\operatorname{Aut}(P) \to \mathrm{GL}_d(p)$ homomorfizması verir. Bunun bir çekirdeği olabilir: $P' \le \Phi(P)$ olduğundan bir iç otomorfizma özdeşlik olarak etki eder. Ama çekirdekte yalnızca mertebesi $p$'nin kuvveti olan otomorfizmalar vardır.

::: theorem thm:pgrp-coprime-automorphism (Mertebesi p ile aralarında asal olan otomorfizmalar) {lean="none: not in Mathlib"}
$\alpha$, bir $P$ $p$-grubunun, mertebesi $p$ ile aralarında asal olan bir otomorfizması olsun. $\alpha$, $P/\Phi(P)$ üzerinde özdeşlik olarak etki ediyorsa $\alpha$ özdeşliktir.
:::

::: proof
Plan, $\alpha$'yı $P$'nin üreteç dizileri üzerinde etki ettirmek ve saymaktır. $m$, $\alpha$'nın mertebesi olsun. $d = d(P)$ olmak üzere $P$'nin $x_1, \dots, x_d$ üreteçlerini seçin ve $X$ şu küme olsun:
$$
X = x_1\Phi(P) \times x_2\Phi(P) \times \dots \times x_d\Phi(P) .
$$
Varsayım gereğince $\alpha$ her $x_i\Phi(P)$ yan kümesini kendisine gönderir. Demek ki $\langle \alpha \rangle$ grubu $X$ üzerinde her koordinatta etki eder. @thm:pgrp-burnside-basis gereğince $X$'teki her dizi $P$'yi üretir. Demek ki $\alpha$'nın bir diziyi sabit bırakan bir kuvveti özdeşliktir. Dolayısıyla $\langle \alpha \rangle$'nın $X$ üzerindeki her yörüngesinin tam olarak $m$ elemanı vardır ve $m$, $|X| = |\Phi(P)|^d$'yi böler. Bu, $p$'nin bir kuvvetidir ve $m$, $p$ ile aralarında asaldır. Demek ki $m = 1$'dir.
:::

Teorem, öbür mertebelerden otomorfizmaları sınırlar. $\alpha$'nın mertebesi, $q$ asal olmak üzere $q \ne p$ ise $q$, $|\mathrm{GL}_d(p)|$'yi böler. Örneğin iki üreteçli bir 2-grubu için $|\mathrm{GL}_2(2)| = 6$'dır. Demek ki mertebesi tek sayı olan her otomorfizmanın mertebesi 1 ya da 3'tür. $Q_8$ için 3 mertebesi ortaya çıkar: $i \mapsto j \mapsto k \mapsto i$. $D_4$ için ortaya çıkmaz, çünkü üç maksimal alt gruptan yalnızca biri devirlidir ve mertebesi 3 olan bir otomorfizma üçünü bir devir içinde permüte ederdi.

Bölüm 3, aralarında asal mertebeli etkileri genel olarak inceler.

::: check chk:pgrp-frattini
1. $P = \mathbb{Z}/4 \times \mathbb{Z}/2$ için $\Phi(P)$'yi ve $d(P)$'yi bulun. Kaç maksimal alt grup vardır?
2. $P$, $P/P'$ devirli olan bir $p$-grubu olsun. $P$'nin devirli olduğunu gösterin.
3. $\Phi(S_3)$ nedir? $S_3$'ün gereksiz elemanı olmayan bütün üreteç kümelerinin büyüklüğü aynı mıdır?
:::
