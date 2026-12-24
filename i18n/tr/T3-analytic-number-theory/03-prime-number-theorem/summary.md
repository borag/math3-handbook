---
title: "Özet"
source: content/T3-analytic-number-theory/03-prime-number-theorem/summary.md
source_hash: "bfe417a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\pi(x) \sim \frac{x}{\log x}$, $\theta(x) \sim x$, $\psi(x) \sim x$ ve $p_n \sim n \log n$ ifadeleri birbirine denktir (@prop:anpt-equivalents).
- $\psi(x)$ için bir hata terimi, $\pi(x) - \operatorname{li}(x)$ için de bir hata terimi verir (@prop:anpt-transfer) ve $\operatorname{li}(x)$'in $\frac{1}{\log x}$'in kuvvetlerine göre bir açılımı vardır (@prop:anpt-li-expansion).
- $-\frac{\zeta'(s)}{\zeta(s)}$'nin $\sigma = 1$ doğrusu üzerinde yalnızca 1'deki kutbu vardır (@lem:anpt-log-derivative). Orada bir sıfır $\psi(x) \sim x$ ile çelişirdi (@prop:anpt-converse).
- Sınırlı bir fonksiyonun Laplace dönüşümü $\operatorname{Re} z = 0$ doğrusunun ötesine devam ediyorsa fonksiyonun integrali yakınsaktır (@thm:anpt-newman). $a_n \ge 0$ için bu, $A(x) \sim cx$ verir (@thm:anpt-tauberian).
- Asal sayı teoremi $a_n = \Lambda(n)$ durumudur (@thm:anpt-prime-number).
- Wiener ve Ikehara'nın teoremi $A(x)$ için bir sınır gerektirmez (@thm:anpt-wiener-ikehara, @prop:anpt-ikehara-smooth).
- $M(x) = o(x)$, $\sum \frac{\mu(n)}{n} = 0$ ve $\sum \frac{\Lambda(n) - 1}{n} = -2\gamma$'dır (@thm:anpt-mobius).
- Selberg'in formülünün elementer bir ispatı vardır (@thm:anpt-selberg) ve formül karmaşık sayılar olmadan teoreme götürür.
- $x$'e kadar, iki asalın yaklaşık $\frac{x \log \log x}{\log x}$ çarpımı vardır (@prop:anpt-two-primes).
- Legendre'ın indirgeme bağıntısı $\pi(x)$'i $O(x^{3/4})$ adımda bulur (@alg:anpt-prime-count).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{li}(x)$ | logaritmik integral, $1/\log t$'nin 2'den $x$'e integrali | @sec:anpt-opening |
| $M(x)$ | Möbius fonksiyonu $\mu(n)$'nin en çok $x$ olan $n$'ler üzerinden toplamı | @sec:anpt-mobius |
