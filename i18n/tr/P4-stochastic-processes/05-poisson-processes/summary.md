---
title: "Özet"
source: content/P4-stochastic-processes/05-poisson-processes/summary.md
source_hash: "96edd85f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir Polonya uzayı üzerindeki bir nokta süreci, rastgele bir sayma ölçüsüdür (@def:ppp-point-process). Sayılarının ortak dağılımları ya da Laplace fonksiyoneli onun dağılımını belirler (@prop:ppp-law).
- Her σ-sonlu $\Lambda$ ölçüsü bir Poisson nokta sürecinin yoğunluğudur ve bu sürecin dağılımı biriciktir (@thm:ppp-existence). $B$'deki noktaların sayısı verildiğinde noktalar bağımsızdır ve dağılımları $\Lambda(\cdot \cap B)/\Lambda(B)$'dir (@prop:ppp-conditional).
- Kısıtlama, süperpozisyon, dönüşüm, seyreltme ve işaretleme Poisson özelliğini korur ve yoğunluğu değiştirir (@prop:ppp-restriction, @thm:ppp-mapping, @prop:ppp-thinning, @thm:ppp-marking).
- $f$'nin noktalar üzerinden bir toplamının ortalaması $\int f \, d\Lambda$, varyansı $\int f^2 \, d\Lambda$'dır (@thm:ppp-campbell).
- Bir $\lambda(t)$ hızı bir zaman değişimidir (@prop:ppp-time-change). @eq:ppp-likelihood olabilirliği onu veriye uydurur.
- Bileşik Poisson süreçleri Lévy süreçleridir (@prop:ppp-compound, @def:ppp-levy). Üstel hasarlarla bir martingal, @eq:ppp-ruin iflas olasılığını verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $N$, $N(A)$ | bir nokta süreci, rastgele bir sayma ölçüsü; bir nokta sürecinin $A$'daki sayısı | @sec:ppp-point-processes |
| $\kappa$ | bir nokta sürecinin noktalarının sayısı | @sec:ppp-point-processes |
| $\Lambda$ | yoğunluk ölçüsü | @sec:ppp-point-processes |
| $L_N(f)$ | Laplace fonksiyoneli | @sec:ppp-point-processes |
| $K$, $M$ | işaretlerin çekirdeği ve uzayı | @sec:ppp-campbell |
| $\hat N$, $\hat\Lambda$ | işaretli süreç ve yoğunluğu | @sec:ppp-campbell |
| $h$, $I(t)$ | tek bir elektronun darbesi; atış gürültüsünün $t$ anındaki akımı | @sec:ppp-campbell |
| $\lambda(t)$, $m(t)$ | homojen olmayan bir Poisson sürecinin hız fonksiyonu; bir hız fonksiyonunun $0$'dan $t$'ye integrali | @sec:ppp-nonhomogeneous |
| $\nu$ | bir Lévy sürecinin Lévy ölçüsü ve işaretlerin bir dağılımı | @sec:ppp-campbell, @sec:ppp-levy |
| $\rho$ | sıçrama dağılımı | @sec:ppp-levy |
| $\psi(u)$ | bir Lévy sürecinin üssü | @sec:ppp-levy |
| $U_t$, $R$ | bir sigortacının $t$ anındaki rezervi; iflas olasılığının uyarlama katsayısı | @sec:ppp-levy |
