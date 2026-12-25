---
title: Hesaplama
source: content/N20-geometric-measure-theory/11-minimizing-hypersurfaces/09-mnsr-computing.md
source_hash: "f37dec3c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Minimal grafik için Newton yöntemi

Bir kare üzerinde, kenardaki değerleri verilmiş olan ve şu denklemi çözen bir $u$ fonksiyonu arıyoruz:
$$ R(u) = (1 + u_y^2) \, u_{xx} - 2 u_x u_y u_{xy} + (1 + u_x^2) \, u_{yy} = 0 . $$ {#eq:mnsr-residual}
Adımı $h$ olan bir ızgarada türevlerin yerine merkezî farkları koyarız. $R$'nin $u$ noktasında $d$ yönündeki türevi şudur:
$$ (1 + u_y^2) \, d_{xx} - 2 u_x u_y d_{xy} + (1 + u_x^2) \, d_{yy} + 2 (u_x u_{yy} - u_y u_{xy}) \, d_x + 2 (u_y u_{xx} - u_x u_{xy}) \, d_y . $$ {#eq:mnsr-linearized}

::: algorithm alg:mnsr-newton (Minimal yüzey denklemi için Newton yöntemi)
Girdi: kare bir ızgaranın kenarındaki değerler ve $\tau > 0$. Çıktı: bu değerleri alan ve $R$'nin yaklaşık bir sıfırı olan bir $u$ ızgara fonksiyonu.

1. $u$, verilen değerleri alan ayrık harmonik fonksiyon olsun.
2. Her iç ızgara noktasında @eq:mnsr-linearized ifadesinin $-R(u)$ değerine eşit olduğu, kenarda ise $d = 0$ olan doğrusal denklem sistemini çözün.
3. $u$ yerine $u + d$ koyun. $\max |d| < \tau$ ise durun. Değilse adım 2'ye gidin.
:::

```go file=examples/N20/minimizers/minimizers.go region=stencil
// stencil returns the numbers w[a+1][b+1] with which the change of u at
// (i+a, j+b) enters the linear equation at (i, j).
func (f *Film) stencil(i, j int, k Kind) (w [3][3]float64) {
    h := 2 * f.L / float64(f.N)
    p, q, r, s, t := f.Jet(i, j)
    a, b, c, d, e := 1+q*q, -2*p*q, 1+p*p, 0.0, 0.0
    if k == Harmonic {
        a, b, c = 1, 0, 1
    }
    if k == Newton { // the derivatives of the residual in p and in q
        d, e = 2*p*t-2*q*s, 2*q*r-2*p*s
    }
    w[1][1] = -2 * (a + c) / (h * h)
    w[2][1], w[0][1] = a/(h*h)+d/(2*h), a/(h*h)-d/(2*h)
    w[1][2], w[1][0] = c/(h*h)+e/(2*h), c/(h*h)-e/(2*h)
    w[2][2], w[0][0] = b/(4*h*h), b/(4*h*h)
    w[2][0], w[0][2] = -b/(4*h*h), -b/(4*h*h)
    return w
}
```

`Jet`, $u_x$, $u_y$, $u_{xx}$, $u_{xy}$ ve $u_{yy}$ için farkları döndürür. `Frozen` türü, @eq:mnsr-linearized ifadesinin son iki terimini atar. Bu, @alg:eql-frozen gibi, dondurulmuş katsayılı bir yinelemedir. Test, $[-1, 1]^2$ üzerindeki Scherk yüzeyidir; bu yüzeyin gradyanı orada sınırlıdır. $\tau = 10^{-10}$ için dururuz.

| $h$ | en büyük hata | oran | Newton adımları | dondurulmuş adımlar |
| --- | --- | --- | --- | --- |
| $1/4$ | $0.000691$ | | $4$ | $10$ |
| $1/8$ | $0.000182$ | $3.80$ | $4$ | $11$ |
| $1/16$ | $0.000047$ | $3.84$ | $4$ | $12$ |

$h$'yi yarıya indirirsek hata neredeyse dörtte birine iner, dolayısıyla mertebe yaklaşık $2$'dir. $h = \frac1{16}$ için Newton adımlarının değişimleri sırasıyla $4 \cdot 10^{-2}$, $9 \cdot 10^{-4}$, $4 \cdot 10^{-7}$ ve $10^{-12}$'den küçük bir sayıdır. Dondurulmuş adımlar aynı fonksiyonu verir, ama her biri yalnızca sabit bir çarpan kazandırır.

@fig:mnsr-newton içindeki gibi, formülü olmayan veriler için elimizde yalnızca program vardır.

::: figure fig:mnsr-newton {fig=n20-mnsr-newton width=0.95}
Minimal yüzey denkleminin $[-1, 1]^2$ üzerinde, kenarda $x^2 - y^2$ değerlerini alan ve $h = \frac{1}{16}$ ile hesaplanan çözümü. (a) Yüzey. (b) Yüzeyin seviye eğrileri. Zar eyerden daha yassıdır: $(\frac12, 0)$ noktasında yüksekliği $0.167$, eyerinki ise $0.25$'tir.
:::

## Bir minimum kesimdeki köşeler

Bir minimum kesim (@alg:fper-min-cut), bir ızgarada en küçük maliyetli bir küme bulur. Bir kenarın birim uzunluk başına maliyeti, dört ve sekiz komşu için sırasıyla yaklaşık olarak @eq:fper-grid-norms içindeki $\varphi_4(\nu)$ ya da $\varphi_8(\nu)$ kadardır. En küçük maliyet, verinin köşelerini keser mi? Kısım 11.1'deki karşılaştırmayı bu fiyatlarla yineleriz. Köşenin kenarlarının yönleri $0°$ ve $\theta$'dır.

```go file=examples/N20/minimizers/minimizers.go region=saving
// Saving returns what a cut through a corner saves per unit of the distance
// from the vertex. The sides have the directions phi and phi + theta.
func Saving(price Norm, phi, theta float64) float64 {
    a, b := math.Cos(phi), math.Sin(phi)
    c, d := math.Cos(phi+theta), math.Sin(phi+theta)
    return price(a, b) + price(c, d) - price(c-a, d-b)
}
```

| $\theta$ | gerçek uzunluk | dört komşu | sekiz komşu |
| --- | --- | --- | --- |
| $45°$ | $1.23463$ | $1.41421$ | $1.17157$ |
| $90°$ | $0.58579$ | $0$ | $0.58579$ |
| $135°$ | $0.15224$ | $0$ | $0$ |
| $157.5°$ | $0.03843$ | $0$ | $0$ |

$0$ tasarrufu kesindir. İki kenar boyunca giden yolda yön $180°$'den $\theta$'ya değişir. $\varphi_4$ fiyatı yönlerin her dörtte birlik bölgesinde doğrusaldır, $\varphi_8$ ise $45°$'nin komşu katları arasındaki her dilimde doğrusaldır. Her iki yön de bu dilimlerden birinde, aynı dilimde bulunuyorsa, kenarlar boyunca giden yolun maliyeti kirişinki kadardır ve fiyat için üçgen eşitsizliği gereğince hiçbir yolun maliyeti daha az değildir. Dolayısıyla dört komşuyla, kenarları eksenler boyunca olan bir dik açı kalır; sekiz komşuyla ise bir kenarı bir eksen boyunca olan $135°$'lik bir açı kalır, ama hiçbir dik açı kalmaz. *Bir minimum kesimin, hiçbir en küçükleyende bulunmayan köşeleri olabilir*. Daha ince bir ızgara bunları ortadan kaldırmaz, çünkü fiyatlar $h$'ye bağlı değildir.

::: check chk:mnsr-computing
1. @eq:mnsr-linearized ifadesinin hangi terimleri $\nabla u = 0$ olan bir noktada sıfır olur?
2. Dik açıyı $45°$ döndürün; böylece kenarlarının yönleri $45°$ ve $135°$ olsun. Dört komşuyla bir kesme ne kadar tasarruf sağlar?
3. Mertebeyi neden @ex:mnsr-scherk içindeki $Q$ karesinin tamamında değil de $[-1, 1]^2$ üzerinde test ediyoruz?
:::
