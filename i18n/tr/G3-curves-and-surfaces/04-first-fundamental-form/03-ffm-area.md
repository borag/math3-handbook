---
title: Alan
source: content/G3-curves-and-surfaces/04-first-fundamental-form/03-ffm-area.md
source_hash: "fa8c13ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N2, bir yamanın [[surface-area|yüzey alanı]] kavramını $\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$ ifadesinin integrali olarak tanımlamıştı (@def:surface-area). @eq:ffm-gram gereğince bu integrand $\sqrt{EG - F^2}$ olur. Demek ki bir yüzey üzerindeki bir bölgenin alanı birinci temel formun bir fonksiyonudur ve haritaya bağlı değildir.

## Bir bölgenin alanı

Parametrelerin küçük bir $[u, u + \Delta u] \times [v, v + \Delta v]$ dikdörtgeni, @fig:ffm-area içindeki gibi, $S$'nin $\Delta u\,\mathbf{x}_u$ ve $\Delta v\,\mathbf{x}_v$ üzerine kurulu paralelkenara yakın bir parçasına gider. Bu parçanın alanı $\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert \, \Delta u \, \Delta v = \sqrt{EG - F^2}\,\Delta u\,\Delta v$ olur.

::: figure fig:ffm-area {fig=g3-ffm-area width=0.8}
Bir simit üzerinde, parametrelerin bir $Q$ dikdörtgeninin görüntüsü olan $R$ bölgesi. $Q$'nun küçük bir hücresi, $R$'nin $\Delta u\,\mathbf{x}_u$ ve $\Delta v\,\mathbf{x}_v$ üzerine kurulu paralelkenara yakın bir parçasına gider.
:::

::: definition def:ffm-area (Bir bölgenin alanı)
$\mathbf{x} \colon U \to S$ bir harita olsun ve $Q \subseteq U$, üzerinde çift katlı integrallerin tanımlı olduğu kapalı ve sınırlı bir bölge olsun. $R = \mathbf{x}(Q)$ bölgesinin alanı şudur:
$$ A(R) = \iint_Q \sqrt{EG - F^2} \, du \, dv . $$ {#eq:ffm-area}
:::

::: lean def:ffm-area
:::

::: theorem thm:ffm-area-invariant (Alan haritaya bağlı değildir)
$\bar{\mathbf{x}} \colon \bar U \to S$ ikinci bir harita ve $\bar Q \subseteq \bar U$, $\bar{\mathbf{x}}(\bar Q) = R$ olan bir bölge olsun. O zaman @eq:ffm-area, $\bar{\mathbf{x}}$ ve $\bar Q$ için, $\mathbf{x}$ ve $Q$ için verdiği sayının aynısını verir.
:::

::: proof
Parametre değişimi $\boldsymbol{\phi} = \mathbf{x}^{-1} \circ \bar{\mathbf{x}}$, @thm:rsf-change-of-parameters gereğince, $\bar Q$'yu içeren bir açık kümeyi $Q$'yu içeren bir açık küme üzerine taşıyan bir difeomorfizmadır ve $\boldsymbol{\phi}(\bar Q) = Q$ olur. @eq:ffm-change gereğince
$$ \sqrt{\bar E \bar G - \bar F^2} = \big( \sqrt{EG - F^2} \circ \boldsymbol{\phi} \big) \, \lvert \det D\boldsymbol{\phi} \rvert . $$
Değişken değiştirme teoremi (@thm:change-of-variables), sağ tarafın $\bar Q$ üzerindeki integralini $\sqrt{EG - F^2}$ ifadesinin $Q$ üzerindeki integraline dönüştürür.
:::

Bu, N2'deki @thm:surface-area-reparametrization teoreminin bu bölümün diliyle ifadesidir. Tek bir haritanın içinde kalmayan bir bölge, haritalar içinde kalan parçalara ayrılır ve bu parçaların ortak kenarları eğrilerdir. Kenarların alanı $0$'dır, bu yüzden parçaların alanlarının toplamı kesime bağlı değildir.

::: example ex:ffm-torus-area (Simit ve katenoit)
1. @prop:ffm-revolution içindeki simitte $EG - F^2 = R^2 (A + R\cos v)^2$ olur. Bir harita simidi, alanı $0$ olan iki çember dışında örter. Dolayısıyla alanı $\int_0^{2\pi}\!\int_0^{2\pi} R(A + R\cos v)\,du\,dv = 4\pi^2 AR$ olur.
2. @ex:ffm-catenoid içindeki katenoidin $\lvert v \rvert \le c$ parçasında $\sqrt{EG - F^2} = \cosh^2 v$ olur. $\cosh^2 v = (1 + \cosh 2v)/2$ olduğundan alanı şudur:
$$ 2\pi \int_{-c}^{c} \cosh^2 v \, dv = 2\pi \big( c + \sinh c \cosh c \big) . $$
$\mathbf{y}$ helikoidinin $0 \le u \le 2\pi$, $\lvert v \rvert \le c$ parçasının katsayıları aynıdır, bu yüzden alanı da aynıdır.
:::

::: example ex:ffm-cap (Küresel kalot)
Birim kürenin $\varphi_0$ enleminin üstünde kalan kalotu, alanı $0$ olan bir yarım meridyen dışında, @eq:rsf-spherical haritasında $[0, 2\pi] \times [\varphi_0, \pi/2]$ kümesinin görüntüsüdür. @eq:ffm-sphere gereğince $\sqrt{EG - F^2} = \cos\varphi$ olur ve alan şudur:
$$ A = \int_0^{2\pi} \!\! \int_{\varphi_0}^{\pi/2} \cos\varphi \, d\varphi \, d\theta = 2\pi \, (1 - \sin\varphi_0) . $$
Kalotun yüksekliği $h = 1 - \sin\varphi_0$ olduğundan alanı $2\pi h$ eder. N2 bu Arşimet kuralıyla karşılaşmıştı ve @thm:ffm-archimedes onu açıklar.
:::

## Bilgisayarla alan

@eq:ffm-area ifadesine uygulanan orta nokta kuralı, @alg:rsf-mesh içindeki ağın yanında alan hesaplamanın ikinci bir yolunu verir.

```go file=examples/G3/surface/form.go region=area
// Area returns the area of x on [u0, u1] x [v0, v1] by the midpoint rule on an nu x nv grid, with the integrand
// sqrt(EG - F^2).
func Area(x Patch, u0, u1, v0, v1 float64, nu, nv int, h float64) float64 {
    du, dv := (u1-u0)/float64(nu), (v1-v0)/float64(nv)
    sum := 0.0
    for i := 0; i < nu; i++ {
        for j := 0; j < nv; j++ {
            e, f, g := FirstForm(x, u0+(float64(i)+0.5)*du, v0+(float64(j)+0.5)*dv, h)
            sum += math.Sqrt(math.Max(e*g-f*f, 0))
        }
    }
    return sum * du * dv
}
```

Küre üzerinde $2n \times n$ hücreyle orta nokta kuralı, $n = 25$ için $4\pi + 8.27 \cdot 10^{-3}$, $n = 200$ için $4\pi + 1.29 \cdot 10^{-4}$ verir. Hata $\pi^3/(6n^2)$ değerine yakındır; bu, ağın hatasının yaklaşık beşte biridir ve işareti ağın hatasının tersidir (@exr:ffm-mesh-area). Simitte integrand $v$ bakımından bir trigonometrik polinomdur ve $60 \times 30$ boyutlu bir ızgara $4\pi^2 AR$ değerini $10^{-7}$ doğrulukla verir.

::: check chk:ffm-area
1. $\mathbf{x}(u, v) = (u, v, uv)$ grafik haritasının $0 < u < 1$, $0 < v < 1$ parçasının alanını bir integral olarak bulun ve neden $1$'den büyük olduğunu söyleyin.
2. Birim kürenin $-30^\circ$ ile $30^\circ$ enlemleri arasında kalan kısmı kürenin hangi kesridir?
:::
