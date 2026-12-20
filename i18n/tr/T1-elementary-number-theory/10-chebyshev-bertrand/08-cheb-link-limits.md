---
title: "Bağlantı: limitlerin dili"
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/08-cheb-link-limits.md
source_hash: "5e00a351"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, bölümün sonuçlarını N1 okurları için limitler diliyle yeniden ifade eder. Sonraki bölümler bu kısma dayanmaz.

## Asimptotik ifadeler {#sec:cheb-limits link=N1}

$x \to \infty$ iken $f(x)/g(x)$ oranı [[limit-of-sequence|limit]] anlamında 1'e yakınsıyorsa, iki pozitif $f$ ve $g$ fonksiyonuna asimptotik denir ve $f(x) \sim g(x)$ yazılır. Asal sayı teoremi $\pi(x) \sim x/\log x$ biçiminde okunur. Chebyshev'in sınırları daha azını söyler: $\pi(x)/(x/\log x)$ oranı iki pozitif sabit arasında kalır ama salınabilir. N1 ve D1'in gösteriminde $\pi(x) = O(x/\log x)$ ve $x/\log x = O(\pi(x))$ olur.

$x/\log x$'ten daha iyi bir yaklaşım, @rem:cheb-pnt açıklamasındaki logaritmik integraldir. Bu, Gauss'un yoğunluğunun bir [[riemann-integral|Riemann integrali]]dir:
$$
\operatorname{li}(x) = \int_2^x \frac{dt}{\log t} .
$$
Kısmi integrasyon $\operatorname{li}(x) = x/\log x + \int_2^x dt/\log^2 t - 2/\log 2$ verir ve son integral $x/\log x$ yanında küçüktür. Böylece $\operatorname{li}(x) \sim x/\log x$ olur ve asal sayı teoremi $\pi(x) \sim \operatorname{li}(x)$ biçiminde yazılabilir. $x = 10^9$ için $x/\log x$ yaklaşık $4.8 \cdot 10^7$'dir. $\pi(x) = 50\,847\,534$ iken $\operatorname{li}(x)$ yaklaşık $5.0849 \cdot 10^7$'dir; aradaki fark $\%0.004$ içinde kalır.

@prop:cheb-reciprocals ispatı, bir toplamı [[harmonic-series|harmonik seri]] ile karşılaştırır. Harmonik serinin kısmi toplamları $\log x$ gibi büyür. $\sum 1/p$ toplamı $\log \log x$ gibi ıraksar ve Mertens'in teoremi, $\sum_{p \leq x} 1/p - \log \log x$ ifadesinin $M$ limitine yakınsadığını söyler. Dolayısıyla bu ifade, $x = 1, 2, 3, \dots$ boyunca bir [[convergent-sequence|yakınsak dizi]]dir. Aynı dilde Legendre formülü $v_p(n!) / n \to 1/(p - 1)$ verir ve @prop:cheb-gaps önermesi $\limsup p_{k + 1}/p_k \leq 2$ verir. Asal sayı teoremi bunu $p_{k + 1}/p_k \to 1$ olarak iyileştirir.
