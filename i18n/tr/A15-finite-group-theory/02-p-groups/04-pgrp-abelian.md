---
title: Büyük değişmeli alt gruplar
source: content/A15-finite-group-theory/02-p-groups/04-pgrp-abelian.md
source_hash: "d94c2ef7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Karmaşık bir grubu anlamak için, içinde olabildiğince büyük olan yalın bir grup arayın. Bir $p$-grubunda yalın nesneler değişmeli alt gruplardır. Bu kısım, bir $p$-grubunun her zaman, onu denetleyen değişmeli bir normal alt grubu olduğunu gösterir. Sonra, en büyük değişmeli alt gruplardan yapılan karakteristik bir alt grup tanımlar; Bölüm 5 onu füzyonu incelemek için kullanır.

## Kendi merkezleyeni olan bir alt grup

$A$ bir grubun değişmeli bir alt grubuysa $A \le C(A)$'dır. Genel olarak merkezleyen daha büyüktür. $\mathrm{SL}_2(5)$'te değişmeli normal alt gruplar yalnızca 1 ve mertebesi 2 olan merkezdir ve ikisinin de merkezleyeni bütün gruptur. Demek ki değişmeli normal alt gruplar bu grubun hiçbir şeyini görmez. $p$-grupları için bu olmaz.

::: theorem thm:pgrp-self-centralizing (Maksimal değişmeli normal alt gruplar) {lean="none: not in Mathlib"}
$P$ bir $p$-grubu olsun ve $A$, $P$'nin değişmeli normal alt grupları arasında maksimal olsun. O zaman $C_P(A) = A$ olur.
:::

::: proof
$C = C_P(A)$ olsun. $A$ normal olduğundan bu, $P$'nin normal bir alt grubudur ve $A \le C$'dir. $C \ne A$ olduğunu varsayalım. O zaman $C/A$, $P/A$'nın birden çok elemanı olan normal bir alt grubudur. @lem:pgrp-basic gereğince, $P/A$'da normal olan ve mertebesi $p$ olan bir $B/A$ alt grubunu içerir. $b \in B$, $A$'nın dışında bir eleman olsun. O zaman $B = A\langle b \rangle$ olur. $b \in C$ olduğundan $b$ elemanı $A$'nın bütün elemanlarıyla değişmelidir. Demek ki $B$ değişmelidir. Ama $B$, $P$'de normaldir ve $A$'dan büyüktür; bu, $A$'nın seçimiyle çelişir.
:::

Demek ki $P/A$, $A$ üzerinde eşlemeyle çekirdeksiz olarak etki eder ve $P/A$, $A$'nın otomorfizmalarından oluşan bir gruba izomorftur. Mertebesi $p^a$ olan değişmeli bir grubun otomorfizmalarından oluşan bir $p$-grubu büyük olamaz. Bu bir sınır verir.

::: corollary cor:pgrp-abelian-bound (Maksimal bir değişmeli normal alt grubun mertebesi) {lean="none: not in Mathlib"}
$P$, mertebesi $p^n$ olan bir grup olsun ve $A$, onun değişmeli normal alt grupları arasında maksimal olsun; $|A| = p^a$ olsun. O zaman
$$
n \le \frac{a(a + 1)}{2} .
$$
:::

::: proof
@lem:pgrp-basic gereğince $P$'nin, $|A_i| = p^i$ olan $1 = A_0 < A_1 < \dots < A_a = A$ normal alt grupları vardır ve $P$'nin bir $g$ elemanıyla $c_g$ eşlemesi her $A_i/A_{i-1}$ üzerinde özdeşlik olarak etki eder. $A_{i-1}$'in dışında $b_i \in A_i$ seçin. O zaman $b_1, \dots, b_a$, $A$'yı üretir, bu yüzden $c_g$'nin $A$'ya kısıtlanışını $b_i$'lerin görüntüleri belirler. $b_i$'nin görüntüsü, $p^{i-1}$ elemanı olan $b_iA_{i-1}$ yan kümesindedir. Demek ki en çok
$$
p^{0 + 1 + \dots + (a - 1)} = p^{a(a-1)/2}
$$
farklı kısıtlanış vardır. @thm:pgrp-self-centralizing gereğince $P$'nin iki elemanının kısıtlanışı ancak ve ancak $A$'nın aynı yan kümesindelerse aynıdır. Demek ki $p^{n - a} \le p^{a(a-1)/2}$ ve $n \le a + a(a-1)/2$ olur.
:::

Örneğin mertebesi $p^4$ olan bir grubun mertebesi $p^3$ olan değişmeli bir normal alt grubu vardır, çünkü $a = 2$ yalnızca $n \le 3$ verir. Mertebesi $p^{11}$ olan bir grubun mertebesi $p^5$ olan böyle bir alt grubu vardır, çünkü $a = 4$, $n \le 10$ verir. Sınır doğru türdendir. Ol'shanskii'nin bir teoremine göre, öyle bir $c$ sayısı vardır ki her $n$ için, mertebesi $p^n$ olan ve mertebesi $p^{c\sqrt n}$'den büyük hiçbir değişmeli alt grubu olmayan en az bir grup vardır. Bunu ispatsız ifade ediyoruz [@olshanskii1978].

::: example ex:pgrp-extension-of-abelian (A üzerinden görülen bir grup)
$U = U_3(\mathbb{F}_p)$'de $(a, 0, c)$ matrisleri, mertebesi $p^2$ olan değişmeli bir $A$ normal alt grubu oluşturur. $a = 2$ ile $n = 3 = a(a + 1)/2$'dir, dolayısıyla sınır bir eşitliktir. Mertebesi $p$ olan $U/A$ bölüm grubu, $A = \mathbb{F}_p^2$ üzerinde $\begin{pmatrix} 1 & 0 \\ -b & 1 \end{pmatrix}$ matrisleriyle etki eder. Bunlar, $\{(0, 0, c)\}$ doğrusu üzerinde ve bölüm grubu üzerinde özdeşlik olarak etki eden bütün matrislerdir.
:::

## Thompson alt grubu

Son teoremdeki maksimal değişmeli normal alt grup tek değildir. $D_4$'te mertebesi 4 olan üç alt grubun hepsi uygundur. Bir seçim simetriyi bozar. Bir $G$ grubunun $P$'yi içeren farklı alt gruplarını karşılaştırırken, $P$'nin her otomorfizmasının koruduğu bir alt grup isteriz. Çare, bütün adayları birden almaktır.

::: definition def:pgrp-thompson-subgroup (Thompson alt grubu) {lean="none: not in Mathlib"}
$P$ bir $p$-grubu olsun ve $\mathcal{A}(P)$, $P$'nin mertebesi olanaklı en büyük olan değişmeli alt gruplarının kümesi olsun. $J(P)$ **Thompson alt grubu** (Thompson subgroup), $\mathcal{A}(P)$'nin bütün üyelerinin ürettiği alt gruptur.
:::

$\mathcal{A}(P)$'nin üyeleri normal olmayabilir. Kitaplar burada farklıdır: bazıları elemanter değişmeli alt grupları ya da üreteç sayısı en büyük olan değişmeli alt grupları alır. Her sürümün bir kullanımı vardır ve her kitapta tanıma bakmak gerekir. Thompson böyle bir alt grubu 1964'te, normal tümleyenler üzerine, Bölüm 5'te gelecek olan bir teoremi ispatlamak için tanıttı [@thompson1964].

::: proposition prop:pgrp-thompson (Thompson alt grubunun özellikleri) {lean="none: not in Mathlib"}
$P$ bir $p$-grubu olsun.

1. $J(P)$, $P$'de karakteristiktir.
2. $J(P) \le Q \le P$ ise $J(Q) = J(P)$ olur. Demek ki $J(P)$, $Q$'da karakteristiktir.
3. Her $A \in \mathcal{A}(P)$ için $C_P(A) = A$'dır. Demek ki $C_P(J(P)) \le J(P)$ ve $Z(P) \le J(P)$ olur.
:::

::: proof
1. $P$'nin bir otomorfizması $\mathcal{A}(P)$ kümesini permüte eder.

2. $\mathcal{A}(P)$'nin bütün üyeleri $Q$'nun içindedir. Demek ki değişmeli bir alt grubun en büyük mertebesi $Q$ ve $P$ için aynıdır ve $\mathcal{A}(Q) = \mathcal{A}(P)$ olur.

3. $x \in C_P(A)$ ise $A\langle x \rangle$ değişmelidir. $A$'nın seçimine göre $A$'dan büyük değildir, dolayısıyla $x \in A$ olur. $J(P)$'yi merkezleyen bir eleman her $A \in \mathcal{A}(P)$'yi merkezler, dolayısıyla $A$'dadır. Özellikle $Z(P)$, $J(P)$'nin içindedir.
:::

Tanımın nedeni 2. maddedir. $P$'nin merkezi 1. maddeyi sağlar, ama 2. maddeyi sağlamaz. $Q$, $Z(P) \le Q$ olan başka bir alt grupsa $Z(Q)$, $Z(P)$'den büyük olabilir. Thompson alt grubu ise onu içeren daha küçük bir gruba geçtiğimizde değişmez.

::: example ex:pgrp-thompson (Bazı Thompson alt grupları)
$D_4$'te mertebesi 4 olan üç alt grubun hepsi değişmelidir, dolayısıyla $J(D_4) = D_4$'tür. Mertebesi 16 olan $D_8$ dihedral grubunda dönmeler, mertebesi 8 olan değişmeli bir alt grup oluşturur ve öbür iki maksimal alt grup $D_4$'e izomorftur. Demek ki $J(D_8)$ dönmelerin grubudur.

$S_4 \times S_4$'ün bir Sylow 2-alt grubu $P = D_4 \times D_4$'tür. $A \le P$ değişmeli olsun. İki çarpana $A_1$ ve $A_2$ izdüşümleri değişmelidir, bu yüzden en çok 4 elemanları vardır ve $A \le A_1 \times A_2$ olur. Demek ki en büyük mertebe 16'dır ve $\mathcal{A}(P)$, $|A_1| = |A_2| = 4$ olan dokuz $A_1 \times A_2$ çarpımından oluşur. Bunlar $J(P) = P$'yi üretir.

Şimdi iki çarpanın yer değiştirmesini ekleyin. Mertebesi 128 olan $W = D_4 \wr S_2$ grubu, @sec:pgrp-symmetric kısmında gösterdiğimiz gibi, $S_8$'in bir Sylow 2-alt grubudur. Programımız, değişmeli alt gruplarının en çok 16 elemanı olduğunu ve tam olarak dokuzunun 16 elemanı olduğunu bulur. Demek ki $J(W) = D_4 \times D_4$'tür ve bu, indeksi 2 olan bir alt gruptur. Seçim içermeyen bir tanım taban grubunu bulmuştur.
:::

## Otomorfizmaları gören karakteristik bir alt grup

@thm:pgrp-self-centralizing normal bir alt grup kullanır ve aynı özelliği olan, değişmeli karakteristik bir alt grup olmayabilir. $Q_8$'de değişmeli karakteristik alt gruplar yalnızca 1 ve merkezdir. Bundan sonraki en iyi şey, sınıfı en çok 2 olan karakteristik bir alt gruptur.

Thompson'ın bir teoremi, her $P$ $p$-grubunun şu özellikleri olan karakteristik bir $C$ alt grubu olduğunu söyler: $C_P(C) = Z(C)$'dir, $C/Z(C)$ bölüm grubu elemanter değişmelidir ve $[P, C] \le Z(C)$'dir. Ayrıca $P$'nin, mertebesi $p$ ile aralarında asal olan ve $C$'nin her elemanını sabit bırakan her otomorfizması özdeşliktir. $C$'ye bir *kritik alt grup* denir. Bu teoremi ispatsız ifade ediyoruz ve kullanmıyoruz [@aschbacher2000, Bölüm 8]. Sınıfı 2 olan gruplarla, bunların arasında @sec:pgrp-extraspecial kısmındaki ekstra özel gruplarla, sonlu gruplar teorisinde neden tekrar tekrar karşılaşıldığını açıklar.

::: check chk:pgrp-abelian
1. $Q_8$'in değişmeli normal alt gruplarından, bunların arasında maksimal olanların hepsini bulun. @cor:pgrp-abelian-bound sınırını kontrol edin.
2. Mertebesi $p^7$ olan bir grubun, mertebesi en az kaç olan değişmeli bir normal alt grubu vardır?
3. İki $P$ ve $Q$ $p$-grubu için $J(P \times Q) = J(P) \times J(Q)$ olduğunu gösterin.
:::
