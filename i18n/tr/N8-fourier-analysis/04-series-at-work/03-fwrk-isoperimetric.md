---
title: "İzoperimetrik eşitsizlik"
source: content/N8-fourier-analysis/04-series-at-work/03-fwrk-isoperimetric.md
source_hash: "034ba519"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemin $(x, y)$ noktasını $z = x + iy$ olarak yazın. $2\pi$ sürede bir kez dolaşılan kapalı bir eğri o zaman $2\pi$ periyotlu bir $z(\theta)$ fonksiyonudur. Uzunluğu ve alanı, Fourier katsayıları üzerinden toplamlardır.

## Katsayılardan uzunluk ve alan

$z = x + iy$, $\mathbb{R}$ üzerinde $C^1$ sınıfından ve $2\pi$ periyotlu olsun ve $c_n = \hat z(n)$ olsun. Eğri basit olmak zorunda değildir.
$$ \mathcal{A}(z) = \frac12 \int_{-\pi}^{\pi} \big( x(\theta) y'(\theta) - y(\theta) x'(\theta) \big) \, d\theta $$ {#eq:fwrk-signed-area}
sayısına eğrinin işaretli alanı deriz. Saat yönünün tersine dolaşılan basit kapalı bir eğri için Green teoremi, @prop:area-line-integral biçiminde, $\mathcal{A}(z)$'nin eğrinin içindeki bölgenin alanı olduğunu söyler.

::: proposition prop:fwrk-area (Katsayılarla uzunluk ve alan) {lean="none: Mathlib has no area of a closed curve"}
$z$, $\mathbb{R}$ üzerinde $C^1$ sınıfından ve $2\pi$ periyotlu olsun ve $c_n = \hat z(n)$ olsun. O zaman şunlar olur:
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} |z'(\theta)|^2 \, d\theta = \sum_{n \in \mathbb{Z}} n^2 |c_n|^2 , \qquad \mathcal{A}(z) = \pi \sum_{n \in \mathbb{Z}} n |c_n|^2 . $$ {#eq:fwrk-area}
:::

::: proof
@prop:fser-derivative gereğince $\widehat{z'}(n) = in c_n$'dir ve $z'$ için Parseval özdeşliği birinci formülü verir. İkincisi için $\overline{z} z' = (x - iy)(x' + iy') = (x x' + y y') + i (x y' - y x')$, dolayısıyla $x y' - y x' = \operatorname{Im}(\overline{z} z')$ olur. Parseval özdeşliğinin kutuplanmış biçimi, yani @thm:hilb-parseval teoreminin 4. maddesi şunu verir:
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{z(\theta)} \, z'(\theta) \, d\theta = \langle z, z' \rangle = \sum_{n} \overline{c_n} \, (in c_n) = i \sum_n n |c_n|^2 . $$
$|n| \, |c_n|^2 \le n^2 |c_n|^2$ olduğundan seri mutlak yakınsar. Sanal kısımları alın ve $\frac12 \cdot 2\pi = \pi$ ile çarpın.
:::

$n$ ve $-n$ terimlerinin bir resmi vardır. $c_n e^{in\theta} + c_{-n} e^{-in\theta}$ çifti, yarı eksenleri $|c_n| + |c_{-n}|$ ve $\big| |c_n| - |c_{-n}| \big|$ olan bir elipsi $|n|$ kez dolaşır ve işaretli alanı $n \pi (|c_n|^2 - |c_{-n}|^2)$'dir. Demek ki @eq:fwrk-area, $\mathcal{A}(z)$'nin bu elipslerin işaretli alanlarının toplamı olduğunu söyler. @fig:fwrk-curve içindeki resim bir eğriyi ve ilk elipslerini gösteriyor. $z = a \cos\theta + i b \sin\theta$ elipsinin kendisi için $c_{\pm 1} = \frac{a \pm b}{2}$'dir ve öbür katsayılar sıfırdır, dolayısıyla $\mathcal{A}(z) = \pi \big( \frac{(a + b)^2}{4} - \frac{(a - b)^2}{4} \big) = \pi a b$ olur.

::: figure fig:fwrk-curve {fig=n8-fwrk-curve panels=2 width=1.0}
(a)~$z = e^{i\theta} + 0.3 e^{-i\theta} + 0.15 i e^{2i\theta} + 0.05 e^{-2i\theta} + 0.03 e^{3i\theta} + 0.08 e^{-3i\theta}$ kapalı eğrisi (sürekli çizgi), bir elips olan $S_1 z$ kısmi toplamı (kesikli çizgi) ve $S_2 z$ (noktalı çizgi). Eğri için $L = 6.80456$ ve $A = 2.93268$, dolayısıyla $4\pi A/L^2 = 0.79593$'tür. (b)~$n = \pm 2$ ve $n = \pm 3$ çiftlerinin beş kat büyütülmüş elipsleri; işaretli alanları $0.12566$ ve $-0.05184$'tür. Bunlar $S_1 z$'nin $2.85885$ olan alanına eklenince $A$'yı verir.
:::

## Eşitsizlik

$C^1$ sınıfından bir eğrinin uzunluğu $L = \int |z'|$'dir. $|z'|$ hızı sabitken @eq:fwrk-area içindeki birinci formül $L$'nin kendisini verir; yay uzunluğu burada devreye girer.

::: theorem thm:fwrk-isoperimetric (İzoperimetrik eşitsizlik) {lean="none: Mathlib has no area enclosed by a simple closed curve and no isoperimetric inequality"}
$C$, $\mathbb{R}$ üzerinde $C^1$ sınıfından, hız vektörü sıfırdan farklı olan periyodik bir dönüşümle parametrelenmiş basit kapalı bir eğri olsun. $L$ uzunluğu, $A$ ise içindeki bölgenin alanı olsun. O zaman
$$ 4\pi A \le L^2 , $$
olur ve eşitlik, ancak ve ancak $C$ bir çember ise sağlanır.
:::

::: proof
$\gamma : [0, L] \to \mathbb{C}$, eğrinin saat yönünün tersine dolaşılan yay uzunluğu parametrizasyonu olsun. Verilen parametrizasyonun hız vektörü sıfır olmadığından $\gamma$, $|\gamma'| = 1$ olmak üzere $C^1$ sınıfındandır. Verilen dönüşüm periyodik ve $C^1$ sınıfından olduğundan $\gamma$, $L$ periyoduyla $\mathbb{R}$'ye genişler ve $C^1$ sınıfından kalır. $z(\theta) = \gamma(L\theta/2\pi)$ koyun. O zaman $z$'nin periyodu $2\pi$'dir ve hızı sabittir: $|z'(\theta)| = L/2\pi$. @prop:area-line-integral gereğince $A = \mathcal{A}(z)$'dir. Demek ki @eq:fwrk-area gereğince
$$ \frac{L^2}{4\pi^2} = \sum_n n^2 |c_n|^2 , \qquad A = \pi \sum_n n |c_n|^2 , $$
olur, dolayısıyla
$$ L^2 - 4\pi A = 4\pi^2 \sum_{n \in \mathbb{Z}} (n^2 - n) |c_n|^2 . $$ {#eq:fwrk-deficit}
$n$ ve $n - 1$ hiçbir zaman zıt işaretli olmadığından her $n$ tam sayısı için $n^2 - n = n(n - 1) \ge 0$ olur. Demek ki $4\pi A \le L^2$'dir. Eşitlik, ancak ve ancak $n(n - 1) \ne 0$ olan bütün $n$'ler için, yani bütün $n \ne 0, 1$ için $c_n = 0$ ise sağlanır. O zaman $z$ ve $c_0 + c_1 e^{i\theta}$, katsayıları aynı olan sürekli fonksiyonlardır ve @thm:fser-uniqueness gereğince eşittir. Demek ki $C$, merkezi $c_0$ ve yarıçapı $|c_1|$ olan çemberdir. Tersine, yarıçapı $r$ olan bir çember için $L^2 = 4\pi^2 r^2 = 4\pi A$ olur.
:::

Bu, Hurwitz'in 1902 tarihli ispatıdır [@hurwitz1902]. Wirtinger eşitsizliği, eşitlik durumu olmadan, eşitsizliği bir satırda verir. Eğriyi $c_0 = 0$ olacak biçimde öteleyin. O zaman $A = \frac12 \operatorname{Im} \int \overline{z} z' \le \frac12 \int |z| \, |z'|$ olur ve Cauchy-Schwarz eşitsizliği ile @thm:fwrk-wirtinger şunu verir:
$$ A \le \pi \lVert z \rVert_2 \lVert z' \rVert_2 \le \pi \lVert z' \rVert_2^2 = \pi \frac{L^2}{4\pi^2} = \frac{L^2}{4\pi} . $$

@eq:fwrk-deficit içindeki $L^2 - 4\pi A$ açığı, $C$'nin bir çemberden ne kadar uzak olduğunu denetler ve @exr:fwrk-stability bunu uzaklık üzerine bir sınıra dönüştürür. Kendisini kesen kapalı bir eğri için @eq:fwrk-deficit, işaretli alan için yine $4\pi \mathcal{A}(z) \le L^2$ verir. G3 Bölüm 2, izoperimetrik eşitsizliği parçalı $C^1$ eğriler için Schmidt'in karşılaştırma çemberiyle ispatlar; eşitsizlik, uzunluğu sonlu olan bütün kapalı eğriler için geçerlidir [@hurwitz1902].

Yarı eksenleri $2$ ve $1$ olan elips açığın büyüklüğünü gösterir. Uzunluğu bir eliptik integraldir, $L = 9.68845$, ve alanı $2\pi$'dir, dolayısıyla $4\pi A/L^2 = 0.84117$ olur (@exr:fwrk-ellipse).

::: algorithm alg:fwrk-area (Katsayılardan uzunluk ve alan)
1. girdi: kapalı bir eğrinin $|n| \le N$ için $c_n$ katsayıları ve örnek noktalarının sayısı olan bir $M > 2N$
2. $A \leftarrow \pi \sum_{|n| \le N} n |c_n|^2$
3. $j = 0, \dots, M - 1$ için: $\theta_j \leftarrow 2\pi j/M$ ve $v_j \leftarrow \big| \sum_{|n| \le N} in c_n e^{in\theta_j} \big|$
4. $L \leftarrow \frac{2\pi}{M} \sum_j v_j$
5. $L$'yi, $A$'yı ve $4\pi A/L^2$ oranını döndürün
:::

Adım 4, $\int |z'|$ için yamuk kuralıdır; $z'$ sıfır olmadığında $|z'|$ pürüzsüz ve periyodik olduğundan hızlı yakınsar.

```go file=examples/N8/heat/heat.go region=area
area = 0.0
for n, cn := range c {
    area += float64(n) * real(cn*cmplx.Conj(cn))
}
area *= math.Pi
length = 0.0
for j := 0; j < m; j++ {
    theta := 2 * math.Pi * float64(j) / float64(m)
    var v complex128
    for n, cn := range c {
        v += complex(0, float64(n)) * cn * cmplx.Exp(complex(0, float64(n)*theta))
    }
    length += cmplx.Abs(v)
}
length *= 2 * math.Pi / float64(m)
```

::: check chk:fwrk-isoperimetric
1. $z(\theta) = e^{-i\theta}$'nın işaretli alanını @eq:fwrk-area ile bulun. İşaret ne söyler?
2. $0 < \varepsilon < 1$ için $z = e^{i\theta} + \varepsilon e^{-i\theta}$ eğrisi bir elipstir. Yarı eksenlerini ve @eq:fwrk-area ile alanını bulun.
3. İspat, $n$'nin bir tam sayı olmasını nerede kullanır?
:::
