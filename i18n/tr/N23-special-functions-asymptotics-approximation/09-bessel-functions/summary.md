---
title: Özet
source: content/N23-special-functions-asymptotics-approximation/09-bessel-functions/summary.md
source_hash: "0104b4b3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Yuvarlak bir davulun tonları $J_n$ fonksiyonlarının $j_{n,k}$ sıfırlarıdır ve $J_1$'in sıfırları bir yıldızın görüntüsündeki karanlık halkalardır. Büyük $x$ için kuvvet serisi yardımcı olmaz (@sec:bsfn-opening).
- $J_\nu(z)$, yarıklı düzlemdeki her $z$ için $\nu$'ye göre tam fonksiyondur. $W(J_\nu, J_{-\nu}) = -\frac{2 \sin \nu\pi}{\pi z}$'dir (@prop:bsfn-wronskian). $Y_\nu$ fonksiyonu, bütün $\nu$'ler için, $W(J_\nu, Y_\nu) = \frac{2}{\pi z}$ olan ikinci bir çözümdür (@thm:bsfn-second-solution).
- Poisson integrali (@thm:bsfn-poisson-integral), $z^{-\nu} J_\nu$'yü bir çarpan farkıyla $(1 - t^2)^{\nu - 1/2}$'nin $[-1, 1]$ üzerindeki Fourier dönüşümü olarak gösterir. Schläfli integrali (@thm:bsfn-schlafli-integral) bütün $\nu$'ler ve $\operatorname{Re} z > 0$ için geçerlidir. Bir tam sayı için Bessel integralidir.
- $\mathbb{R}^d$'de radyal bir fonksiyonun Fourier dönüşümü, yarı doğru üzerinde $J_{d/2-1}$ içeren bir integraldir (@thm:bsfn-radial-fourier).
- $H_\nu^{(1)} = J_\nu + iY_\nu$, $\sqrt{\frac{2}{\pi z}} \, e^{i\omega}$ çarpı 1'e yakınsayan bir integraldir (@thm:bsfn-hankel-integral). $\sum i^k a_k(\nu) z^{-k}$ açılımı $|\operatorname{Arg} z| \le \pi - \delta$ için geçerlidir (@thm:bsfn-hankel-expansion). Gerçek $\nu$ ve $x > 0$ için, $\ell \ge \max(1, |\nu| - \frac12)$ terimden sonraki hata en çok $|a_\ell(\nu)| x^{-\ell}$'dir (@prop:bsfn-hankel-bound).
- $\nu > -1$ için $z^{-\nu} J_\nu$'nün bütün sıfırları gerçek ve basittir (@thm:bsfn-zeros). $J_\nu$ ve $J_{\nu+1}$'in sıfırları iç içe geçer (@prop:bsfn-interlacing). $k$ numaralı sıfır, $\beta = (k + \frac\nu2 - \frac14)\pi$ ile $\beta - \frac{4\nu^2 - 1}{8\beta} + O(k^{-3})$'tür (@thm:bsfn-mcmahon) ve $\nu > 0$ ile artar (@prop:bsfn-zero-derivative).
- $J_\nu$, sıfırları üzerinden bir çarpımdır (@thm:bsfn-product) ve $\sum_k j_{\nu,k}^{-2} = \frac{1}{4(\nu + 1)}$'dir (@cor:bsfn-rayleigh).
- $\operatorname{Re} z > 0$ için $K_\nu(z) = \int_0^\infty e^{-z \cosh t} \cosh \nu t \, dt$'dir (@thm:bsfn-macdonald-integral). Büyük $x$ için $K_\nu(x)$, $\sqrt{\frac{\pi}{2x}} \, e^{-x}$ gibi azalır ve $I_\nu(x)$, $\frac{e^x}{\sqrt{2\pi x}}$ gibi büyür (@cor:bsfn-modified-expansion). Airy fonksiyonu, $x > 0$ için $\mathrm{Ai}(x) = \frac1\pi \sqrt{\frac x3} \, K_{1/3}(\frac23 x^{3/2})$'dir (@prop:bsfn-airy).
- $\nu > -1$ için $J_\nu(j_{\nu,k} r)$ fonksiyonları $L^2((0, 1), r \, dr)$'de ortogonaldir (@prop:bsfn-orthogonality) ve tamdır (@thm:bsfn-complete).
- Bir uzaklığın $J_0$'ı, $J_n(a) J_n(b) e^{in\theta}$ çarpımlarının bir toplamıdır (@thm:bsfn-addition). Bir düzlem dalga, $(2n + 1) \, i^n j_n(r) P_n(\cos \theta)$ küresel dalgalarının toplamıdır (@thm:bsfn-plane-wave).
- $J_n(x)$'in hesabı için seri, aşağı doğru indirgeme ve Hankel açılımı vardır. Terimlerin bir testi bunlar arasında önceden seçim yapar (@sec:bsfn-computing). $n \approx x$'in ötesinde yukarı doğru gitmeyin (@pit:bsfn-upward).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $j_{\nu,k}$ | gerçek $\nu > -1$ için $J_\nu$'nün $k$ numaralı pozitif sıfırı | @sec:bsfn-opening |
| $J_\nu(z)$ | karmaşık $\nu$ ve $z$ için birinci tür Bessel fonksiyonu | @sec:bsfn-second-solution |
| $G_\nu(w)$ | $J_\nu(z) = (z/2)^\nu \, G_\nu(z^2)$ olan tam fonksiyon | @sec:bsfn-second-solution |
| $W(f, g)$ | $f g' - f' g$ Wronskiyeni | @sec:bsfn-second-solution |
| $Y_\nu(z)$ | ikinci tür Bessel fonksiyonu | @sec:bsfn-second-solution |
| $H_m$ | $1 + \frac12 + \dots + \frac1m$ harmonik sayısı | @sec:bsfn-second-solution |
| $\sigma_d$ | $\mathbb{R}^d$'deki birim kürenin alanı | @sec:bsfn-integrals |
| $H_\nu^{(1)}$, $H_\nu^{(2)}$ | Hankel fonksiyonları | @sec:bsfn-hankel |
| $\omega$ | $z - \frac{\nu\pi}{2} - \frac\pi4$ sayısı | @sec:bsfn-hankel |
| $a_k(\nu)$ | Hankel açılımının katsayıları | @sec:bsfn-hankel |
| $R_\ell(z)$ | $\ell$ terimden sonra Hankel açılımının hatası | @sec:bsfn-hankel |
| $P_\ell$, $Q_\ell$ | $J_\nu$ ve $Y_\nu$'nün açılımlarında $k$'nin çift sayı ve tek sayı olduğu terimlerin toplamları | @sec:bsfn-hankel |
| $\beta_{\nu,k}$ | $j_{\nu,k}$'nin $(k + \frac\nu2 - \frac14)\pi$ ilk yaklaşımı | @sec:bsfn-zeros |
| $I_\nu$, $K_\nu$ | modifiye Bessel fonksiyonları | @sec:bsfn-modified |
| $c_k$ | bir Fourier-Bessel serisinin katsayıları | @sec:bsfn-fourier-bessel |
| $j_n(z)$ | bir indisli, küresel Bessel fonksiyonu | @sec:bsfn-addition |
| $S_N$ | Miller algoritmasında çarpanı veren toplam | @sec:bsfn-computing |
