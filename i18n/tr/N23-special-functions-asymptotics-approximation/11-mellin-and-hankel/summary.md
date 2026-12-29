---
title: Özet
source: content/N23-special-functions-asymptotics-approximation/11-mellin-and-hankel/summary.md
source_hash: "6942f4d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $f^*(s) = \int_0^\infty f(x) x^{s-1} \, dx$ dönüşümü şeridinde holomorftur. Şeridin iki yanını $f$'nin 0'daki ve $\infty$'daki büyüklükleri verir (@prop:melh-strip). $x = e^{-u}$ ile bu bir Fourier dönüşümüdür. $f^*$ için bir formül $f$'yi yalnızca bir şeritle birlikte belirler (@pit:melh-strip).
- $f$ sürekliyse ve $f^*$, $\operatorname{Re} s = c$ doğrusu üzerinde integrallenebilirse, bu doğru üzerindeki $\frac{1}{2\pi i} \int f^*(s) x^{-s} \, ds$ integrali $f(x)$'tir (@thm:melh-inversion). Karesi integrallenebilir fonksiyonlar için Parseval formülü vardır (@thm:melh-parseval).
- $f$'nin 0'daki bir $c \, x^\lambda (\ln x)^k$ terimi, $-\lambda$'da tekil kısmı $\frac{c (-1)^k k!}{(s + \lambda)^{k+1}}$ olan bir kutup verir (@thm:melh-direct). $f^*$ düşey doğrular üzerinde azalıyorsa, $f^*(s) x^{-s}$'nin şeridin solundaki rezidüleri $f$'nin 0'daki açılımını verir (@thm:melh-converse). Sağdaki kutuplar, bir eksi işaretiyle, $\infty$'daki açılımı verir.
- $\sum_k \lambda_k \, g(\mu_k x)$'in dönüşümü $g^*(s) \sum_k \lambda_k \mu_k^{-s}$'dir (@thm:melh-harmonic). $\sum d(n) e^{-nx}$ için bu, $\frac{\gamma - \ln x}{x} + \frac14 - \frac{x}{144}$'ü ve daha küçük terimleri verir (@prop:melh-divisors). Düşey bir doğru üzerindeki kutuplar $\ln x$'in periyodik fonksiyonlarını verir (@ex:melh-binary).
- $\varphi$ bir yarı düzlemde $C e^{Pu + A|v|}$ sınırıyla holomorfsa ve $A < \pi$ ise, $\sum \varphi(k) (-x)^k$'nin dönüşümü $\frac{\pi}{\sin \pi s} \, \varphi(-s)$'dir (@thm:melh-ramanujan). $A < \pi$ koşulu gereklidir (@pit:melh-ramanujan).
- Gerçek $\nu > -1$ için Hankel dönüşümü $L^2((0, \infty), x \, dx)$ üzerinde üniterdir ve kendi tersidir. $x^\nu e^{-x^2/2} L_n^{(\nu)}(x^2)$ fonksiyonları, özdeğerleri $(-1)^n$ olan özfonksiyonlardır (@thm:melh-hankel-plancherel). $\mathbb{R}^d$ üzerindeki radyal bir fonksiyonun Fourier dönüşümü, $\frac d2 - 1$ mertebesinden bir Hankel dönüşümüdür (@cor:melh-radial).
- $\int_0^\infty e^{-ax} J_0(bx) \, dx = \frac{1}{\sqrt{a^2 + b^2}}$'dir (@prop:melh-lipschitz). $\frac{\sin t}{t} J_0(rt)$'nin integrali $r \le 1$ için $\frac\pi2$, $r \ge 1$ için $\arcsin \frac1r$'dir (@prop:melh-disc). Bu, sabit bir çarpan farkıyla, yüklü bir diskin kendi düzlemindeki potansiyelidir (@ex:melh-charged-disc).
- $\ln x$'te bir ızgara üzerinde yamuk kuralı, bir sektörde holomorf olan fonksiyonlar için üstel olarak yakınsar (@ex:melh-grid). Hankel dönüşümü orada bir korelasyon olur. Izgaranın uçları yeterince uzağa gitmelidir (@pit:melh-cutoff).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f^*(s)$ | $f$'nin Mellin dönüşümü | @sec:melh-transform |
| $a$, $b$ | bir $a < \operatorname{Re} s < b$ şeridinin iki yanı | @sec:melh-transform |
| $c$ | integral doğrusunun gerçek kısmı | @sec:melh-inversion |
| $\lambda_k$, $\mu_k$ | bir harmonik toplamın genlikleri ve frekansları | @sec:melh-sums |
| $g$, $G$ | taban fonksiyonu ve harmonik toplam | @sec:melh-sums |
| $\Lambda(s)$ | bir harmonik toplamın Dirichlet serisi | @sec:melh-sums |
| $d(n)$, $D(x)$ | $n$'nin bölenlerinin sayısı ve $d(n) e^{-nx}$'lerin toplamı | @sec:melh-opening |
| $B(x)$ | $1 - e^{-x/2^k}$'nin $k \ge 0$ üzerindeki toplamı | @sec:melh-sums |
| $\varphi$, $\Phi$ | Ramanujan teoreminin fonksiyonu ve onun kuvvet serisinin toplamı | @sec:melh-ramanujan |
| $P$, $A$, $\delta$ | $\varphi$ için olan sınırdaki sabitler | @sec:melh-ramanujan |
| $\mathcal{H}_\nu$ | $\nu > -1$ mertebesinden Hankel dönüşümü | @sec:melh-hankel |
| $\phi_n$ | Hankel dönüşümünün özfonksiyonları | @sec:melh-hankel |
| $h$ | $\ln x$'teki bir ızgaranın adımı | @sec:melh-computing |
