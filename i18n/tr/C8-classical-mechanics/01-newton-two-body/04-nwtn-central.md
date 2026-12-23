---
title: "Açısal momentum ve merkezî kuvvetler"
source: content/C8-classical-mechanics/01-newton-two-body/04-nwtn-central.md
source_hash: "a8860bb1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Güneş bir gezegeni aralarındaki doğru boyunca çeker. Böyle bir kuvvet gezegeni merkezin etrafında döndüremez ve bundan yeni bir sabit çıkar: açısal momentum. Hareketi bir düzlemde tutar ve Kepler'in ikinci yasasını verir. Sonra enerji, hareketi bir serbestlik derecesine indirger [@arnold1989, §§7-8].

## Açısal momentum ve merkezî alanlar

::: definition def:nwtn-angular-momentum (Açısal momentum)
$\mathbf{x}$'teki, kütlesi $m$ olan bir nokta için, @def:cross-product tanımındaki [[cross-product|vektörel çarpım]]la $\mathbf{M} = m \, \mathbf{x} \times \mathbf{x}'$ vektörüne noktanın orijine göre **açısal momentum**u (angular momentum) denir. $\mathbf{x}$'teki bir $\mathbf{F}$ kuvvetinin torku $\mathbf{x} \times \mathbf{F}$'dir.
:::

::: lean def:nwtn-angular-momentum
:::

$\mathbf{x} \times \mathbf{x}'$'nün her elemanı çarpımların bir toplamıdır, dolayısıyla çarpım kuralı geçerlidir. $m\mathbf{x}'' = \mathbf{F}$ ise, @prop:cross-rules gereğince $\mathbf{x}' \times \mathbf{x}' = \mathbf{0}$ olduğundan
$$ \mathbf{M}' = m \, \mathbf{x}' \times \mathbf{x}' + m \, \mathbf{x} \times \mathbf{x}'' = \mathbf{x} \times \mathbf{F} . $$ {#eq:nwtn-torque}

::: definition def:nwtn-central-force (Merkezî kuvvet)
$f$, $(0, \infty)$ üzerinde $C^1$ sınıfından olmak üzere, $\mathbb{R}^3 \setminus \{\mathbf{0}\}$ üzerindeki bir $\mathbf{F}(\mathbf{x}) = f(\lvert \mathbf{x} \rvert) \, \mathbf{x}/\lvert \mathbf{x} \rvert$ alanına **merkezî kuvvet** (central force) denir.
:::

::: lean def:nwtn-central-force
:::

Merkezî bir kuvvet korunumludur: $U(r) = -\int_1^r f(s) \, ds$ ve $r = \lvert \mathbf{x} \rvert$ ile $-\nabla U(r) = -U'(r) \, \mathbf{x}/r = \mathbf{F}$'dir. Tersine, $C^2$ sınıfından her $U(\lvert \mathbf{x} \rvert)$ potansiyel enerjisi $f = -U'$ ile merkezî bir kuvvet verir.

::: proposition prop:nwtn-central-planar (Merkezî bir alandaki hareket düzlemseldir)
Bir nokta merkezî bir alanda hareket etsin. O zaman:

1. $\mathbf{M}$ açısal momentumu sabittir;
2. $\mathbf{M} \ne \mathbf{0}$ ise hareket, $\mathbf{0}$'dan geçen ve $\mathbf{M}$'ye ortogonal olan düzlemdedir;
3. $\mathbf{M} = \mathbf{0}$ ise hareket, $\mathbf{0}$'dan geçen bir doğru üzerindedir.
:::

::: proof
1. Kuvvet, $c = f(r)/r$ ile $c\mathbf{x}$'tir ve $\mathbf{x} \times (c\mathbf{x}) = c(\mathbf{x} \times \mathbf{x}) = \mathbf{0}$'dır. Demek ki @eq:nwtn-torque gereğince $\mathbf{M}' = \mathbf{0}$'dır.

2. @prop:cross-orthogonal gereğince $\mathbf{x} \cdot (\mathbf{x} \times \mathbf{x}') = 0$'dır, dolayısıyla her anda $\mathbf{x}(t) \cdot \mathbf{M} = 0$'dır.

3. Bu madde @exr:nwtn-central-planar alıştırmasıdır.
:::

::: lean prop:nwtn-central-planar
:::

@exr:nwtn-lean-torque, $\mathbf{x} \times (c\mathbf{x}) = \mathbf{0}$ adımını Lean ile kontrol eder. Bundan sonra $M > 0$ ile $\mathbf{M} = M\mathbf{e}_3$ olsun. Hareket $x_3 = 0$ düzlemindedir ve $\mathbf{x} \times \mathbf{x}' \ne \mathbf{0}$ olduğundan $\mathbf{x} \ne \mathbf{0}$'dır. Demek ki $C^2$ sınıfından öyle $r(t) > 0$ ve $\theta(t)$ kutupsal koordinatları vardır ki $\mathbf{x} = r\mathbf{e}_r$'dir; burada $\mathbf{e}_r = (\cos\theta, \sin\theta, 0)$ ve $\mathbf{e}_\theta = (-\sin\theta, \cos\theta, 0)$'dır. O zaman
$$ \mathbf{x}' = r' \mathbf{e}_r + r\theta' \mathbf{e}_\theta , \qquad \mathbf{x}'' = (r'' - r\theta'^2) \mathbf{e}_r + (2r'\theta' + r\theta'') \mathbf{e}_\theta , $$ {#eq:nwtn-polar-velocity}
ve $\mathbf{x} \times \mathbf{x}' = r^2\theta' \mathbf{e}_3$'tür. Demek ki
$$ M = m r^2 \theta' . $$ {#eq:nwtn-m-polar}
Açı artar ve $r$'nin küçük olduğu yerde hızlı döner.

## Kepler'in ikinci yasası

$\theta$ açısı artar, dolayısıyla $r$, $\theta$'nın bir fonksiyonudur. $t_0 < t_1$ anları arasında açı en çok $2\pi$ kadar büyürse, $\mathbf{0}$'dan $\mathbf{x}$'e giden doğru parçası, alanı $f = 1$ ile @thm:polar-integral gereğince şu olan bir bölgeyi tarar:
$$ S = \int_{\theta(t_0)}^{\theta(t_1)} \frac12 r^2 \, d\theta = \int_{t_0}^{t_1} \frac12 r^2 \theta' \, dt . $$

::: corollary cor:nwtn-areal (Kepler'in ikinci yasası)
Merkezî bir alanda, merkezden noktaya giden doğru parçası, $S' = M/(2m)$ hızıyla, eşit zamanlarda eşit alanlar tarar.
:::

::: proof
@eq:nwtn-m-polar gereğince $\frac12 r^2 \theta' = M/(2m)$ sabittir. Açının $2\pi$'den çok büyüdüğü bir süre, daha kısa sürelerin toplamıdır.
:::

::: lean cor:nwtn-areal
:::

Yasa her merkezî alanda geçerlidir. @fig:nwtn-areal onu @fig:nwtn-opening içindeki örnek yörünge üzerinde gösteriyor; burada $m = 1$, $\mathbf{M} = \mathbf{x}_0 \times \mathbf{v}_0 = (0, 0, 1.2)$ ve hız $0.6$'dır.

::: figure fig:nwtn-areal {fig=c8-nwtn-areal width=0.8}
Örnek yörünge üzerinde Kepler'in ikinci yasası. Gölgeli her dilim, $T = 14.993321$ periyot olmak üzere, $T/12$ sürede taranır. Odağın yakınındaki dilimler kısa ve geniş, uzağındakiler uzun ve dardır. Altısının da alanı $10^{-6}$ duyarlıkla $MT/24 = 0.749666$'dır.
:::

## Etkin potansiyel

::: definition def:nwtn-effective-potential (Etkin potansiyel)
Potansiyel enerjisi $U(r)$ olan merkezî alanda, kütlesi $m$ ve açısal momentumu $M > 0$ olan bir nokta için $U_{\mathrm{eff}}(r) = U(r) + M^2/(2mr^2)$ fonksiyonuna **etkin potansiyel** (effective potential) denir.
:::

::: lean def:nwtn-effective-potential
:::

Yeni terim, dönmenin @eq:nwtn-m-polar ile $r$'nin bir fonksiyonu olarak yazılmış $\frac12 m r^2\theta'^2$ kinetik enerjisidir.

::: proposition prop:nwtn-effective-potential (Bir serbestlik derecesine indirgeme)
$r(t)$ uzaklığı şu denkleme uyar:
$$ m r'' = -U_{\mathrm{eff}}'(r) , $$ {#eq:nwtn-radial}
enerji $E = \frac12 m r'^2 + U_{\mathrm{eff}}(r)$'dir ve açı $\theta' = M/(mr^2)$'den çıkar. Hareket $U_{\mathrm{eff}}(r) \le E$ olan yerde kalır.
:::

::: proof
@eq:nwtn-polar-velocity gereğince $m\mathbf{x}'' = -U'(r)\mathbf{e}_r$'nin $\mathbf{e}_r$ bileşeni $m(r'' - r\theta'^2) = -U'(r)$'dir. @eq:nwtn-m-polar gereğince $m r\theta'^2 = M^2/(mr^3)$'tür, dolayısıyla $m r'' = -U'(r) + M^2/(mr^3) = -U_{\mathrm{eff}}'(r)$'dir. Ayrıca $\lvert \mathbf{x}' \rvert^2 = r'^2 + r^2\theta'^2$'dir, dolayısıyla $E = \frac12 m r'^2 + M^2/(2mr^2) + U(r)$'dir.
:::

::: lean prop:nwtn-effective-potential
:::

Demek ki @sec:nwtn-one-degree kısmı $r$'ye uygulanır. $r_{\min} < r_{\max}$ noktalarında $U_{\mathrm{eff}} = E$, bunların arasında $U_{\mathrm{eff}} < E$ ve $U_{\mathrm{eff}}'(r_{\min}) < 0 < U_{\mathrm{eff}}'(r_{\max})$ ise, @prop:nwtn-period gereğince $r$, $r_{\min}$ ve $r_{\max}$ dönüş noktaları arasında salınır.

::: example ex:nwtn-running-effective (Örnek yörünge)
Örnek yörüngede $m = 1$, kuvvet $-\mathbf{x}/\lvert\mathbf{x}\rvert^3$, dolayısıyla $U = -1/r$, ve $M = 1.2$'dir. Demek ki $U_{\mathrm{eff}} = -1/r + 0.72/r^2$ ve $E = 0.72 - 1 = -0.28$'dir. Dönüş noktaları $0.28 r^2 - r + 0.72 = 0$ denklemini çözer, dolayısıyla $r = (1 \pm 0.44)/0.56$'dır: $r_{\min} = 1$ ve $r_{\max} = 18/7 = 2.571429$. $U_{\mathrm{eff}}$'in minimumu $r = 1.44$'tedir ve değeri $-0.347222$'dir. @fig:nwtn-effective-potential grafiği gösteriyor.
:::

::: figure fig:nwtn-effective-potential {fig=c8-nwtn-effective-potential width=0.85}
Örnek yörüngenin $-1/r + 0.72/r^2$ etkin potansiyeli (vurgu renginde), $U = -1/r$'nin (kesikli) üstünde. $E = -0.28$ düzeyi onu $r = 1$ ve $r = 2.571429$ dönüş noktalarında keser.
:::

::: example ex:nwtn-circular (Çembersel bir yörünge)
Yarıçapı $r_0$ olan çembersel bir yörüngede $r$ sabittir, dolayısıyla $U_{\mathrm{eff}}'(r_0) = 0$'dır. $U = -k/r$ için bu, $k/r_0^2 = M^2/(m r_0^3)$ demektir. O zaman $v = r_0\theta' = M/(m r_0)$ hızı, kütlesi $m_0$ olan bir merkez için, $k = G m_0 m$ ile şudur:
$$ v = \sqrt{\frac{k}{m r_0}} = \sqrt{\frac{G m_0}{r_0}} $$
Örnek yörüngenin birimlerinde $r_0 = 1$'deki çembersel hız $1$'dir. Örnek yörünge daha hızlı başlar, dolayısıyla merkezden uzaklaşarak yükselir.
:::

::: pitfall pit:nwtn-m-zero (Sıfır açısal momentum)
$\mathbf{M} = \mathbf{0}$ için nokta, merkezden geçen bir doğru üzerinde hareket eder. Çeken bir alanda, kuvvetin tanımlı olmadığı merkeze düşebilir; o zaman çözüm sona erer. Bu kısmın kutupsal koordinatları $M > 0$ gerektirir.
:::

::: check chk:nwtn-central
1. $(2, 0, 0)$'daki bir birim kütlenin hız vektörü $(0, 0.5, 0.5)$'tir. $\mathbf{M}$'yi ve merkezî bir alandaki hareketinin düzlemini bulun.
2. Örnek yörünge, $a = 25/14$ ve $b = 1.603567$ ile alanı $\pi ab$ olan elipsinin tamamını ne kadar sürede tarar?
3. $U = -1/r$, $m = 1$ ve $M = 1$ için $U_{\mathrm{eff}}$'in minimumu nerededir ve oradaki çembersel yörüngenin enerjisi nedir?
:::
