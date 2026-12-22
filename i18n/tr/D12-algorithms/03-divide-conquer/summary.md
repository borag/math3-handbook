---
title: Özet
source: content/D12-algorithms/03-divide-conquer/summary.md
source_hash: "a1aef10e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir özyineleme ağacında her çağrı için bir düğüm vardır ve bir indirgeme bağıntısının maliyeti, düzeylerinin toplamıdır (@def:dac-recursion-tree). Birleştirmeli sıralama bir dizinin inversiyonlarını $O(n \log n)$ adımda sayar (@prop:dac-inversions).
- Düzlemdeki $n$ noktanın en yakın çifti $O(n \log n)$ adım alır (@thm:dac-closest-pair). Birleştirme adımı, genişliği $2\delta$ olan şeridin her noktasını en çok yedi başka noktayla karşılaştırır (@prop:dac-strip).
- $\sum_i a_i b_i^p = 1$ olsun. $g$ polinom büyümeye sahipse $T(x) = \sum_i a_i T(b_i x) + g(x)$ bağıntısı $T(x) = \Theta(x^p (1 + \int_1^x g(u) u^{-p-1} \, du))$ sonucunu verir (@thm:dac-akra-bazzi). Ortancaların ortancası $\Theta(n)$ adım alır ve ana teorem, yalnızca bir parçanın olduğu durumdur.
- Karatsuba'nın yöntemi $n = 2^k$ için $3^k = n^{\log_2 3}$ basamak çarpımı yapar (@thm:dac-karatsuba). Toom'un yöntemi $n^{\log_3 5}$ değerine ulaşır ve dönüşüm $O(n \log n)$ bit işlemine götürür.
- Derecesi $n$'den küçük bir polinom, $n$ noktadaki değerleriyle belirlenir (@prop:dac-interpolation) ve değerler üzerinden çarpım $O(n)$ maliyetlidir.
- $n$. dereceden birim köklerin kareleri, $(n/2)$. dereceden köklerdir (@lem:dac-halving). Hızlı Fourier dönüşümü, dönüşümü $O(n \log n)$ işlemde hesaplar (@thm:dac-fft), tersi $\omega^{-1}$ ile yapılan bir dönüşümdür (@prop:dac-inverse-transform) ve böylece polinomlar $O(n \log n)$ işlemde çarpılır (@thm:dac-convolution). $998\,244\,353$ modülünde ve 3 kökü ile aynı algoritma kesin çarpım yapar.
