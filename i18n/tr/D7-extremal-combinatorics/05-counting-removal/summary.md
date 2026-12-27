---
title: Özet
source: content/D7-extremal-combinatorics/05-counting-removal/summary.md
source_hash: "d8dfb8bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Hiçbir 6 noktası üçlülerinden 3 tanesini içermeyen bir üçlü kümesi, $\frac{n}{4}$ üçlü farkıyla, doğrusaldır. Üçlüleri, her ayrıtı tek bir üçgende bulunan bir çizgenin üçgenleridir (@lem:rmvl-linear ve @prop:rmvl-triangles).
- $m$ bir tek sayı olmak üzere, $m$ modülüne göre kalanlardan oluşan ve aritmetik dizi oluşturan üç terim içermeyen bir $A$ kümesi, $3m$ nokta üzerinde böyle $m \lvert A \rvert$ üçlü verir (@prop:rmvl-construction).
- Yoğunlukları en az $2 \varepsilon$ olan üç düzenli ikili birçok üçgen içerir; $\varepsilon$ yoğunluklara kıyasla küçükse bu sayı rastgele bir çizgedeki sayıya neredeyse eşittir (@lem:rmvl-triangle-counting). Genel bir $H$ çizgesi için sayı, rastgele durumdaki sayıdan en çok bütün sıralı çokluların sayısının $\varepsilon \, e(H)$ katı kadar farklıdır (@thm:rmvl-counting).
- $\varepsilon$, $d^{\Delta(H)}$ ile kıyaslandığında küçükse düzenli ikililer $H$'nin bir kopyasını içerir ve bu, büyük $H$ için de geçerlidir (@lem:rmvl-embedding).
- $H$'nin en çok $\delta n^h$ kopyasını içeren bir çizge, en çok $\varepsilon n^2$ ayrıt silinerek $H$ içermeyen bir çizgeye dönüştürülebilir (üçgenler için @thm:rmvl-triangle-removal, bütün $H$ için @thm:rmvl-graph-removal). $\delta$ sayısı $\varepsilon$'un bir kuvveti olamaz (@ex:rmvl-power).
- $f(n; 6, 3) = o(n^2)$ olur (@thm:rmvl-ruzsa-szemeredi), ama Behrend'in kümeleri her $\gamma > 0$ ve bütün büyük $n$ için $n^{2 - \gamma}$ sayısından fazla üçlü verir (@prop:rmvl-lower).
- Izgaranın yoğun alt kümeleri köşe içerir (@thm:rmvl-corners) ve bu, Roth teoremini verir: $r_3(n) = o(n)$ (@cor:rmvl-roth).
- $\chi(H) = r + 1$ olmak üzere, ayrıt sayısı $t_r(n)$ sayısına yakın olan ve $H$ içermeyen bir çizge $T_r(n)$ çizgesine yakındır (@thm:rmvl-stability).
- $\operatorname{ex}(n, H) = t_r(n)$ eşitliği bütün büyük $n$ için ancak ve ancak $H$'nin kritik bir ayrıtı varsa geçerlidir (@thm:rmvl-critical). Tek döngüler ve çemberi tek uzunlukta olan tekerlekler buna örnektir.
- Sabit sayıda rastgele köşe, üçgen içermeyen çizgeleri üçgen içermeyen olmaktan $\varepsilon$-uzak çizgelerden ayırır (@thm:rmvl-tester). Ayrıt sayısı da test edilebilir, ama yalnızca iki yönlü hatayla (@prop:rmvl-sample ve @exr:rmvl-edge-test).
- Daha küçük değerleri kullanan bir arama, $n \le 24$ için $r_3(n)$ değerini bulur; örneğin $r_3(9) = 5$ ve $r_3(24) = 10$ (@alg:rmvl-progression-free).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f(n; v, e)$ | $n$ nokta üzerinde, en çok $v$ noktalı hiçbir küme üçlülerden $e$ tanesini içermeyecek biçimde alınabilen en büyük üçlü sayısı | @sec:rmvl-opening |
| $G_S$ | $S$'nin üçlülerinin çizgesi | @sec:rmvl-opening |
| $r_3(n)$ | $\{1, \dots, n\}$ kümesinin, aritmetik dizi oluşturan üç terim içermeyen en büyük alt kümesinin büyüklüğü | @sec:rmvl-ruzsa-szemeredi |
| $[n]^2$ | $1 \le x, y \le n$ olmak üzere $(x, y)$ noktalarının ızgarası | @sec:rmvl-corners |
| $K_r^+(t)$ | bir parçasının içine bir ayrıt daha eklenmiş $K_r(t)$ çizgesi | @sec:rmvl-critical |
