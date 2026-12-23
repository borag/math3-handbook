---
title: "Özet"
source: content/N13-harmonic-analysis/09-weights/summary.md
source_hash: "76b83eb0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $|x|^a$ ağırlığı $L^p$ üzerinde ancak ve ancak $-n < a < n(p-1)$ ise sınırlı bir maksimal fonksiyon verir (@prop:hwt-power).
- $A_p$ koşulu, $v = w^{1-p'}$ dual ağırlığı ile, $w_Q \, (v_Q)^{p-1}$'i bütün küpler üzerinde sınırlar (@def:hwt-ap). $A_1$ koşulu hemen her yerde $Mw \le Cw$'dir (@def:hwt-a1).
- $A_p$, $1 \le p < \infty$ için $M$'nin $L^p(w)$ üzerindeki zayıf sınırına (@thm:hwt-weak), $1 < p < \infty$ için de güçlü sınırına (@thm:hwt-muckenhoupt) denktir.
- Her $A_p$ ağırlığının ters Hölder özelliği vardır (@thm:hwt-reverse-holder). Demek ki $w$, bir $q < p$ için $A_q$'dadır.
- Rubio de Francia algoritması $A_1$'de majorantlar verir (@lem:hwt-algorithm). Her $A_p$ ağırlığı, $A_1$'deki $w_1$ ve $w_2$ ağırlıklarıyla, $w_1 w_2^{1-p}$'dir (@thm:hwt-jones).
- Bir $A_2$ ağırlığının logaritması BMO'dadır. Gerçek $b \in \mathrm{BMO}$ ve küçük $c > 0$ için $e^{cb}$ fonksiyonu bir $A_2$ ağırlığıdır (@prop:hwt-log).
- Calderón-Zygmund operatörleri $w \in A_p$ ve $1 < p < \infty$ için $L^p(w)$ üzerinde sınırlıdır (@thm:hwt-singular). Hilbert dönüşümü için koşul gereklidir (@prop:hwt-necessary).
- Bütün $W \in A_r$ ve tek bir $r$ için $L^r(W)$ üzerindeki sınırlar, bütün $w \in A_p$ ve bütün $p$'ler için $L^p(w)$ üzerinde sınırlar (@thm:hwt-extrapolation) ve diziler için sınırlar (@cor:hwt-vector) verir.
- $M$'nin $L^p(w)$ üzerindeki normu en çok $C [w]_{A_p}^{1/(p-1)}$'dir (@thm:hwt-buckley). Seyrek bir operatörün $L^2(w)$ üzerindeki normu en çok $\frac4\eta [w]_{A_2}$'dir (@thm:hwt-sparse).

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $w(E)$ | $w$ ağırlığının $E$ üzerindeki integrali | @sec:hwt-opening |
| $L^p(w)$ | $w \, dx$ ölçüsünün $L^p$ uzayı | @sec:hwt-opening |
| $[w]_{A_p}$ | $w$'nin $A_p$ karakteristiği | @sec:hwt-condition |
| $v$ | $w^{1-p'}$ dual ağırlığı | @sec:hwt-condition |
| $M_\mu$ | $\mu$ ölçüsünün maksimal fonksiyonu | @sec:hwt-weak |
| $D$, $\theta$ | @eq:hwt-a-infinity eşitsizliğinin sabitleri | @sec:hwt-reverse-holder |
| $\mathcal{R} h$ | Rubio de Francia algoritmasının toplamı | @sec:hwt-factors |
| $M^\tau$ | $\mathcal{D}^\tau$ ızgarası üzerindeki maksimal fonksiyon | @sec:hwt-sharp |
| $\mathcal{A}_{\mathcal{S}}$ | $\mathcal{S}$ ailesinin seyrek operatörü | @sec:hwt-sharp |
