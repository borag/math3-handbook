---
title: Çözümler
source: content/D12-algorithms/05-union-find/solutions.md
source_hash: "749046e0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dsu-problem
1. $\{1, 2, 3, 4\}$ ve $\{5, 6\}$.
2. Beş: $\mathrm{Union}(1, 2)$, $\mathrm{Union}(3, 4)$ ve $\mathrm{Union}(5, 6)$ için birer tane, uzunluğu 2 olan iki listeyi birleştiren $\mathrm{Union}(2, 4)$ için iki tane.
3. Bir ayrıtın uçlarının farklı bileşenlerde olup olmadığının testi iki bulma işlemidir. Ayrıtı almak bir birleştirmedir.
:::

::: answer chk:dsu-rank
1. $\mathrm{Union}(1, 2)$ ve $\mathrm{Union}(3, 4)$ rankı 1 olan iki kök verir, $\mathrm{Union}(1, 3)$ ise rankı 2 olan 1 kökünü verir. $\mathrm{Union}(5, 1)$, 5'i 1'in altına asar. Kökler rankı 2 olan 1 ile rankı 0 olan 6, 7 ve 8'dir.
2. 9 düğümü olabilir, çünkü $9 \geq 2^3$. 7 düğümü olamaz, çünkü $7 < 2^3$.
3. $\lfloor \log_2 1000 \rfloor = 9$ ve rankı 5 olan en çok $\lfloor 1000/32 \rfloor = 31$ düğüm vardır.
:::

::: answer chk:dsu-log-star
1. $\log^{*} 3 = 2$, $\log^{*} 16 = 3$, $\log^{*} 17 = 4$ ve $65536 < 10^9 \le 2^{65536}$ olduğundan $\log^{*} 10^9 = 5$.
2. Rank 1, 0 bloğunda; 2, 1 bloğunda; 5, 3 bloğunda; 20 de 4 bloğunda yer alır.
3. Kökün ebeveyni kökün kendisidir ve rankı hiç artmaz. Bir düğüme yapılan her yükleme, o düğümün ebeveyninin rankını artırmalıdır.
:::

::: answer chk:dsu-ackermann
1. $A_1(3) = 7$, $A_2(2) = 2^3 \cdot 3 - 1 = 23$ ve $A_2(3) = 2^4 \cdot 4 - 1 = 63$.
2. $\alpha(5) = 2$, $\alpha(100) = 3$ ve $2047 < 10^6$ olduğundan $\alpha(10^6) = 4$.
3. Hayır: $A_3(0) = A_2(0) = 1$.
:::

::: answer chk:dsu-alpha
1. $A_0(3) = 4$ ve $A_1(3) = 7$ en çok 9'dur, $A_2(3) = 63$ değildir, bu yüzden düzey 1'dir. $A_1(7) = 15 > 9$ olduğundan yineleme 1'dir. Potansiyel $(4 - 1) \cdot 3 - 1 = 8$'dir.
2. $\alpha - \mathrm{level}(x) \geq 1$ verir, yani $\phi(x) \geq 0$ olur ve bir bulma işleminin istisnalarını $\alpha$ düzeyin her biri için bir düğümle sınırlar.
3. En az $10 - (3 + 2) = 5$.
:::

::: answer chk:dsu-lower-bounds
1. $p(x_0)$, $x_2$ olur ve $p(x_2)$, $x_4$ olur. $x_4$'ün ebeveyni köktür, bu yüzden aynı kalır.
2. Listeler kelime RAM üzerinde bir yapıdır ve hücre sorgusu modeli, böyle her yapının bellek erişimlerini sayar. Listelerin birleştirmeleri ucuz bulma işlemlerinin bedelini öder.
3. Hayır. Rankları tutan hücrelerin okunmasını sayar, ama karşılaştırmanın kendisi bedelsizdir.
:::

::: answer chk:dsu-applications
1. Birleştirmeler ve bulma işlemleri $O(m \, \alpha(n))$ tutar ve sıralamaya gerek yoktur.
2. 3'ün ziyareti önce biter, o sırada 1 bitmemiştir. 1'in ziyareti en son biter, o sırada 3 bitmiştir ve cevap $\mathrm{anc}(\mathrm{Find}(3)) = 1$'dir.
3. Bir geçiş, üst satırdaki bir noktayı alt satırdaki bir noktaya bağlar. Ek kümeler olmadan test, her adımdan sonra bu tür bütün çiftlerin köklerini karşılaştırırdı. Ek kümelerle bu, iki kökün tek bir karşılaştırmasıdır.
:::

## Alıştırmalar

::: solution exr:dsu-hand
İlk dört birleştirme, kökleri 1, 3, 5 ve 7 olan ve rankı 1 olan dört ağaç verir. $\mathrm{Union}(2, 4)$, 3'ü 1'in altına asar ve 1'in rankı 2 olur. $\mathrm{Union}(6, 8)$, 7'yi 5'in altına asar ve 5'in rankı 2 olur. $\mathrm{Union}(4, 8)$ önce 4'ün kökünü bulur, bu da sıkıştırmayla $p(4) = 1$ yapar, sonra 8'in kökünü bulur, bu da sıkıştırmayla $p(8) = 5$ yapar. Sonra 5, 1'in altına gider ve 1'in rankı 3 olur. Ormanda rankı 3 olan 1 kökü ve onun rankları 0, 1, 0 ve 2 olan 2, 3, 4 ve 5 çocukları vardır. 5 düğümünün çocukları, rankları 0, 1 ve 0 olan 6, 7 ve 8'dir. $\mathrm{Find}(6)$, $6, 5, 1$ yolunu tırmanır ve 6'yı 1'in çocuğu yapar.
:::

::: solution exr:dsu-log-star-values
Değerler 1, 2, 3, 3, 4, 4, 5, 5 ve 5'tir. Örneğin $65537 > t(4)$ olduğundan $\log^{*} 65537 = 5$ olur ve $10^{100}$ ile $2^{65536}$, $t(4)$ ile $t(5) = 2^{65536}$ arasındadır.
:::

::: solution exr:dsu-forest-ranks
Rankı 3 olan bir kök, rankı 2 olan iki kökün bağlanmasından gelir, bu yüzden en küçük ağaç, rankı 2 olan iki en küçük ağacın birleşimidir. Tümevarımla, rankı $r$ olan en küçük ağacın $2^r$ düğümü vardır. $r = 3$ için 8 düğümü vardır: rankı 3 olan bir, rankı 2 olan bir, rankı 1 olan iki ve rankı 0 olan dört düğüm. $8/2^r$ sınırları 8, 4, 2 ve 1'dir, bu yüzden 1, 2 ve 3 rankları sınırlara tam olarak ulaşır.
:::

::: solution exr:dsu-union-by-size
1. $\{1, 2\}$, $\{3, 4\}$ kümelerini ve sonra bu iki çifti birleştirin, bu 4 düğümlü, rankı 2 olan bir kök verir. 5'i 6, 7, 8 ve 9'un her biriyle birleştirin, bu 5 düğümlü, rankı 1 olan bir kök verir. İki kümenin birleştirilmesi, ranka göre birleştirmede rankı 2 olan kökü, büyüklüğe göre birleştirmede 5 düğümlü kümenin kökünü korur.
2. Sıkıştırmasız $F'$ ormanında bir düğüm alt ağacını yalnızca kök olduğu sürece değiştirir, bu yüzden $x$ kök değilken $h(x)$ sabit kalır. Sıkıştırmalı bir bulma işlemi $x$'i, onun $F'$ içindeki bir atasının çocuğu yapar ve yükseklikler $F'$ yolları boyunca kesin olarak artar, yani $h(x) < h(p(x))$ olur ve $h(p(x))$ hiç azalmaz. $x$ kök olmaktan çıktığında, $F'$ içindeki alt ağacı büyüklüğe göre birleştirmeyle kurulmuş, yüksekliği $h(x)$ olan bir ağaçtır, bu yüzden @prop:tree-union-size gereğince en az $2^{h(x)}$ düğümü vardır. Yükseklikleri eşit iki düğüm $F'$ içinde birbirinin atası değildir, bu yüzden alt ağaçları ayrıktır ve yüksekliği $r$ olan en çok $n/2^r$ düğüm vardır. @thm:dsu-log-star ispatı yalnızca bu olguları kullanır, bu yüzden rank yerine $h$ ile de geçerlidir.
:::

::: solution exr:dsu-log-path
Elemanları $0, \dots, n - 1$ diye numaralandırın. $j = 0, 1, \dots, k - 1$ turunda, $2^{j+1}$'in katı olan her $i$ için $\mathrm{Union}(i, i + 2^j)$ yapın. $j$ üzerinde tümevarımla, $j$ turu, kökleri $i$ ve $i + 2^j$ olan ve rankı $j$ olan iki ağacı birleştirir ve $i + 2^j$, $i$'nin altına gider. İkinci ağacın en derin düğümü olan $i + 2^{j+1} - 1$ elemanı $j + 1$ derinliğini alır. $k$ turdan sonra $n - 1$ düğümünün derinliği $k$ olur, bu yüzden ondan başlayan bir bulma işlemi $k + 1$ düğüm ziyaret eder. Sıkıştırma olmadan bu değişmez ve böyle $m$ bulma işlemi $m(k + 1) = \Theta(m \log n)$ tutar.
:::

::: solution exr:dsu-a2-closed
1. $A_2(0) = A_1(0) = 1$. $A_2(1) = A_1(A_1(1)) = A_1(3) = 7$. $A_2(2)$, $A_1$'i 2'ye üç kez uygular: 5, 11, 23. $A_2(3)$, onu 3'e dört kez uygular: 7, 15, 31, 63. Kapalı biçim $1$, $7$, $23$ ve $63$ verir.
2. $A_2(x) = 2^{x+1}(x + 1) - 1 \geq 2^{x+1} - 1 \geq 2^x$. $g(x) = 2^x$ olsun. $A_2 \geq g$ ve ikisi de arttığı için $j \geq 1$ için $A_3(j) = A_2^{(j+1)}(j) \geq g^{(j+1)}(j) \geq g^{(j+1)}(1) = t(j + 1)$.
:::

::: solution exr:dsu-alpha-small
1. @prop:dsu-ackermann-values gereğince $A_4(1) > 2^{2048} > 2^{266} > 10^{80}$, bu yüzden $k = 4$, @def:dsu-inverse-ackermann içindeki kümededir.
2. $A_2(1) = 7 \geq t(1)$. $k \geq 2$ için, @exr:dsu-a2-closed alıştırması ve @prop:dsu-ackermann-values önermesinin özellik 2'si ile $A_{k+1}(1) = A_k(A_k(1)) \geq A_2(A_k(1)) \geq 2^{A_k(1)} \geq 2^{t(k-1)} = t(k)$ olur. $n \geq 2$ ve $\ell = \log^{*} n \geq 1$ olsun. O zaman $A_{\ell+1}(1) \geq t(\ell) \geq n$, yani $\alpha(n) \le \ell + 1$.
:::

::: solution exr:dsu-rank-count-proof
$x$, $r$ rankını aldığında, rankı $r$ olan bir köktür, bu yüzden @prop:dsu-rank-properties gereğince kümesinin en az $2^r$ düğümü vardır. $x \neq y$ ikisinin de rankı $r$ olsun ve $x$ bunu önce almış olsun. $z$'nin hem $T_x$ içinde hem de $T_y$ içinde olduğunu varsayın. Kümeler yalnızca birleştirmelerle büyür, bu yüzden $y$, $r$ rankını aldığında $y$'nin kümesi $x$'in kümesinin tamamını, özellikle $x$'i içerir. O zaman $x$, $y$'nin ağacında kökünden başka bir düğümdür, bu yüzden özellik 1 gereğince $\mathrm{rank}(x) < \mathrm{rank}(y) = r$ olur. Ama ranklar hiç azalmaz, yani $\mathrm{rank}(x) \geq r$. Bu bir çelişkidir. Demek ki $T_x$ kümeleri ayrıktır ve bunlardan en çok $n/2^r$ tane vardır.
:::

::: solution exr:dsu-compression-only
1. Bir bulma yolu boyunca her hafif adım büyüklüğü en az iki katına çıkarır ve büyüklükler 1 ile $n$ arasındadır. Bu yüzden en çok $\log_2 n$ hafif adım vardır.
2. Bağlamalar bir kökü bir kökün altına asar ve sıkıştırma düğümleri yolun kökünün altına taşır. Bu yüzden kök olmayan bir $y$ düğümü altına hiç yeni düğüm almaz. $y$ kök olmamak üzere $x$'ten $y$'ye giden ağır bir adımda, sıkıştırma $x$'i ve alt ağacını kökün altına taşır. Böylece $y$, $\mathrm{size}(y)/2$'den çok düğüm kaybeder ve büyüklüğü yarısına ya da daha azına iner.
3. Her bulma işlemine kökünü, kökün çocuğunu ve hafif adımlarını yükleyin, bu en çok $\log_2 n + 2$ düğümdür. Yolun diğer her $x$ düğümünü ebeveyni $y$'ye yükleyin. Böyle her yükleme $\mathrm{size}(y)$'yi yarısına ya da daha azına indirir ve bu büyüklük en çok $n$'den başlar, bu yüzden $y$ en çok $\log_2 n$ yükleme alır. $n \le m$ ile toplam en çok $2m(\log_2 n + 2) + n \log_2 n = O(m \log n)$'dir.
:::

::: solution exr:dsu-halving-log-star
Yol yarılama, $x$'in ebeveynini büyükebeveynine, yani ebeveynin bir atasına çevirir. Bu yüzden @prop:dsu-rank-properties ve @lem:dsu-rank-count ispatları değişmeden geçerlidir. Bir bulma işlemi $v_0, v_1, \dots, v_t$ düğümlerini ziyaret eder, burada $v_t$ köktür ve $v_{i+1}$, $v_i$'nin yeni ebeveynidir. Bulma işlemine kökü, son $v_{t-1}$ düğümünü ve bloğu $v_{i+1}$'in bloğundan farklı olan her $v_i$'yi yükleyin. Ranklar ziyaret edilen düğümler boyunca artar, bu yüzden bulma işleminin en çok $\log^{*} n + 1$ yüklemesi vardır. Diğer her $v_i$'nin ebeveyni kök değildir. Yeni ebeveyni, yani eski büyükebeveyni, eski ebeveynden daha büyük bir ranka sahiptir ve $v_i$'nin bloğundadır. Böylece $v_i$'ye yapılan her yükleme, ebeveyninin rankını kendi bloğu içinde artırır. @thm:dsu-log-star ispatındaki gibi, düğümler toplamda en çok $n \log^{*} n$ yükleme alır ve $m$ işlem $O(m \log^{*} n)$ tutar.
:::

::: solution exr:dsu-lca-distance
$d(u)$, kökten $u$'ya giden yolun uzunluğu olsun. Ziyaret, $u$'nun her $v$ çocuğu için, Visit($v$)'den önce $d(v) = d(u) + w(uv)$ hesaplar. $u$ ile $v$ arasındaki uzaklık, en küçük ortak ata $w$ için $d(u) + d(v) - 2 d(w)$'dir, çünkü $u$'dan $v$'ye giden yol $w$'ya kadar çıkar ve yeniden iner. Bu yüzden @alg:dsu-offline-lca algoritmasının satır 8'i $d(u) + d(v) - 2 d(\mathrm{anc}(\mathrm{Find}(v)))$ cevabını verir ve bu @thm:dsu-lca gereğince doğrudur. Ziyaret ormanın dışında $O(n + q)$ tutar ve orman $O((n + q) \, \alpha(n))$ tutar. Her düğümde çift listesini her çiftin indisiyle birlikte saklayın ve $i$ indisli çiftin cevabını $i$ yuvasına yazın. $\{u, u\}$ çifti $u$'da iki kez listelenir ve ikisinde de $u$ bitmiştir, bu yüzden yuva aynı değeri iki kez alır. $u \neq v$ olan bir $\{u, v\}$ çifti değerini ikinci düğümünün ziyaretinin sonunda alır, birincisinde almaz, çünkü orada öbür düğüm bitmemiştir. Listede iki kez bulunan bir çiftin iki indisi ve iki yuvası vardır.
:::

::: solution exr:dsu-tarjan-ackermann
$A(1, 1) = 2$ ve $A(1, x) = A(0, A(1, x - 1)) = 2 A(1, x - 1)$, yani $A(1, x) = 2^x$. $A(2, 1) = 2 = t(1)$ ve $A(2, x) = A(1, A(2, x - 1)) = 2^{A(2, x - 1)}$, yani $A(2, x) = t(x)$. Sonra $A(3, 2) = A(2, A(3, 1)) = A(2, 2) = 4$, $A(3, 3) = A(2, 4) = 65536$ ve $A(3, 4) = A(2, 65536) = t(65536)$. Ayrıca $A(4, 2) = A(3, A(4, 1)) = A(3, 2) = 4$ ve $A(4, 3) = A(3, 4) = t(65536)$.
:::

::: solution exr:dsu-splitting
Yol bölme şöyle çalışır: $p(x) \neq x$ iken $y = p(x)$, sonra $p(x) = p(p(x))$, sonra $x = y$ olsun. Yolun her düğümü ziyaret edilir. Ebeveyni kök olmayan bir düğüm için $p(p(x)) \neq p(x)$ olur, yani ebeveyni değişir. Kökün çocuğu kökü korur ve kök kendini korur. Yeni bir ebeveyn eskisinin bir atasıdır, bu yüzden ranklarla ilgili özellikler geçerlidir. Bulma işlemine kökü, kökün çocuğunu ve ebeveyni başka bir blokta olan her düğümü yükleyin: en çok $\log^{*} n + 1$ yükleme. Diğer her $x$ düğümü yeni ebeveyn olarak büyükebeveynini alır, bu, eski ebeveynden daha büyük ranklıdır ve $x$'in bloğundadır. @thm:dsu-log-star ispatındaki gibi bu, düğümlere en çok $n \log^{*} n$ yükleme verir ve toplam $O(m \log^{*} n)$ olur.
:::

::: solution exr:dsu-blocks
1. @thm:dsu-log-star ispatındaki gibi, her bulma işlemine kökünü, kökün çocuğunu ve ebeveyni başka bir blokta olan her düğümü yükleyin. Bir yoldaki ranklar en çok $\log_2 n$'dir ve artar, bu yüzden her bulma işleminin en çok $J + 1$ yüklemesi vardır ve en çok $2m$ bulma işleminin en çok $2m(J + 1)$ yüklemesi vardır. 0 bloğundaki bir düğüm en çok $b_0$ yükleme alır. $j \geq 1$ için $j$ bloğundaki bir düğüm $b_j$'den az yükleme alır ve blok $\sum_{r > b_{j-1}} n/2^r = n / 2^{b_{j-1}}$'den az düğüm içerir. Bloklar üzerinden toplayın.
2. $b_0 = 1$ ve $b_j = 2^{b_{j-1}} = t(j)$ ile her $b_j / 2^{b_{j-1}}$ terimi 1'dir ve $J \le \log^{*} n$. Sınır $O(m \log^{*} n)$'dir. $b_j = 2^{2^j}$ ile terimler $1$, $1$ ve sonra $j \geq 3$ için $2^{2^j - 2^{2^{j-1}}} \le 2^{-j}$'dir, bu yüzden toplam en çok 5'tir. $\log_2 n$'ye kadar olan blokların sayısı en çok $\log_2 \log_2 \log_2 n + 2$'dir. Sınır $O(m \log \log \log n)$'dir.
3. O zaman $b_j / 2^{b_{j-1}}$ terimi $2^{2^{b_{j-1}} - b_{j-1}}$ olur, bu yüzden bir bloğun düğümlerine yapılan yüklemeler $n$'den çok daha fazladır. Kule, her bloğun düğümlerinin $O(n)$ yükleme aldığı en hızlı büyümedir ve daha yavaş büyüme daha çok blok verir.
:::

::: solution exr:dsu-ackermann-phi
$\varphi(a, b, 1) = \varphi(a, \varphi(a, b - 1, 1), 0) = a + \varphi(a, b - 1, 1)$ ve $\varphi(a, 0, 1) = 0$, yani $\varphi(a, b, 1) = ab$. Sonra $\varphi(a, b, 2) = a \, \varphi(a, b - 1, 2)$ ve $\varphi(a, 0, 2) = 1$, yani bu $a^b$'dir. Ve $\varphi(a, b, 3) = a^{\varphi(a, b - 1, 3)}$ ve $\varphi(a, 0, 3) = a$, yani $a$'nın $b + 1$ kopyasından oluşan bir kuledir. $a = 2$ için $\varphi(2, b, 3) = t(b + 1)$. Böylece $\varphi(2, 1, 4) = \varphi(2, \varphi(2, 0, 4), 3) = \varphi(2, 2, 3) = t(3) = 16$ ve $\varphi(2, 2, 4) = \varphi(2, 16, 3) = t(17)$.
:::

::: solution exr:dsu-top-down
1. $x$'in rankı $s$'den küçük olsun ve bulma işlemine yüklenmemiş olsun. O zaman ebeveyni kök değildir ve rankı $s$'den küçüktür. Sıkıştırma $x$'in ebeveyninin rankını artırır ve $x$ yükleme alırken bu rank $s$'den küçük kalır. Bu yüzden $x$ en çok $s$ yükleme alır.
2. @lem:dsu-rank-count gereğince rankı en az $s$ olan düğümlerin sayısı en çok $\sum_{r \geq s} n/2^r < n/2^{s-1}$'dir. Böyle bir düğüme yapılan her yükleme, en çok $R$ olan ebeveyninin rankını artırır, bu yüzden her biri en çok $R$ yükleme alır.
3. Bulma işlemleri en çok $3 \cdot 2m$ yükleme alır, düşük düğümler en çok $ns$, yüksek düğümler en çok $nR/2^{s-1} \le 2n$ yükleme alır, çünkü $2^{s-1} \geq R/2$. Toplam en çok $6m + n \lceil \log_2 R \rceil + 2n = O(m \log \log n)$'dir.
:::

::: solution exr:dsu-percolation-compute
Her $L$ için 1000 denemelik bir çalıştırma şu değerleri verdi:

| $L$ | ortalama | standart sapma |
|---:|---:|---:|
| 16 | 0.5885 | 0.0571 |
| 32 | 0.5942 | 0.0350 |
| 64 | 0.5923 | 0.0211 |
| 128 | 0.5930 | 0.0138 |

Ortalamalar $p_c \approx 0.5927$ değerinin yaklaşık 0.005 yakınındadır. 1000 denemenin ortalamasının standart hatası, sapmanın $\sqrt{1000} \approx 31.6$'ya bölünmesidir, bu yüzden $L \geq 32$ için farklar iki standart hata içindedir. $L$ iki katına çıkınca sapma yaklaşık 0.6 katına iner, bu yüzden daha büyük bir ızgara daha keskin bir eşik verir.
:::
