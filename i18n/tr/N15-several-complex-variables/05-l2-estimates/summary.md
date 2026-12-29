---
title: "Özet"
source: content/N15-several-complex-variables/05-l2-estimates/summary.md
source_hash: "799bfa3a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $T$ ve $S$, $\operatorname{ran} T \subseteq \ker S$ olan kapalı ve yoğun tanımlı operatörler ve $S g = 0$ olsun. Bütün $f \in \operatorname{dom} T^* \cap \ker S$ için bir $\lvert (g, f) \rvert \le C \lVert T^* f \rVert$ sınırı, $T u = g$ ve $\lVert u \rVert \le C$ olan bir $u$ verir (@lem:dbar-functional).
- Tek değişkende, her açık küme üzerinde, $\bar\partial u = f$'nin $\int \lvert u \rvert^2 e^{-\varphi} \le \int \lvert f \rvert^2 e^{-\varphi} / \varphi_{z \bar z}$ olan bir çözümü vardır (@thm:dbar-one-variable).
- Minimal çözüm $\bar\partial$'nin sıfır uzayına ortogonaldir ve normu en küçüktür (@def:dbar-minimal).
- Uygun üç ağırlık için kompakt destekli pürüzsüz formlar grafik normuna göre yoğundur (@prop:dbar-density). İspat @lem:dbar-friedrichs lemmasını kullanır.
- Ağırlığın Levi formu, temel özdeşlikte türevsiz bir terim olarak ortaya çıkar (@prop:dbar-identity, @cor:dbar-estimate).
- Hörmander teoremi: sözde dışbükey bir açık küme üzerinde kapalı her $f$ $(0, 1)$-formunun $\int \lvert u \rvert^2 e^{-\varphi} \le \int \lvert f \rvert_\varphi^2 e^{-\varphi}$ olan bir çözümü vardır (@thm:dbar-hormander). Levi formu dejenere de olabilir (@cor:dbar-degenerate).
- $\Omega$ sözde dışbükey olsun. $\varphi - c \lvert z \rvert^2$ çoklu alt harmonikse kapalı $(0, q)$-formların $\frac{1}{qc}$ sabitiyle çözümleri vardır (@thm:dbar-higher). $L^2_{\mathrm{loc}}$'daki kapalı formların $L^2_{\mathrm{loc}}$'da çözümleri vardır (@cor:dbar-local).
- Sözde dışbükey bir küme üzerindeki her çoklu alt harmonik ağırlık için $(1 + \lvert z \rvert^2)^{-2}$ ek çarpanıyla bir kestirim vardır (@thm:dbar-singular).
- $\bar\partial u = 0$ olan bir $u$ distribüsyonu holomorf bir fonksiyondur (@lem:dbar-weyl). Pürüzsüz, kapalı bir $(0, 1)$-form için $L^2_{\mathrm{loc}}$'daki her çözüm pürüzsüzdür (@thm:dbar-smooth).
- $e^{-\varphi}$, $a$ yakınında integrallenebilir değilse ağırlıklı integralin sonlu olması, sürekli $u$ için $u(a) = 0$ olmasını zorunlu kılar (@lem:dbar-vanish).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $(g, f)$ | fonksiyonların ya da formların $f$'ye göre doğrusal iç çarpımı | @sec:dbar-operators |
| $\operatorname{dom} T$, $T^*$ | bir operatörün tanım kümesi ve eşleniği | @sec:dbar-operators |
| $\delta$, $\delta_j$ | $e^{\varphi} \partial e^{-\varphi}$ ve $e^{\varphi} \partial_j e^{-\varphi}$ operatörleri | @sec:dbar-one-variable |
| $L^2_{(0,q)}(\Omega, \varphi)$ | ağırlıklı normu sonlu olan $(0, q)$-formlar | @sec:dbar-weights |
| $\lVert f \rVert_\varphi$ | bir formun ağırlıklı normu | @sec:dbar-weights |
| $\varphi_1$, $\varphi_2$, $\varphi_3$ | üç uzayın ağırlıkları | @sec:dbar-weights |
| $\eta_\nu$, $\psi$ | kesme fonksiyonları ve $\lvert \bar\partial \eta_\nu \rvert^2 \le e^{\psi}$ olan bir fonksiyon | @sec:dbar-density |
| $\lvert f \rvert_\varphi^2$ | $f$'nin, Levi matrisinin tersiyle alınan karesi | @sec:dbar-theorem |
| $\Omega_a$ | tüketme fonksiyonunun $\{ p < a \}$ alt düzey kümesi | @sec:dbar-theorem |
