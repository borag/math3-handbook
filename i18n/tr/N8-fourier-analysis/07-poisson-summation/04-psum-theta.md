---
title: "Teta fonksiyonu"
source: content/N8-fourier-analysis/07-poisson-summation/04-psum-theta.md
source_hash: "bbbb8be1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N5, zeta fonksiyonunu analitik olarak devam ettirmek için $\theta(t) = \sum_{n \in \mathbb{Z}} e^{-\pi n^2 t}$ [[theta-function|teta fonksiyonunu]] (@def:gz-theta) kullandı ve @prop:gz-theta önermesindeki dönüşüm yasasını bir alıştırmadan aldı. Bu ciltte $\theta$ bir açıdır, dolayısıyla aynı fonksiyonu harfin başka bir biçimiyle yazarız:
$$ \vartheta(t) = \sum_{n \in \mathbb{Z}} e^{-\pi n^2 t} = 1 + 2 \sum_{n=1}^{\infty} e^{-\pi n^2 t} \qquad (t > 0) . $$ {#eq:psum-theta-def}

::: theorem thm:psum-theta (Teta fonksiyonunun dönüşüm yasası)
Her $t > 0$ için şu geçerlidir:
$$ \vartheta\Big( \frac1t \Big) = \sqrt t \; \vartheta(t) . $$ {#eq:psum-theta}
:::

::: proof
$f(x) = e^{-\pi x^2/t}$ olsun; bu bir Schwartz fonksiyonudur. $\delta = \frac1t$ ile @thm:ftr-gaussian gereğince $\hat f(\xi) = \sqrt t \, e^{-\pi t \xi^2}$'dir. @eq:psum-poisson-zero formülü $\sum_n e^{-\pi n^2/t} = \sqrt t \, \sum_k e^{-\pi t k^2}$ olduğunu söyler.
:::

::: lean thm:psum-theta
:::

Bu, @prop:gz-theta önermesini ispatlar. @exr:gz-theta-proof alıştırmasındaki ispat, bu akıl yürütmenin tek bir fonksiyon için yapılmış hâliydi.

$t \to \infty$ iken $\vartheta(t) \to 1$ üstel olarak hızlıdır. Küçük $t$ için yasa $\vartheta(t) = t^{-1/2} \vartheta(\frac1t)$ verir, dolayısıyla $\vartheta(t) - t^{-1/2}$ yaklaşık $2 t^{-1/2} e^{-\pi/t}$'dir. $t = 0.1$'de bu fark $1.4 \cdot 10^{-13}$'tür. @fig:psum-theta içindeki resim iki ucu da gösteriyor.

::: figure fig:psum-theta {fig=n8-psum-theta width=0.85}
$0 < t \le 4$ için $\vartheta(t)$ teta fonksiyonu (düz çizgi) ve $\vartheta(\frac1t) = \sqrt t \, \vartheta(t)$ (kesikli çizgi). $t = 1$ sabit noktasında, $\vartheta(1) = 1.0864$ yüksekliğinde kesişirler. $t < \frac12$ için düz çizgi $t^{-1/2}$'ye, $t > 2$ için $1$'e yakındır.
:::

$t = 1$ sabit noktasında yasa değer hakkında hiçbir şey söylemez, ama eğimi belirler: $\vartheta'(1) = -\frac14 \vartheta(1)$ (@exr:psum-theta-hermite). Değerin kendisi kapalı biçimde bilinir:
$$ \vartheta(1) = \frac{\pi^{1/4}}{\Gamma(3/4)} = 1.0864348\ldots $$ {#eq:psum-theta-one}
Bunu ispatsız ifade ediyoruz. Bu değer, Jacobi'nin $\vartheta(1)^2 = \frac{2K}{\pi}$ formülünden çıkar; burada $K = \int_0^{\pi/2} (1 - \frac12 \sin^2 \varphi)^{-1/2} d\varphi$, değeri gama fonksiyonuyla bilinen bir eliptik integraldir [@jacobi1829; @olver2026, Bölüm 19 ve 20].

## Teta fonksiyonunun hesaplanması

Yasa her $t > 0$ sayısını en az $1$ olan bir sayıya indirger. Orada $|n| \ge 4$ olan terimler $3 \cdot 10^{-22}$'den azını ekler.

::: algorithm alg:psum-theta (Daha hızlı toplamla teta fonksiyonu)
1. girdi: bir $t > 0$ sayısı.
2. $t < 1$ ise $\vartheta(\frac1t)$'yi aşağıdaki adımlarla hesaplayın ve $t^{-1/2} \vartheta(\frac1t)$ değerini döndürün.
3. $s = 0$ koyun ve $n = 1, 2, \dots$ için $a = e^{-\pi n^2 t}$ değerini hesaplayın. $a < 10^{-17}$ olunca durun; değilse $a$'yı $s$'ye ekleyin.
4. çıktı: $1 + 2s$.
:::

```go file=examples/N8/poisson/poisson.go region=theta
if t < 1 {
    return Theta(1/t) / math.Sqrt(t)
}
s := 0.0
for n := 1.0; ; n++ {
    a := math.Exp(-math.Pi * n * n * t)
    if a < 1e-17 {
        return 1 + 2*s
    }
    s += a
}
```

$t = 0.01$'de program $10 \, \vartheta(100)$'ü hesaplar. Burada $e^{-100\pi}$, $10^{-136}$'dan küçüktür, dolayısıyla cevap $n = 0$ teriminden $10.0000000$ olarak çıkar. Tanımdaki seri on basamak için $|n| \le 26$'yı, yani $53$ terimi gerektirir (@exr:psum-theta-compute).

## Jacobi'nin iki değişkenli teta fonksiyonu

@eq:psum-poisson formülü genel bir $x$'te daha fazlasını verir ve Gauss fonksiyonu karmaşık parametrelere izin verir. $x \in \mathbb{C}$ ve $\operatorname{Re} z > 0$ için şöyle tanımlayalım:
$$ \vartheta(x, z) = \sum_{n \in \mathbb{Z}} e^{-\pi n^2 z} e^{2\pi i n x} . $$ {#eq:psum-theta-two}
Demek ki $\vartheta(0, t) = \vartheta(t)$'dir ve karmaşık $z$ için $\vartheta(0, z)$ yerine $\vartheta(z)$ de yazarız. Isı çekirdeği $H_t(\theta) = \vartheta(\frac{\theta}{2\pi}, \frac t\pi)$'dir. $|x| \le R$ ve $\operatorname{Re} z \ge \sigma > 0$ için terimler en çok $e^{-\pi\sigma n^2 + 2\pi R|n|}$'dir ve bunların toplamı sonludur. Demek ki $\vartheta(x, z)$ süreklidir ve her değişkende holomorftur. $\sqrt z$ karekökü, gerçek kısmı pozitif olandır ve $\operatorname{Re} z > 0$ üzerinde holomorftur.

::: proposition prop:psum-theta-two (İki değişkende dönüşüm)
$x \in \mathbb{C}$ ve $\operatorname{Re} z > 0$ olsun. O zaman
$$ \sum_{n \in \mathbb{Z}} e^{-\pi z (x + n)^2} = \frac{1}{\sqrt z} \sum_{k \in \mathbb{Z}} e^{-\pi k^2/z} e^{2\pi i k x} , $$ {#eq:psum-theta-shift}
yani $\vartheta(x, \frac1z) = \sqrt z \; e^{-\pi z x^2} \, \vartheta(izx, z)$ olur. Özel olarak $\vartheta(\frac1z) = \sqrt z \, \vartheta(z)$'dir.
:::

::: proof
$z > 0$ ve gerçek $x$ için bu, dönüşümü $z^{-1/2} e^{-\pi\xi^2/z}$ olan $e^{-\pi z x^2}$ fonksiyonu için @eq:psum-poisson eşitliğidir.

Gerçek bir $x$'i sabitleyin. İki taraf da $\operatorname{Re} z > 0$ yarı düzleminde $z$'ye göre holomorftur: orada $\operatorname{Re} \frac1z = \frac{\operatorname{Re} z}{|z|^2} > 0$'dır ve iki seri de kompakt kümelerde düzgün yakınsar. Pozitif gerçek eksen üzerinde çakışırlar, dolayısıyla özdeşlik teoremi (@thm:cif-identity) gereğince yarı düzlemde çakışırlar.

Şimdi $z$'yi sabitleyin. İki taraf da $x$'in tam fonksiyonudur ve gerçek $x$ için çakışırlar. Özdeşlik teoremi gereğince her $x \in \mathbb{C}$ için çakışırlar.

@eq:psum-theta-shift eşitliğinin sağ tarafı $z^{-1/2} \vartheta(x, \frac1z)$'dir. Solda $(x + n)^2 = x^2 + 2nx + n^2$ ve $-2\pi z n x = 2\pi i n (izx)$'tir. Demek ki sol taraf $e^{-\pi z x^2} \vartheta(izx, z)$'dir.
:::

::: lean prop:psum-theta-two
:::

Gerçek $x$ ve $z = \frac{\pi}{t}$ için @eq:psum-theta-shift yine @eq:psum-heat eşitliğidir. Fonksiyon $x$'te $1$ periyotludur. $iz$ kadar öteleme, $-\pi n^2 z - 2\pi n z = -\pi (n + 1)^2 z + \pi z$ olduğundan $\vartheta(x + iz, z) = e^{\pi z - 2\pi i x} \vartheta(x, z)$ verir. Jacobi, N5, Bölüm 13'ün eliptik fonksiyonlarını böyle fonksiyonlardan kurdu.

::: check chk:psum-theta
1. $\vartheta(4)$'ü altı ondalık basamağa kadar hesaplayın ve buradan $\vartheta(\frac14)$'ü çıkarın.
2. @eq:psum-poisson eşitliğinde hangi $f$ ve hangi $x$, $\sum_n (-1)^n e^{-\pi n^2 t} = t^{-1/2} \sum_k e^{-\pi (k + 1/2)^2/t}$ eşitliğini verir?
3. $\operatorname{Re} z > 0$ için $\vartheta(z + 2i) = \vartheta(z)$ olduğunu gösterin.
:::
