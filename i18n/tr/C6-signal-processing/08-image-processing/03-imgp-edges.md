---
title: "Kenarlar"
source: content/C6-signal-processing/08-image-processing/03-imgp-edges.md
source_hash: "801c0a90"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kenar, gri değerin, karşıya geçerken hızlı değiştiği bir çizgidir. Değişimi bir gradyanla ölçeriz.

::: definition def:imgp-gradient (Bir görüntünün gradyanı)
Bir $f$ görüntüsünün $(i, j)$ pikselindeki gradyanı, merkezî farkların $\nabla f[i,j] = (d_x, d_y)$ ikilisidir:
$$ d_x = \tfrac12 \big( f[i, j+1] - f[i, j-1] \big) , \qquad d_y = \tfrac12 \big( f[i+1, j] - f[i-1, j] \big) , $$ {#eq:imgp-gradient}
burada görüntünün dışındaki bir indis için en yakın piksel alınır. Büyüklüğü $|\nabla f[i,j]| = \sqrt{d_x^2 + d_y^2}$'dir.
:::

::: lean def:imgp-gradient
:::

## Bir türev önce yumuşatma ister

Görüntüde standart sapması $\sigma$ olan beyaz gürültü olsun. O zaman merkezî bir farkın standart sapması $\frac{\sigma}{\sqrt 2}$'dir. @eq:ltis-noise-gain gereğince bir filtre varyansı, ağırlıklarının kareleri toplamıyla çarpar. Önce, genişliği $s$ olan bir Gauss fonksiyonuyla yumuşatırız. Yumuşatılmış gürültünün farkı, $\frac{\partial G_s}{\partial x}$ ile filtrelenmiş gürültüye yakındır ve şu geçerlidir:
$$ \int_{\mathbb{R}^2} \Big( \frac{\partial G_s}{\partial x} \Big)^2 dx \, dy = \int_{\mathbb{R}^2} \frac{x^2}{s^4} \, G_s^2 \, dx \, dy = \frac{1}{8\pi s^4} . $$ {#eq:imgp-derivative-noise}
Demek ki gürültü yaklaşık $\frac{\sigma}{s^2 \sqrt{8\pi}}$'ye iner. $s = 2$ için bu $0.0499 \, \sigma$'dır, ızgaradaki filtrede ise $0.0470 \, \sigma$'dır. Bir kenarın eğimi de azalır, ama daha yavaş.

::: proposition prop:imgp-edge (Yumuşatılmış bir basamak) {lean="none: the gradient of a smoothed step needs the convolution of a half plane indicator with the Gaussian and its derivative, which has no short proof from Mathlib"}
$\nu \in \mathbb{R}^2$ bir birim vektör, $d \in \mathbb{R}$ ve $A > 0$ olsun. $\langle x, \nu \rangle > d$ olan yerde $f(x) = b + A$, başka yerlerde $f(x) = b$ olsun. O zaman $u = G_s * f$ için şu geçerlidir:
$$ \nabla u(x) = \frac{A}{s \sqrt{2\pi}} \, e^{-r^2/(2s^2)} \, \nu , \qquad \Delta u(x) = -\frac{A \, r}{s^3 \sqrt{2\pi}} \, e^{-r^2/(2s^2)} , \qquad r = \langle x, \nu \rangle - d . $$ {#eq:imgp-edge}
Demek ki $|\nabla u|$ tam olarak $r = 0$ kenar doğrusu üzerinde en büyüktür, gradyan kenara dik yönde parlak tarafa doğru bakar ve Laplasyen bu doğru üzerinde işaret değiştirir.
:::

::: proof
Gauss fonksiyonu dönmeler altında değişmez, dolayısıyla koordinatları $\nu = (1, 0)$ olacak biçimde seçebiliriz. O zaman $f$ yalnızca $x_1$'e bağlıdır ve ikinci değişken üzerinden integral $1$'dir. Demek ki
$$ u(x) = b + A \int_{-\infty}^{x_1 - d} \frac{1}{s \sqrt{2\pi}} \, e^{-z^2/(2s^2)} \, dz . $$
$x_1$'e göre bir türev $\nabla u$'yu, ikinci bir türev $\Delta u$'yu verir.
:::

Kenarın üzerinde eğim $\frac{A}{s\sqrt{2\pi}}$'dir. @eq:imgp-derivative-noise içindeki gürültüye bölününce bu $\frac{2sA}{\sigma}$'dır ve $s$ ile büyür. Açılıştaki resimde $A = 1$, $\sigma = 0.2$ ve $s = 2$'dir ve oran $20$'dir. Yumuşatma olmadan, kenarın iki yanı arasındaki tek bir fark için eğim $\frac12$, gürültü $0.141$ ve oran $3.5$'tir.

Büyük bir genişliğin bedeli vardır. Eğri kenarları kaydırır ve birbirine yakın kenarları birleştirir. Düzlemde yarıçapı $20$ olan bir disk ve $s = 2$ için, bir yarıçap boyunca eğim merkezden $19.90$ uzaklıkta en büyüktür. Laplasyen $20.10$'da işaret değiştirir.

## Sobel maskeleri

*Sobel maskeleri*, farkın yönüne dik yönde $\frac14 (1, 2, 1)$ ağırlıklarıyla yumuşatır:
$$ \frac18 \begin{pmatrix} 1 & 0 & -1 \\ 2 & 0 & -2 \\ 1 & 0 & -1 \end{pmatrix} , \qquad \frac18 \begin{pmatrix} 1 & 2 & 1 \\ 0 & 0 & 0 \\ -1 & -2 & -1 \end{pmatrix} . $$ {#eq:imgp-sobel}
@eq:imgp-filter içinde birincisi satır boyunca bir fark verir. Sağ tarafındaki $-1$ elemanları soldaki piksellerle karşılaşır.

::: example ex:imgp-sobel (Bir çubuk)
$6 \times 6$ piksellik bir görüntü, 1'den başlayarak sayınca 1-4 numaralı satırlarda ve 3 ve 4 numaralı sütunlarda $8$, başka yerlerde $0$'dır. Demek ki üst sınırdan bir çubuk sarkar. Birinci maske, satır satır, şunu verir:
$$ \begin{pmatrix} 0 & 4 & 4 & -4 & -4 & 0 \\ 0 & 4 & 4 & -4 & -4 & 0 \\ 0 & 4 & 4 & -4 & -4 & 0 \\ 0 & 3 & 3 & -3 & -3 & 0 \\ 0 & 1 & 1 & -1 & -1 & 0 \\ 0 & 0 & 0 & 0 & 0 & 0 \end{pmatrix} . $$
Örneğin 4 numaralı satırda $\frac14 (1, 2, 1)$ ağırlıkları çubuğun $8, 8, 0$ değerleriyle karşılaşır ve $6$ verir, bunun yarısı da $3$'tür. İkinci maske 4 ve 5 numaralı satırlarda $(0, -1, -3, -3, -1, 0)$, öbürlerinde $0$ verir. 1-3 numaralı satırlarda gradyanın büyüklüğü iki uzun kenarda $4$'tür. Köşede, yani 4 numaralı satır ve 3 numaralı sütunda, büyüklük $\sqrt{3^2 + 3^2} = 4.24$'tür ve yön çaprazdır.

Çubuğun üst ucu hiçbir şey vermez: dışarıda en yakın piksel çubuğu devam ettirir.
:::

## Canny'nin bulucusu

**Kenar bulma** (edge detection), kenarların üzerindeki pikselleri işaretler. $|\nabla f|$ için bir eşik yetmez, çünkü o zaman her kenar kalın bir şerit olur. @prop:imgp-edge daha iyi bir kural önerir: bir pikseli yalnızca büyüklük kenara dik yönde en büyükse tutun. Canny ikinci bir kural ekler: zayıf kenar pikselleri yalnızca güçlü olanlara bağlıysa sayılır.

::: algorithm alg:imgp-canny (Canny'nin kenar bulucusu)
Girdi: bir $f$ görüntüsü, bir $s$ genişliği ve `low` en çok `high` olmak üzere `low` ve `high` eşikleri.

```go file=examples/C6/imaging/edges.go region=canny
dx, dy := Gradient(Smooth(f, s))
size := New(m, n, func(i, j int) float64 { return math.Hypot(dx[i][j], dy[i][j]) })
for i := range weak {
    for j := range weak[i] {
        // the step (a, b) to the neighbor nearest to the direction of the gradient
        t := math.Round(math.Atan2(dy[i][j], dx[i][j])*4/math.Pi) * math.Pi / 4
        a, b := int(math.Round(math.Sin(t))), int(math.Round(math.Cos(t)))
        z := size[i][j]
        weak[i][j] = z >= low && z > size.At(i+a, j+b) && z >= size.At(i-a, j-b)
    }
}
var follow func(i, j int)
follow = func(i, j int) {
    if !inside(i, j) || edge[i][j] || !weak[i][j] {
        return
    }
    edge[i][j] = true
    for k := 0; k < 9; k++ {
        follow(i+k/3-1, j+k%3-1)
    }
}
for i := range weak {
    for j := range weak[i] {
        if size[i][j] >= high {
            follow(i, j)
        }
    }
}
```
:::

Her piksel gradyanının büyüklüğünü, gradyanın yönüne en yakın iki komşusuyla karşılaştırır. Büyüklük öndekinden büyükse, arkadakinden küçük değilse ve en az `low` ise piksel bir adaydır. Son döngü, büyüklüğü en az `high` olan adaylardan başlar ve sekiz komşunun hepsi üzerinden zincirleri izler.

@fig:imgp-edges içinde $s = 2$, `low` $= 0.05$ ve `high` $= 0.1$'dir. Gürültü olmadan program $148$ piksel bulur, her birinin çembere uzaklığı en çok $0.70$'tir. Gürültüyle $149$ piksel bulur, her birinin çembere uzaklığı en çok $0.80$'dir ve açıdaki en büyük boşluk $5$ dereceden küçüktür. Eşikler, yaklaşık $0.01$ olan gürültü ile kenarın $0.20$ eğimi arasındadır.

::: check chk:imgp-edges
1. Yumuşatılmış bir basamağın gradyanı neden kenar boyunca değil de kenara dik yöndedir?
2. Görüntüye bir sabit eklenir. @alg:imgp-canny algoritmasının kenarlarına ne olur? Ya görüntü $2$ ile çarpılırsa?
3. `high`, gradyanın bütün büyüklüklerinden büyükse algoritma hangi pikselleri döndürür?
:::
