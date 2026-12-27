---
title: "Bir doğru demetinin derecesi"
source: content/G6-riemann-surfaces/05-divisors-line-bundles/05-divl-degree.md
source_hash: "50e25648"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir doğru demetinin derecesi, bir kesitin sıfırlarının sayısından kutuplarının sayısını çıkarır. Bu kısım, aynı sayının, yüzey üzerinde kesit gerektirmeyen bir integral olduğunu gösterir.

## Derece

::: definition def:divl-bundle-degree (Bir doğru demetinin derecesi) {lean="none: the definition needs a meromorphic section of the bundle, and Mathlib has no theorem that one exists"}
$L$, kompakt bir $X$ Riemann yüzeyi üzerinde holomorf bir doğru demeti ve $s$, $L$'nin sıfırdan farklı meromorf bir kesiti olsun. $\deg L = \deg(\operatorname{div} s)$ sayısına $L$ **doğru demetinin derecesi** (degree of a line bundle) denir.
:::

Derece $s$'ye bağlı değildir: sıfırdan farklı başka bir kesit, koordinatların oranı olan meromorf bir $f$ fonksiyonuyla $t = f s$'dir ve @thm:divl-principal-degree gereğince $\deg(\operatorname{div} f) = 0$'dır. Genel bir $L$ için $s$ kesiti, ispatlamadığımız @thm:divl-meromorphic-section gereğince vardır. $O(D)$ demetinin böleni $D$ olan kesiti vardır, dolayısıyla o teorem olmadan
$$ \deg O(D) = \deg D $$ {#eq:divl-degree-od}
$s$ ve $t$, $L$ ve $M$'nin sıfırdan farklı meromorf kesitleri ise $\operatorname{div}(s \otimes t) = \operatorname{div} s + \operatorname{div} t$'dir, dolayısıyla $\deg(L \otimes M) = \deg L + \deg M$'dir. Kanonik demetin derecesi $2g - 2$'dir ve $\mathbb{P}^1$ üzerinde totolojik demetin derecesi $-1$'dir. $\deg L < 0$ ise $L$'nin $0$'dan başka holomorf kesiti yoktur, çünkü holomorf bir kesitin böleni efektiftir.

## Hermitsel metrikler ve eğrilik

$L$ üzerinde bir Hermitsel metrik, her $L_p$ lifi üzerinde $p$'ye pürüzsüz biçimde bağlı olan bir Hermitsel iç çarpımdır. $U_i$ üzerindeki koordinatlarda bu, $U_i$ üzerinde pürüzsüz bir $h_i > 0$ fonksiyonudur ve bir $s$ kesitinin uzunluğunu aşağıdaki birinci eşitlik verir; ikinci eşitlik $U_i \cap U_j$ üzerinde geçerlidir:
$$ |s|^2 = h_i \, |s_i|^2 , \qquad h_j = |g_{ij}|^2 \, h_i \quad \text{küme: } U_i \cap U_j . $$ {#eq:divl-metric}
İkinci eşitlik $s_i = g_{ij} s_j$'den çıkar. Her $L$ üzerinde metrikler vardır: $U_i$'ler üzerindeki $|s_i|^2$ metriklerini alın ve onları bir birimin ayrışımıyla toplayın (@thm:pou-partition-exists).

Metriğin eğriliği şu $2$-formdur:
$$ \Theta = \bar{\partial} \partial \log h_i . $$ {#eq:divl-curvature}
Bu, $i$'ye bağlı değildir. $g = g_{ij}$, sıfırı olmayan holomorf bir fonksiyon olsun. Yerel olarak $\log |g|^2 = \log g + \log \bar{g}$'dir, dolayısıyla $\partial \log |g|^2 = dg/g$ holomorftur ve onun $\bar{\partial}$'si $0$'dır. O hâlde kesişimde $\bar{\partial} \partial \log h_j = \bar{\partial} \partial \log h_i$'dir ve $\Theta$, bütün $X$ üzerinde pürüzsüz bir $2$-formdur. Bir $z = x + iy$ haritasında @eq:sdf-laplace ve $\bar{\partial} \partial = - \partial \bar{\partial}$, $\Theta = \frac{i}{2} (\Delta \log h_i) \, dx \wedge dy$ verir.

::: theorem thm:divl-degree-curvature (Bir integral olarak derece) {lean="none: Mathlib has no curvature forms and no integration of forms over a surface"}
$L$, kompakt bir $X$ Riemann yüzeyi üzerinde Hermitsel metriği olan ve sıfırdan farklı meromorf bir kesiti bulunan holomorf bir doğru demeti olsun. O zaman
$$ \deg L = \frac{i}{2 \pi} \int_X \Theta . $$ {#eq:divl-degree-curvature}
Özel olarak integral, $L$ üzerindeki bütün metrikler için aynı tam sayıdır.
:::

::: proof
$s$ sıfırdan farklı meromorf bir kesit ve $p_1, \dots, p_m$, mertebeleri $n_1, \dots, n_m$ olan sıfırları ve kutupları olsun. $X \setminus \{ p_1, \dots, p_m \}$ üzerinde $\log |s|^2$ fonksiyonu pürüzsüzdür. Orada $\log |s|^2 = \log h_i + \log |s_i|^2$'dir ve yukarıda $g$ için olduğu gibi $\bar{\partial} \partial \log |s_i|^2 = 0$'dır. Demek ki $(1, 0)$ tipindeki $\alpha = \partial \log |s|^2$ formu şunu sağlar:
$$ d \alpha = \bar{\partial} \alpha = \Theta . $$

$p_k$ merkezli $z_k$ haritaları seçin ve $X_\varepsilon$, $X$'ten, küçük $\varepsilon$ için ikişer ikişer ayrık olan $|z_k| < \varepsilon$ diskleri çıkarılınca kalan küme olsun. $X_\varepsilon$'un sınırı olarak her $|z_k| = \varepsilon$ çemberi saat yönünde ilerler, çünkü $X_\varepsilon$ onun dışında kalır. Stokes teoremi (@thm:stk-stokes) gereğince
$$ \int_{X_\varepsilon} \Theta = - \sum_{k=1}^m \oint_{|z_k| = \varepsilon} \alpha , $$ {#eq:divl-stokes}
burada sağdaki çemberler saat yönünün tersine ilerler. $p_k$ yakınında, $u$ holomorf ve sıfırsız olmak üzere $s_i = z_k^{n_k} u$'dur, dolayısıyla
$$ \alpha = \partial \log h_i + \frac{ds_i}{s_i} = n_k \, \frac{dz_k}{z_k} + \frac{du}{u} + \partial \log h_i . $$
Son iki terim $p_k$'da pürüzsüzdür ve integralleri $\varepsilon$ ile birlikte $0$'a gider. Demek ki $\oint \alpha \to 2 \pi i \, n_k$'dır. $\varepsilon \to 0$ için bu, $\int_X \Theta = - 2 \pi i \sum_k n_k = - 2 \pi i \deg L$ verir. $i/(2 \pi)$ ile çarpın.
:::

İntegralin metriğe bağlı olmadığı kesit olmadan da görülebilir. İki metrik birbirinden, $X$ üzerinde pürüzsüz bir $\varphi$ fonksiyonuyla bir $e^{\varphi}$ çarpanıyla ayrılır. O zaman $\Theta$, $X$ üzerindeki integrali @eq:sdf-stokes gereğince $0$ olan $\bar{\partial} \partial \varphi = d(\partial \varphi)$ kadar değişir. Demek ki @eq:divl-degree-curvature eşitliğinin sağ tarafı, @thm:divl-meromorphic-section olmadan da, $X$ üzerindeki her doğru demeti için tanımlıdır.

## Fubini-Study metriği

::: proposition prop:divl-fubini-study (O(1) üzerinde Fubini-Study metriği) {lean="none: this library has not stated the metric on O(1) and its curvature form yet"}
$\mathbb{P}^1$ üzerindeki $O(1)$ demeti üzerinde $h_0 = 1/(1 + |z|^2)$ fonksiyonu bir Hermitsel metrik tanımlar. Eğriliği şunu sağlar:
$$ \frac{i}{2 \pi} \Theta = \frac{1}{\pi} \, \frac{dx \wedge dy}{(1 + |z|^2)^2} , \qquad \frac{1}{\pi} \int_{\mathbb{C}} \frac{dx \, dy}{(1 + x^2 + y^2)^2} = 1 . $$ {#eq:divl-fubini-study}
:::

::: proof
$n = 1$ ile @eq:divl-on gereğince $g_{01} = z$'dir. Demek ki @eq:divl-metric, $U_0 \cap U_1$ üzerinde $h_1 = |z|^2/(1 + |z|^2) = 1/(1 + |w|^2)$ verir ve bu, $U_1$ üzerinde pürüzsüz pozitif bir fonksiyona genişler. Bu bir metriktir. Sonra $\log h_0 = - \log(1 + z \bar{z})$'dir, dolayısıyla
$$ \partial \log h_0 = - \frac{\bar{z} \, dz}{1 + z \bar{z}} , \qquad \Theta = - \frac{d\bar{z} \wedge dz}{(1 + |z|^2)^2} = \frac{dz \wedge d\bar{z}}{(1 + |z|^2)^2} = \frac{-2i \, dx \wedge dy}{(1 + |z|^2)^2} , $$
olur; burada $\frac{\partial}{\partial \bar{z}} \frac{\bar{z}}{1 + z \bar{z}} = \frac{1}{(1 + z \bar{z})^2}$ ve @eq:sdf-area kullanılır. $i/(2 \pi)$ ile çarpmak birinci formülü verir. Kutupsal koordinatlarda $|z| < R$ diski üzerindeki integral şudur:
$$ \frac{1}{\pi} \int_0^{2 \pi} \int_0^R \frac{r \, dr \, d\theta}{(1 + r^2)^2} = \Big[ - \frac{1}{1 + r^2} \Big]_0^R = \frac{R^2}{1 + R^2} , $$ {#eq:divl-fs-disc}
$R \to \infty$ için bu $1$'e gider.
:::

Demek ki @eq:divl-degree-od eşitliğinin dediği gibi $\deg O(1) = 1$'dir. Metrik doğaldır: $O(-1)$ totolojik demeti üzerinde $(z, 1)$ vektörünün $\mathbb{C}^2$ içindeki uzunluğunun karesi $|z|^2 + 1$'dir ve dual metrik $h_0$'dır. @eq:divl-fubini-study içindeki yoğunluk, birim kürenin stereografik izdüşüm altındaki alanının, toplam alanı olan $4 \pi$'ye bölünmüşüdür. @fig:divl-fubini-study onu gösterir. $O(n)$ üzerindeki $h_0^n$ metriğinin eğriliği $h_0$'ınkinin $n$ katıdır, dolayısıyla integrali $n$'dir.

::: figure fig:divl-fubini-study {fig=g6-divl-fubini-study width=0.95}
(a) Gerçek eksen boyunca $1/(\pi (1 + |z|^2)^2)$ yoğunluğu. Bütün düzlem üzerindeki integrali $1 = \deg O(1)$'dir. (b) İntegralin $|z| < R$ diski üzerindeki $R^2/(1 + R^2)$ payı. $\mathbb{P}^1$'in bir yarım küresi olan birim diskin payı $\frac{1}{2}$'dir.
:::

::: check chk:divl-degree
1. $\mathbb{P}^1$ üzerinde geçiş fonksiyonu $g_{10} = 5 z^3$ olan demetin derecesini bulun.
2. $L$'nin kompakt bir yüzey üzerinde derecesi $0$ olsun ve holomorf bir $s \neq 0$ kesiti olsun. $L$'nin aşikâr olduğunu gösterin.
3. $h = 1$'in, $\mathbb{C}/\Lambda$'nın kanonik demeti üzerinde $|dz| = 1$ olan bir metrik tanımladığını gösterin ve eğriliğini bulun.
:::
