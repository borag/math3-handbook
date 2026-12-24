---
title: Özet
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/summary.md
source_hash: "d921e737"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Asal sayma fonksiyonu $\pi(x)$, $x$'e kadar olan asalları sayar (@def:cheb-prime-counting). Chebyshev fonksiyonları $\theta(x)$ ve $\psi(x)$, her asalı ya da asal kuvvetini $\log p$ ile ağırlıklandırır (@def:cheb-theta-psi). Gauss ve Legendre, $\pi(x)$'in $x/\log x$'e yakın olduğunu tahmin etti.
- Bir asalın $n!$ içindeki üssü $\sum_k \lfloor n/p^k \rfloor = (n - s_p(n))/(p - 1)$'dir (@def:cheb-valuation, @thm:cheb-legendre-formula). $\binom{m + n}{m}$ içindeki üs, $m + n$ toplamında $p$ tabanında oluşan elde sayısıdır (@prop:cheb-kummer).
- $\binom{2n}{n}$, $4^n/(2n)$ ile $4^n$ arasındadır (@prop:cheb-central-bounds). Asal kuvvetleri en çok $2n$'dir, $(n, 2n]$ aralığındaki her asalı bir kez içerir ve $(2n/3, n]$ aralığında hiçbir asalı içermez (@prop:cheb-central-primes).
- $n$'ye kadar olan asalların çarpımı $4^n$'den küçüktür (@prop:cheb-primorial). Merkezî katsayıyla birlikte bu, $\frac12 \log 2 \cdot n/\log n \leq \pi(n) < 4n/\log n$ sonucunu verir (@thm:cheb-bounds). Asal sayı teoremi, yani $\pi(x) \log x/x \to 1$, 1896'da ispatlandı (@rem:cheb-pnt).
- Her $n \geq 1$ için $(n, 2n]$ aralığında bir asal vardır (@thm:cheb-bertrand), dolayısıyla $p_{k + 1} < 2p_k$ olur (@prop:cheb-gaps).
- $\sum_{p \leq x} 1/p > \log \log x - 1$ olduğundan $1/p$ toplamı ıraksar (@prop:cheb-reciprocals).
- $q \nmid n$ olan ve $\Phi_n(a)$'yı bölen bir $q$ asalı $\equiv 1 \pmod n$ koşulunu sağlar (@def:cheb-cyclotomic, @prop:cheb-cyclotomic-divisors). Bu yüzden $\equiv 1 \pmod n$ olan sonsuz sayıda asal vardır (@thm:cheb-primes-one-mod-n). Dirichlet teoremi, $\gcd(a, n) = 1$ olan her $a$ sınıfında sonsuz sayıda asal olduğunu söyler (@thm:cheb-dirichlet).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\pi(x)$ | $p \le x$ olan $p$ asallarının sayısı | @sec:cheb-counting |
| $\theta(x)$ | Chebyshev fonksiyonu, $p \le x$ olan $p$ asalları üzerinden $\log p$ toplamı | @sec:cheb-counting |
| $\psi(x)$ | Chebyshev fonksiyonu, $n \le x$ olan $n$ sayıları üzerinden $\Lambda(n)$ toplamı | @sec:cheb-counting |
| $v_p(n)$ | sıfırdan farklı bir $n$ tam sayısının $p$-adik değerlemesi, $p^k$'nin $n$'yi böldüğü en büyük $k$ | @sec:cheb-legendre-formula |
| $s_p(n)$ | $n$'nin $p$ tabanındaki basamaklarının toplamı | @sec:cheb-legendre-formula |
| $n\#$ | primoryel, $p \le n$ olan $p$ asallarının çarpımı | @sec:cheb-bounds |
| $\Phi_n(x)$ | $n$. siklotomik polinom, ilkel $n$. dereceden birim kökler $\zeta$ üzerinden $x - \zeta$ çarpımı | @sec:cheb-progressions |
| $\operatorname{li}(x)$ | logaritmik integral, 2'den $x$'e $1/\log t$'nin integrali | @sec:cheb-bounds |
