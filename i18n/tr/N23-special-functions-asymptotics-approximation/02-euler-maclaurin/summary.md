---
title: Özet
source: content/N23-special-functions-asymptotics-approximation/02-euler-maclaurin/summary.md
source_hash: "0cad819c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bernoulli polinomları $B_n' = n B_{n-1}$, $B_n(x + 1) - B_n(x) = n x^{n-1}$ ve $B_n(1 - x) = (-1)^n B_n(x)$ eşitliklerini sağlar (@prop:eums-bernoulli-rules). $B_{2m}(x) - B_{2m}$ fonksiyonu $[0, 1]$ üzerinde işaret değiştirmez (@lem:eums-sign).
- $a < b$ tam sayıları için $\sum_{k=a}^{b} f(k) = \int_a^b f \, dx + \frac{f(a) + f(b)}{2} + \sum_{j=1}^{m} \frac{B_{2j}}{(2j)!} (f^{(2j-1)}(b) - f^{(2j-1)}(a)) + E_m$ (@thm:eums-euler-maclaurin). $E_m$ hatası, $B_{2m+2} - \tilde B_{2m+2}$ çarpı $f^{(2m+2)}$'nin bir integralidir (@cor:eums-remainder).
- $f^{(2m+2)}$ ve $f^{(2m+4)}$'ün ikisi de $\ge 0$ veya ikisi de $\le 0$ ise $E_m$, 0 ile dışarıda bırakılan ilk terim arasındadır (@thm:eums-sign-of-error).
- Üst sınırı $n$ olan bir toplam, bir sabit artı yalnızca $n$'ye bağlı terimlerdir (@prop:eums-constant). On terim $\gamma$'yı on iki ondalık basamağa kadar verir (@ex:eums-gamma).
- Formül, $\operatorname{Re} s > 1 - 2m$ için $\zeta(s)$'yi ve $n \ge 2$ için $\zeta(1 - n) = -B_n/n$'yi verir (@thm:eums-zeta). Karmaşık $s$ için hata en çok sonraki terim çarpı $\frac{|s + 2m + 1|}{\sigma + 2m + 1}$'dir (@prop:eums-zeta-error).
- Yarıklı düzlemde $\operatorname{Log} \Gamma(z) = (z - \frac12) \operatorname{Log} z - z + \frac12 \ln 2\pi + \frac{1}{12z} - \cdots$. Hata en çok dışarıda bırakılan ilk terim çarpı $\sec^{2m}(\theta/2)$'dir (@thm:eums-stirling). Hiçbir terim alınmazsa hata Binet fonksiyonudur; bu, $\operatorname{Re} z > 0$ için bir Laplace dönüşümüdür (@prop:eums-binet).
- Negatif eksenden uzak her sektörde $\frac{\Gamma(z + a)}{\Gamma(z + b)} = z^{a-b} (1 + O(\frac1z))$'dir (@cor:eums-ratio) ve büyük $|t|$ için $|\Gamma(\sigma + it)|$ yaklaşık $\sqrt{2\pi} \, |t|^{\sigma - 1/2} e^{-\pi |t|/2}$'dir (@cor:eums-vertical).
- Stirling serisi her $z$ için ıraksar. $x > 0$'da en küçük terimi $j = \pi x$ yakınındadır ve büyüklüğü yaklaşık $\frac{e^{-2\pi x}}{\pi \sqrt x}$'tir (@prop:eums-divergence). Daha büyük bir argüman daha çok basamak verir, daha çok terim vermez.
- $|\operatorname{Im} z| < a$ için holomorf olan bir fonksiyonda yamuk kuralının hatası periyodik durumda en çok $\frac{2M}{e^{2\pi a n} - 1}$, doğru üzerinde en çok $\frac{2M}{e^{2\pi a/h} - 1}$'dir (@thm:eums-trapezoid-periodic, @thm:eums-trapezoid-line).
- $f$'nin büyümesi üzerindeki bir sınır altında $\sum_{n \ge 0} f(n) = \int_0^\infty f \, dx + \frac{f(0)}{2} + i \int_0^\infty \frac{f(iy) - f(-iy)}{e^{2\pi y} - 1} \, dy$ (@thm:eums-abel-plana).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $B_n(x)$ | $n$. dereceden Bernoulli polinomu | @sec:eums-bernoulli-polynomials |
| $\tilde B_n(x)$ | $B_n(x - \lfloor x \rfloor)$ periyodik Bernoulli fonksiyonu | @sec:eums-bernoulli-polynomials |
| $T_j$ | $B_{2j}$ Bernoulli sayısını içeren düzeltme | @sec:eums-formula |
| $E_m$ | $T_m$ düzeltmesinden sonraki hata | @sec:eums-formula |
| $Q_n(f)$ | $f$'nin $n$ aralıklı yamuk toplamı | @sec:eums-formula |
| $(s)_n$ | $s(s + 1) \cdots (s + n - 1)$ çarpımı | @sec:eums-constants |
| $\operatorname{Log} \Gamma$ | $\Gamma$'nın yarıklı düzlemdeki, $(0, \infty)$ üzerinde gerçek olan holomorf logaritması | @sec:eums-stirling |
| $R_m(z)$ | serinin $m - 1$ teriminden sonra Stirling formülünün hatası | @sec:eums-stirling |
| $\mu(z)$ | Binet fonksiyonu, $R_1(z)$'ye eşit | @sec:eums-stirling |
| $Z_m(s)$ | $\zeta(s)$'nin $m$ düzeltmeli yaklaşık değeri | @sec:eums-computing |
