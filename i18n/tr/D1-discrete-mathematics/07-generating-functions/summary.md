---
title: Özet
source: content/D1-discrete-mathematics/07-generating-functions/summary.md
source_hash: "6403a50b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $A(x) = \sum a_n x^n$ formal kuvvet serisi, toplam ve çarpım için polinomların kurallarına uyan bir dizidir (@def:formal-power-series). Çarpım, $c_n = \sum_k a_k b_{n-k}$ konvolüsyonudur (@prop:convolution-product). Bir dizinin sıradan üreteç fonksiyonu, o dizinin serisidir (@def:ordinary-generating-function) ve $[x^n] A(x)$, serinin $x^n$ katsayısıdır.
- Bir serinin tersi, ancak ve ancak sabit terimi 0 değilse vardır (@prop:gf-inverse). Geometrik seri $\frac{1}{1 - x} = \sum x^n$ eşitliğini verir (@thm:geometric-series-formal) ve $\frac{1}{(1 - cx)^k}$ serisinin katsayıları $\binom{n + k - 1}{k - 1} c^n$ olur (@prop:gf-negative-powers). Yerine yalnızca sabit terimi 0 olan bir seri koyun (@pit:gf-substitute).
- Bir dizi, ancak ve ancak serisi $Q(x) = 1 - c_1 x - \dots - c_k x^k$ olmak üzere $P(x)/Q(x)$ biçimindeyse sabit katsayılı bir doğrusal indirgeme bağıntısını sağlar (@thm:gf-rational). Sonra basit kesirlere ayırma $a_n$ değerini verir (@rem:gf-partial-fractions). $d_1, \dots, d_m$ değerli madenî paralarla ödeme yollarının serisi $\prod_i \frac{1}{1 - x^{d_i}}$ olur (@prop:gf-change).
- Catalan sayıları $C_{n+1} = \sum_k C_k C_{n-k}$ kuralına uyar (@def:catalan-number). Bu sayıların serisi $C(x) = 1 + x C(x)^2$ denklemini çözer (@prop:gf-catalan-equation) ve $C_n = \frac{1}{n + 1} \binom{2n}{n}$ olur (@thm:catalan-formula). Catalan sayıları ikili ağaçları, Dyck yollarını (@prop:gf-dyck-count), parantezlemeleri ve bir dışbükey çokgenin üçgenlemelerini sayar (@prop:gf-triangulations).
- $n$ sayısının bir tam sayı bölüntüsü, toplamı $n$ olan, artmayan sırada yazılmış pozitif tam sayılardan oluşan bir listedir (@def:integer-partition). Bunların sayısı $p(n)$ ile gösterilir. Euler çarpımı $\sum p(n) x^n = \prod_{k \ge 1} \frac{1}{1 - x^k}$ eşitliğini verir (@thm:euler-partition-product). Bütün parçaları tek sayı olan bölüntülerin sayısı, parçaları birbirinden farklı olan bölüntülerin sayısına eşittir (@thm:odd-equals-distinct). Bunu seriyle ya da Glaisher'in birebir eşlemesiyle gösterebiliriz.
- @alg:partition-numbers, Euler çarpımının çarpanlarını birer birer ele alarak yaklaşık $n^2/2$ toplamayla $p(0), \dots, p(n)$ değerlerini hesaplar. $p(n)$ sayıları, $1/n$ mertebesinde bir çarpan farkıyla $\exp(\pi \sqrt{2n/3})$ gibi büyür.
- $(a_n)$ dizisinin üstel üreteç fonksiyonu $\sum a_n \frac{x^n}{n!}$ serisidir (@def:exponential-generating-function). Bu serilerin çarpımı, etiketli bir kümeyi her birinde bir yapı bulunan iki parçaya ayırma yollarını sayar (@prop:gf-binomial-convolution). $E(x) = \sum \frac{x^n}{n!}$ serisi $E(ax) E(bx) = E((a + b) x)$ eşitliğini sağlar (@prop:gf-exp-add). Bu seri, düzensiz sıralamaların $\frac{E(-x)}{1 - x}$ serisini ve örten fonksiyonların serisini verir (@prop:gf-surjection-egf).
- Madenî paralar ve bölüntüler gibi etiketsiz nesneler için sıradan seri, permütasyonlar ve küme bölüntüleri gibi etiketli nesneler için üstel seri kullanın. N1'in araçlarıyla, yakınsaklık yarıçapı pozitif olan bir seri bir fonksiyondur ve yarıçap, katsayılarının ne kadar hızlı büyüdüğünü söyler.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $[x^n]$ | bir formal kuvvet serisinde $x^n$ katsayısı, $[x^n] A(x)$ biçiminde | @sec:formal-power-series |
| $C_n$ | Catalan sayısı $C_n$, $n$ düğümlü ikili ağaçların sayısı | @sec:catalan-numbers |
| $p(n)$ | $n$ sayısının tam sayı bölüntülerinin sayısı, $p(n)$ biçiminde | @sec:integer-partitions |
| $E(x)$ | üstel seri, $n$ üzerinden $x^n/n!$ toplamı | @sec:exponential-gf |
