---
title: "Özet"
source: content/N12-spectral-theory/12-scattering/summary.md
source_hash: "8b078720"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir kuyuya çarpan bir paket, iletilen ve yansıyan birer pakete bölünür ve sonunda ikisi de serbest hareket eder (@sec:scat-opening).
- $\Omega_\pm$ dalga operatörleri, $e^{itH} e^{-itH_0}$'ın güçlü limitleridir (@def:scat-wave-operator). $H_0$'ı $H$'ye taşıyan izometrilerdir ve $H_0 = -\Delta$ için görüntüleri $\mathcal{H}_{ac}(H)$'nin içindedir (@thm:scat-intertwining).
- Cook yöntemi varlığı, integrallenebilir bir $\lVert V e^{-itH_0} \varphi \rVert$'den ispatlar (@thm:scat-cook) ve dağılma kestirimi onu $V \in L^2(\mathbb{R}^3)$ için verir (@thm:scat-short-range). Coulomb potansiyeli değiştirilmiş dalga operatörleri gerektirir.
- Tamlık, $\operatorname{ran} \Omega_\pm = \mathcal{H}_{ac}(H)$ demektir (@def:scat-complete). İz sınıfından pertürbasyonlar için (@thm:scat-kato-rosenblum) ve kısa menzilli potansiyeller için (@thm:scat-agmon-kato-kuroda) geçerlidir.
- $S = \Omega_+^* \Omega_-$ saçılma operatörü $H_0$ ile değişmelidir (@prop:scat-commutes).
- Bir boyutta Jost çözümleri, $|r|^2 + |t|^2 = 1$ olan (@prop:scat-unitarity) $t(k)$ ve $r(k)$'yi tanımlar (@def:scat-coefficients). Nokta etkileşimi, kare kuyu ve yansımasız $-2 \operatorname{sech}^2 x$ kuyusu kesin olarak çözülür.
- Rezonanslar, $t$'nin alt yarı düzlemdeki kutuplarıdır (@def:scat-resonance). Gerçek eksenin yakınında Breit-Wigner biçiminde tepeler verirler (@eq:scat-breit-wigner).
- Transfer matrisleri $t$ ve $r$'yi hesaplar (@alg:scat-transfer) ve $1/|t|^2$'ye bir parabol uydurmak kutbu geri verir (@alg:scat-breit-wigner).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $H_0$, $H$ | $-\Delta$ serbest operatörü ve $H_0 + V$ | @sec:scat-opening |
| $\Omega(t)$ | $e^{itH} e^{-itH_0}$ operatörü | @sec:scat-wave-operators |
| $\Omega_\pm$ | $(H, H_0)$'ın dalga operatörleri | @sec:scat-wave-operators |
| $\Omega^D_\pm$ | Dollard'ın değiştirilmiş dalga operatörleri | @sec:scat-cook |
| $S$ | $\Omega_+^* \Omega_-$ saçılma operatörü | @sec:scat-scattering-operator |
| $S(\lambda)$ | $\lambda$ enerjisindeki saçılma matrisi | @sec:scat-scattering-operator |
| $f_\pm(x, k)$ | Jost çözümleri | @sec:scat-one-dimension |
| $W(f, g)$ | $f g' - f' g$ Wronskiyeni | @sec:scat-one-dimension |
| $t(k)$, $r(k)$ | iletim ve yansıma katsayıları | @sec:scat-one-dimension |
| $E_r$, $\Gamma$ | bir rezonansın enerjisi ve genişliği | @sec:scat-resonances |
