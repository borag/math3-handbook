---
title: "Durağan noktalar"
source: content/C4-optimization/12-nonconvex/01-ncvx-stationary.md
source_hash: "fdd6b8bb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dışbükey bir fonksiyonda gradyanın sıfır olduğu bir nokta global bir minimum noktasıdır (@prop:cvxf-minimizers). Dışbükeylik olmadan bu bağ kopar ve bu kısım gradyan inişinin yine de neyi garanti edebileceğini sorar.

## Minimum olmayan kritik noktalar

Fermat kuralı, türevlenebilir bir fonksiyonun bir $x^*$ yerel minimum noktasında $\nabla f(x^*) = 0$ olduğunu söyler (@thm:fermat-rn). $\nabla f(x) = 0$ olan bir nokta bir [[critical-point-rn|kritik nokta]]dır. Fermat kuralının karşıtı, @fig:ncvx-cubic içindeki resmin gösterdiği iki biçimde geçersizdir.

$f(x) = x^3$ fonksiyonu için $f'(0) = 0$'dır, ama $x < 0$ için $x^3 < 0$ ve $x > 0$ için $x^3 > 0$'dır. Dolayısıyla $0$, ne minimum ne maksimum olan bir kritik noktadır. $f(x) = x^4 - x^2$ fonksiyonu için $f'(x) = 2x(2x^2 - 1)$'dir ve üç kritik nokta vardır. $0$ noktası bir yerel maksimumdur, $\pm 1/\sqrt2$ ise global minimum noktalarıdır. $0$'dan başlayıp gradyanı izleyen bir yöntem hiç hareket etmez.

::: figure fig:ncvx-cubic {fig=c4-ncvx-cubic width=1}
Minimum olmayan kritik noktalar. (a) $f(x) = x^3$ için $f'(0) = 0$'dır ve fonksiyon $0$'da işaret değiştirir, dolayısıyla $0$ bir yerel ekstremum değildir. (b) $f(x) = x^4 - x^2$ fonksiyonunun kritik noktaları, bir yerel maksimum olan $0$ ve $-\frac14$ değerli iki global minimum noktası olan $\pm 1/\sqrt2$'dir.
:::

Daha çok değişkende üçüncü bir kritik nokta türü vardır: $f$'nin bazı yönlerde yükselip bazılarında alçaldığı [[saddle-point|eyer noktası]] (@sec:ncvx-saddles). Burada bir minimumdan daha azını istiyoruz.

::: definition def:ncvx-eps-stationary (ε-durağan nokta)
$f \colon \mathbb{R}^n \to \mathbb{R}$ türevlenebilir olsun ve $\varepsilon > 0$ olsun. $\lVert \nabla f(x) \rVert \le \varepsilon$ ise $x$ noktasına $f$'nin bir **ε-durağan nokta**sı (ε-stationary point) denir.
:::

::: lean def:ncvx-eps-stationary
:::

Bir ε-durağan nokta bir kritik noktanın yakınında olmayabilir. $f(x) = \arctan x$ fonksiyonu $-\pi/2$ ile alttan sınırlıdır ve $f'(x) = 1/(1 + x^2) > 0$'dır, dolayısıyla kritik noktası yoktur. Yine de $\lvert x \rvert \ge \sqrt{1/\varepsilon - 1}$ olan her $x$ ε-durağandır.

## Gradyan inişi bir ε-durağan nokta bulur

@thm:gdes-nonconvex-rate teoremini, $f_{\inf} = \inf f$ ile, her $t \in (0, 2/L)$ adımı için yeniden ifade edip bir adım sayısına dönüştürüyoruz.

::: theorem thm:ncvx-gd-stationary (Gradyan inişi ε-durağan noktalar bulur)
$f$ L-pürüzsüz (@def:cvxf-l-smooth) ve alttan sınırlı olsun. Sabit bir $0 < t < 2/L$ adımıyla $x_{k+1} = x_k - t \nabla f(x_k)$ olsun. O zaman her $k \ge 1$ için
$$ \min_{0 \le j < k} \lVert \nabla f(x_j) \rVert^2 \le \frac{f(x_0) - f_{\inf}}{k \, t (1 - L t/2)} . $$ {#eq:ncvx-gd-stationary}
$t = 1/L$ ile sağ taraf $2L(f(x_0) - f_{\inf})/k$'dir. O zaman her $\varepsilon > 0$ için, $\lVert \nabla f(x_j) \rVert \le \varepsilon$ olan bir $j \le 2L(f(x_0) - f_{\inf})/\varepsilon^2$ indisi vardır.
:::

::: lean thm:ncvx-gd-stationary
:::

İspatın planı @thm:gdes-nonconvex-rate teoremininkidir; ayrıntılar @exr:ncvx-gd-stationary-proof alıştırmasında istenir.

1. $g = \nabla f(x_j)$ ile @eq:gdes-one-step tek adım sınırı gereğince her adım $f$'yi en az $t(1 - Lt/2) \lVert \nabla f(x_j) \rVert^2$ kadar düşürür.
2. Bu sınırları $j = 0, \dots, k - 1$ için toplayın. Değerler teleskopik olarak sadeleşir ve $f(x_k) \ge f_{\inf}$'tir.
3. $k$ sayının minimumu en çok ortalamalarıdır. Adım sayısı için $k > 2L(f(x_0) - f_{\inf})/\varepsilon^2$ olan en küçük tam sayıyı alın.

$t(1 - Lt/2)$ çarpanı $t = 1/L$'de en büyüktür ve orada $1/(2L)$'dir. Teorem, $x_j$ noktası hakkında gradyanı dışında hiçbir şey söylemez.

Yöntem ilk ε-durağan yinelemede durur:

::: algorithm alg:ncvx-gd-stationary (Bir ε-durağan noktaya kadar gradyan inişi) {lean="none: the routine works with floating point numbers and a tolerance, and Mathlib has no specification for its output"}
Girdi: $\nabla f$ gradyanı, bir $x_0$ başlangıç noktası, bir $t > 0$ adımı ve bir $\varepsilon > 0$ toleransı.
1. $k = 0, 1, 2, \dots$ için:
2. | $g = \nabla f(x_k)$ olsun
3. | $\lVert g \rVert \le \varepsilon$ ise $x_k$ döndürün
4. | $x_{k+1} = x_k - t g$ olsun
:::

`GD` fonksiyonu 2 ile 4 arasındaki satırları yürütür:

```go file=examples/C4/nonconvex/nonconvex.go region=gd-stationary
g := grad(x)
if Norm(g) <= eps {
    return x, k
}
for i := range x {
    x[i] -= t * g[i]
}
```

@sec:ncvx-saddles kısmındaki $f(x, y) = \frac12 x^2 - \frac12 y^2 + \frac14 y^4$ fonksiyonunu alın; yinelemelerin uğradığı bölgede $L = 8$'dir (@prop:ncvx-saddle-example) ve $f_{\inf} = -\frac14$'tür. $f = 0.390625$ olan $(1, \frac12)$ noktasından sınır $2 \cdot 8 \cdot 0.640625 / \varepsilon^2 = 10.25/\varepsilon^2$'dir. $t = \frac18$ ile `GD` fonksiyonu $\varepsilon = 10^{-1}$, $10^{-2}$ ve $10^{-3}$ için $18$, $35$ ve $52$ adımdan sonra durur; sınırlar ise $1025$, $102\,500$ ve $1.025 \times 10^7$'dir (`TestGDStationary`). $(0, 1)$ minimum noktasının yakınında Hesse matrisi pozitif tanımlıdır ve yakınsama doğrusaldır, basamak başına yaklaşık $17$ adım; sınır bunu göremez.

## Sınır iyileştirilemez

Elverişsiz bir fonksiyonda ve küçük $\varepsilon$ için $1/\varepsilon^2$ mertebesi, yalnızca değerleri ve gradyanları kullanan her yöntem için mümkün olan en iyisidir. Y. Carmon, J. C. Duchi, O. Hinder ve A. Sidford 2020'de, böyle her yöntem için yüksek boyutlu bir uzayda $f(x_0) - f_{\inf} \le \Delta$ olan L-pürüzsüz bir fonksiyon bulunduğunu ispatladı. Onun üzerinde yöntem, bir ε-durağan noktaya ulaşmak için en az $c L \Delta / \varepsilon^2$ gradyan gerektirir [@carmon2020]. Burada $c > 0$ mutlak bir sabittir ve sonuç rastgele seçimler yapan yöntemler için de geçerlidir. Demek ki birinci mertebeden yöntemler arasında gradyan inişi bu hedef için bir sabit çarpan farkıyla optimaldir.

## Yığılma noktaları

@thm:ncvx-gd-stationary ispatı $\sum_j \lVert \nabla f(x_j) \rVert^2$ serisinin yakınsadığını, dolayısıyla $\nabla f(x_k) \to 0$ olduğunu gösterir.

::: proposition prop:ncvx-limit-points (Yığılma noktaları kritiktir)
$f$ L-pürüzsüz ve alttan sınırlı olsun ve $0 < t < 2/L$ olsun. $t$ adımlı gradyan inişinin yinelemelerinin her yığılma noktası $f$'nin bir kritik noktasıdır.
:::

::: proof
Bir alt dizi boyunca $x_{k_i} \to \bar x$ olsun. $\nabla f(x_k) \to 0$ ve $\nabla f$ sürekli olduğundan $\nabla f(\bar x) = \lim_i \nabla f(x_{k_i}) = 0$ olur.
:::

::: lean prop:ncvx-limit-points
:::

Önerme yinelemelerin yakınsadığını söylemez. $\arctan x$'te olduğu gibi hiç yığılma noktaları olmayabilir. Çok sayıda yığılma noktaları da olabilir. P.-A. Absil, R. Mahony ve B. Andrews, birim diskin içinde pozitif, dışında sıfır olan, şapka biçimli pürüzsüz bir fonksiyon betimler [@absil2005]. Onun üzerinde bir iniş yönteminin yinelemeleri birim çembere doğru sarmal çizer ve çemberin her noktası bir yığılma noktasıdır. @sec:ncvx-pl, altında yinelemelerin gerçekten yakınsadığı bir koşul verir, @sec:ncvx-saddles ise hangi kritik noktaları bulduklarını sorar.

::: check chk:ncvx-stationary
$f(x) = \arctan x$ olsun. $f$'nin $L = 3\sqrt3/8$ ile L-pürüzsüz olduğunu gösterin. $x_0 = 0$ noktasından $t = 1$ ile gradyan inişini çalıştırın. Yinelemeler neden azalır ve neden yığılma noktaları yoktur? @eq:ncvx-gd-stationary, $k$ adımdan sonra ne verir?
:::
