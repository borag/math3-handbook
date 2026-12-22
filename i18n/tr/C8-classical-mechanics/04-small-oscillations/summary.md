---
title: "Özet"
source: content/C8-classical-mechanics/04-small-oscillations/summary.md
source_hash: "f74a5d2c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Doğal bir sistemin denge noktaları $U$'nun kritik noktalarıdır (@prop:sosc-equilibria). Kesin bir yerel minimum kararlıdır (@thm:sosc-lagrange-dirichlet). Hesse matrisi negatif tanımlı olan bir kritik nokta kararsızdır (@prop:sosc-maximum-unstable).
- $T$ ve $U$'nun kuadratik kısımları $T_0q'' + U_0q = 0$ doğrusal denklemlerini verir (@prop:sosc-linearized). Bunlar kararlılığı ispatlamaz.
- Tek bir taban her iki kuadratik kısmı da köşegen yapar (@thm:sosc-normal-modes). $\det(U_0 - \lambda T_0) = 0$'ın pozitif bir kökü $\nu = \sqrt\lambda$ ile bir normal mod verir, $0$ kökü ise $a + bt$ verir.
- Frekansları yakın olan iki mod, periyodu $2\pi/(\nu_2 - \nu_1)$ olan vurular verir. Bir zincirin modları sinüs dalgalarıdır (@prop:sosc-chain).
- $\lambda_k$ sayıları $U_2/T_2$'nin min-maks değerleridir (@prop:sosc-minmax). Daha çok sertlik onları yükseltir (@prop:sosc-stiffer). Bir kısıt, eskilerin arasında yenilerini verir; eşitlik de olabilir (@prop:sosc-interlace).
- Periyodik bir kuvvet her modu ayrı ayrı uyarır. Sürtünme yokken rezonansta periyodik hareket yoktur (@prop:sosc-forced).
- Periyodik bir katsayı için monodromi matrisinin izi, $\pm2$ olduğu durum dışında, karar verir (@prop:sosc-trace). Hızlı bir askı noktası üzerinde dik duran sarkaç, küçük $d/\ell$ için, $d^2\Omega^2 > 2g\ell$ koşulunun yakınında, doğrusal denklemde kararlıdır (@prop:sosc-kapitza).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $T_0$, $U_0$ | bir denge noktasındaki kuadratik kısımların matrisleri | @sec:sosc-linearization |
| $T_2$, $U_2$, $L_2$ | kuadratik kısımlar ve doğrusallaştırılmış Lagranjiyen | @sec:sosc-linearization |
| $\lambda_k$, $\nu_k$ | @eq:sosc-secular denkleminin kökleri ve normal frekanslar | @sec:sosc-normal-modes |
| $s_k$, $y_k$ | biçimler ve normal koordinatlar | @sec:sosc-normal-modes |
| $R(x)$ | $U_2(x)/T_2(x)$ oranı | @sec:sosc-rayleigh |
| $\Omega$, $\gamma$, $f$ | bir kuvvetin ya da askı noktasının frekansı, sürtünme ve kuvvet | @sec:sosc-forced |
| $c$, $\tau$, $M$ | periyodik katsayı, periyodu ve monodromi matrisi | @sec:sosc-parametric |
| $z$, $d$ | askı noktasının yüksekliği ve genliği | @sec:sosc-parametric |
