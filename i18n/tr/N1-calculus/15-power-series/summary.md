---
title: Özet
source: content/N1-calculus/15-power-series/summary.md
source_hash: "7bc622f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\sum c_n (x - a)^n$ kuvvet serisi, $R$ yarıçapının içinde mutlak yakınsar ve dışında ıraksar (@def:radius-of-convergence, @prop:ps-radius). Her uç nokta ayrı bir test ister.
- Yarıçap $R = 1/\limsup \sqrt[n]{|c_n|}$ ile verilir (@thm:cauchy-hadamard). Bu limit varsa $R = \lim |c_n/c_{n+1}|$ olur (@prop:ps-ratio-radius).
- $r < R$ olmak üzere her $[a - r, a + r]$ kapalı aralığında seri düzgün yakınsar. Bu yüzden serinin toplamı, yakınsaklık aralığının içinde süreklidir (@thm:ps-uniform).
- Bir kuvvet serisi, yarıçapının içinde terim terim türevlenebilir ve integrallenebilir. Yeni serilerin yarıçapı aynıdır (@thm:power-series-differentiable, @prop:ps-integrate). Toplam pürüzsüzdür ve $c_n = f^{(n)}(a)/n!$ olur (@cor:ps-smooth). Bu yüzden katsayılar tektir.
- Pürüzsüz bir $f$ fonksiyonunun $a$ noktasındaki Taylor serisi $\sum f^{(n)}(a)(x - a)^n/n!$ serisidir (@def:taylor-series). Türevler en çok $M K^n$ gibi büyüyorsa seri $f$'ye yakınsar (@thm:taylor-series-converges). Pürüzsüz bir fonksiyon analitik olmak zorunda değildir: $e^{-1/x^2}$ fonksiyonunun 0 noktasındaki Taylor serisi 0'dır (@ex:ps-flat).
- Rasyonel bir $\alpha$ ve $|x| < 1$ için $(1 + x)^\alpha = \sum \binom{\alpha}{n} x^n$ olur (@thm:binomial-series). Bu seri kökleri hızlı hesaplar, örneğin $\sqrt 2 = \frac75 \sqrt{1 + 1/49}$.
- $\sum c_n$ yakınsaksa $x \to 1^-$ iken $\sum c_n x^n \to \sum c_n$ olur (@thm:abel). Böylece $1 - \frac12 + \frac13 - \cdots = \ln 2$ ve $1 - \frac13 + \frac15 - \cdots = \frac{\pi}{4}$ bulunur. Karşıtı yanlıştır.
- Machin formülü ve ispatlanmış bir hata sınırı olan tam sayı aritmetiği, 934 terimle $\pi$'nin 1000 basamağını verir (@alg:machin, @prop:ps-machin-correct).
- Küçük olan yarıçapın içinde iki kuvvet serisinin çarpımı, katsayıları Cauchy çarpımından gelen kuvvet serisidir (@prop:ps-product). $1/g$ serisinin katsayıları @eq:ps-reciprocal ile bulunur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\binom{\alpha}{n}$ | $\alpha$ gerçek sayısı ve $n \ge 0$ tam sayısı için binom katsayısı | @sec:ps-binomial |
