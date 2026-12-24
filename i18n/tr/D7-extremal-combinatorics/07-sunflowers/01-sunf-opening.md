---
title: Üç taç yaprağı
source: content/D7-extremal-combinatorics/07-sunflowers/01-sunf-opening.md
source_hash: "ecd67c0d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İkililerden ayçiçekleri

Hatırlayalım: birbirinden farklı $r$ küme, bütün ikişerli kesişimleri aynı $K$ kümesi ise $r$ taç yapraklı bir [[sunflower|ayçiçeği]] oluşturur (@def:kkc-sunflower). $K$ kümesine *çekirdek* denir. *Taç yaprakları*, kümelerin $K$'nin noktaları çıkarılmış hâlleridir ve ikişer ikişer ayrıktır. Tersine, birbirinden farklı kümelerin hepsi $K$'yi içersin ve $K$ dışındaki parçaları ikişer ikişer ayrık olsun. O zaman bu kümeler, çekirdeği $K$ olan bir ayçiçeği oluşturur.

Bir ailenin her üyesinin $w$ noktası varsa bu aileye *$w$-düzgün* denir. 2-düzgün bir aile, yalıtılmış köşesi olmayan bir çizgedir ve üyeleri ayrıtlardır. Üç ayrıt iki durumda ayçiçeği oluşturur. Ya çekirdeğin bir noktası vardır ve o zaman üç ayrıt bu noktayı paylaşır. Ya da çekirdek boştur ve o zaman ayrıtlar ikişer ikişer ayrıktır. Çekirdeğin iki noktası olamaz, çünkü ayrıtlar birbirinden farklıdır.

::: example ex:sunf-pairs (En çok altı ikili)
Bir çizge üç taç yapraklı ayçiçeği içermesin. O zaman her köşenin derecesi en çok 2'dir ve hiçbir üç ayrıt ikişer ikişer ayrık değildir. Çizgenin en çok 6 ayrıtı olduğunu gösterelim.

Dereceler en çok 2 olduğundan her bağlantılı bileşen bir yol ya da bir döngüdür. $m \ge 1$ ayrıtlı bir yol, ikişer ikişer ayrık $\lceil m/2 \rceil$ ayrıt içerir; $m \ge 3$ ayrıtlı bir döngü ise böyle $\lfloor m/2 \rfloor$ ayrıt içerir. Her iki durumda da bu sayı en az $m/3$'tür. Yalnızca 3 ayrıtlı döngü için $m/3$'e eşittir.

Her bileşende böyle ayrık ayrıtlar seçelim. Bunların hepsi birlikte ikişer ikişer ayrıktır, bu yüzden sayıları en çok 2'dir. Demek ki çizgenin en çok $3 \cdot 2 = 6$ ayrıtı vardır. 6 ayrıtı varsa her bileşen bir üçgendir ve iki üçgen vardır.
:::

Demek ki @fig:sunf-opening içindeki resim, noktaların adları farkıyla, biricik en büyük ailedir. Erdős ve Rado'nun sınırı, sayısı $w! \, (r-1)^w$ değerinden fazla olan birbirinden farklı $w$-kümelerin $r$ taç yapraklı bir ayçiçeği içerdiğini söyler (@thm:kkc-erdos-rado). $w = 2$ ve $r = 3$ için bu değer $2 \cdot 4 = 8$'dir, yani genel sınır burada bile kesin değildir.

## Soru

::: definition def:sunf-extremal-number (Ayçiçeği olmadan en büyük büyüklük)
$r \ge 2$ ve $w \ge 0$ olsun. $f_r(w)$ sayısı, $r$ taç yapraklı ayçiçeği içermeyen $w$-düzgün bir ailenin en büyük üye sayısıdır.
:::

Noktalar herhangi bir kümeden gelebilir ve sayıları sınırlı değildir. Maksimum, @thm:kkc-erdos-rado sayesinde vardır; bu teorem şunu verir:
$$ f_r(w) \le w! \, (r-1)^w . $$ {#eq:sunf-erdos-rado}
$r = 1$ durumunu dışarıda bırakıyoruz, çünkü bir küme zaten bir taç yapraklı bir ayçiçeğidir. Bazı değerler kolaydır:

- $f_r(0) = 1$, çünkü noktası olmayan biricik küme $\emptyset$ kümesidir;
- $f_r(1) = r - 1$, çünkü herhangi $r$ tane tek nokta, çekirdeği boş olan bir ayçiçeği oluşturur;
- $f_2(w) = 1$, çünkü birbirinden farklı herhangi iki küme, iki taç yapraklı bir ayçiçeği oluşturur;
- $f_3(2) = 6$, @ex:sunf-pairs gereğince.

@eq:sunf-erdos-rado ile verilen üst sınır, her $C$ sabiti için $C^w$'den daha hızlı büyür. D4'ten, böyle büyümeyen bir alt sınır biliyoruz. Her birinde $r - 1$ nokta olan $w$ ayrık blok alalım. Her blokta bir noktası olan $(r-1)^w$ kümenin içinde $r$ taç yapraklı ayçiçeği yoktur. Demek ki $f_r(w) \ge (r-1)^w$. Erdős ve Rado'nun *ayçiçeği sanısı* şunu söyler: her $r$ için öyle bir $C_r$ sabiti vardır ki bütün $w \ge 1$ için $f_r(w) \le C_r^w$ olur [@erdosrado1960].

Üçlüler ve üç taç yaprağı için bloklar $2^3 = 8$ üye verir, üst sınır ise $3! \cdot 2^3 = 48$'dir.

## Bu bölümde neler var

Sonraki üç kısım $f_r(w)$ hakkındadır: ayçiçeği içermeyen büyük aileler, büyük $w$ için daha iyi bir üst sınır ve sınırların karşılaştırılması. @sec:sunf-delta-systems ve @sec:sunf-cube kısımları ayçiçeklerini bir araç olarak kullanır: herhangi iki üyesi $t$ nokta paylaşan aileler için ve $[n]$'nin her büyüklükten alt kümelerinden oluşan aileler için. @sec:sunf-entropy ve @sec:sunf-union-closed kısımları farklı bir soru hakkındadır ve kendi başlarına okunabilir. Programlar @sec:sunf-computing kısmındadır.

::: check chk:sunf-opening
1. $12$, $23$, $34$, $45$, $15$, $13$ ailesinde üç taç yapraklı bir ayçiçeği bulun. ($\{1, 2\}$ kümesi için $12$ yazıyoruz.)
2. $\{1, 2\}$, $\{1, 3\}$, $\{1, 2, 4\}$, $\{1\}$, $\{2, 3\}$ kümeleri arasında üç taç yapraklı bir ayçiçeği bulun. Çekirdeği neden ayçiçeğinin bir üyesi olabilir?
3. $\mathcal{F}$, $w \ge 1$ olmak üzere, üç taç yapraklı ayçiçeği içermeyen $w$-düzgün bir aile olsun. Bir $x$ noktasını içeren bütün üyeleri alın ve her birinden $x$'i çıkarın. Yeni kümelerin içinde neden üç taç yapraklı ayçiçeği yoktur ve bu kümelerden en çok kaç tane olabilir?
:::
