---
title: "Dirichlet çekirdeği"
source: content/N8-fourier-analysis/02-convergence-summability/02-fejr-dirichlet.md
source_hash: "10f25d0e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:fejr-dirichlet-kernel (Dirichlet çekirdeği)
$N \ge 0$ için şu trigonometrik polinoma **Dirichlet çekirdeği** (Dirichlet kernel) denir:
$$ D_N(t) = \sum_{n=-N}^{N} e^{int} = 1 + 2 \sum_{k=1}^{N} \cos kt . $$
:::

::: lean def:fejr-dirichlet-kernel
:::

Bu, N3'teki @eq:baire-dirichlet-kernel çekirdeğidir ve Bölüm 1, $S_N f = D_N * f$ yazdı.

::: proposition prop:fejr-dirichlet-formula (Evrişim olarak kısmi toplamlar) {lean="none: Mathlib has no Dirichlet kernel and no partial sums as a convolution"}
$f$ çember üzerinde integrallenebilir ve $N \ge 0$ olsun.

1. $S_N f = D_N * f$'dir, yani her $\theta$ için $S_N f(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta - t) D_N(t) \, dt$ olur.
2. $t \notin 2\pi\mathbb{Z}$ için $D_N(t) = \dfrac{\sin \big( (N + \frac12) t \big)}{\sin \frac{t}{2}}$ ve $D_N(2\pi k) = 2N + 1$ olur.
3. $D_N$ gerçek değerli bir çift fonksiyondur ve $\frac{1}{2\pi} \int_{-\pi}^{\pi} D_N(t) \, dt = 1$ olur.
:::

::: proof
Madde 1 ve 2, Bölüm 1'deki $S_N f = D_N * f$ formülü ile @eq:baire-dirichlet-kernel formülüdür.

Madde 3. $\pm n$ terimlerinin toplamı, ortalaması $0$ olan $2 \cos nt$'dir.
:::

@fig:fejr-dirichlet içindeki resim $D_5$ ve $D_{10}$'u gösteriyor, @alg:fejr-kernels algoritması da çekirdekleri hesaplıyor.

::: figure fig:fejr-dirichlet {fig=n8-fejr-dirichlet width=0.95}
$[-\pi, \pi]$ üzerinde $D_5$ ve $D_{10}$ Dirichlet çekirdekleri, $0$'daki $11$ ve $21$ tepeleri ve $\pm 1/\sin \frac{t}{2}$ zarfı (kesikli) ile. İkisinin de ortalaması $1$'dir ve ikisi de negatif değerler alır.
:::

::: algorithm alg:fejr-kernels (Kapalı biçimleriyle üç çekirdek)
1. verilen: $N$ ya da $r$ ve bir $t$ noktası
2. $|\sin \frac{t}{2}| < 10^{-12}$ ise $D_N(0) = 2N + 1$ ve $F_N(0) = N + 1$ değerlerini döndürün
3. değilse $D_N(t) = \sin \big( (N + \frac12) t \big) / \sin \frac{t}{2}$ ve $F_N(t) = \sin^2 \big( \frac{(N+1) t}{2} \big) / \big( (N + 1) \sin^2 \frac{t}{2} \big)$ değerlerini döndürün
4. $0 \le r < 1$ için $P_r(t) = (1 - r^2) / (1 - 2r \cos t + r^2)$ değerini döndürün
:::

```go file=examples/N8/kernels/kernels.go region=kernels
func Dirichlet(n int, t float64) float64 {
    s := math.Sin(t / 2)
    if math.Abs(s) < 1e-12 {
        return float64(2*n + 1)
    }
    return math.Sin((float64(n)+0.5)*t) / s
}

func Fejer(n int, t float64) float64 {
    s := math.Sin(t / 2)
    if math.Abs(s) < 1e-12 {
        return float64(n + 1)
    }
    u := math.Sin(float64(n+1) * t / 2)
    return u * u / (float64(n+1) * s * s)
}

func Poisson(r, t float64) float64 {
    return (1 - r*r) / (1 - 2*r*math.Cos(t) + r*r)
}
```

Testler $D_N(0) = 2N + 1$ ve $F_N(0) = N + 1$ değerlerini kontrol eder, kapalı biçimleri kosinüs toplamlarıyla karşılaştırır ve ortalamaların $1$ olduğunu doğrular.

## Lebesgue sabitleri

$N$ mertebeli Lebesgue sabiti, $|D_N|$'nin ortalamasıdır:
$$ L_N = \lVert D_N \rVert_1 = \frac{1}{2\pi} \int_{-\pi}^{\pi} |D_N(t)| \, dt . $$
Madde 1 gereğince $|S_N f(\theta)| \le L_N \lVert f \rVert_\infty$ olur ve N3, $f \mapsto S_N f(0)$ dönüşümünün normunun gerçek $C(\mathbb{T})$ üzerinde, dolayısıyla $C(\mathbb{T})$ üzerinde de $L_N$ olduğunu gösterdi (@prop:baire-lebesgue-constants).

::: example ex:fejr-lebesgue-bounds ($L_N$'nin büyüklüğü)
$N \ge 1$ için şu geçerlidir:
$$ \frac{4}{\pi^2} \log(N + 1) \le L_N \le 1 + \log \big( \pi (N + \tfrac12) \big) . $$ {#eq:fejr-lebesgue-bounds}
Soldaki eşitsizlik @eq:baire-lebesgue-constants eşitsizliğidir. Sağdaki için, $D_N$ çift fonksiyondur ve içbükeylik gereğince $[0, \pi]$ üzerinde $\sin \frac{t}{2} \ge \frac{t}{\pi}$'dir. Demek ki şu elde edilir:
$$ L_N = \frac{1}{\pi} \int_0^\pi \frac{|\sin (N + \frac12) t|}{\sin \frac{t}{2}} \, dt \le \int_0^\pi \frac{|\sin (N + \frac12) t|}{t} \, dt . $$
$a = 1/(N + \frac12)$ olsun. $[0, a]$ üzerinde integrant en çok $N + \frac12$'dir, dolayısıyla bu parça en çok $1$'dir. $[a, \pi]$ üzerinde integrant en çok $\frac1t$'dir ve bunun integrali $\log(\pi / a)$'dır.
:::

N7'deki @alg:omap-lebesgue algoritması, pakette yinelenmiş hâliyle, $L_{10} = 2.2234$ ve $L_{100} = 3.1388$ verir. $L_N - \frac{4}{\pi^2} \log N$ farkı $N = 100$ ve $N = 1000$'de $1.27$'ye yakındır, dolayısıyla doğru sabit $\frac{4}{\pi^2}$'dir (@fig:fejr-lebesgue).

::: figure fig:fejr-lebesgue {fig=n8-fejr-lebesgue width=0.95}
$N = 1, \dots, 100$ için $L_N$ Lebesgue sabitleri (noktalar) ile $\frac{4}{\pi^2} \log N$ ve $\frac{4}{\pi^2} \log N + 1.27$ (eğriler).
:::

## Dirichlet çekirdeği neden başarısız olur

Kısım 2.4, üç özelliğin yakınsaklığı zorunlu kıldığını gösterir: $1$ olan ortalama, $|K_N|$'nin ortalamaları için ortak bir sınır ve her $\delta \le |t| \le \pi$ kümesini terk eden kütle. Dirichlet çekirdeği bunlardan yalnızca birincisini taşır.

::: check chk:fejr-dirichlet
1. $D_1(t) = 1 + 2 \cos t$ yazın ve $[-\pi, \pi]$ içindeki sıfırlarını bulun. Bunları kapalı biçimin $\frac{2\pi j}{2N + 1}$ sıfırlarıyla karşılaştırarak kontrol edin.
2. $f(\theta) = e^{ik\theta}$ olsun. $D_N * f$'yi evrişimin tanımından hesaplayın ve bunun $|k| \le N$ için $f$, $|k| > N$ için $0$ olduğunu kontrol edin.
3. Neden her $N$ için $L_N \ge 1$'dir?
:::
