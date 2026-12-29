---
title: Özet
source: content/N23-special-functions-asymptotics-approximation/01-gamma-and-beta/summary.md
source_hash: "74615a69"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $f(x + 1) = x f(x)$ kuralı ve $f(1) = 1$, $\Gamma$'yı belirlemez. Bütün çözümler, $p$ periyodu 1 olan bir fonksiyon olmak üzere, $p \, \Gamma$'dır (@ex:gmfn-all-solutions).
- $\ln \Gamma$, $(0, \infty)$ üzerinde dışbükeydir (@prop:gmfn-gamma-log-convex) ve $\Gamma$, kuralın $f(1) = 1$ ile bu özelliği taşıyan tek pozitif çözümüdür (@thm:gmfn-bohr-mollerup). İspat, $0 < x \le 1$ için $L_n(x) \le \Gamma(x) \le L_n(x) (1 + \frac1n)^x$ sınırlarını verir (@cor:gmfn-gauss-bounds).
- $\operatorname{Re} z > 0$ üzerinde holomorf olan ve $1 \le \operatorname{Re} z < 2$ için sınırlı olan bir çözüm $F(1) \, \Gamma$'dır (@thm:gmfn-wielandt).
- $\psi = \Gamma'/\Gamma$'nın serisi $\psi(z) = -\gamma - \frac1z + \sum_{n \ge 1} \big( \frac1n - \frac{1}{n + z} \big)$, kuralı $\psi(z + 1) = \psi(z) + \frac1z$'dir (@thm:gmfn-digamma-series). Ayrıca $\psi(1 - z) - \psi(z) = \pi \cot \pi z$'dir (@prop:gmfn-digamma-reflection).
- $\operatorname{Log} \Gamma$ yarıklı düzlemde holomorftur. 1'deki kuvvet serisi $-\gamma z + \sum_{k \ge 2} \frac{(-1)^k \zeta(k)}{k} z^k$'dir (@prop:gmfn-taylor) ve bu fonksiyon $\Gamma$'nın esas logaritması değildir (@pit:gmfn-log-branch).
- Holomorf fonksiyonların $\int_0^\infty f(t, z) \, dt$ integrali, $z$'lerin her kompakt kümesi için integrallenebilir ortak bir sınır varsa holomorftur (@lem:gmfn-parameter).
- $\prod_{k=0}^{m-1} \Gamma(z + \frac km) = (2\pi)^{(m-1)/2} m^{1/2 - mz} \Gamma(mz)$ (@thm:gmfn-multiplication). Rasyonel çarpanların yakınsak bir çarpımı, $\Gamma$'nın değerlerinin bir oranıdır (@thm:gmfn-rational-product).
- $\psi(\frac pq)$ sayıları kosinüslerin ve logaritmaların sonlu toplamlarıdır (@thm:gmfn-gauss-digamma) ve terimleri rasyonel, kutupları basit olan yakınsak serilerin toplamlarını verirler (@cor:gmfn-rational-series).
- $x_1^{a_1 - 1} \cdots x_d^{a_d - 1} (1 - x_1 - \dots - x_d)^{a_0 - 1}$'in simpleks üzerindeki integrali $\frac{\Gamma(a_0) \cdots \Gamma(a_d)}{\Gamma(a_0 + \dots + a_d)}$'dir (@thm:gmfn-dirichlet). Bu integral, her $p > 0$ için $\sum |x_i|^p \le 1$ kümesinin hacmini verir (@cor:gmfn-p-balls).
- Her karmaşık $z$ için $\frac{1}{\Gamma(z)} = \frac{1}{2\pi i} \int_H e^t t^{-z} \, dt$'dir (@thm:gmfn-hankel). Düşey bir doğru üzerinde bu, Cauchy'nin beta integralini verir (@prop:gmfn-cauchy-beta).
- $\gamma(a, x)$ ve $\Gamma(a, x)$, $\Gamma(a)$'nın integralinin iki parçasıdır (@def:gmfn-incomplete); birincisi için bir seri vardır (@prop:gmfn-incomplete-series). $x > 0$ için $\operatorname{erfc}(x)$ iki basit sınır arasındadır ve bunların oranı 1'e yakınsar (@prop:gmfn-erfc-bounds).
- 16 adımlık bir öteleme, kuvvet serisinin 16 terimiyle $\Gamma(2 + 3i)$'yi 14 basamağa kadar verir (@alg:gmfn-shift). Bir parabol üzerindeki yamuk kuralı $1/\Gamma$'yı verir (@eq:gmfn-contour-rule).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L_n(x)$ | Gauss kesri: $n^x n!$ bölü $x(x + 1) \cdots (x + n)$ | @sec:gmfn-bohr-mollerup |
| $\psi(z)$ | digama fonksiyonu, $\Gamma'(z)/\Gamma(z)$ | @sec:gmfn-digamma |
| $\operatorname{Log} \Gamma$ | $\Gamma$'nın yarıklı düzlemdeki, $(0, \infty)$ üzerinde gerçek olan holomorf logaritması | @sec:gmfn-digamma |
| $H_n$ | $1 + \frac12 + \dots + \frac1n$ harmonik sayısı | @sec:gmfn-digamma |
| $T_k(c)$ | $j^{-k}$'nin $j \ge c$ tam sayıları üzerinden toplamı | @sec:gmfn-computing |
| $S_d$ | $x_i > 0$ ve $x_1 + \dots + x_d < 1$ olan bütün $x$'lerin simpleksi | @sec:gmfn-dirichlet |
| $B_p^d$ | $\sum \lvert x_i \rvert^p \le 1$ olan bütün $x \in \mathbb{R}^d$'lerin kümesi | @sec:gmfn-dirichlet |
| $H_{r,\delta}$ | çemberinin yarıçapı $r$ olan ve iki ışını negatif eksenle $\delta$ açısı yapan Hankel konturu | @sec:gmfn-hankel |
| $(a)_n$ | $a(a + 1) \cdots (a + n - 1)$ Pochhammer sembolü | @sec:gmfn-incomplete |
| $\gamma(a, x)$ | alt tam olmayan gama fonksiyonu, $(0, x)$ üzerindeki integral | @sec:gmfn-incomplete |
| $\Gamma(a, x)$ | üst tam olmayan gama fonksiyonu, $(x, \infty)$ üzerindeki integral | @sec:gmfn-incomplete |
| $\operatorname{erf}$ | hata fonksiyonu, $e^{-t^2}$'nin $(0, x)$ üzerindeki integralinin $\frac{2}{\sqrt\pi}$ katı | @sec:gmfn-incomplete |
| $\operatorname{erfc}$ | tamamlayıcı hata fonksiyonu, $1 - \operatorname{erf}$ | @sec:gmfn-incomplete |
