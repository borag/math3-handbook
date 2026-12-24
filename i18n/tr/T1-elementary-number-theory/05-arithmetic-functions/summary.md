---
title: Özet
source: content/T1-elementary-number-theory/05-arithmetic-functions/summary.md
source_hash: "ee3cb6ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Çarpımsal bir fonksiyon, asal kuvvetlerindeki değerleriyle belirlenir. $f$ çarpımsal ise $\sum_{d \mid n} f(d)$ de çarpımsaldır (@thm:arf-multiplicative-sum). Bu, $\tau$ ve $\sigma$ için formülleri verir (@prop:arf-tau-sigma-formulas).
- Bir çift sayı, ancak ve ancak $2^p - 1$ bir Mersenne asalı olmak üzere $2^{p-1}(2^p - 1)$ biçimindeyse mükemmeldir (@thm:arf-euclid-euler); $2^p - 1$ yalnızca $p$ asal ise asal olabilir (@prop:arf-mersenne-prime-exponent). Tek sayı olan hiçbir mükemmel sayı bilinmiyor.
- $f * g$ Dirichlet evrişimine göre bir $f$ fonksiyonunun tersi ancak ve ancak $f(1) \neq 0$ ise vardır (@thm:arf-convolution-group) ve çarpımsal fonksiyonlar bir alt grup oluşturur (@prop:arf-convolution-multiplicative).
- $\mathbf{1}$ fonksiyonunun tersi $\mu$'dür. Bu yüzden ancak ve ancak $f = g * \mu$ ise $g = f * \mathbf{1}$ olur (@thm:arf-mobius-inversion). Örnekler $\varphi = \mu * \mathrm{id}$ (@prop:arf-phi-mobius) ile ilkel kolyelerin ve indirgenemez polinomların sayılmasıdır (@prop:arf-irreducible-count).
- $\sum_{n \leq x} \tau(n)$ toplamı $x \log x$'ten en çok $x$ kadar farklıdır (@thm:arf-divisor-sum) ve hiperbol yöntemi bu hatayı $O(\sqrt{x})$ düzeyine indirir (@prop:arf-hyperbola). $\sum_{n \leq x} \varphi(n)$ toplamı $3x^2/\pi^2$'den en çok $x(2 + \log x)$ kadar farklıdır (@prop:arf-phi-sum). Bu yüzden iki tam sayının aralarında asal olma olasılığı $6/\pi^2$ değerine yakındır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\tau(n)$ | $n$'nin pozitif bölenlerinin sayısı | @sec:arf-functions |
| $\sigma(n)$ | $n$'nin pozitif bölenlerinin toplamı | @sec:arf-functions |
| $\sigma_k(n)$ | $n$'nin pozitif bölenlerinin $k$. kuvvetlerinin toplamı | @sec:arf-functions |
| $\omega(n)$ | $n$'nin farklı asal çarpanlarının sayısı | @sec:arf-functions |
| $\Omega(n)$ | $n$'nin asal çarpanlarının katlılıklarıyla birlikte sayısı | @sec:arf-functions |
| $\mu(n)$ | Möbius fonksiyonu; 1'den büyük bir kare $n$'yi bölüyorsa 0, $n$ birbirinden farklı $k$ asalın çarpımı ise $(-1)^k$ | @sec:arf-functions |
| $\lambda(n)$ | Liouville fonksiyonu $(-1)^{\Omega(n)}$ | @sec:arf-functions |
| $\Lambda(n)$ | von Mangoldt fonksiyonu; $n$ bir $p$ asalının kuvveti ise $\log p$, değilse 0 | @sec:arf-functions |
| $f * g$ | iki aritmetik fonksiyonun Dirichlet evrişimi; $n$'nin $d$ bölenleri üzerinden $f(d) g(n/d)$ toplamı | @sec:arf-convolution |
