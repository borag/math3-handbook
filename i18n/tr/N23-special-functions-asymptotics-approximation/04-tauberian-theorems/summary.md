---
title: "Özet"
source: content/N23-special-functions-asymptotics-approximation/04-tauberian-theorems/summary.md
source_hash: "4e9ed373"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $f(x) = \sum a_n x^n$ kuvvet serisi için $s_N$ ile $f(1 - \frac1N)$ arasındaki fark mutlak değerce en çok $\frac1N \sum_{n \le N} n |a_n| + \sup_{n > N} n |a_n|$'dir. $n a_n \to 0$ ve $f(x) \to s$ ise $\sum a_n = s$'dir (@thm:taub-tauber-first). $f(x) \to s$ ise ancak ve ancak $\frac1n \sum_{k \le n} k a_k \to 0$ olduğunda $\sum a_n = s$'dir (@thm:taub-tauber-second).
- $d_n \ge 0$ ve $(1 - x) \sum d_n x^n \to A$ ise $\frac1N \sum_{n \le N} d_n \to A$ olur (@thm:taub-karamata). İspat, sıçraması olan bir fonksiyonu iki polinomun arasına koyar.
- $a_n$'ler gerçekse, $n a_n \ge -C$ ise ve $x \to 1-$ iken $f(x) \to s$ ise $\sum a_n = s$'dir (@thm:taub-hardy-littlewood). Karmaşık terimler için koşul $n |a_n| \le C$'dir (@cor:taub-littlewood).
- $\hat g$, $[-A, A]$ dışında 0 ise ve $\hat k$'nin $[-A, A]$ üzerinde sıfırı yoksa $u \in L^1(\mathbb{R})$ ile $g = k * u$'dur (@lem:taub-division).
- $\hat k$'nin sıfırı olmasın ve $h$ sınırlı olsun. Sonsuzda $k * h \to c \, \hat k(0)$ ise her $g \in L^1(\mathbb{R})$ için $g * h \to c \, \hat g(0)$ olur (@thm:taub-wiener). Aynısı, ortak sıfırı olmayan bir çekirdek ailesi için de geçerlidir (@cor:taub-wiener-family). $k$'nin ötelemelerinin doğrusal birleşimleri ancak ve ancak $\hat k$'nin sıfırı yoksa $L^1(\mathbb{R})$'de yoğundur (@thm:taub-closure).
- $h$ ayrıca yavaş azalansa $h(x) \to c$ olur (@thm:taub-pitt).
- Abel ortalamalarının çekirdeğinin dönüşümü $\Gamma(1 + 2\pi i \xi)$'dir ve sıfırı yoktur (@prop:taub-abel-kernel). Demek ki Pitt teoremi Littlewood teoremini yeniden verir.
- $\psi(x)/x$'in $K$ çekirdeğiyle ortalamasının, $\ln \lfloor x \rfloor !$'in büyüklüğünden dolayı bir limiti vardır (@lem:taub-ingham). $K$'nin dönüşümü $\zeta(1 + 2\pi i \xi)$ çarpanını içerir ve sıfırı yoktur (@lem:taub-kernel-transform). Bu, $\psi(x) \sim x$'i ve $\pi(x) \sim \frac{x}{\ln x}$'i ispatlar (@thm:taub-prime-number).
- $a_n \ge 0$ ise ve $\sum a_n n^{-s} - \frac{c}{s - 1}$, $\operatorname{Re} s = 1$ doğrusuna kadar sürekliyse $\frac1x \sum_{n \le x} a_n \to c$ olur (@cor:taub-ikehara-dirichlet). Bu, Wiener ve Ikehara'nın teoreminin bir biçimidir (@thm:taub-wiener-ikehara).
- Bu teoremler limitler verir, hız vermez. $\psi(x) \sim x$'ten $\sum_{n \le x} \mu(n) = o(x)$ çıkar (@prop:taub-mobius).

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $s_n$, $s(t)$ | $\sum a_n$'nin $n$ indisine kadar ya da bütün $n \le t$'ler üzerinden kısmi toplamı | @sec:taub-opening |
| $k * h$ | $\int_{\mathbb{R}} k(x - u) h(u) \, du$ evrişimi, $h$'nin bir ortalaması | @sec:taub-opening |
| $w_n$ | $\sum_{k=1}^{n} k a_k$ toplamı | @sec:taub-tauber |
| $F_\lambda$ | dönüşümü bir üçgen olan, doğru üzerinde Fejér çekirdeği | @sec:taub-division |
| $V_r$, $V_{r, \xi_0}$ | dönüşümü bir yamuk olan $2F_{2r} - F_r$ çekirdeği ve $\xi_0$'a kaydırılmışı | @sec:taub-division |
| $\Lambda(n)$ | bir $p$ asalının $j \ge 1$ olan $n = p^j$ kuvveti için $\ln p$, aksi hâlde 0 | @sec:taub-prime |
| $\psi(x)$ | $\Lambda(n)$'nin $n \le x$ üzerinden toplamı | @sec:taub-prime |
| $\pi(x)$ | $x$'e kadar olan asalların sayısı | @sec:taub-prime |
| $T(x)$ | $\ln \lfloor x \rfloor !$ | @sec:taub-prime |
| $K$ | $v \ge 0$ için $k(v) = e^{-v} \lfloor e^v \rfloor$ ile $2k(v) - k(v - 1) - k(v - \sqrt2)$ çekirdeği | @sec:taub-prime |
| $\mu(n)$, $M(x)$ | Möbius fonksiyonu ve $n \le x$ üzerinden toplamı | @sec:taub-remainder |
