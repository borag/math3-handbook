---
title: Alıştırmalar
source: content/D12-algorithms/05-union-find/exercises.md
source_hash: "59555f91"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dsu-hand {level=1}
$\{1\}, \dots, \{8\}$ kümelerinden başlayın. @alg:dsu-union ile, @alg:dsu-find içindeki bulma işlemlerini kullanarak $\mathrm{Union}(1, 2)$, $\mathrm{Union}(3, 4)$, $\mathrm{Union}(5, 6)$, $\mathrm{Union}(7, 8)$, $\mathrm{Union}(2, 4)$, $\mathrm{Union}(6, 8)$ ve $\mathrm{Union}(4, 8)$ işlemlerini yapın. Son birleştirmeden sonra ormanı ranklarıyla birlikte çizin. Sonra $\mathrm{Find}(6)$ işlemini yapın ve ormanı yeniden çizin.
:::

::: exercise exr:dsu-log-star-values {level=1}
$x = 2, 4, 5, 16, 17, 65536, 65537, 10^{100}$ ve $2^{65536}$ için $\log^{*} x$ değerini hesaplayın.
:::

::: exercise exr:dsu-forest-ranks {level=1}
Yol sıkıştırma olmadan ranka göre birleştirme, kökünün rankı 3 olan bir ağaç kurar. Böyle bir ağacı en az sayıda düğümle çizin ve her düğümün içine rankını yazın. Her rankta kaç düğümü var? Sayıları $n = 8$ için @lem:dsu-rank-count ile karşılaştırın.
:::

::: exercise exr:dsu-union-by-size {level=2}
Büyüklüğe göre birleştirme, @alg:union-find içindeki gibi, küçük kümenin kökünü öbür kökün çocuğu yapar.

1. Büyüklüğe göre birleştirmenin ve ranka göre birleştirmenin farklı kökler seçtiği bir birleştirme dizisi verin.
2. Yol sıkıştırmalı büyüklüğe göre birleştirmede, $h(x)$ aynı bağlamaların sıkıştırma olmadan kurduğu ormanda $x$'in yüksekliği olsun. $h$'nin @prop:dsu-rank-properties önermesindeki özellik 1 ve 2'ye sahip olduğunu ve @lem:dsu-rank-count sonucunu sağladığını gösterin. @thm:dsu-log-star sonucunun büyüklüğe göre birleştirme için de geçerli olduğunu sonuçlandırın.
:::

::: exercise exr:dsu-log-path {level=2}
$n = 2^k$ olsun. Yol sıkıştırma olmadan ranka göre yapılan $n - 1$ birleştirmeden sonra bir bulma işleminin $k + 1$ düğüm ziyaret ettiği bir dizi verin. Yol sıkıştırma olmadan $n - 1$ birleştirmenin ve $m$ bulma işleminin $\Theta(m \log n)$ adıma mal olabileceğini sonuçlandırın.
:::

::: exercise exr:dsu-a2-closed {level=2}
1. $A_1$ işlemini $j$ sayısına tam $j + 1$ kez uygulayarak $j = 0, 1, 2, 3$ için $A_2(j)$ değerini hesaplayın ve değerleri @prop:dsu-ackermann-values içindeki kapalı biçimle kontrol edin.
2. Her $x$ için $A_2(x) \geq 2^x$ olduğunu ve $j \geq 1$ için $A_3(j) \geq t(j + 1)$ olduğunu gösterin.
:::

::: exercise exr:dsu-alpha-small {level=2}
1. $10^{80} < 2^{266}$ eşitsizliğinden yararlanarak, $10^{616}$ sınırını kullanmadan $n \le 10^{80}$ için $\alpha(n) \le 4$ olduğunu gösterin.
2. $k \geq 2$ için $A_k(1) \geq t(k - 1)$ olduğunu gösterin ve $n \geq 2$ için $\alpha(n) \le \log^{*} n + 1$ olduğunu sonuçlandırın.
:::

::: exercise exr:dsu-rank-count-proof {level=3}
@lem:dsu-rank-count sonucunu $F'$ ormanı olmadan yeniden ispatlayın. Rankı $r$ olan bir $x$ düğümü için $T_x$, $x$'in rankı $r$ olduğu anda $x$'in kümesi olsun. $|T_x| \geq 2^r$ olduğunu ve rankı $r$ olan iki farklı $x$ ve $y$ düğümü için $T_x$ ile $T_y$'nin ayrık olduğunu gösterin.
:::

::: exercise exr:dsu-compression-only {level=3}
Yol sıkıştırmayı kullanın ve kökleri rank kullanmadan herhangi bir biçimde bağlayın. $\mathrm{size}(x)$, $x$'in alt ağacındaki düğüm sayısı olsun. Bir bulma yolunda $x$'ten ebeveyni $y$'ye atılan bir adıma, $\mathrm{size}(y) \geq 2 \, \mathrm{size}(x)$ ise hafif, değilse ağır adım deyin.

1. Bir bulma yolunda en çok $\log_2 n$ hafif adım olduğunu gösterin.
2. $y$ kök olmadığı sürece $\mathrm{size}(y)$ değerinin hiç büyümediğini ve $y$ kök değilken $x$'ten $y$'ye atılan bir ağır adımın $\mathrm{size}(y)$ değerini en az yarıya indirdiğini gösterin.
3. $m$ işlemin $O(m \log n)$ adıma mal olduğunu sonuçlandırın.
:::

::: exercise exr:dsu-halving-log-star {level=3}
Ranka göre birleştirmeyi ve yol yarılamayı (@alg:dsu-halving) kullanın. @prop:dsu-rank-properties ve @lem:dsu-rank-count sonuçlarının hâlâ geçerli olduğunu ve $m$ işlemin $O(m \log^{*} n)$ adıma mal olduğunu gösterin. @thm:dsu-log-star ispatındaki gibi, ziyaret edilen her düğümü bulma işlemine ya da düğümün kendisine yükleyin.
:::

::: exercise exr:dsu-lca-distance {level=3}
Köklü bir ağacın her ayrıtının uzunluğu pozitiftir. Ağacı bir kez dolaşarak, $q$ çiftin her birinin iki düğümü arasındaki ağaç uzaklığını $O((n + q) \, \alpha(n))$ adımda nasıl hesaplayacağınızı gösterin. Çiftin iki düğümü eşit olduğunda ya da çift listede iki kez geçtiğinde de her çiftin tek bir cevap aldığını ispatlayın.
:::

::: exercise exr:dsu-tarjan-ackermann {level=4 source=tarjan1975}
Tarjan'ın 1975 tarihli makalesi şu türden iki argümanlı bir fonksiyon kullanır [@tarjan1975]: $A(0, x) = 2x$, $A(i, 0) = 0$ ve $i \geq 1$ için $A(i, 1) = 2$, ayrıca $i \geq 1$ ve $x \geq 2$ için $A(i, x) = A(i - 1, A(i, x - 1))$. $x \geq 1$ için $A(1, x) = 2^x$ ve $A(2, x) = t(x)$ olduğunu gösterin. $x = 2, 3, 4$ için $A(3, x)$ değerini, ayrıca $A(4, 2)$ ve $A(4, 3)$ değerlerini hesaplayın.
:::

::: exercise exr:dsu-splitting {level=4 source=tarjan1984}
Tarjan ve van Leeuwen yol bölmeyi de analiz ettiler [@tarjan1984]. Yol bölmeli bulma işlemini @alg:dsu-halving biçiminde yazın. Bu işlemin, kök ve onun çocuğu dışında yoldaki her düğümün ebeveynini değiştirdiğini gösterin. Yol bölmeli ranka göre birleştirmenin $m$ işlem için $O(m \log^{*} n)$ adıma mal olduğunu ispatlayın.
:::

::: exercise exr:dsu-blocks {level=4 source=hopcroft1973b}
Hopcroft ve Ullman'ın ispatı [@hopcroft1973b] başka bloklarla çalışır. $1 \le b_0 < b_1 < \dots$ tam sayılarını alın; 0 numaralı blok 0'dan $b_0$'a kadar olan ranklar, $j \geq 1$ için $j$ numaralı blok ise $b_{j-1} + 1$'den $b_j$'ye kadar olan ranklar olsun.

1. $J$, en çok $\log_2 n$ olan bir rank içeren blokların sayısı olsun. $m$ işlemin bulma yollarında en çok $2m(J + 1) + n (b_0 + \sum_{j \geq 1} b_j / 2^{b_{j-1}})$ düğüm ziyaret ettiğini gösterin.
2. $b_j = t(j)$ kulesinin @thm:dsu-log-star sonucunu verdiğini ve $b_j = 2^{2^j}$ seçiminin $O(m \log \log \log n)$ verdiğini gösterin.
3. $b_j = 2^{2^{b_{j-1}}}$ gibi kuleden daha hızlı büyüyen blokların bu ispatta neden daha iyi bir sınır vermediğini açıklayın.
:::

::: exercise exr:dsu-ackermann-phi {level=4 source=ackermann1928}
Ackermann'ın 1928 tarihli fonksiyonu üç argümanlıdır [@ackermann1928]: $\varphi(a, b, 0) = a + b$, $\varphi(a, 0, 1) = 0$, $\varphi(a, 0, 2) = 1$, $n \geq 3$ için $\varphi(a, 0, n) = a$ ve $b \geq 1$ için $\varphi(a, b, n + 1) = \varphi(a, \varphi(a, b - 1, n + 1), n)$. $\varphi(a, b, 1) = ab$ ve $\varphi(a, b, 2) = a^b$ olduğunu, $\varphi(a, b, 3)$ değerinin $a$'nın $b + 1$ kopyasından oluşan bir kule olduğunu gösterin. $\varphi(2, 1, 4)$ değerini hesaplayın ve $\varphi(2, 2, 4) = t(17)$ olduğunu gösterin.
:::

::: exercise exr:dsu-top-down {level=4 source=seidel2005}
Seidel ve Sharir rankları düşük ve yüksek olmak üzere iki parçaya ayırdı [@seidel2005]. Ranka göre birleştirmeyi ve yol sıkıştırmayı kullanın, $n \geq 4$ için $R = \lfloor \log_2 n \rfloor$ olsun ve rankları $s = \lceil \log_2 R \rceil$ noktasında ayırın.

1. Her bulma işlemine kökünü, kökünün çocuğunu ve rankı $s$'den küçük olan son düğümünü yükleyin. Rankı $s$'den küçük olan her öbür düğümün toplamda en çok $s$ kez yüklendiğini gösterin.
2. Rankı en az $s$ olan düğümlerin sayısının en çok $n / 2^{s-1}$ olduğunu ve her birinin en çok $R$ kez yüklendiğini gösterin.
3. $m$ işlemin $O(m \log \log n)$ adıma mal olduğunu sonuçlandırın. Seidel ve Sharir böyle ayırmaları parçalara yeniden uygular ve böylece $O(m \, \alpha(n))$ sınırına ulaşır.
:::

::: exercise exr:dsu-percolation-compute {level=2 compute=true}
examples/D12/unionfind içindeki `Threshold` fonksiyonunu kullanarak $L = 16$, $32$, $64$ ve $128$ için ilk geçişteki oranın 1000 çalıştırma üzerinden ortalamasını ve standart sapmasını hesaplayın. Ortalamaları $p_c \approx 0.59274621$ ile karşılaştırın. $L$ iki katına çıktığında sapma nasıl değişir?
:::
