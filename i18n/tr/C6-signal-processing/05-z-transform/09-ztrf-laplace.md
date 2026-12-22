---
title: "Laplace dönüşümü"
source: content/C6-signal-processing/05-z-transform/09-ztrf-laplace.md
source_hash: "037ab918"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonraki hiçbir bölüm, diferansiyel denklemler cildi N4 ile olan bu bağa gerek duymaz.

## Yarı düzlemden diske iki dönüşüm {#sec:ztrf-link-n4 link=N4}

N4'te nedensel bir $v(t)$ fonksiyonunun Laplace dönüşümü $V(s) = \int_0^\infty v(t) e^{-st}\, dt$'dir (@def:lsys-laplace) ve kararlı bir devrenin @eq:lsys-transfer aktarım fonksiyonunun kutupları $\operatorname{Re} s < 0$'dadır. $nT$ zamanlarında örnekler alın. $e^{s_0 t}$ fonksiyonunun dönüşümü $\frac{1}{s - s_0}$'dır ve $e^{s_0 T n}$ örneklerinin z dönüşümü $\frac{1}{1 - e^{s_0 T}/z}$'dir. Demek ki örnekleme $s_0$ kutbunu $z = e^{s_0 T}$'ye götürür. $z = e^{sT}$ dönüşümü sol yarı düzlemi $0$'ı çıkarılmış diske götürür, ama birebir değildir. $s$ ve $s + \frac{2\pi i}{T}$ noktaları aynı $z$'ye gider. Bu, Bölüm 2'deki katlanmadır.

Bilineer dönüşüm başka bir dönüşümdür. $\frac T2$ zaman biriminde $z = \frac{1 + sT/2}{1 - sT/2} = 1 + sT + \frac{(sT)^2}{2} + \frac{(sT)^3}{4} + \cdots$'dır ve bu, 2 mertebesine kadar $e^{sT}$ ile uyuşur. Devrenin denklemlerindeki integrallerin yerine [[trapezoidal-rule|yamuk kuralı]] konduğunda onu elde edersiniz. Birebirdir, dolayısıyla hiçbir şey katlanmaz, ama frekansları büker. $T/RC = 0.1$ olan, Kısım 1.8'deki devre için örneklenmiş kutup $e^{-0.1} = 0.90484$ (@prop:ltis-rc-sampled), bilineer kutup $\frac{0.95}{1.05} = 0.90476$'dır.
