---
title: Çözümler
source: content/D2-combinatorics/01-involutions/solutions.md
source_hash: "89d10f7b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:invol-bijections
Uzunluğu $n$ olan bir ikili kelime, 1 bulunan yerlerin alt kümesiyle aynı şeydir, bu yüzden üreteç fonksiyon $\sum_k \binom{n}{k} x^k = (1 + x)^n$ olur. Bir eşleme olarak bakınca, bir kelime her yerde bir $1 + x$ çarpanının $1$ terimini ya da $x$ terimini seçmektir. $UUDUDDUD$ yolunun ilk dönüşü 6 harften sonradır; $P_1 = UDUD$ ve $P_2 = UD$ olur. Görüntüsü $UUDDUDUD$ yoludur ve bu yolun ilk dönüşü 4 harften sonradır.
:::

::: answer chk:invol-signed-sets
Sol taraf $1 - 5 + 10 - 10 = -4$, sağ taraf $(-1)^3\binom{4}{3} = -4$ olur. Sabit noktalar $[4]$ kümesinin dört tane 3 elemanlı alt kümesidir. İkinci dönüşüm bir involüsyondur, çünkü 1'i ya da 3'ü ekleyip çıkarmak 2'nin $S$ içinde olup olmadığını değiştirmez, bu yüzden ikinci adım aynı elemanı ekler ya da çıkarır. Dönüşüm eleman sayısını bir değiştirir, bu yüzden işareti tersine çevirir ve sabit noktası yoktur.
:::

::: answer chk:invol-inclusion-exclusion
$132$ permütasyonunun tek sabit noktası 1'dir, bu yüzden ikililer $(132, \varnothing)$ ve $(132, \{1\})$ olur ve involüsyon bu ikisini birbirine götürür. $n = 3$ ve $m = 1$ için toplam $\binom{3}{1}\binom{1}{1} - \binom{3}{2}\binom{2}{1} + \binom{3}{3}\binom{3}{1} = 3 - 6 + 3 = 0$ olur.
:::

::: answer chk:invol-determinants
Altı geçişli turnuva sabittir ve $\operatorname{sgn} \sigma\, x_1^{\sigma(1)-1}x_2^{\sigma(2)-1}x_3^{\sigma(3)-1}$ biçimindeki altı terimi verir. 3 uzunluklu iki döngünün puanları $(1, 1, 1)$ olur. $1 \to 2 \to 3 \to 1$ döngüsünde $e = 2$ ve terim $x_1x_2x_3$, $1 \to 3 \to 2 \to 1$ döngüsünde $e = 1$ ve terim $-x_1x_2x_3$ olur. İnvolüsyon 1 ve 2 adlarının yerini değiştirir ve bu, 3 uzunluklu her döngüyü ötekine çevirir. Puanlar $(2, 1, 2, 1)$ iken puanları eşit olan ilk çift $(1, 3)$ olur, bu yüzden $\iota$, 1 ve 3 adlarının yerini değiştirir.
:::

::: answer chk:invol-garsia-milne
$f(\{1, 2\}) = \{3, 4\}$ olur ve bu küme $\beta$ için sabittir, bu yüzden $\Phi(\{1, 2\}) = \{3, 4\}$ olur. Sonra $f(\{2, 4\}) = \{1, 4\}$ olur; ardından $\beta$ ile $\{4\}$, $f^{-1}$ ile $\{2\}$, $\alpha$ ile $\{2, 5\}$ ve $f$ ile $\{2, 4\}$ elde edilir ve bu küme $\beta$ için sabittir. Yani $\Phi(\{2, 4\}) = \{2, 4\}$ olur. İspatta yürüyüş $A$ içine yalnızca bir $f^{-1}$ adımıyla girer ve orada negatif bir elemana varır. $\alpha$'nın her sabit noktası pozitiftir, bu yüzden yürüyüş $A$ içinde duramaz.
:::

::: answer chk:invol-catalan
Yol $UUD$, $UD$, $D$, $UD$ olarak ayrılır. Yani 1 iki elemanlı bir blok açar, 2 tek başına bir bloktur, 3, 1'in bloğuna katılır ve 4 tek başına bir bloktur: bölüntü $\{1, 3\}, \{2\}, \{4\}$ olur. $DUUDUDU$ kelimesinin toplamı 1'dir ve 1 kadar döndürmesi, kısmi toplamları $1, 2, 1, 2, 1, 2, 1$ olan $UUDUDUD$ kelimesidir. İlk harf atılınca $UDUDUD$ kalır; bu, üç çocuğu olan ve çocuklarının hepsi yaprak olan bir kökün konturudur.
:::

## Alıştırmalar

::: solution exr:invol-small-signed-sums
1. Toplam $1 - 4 + 6 - 4 + 1 = 0$ olur ve 4'ün ekle-çıkar dönüşümünün sabit noktası yoktur.
2. Tek parçalı bir, iki parçalı üç, üç parçalı üç ve dört parçalı bir bileşim vardır, bu yüzden toplam $-1 + 3 - 3 + 1 = 0$ olur. İlk parça 1 ise onu ikinci parçaya katın. Değilse ilk parçanın önünden 1 olan bir parça ayırın. Parçaların bittiği yerlerin kümesi açısından bu, 1'in ekle-çıkar dönüşümüdür. Yani bir involüsyondur, parça sayısını bir değiştirir ve sabit noktası yoktur.
3. Üç permütasyon çift, üçü tektir, bu yüzden toplam 0 olur. $\sigma \mapsto \sigma \circ (1\ 2)$ dönüşümü, işareti tersine çeviren ve sabit noktası olmayan bir involüsyondur.
:::

::: solution exr:invol-toggle-five
$A$ kümesinin elemanları, $[5]$ kümesinin en çok iki elemanlı $1 + 5 + 10 = 16$ alt kümesidir. Eşlenen çiftler $\varnothing \leftrightarrow \{5\}$ ve $i = 1, 2, 3, 4$ için $\{i\} \leftrightarrow \{i, 5\}$ çiftleridir; toplam beş çift vardır. $[4]$ kümesinin altı tane 2 elemanlı alt kümesi sabittir. İşaretli toplam $1 - 5 + 10 = 6 = (-1)^2\binom{4}{2}$ olur.
:::

::: solution exr:invol-catalan-three
Aşağıdaki liste her yolu düzlem ağacı, ikili ağacı ve kesişmeyen bölüntüsüyle birlikte verir.

1. $UDUDUD$: üç yaprak çocuğu olan bir kök; düğümleri bir sağ çocuklar zinciri oluşturan ikili ağaç; $\{1\}, \{2\}, \{3\}$.
2. $UDUUDD$: önce bir yaprak çocuğu, sonra tek çocuklu bir çocuğu olan bir kök; sağ çocuğunun bir sol çocuğu olan bir kök; $\{1\}, \{2, 3\}$.
3. $UUDDUD$: ilk çocuğunun tek çocuğu olan ve ikinci çocuğu yaprak olan bir kök; bir sol ve bir sağ çocuğu olan bir kök; $\{1, 2\}, \{3\}$.
4. $UUDUDD$: iki çocuklu tek bir çocuğu olan bir kök; sol çocuğunun bir sağ çocuğu olan bir kök; $\{1, 3\}, \{2\}$.
5. $UUUDDD$: üç ayrıtlı bir yol; bir sol çocuklar zinciri; $\{1, 2, 3\}$.
:::

::: solution exr:invol-binomial-squares
$\binom{n}{k}^2 = \binom{n}{k}\binom{n}{n-k}$ olduğundan toplam, $[n]$ kümesinin, bir $k$ için $\lvert S \rvert = k$ ve $\lvert T \rvert = n - k$ sağlayan $(S, T)$ alt küme çiftlerinin $(-1)^{\lvert S \rvert}$ işaretiyle işaretli toplamıdır. $S \neq T$ ise $S$ ile $T$ kümelerinden yalnızca birinde bulunan en küçük eleman $i$ olsun ve onu öteki kümeye taşıyın. $\lvert S \rvert + \lvert T \rvert$ toplamı $n$ olarak kalır ve $\lvert S \rvert$ bir değişir, bu yüzden işaret tersine döner. Taşımadan sonra $i$ hâlâ iki kümeden yalnızca birindedir ve $i$'den küçük hiçbir şey değişmemiştir, bu yüzden sonraki adım $i$'yi geri taşır. Sabit noktalar $S = T$ olan çiftlerdir, yani $\lvert S \rvert = n/2$ olur. $n$ tek sayı ise hiç sabit nokta yoktur; $n$ çift sayı ise her birinin işareti $(-1)^{n/2}$ olan $\binom{n}{n/2}$ sabit nokta vardır.
:::

::: solution exr:invol-ternary-sum
Bir kelimeye $(-1)^{c \text{ harflerinin sayısı}}$ işaretini verin. $k$ tane $c$ harfi olan $\binom{n}{k}2^{n-k}$ kelime vardır, bu yüzden işaretli toplam sol taraftır. Kelimede $b$'den başka bir harf varsa, bu türden ilk harfi $a$ ise $c$'ye, $c$ ise $a$'ya çevirin. Ondan önceki $b$ harfleri değişmez, bu yüzden sonraki adım aynı yeri değiştirir ve $c$ harflerinin sayısı bir değişir. Tek sabit nokta pozitif olan $b^n$ kelimesidir, bu yüzden toplam 1 olur.
:::

::: solution exr:invol-nc-dyck
$\{1, 4\}, \{2, 3\}$ için harf grupları $UUD$, $UUD$, $D$, $D$ olur ve bunlar $UUDUUDDD$ yolunu verir. $\{1, 2, 5\}, \{3, 4\}$ için gruplar $UUUD$, $D$, $UUD$, $D$, $D$ olur ve bunlar $UUUDDUUDDD$ yolunu verir. $UUUDDUDDUD$ yolu $UUUD$, $D$, $UD$, $D$, $UD$ olarak ayrılır, yani bölüntü $\{1, 2, 4\}, \{3\}, \{5\}$ olur. Bir bölüntünün yolunda bir $U$ harfinin hemen ardından $D$ gelmesi ancak ve ancak $i$'nin $b \ge 1$ elemanlı bir blok açtığı yerde olur. $U^bD$ grubu bir tepeyle biter, $b = 0$ olan bir $D$ grubu ise bir $D$ harfinden sonra gelir. Yani tepeler bloklarla birebir eşlenir.
:::

::: solution exr:invol-narayana-count
@exr:invol-nc-dyck alıştırması gereğince madde 4'teki dönüşüm, $k$ bloklu kesişmeyen bölüntüleri $k$ tepeli Dyck yollarına gönderir. Bir düzlem ağacının konturunda bir $UD$ tepesi, bir köşeye inen adımın hemen ardından geri dönüş adımının gelmesidir ve bu ancak ve ancak o köşenin çocuğu yoksa olur. Yani madde 1'deki dönüşüm $k$ yapraklı ağaçları $k$ tepeli yollara gönderir. Elle bulunan sayılar $n = 1$ için $1$, $n = 2$ için $1, 1$, $n = 3$ için $1, 3, 1$ ve $n = 4$ için $1, 6, 6, 1$ olur. Son satır, @fig:invol-noncrossing içindeki resmin blok sayısına göre ayrılmasıdır. Formül aynı sayıları verir, örneğin $\frac14\binom42\binom41 = 6$. Dyck yollarını listeleyip tepelerini sayan bir program, formülü $n \le 10$ için doğrular. $n = 5$ satırı $1, 10, 20, 10, 1$ olur.
:::

::: solution exr:invol-fuss-catalan
Kelimenin her biri en çok 1 olan $N = mn + 1$ adımı vardır ve toplamı $(m - 1)n + 1 - n(m - 1) = 1$ olur. Devir lemması gereğince her kelimenin tek bir iyi döndürmesi vardır. @cor:invol-catalan-third-proof ispatındaki gibi her iyi kelime $N$ tane $(w, r)$ çiftinden doğar, bu yüzden $\binom{mn+1}{n}/(mn + 1)$ iyi kelime vardır. Sonra şu eşitlik elde edilir:
$$ \frac{1}{mn + 1}\binom{mn + 1}{n} = \frac{(mn)!}{n!\,((m-1)n + 1)!} = \frac{1}{(m-1)n + 1}\binom{mn}{n} . $$
$m = 3$ ve $n = 2$ için $a = +1$ ve $b = -2$ yazın. 21 kelimeden 3'ü iyidir: $aaaaabb$, $aaaabab$ ve $aaabaab$. $m = 2$ için adımlar $\pm 1$ olur ve sayı, @cor:invol-catalan-third-proof sonucundaki gibi $C_n$ çıkar.
:::

::: solution exr:invol-stirling-alternating
$[n]$ kümesinin $k$ bloklu sıralı küme bölüntülerinin sayısı $k!\,S(n, k)$ olduğundan toplam, bütün sıralı küme bölüntülerinin $(-1)^k$ işaretiyle işaretli toplamıdır. $n$'yi içeren blok $B_j$ olsun. $B_j \neq \{n\}$ ise $n$'yi ayırıp $B_j \setminus \{n\}$ bloğunun hemen arkasına yeni bir $\{n\}$ bloğu olarak koyun. $B_j = \{n\}$ ve $j > 1$ ise $\{n\}$ bloğunu $B_{j-1}$ ile birleştirin. Ayırma, $j + 1 > 1$ yerinde bir $\{n\}$ bloğu oluşturur ve birleştirme onu geri alır. Birleştirme, $n$'yi içeren en az iki elemanlı bir blok oluşturur ve ayırma onu geri alır. İki adım da $k$'yi bir değiştirir. Sabit noktalarda $B_1 = \{n\}$ olur ve $B_1$ çıkarılınca $[n - 1]$ kümesinin bir blok eksik bir sıralı küme bölüntüsü kalır. Yani $f(n)$ toplamı $n \ge 2$ için $f(n) = -f(n - 1)$ eşitliğini sağlar ve $f(1) = -1$ olur. Dolayısıyla $f(n) = (-1)^n$ bulunur.
:::

::: solution exr:invol-gm-table
$f$ 2 eklediğinde tablo şudur: bir turda $\Phi(\{1, 2\}) = \{3, 4\}$, $\Phi(\{1, 3\}) = \{3, 5\}$ ve $\Phi(\{2, 3\}) = \{4, 5\}$; iki turda $\Phi(\{1, 4\}) = \{2, 3\}$, $\Phi(\{2, 4\}) = \{2, 4\}$ ve $\Phi(\{3, 4\}) = \{2, 5\}$. Örneğin $\{1, 4\} \to \{1, 3\} \to \{3\} \to \{1\} \to \{1, 5\} \to \{2, 3\}$. $f$ 1 eklediğinde $\{1, 2, 3, 4\}$ kümesinin 2 elemanlı bir alt kümesi $\{2, 3, 4, 5\}$ kümesinin 2 elemanlı bir alt kümesine gider ve bu küme $\beta$ için sabittir. Yani her zincir bir adımdan sonra durur ve $\Phi = f$ olur.
:::

::: hint exr:invol-ring-weights
$A \setminus \operatorname{Fix} \iota$ kümesini $\{a, \iota(a)\}$ çiftlerine ayırın ve $g$'yi her çift üzerinde toplayın. @thm:invol-signed-sum için $\mathbb{Z}$ içinde $g(a) = \operatorname{sgn} a$ alın, ağırlıklı biçim için de polinomlar halkasında $g(a) = \operatorname{sgn}(a)\,x^{w(a)}$ alın. Mathlib içinde bu sonuç `Finset.sum_involution` adını taşır.
:::

::: hint exr:invol-tournaments-small
$n = 3$ için, @sec:invol-determinants kısmındaki kontrol sorusunun cevabında olduğu gibi, 3 uzunluklu iki döngü tek eşlenen çifti oluşturur. $n = 4$ için 1 ve 2 numaralı oyuncular toplam iki oyun kazanır ve bunlardan biri kendi aralarındaki oyundur. Yani bir $a \in \{1, 2\}$ oyuncusu ile bir $b \in \{3, 4\}$ oyuncusu arasındaki oyunlardan tek biri $a$ tarafından kazanılır. $a$ ile $b$ seçiminin bütün turnuvayı belirlediğini gösterin; bu dört turnuva verir. İnvolüsyon 1 ve 2'nin yerini değiştirir ve dört turnuvayı iki çift olarak eşler.
:::

::: hint exr:invol-gm-general
@thm:invol-garsia-milne ispatındaki çizge yürüyüşün yönüne bağlı değildir. İkinci kısım için yürüyüşün ilk adımına bakın.
:::

::: hint exr:invol-rotation
Kökün ilk çocuğu $c$'nin alt ağacı $T_1$ olsun ve $T$'den $c$ ile $T_1$ çıkarılınca kalan ağaç $T_2$ olsun. $T$'nin konturu $U P_1 D P_2$ olur; burada $P_1$, $T_1$'in konturu, $P_2$ de $T_2$'nin konturudur. $c$'nin düğümünün solunda $c$'nin çocuklarının ikili ağacı, sağında kökün sonraki çocuklarının ikili ağacı vardır. $n$ üzerinden tümevarım kullanın.
:::

::: hint exr:invol-narayana-proof
$n$ ayrıtlı bir düzlem ağacını ön sırayla (preorder) okuyun ve çocuk sayılarını $d_1, \dots, d_{n+1}$ olarak kaydedin. Ters sırayla alınan $1 - d_{n+1}, \dots, 1 - d_1$ adımlarının her biri en çok 1'dir ve toplamları 1'dir. Düzlem ağaçlarından gelen dizilerin tam olarak iyi diziler olduğunu gösterin. Bir yaprak bir sıfıra karşılık gelir. Toplamı $n$ olan ve tam $k$ sıfırı bulunan, negatif olmayan $n + 1$ tam sayılık dizileri sayın ve devir lemmasını uygulayın. Sonuç, formüle eşit olan $\frac{1}{n+1}\binom{n+1}{k}\binom{n-1}{k-1}$ çıkmalıdır.
:::

::: hint exr:invol-kreweras
Önce $K(K(\pi))$'nin, $\pi$'nin çember üzerinde bir adım döndürülmüş hâli olduğunu gösterin; böylece $K$ bir eşlemedir. Blok sayısı için $\pi$'nin ve $K(\pi)$'nin bloklarını çokgenler olarak çizin ve $\pi$'nin ardışık noktalardan oluşan bir bloğunu çıkararak $n$ üzerinden tümevarım kullanın.
:::

::: hint exr:invol-cayley-hamilton
Karakteristik polinomun katsayılarını, ilmekli tam yönlü bir çizgenin ayrık döngülerinden oluşan kümeler üzerinden, $A$'nın elemanlarıyla ağırlıklandırılmış işaretli toplamlar olarak açın. $A^k$'nin bir elemanı, uzunluğu $k$ olan yürüyüşler üzerinden bir toplamdır. O zaman $p_A(A)$ matrisinin $(i, j)$ elemanı, $i$'den $j$'ye bir yürüyüş ile bir döngü kümesinden oluşan ve toplam $n$ ayrıtı olan çiftlerin işaretli toplamı olur. Yürüyüşte tekrarlanan ya da bir döngüye değen ilk köşeyi bulun ve bir döngüyü yürüyüşten kümeye ya da kümeden yürüyüşe taşıyın.
:::
