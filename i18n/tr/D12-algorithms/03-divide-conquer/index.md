---
title: Böl ve yönet
source: content/D12-algorithms/03-divide-conquer/index.md
source_hash: "e41109f6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n$ basamaklı iki sayıyı, her birini iki yarıya bölerek çarpın. Okul yöntemi yarıların dört çarpımını ister, Karatsuba yöntemi ise yalnızca üçünü. @fig:dac-opening, bir çarpımın tasarruf edilmesinin birçok çağrı düzeyinde ne yaptığını gösteriyor. $n$ basamaklı her çağrı, $n/2$ basamaklı üç çağrı yapar ve yaklaşık $n$ adım daha atar. Bir düzeyin işi, üstündeki düzeyin işinin $\frac32$ katıdır, bu yüzden son düzey baskındır. $n = 2^k$ için bu düzeyde $3^k$ çağrı vardır ve $3^k = n^{\log_2 3} \approx n^{1.585}$.

::: figure fig:dac-opening {fig=d12-dac-opening width=0.9}
$T(1) = 1$ iken $T(n) = 3T(n/2) + n$ özyineleme ağacı. Her kutu bir çağrının büyüklüğünü tutar ve sağdaki sütun her düzeyin işini verir. İş, bir düzeyden sonrakine $\frac32$ çarpanıyla büyür ve $3^k = n^{\log_2 3}$ yaprak, $T(2^k) = 3^{k+1} - 2^{k+1}$ toplamına baskın gelir.
:::

D1, böl ve yönet yaklaşımıyla birleştirmeli sıralama üzerinden tanışmış ve $T(n) = aT(n/b) + cn^d$ indirgeme bağıntısını ana teoremle çözmüştü. Bu bölüm iki yönde daha ileri gider. Önce, parçaları farklı büyüklüklerde olan indirgeme bağıntılarını çözer. Örnek olarak Bölüm 2'deki ortancaların ortancası için $T(n) = T(n/5) + T(7n/10) + n$ verilebilir. Akra-Bazzi teoremi, bu türden bütün bağıntıların büyüme mertebesini tek bir integralle verir. Sonra hızlı çarpma yapar. Karatsuba yöntemi tam sayıları $\Theta(n^{\log_2 3})$ basamak çarpımıyla çarpar. Hızlı Fourier dönüşümü bir polinomu $n$. dereceden birim köklerde $O(n \log n)$ işlemle hesaplar ve böylece polinomları ve tam sayıları $O(n \log n)$ işlemle çarpar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir indirgeme bağıntısının özyineleme ağacını çizmek, maliyetini düzeylerinin toplamlarından okumak ve birleştirmeli sıralamayla inversiyonları saymak;
- düzlemdeki $n$ noktanın en yakın çiftini $O(n \log n)$ adımda bulmak ve şeritteki yedi nokta sınırını ispatlamak;
- parçaları farklı büyüklüklerde olan indirgeme bağıntılarını Akra-Bazzi teoremiyle çözmek ve bölmeler kesin olduğunda teoremi ispatlamak;
- tam sayıları Karatsuba yöntemiyle çarpmak ve basamak çarpımlarını saymak;
- polinomları değerleriyle çarpmak, hızlı Fourier dönüşümünü ve tersini hesaplamak ve 998 244 353 asal modülünde kesin çarpma yapmak.

## Ön koşullar

D1'in Bölüm 16'sından [[running-time|çalışma süresi]], [[big-theta-notation|$\Theta$ gösterimi]], birleştirmeli sıralama (@alg:merge-sort) ve ana teorem (@thm:master-theorem) gerekir. F1'in Bölüm 7'sinden [[strong-induction|güçlü tümevarım]] gerekir. N1'den [[riemann-integral|Riemann integrali]] ve [[geometric-series|geometrik seri]] gerekir. Okuldan karmaşık sayılar, S23'ün Bölüm 10'undaki birim kökler ve ilkel birim kökler ile polinomlar gerekir. Bölüm 1'den kelime RAM'i (@def:amz-word-ram), Bölüm 2'den dizinin inversiyonları (@def:srt-inversion) ve ortancaların ortancası (@alg:srt-select) gerekir.
