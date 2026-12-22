---
title: "Özet"
source: content/N7-functional-analysis/10-compact-spectral-theorem/summary.md
source_hash: "4c5a8d18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Kompakt öz-eşlenik bir operatörün $\lVert T \rVert$ ya da $-\lVert T \rVert$ özdeğeri vardır (@prop:cst-norm-eigenvalue). Demek ki $T x = \sum_n \mu_n \langle e_n, x \rangle e_n$ ve $\mu_n \to 0$ olan ortonormal bir özvektörler dizisi vardır (@thm:cst-spectral). Ayrılabilir bir uzayda özvektörlerin tam bir sistemi vardır (@cor:cst-eigenbasis).
- Pozitif özdeğerler, Rayleigh bölümünün minimumlarının maksimumlarıdır (@prop:cst-rayleigh-bound, @thm:cst-min-max). Rayleigh-Ritz sınırları bir alt uzay üzerindeki bir matris probleminden gelir (@alg:cst-rayleigh-ritz).
- Fonksiyonlar özdeğerler üzerinde etki eder (@eq:cst-function) ve pozitif bir operatörün tek bir pozitif karekökü vardır (@prop:cst-square-root). $s_n(T)$ tekil değerleri, $T^* T$'nin özdeğerlerinin karekökleridir (@def:cst-singular-values) ve Schmidt açılımını verirler (@thm:cst-schmidt).
- Bir Hilbert-Schmidt operatörü için $\sum_n \lVert T u_n \rVert^2 < \infty$'dur (@def:cst-hilbert-schmidt). Böyle bir operatör kompakttır ve $\lVert T \rVert_{\mathrm{HS}}^2 = \sum_n s_n^2$ olur (@prop:cst-hs-compact). $L^2[0, 1]$ üzerinde bunlar, çekirdekleri karesi integrallenebilir olan integral operatörleridir (@thm:cst-hilbert-schmidt-kernel).
- Bir Mercer çekirdeğinin (@def:cst-positive-kernel) özfonksiyon serisi düzgün yakınsar ve özdeğerlerin toplamı köşegenin integralidir (@thm:cst-mercer). $\sum_n s_n < \infty$ olan bir operatör iz sınıfındandır (@def:cst-trace-class).
- $f - \lambda T f = g$ denklemi, $1/\lambda$ bir özdeğer iken bir koşulla, özfonksiyonlarla çözülür (@thm:cst-hilbert-schmidt-solution). Telin, $t$'nin altında $N(t) = \lfloor \sqrt t/\pi \rfloor$ özdeğeri vardır (@prop:cst-weyl-string).
- Düzgün bir Sturm-Liouville probleminin Green operatörü $L^2_w$ üzerinde kompakt ve öz-eşleniktir, dolayısıyla özfonksiyonlar tamdır (@prop:cst-sturm-liouville) ve N4'ün min-max formülü geçerlidir (@prop:cst-strm-minmax).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mu_n$, $e_n$ | kompakt öz-eşlenik bir operatörün sıfırdan farklı özdeğerleri ve ortonormal özvektörler | @sec:cst-theorem |
| $R_T(x)$ | $\langle x, T x \rangle / \langle x, x \rangle$ Rayleigh bölümü | @sec:cst-min-max |
| $\mu_n^{+}$, $e_n^+$ | azalan sırada pozitif özdeğerler ve özvektörleri | @sec:cst-min-max |
| $f(T)$ | kompakt öz-eşlenik bir operatörün bir fonksiyonu | @sec:cst-functions |
| $s_n(T)$ | kompakt bir operatörün tekil değerleri | @sec:cst-functions |
| $\tilde e_n$ | Schmidt açılımının $T e_n / s_n$ vektörleri | @sec:cst-functions |
| $\lVert T \rVert_{\mathrm{HS}}$ | Hilbert-Schmidt normu | @sec:cst-hilbert-schmidt |
| $\operatorname{tr} T$ | pozitif bir iz sınıfı operatörün izi | @sec:cst-mercer |
| $N(t)$ | $\lambda \le t$ özdeğerlerinin sayısı | @sec:cst-integral-equations |
| $T_G$ | bir Sturm-Liouville probleminin Green operatörü | @sec:cst-link-n4 |
| $L^2_w$ | $w$ ağırlığıyla $L^2[a, b]$ | @sec:cst-link-n4 |
| $D(y, z)$ | bir Sturm-Liouville probleminin enerji formu | @sec:cst-link-n4 |
