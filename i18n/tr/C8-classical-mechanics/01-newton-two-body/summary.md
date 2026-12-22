---
title: "Özet"
source: content/C8-classical-mechanics/01-newton-two-body/summary.md
source_hash: "839a6563"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Galilei dönüşümleri zaman aralıklarını ve eşzamanlı olayların uzaklıklarını korur. Her biri bir düzgün hareket, bir kaydırma ve bir dönmedir (@prop:nwtn-galilean-structure). Değişmezlik, kapalı bir sistemin kuvvetlerini yalnızca farklara bağlı olmaya zorlar (@prop:nwtn-galilean-invariance).
- @eq:nwtn-newton Newton denklemlerinin her başlangıç durumu için bir hareketi vardır. Kuvvetleri zıt çiftler hâlinde gelen kapalı bir sistem doğrusal momentumunu (@prop:nwtn-momentum), korunumlu bir sistem ise toplam enerjisini (@thm:nwtn-energy) korur.
- Bir serbestlik derecesiyle periyot, @eq:nwtn-period integralidir. Sarkaçta $T(A) = 4K(\sin(A/2))$ ve $T(\pi/2) = 7.416299$'dur (@prop:nwtn-pendulum-period).
- Merkezî bir alanda $\mathbf{M}$ sabittir, hareket düzlemseldir (@prop:nwtn-central-planar) ve eşit zamanlarda eşit alanlar taranır (@cor:nwtn-areal). Uzaklık $U_{\mathrm{eff}}$ içinde hareket eder (@prop:nwtn-effective-potential).
- İki cisim, kütlesi $\mu$ indirgenmiş kütlesi olan bir cisme indirgenir (@thm:nwtn-two-body).
- Kepler yörüngeleri $r = p/(1 + e\cos(\theta - \theta_0))$ konikleridir (@thm:nwtn-kepler-orbit) ve $T = 2\pi\sqrt{ma^3/k}$'dir (@prop:nwtn-third-law).
- $\mathbf{A}$ Runge-Lenz vektörü sabittir (@thm:nwtn-runge-lenz) ve yörüngeyi verir (@cor:nwtn-orbit-from-a). $\mathbf{M} \ne \mathbf{0}$ olan bütün sınırlı yörüngeleri yalnızca $-k/r$ ve $ar^2$ kapatır (@thm:nwtn-bertrand).
- $u - e\sin u = n(t - t_0)$ Kepler denkleminin (@prop:nwtn-kepler-equation) bir kökü vardır (@prop:nwtn-kepler-unique); onu @alg:nwtn-kepler-equation bulur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbf{M}$, $M$ | açısal momentum ve uzunluğu | @sec:nwtn-central |
| $U_{\mathrm{eff}}$ | etkin potansiyel | @sec:nwtn-central |
| $\mu$ | indirgenmiş kütle | @sec:nwtn-two-body |
| $k$, $p$, $e$ | $-k/r$'nin sabiti, parametre ve dış merkezlik | @sec:nwtn-kepler |
| $\mathbf{A}$ | Runge-Lenz vektörü | @sec:nwtn-runge-lenz |
| $u$, $\ell$, $n$ | eksantrik anomali, ortalama anomali ve ortalama hareket | @sec:nwtn-kepler-equation |
