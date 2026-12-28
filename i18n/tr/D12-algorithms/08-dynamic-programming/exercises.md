---
title: Alıştırmalar
source: content/D12-algorithms/08-dynamic-programming/exercises.md
source_hash: "a7e2f78f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dyp-lcs-hand {level=1}
@thm:dyp-lcs içindeki $c(i, j)$ tablosunu $x = \text{STONE}$ ve $y = \text{LONGEST}$ için doldurun. Köşeden geriye yürüyerek bir en uzun ortak alt dizi bulun. Bu dizi tek midir?
:::

::: exercise exr:dyp-knapsack-hand {level=1}
@thm:dyp-knapsack içindeki tabloyu 7 kapasitesi ve (ağırlık, değer) olarak yazılmış $(3, 4)$, $(4, 5)$, $(2, 3)$, $(1, 1)$ öğeleri için doldurun. @alg:dyp-knapsack içindeki geriye yürüyüşle en iyi bir küme bulun.
:::

::: exercise exr:dyp-edit-hand {level=1}
$d(\text{intention}, \text{execution})$ değerini @alg:dyp-edit-distance ile hesaplayın ve optimal bir hizalama yazın.
:::

::: exercise exr:dyp-stairs {level=2}
Bir çocuk $n$ basamaklı bir merdiveni her seferinde bir ya da iki basamak çıkarak tırmanıyor. Yol sayısının $F_{n+1}$ Fibonacci sayısı olduğunu gösterin. Çocuk her seferinde üç basamak da çıkabiliyorsa kaç yol vardır? $n \le 10$ için tabloyu verin.
:::

::: exercise exr:dyp-rod-cutting {level=2}
Uzunluğu $n$ olan bir çubuk, uzunlukları tam sayı olan parçalara kesilebilir ve uzunluğu $i$ olan bir parça $p_i$ fiyatına satılır. En iyi gelir $r_n$ için bir indirgeme bağıntısı yazın ve bunun $O(n^2)$ adım aldığını gösterin. $1, 5, 8, 9, 10, 17, 17, 20$ fiyatları için $r_1, \dots, r_8$ değerlerini hesaplayın.
:::

::: exercise exr:dyp-palindrome {level=2}
Palindrom, iki uçtan da aynı okunan kelimedir. $x_i \cdots x_j$ aralıkları üzerinde, $x$'in palindrom olan bir en uzun alt dizisini $O(n^2)$ adımda bulan bir dinamik program verin. Bunu “character” kelimesine uygulayın. Yanıtın $\operatorname{lcs}(x, x^R)$ değerine eşit olduğunu gösterin. Burada $x^R$, $x$'in tersten yazılmış hâlidir.
:::

::: exercise exr:dyp-coin-change {level=2}
$c_1, \dots, c_k$ değerli madenî paralar için, her biri istenen sayıda olmak üzere, $W$ tutarını tam ödeyen en az para sayısına $N(W)$ deyin. $N(W)$ için $O(kW)$ adım alan bir indirgeme bağıntısı verin. @sec:grd-failures içindeki $1, 3, 4$ madenî paraları için $N(6)$ değerini hesaplayın. Ayrıca paraların sırasının önemli olmadığı durumda $W$ tutarını ödemenin yollarını sayın.
:::

::: exercise exr:dyp-path-independent {level=2}
1. $n$ köşeli bir yol çizgesinin bir bağımsız kümesinin alabileceği en büyük eleman sayısını bulun.
2. Bir yol çizgesinin $1, \dots, n$ köşelerinin $w_i \ge 0$ ağırlıkları var. $1, \dots, j$ köşeleri arasındaki bir bağımsız kümenin en büyük ağırlığı $M_j$ için $M_j = \max(M_{j-1}, w_j + M_{j-2})$ olduğunu gösterin.
3. Tek numaralı köşelerin ya da çift numaralı köşelerin kümesinin optimal olmayabileceğini bir örnekle gösterin.
4. @prop:dyp-tree-independent önermesini, bir ağacın en küçük bir köşe örtüsünü bulacak biçimde genişletin.
:::

::: exercise exr:dyp-longest-path {level=2}
$a, b, c, d$ dört köşeli döngü çizgesinde, $a$'dan $b$'ye ve $a$'dan $d$'ye birer en uzun basit yol bulun. En uzun basit bir yolun bir parçasının en uzun basit yol olmak zorunda olmadığını ve iki en uzun basit yolun birleşip basit bir yol oluşturmak zorunda olmadığını gösterin. Bu, @prop:dyp-optimality içindeki gibi uç köşelerle indislenen bir tablo için ne anlama gelir?
:::

::: exercise exr:dyp-bst-weights {level=3}
Knuth'un probleminde, başarısız aramaların da ağırlıkları vardır. $i, \dots, j$ anahtarları üzerindeki bir ikili arama ağacına, $i - 1, \dots, j$ olarak numaralanmış $j - i + 2$ boş yerini yaprak olarak ekleyin. Burada $t$ yaprağı, $t$ ve $t + 1$ anahtarları arasındaki değerleri temsil eder. Böyle bir değer için başarısız bir arama $\operatorname{depth}(\text{yaprak } t) - 1$ karşılaştırma yapar. Yapraklar için $q_{i-1}, \dots, q_j \ge 0$ ağırlıkları verildiğinde maliyet $\sum_k p_k \operatorname{depth}(k) + \sum_t q_t (\operatorname{depth}(\text{yaprak } t) - 1)$ olsun. @thm:dyp-optimal-bst teoreminin benzerini $w(i, j) = q_{i-1} + p_i + q_i + \dots + p_j + q_j$ ve $e(i, i - 1) = 0$ ile ispatlayın.
:::

::: exercise exr:dyp-hirschberg {level=3}
$m \ge 2$ ve $h = \lfloor m/2 \rfloor$ olsun. $c^{+}(j) = \operatorname{lcs}(x_{\le h}, y_{\le j})$ olsun ve $c^{-}(j)$, $x_{h+1} \cdots x_m$ ile $y_{j+1} \cdots y_n$ kelimelerinin lcs değeri olsun.

1. $\operatorname{lcs}(x, y) = \max_{0 \le j \le n} \bigl(c^{+}(j) + c^{-}(j)\bigr)$ olduğunu gösterin.
2. İki satırın hesabının $O(mn)$ adım aldığını ve $O(n)$ bellek kullandığını gösterin.
3. En iyi $j$ noktasında bölüp iki yarı üzerinde özyineleme uygulayın ve toplam sürenin en çok $mn$'nin bir sabit katı olduğunu, belleğin ise $O(m + n)$ kaldığını gösterin [@hirschberg1975].
:::

::: exercise exr:dyp-lis-fast {level=3}
@alg:dyp-lis algoritmasını, yalnızca uzunluğu değil, bir en uzun artan alt diziyi de verecek biçimde genişletin. Her $a_j$ için, $a_j$ değeri $T[k]$ içine girdiği anda $T[k - 1]$ elemanının indisini saklayın. Sürenin $O(n \log n)$ kaldığını ve $T[L]$'den başlayarak bu indisleri geriye izlemenin $L$ uzunluğunda artan bir alt dizi verdiğini gösterin.
:::

::: exercise exr:dyp-tsp-table {level=3}
1. @thm:dyp-held-karp içindeki tablonun $(n - 1) 2^{n-2}$ durumu olduğunu gösterin.
2. Eleman başına 8 bayt ile $n = 30$ için ne kadar bellek gerekir?
3. Her durum için en iyi $i$ değerini saklayın ve en iyi turu $O(n)$ adımda nasıl bulacağınızı gösterin.
4. $n = 10, 20, 30$ için $2^n n^2$ ile $(n-1)!$ değerlerini karşılaştırın.
:::

::: exercise exr:dyp-subset-sum-pseudo {level=3}
1. Alt küme toplamı tablosunun $O(nt)$ adım aldığını gösterin.
2. $i = 1, \dots, n$ için $a_i = 2^{i-1}$ sayıları ve $t = 2^n - 1$ hedefi için girdinin $O(n^2)$ bit olduğunu, tablonun ise $n 2^n$ elemanı olduğunu gösterin.
3. Alt küme toplamının, bütün sayılar en çok $n^3$ ise polinom zamanda çözülebileceğini, sayılar birli düzende yazılıyorsa da polinom zamanda çözülebileceğini gösterin.
4. Tablonun neden alt küme toplamının P içinde olduğunu göstermediğini açıklayın.
:::

::: exercise exr:dyp-bellman-paper {level=4 source=bellman1954}
Bellman'ın derlemesi [@bellman1954], her biri bir sistemin durumunu değiştiren bir dizi kararın alındığı süreçleri ele alır. Böyle bir süreç için onun çıkardığı bir fonksiyonel denklemi bulun ve durumunu ile kararını adlandırın. Sonra @thm:dyp-knapsack teoremini, kalan kapasiteyi durum alarak aynı biçimde yazın.
:::

::: exercise exr:dyp-wagner-paper {level=4 source=wagner1974}
Wagner ve Fischer [@wagner1974], bir harfin her ekleme, silme ve değiştirme işlemi için ayrı bir maliyet tanımlamaya izin verir ve iki kelime arasında bir iz tanımlar. En iyi düzenleme dizisinin maliyetinin en iyi izin maliyetine eşit olduğunu nasıl ispatladıklarını okuyun. Sonra @thm:dyp-edit-distance teoremini bu maliyetlere genişletin ve ispatlarının kullandığı maliyet koşullarını belirtin.
:::

::: exercise exr:dyp-needleman-paper {level=4 source=needleman1970}
Needleman ve Wunsch [@needleman1970], iki proteini amino asit çiftlerinin bir matrisiyle karşılaştırır. Yöntemlerini okuyun ve @thm:dyp-lcs gibi bir indirgeme bağıntısı olarak yazın. Eşleşme için 1, eşleşmeme için 0 puan verilirse ve boşluk için ceza yoksa yöntemin $\operatorname{lcs}(x, y)$ değerini hesapladığını gösterin.
:::

::: exercise exr:dyp-held-karp-paper {level=4 source=held1962}
Held ve Karp [@held1962] ile Bellman [@bellman1962], @thm:dyp-held-karp içindeki tabloyu aşağı yukarı aynı zamanda buldu. İki makaleyi de okuyun. İndirgeme bağıntısını her birinin gösterimiyle yazın ve her makalenin, tablonun çözebildiği problemlerin büyüklüğü hakkında ne bildirdiğini söyleyin.
:::

::: exercise exr:dyp-knuth-paper {level=4 source=knuth1971}
Knuth [@knuth1971], optimal ağaçların köklerinin $\rho(i, j - 1) \le \rho(i, j) \le \rho(i + 1, j)$ olacak biçimde seçilebileceğini ispatlar. İspatı okuyun. Sonra bu sınırlarla, bir $\ell = j - i + 1$ uzunluğu için işin $\sum_i \bigl(\rho(i + 1, j) - \rho(i, j - 1) + 1\bigr)$ olduğunu, bunun teleskopik toplamla $O(n)$ olduğunu ve böylece tablonun $O(n^2)$ adım aldığını gösterin.
:::

::: exercise exr:dyp-edit-compute {level=2 compute=true}
a ile z arasındaki harflerle, uzunlukları 5 ile 12 arasında olan 1000 rastgele kelime üretin. Bütün çiftlerin düzenleme uzaklığını `EditDistance` ile hesaplayın ve süreyi ölçün. Uzunluklar iki katına çıkınca süre nasıl değişir? Her uzaklığın ne sıklıkta görüldüğünü gösteren bir tablo yapın ve uzaklığı 1 ya da 2 olan çiftleri bulun.
:::
