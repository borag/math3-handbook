---
title: Soru
source: content/A3-groups/05-sylow/01-syl-question.md
source_hash: "c5e592af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lagrange teoremi, bir alt grubun mertebesinin grubun mertebesini böldüğünü söyler. Bunun karşıtı yanlıştır. $A_4$ grubunun mertebesi 12'dir ve 6, 12'yi böler, ama $A_4$'ün mertebesi 6 olan bir alt grubu yoktur (@prop:cos-a4-no-six). Cauchy teoremi kısmi bir karşıt verir: $|G|$'yi bölen her $p$ asalı için mertebesi $p$ olan bir alt grup vardır (@thm:act-cauchy). Bu bölüm, karşıtın bir asalın her kuvveti için, özellikle de en büyüğü için geçerli olduğunu gösterir.

## Sylow alt grupları

$G$ sonlu bir grup ve $p$ bir asal olsun. Şöyle yazın:
$$ |G| = p^k m \qquad \text{burada } p \nmid m . $$ {#eq:syl-order}
Yani $p^k$, $|G|$'yi bölen en büyük $p$ kuvvetidir. Mertebesi $p$'nin bir kuvveti olan bir alt gruba $p$-alt grubu denir. Lagrange teoremine göre mertebesi en çok $p^k$'dir.

::: definition def:syl-sylow-subgroup (Sylow alt grubu)
$|G| = p^k m$ ve $p \nmid m$ olsun. $G$'nin mertebesi $p^k$ olan bir alt grubuna **Sylow p-alt grubu** (Sylow p-subgroup) denir. $G$'nin Sylow $p$-alt gruplarının kümesini $\operatorname{Syl}_p(G)$ ile yazarız.
:::

::: lean def:syl-sylow-subgroup
:::

::: definition def:syl-number (Sylow alt gruplarının sayısı)
$G$'nin **Sylow p-alt gruplarının sayısı** (number of Sylow p-subgroups) $n_p = |\operatorname{Syl}_p(G)|$ ile gösterilir. Grup bağlamdan anlaşılmadığında $n_p(G)$ yazarız.
:::

::: lean def:syl-number
:::

$p$, $|G|$'yi bölmüyorsa $k = 0$ olur, tek Sylow $p$-alt grubu $\{e\}$'dir ve $n_p = 1$ olur. İlginç olan asallar $|G|$'yi bölen asallardır. Her biri bir Sylow alt grubu verir. Böylece $|G|$ asal kuvvetlerine ayrılır ve her parça için bir alt grup vardır (@fig:syl-order-bars).

::: figure fig:syl-order-bars {fig=a3-syl-order-bars width=0.9}
$A_5$'in mertebesi $60 = 4 \cdot 3 \cdot 5$ ve $S_4$'ün mertebesi $24 = 8 \cdot 3$, asal kuvvetlerine ayrılmış hâlde. Her parçanın altında o mertebeden bir Sylow alt grubu vardır. $A_5$'te bunlar $V_4$ ile bir 3-devir ve bir 5-devir tarafından üretilen alt gruplardır. $S_4$'te bunlar $D_4$ ile bir 3-devir tarafından üretilen alt gruptur.
:::

## Örnekler

::: example ex:syl-examples (Küçük grupların Sylow alt grupları)
1. $S_3$'ün mertebesi $6 = 2 \cdot 3$'tür. Sylow 2-alt grupları $\{e, (1\ 2)\}$, $\{e, (1\ 3)\}$ ve $\{e, (2\ 3)\}$'tür, yani $n_2 = 3$. Tek Sylow 3-alt grubu $A_3 = \{e, r, r^2\}$'dir, yani $n_3 = 1$.
2. $A_4$'ün mertebesi $12 = 4 \cdot 3$'tür. Mertebesi 2 olan elemanları iki transpozisyonun üç çarpımıdır ve bunlar $e$ ile birlikte $V_4$'ü oluşturur. Mertebesi 4 olan bir alt grup yalnızca mertebesi 1, 2 ya da 4 olan elemanlar içerir. Bu yüzden $V_4$ tek Sylow 2-alt grubudur ve $n_2 = 1$. Sekiz 3-devir, mertebesi 3 olan dört alt grup verir, yani $n_3 = 4$. Bunlar @fig:syl-opening içindeki alt gruplardır.
3. $S_4$'ün mertebesi $24 = 8 \cdot 3$'tür. Sylow 3-alt grupları $A_4$'ün mertebesi 3 olan dört alt grubudur, yani $n_3 = 4$. Bir Sylow 2-alt grubunun mertebesi 8'dir. Köşeleri $1, 2, 3, 4$ olan bir karenin simetrileri böyle bir alt grup, yani $D_4$'ün bir kopyasını oluşturur. @sec:syl-conjugacy, $n_2 = 3$ olduğunu gösterir.
4. $n$ tek sayı olsun. $D_n$ dihedral grubunun mertebesi $2n$'dir ve Sylow 2-alt gruplarının mertebesi 2'dir. $n$ yansımanın her biri bir tane verir, yani $n_2 = n$. $n$'yi bölen, tek sayı olan bir $p$ asalı için bir Sylow $p$-alt grubu dönmelerden oluşur, çünkü bir yansımanın mertebesi 2'dir. Dönmeler, mertebesi $n$ olan $\langle r \rangle$ devirli grubunu oluşturur. Bu grubun $n$'yi bölen her mertebeden tek bir alt grubu vardır (@thm:cos-cyclic-subgroups). Yani $n_p = 1$.
5. $U(21)$ tersinir elemanlar grubunun mertebesi $\varphi(21) = 12$'dir. Sylow 2-alt grubu $\{1, 8, 13, 20\}$'dir ve 1'den başka her elemanının karesi 21 modülünde 1'dir. Sylow 3-alt grubu $\{1, 4, 16\}$'dır ve 4 tarafından üretilir, çünkü $4^3 = 64 \equiv 1 \pmod{21}$. Değişmeli bir grupta her alt grup normaldir ve @cor:syl-normal-iff-unique bunun her $p$ için $n_p = 1$ yaptığını gösterir.
:::

Her örnekte $n_p$, $m$'yi böler ve $p$'ye bölündüğünde kalan 1'dir. $S_3$ için: $n_2 = 3$, 3'ü böler ve $n_3 = 1$, 2'yi böler. $A_4$ için: $n_3 = 4$, 4'ü böler ve $4 \equiv 1 \pmod 3$. $n$ tek sayı iken $D_n$ için: $n_2 = n$, $n$'yi böler ve tek sayıdır.

## Üç teorem

Sonraki iki kısım şunları ispatlar. $G$, $|G| = p^k m$ ve $p \nmid m$ olan sonlu bir grup olsun.

1. Varlık: $G$'nin bir Sylow $p$-alt grubu vardır (@thm:syl-first).
2. Eşleniklik: herhangi iki Sylow $p$-alt grubu eşleniktir ve her $p$-alt grubu bir Sylow $p$-alt grubunun içinde yer alır (@thm:syl-second).
3. Sayı: $n_p$, $m$'yi böler ve $n_p \equiv 1 \pmod p$ olur (@thm:syl-third).

Üçüncü teorem güçlü bir kısıtlamadır. Mertebesi 12 olan bir grup için yalnızca $n_2 \in \{1, 3\}$ ve $n_3 \in \{1, 4\}$ değerlerine izin verir. Mertebesi 15 olan bir grup için yalnızca $n_3 = 1$ ve $n_5 = 1$ değerlerine izin verir ve @sec:syl-not-simple bunu, böyle bir grubun devirli olduğunu göstermek için kullanır.

::: check chk:syl-question
1. Mertebesi 40 olan bir grubun Sylow 2-alt grubunun mertebesi nedir? Sylow 5-alt grubunun mertebesi nedir?
2. $\mathbb{Z}/12$ ve $\mathbb{Z}/9$ gruplarının Sylow 3-alt gruplarını bulun.
3. $D_5$ için $n_2$ ve $n_5$ değerlerini bulun.
4. Üçüncü teorem, mertebesi 12 olan bir grup için $n_3$'ün hangi değerlerine izin verir? Mertebesi 15 olan bir grup için?
:::
