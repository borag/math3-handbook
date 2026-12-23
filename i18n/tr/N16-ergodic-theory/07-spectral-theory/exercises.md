---
title: "Alıştırmalar"
source: content/N16-ergodic-theory/07-spectral-theory/exercises.md
source_hash: "2ec6239f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:kpm-three-points {level=1}
$\mathbb{Z}/3$ üzerinde eşit ağırlıklarla $T(x) = x + 1$ ve $f = 1_{\{0\}}$ olsun. $\sigma_f$'yi bulun.
:::

::: exercise exr:kpm-mass {level=1}
$\sigma_f$'nin toplam kütlesinin $\lVert f \rVert^2$ olduğunu ve yalnızca $f = 0$ için $\sigma_f = 0$ olduğunu ispatlayın.
:::

::: exercise exr:kpm-half {level=1}
$\delta_{1/2}$'nin ve $\frac12(\delta_0 + \delta_{1/2})$'nin Fourier katsayılarını bulun.
:::

::: exercise exr:kpm-geometric {level=1}
$\mathbb{T}$ üzerinde hangi ölçünün katsayıları $2^{-\lvert n \rvert}$'dir? Yoğunluğunun en küçük ve en büyük değerini bulun.
:::

::: exercise exr:kpm-two-functions {level=2}
$U$ üniter olsun. Bütün $f, g$ için $\sigma_{f+g} + \sigma_{f-g} = 2\sigma_f + 2\sigma_g$ olduğunu ispatlayın. $Z(f) \perp Z(g)$ ise $\sigma_{f+g} = \sigma_f + \sigma_g$ olduğunu gösterin ve bunun geçerli olmadığı $f \perp g$ vektörleri bulun.
:::

::: exercise exr:kpm-shifted {level=2}
Her $U$ izometrisi için $\sigma_{Uf} = \sigma_f$ olduğunu ispatlayın. $\sigma_{f + Uf}$'nin $\sigma_f$'ye göre yoğunluğunu bulun.
:::

::: exercise exr:kpm-two-atoms {level=2}
$a \ne b$ ile $\sigma = p\delta_a + q\delta_b$ olsun. $\sigma$ için @thm:kpm-wiener teoreminin 2. maddesini bir geometrik toplamla ispatlayın ve $N$'deki hata için bir sınır verin.
:::

::: exercise exr:kpm-two-rotations {level=2}
$\alpha, \beta$ irrasyonel olsun. $\mathbb{T}$'nin $\alpha$ kadar ve $\beta$ kadar dönmelerinin, ancak ve ancak $1$ modülünde $\beta = \alpha$ ya da $\beta = -\alpha$ ise sıfır ölçülü kümeler farkıyla izomorf olduğunu ispatlayın.
:::

::: exercise exr:kpm-morse-limit {level=2}
Thue-Morse dizisinin $\gamma(n)$ korelasyonlarının $0$'a yakınsamadığını ispatlayın. $\gamma(n) = 0$ olan sonsuz sayıda $n$ bulun.
:::

::: exercise exr:kpm-riemann-lebesgue {level=3}
1. $\sigma$'nın $L^1(\mathbb{T})$ içinde bir yoğunluğu olsun. $\hat\sigma(n) \to 0$ olduğunu ispatlayın.
2. $T$ standart bir uzay üzerinde tersinir olsun ve $f$, $L^2_0(\mu)$ üzerinde $U$ için maksimal tipte olsun. $\sigma_f$'nin yoğunluğu varsa $T$'nin karıştırıcı olduğunu ispatlayın.
:::

::: exercise exr:kpm-multiplicative {level=3}
$W : L^2(\nu) \to L^2(\mu)$, standart uzaylar üzerindeki iki sistemin bir spektral izomorfizması olsun. $W$ ve $W^{-1}$'in sınırlı fonksiyonları sınırlı fonksiyonlara götürdüğünü ve sınırlı $g, h$ için $W(gh) = Wg \cdot Wh$ olduğunu varsayın. Sistemlerin sıfır ölçülü kümeler farkıyla izomorf olduğunu ispatlayın.
:::

::: exercise exr:kpm-odometer {level=3}
$2$ tabanındaki odometrenin (@def:uqe-odometer) spektrumunun ayrık olduğunu ve özdeğerlerinin, $k \ge 0$ için mertebeleri $2^k$ olan birim kökler olduğunu ispatlayın.
:::

::: exercise exr:kpm-factor {level=3}
Ayrık spektrumlu ergodik bir sistemin her çarpanının spektrumunun ayrık olduğunu ispatlayın. $P_a$ izdüşümlerini kullanın.
:::

::: exercise exr:kpm-splitting {level=3}
@prop:kpm-splitting önermesini ispatlayın.
:::

::: exercise exr:kpm-wiener-wintner {level=4 source=wienerwintner1938}
$n_j = 3^j$ olsun ve $a_1, a_2, \dots$, $[-1, 1]$ içinde sayılar olsun. $\sigma_J$, yoğunluğu $\prod_{j \le J} (1 + a_j \cos 2\pi n_j x)$ olan ölçü olsun.

1. $\sigma_J$'nin bir $\sigma$ olasılık ölçüsüne zayıf yakınsadığını ispatlayın ve katsayılarını bulun.
2. $a_j \to 0$ olsun. $\hat\sigma(n) \to 0$ olduğunu, dolayısıyla $\sigma$'nın atomu olmadığını ispatlayın.
3. $\sum a_j^2 = \infty$ olsun. $\sigma \perp m$ olduğunu ispatlayın.
4. Bütün $\varphi$ ve $\psi$ vektörleri için $\langle U^n\varphi, \psi \rangle \to 0$ olan ve her $\varphi$ için $\sigma_\varphi \perp m$ olan üniter bir $U$ operatörü bulun.
:::

::: exercise exr:kpm-every-group {level=4 source=halmosvonneumann1942}
$\Lambda$, $\mathbb{S}^1$'in sayılabilir bir alt grubu olsun. $\Lambda$'nın, ayrık spektrumlu ergodik bir sistemin özdeğerlerinin grubu olduğunu ispatlayın.
:::

::: exercise exr:kpm-rudin-shapiro {level=2 compute=true source=rudin1959}
$2$ tabanındaki $k$ içinde $11$ kelimesi çift sayıda kez geçiyorsa $r_k = 1$, yoksa $r_k = -1$ olsun. $N = 2^{14}$ için periodogramı $2N$ noktada hesaplayın ve onu Thue-Morse dizisininkiyle karşılaştırın. İkinin her $N$ kuvveti için $I_N \le 2$ olduğunu ispatlayın.
:::

::: exercise exr:kpm-lean {level=2 lean=true}
$U$, karmaşık bir $H$ iç çarpım uzayının kendisi üzerine doğrusal bir izometrisi, $f \in H$ ve $n \in \mathbb{Z}$ için $a(n) = \langle U^n f, f \rangle$ olsun. Tam sayıların her sonlu kümesi ve bütün $c_i \in \mathbb{C}$ için $\sum_{i,j} c_i \overline{c_j} \, a(i - j)$'nin bir normun karesi olduğunu Lean'de ispatlayın.
:::

## Konuşalım

Bir arkadaşınız şöyle diyor: “Bir sistemin spektrumu, özdeğerlerinin listesidir.” Bu bölümün hangi sistemleri bununla uyuşur ve öbürleri için ne kaybolur?
