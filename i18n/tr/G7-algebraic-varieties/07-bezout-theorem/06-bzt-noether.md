---
title: "Noether teoremi"
source: content/G7-algebraic-varieties/07-bezout-theorem/06-bzt-noether.md
source_hash: "8ec54cd0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir eğri ne zaman ideale aittir

$F$ ve $G$, ortak bileşeni olmayan iki eğri olsun. Her $AF + BG$ formu onların ortak noktalarında sıfırdır. Hangi $H$ formları bu biçimde yazılabilir? $H$'nin ortak noktalarda sıfır olması yetmez: $F = y$ ve $G = x^2 - yz$ için $x$ formu bunu sağlar, ama $x \notin (F, G)$'dir. Koşul katlılıkları görmelidir. Sonraki sonuç **Noether'in temel teoremi**dir (Noether's fundamental theorem).

::: theorem thm:bzt-noether (Max Noether) {lean="none: Mathlib has no local conditions of Max Noether with the local rings at the common points of two curves, so this theorem has no statement there"}
$F, G \in k[x, y, z]$, dereceleri $d, e \ge 1$ olan ve ortak çarpanı olmayan formlar ve $H$, derecesi $h$ olan, sıfırdan farklı bir form olsun. Katlı çarpanlara izin verilir ve karakteristik keyfîdir. Aşağıdakiler denktir.

1. $H = AF + BG$'dir; burada $A$ ve $B$'nin her biri $0$ ya da bir formdur, dereceleri sırasıyla $h - d$ ve $h - e$'dir.
2. $F$ ve $G$'nin her ortak $p$ noktasında, $L(p) \ne 0$ olan bir $L$ doğrusal formu için $H/L^h \in (F, G)_p$'dir.
:::

2'de bu şu demektir: $H$'nin, $p$'yi içeren bir afin parçada homojenlikten çıkarılmış hâli, $\mathcal{O}_p$ yerel halkasının $(f, g)$ idealinin içindedir. $h < d$ ise $A = 0$'dır ve $h < e$ ise $B = 0$'dır.

::: proof
1 geçerliyse $L^h$'ye bölün. Bu, 2'yi verir.

2 geçerli olsun. @thm:bzt-bezout teoreminin ispatındaki gibi, hiçbir ortak nokta $z = 0$ üzerinde olmayacak biçimde koordinatlar seçin. O zaman @eq:bzt-product geçerlidir. 2 gereğince $H(x, y, 1)$'in sınıfı sağdaki her çarpanda $0$'dır. Demek ki $a, b \in k[x, y]$ ile $H(x, y, 1) = af + bg$'dir ve $z$'nin bir kuvvetiyle çarpma $z^rH \in (F, G)$ verir. @lem:bzt-graded lemmasının 2. maddesi gereğince $H \in (F, G)$'dir, dolayısıyla $A', B' \in S$ ile $H = A'F + B'G$'dir. $A$ ve $B$, $A'$ ve $B'$'nün derecesi sırasıyla $h - d$ ve $h - e$ olan parçaları olsun. $H$, derecesi $h$ olan bir form olduğundan $H = AF + BG$'dir.
:::

Her ortak nokta $F$ üzerinde pürüzsüzse koşul, sayılar arasında bir eşitsizliktir. $G$ eğrisi orada tekil olabilir.

::: corollary cor:bzt-noether-smooth (Pürüzsüz noktalarda Noether teoremi) {lean="none: Mathlib has no Max Noether theorem and no local rings of plane curves at smooth points, so this corollary has no statement there"}
$F, G$, dereceleri $d, e \ge 1$ olan ve ortak çarpanı olmayan formlar olsun ve $F$ ve $G$'nin her ortak noktası $F$'nin pürüzsüz bir noktası olsun. $H$, derecesi $h$ olan, sıfırdan farklı ve şunu sağlayan bir form olsun:
$$ i_p(F, H) \ge i_p(F, G) \quad \text{şu ortak noktaların her birinde: } p \text{, eğriler: } F \text{ ve } G . $$
O zaman $H = AF + BG$'dir; burada $A$ ve $B$'nin her biri $0$ ya da bir formdur, dereceleri sırasıyla $h - d$ ve $h - e$'dir.
:::

Burada $i_p(F, H) = \infty$'a izin verilir: bu, $F$'nin $p$'den geçen bileşeni $H$'yi böldüğünde olur.

::: proof
$p$ ortak bir nokta olsun. @prop:bzt-order önermesinin ispatındaki gibi, $(F)_p$, $F/L^d$'nin ürettiği ideal olmak üzere, $V = \mathcal{O}_p/(F)_p$ halkası bir ayrık değerleme halkasıdır. $V$'de $G/L^e$'nin mertebesi $i_p(F, G)$'dir ve $H/L^h$'nin mertebesi $i_p(F, H)$ ya da sonsuzdur. Demek ki $V$'de $H/L^h$'nin sınıfı, $G/L^e$'nin sınıfının bir katıdır. Bu nedenle $H/L^h \in (F, G)_p$'dir ve @thm:bzt-noether uygulanır.
:::

$F$ pürüzsüz bir eğriyse ortak noktalar hakkındaki koşul her $G$ için geçerlidir.

## Dokuzuncu nokta

@ex:pcrv-grid örneğinde, bir ızgaranın dokuz noktasından geçen kübikler, tek bir kübik beklediğimiz hâlde, bir eğri demeti oluşturur. Aşağıdaki ifade **kübikler için Cayley-Bacharach teoremi**dir (Cayley-Bacharach theorem for cubics).

::: theorem thm:bzt-cayley-bacharach (Cayley ve Bacharach) {lean="none: Mathlib has no Bezout's theorem and no Max Noether theorem, which the theorem of Cayley and Bacharach needs"}
$F$ ve $G$, tam dokuz farklı $p_1, \dots, p_9$ noktasında kesişen kübikler olsun. O zaman $p_1, \dots, p_8$'den geçen her $H$ kübiği, $a, b \in k$ ile $H = aF + bG$'dir. Özel olarak $p_9$'dan geçer.
:::

Kübikler tekil ya da indirgenebilir olabilir ve karakteristik keyfîdir. Ortak bileşeni olan iki kübiğin sonsuz sayıda ortak noktası vardır, dolayısıyla $F$ ve $G$'nin ortak bileşeni yoktur.

::: proof
@thm:bzt-bezout gereğince dokuz $i_{p_i}(F, G)$ sayısının toplamı $9$'dur, dolayısıyla her biri $1$'dir. O zaman $\mathcal{O}_{p_i}/(F, G)_{p_i}$'nin boyutu $1$'dir ve $(F, G)_{p_i}$, $\mathcal{O}_{p_i}$'nin maksimal idealidir. Demek ki bir form, dokuz noktanın hepsinde sıfır olduğu anda @thm:bzt-noether teoreminin 2. koşulunu sağlar.

$\ell_1 = 0$ ve $\ell_2 = 0$, $p_9$'dan geçen iki farklı doğru olsun. $\ell_1H$ ve $\ell_2H$ kuartikleri dokuz noktanın hepsinde sıfırdır. @thm:bzt-noether gereğince
$$ \ell_1H = A_1F + B_1G , \qquad \ell_2H = A_2F + B_2G , $$
ve burada $A_1, A_2, B_1, B_2$ doğrusal formlardır ya da $0$'dır. Birinci denklemi $\ell_2$ ile, ikincisini $\ell_1$ ile çarpar ve çıkarırız:
$$ (\ell_2A_1 - \ell_1A_2)\,F = (\ell_1B_2 - \ell_2B_1)\,G . $$
$G$ kübiğinin $F$ ile ortak çarpanı yoktur, dolayısıyla birinci parantezi böler. Bu parantezin derecesi $2$'dir ya da parantez $0$'dır. Demek ki $0$'dır ve ikinci parantez de $0$'dır. Bu nedenle $\ell_1$, $\ell_2A_1$ ve $\ell_2B_1$'i böler, dolayısıyla $A_1$ ve $B_1$'i böler. Şimdi birinci denklemde $\ell_1$'i sadeleştirin.
:::

@fig:bzt-nine böyle bir eğri demetinin üç kübiğini gösterir.

::: figure fig:bzt-nine {fig=g7-bzt-nine width=0.66}
Sekiz noktadan geçen bir eğri demetinin üç kübiği. İçi boş nokta, eğri demetinin bütün kübiklerinin paylaştığı dokuzuncu ortak noktadır. Burada dokuz noktanın hepsi gerçektir. Başka eğri demetlerinde bunların bazıları gerçek değildir ve bir resim daha az nokta gösterir.
:::

Dokuz nokta farklı olmalıdır. Aksi hâlde, biri dışında bütün ortak noktalardan geçen bir kübik sonuncudan geçmeyebilir ve $aF + bG$ olmayabilir. $\operatorname{char} k \ne 2$, $F = y(y^2 - z^2)$ ve $G = x^2(x - z)$ olsun. Bunlar $a \in \{0, 1\}$ ve $b \in \{-1, 0, 1\}$ olan altı $[a : b : 1]$ noktasında kesişir ve $a = 0$ olan noktalar iki kez sayılır. $y(y - z)(x - z)$ kübiği, $[0 : -1 : 1]$ dışında, bunların hepsinden geçer. İfadeyi onarmak için, @cor:bzt-noether-smooth sonucundaki gibi, noktalardan fazlasını istemek gerekir. Daha yüksek dereceler @exr:bzt-cayley-bacharach alıştırmasının konusudur.

## Bir konik içinde bir altıgen

Pascal'ın 1640'ta bastırdığı bir teorem özel bir durumdur (@fig:bzt-pascal). Onda iki kübik doğruların çarpımlarıdır.

::: corollary cor:bzt-pascal (Pascal teoremi) {lean="none: Mathlib has no Cayley-Bacharach theorem for cubics, and the lines and points of P^2 in Pascal's configuration are not there either"}
$Q$ pürüzsüz bir konik ve $q_1, \dots, q_6$, $Q$'nun altı farklı noktası olsun. $q_7 = q_1$ olmak üzere $L_i$, $q_i$ ve $q_{i + 1}$'den geçen doğru olsun. O zaman şu üç kesişim noktası
$$ r_1 = L_1 \cap L_4 , \qquad r_2 = L_2 \cap L_5 , \qquad r_3 = L_3 \cap L_6 $$
farklıdır, $Q$ üzerinde değildir ve aynı doğru üzerindedir.
:::

::: proof
Bir doğru konikle en çok iki noktada kesişir, dolayısıyla $L_i$, $Q$ ile tam $q_i$ ve $q_{i + 1}$'de kesişir. Özel olarak altı doğru farklıdır. $r_i$ noktaları $Q$ üzerinde değildir, çünkü örneğin $\{q_1, q_2\}$ ve $\{q_4, q_5\}$'in ortak elemanı yoktur. $r_1 = r_2$ olsaydı bu nokta $L_1$ ve $L_2$ üzerinde olurdu, dolayısıyla $Q$'nun bir noktası olan $q_2$ olurdu. Aynı biçimde $r_1 = r_3$, $L_3$ ve $L_4$ üzerinde, $r_2 = r_3$ ise $L_2$ ve $L_3$ üzerinde olurdu.

$F = L_1L_3L_5$ ve $G = L_2L_4L_6$ koyun. $F$'nin bir doğrusu ile $G$'nin bir doğrusu tek bir noktada kesişir. Dokuz çift, dokuz farklı nokta olan $q_1, \dots, q_6$ ve $r_1, r_2, r_3$ noktalarını verir. $M$, $r_1$ ve $r_2$'den geçen doğru ve $H = QM$ olsun. Bu kübik noktaların sekizinden, belki $r_3$ dışında hepsinden geçer. @thm:bzt-cayley-bacharach gereğince $r_3$'ten geçer. $r_3$, $Q$ üzerinde olmadığından $M$ üzerindedir.
:::

::: figure fig:bzt-pascal {fig=g7-bzt-pascal width=0.7}
Bir elips içinde kendisiyle kesişen bir altıgen ve karşılıklı kenarların kesiştiği üç nokta. Dışbükey bir altıgen için bu noktalar koniğin dışındadır ve bazıları sonsuzdaki doğru üzerinde olabilir.
:::

::: check chk:bzt-noether
1. İki kübik dokuz farklı noktada kesişir ve bunların üçü, kübiklerin hiçbirinin bileşeni olmayan bir $L$ doğrusu üzerindedir. Öteki altısının bir konik üzerinde olduğunu gösterin. (İpucu: eğri demetinin, $L$'nin dördüncü bir noktasından geçen bir kübiğini seçin.)
2. @cor:bzt-pascal sonucunun ispatında $r_i$'lerin $Q$ üzerinde olmaması nerede gerekir?
:::
