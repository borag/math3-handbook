---
title: Özet
source: content/N1-calculus/04-series/summary.md
source_hash: "5f53a926"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\sum a_n$ serisi, $s_n = a_1 + \dots + a_n$ kısmi toplamları yakınsıyorsa yakınsar. Bu limit serinin toplamıdır (@def:series-converges). İlk terimler toplamı değiştirir ama yakınsaklığı değiştirmez (@prop:ser-tail).
- $\sum r^n$ geometrik serisi $|r| < 1$ olduğunda $1/(1 - r)$ değerine yakınsar, $|r| \ge 1$ olduğunda ıraksar (@prop:ser-geometric). Teleskopik seriler, toplamını elle hesaplayabildiğimiz öbür seri türüdür.
- $\sum a_n$ yakınsaksa $a_n \to 0$ olur (@prop:ser-terms-to-zero). Bunun karşıtı yanlıştır: $\sum 1/n$ harmonik serisi ıraksar ve $s_{2^k} \ge 1 + k/2$ olur (@prop:harmonic-diverges).
- $a_n \ge 0$ olan bir seri, ancak ve ancak kısmi toplamları sınırlıysa yakınsar. Karşılaştırma (@thm:comparison-test), limit karşılaştırması ve yoğunlaştırma bu tür serilerin çoğuna karar verir.
- $\sum 1/n^p$ $p$-serisi ancak ve ancak $p > 1$ ise yakınsar (@prop:p-series).
- Oran testi (@thm:ratio-test) ve kök testi: $q < 1$ olan bir limit yakınsaklığı, $q > 1$ ıraksaklığı verir, $q = 1$ ise cevap vermez. $n$'den sonraki kuyruk en çok $a_{n+1}/(1 - q)$ kadardır. Bu da bir program için durdurma kuralı verir (@alg:series-sum).
- Terimleri azalarak 0'a yakınsayan bir alterne seri yakınsar ve toplamı $s_n$'den en çok $a_{n+1}$ kadar uzaktadır (@thm:alternating-series-test).
- Mutlak yakınsaklık yakınsaklığı gerektirir (@prop:absolute-implies-convergent). Mutlak yakınsak olmayan yakınsak bir seri koşullu yakınsaktır.
- Mutlak yakınsak bir serinin her yeniden düzenlemesinin toplamı aynıdır. Koşullu yakınsak bir seri, istenen herhangi bir toplamı verecek biçimde yeniden düzenlenebilir (@thm:riemann-rearrangement).
- Mutlak yakınsak iki serinin $c_n = \sum_{k=0}^n a_k b_{n-k}$ Cauchy çarpımı, toplamlarının çarpımına yakınsar (@thm:cauchy-product).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\sum_{n=1}^{\infty} a_n$ | terimleri $a_n$ olan seri ya da onun toplamı | @sec:series-partial-sums |
| $\sum_{n=1}^{\infty} a_n = \infty$ | kısmi toplamlar sonsuza ıraksar | @sec:series-partial-sums |
| $\sum_{n=1}^{\infty} a_{\sigma(n)}$ | $\sum a_n$ serisinin $\sigma$ birebir örten fonksiyonuyla yeniden düzenlenmesi | @sec:series-absolute |
