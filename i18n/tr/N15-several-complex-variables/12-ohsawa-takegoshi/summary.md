---
title: "Özet"
source: content/N15-several-complex-variables/12-ohsawa-takegoshi/summary.md
source_hash: "e3254f72"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $G_D(\cdot, a)$ Green fonksiyonu, $D$ üzerinde $a$'da logaritmik bir kutbu olan en büyük negatif alt harmonik fonksiyondur (@prop:otex-green). $a$'daki davranışı $c_D(a)$ sayısını verir (@def:otex-capacity).
- Sözde dışbükey bir $\Omega \subseteq \mathbb{C}^{n-1} \times D$'nin $z_n = 0$ dilimi üzerindeki holomorf bir $f$'nin, her çoklu alt harmonik ağırlık için, $\pi / c_D(0)^2$ sabitiyle bir genişlemesi vardır (@thm:otex-extension).
- İspat, iki ağırlıklı bir kestirimi (@thm:otex-two-weight) ve özdeşliği bütün çarpanları kaldıran iki $h$ ve $g$ fonksiyonunu (@lem:otex-ode) kullanır.
- Bir noktadan $n$ adım, $F(a) = 1$ ve $\int \lvert F \rvert^2 e^{-\varphi} \, d\lambda \le (\pi R^2)^n e^{-\varphi(a)}$ verir (@cor:otex-point).
- $c_D(a)^2 \le \pi K_D(a, a)$'dır (@cor:otex-suita). Sınırı $C^1$ olan sınırlı ve sözde dışbükey bir $\Omega$ için $K_\Omega(z, z) \ge c / d(z)^2$'dir (@cor:otex-blowup).
- $\frac1m \log K_{m\varphi}(z, z)$ fonksiyonları $\varphi$'ye yakınsar (@thm:otex-demailly). Demek ki $\{ \nu(\varphi, x) \ge c \}$ kümeleri analitiktir (@thm:otex-siu).
- Çarpan ideali demeti koherenttir (@thm:otex-nadel). $\nu(\varphi, x) < 2$ için $x$ yakınında $\mathcal{O}$'dur, $\nu(\varphi, x) \ge 2n$ için değildir (@prop:otex-skoda).
- $\log K_t(z, z)$, $(z, t)$'ye göre çoklu alt harmoniktir (@thm:otex-berndtsson).
- İspatsız ifade edilenler: Suita eşitsizliğinde eşitlik durumu, @eq:otex-openness güçlü açıklığı ve Kısım 12.9'daki demetin eğriliği.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $G_D(z, a)$ | $D$'nin, kutbu $a$ olan ve $D$ üzerinde negatif olan Green fonksiyonu | @sec:otex-statement |
| $c_D(a)$ | $D$'nin $a$'ya göre logaritmik kapasitesi | @sec:otex-statement |
| $\Omega'$ | $\Omega$'nın $z_n = 0$ olan dilimi | @sec:otex-statement |
| $h_T$, $g_T$, $\chi_T$ | değiştirilmiş $h$ ve $g$ fonksiyonları ve kesme fonksiyonu | @sec:otex-functions |
| $\varphi_m$ | Demailly'nin $\frac1m \log K_{m\varphi}(z, z)$ yaklaşımı | @sec:otex-siu |
| $\nu(\varphi, x)$ | $\varphi$'nin $x$'teki Lelong sayısı | @sec:otex-siu |
| $E_c(\varphi)$ | $\nu(\varphi, x) \ge c$ olan bütün $x$'lerin kümesi | @sec:otex-siu |
| $\mathcal{I}(\varphi)$ | $\varphi$'nin çarpan ideali demeti | @sec:otex-multiplier |
| $\Omega_t$, $K_t$ | $\Omega$'nın $t$ üzerindeki dilimi ve onun çekirdeği | @sec:otex-variation |
