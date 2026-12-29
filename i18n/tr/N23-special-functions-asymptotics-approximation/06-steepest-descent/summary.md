---
title: Özet
source: content/N23-special-functions-asymptotics-approximation/06-steepest-descent/summary.md
source_hash: "bdc47bf3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Büyük bir $x$ ile $\int g \, e^{xf}$ integrali birkaç noktanın yakınında yaşar: gerçek bir üssün maksimumları, sanal bir üs için durağan noktalar ve uç noktalar, holomorf bir üs için eyer noktaları (@sec:sdpt-opening).
- Bir uç noktada Laplace yöntemi: $\varphi(t) - \varphi(a) \sim \sum p_n (t - a)^{n+\mu}$ ve $g(t) \sim \sum q_n (t - a)^{n+\alpha-1}$ ise, $g \, e^{-x\varphi}$'nin integralinin $x^{-(n+\alpha)/\mu}$ kuvvetlerine göre bir açılımı vardır (@thm:sdpt-laplace). İspat $\varphi$'yi değişken alır ve Watson lemmasını kullanır.
- Bir $c$ iç minimumunda değer, açık bir $A$ ile $e^{-x\varphi(c)} \sqrt{\frac{2\pi}{x\varphi''(c)}} \, \big( g(c) + \frac Ax + O(x^{-2}) \big)$'dir (@cor:sdpt-interior). $\mathbb{R}^d$'de çarpan $\frac{(2\pi/x)^{d/2}}{\sqrt{\det H}}$'dir (@thm:sdpt-laplace-many).
- $\varphi' \ne 0$ ise kısmi integrasyon, uç noktaların $\frac1x$ mertebeli terimlerini verir (@prop:sdpt-endpoints). Bir $c$ durağan noktası $g(c) \, e^{ix\varphi(c) + i\sigma\pi/4} \sqrt{\frac{2\pi}{x|\varphi''(c)|}}$ terimini ve tam bir açılım verir (@thm:sdpt-stationary). Bir uç noktada baş terim bunun yarısıdır (@cor:sdpt-half).
- $f''(z_0) \ne 0$ olan bir $z_0$ eyer noktasında $\operatorname{Re} f$'nin düzey kümesi, dik açıyla kesişen iki eğriden oluşur. Aralarında iki vadi ve iki tepe vardır ve en dik iniş yolu vadilerden geçer (@prop:sdpt-saddle-shape).
- En dik iniş yöntemi: yol $z_0$'dan geçerek bir vadiden ötekine gidiyorsa ve $\operatorname{Re} f$ yolun geri kalanında daha alçaksa, integral $e^{xf(z_0)} \sqrt{\frac{2\pi}{-xf''(z_0)}} \, \big( g(z_0) + O(\frac1x) \big)$'dir (@thm:sdpt-saddle). Kökün işaretini yolun yönü verir.
- $\zeta = \frac23 x^{3/2}$ ile, tam açılımlarıyla birlikte, $\mathrm{Ai}(x) \sim \frac{e^{-\zeta}}{2\sqrt\pi \, x^{1/4}}$ ve $\mathrm{Bi}(x) \sim \frac{e^\zeta}{\sqrt\pi \, x^{1/4}}$'dir. Negatif eksen üzerinde fonksiyonlar $\zeta - \frac\pi4$ fazıyla salınır (@thm:sdpt-airy).
- Sabit $\alpha > 0$ için $J_n(n / \cosh\alpha)$ Bessel fonksiyonu üstel olarak küçüktür (@thm:sdpt-debye). $\alpha = 0$'da iki eyer noktası buluşur ve $J_n(n)$, $n^{-1/3}$ mertebesindedir (@prop:sdpt-cauchy-bessel).
- Bir parametre eyer noktasını bir uç noktaya götürdüğünde bir açılım geçerliliğini yitirebilir. $\operatorname{erfc}$ içeren düzgün bir açılım bütün konumlar için aynı anda geçerlidir (@thm:sdpt-uniform-erfc). İki eyer noktası buluşursa bu işi Airy fonksiyonları yapar (@rem:sdpt-cfu).
- Yamuk kuralı bir en dik iniş yolu üzerinde hızlı yakınsar (@sec:sdpt-computing). Bir eyer noktası yalnızca yol ondan geçmek zorundaysa sayılır (@pit:sdpt-not-crossed).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $I_n$ | $(1 - t^2)^n$'nin $[-1, 1]$ üzerindeki integrali | @sec:sdpt-opening |
| $\varphi$ | $e^{-x\varphi}$ ya da $e^{ix\varphi}$ içindeki gerçek üs ya da faz | @sec:sdpt-opening |
| $c_n$ | Laplace açılımının katsayıları | @sec:sdpt-laplace |
| $\varphi_k$ | minimumdaki $\varphi^{(k)}(c)$ türevi | @sec:sdpt-laplace |
| $A$ | bir iç minimumda ilk düzeltmenin katsayısı | @sec:sdpt-laplace |
| $H$ | $\varphi$'nin minimumdaki Hesse matrisi | @sec:sdpt-laplace-use |
| $\sigma$ | durağan noktada $\varphi''$'nün işareti | @sec:sdpt-stationary |
| $z_0$ | holomorf bir fonksiyonun bir eyer noktası | @sec:sdpt-paths |
| $\omega$ | yolun bir eyer noktasındaki birim yönü | @sec:sdpt-paths |
| $\zeta$ | Airy fonksiyonlarının $\frac23 x^{3/2}$ değişkeni | @sec:sdpt-airy |
| $u_k$ | $\mathrm{Ai}$ ve $\mathrm{Bi}$'nin açılımlarındaki katsayılar | @sec:sdpt-airy |
| $C$ | $\mathrm{Ai}$ integralinin yolu | @sec:sdpt-airy |
| $D_\pm$ | $\mathrm{Bi}$ integralinin iki yolu | @sec:sdpt-airy |
| $h$ | yamuk kuralının adımı | @sec:sdpt-computing |
| $N$ | yamuk kuralındaki değerlerin sayısı | @sec:sdpt-computing |
