---
title: Özet
source: content/N23-special-functions-asymptotics-approximation/05-asymptotic-expansions/summary.md
source_hash: "805f562a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir ölçek, $\varphi_{n+1} = o(\varphi_n)$ olan bir $\varphi_n$ fonksiyonlar dizisidir. $f \sim \sum a_n \varphi_n$ açılımı, her $N$ için $N$ terimden sonraki hatanın $O(\varphi_N)$ olduğu anlamına gelir (@def:asxp-scale, @def:asxp-expansion). Bu, sabit sayıda terimle bir limit hakkında bir ifadedir ve seri ıraksayabilir.
- Katsayılar tektir, fonksiyon tek değildir (@prop:asxp-unique). $\frac1x$'in kuvvetlerine göre $e^{-x}$ gibi, bütün mertebelerin ötesinde olan bir fonksiyon hiçbir katsayıyı değiştirmez.
- $\frac1z$'nin kuvvetlerine göre açılımlar toplanabilir, çarpılabilir ve bölünebilir (@prop:asxp-algebra), integralleri de alınabilir (@prop:asxp-integration). Fonksiyon bir sektörde holomorfsa, sektörün sınırında bir kayıpla türevleri alınabilir (@thm:asxp-differentiation). Bütün yönlerde düzgün olan bir açılım yakınsar (@prop:asxp-convergent).
- Her katsayı dizisi, yarıklı birim diskte holomorf olan bir fonksiyona aittir (@thm:asxp-borel-ritt).
- Watson lemması: $t \to 0+$ iken $f(t) \sim \sum a_n t^{\lambda_n - 1}$ ise, $z \to \infty$ iken $|\operatorname{Arg} z| \le \frac\pi2 - \delta$ için düzgün olarak $\int_0^\infty e^{-zt} f(t) \, dt \sim \sum a_n \Gamma(\lambda_n) z^{-\lambda_n}$'dir (@thm:asxp-watson). $f$'nin hatası için bir sınır, integralin hatası için bir sınır verir (@prop:asxp-watson-bound).
- $f$, $|\operatorname{Arg} t| < \beta$ için holomorfsa açılım $|\operatorname{Arg} z| < \frac\pi2 + \beta - \delta$ için geçerlidir (@thm:asxp-watson-sector). Negatif eksenin çevresindeki bir ilmekte çarpan $\frac{1}{\Gamma(1 - \lambda_n)}$'dir ve bütün gerçek $\lambda_n$'lere izin vardır (@thm:asxp-loop).
- $q \sim 1 + \sum q_k x^{-k}$ için $w'' = qw$ denkleminin $w_\pm \sim e^{\pm x} x^{\pm q_1/2} \sum a_k^\pm x^{-k}$ çözümleri vardır. Azalan çözüm tektir, büyüyen çözüm ise azalan çözümün bir katı farkıyla tektir (@thm:asxp-irregular). $q \sim -1 + \sum q_k x^{-k}$ için iki $w_\pm \sim e^{\pm ix} x^{\mp i q_1/2} \sum a_k^\pm x^{-k}$ çözümü vardır, her biri tektir ve bunlar salınır (@cor:asxp-oscillating).
- $S(x)$ için Euler serisinin hatası, atlanan ilk terimin işaretini taşır ve ondan küçüktür. $\lfloor \frac1x \rfloor$ terimli kısmi toplamın hatası $\frac{e}{\sqrt x} e^{-1/x}$'in altındadır (@prop:asxp-euler-error).
- $S$, $-y$'de kesimi geçerken $-\frac{2\pi i}{y} e^{-1/y}$ kadar sıçrar. Devamının $|\arg x| \le \frac{3\pi}2 - \delta$ için aynı açılımı vardır ve $\arg x = \pi$'de bir üstel fonksiyon ortaya çıkar (@prop:asxp-euler-jump). Bu, Stokes olayıdır.
- $g$'nin türevi küçükken $y = g(y)$'nin yinelenmesi köklerin açılımlarını verir: $x \tan x = 1$ için $x_k = k\pi + \frac{1}{k\pi} - \frac{4}{3(k\pi)^3} + O(k^{-5})$ (@prop:asxp-tangent-roots) ve $W e^W = y$ için $W(y) = \ln y - \ln \ln y + \frac{\ln \ln y}{\ln y} + \cdots$ (@prop:asxp-lambert).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S(x)$ | $\int_0^\infty \frac{e^{-t}}{1 + xt} \, dt$ integrali | @sec:asxp-opening |
| $s_N(x)$ | $\sum (-1)^n n! \, x^n$'nin ilk $N$ teriminin toplamı | @sec:asxp-opening |
| $\varphi_n$ | bir asimptotik ölçeğin fonksiyonları | @sec:asxp-definition |
| $f \sim \sum a_n \varphi_n$ | seri, $f$'nin bir asimptotik açılımıdır | @sec:asxp-definition |
| $\operatorname{Arg} z$, $\operatorname{Log} z$ | $(-\pi, \pi]$ içindeki esas argüman ve esas logaritma | @sec:asxp-borel-ritt |
| $I(x)$ | $\int_0^\infty e^{-xt} \frac{dt}{\sqrt{t(1 + t)}}$ integrali | @sec:asxp-watson |
| $H_{r,\eta}$ | yarıçapı $r$ olan ve ışınları $\pm(\pi - \eta)$ açılarında bulunan Hankel konturu | @sec:asxp-loop |
| $J(x)$ | $\frac{1}{2\pi i} \int e^{xt} f(t) \, dt$ ilmek integrali | @sec:asxp-loop |
| $\kappa$, $\rho$, $a_k^\pm$ | sonsuzdaki bir çözümün hızı, üssü ve katsayıları | @sec:asxp-ode |
| $w_+$, $w_-$ | $w'' = qw$'nin verilen bir açılıma sahip iki çözümü | @sec:asxp-ode |
| $R_N(x)$ | $S(x) - s_N(x)$ hatası | @sec:asxp-stokes |
| $S_\pm(-y)$ | $S$'nin $-y$'deki yukarıdan ve aşağıdan limitleri | @sec:asxp-stokes |
| $\tilde S$ | $S$'nin $\lvert \arg x \rvert < \frac{3\pi}2$ bölgesine devamı | @sec:asxp-stokes |
| $W(y)$ | Lambert fonksiyonu, $W e^W = y$'nin çözümü | @sec:asxp-roots |
