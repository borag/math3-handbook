---
title: Özet
source: content/N1-calculus/14-function-series/summary.md
source_hash: "446f839b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $D$ üzerinde her $x \in D$ için $f_n(x) \to f(x)$ oluyorsa $f_n \to f$ noktasal yakınsar (@def:pointwise-convergence). Noktasal limitler toplamları, çarpımları ve eşitsizlikleri korur (@prop:fs-pointwise-keeps), ama sürekliliği ($x^n$), integralleri ($g_n$ çadırları) ve türevleri ($x^n/n$) korumaz.
- Tüm $x \in D$ için tek bir $N$ yetiyorsa $f_n \to f$ düzgün yakınsar (@def:uniform-convergence). Bu, düzgün norm $\lVert g \rVert_D = \sup_D |g|$ için $\lVert f_n - f \rVert_D \to 0$ olması demektir (@def:uniform-norm, @prop:fs-uniform-norm). Bunu çürütmek için $|f_n(x_n) - f(x_n)| \ge \varepsilon$ olan $x_n$ noktalarını bulun.
- Cauchy ölçütü: $(f_n)$ dizisi ancak ve ancak tüm $m, n \ge N$ ve tüm $x$ için $|f_n(x) - f_m(x)| < \varepsilon$ ise düzgün yakınsar (@prop:uniform-cauchy).
- Sürekli fonksiyonların düzgün limiti süreklidir (@thm:uniform-limit-continuous). Dini: $[a, b]$ üzerinde sürekli bir noktasal limiti olan, sürekli fonksiyonlardan oluşan monoton bir dizi düzgün yakınsar (@prop:fs-dini).
- İntegraller: sürekli $f_n$ için $\big|\int_a^b f_n - \int_a^b f\big| \le (b - a)\lVert f_n - f \rVert$ olur (@thm:uniform-limit-integral). Türevler: $f_n' \to g$ düzgün yakınsıyorsa ve $(f_n(c))$ yakınsıyorsa, $f_n \to f$ düzgün yakınsar ve $f' = g$ olur (@thm:uniform-limit-derivative). $f_n$ dizisinin düzgün yakınsaklığı tek başına $f_n'$ hakkında hiçbir şey söylemez.
- M-testi: $D$ üzerinde $|u_k| \le M_k$ ve $\sum M_k$ yakınsaksa $\sum u_k$ düzgün yakınsar ve $s_n$ için hata en çok $\sum_{k > n} M_k$ olur (@thm:weierstrass-m-test). O zaman toplamın terim terim integrali alınabilir, $u_k'$ için bir sınır varsa terim terim türevlenebilir (@cor:fs-termwise).
- Takagi fonksiyonu $T(x) = \sum s(2^k x)/2^k$ süreklidir ve hiçbir noktada türevi yoktur (@thm:fs-takagi-nowhere): dyadik aralıklardaki eğimleri her adımda tek sayı olan bir tam sayı kadar değişir.
- $B_n f$ Bernstein polinomları (@def:bernstein-polynomial), @lem:fs-bernstein-moments içindeki üç toplam sayesinde $[0, 1]$ üzerindeki her sürekli $f$ fonksiyonuna düzgün yakınsar. Böylece $[a, b]$ üzerindeki her sürekli fonksiyon, polinomların düzgün limitidir (@thm:weierstrass-approximation). De Casteljau algoritması $B_n f(x)$ değerini tekrarlanan ağırlıklı ortalamalarla hesaplar (@alg:bernstein).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lVert g \rVert_D$ | sınırlı bir $g$ fonksiyonunun düzgün normu $\sup_{x \in D} \lvert g(x) \rvert$ | @sec:fs-uniform |
| $B_n f$ | $f$ fonksiyonunun $n$. dereceden Bernstein polinomu | @sec:fs-approximation |
| $b_{n,k}$ | Bernstein taban polinomu $\binom nk x^k (1 - x)^{n-k}$ | @sec:fs-approximation |
