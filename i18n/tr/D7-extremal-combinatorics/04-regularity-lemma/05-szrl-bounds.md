---
title: Kaç parça?
source: content/D7-extremal-combinatorics/04-regularity-lemma/05-szrl-bounds.md
source_hash: "859a4298"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İkilerden bir kule

İspatın bir adımında $k$ parça $k \, 2^{k+1}$ parçaya dönüşebilir, yani her adım bir üstel alır. Sonucu yazmak için *kule fonksiyonu*nu kullanırız. Bu fonksiyon $t(0) = 1$ ve her $j \ge 0$ tam sayısı için $t(j + 1) = 2^{t(j)}$ ile tanımlanır. İlk değerleri $1, 2, 4, 16, 65\,536$ sayılarıdır ve $t(5) = 2^{65\,536}$ sayısının 19 729 basamağı vardır.

::: proposition prop:szrl-tower (İspatın verdiği sınır)
$0 < \varepsilon \le 1$ olsun. En az bir köşesi olan her çizgenin, en çok $t(\lfloor \varepsilon^{-5} \rfloor + 2)$ parçası olan bir $\varepsilon$-düzenli bölüntüsü vardır; burada $t$ kule fonksiyonudur.
:::

::: proof
@thm:szrl-regularity için verilen ispat, $m_0 = 1$ alındığında $k_S$ sınırını verir; burada $S = \lfloor \varepsilon^{-5} \rfloor$, $k_0 = 1$ ve $k_{s+1} = k_s \, 2^{k_s + 1}$ olur. Tümevarımla $2 k_s + 2 \le t(s + 2)$ olduğunu gösterelim. $s = 0$ için her iki taraf 4'tür. $k = k_s$ olsun ve iddia $s$ için geçerli olsun. $k \le 2^{k-1}$ olduğundan $k_{s+1} \le 2^{2k}$ elde ederiz. O hâlde $2 k_{s+1} + 2 \le 2^{2k + 2} \le 2^{t(s+2)} = t(s + 3)$ olur. Demek ki $k_S \le t(S + 2)$.
:::

::: example ex:szrl-tower (Yarım için sayı)
$\varepsilon = \frac{1}{2}$ olsun. O zaman $\varepsilon^{-5} = 32$ olur, yani en çok 32 adım vardır. Parça sayılarının sınırları $k_0 = 1$, $k_1 = 4$, $k_2 = 4 \cdot 2^5 = 128$ ve $k_3 = 128 \cdot 2^{129} = 2^{136}$ ile başlar. $k_3$ sayısının 41 basamağı vardır ve $k_4 = 2^{136} \cdot 2^{k_3 + 1}$ sayısının basamak sayısı da 41 basamaklı bir sayıdır. 32 adımdan sonra sınır, yaklaşık 32 tane ikiden oluşan bir kuledir. Üstelik bu, yoğunluklarda $\frac{1}{2}$ kadar hataya izin veren kaba bir betimleme içindir.
:::

$M$'den az köşesi olan bir çizge için teorem hiçbir şey söylemez, çünkü tek tek köşelere ayıran bölüntü düzenlidir. Demek ki lemma, büyük çizgelerin limit davranışı hakkında bir teoremdir. “$o(n^3)$ üçgeni olan her çizge, $o(n^2)$ silme işleminden sonra üçgen içermez hâle gelir” gibi önermeler ondan çıkar ve $M$'nin büyüklüğüne bağlı değildir.

Kule, ispatın bir zayıflığı değildir.

::: remark rem:szrl-lower-bounds (Bir kule gereklidir)
Bu sonuçları ispatsız veriyoruz. W. T. Gowers her küçük $\varepsilon$ için öyle bir çizge kurdu ki bu çizgenin her $\varepsilon$-düzenli dengeli bölüntüsünün en az $t(h)$ parçası vardır; burada $h$ en az bir sabit çarpı $\frac{1}{\varepsilon}$ sayısının bir kuvvetidir [@gowers1997]. J. Fox ve L. M. Lovász, lemmanın bir biçimi için yüksekliğin $\varepsilon^{-2}$ olan mertebesini belirledi [@foxlovasz2017]. Bu kitaptaki hiçbir ispat bu sonuçları kullanmaz.
:::

## Yarı çizge

Bölüntüyü, bütün ikililer düzenli olacak kadar iyi seçebilir miyiz? Aşağıdaki çizge bunu yapamayacağımızı gösterir.

::: definition def:szrl-half-graph (Yarı çizge)
$n \ge 1$ olsun. $2n$ köşesi $a_1, \dots, a_n$ ve $b_1, \dots, b_n$ olan ve $a_i$ ile $b_j$ köşelerinin ancak ve ancak $i \le j$ ise komşu olduğu iki parçalı $H_n$ çizgesine **yarı çizge** (half graph) denir.
:::

@fig:szrl-half-graph, $(A, B)$ ikilisinin matrisini gösterir; burada $A = \{a_1, \dots, a_n\}$ ve $B = \{b_1, \dots, b_n\}$. Bu matris siyah bir üçgendir.

::: figure fig:szrl-half-graph {fig=d7-szrl-half-graph width=0.9}
$n = 24$ olan yarı çizgede $(A, B)$ ikilisinin matrisi. Satırlar yukarıdan aşağıya $a_1, \dots, a_{24}$, sütunlar soldan sağa $b_1, \dots, b_{24}$ köşeleridir. (a) 300 ayrıt. (b) Her iki taraf 4 köşelik 6 aralığa kesilmiştir. Köşegenin dışındaki 30 bloğun yoğunluğu 0 ya da 1'dir. Köşegen üzerindeki 6 bloğun yoğunluğu $\frac{5}{8}$'dir ve bu bloklar $\varepsilon \le \frac{1}{2}$ için $\varepsilon$-düzenli değildir.
:::

::: example ex:szrl-half-graph (Sekiz ve sekiz köşe)
$n = 8$ olsun. $a_i$ köşesinin $9 - i$ komşusu vardır: $b_i, \dots, b_8$. Demek ki $8 + 7 + \dots + 1 = 36$ ayrıt vardır ve $d(A, B) = \frac{36}{64} = \frac{9}{16}$ olur. Şimdi $A$'yı $A_1 = \{a_1, \dots, a_4\}$ ve $A_2 = \{a_5, \dots, a_8\}$ kümelerine, $B$'yi de aynı biçimde ayıralım. $i \le 4 < j$ için her zaman $i \le j$ olur, bu yüzden $d(A_1, B_2) = 1$ ve $d(A_2, B_1) = 0$. Köşegen üzerinde her blokta $4 + 3 + 2 + 1 = 10$ ayrıt vardır, bu yüzden $d(A_1, B_1) = d(A_2, B_2) = \frac{10}{16} = \frac{5}{8}$. Dört yoğunluğun ortalaması, olması gerektiği gibi, $\frac{1}{4} \left( 1 + 0 + \frac{5}{8} + \frac{5}{8} \right) = \frac{9}{16}$ olur.

$(A_2, B_1)$ ikilisi, $(A, B)$ ikilisinin $\frac{1}{2}$-düzenli olmadığının bir tanığıdır, çünkü $\left\lvert 0 - \frac{9}{16} \right\rvert > \frac{1}{2}$. $(A_1, B_1)$ ve $(A_2, B_2)$ blokları aynı resmi daha küçük boyutta gösterir.
:::

::: proposition prop:szrl-half-graph (Düzensiz ikililerden kaçınılamaz)
$0 < \varepsilon < \frac{1}{8}$, $k \ge 1$ ve $n \ge \frac{2k}{1 - 8 \varepsilon}$ olsun. O zaman $H_n$ yarı çizgesinin köşe kümesinin en çok $k$ parçalı her bölüntüsü için, $\varepsilon$-düzenli olmayan sıralı bir parça ikilisi vardır; bu ikili aynı parçanın iki kez alınmasıyla da oluşabilir.
:::

::: proof
Plan: bir $P$ parçasının $a$-köşelerini ve bir $Q$ parçasının $b$-köşelerini kesen bir $x$ sayısı arıyoruz. Kesimin her iki yanında bunlardan birçoğu bulunmalıdır. O zaman $(P, Q)$ bir siyah blok ve bir beyaz blok içerir ve her ikisi büyüktür.

Bir $P$ parçası için $I_P$, $a_x \in P$ olan ve şu koşulları sağlayan bütün $x$ sayılarının kümesi olsun: $P$, $i \le x$ olan en az $\varepsilon \lvert P \rvert$ tane $a_i$ köşesi ve $i > x$ olan en az $\varepsilon \lvert P \rvert$ tane $a_i$ köşesi içerir. $a_x \in P$ olan $x$ sayılarını artan sırada listeleyelim. Birinci koşul bunların $\varepsilon \lvert P \rvert$ sayısından azı için, yani ilk sıradakiler için sağlanmaz. İkinci koşul bunların $\varepsilon \lvert P \rvert + 1$ sayısından azı için, yani son sıradakiler için sağlanmaz. Farklı parçaların $I_P$ kümeleri ayrıktır. Parçaların toplam $2n$ köşesi vardır, bu yüzden bütün $I_P$ kümelerinin $I$ birleşiminin $n - 2 \varepsilon \cdot 2n - k$ sayısından fazla elemanı vardır.

Aynı biçimde $J_Q$, $b_x \in Q$ olan ve şu koşulları sağlayan bütün $x$ sayılarının kümesi olsun: $Q$, $j \ge x$ olan en az $\varepsilon \lvert Q \rvert$ tane $b_j$ köşesi ve $j < x$ olan en az $\varepsilon \lvert Q \rvert$ tane $b_j$ köşesi içerir. Bütün $J_Q$ kümelerinin $J$ birleşiminin de $n - 4 \varepsilon n - k$ sayısından fazla elemanı vardır. Şimdi $\lvert I \rvert + \lvert J \rvert > 2n - 8 \varepsilon n - 2k = n + \big( (1 - 8 \varepsilon) n - 2k \big) \ge n$ olur. Her iki küme $\{1, \dots, n\}$ kümesinin alt kümesidir, bu yüzden ortak bir $x$ elemanları vardır. $x \in I_P$ ve $x \in J_Q$ olsun. Şu kümeleri ele alalım:
$$ X = \{ a_i \in P : i \le x \}, \quad Y = \{ b_j \in Q : j \ge x \}, \quad X' = \{ a_i \in P : i > x \}, \quad Y' = \{ b_j \in Q : j < x \} . $$
$a_i \in X$ ve $b_j \in Y$ için $i \le x \le j$ olur, bu yüzden $d(X, Y) = 1$. $a_i \in X'$ ve $b_j \in Y'$ için $i > x > j$ olur, bu yüzden $d(X', Y') = 0$. Bu iki sayıdan birinin $d(P, Q)$ ile farkı en az $\frac{1}{2} > \varepsilon$ kadardır. $\lvert X \rvert, \lvert X' \rvert \ge \varepsilon \lvert P \rvert$ ve $\lvert Y \rvert, \lvert Y' \rvert \ge \varepsilon \lvert Q \rvert$ olduğundan $(P, Q)$ ikilisi $\varepsilon$-düzenli değildir.
:::

Demek ki @def:szrl-regular-partition içindeki istisnalar gereklidir. İspat daha fazlasını gösterir: küçük $\varepsilon$ ve büyük $n$ için $x$ sayılarının çoğu düzensiz bir ikiliye götürür. @exr:szrl-half-graph-count gereğince en az bir sabit çarpı $k$ tane düzensiz ikili vardır ve bazı bölüntülerde bunların sayısı en çok $k$'dir.

::: pitfall pit:szrl-all-pairs (Bütün ikililer ya da hemen hemen bütün ikililer)
“$G$'yi, bütün ikililer düzenli olacak şekilde parçalara ayıralım” diye yazmayın. Düzenlilikle yapılan doğru bir ispat, düzensiz ikililere ne olduğunu söyler. Genellikle bunların ayrıtlarını siler ve onları @prop:szrl-cleaning ile sayar.
:::

::: check chk:szrl-bounds
1. @thm:szrl-regularity ispatındaki $k_1, k_2$ sayılarını $m_0 = 2$ için hesaplayın.
2. $H_n$ yarı çizgesinin $(A, B)$ ikilisinin yoğunluğunu her $n$ için bulun. Limiti nedir?
3. $n = 24$ olan yarı çizgede ve @fig:szrl-half-graph içindeki 12 parçayla, köşegen üzerindeki 12 sıralı parça ikilisinin toplam ağırlığı ne kadardır?
:::
