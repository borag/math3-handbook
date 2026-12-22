---
title: "Özet"
source: content/C8-classical-mechanics/10-liouville-arnold/summary.md
source_hash: "692b14f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Serbestlik derecesi $n$ olan bir sistemin, sıfır ölçülü bir kümenin dışında bağımsız olan, involüsyonda $n$ integrali varsa sistem Liouville anlamında integrallenebilirdir (@def:larn-involution, @def:larn-integrable).
- Bir seviye kümesinin bir regüler bileşeni üzerinde integrallerin $n$ Hamilton alanı değişmelidir ve teğet uzaylarını gerer (@prop:larn-commuting).
- Bileşen kompaktsa akışlar, $\mathbb{R}^n$'nin, sabitleyeni ayrık bir $\Gamma$ olan geçişli bir etkisini verir (@prop:larn-action, @lem:larn-open-orbit, @lem:larn-stabilizer-discrete).
- $\mathbb{R}^n$'nin her ayrık alt grubunun bir tabanı vardır (@prop:larn-discrete-subgroups). Demek ki bileşen bir tordur ve hareket $\varphi(t) = \varphi(0) + t\nu$'dür (@thm:larn-tori, @thm:larn-liouville-arnold).
- $\nu$ rezonanssızsa her yörünge yoğundur ve zaman ortalamaları tor üzerindeki ortalamalardır (@prop:larn-weyl). $\nu$ rezonanslıysa hiçbir yörünge yoğun değildir.
- $\omega$ formu torlar üzerinde sıfırdır (@prop:larn-lagrangian). Demek ki $I_j = \frac1{2\pi}\oint_{\gamma_j}p\,dq$ etkileri iyi tanımlıdır (@prop:larn-action-well-defined). Bunlar torlara enine koordinatlardır (@lem:larn-actions-independent).
- Kompakt bir regüler bileşenin yakınında $H = E(I)$ olan $(\varphi, I)$ kanonik koordinatları vardır (@thm:larn-action-angle). Denge noktalarında ve ayırıcı eğrilerde bozulurlar.
- $n = 1$ için periyot $T = 2\pi\,dI/dE$'dir (@cor:larn-period). Sarkacın ayırıcı eğrisi üzerindeki etkisi $8/\pi$'dir (@prop:larn-pendulum).
- Bir merkezî alanın etkileri $I_\theta = M$ ve $I_r$'dir (@prop:larn-central-frequencies). $-k/r$ için frekanslar eşittir ve $M \ne 0$ olan bütün sınırlı yörüngeler kapalıdır (@prop:larn-kepler-degenerate).
- Dejenere olmayan bir sistemde rezonanslı torlar yoğundur, ama sıfır ölçülüdür (@prop:larn-resonant-dense).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $F$, $f$ | $(F_1, \dots, F_n)$ integralleri ve değerleri | @sec:larn-level-sets |
| $M_f$, $\mathcal{T}$ | bir ortak seviye kümesi ve onun bir regüler bileşeni | @sec:larn-level-sets |
| $g^\tau$, $\Theta$ | $\tau \in \mathbb{R}^n$'nin etkisi ve yörünge dönüşümü | @sec:larn-action |
| $\Gamma$, $v_j$ | bir noktanın sabitleyeni ve onun bir tabanı | @sec:larn-lattices |
| $T^n$, $\varphi$ | $(\mathbb{R}/2\pi\mathbb{Z})^n$ toru ve açı değişkenleri | @sec:larn-lattices |
| $\mathrm{GL}_n(\mathbb{Z})$ | tersi de tam sayı matrisi olan tam sayı matrisleri | @sec:larn-lattices |
| $\nu$, $\nu(I)$ | frekans vektörü ve frekans dönüşümü | @sec:larn-theorem |
| $\gamma_j$, $I_j$ | bir tor üzerinde temel bir kapalı eğri ve etkisi | @sec:larn-actions |
| $E(I)$ | etkilerin bir fonksiyonu olarak enerji | @sec:larn-angles |
| $\kappa$, $K(\kappa)$ | modül ve tam eliptik integral | @sec:larn-examples |
| $T_r$, $\Delta\theta$ | radyal periyot ve açının bu süredeki büyümesi | @sec:larn-examples |
