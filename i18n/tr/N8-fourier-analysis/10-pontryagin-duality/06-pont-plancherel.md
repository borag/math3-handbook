---
title: "Plancherel teoremi ve ters çevirme"
source: content/N8-fourier-analysis/10-pontryagin-duality/06-pont-plancherel.md
source_hash: "47e0450f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@prop:pont-gelfand gereğince $\hat G$ grubunun, bir çarpan farkıyla belirli bir Haar ölçüsü vardır. Ters çevirme formülü bu çarpanı belirler.

::: theorem thm:pont-inversion ($G$ üzerinde ters çevirme) {lean="none: Mathlib has no Fourier inversion on a locally compact abelian group"}
$G$, $dx$ Haar ölçüsüyle bir LCA grubu olsun. $\hat G$ üzerinde yalnızca bir $d\chi$ Haar ölçüsü vardır ki $\hat f \in L^1(\hat G)$ olan her $f \in L^1(G)$, hemen her $x \in G$ için ve $f$ sürekli ise her $x$ için
$$ f(x) = \int_{\hat G} \hat f(\chi) \, \chi(x) \, d\chi $$ {#eq:pont-inversion}
eşitliğini sağlar.
:::

$d\chi$ ölçüsüne $dx$'in dual ölçüsü denir. $dx$ yerine $c \, dx$ koyarsak $\hat f$, $c$ ile çarpılır, dolayısıyla $d\chi$'nin yerini $c^{-1} d\chi$ alır.

::: theorem thm:pont-plancherel ($G$ üzerinde Plancherel teoremi) {lean="none: Mathlib has no Plancherel theorem on a locally compact abelian group"}
$G$ bir LCA grubu olsun ve $\hat G$'ye dual ölçüyü verin. $f \in L^1(G) \cap L^2(G)$ ise $\hat f \in L^2(\hat G)$'dir ve şu geçerlidir:
$$ \int_G |f(x)|^2 \, dx = \int_{\hat G} |\hat f(\chi)|^2 \, d\chi . $$ {#eq:pont-plancherel}
$f \mapsto \hat f$ dönüşümü, $L^2(G)$'den $L^2(\hat G)$ üzerine üniter bir operatöre tek bir biçimde genişler.
:::

İki teoremi de Kısım 10.1'in dört grubu için ispatlarız. Genel $G$ için onları, [@weil1940] kaynağıyla, yalnızca ifade ederiz.

::: proof (Dört grup)
Önce varlığı ve Plancherel teoremini gösteririz.

- $dx$ ile $G = \mathbb{R}^n$. Dual ölçü, @thm:ftr-inversion ve @thm:plch-plancherel gereğince $d\xi$'dir.
- $\frac{d\theta}{2\pi}$ ile $G = \mathbb{T}$. Dual ölçü $\mathbb{Z}$ üzerindeki sayma ölçüsüdür. $\sum |\hat f(n)| < \infty$ ise @thm:fser-absolute-convergence gereğince $f(\theta) = \sum_n \hat f(n) e^{in\theta}$ olur. Plancherel teoremi, Riesz-Fischer teoremiyle (@thm:ltwo-riesz-fischer) birlikte Parseval özdeşliğidir.
- Sayma ölçüsüyle $G = \mathbb{Z}$. Dual ölçü $\frac{d\theta}{2\pi}$'dir. $f \in \ell^1(\mathbb{Z})$ için $\hat f(\theta) = \sum_n f(n) e^{-in\theta}$ serisi düzgün yakınsar ve terim terime integral almak $f(m) = \frac{1}{2\pi} \int_{-\pi}^{\pi} \hat f(\theta) e^{im\theta} \, d\theta$ verir. $\hat f(-\theta)$ fonksiyonunun katsayıları $f(n)$'dir, dolayısıyla Parseval özdeşliği gereğince $\lVert \hat f \rVert_2 = \lVert f \rVert_2$ olur. $\ell^2(\mathbb{Z})$ üzerindeki $f \mapsto \hat f$ operatörü, @thm:ltwo-riesz-fischer teoremindeki üniter operatörün tersinin ardından $\theta \mapsto -\theta$'nın uygulanmasıdır. Demek ki üniter ve örtendir.
- Sayma ölçüsüyle $G = \mathbb{Z}/N\mathbb{Z}$. Dual ölçünün her noktadaki kütlesi $\frac1N$'dir. Gerçekten $\sum_{k=0}^{N-1} e^{2\pi i (j - l) k/N}$, $j = l$ için $N$, öbür durumda $0$'dır, dolayısıyla $\frac1N \sum_k \hat f(k) e^{2\pi i jk/N} = f(j)$ olur. Aynı bağıntı $\frac1N \sum_k |\hat f(k)|^2 = \sum_j |f(j)|^2$ verir.

Dual ölçü biriciktir. $\hat G$ üzerindeki öbür her Haar ölçüsü $c \, d\chi$'dir ve bu ölçü ile $\hat f$'si integrallenebilir bir $f \ne 0$ için @eq:pont-inversion, $c = 1$ verir. Genişleme biriciktir, çünkü $L^1(G) \cap L^2(G)$, $L^2(G)$'de yoğundur.
:::

Genel durumda $G$ üzerindeki Bochner teoreminden başlanır. Bu teorem $f \in C_c(G)$ için, dönüşümü $|\hat f|^2$ olan pozitif tanımlı $f * f^*$ fonksiyonuna $\hat G$ üzerinde sonlu bir $\nu_f$ ölçüsü verir. Bütün $f$'ler için aynı $d\chi$ Haar ölçüsüyle $d\nu_f = |\hat f|^2 \, d\chi$ olduğu gösterilir. O zaman $x = 0$'da @eq:pont-measure, @eq:pont-plancherel eşitliğidir.

## Dört durumdaki çarpanlar

@fig:pont-scalings içindeki resim ölçü çiftlerini gösteriyor. Karakterler $e^{ix\xi}$ olarak yazıldığında $\mathbb{R}$ için dual ölçü $\frac{d\xi}{2\pi}$'dir, çünkü o zaman $\xi$ bizim koordinatımızın $2\pi$ katıdır. $\mathbb{Z}/N\mathbb{Z}$'nin toplam kütlesi $1$ ise $\hat f$, @eq:fagr-transform ortalamasıdır ve dual ölçü sayma ölçüsüdür. Demek ki @eq:fagr-inversion ters çevirme formülünde çarpan yoktur.

::: figure fig:pont-scalings {fig=n8-pont-scalings width=0.95}
Haar ölçüleri ve dualleri. Her çubuk, ayrık bir grubun bir noktasının kütlesini ya da $dx$, $d\theta$ veya $d\xi$'ye göre yoğunluğu verir. Solda: grupların ölçüleri; sonuncusunun toplam kütlesi $1$'dir. Sağda: aynı sırayla dual ölçüler.
:::

Ölçekleme bu ikisinin arasında da seçilebilir. $\mathbb{Z}/N\mathbb{Z}$'nin her noktasının kütlesi $h = N^{-1/2}$ olsun. Dual ölçünün kütlesi $\frac{1}{Nh} = h$'dir, dolayısıyla iki grup da aynı ölçüyü taşır. $-\frac N2 \le j, k < \frac N2$ olmak üzere $j$ noktasını $x_j = jh$'ye, $\chi_k$ karakterini $\xi_k = kh$'ye koyarsak $e^{2\pi i jk/N} = e^{2\pi i x_j \xi_k}$ olur. Demek ki
$$ \hat f(k) = h \sum_j f(x_j) \, e^{-2\pi i x_j \xi_k} $$ {#eq:pont-scaled}
$\mathbb{R}$ üzerindeki dönüşümün, uzunluğu $\sqrt N$ olan bir aralık üzerinde $h$ adımlı bir Riemann toplamıdır.

::: algorithm alg:pont-scaling ($\mathbb{Z}/N\mathbb{Z}$ üzerindeki dönüşümün $\mathbb{R}$'ye ölçeklenmesi)
1. girdi: $\mathbb{R}$ üzerinde bir $f$ fonksiyonu ve bir $N$ çift sayısı. $h = N^{-1/2}$ olsun.
2. $-\frac N2 \le j < \frac N2$ için $f(jh)$ örneğini $j \bmod N$ indisinde saklayın.
3. $-\frac N2 \le k < \frac N2$ için $h$ ile örneklerin $k$'deki dönüşümünün çarpımını hesaplayın.
4. çıktı: $\hat f(kh)$ yaklaşık değerleri.
:::

```go file=examples/N8/lca/lca.go region=scaling
h := 1 / math.Sqrt(float64(n))
y := make([]complex128, n)
for j := -n / 2; j < n/2; j++ {
    y[(j+n)%n] = f(float64(j) * h)
}
for k := -n / 2; k < n/2; k++ {
    out[k+n/2] = complex(h, 0) * at(y, (k+n)%n)
}
```

$e^{-\pi x^2}$ Gauss fonksiyonu ve $N = 16$ için $\xi_k$ noktalarındaki en büyük hata $2.7 \cdot 10^{-6}$'dır, $N = 64$ için ise $10^{-14}$'ün altındadır.

::: check chk:pont-plancherel
1. $\mathbb{T}$'nin Haar ölçüsü, toplam kütlesi $2\pi$ olan $d\theta$ ile değiştirilsin. $\mathbb{Z}$ üzerindeki dual ölçü nedir?
2. @eq:pont-plancherel eşitliğini $G = \mathbb{Z}$ ve $f(n) = 2^{-|n|}$ için yazın ve iki tarafın değerini bulun.
3. $\mathbb{Z}/100\mathbb{Z}$'nin noktalarının hangi $h$ kütlesi, dual ölçüyü ölçünün kendisine eşit yapar?
:::
