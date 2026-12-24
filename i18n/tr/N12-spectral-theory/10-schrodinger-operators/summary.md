---
title: "Özet"
source: content/N12-spectral-theory/10-schrodinger-operators/summary.md
source_hash: "4d32a514"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathcal{S}(\mathbb{R})$ üzerinde $a = (x + \frac{d}{dx})/\sqrt 2$ ve $a^*$, $[a, a^*] = 1$ ve $-\frac{d^2}{dx^2} + x^2 = 2a^*a + 1$'i sağlar (@prop:schr-ladder). Kapanışın spektrumu $\{ 2n + 1 \}$'dir; özdeğerler basittir ve özvektörleri $\varphi_n$ Hermite fonksiyonlarıdır (@cor:schr-oscillator-spectrum).
- Salınıcının ısı çekirdeğini Mehler formülü verir (@thm:schr-mehler) ve $e^{-t\bar H}$'nin izi $1/(2 \sinh t)$'dir (@prop:schr-mehler-trace).
- Kanonik komütasyon bağıntılarının Weyl biçiminin (@def:schr-ccr), üniter denklik farkıyla, yalnız bir indirgenemez çözümü vardır. $\mathbb{R}^n$'de salınıcının özdeğerleri, $\binom{N + n - 1}{n - 1}$ katlılıklarıyla, $2N + n$'dir (@prop:schr-oscillator-n).
- $L^2(S^2)$, küresel harmoniklerin $2\ell + 1$ boyutlu $\mathcal{H}_\ell$ uzaylarının ortogonal toplamıdır (@thm:schr-spherical-harmonics). Radyal bir operatör, $r^{-1} u(r) Y(\omega)$ üzerinde $\tau_\ell = -\frac{d^2}{dr^2} + \frac{\ell(\ell + 1)}{r^2} + v(r)$ aracılığıyla etki eder (@prop:schr-radial-reduction).
- $-\Delta - 1/|x| \ge -\frac14$'tür; temel durum $e^{-|x|/2}$'dir (@prop:schr-ground-state). Özdeğerler, $n^2$ katlılıklarıyla, $-1/(4n^2)$'dir ve esas spektrum $[0, \infty)$'dur (@thm:schr-hydrogen).
- Bir özvektör $2\langle \psi, -\Delta\psi \rangle = \langle \psi, (x \cdot \nabla V) \psi \rangle$'yi sağlar (@thm:schr-virial) ve $0 < \beta < \frac32$ olmak üzere $-\beta$ dereceli homojen bir potansiyelin $[0, \infty)$'da özdeğeri yoktur (@cor:schr-no-positive).
- $-\Delta - Z/|x| \ge -Z^2/4$'tür; Kato teoreminin sabitleri $V \in L^2 + L^\infty$ için daha kötü bir sınır verir ve Lieb-Thirring eşitsizliği negatif özdeğerlerin toplamını sınırlar (@sec:schr-stability).
- Sonlu farklar ve Sturm ikiye bölmesi hidrojenin düzeylerini, $\ell = 0$ için $h^2/(64n^4)$ hatasıyla, verir (@alg:schr-radial-eigen) ve üç terimli bir indirgeme bağıntısı Hermite fonksiyonlarını verir (@alg:schr-hermite).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $a$ | yok etme operatörü | @sec:schr-ladder |
| $a^*$ | yaratma operatörü, $a$'nın eşleniği | @sec:schr-ladder |
| $\varphi_n$ | $n$ numaralı Hermite fonksiyonu | @sec:schr-ladder |
| $g_s$ | Hermite fonksiyonlarının üreteç fonksiyonu | @sec:schr-mehler |
| $K_t(x, y)$ | $e^{-t\bar H}$'nin çekirdeği, Mehler çekirdeği | @sec:schr-mehler |
| $P$, $Q$ | momentum ve konum, Weyl bağıntılarındaki bir çift | @sec:schr-ccr |
| $P_\ell$ | $\mathbb{R}^3$ üzerinde $\ell$ dereceli homojen polinomlar | @sec:schr-radial |
| $h_\ell$ | $P_\ell$'deki harmonik polinomlar | @sec:schr-radial |
| $\mathcal{H}_\ell$ | $\ell$ dereceli küresel harmonikler | @sec:schr-radial |
| $Y_{\ell m}$ | $\mathcal{H}_\ell$'nin bir ortonormal tabanı | @sec:schr-radial |
| $W$ | radyal indirgemenin üniter dönüşümü | @sec:schr-radial |
| $\tau_\ell$ | $\ell$ açısal momentumu için radyal operatör | @sec:schr-radial |
| $u_{n\ell}$, $v_{n\ell}$ | radyal özfonksiyon ve onun polinom çarpanı | @sec:schr-hydrogen |
| $\psi_{n\ell m}$ | hidrojenin bir özvektörü | @sec:schr-hydrogen |
| $T$ | bir özvektörün kinetik enerjisi | @sec:schr-virial |
