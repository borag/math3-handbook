---
title: Özet
source: content/N5-complex-analysis/06-residues/summary.md
source_hash: "f3849c81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $f$ fonksiyonunun $a$ yalıtılmış tekil noktasındaki rezidüsü, Laurent serisinin $c_{-1}$ katsayısıdır ve $\oint_{C(a, r)} f \, dz = 2\pi i \operatorname{Res}(f, a)$ olur (@def:res-residue).
- Basit bir kutupta rezidü $\lim (z - a) f(z)$ değeridir. $f = \frac{g}{h}$ olup $h$ fonksiyonunun basit bir sıfırı varsa rezidü $\frac{g(a)}{h'(a)}$ olur (@prop:res-simple-pole). Mertebesi $m$ olan bir kutupta rezidü, $(z - a)^m f$ fonksiyonunun $m - 1$ türevinden (@prop:res-higher-pole) ya da kısa bir seriden bulunur.
- Rezidü teoremi (@thm:res-residue-theorem): $\oint_\Gamma f \, dz = 2\pi i \sum n(\Gamma, a) \operatorname{Res}(f, a)$. $\infty$ noktasındaki rezidü (@def:res-residue-infinity) ile birlikte, bir rasyonel fonksiyonun rezidüleri toplamı $0$ eder (@thm:res-sphere-sum).
- Bir periyot üzerinde $R(\cos \theta, \sin \theta)$ integralleri, birim çember üzerindeki integrallere dönüşür (@prop:res-trigonometric).
- $\deg Q \ge \deg P + 2$ olan bir rasyonel fonksiyon için, yay üzerindeki integral $0$'a yakınsadığından doğru üzerindeki integral, üst yarı düzlemdeki rezidülerin toplamının $2\pi i$ katıdır (@prop:res-arc-estimate, @prop:res-rational).
- Jordan lemması (@thm:res-jordan-lemma), $f(z) e^{iaz}$ için yay integralini $\frac{\pi}{a} M(R)$ ile sınırlar ve rasyonel fonksiyonların Fourier integrallerini verir.
- Doğru üzerindeki bir kutuptan küçük bir yarım çemberle kaçınılır. Bu yarım çember saat yönünde dönerse kutbun rezidüsünün $-\pi i$ katını verir (@lem:res-small-arc). Bu, $\int_0^\infty \frac{\sin x}{x} \, dx = \frac{\pi}{2}$ eşitliğini ispatlar (@prop:res-dirichlet-integral) ve esas değerleri tanımlar (@def:res-principal-value).
- Bir dikdörtgen, Gauss integralini paralel bir doğruya taşır ve onun Fourier dönüşümünü verir (@prop:res-gaussian-fourier).
- Bir dal kesimi çevresindeki anahtar deliği konturu $\int_0^\infty \frac{x^{a-1}}{1 + x} \, dx = \frac{\pi}{\sin \pi a}$ sonucunu verir (@prop:res-keyhole).
- $\pi \cot \pi z$ fonksiyonunun her tam sayıda rezidüsü $1$'dir ve $C_N$ karelerinde sınırlıdır. Bu yüzden $\sum f(n)$, $\pi f(z) \cot \pi z$ fonksiyonunun $f$'nin kutuplarındaki rezidülerinin toplamının eksilisidir (@thm:res-series-sum). Bu, $\sum \frac{1}{n^2} = \frac{\pi^2}{6}$ sonucunu verir (@prop:res-basel).
- Açısı $\frac{\pi}{4}$ olan bir daire dilimi, değeri $\sqrt{\pi/8}$ olan Fresnel integrallerini verir (@prop:res-fresnel).
- Bir rezidü, küçük bir çember üzerinde yamuk kuralıyla sayısal olarak hesaplanabilir ve gerçek integraller sayısal integralle kontrol edilebilir (@alg:res-numeric).
