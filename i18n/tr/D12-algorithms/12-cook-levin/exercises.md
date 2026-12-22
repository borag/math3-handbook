---
title: Alıştırmalar
source: content/D12-algorithms/12-cook-levin/exercises.md
source_hash: "a3cc94b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ckl-satisfy {level=1}
$(x_1 \vee x_2 \vee \neg x_3) \wedge (\neg x_1 \vee x_3) \wedge (\neg x_2 \vee x_3) \wedge (\neg x_1 \vee \neg x_2)$ formülünü sağlayan bütün atamaları bulun. Sonra @alg:ckl-dpll algoritmasını bu formül üzerinde, değişkenleri $x_1, x_2, x_3$ sırasıyla alarak ve önce 1 değerini deneyerek çalıştırın.
:::

::: exercise exr:ckl-graph-hand {level=1}
$\varphi = (x_1 \vee x_2 \vee x_3) \wedge (\neg x_1 \vee \neg x_2 \vee x_3) \wedge (x_1 \vee \neg x_2 \vee \neg x_3)$ için @sec:ckl-independent-set içindeki $G_\varphi$ çizgesini çizin. Ayrıtlarını sayın, üç köşeli bir bağımsız küme bulun ve ondan bir atama okuyun. Her üçgenden birer köşe olmak üzere, bağımsız olmayan üç köşe verin.
:::

::: exercise exr:ckl-subset-sum-hand {level=1}
Çalışılan örnek (@ex:ckl-running) için @thm:ckl-subset-sum içindeki indirgemenin sayılarını ve hedefini, sütunları @fig:ckl-subset-sum içindeki sırayla alarak yazın. $x_1 = x_2 = 1$, $x_3 = 0$ ataması için toplamı $t$ olan bir alt küme bulun.
:::

::: exercise exr:ckl-two-occurrences {level=2}
Her değişkenin en çok iki tümcede geçtiği formüller için CNF-SAT'ın P içinde olduğunu gösterin. İpucu: $x$ bir $C$ tümcesinde, $\neg x$ da bir $D$ tümcesinde geçiyorsa, bu iki tümceyi tek bir tümceyle değiştirin.
:::

::: exercise exr:ckl-colour-search {level=2}
$D$, 3-COLOURING problemine karar veren bir yöntem olsun. Bir çizgenin üç renkle boyaması varsa, bu boyamayı $D$'yi en çok $n(n-1)/2 + 1$ kez çağırarak bulan bir algoritma verin.
:::

::: exercise exr:ckl-bin-packing {level=2}
PARTITION'ın SUBSET-SUM'a indirgendiğini gösterin. BIN-PACKING problemi, $s_1, \dots, s_k$ boyutlu $k$ öğenin, her biri $C$ kapasiteli $b$ kutuya sığıp sığmadığını sorar. Bu problemin NP-tam olduğunu gösterin.
:::

::: exercise exr:ckl-ham-path {level=2}
HAM-PATH problemi, bir çizgenin bütün köşelerinden geçen bir yolu olup olmadığını sorar. HAM-CYCLE'ın HAM-PATH'e indirgendiğini, dolayısıyla HAM-PATH'in NP-tam olduğunu gösterin. İpucu: bir köşeyi kopyalayın ve derecesi 1 olan iki yeni köşe ekleyin.
:::

::: exercise exr:ckl-start-clauses {level=2}
$V$ bir doğrulayıcı olsun ve $x = 1$, $p(1) = 2$, $T = 5$ olsun. @thm:ckl-cook-levin ispatındaki 2. grubun tümcelerini yazın. 0. satırı 1. ve 2. grupları sağlayacak biçimde doldurmanın kaç yolu vardır ve bunlar hangi sertifikaları temsil eder?
:::

::: exercise exr:ckl-three-cells {level=3}
Satırları $j$ ve $j + 1$ hücrelerinde aynı olan ama ardılları $j$ hücresinde farklı olan iki konfigürasyon verin. Bundan, bir pencerenin $j - 1$ hücresini de içermesi gerektiği sonucunu çıkarın. Sonra $M$'nin hareketleri, $D = \mathrm{S}$ ile kafayı yerinde de tutabilsin. Bu hareketler için $\nu$ kuralını ve @lem:ckl-windows ispatını değiştirin.
:::

::: exercise exr:ckl-set-cover {level=3}
SET-COVER problemi, sonlu bir $U$ kümesi, $U$'nun $S_1, \dots, S_r$ alt kümeleri ve bir $k$ sayısı için, alt kümelerden $k$ tanesinin birleşiminin $U$ olup olmadığını sorar. DOMINATING-SET problemi, bir çizgenin, her köşesi $D$ içinde olan ya da $D$ içinde bir komşusu bulunan $k$ köşeli bir $D$ kümesi içerip içermediğini sorar. İkisinin de NP-tam olduğunu, VERTEX-COVER'dan indirgemelerle gösterin.
:::

::: exercise exr:ckl-planar {level=3}
Bir kesişme düzeneği, dış yüzünde $N$, $E$, $S$, $W$ dört köşesi bu sırayla çizilmiş düzlemsel bir $H$ çizgesidir. $H$'nin üç renkle yapılan her boyaması $N$ ile $S$'ye aynı rengi, $E$ ile $W$'ye de aynı rengi verir. Dört köşe için bu biçimdeki her renk seçimi, $H$'nin bir boyamasına genişler. Böyle bir düzenek vardır [@garey1976]. Bunu kullanarak 3-COLOURING probleminin düzlemsel çizgeler için de NP-tam kaldığını gösterin.
:::

::: exercise exr:ckl-four-occurrences {level=3}
Her değişkenin en çok dört tümcede geçtiği formüller için 3-SAT'ın NP-tam kaldığını gösterin. İpucu: bir değişkenin geçişlerini, bir çıkarım döngüsünün eşit yaptığı yeni değişkenlerle değiştirin. Bir çıkarımı üç literalli bir tümce olarak yazmak için, küçük bir formülün yanlış olmaya zorladığı bir değişken ekleyin.
:::

::: exercise exr:ckl-integer-programs {level=3}
0-1 INTEGER-PROGRAMMING problemi, bir tam sayı matrisi $A$ ve bir tam sayı vektörü $b$ için, elemanları $\{0, 1\}$ içinde olan ve $Ax \ge b$ koşulunu sağlayan bir $x$ vektörü olup olmadığını sorar. Bu problemin NP-tam olduğunu gösterin.
:::

::: exercise exr:ckl-cook-paper {level=4 source=cook1971}
Cook [@cook1971], deterministik olmayan bir makinenin polinom zamanda kabul ettiği her kümenin, disjonktif normal biçimdeki totolojilere indirgendiğini ispatlar. Makaleyi okuyun. Onun indirgeme kavramını Bölüm 11'deki $\le_p$ ile, totolojiler kümesini de CNF-SAT ile karşılaştırın. Onun eşit zorlukta olduğunu ispatladığı öbür kümelerin adlarını verin.
:::

::: exercise exr:ckl-karp-paper {level=4 source=karp1972}
Karp [@karp1972], SATISFIABILITY'yi CLIQUE'e, her tümcesinde en çok üç literal bulunan sağlanabilirlik problemini de CHROMATIC NUMBER'a indirger. İki indirgemeyi okuyun ve @prop:ckl-independent-set ile @thm:ckl-colouring sonuçlarıyla karşılaştırın. Sonra onun 0-1 INTEGER PROGRAMMING indirgemesini @exr:ckl-integer-programs ile karşılaştırın.
:::

::: exercise exr:ckl-levin-paper {level=4 source=levin1973}
Levin [@levin1973], evrensel arama problemlerini tanımlar. Notu okuyun. Onun anlamında bir arama probleminin ne olduğunu ve bir problemi neyin evrensel yaptığını açıklayın. Bunu NP-tam karar problemleriyle ve @thm:npc-search-decision ile karşılaştırın.
:::

::: exercise exr:ckl-tovey-paper {level=4 source=tovey1984}
Tovey [@tovey1984], her değişkenin en çok üç tümcede geçtiği bir 3-SAT formülünün her zaman sağlanabilir olduğunu ispatlar. İspatı okuyun ve iki parçalı çizgeler üzerindeki Hall teoremiyle yazın. İspatın sağlayan bir atamayı polinom zamanda nasıl bulduğunu açıklayın.
:::

::: exercise exr:ckl-threshold {level=2 compute=true}
`SatisfiableFraction` fonksiyonunu $n = 10$, $20$ ve $40$ değişken için, $r = 2, 2.5, \dots, 7$ oranlarının her birinde 400 formülle çalıştırın. Her $n$ için sağlanabilir formüllerin oranını $r$'ye karşı çizin ve formül başına süreyi ölçün. Düşüş nerede ve $n$ ile nasıl değişiyor?
:::
