---
title: Eğrisel integralle alan
source: content/N2-multivariable-calculus/13-green/05-green-area.md
source_hash: "bfd26f20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir vektör alanının skaler rotasyoneli 1 ise Green teoremi çift katlı integrali bölgenin alanına çevirir. Bu özelliğe sahip üç vektör alanı, alan için üç formül verir.

::: proposition prop:area-line-integral (Alanın eğrisel integral olarak yazılışı) {lean="none: this library has only the case of a rectangle, not of a general region"}
$D$, @thm:green-general içindeki gibi, Green teoreminin geçerli olduğu bir bölge olsun. O zaman şu eşitlikler sağlanır:
$$ \operatorname{area}(D) = \int_{\partial D} x \, dy = -\int_{\partial D} y \, dx = \frac{1}{2} \int_{\partial D} x \, dy - y \, dx . $$ {#eq:green-area}
:::

::: proof
$(0, x)$, $(-y, 0)$ ve $\tfrac{1}{2}(-y, x)$ vektör alanları $\mathbb{R}^2$ üzerinde $C^1$ sınıfındandır ve her birinin skaler rotasyoneli 1'dir. Green teoremine göre her eğrisel integral $\iint_D 1 \, dA = \operatorname{area}(D)$ olur.
:::

::: example ex:green-ellipse-area (Bir elipsin alanı)
$x^2/a^2 + y^2/b^2 = 1$ elipsi, saat yönünün tersine dolaşılan ve $0 \le t \le 2\pi$ için $(a\cos t, b\sin t)$ ile verilen eğridir. Üçüncü formülle şunu buluruz:
$$ \operatorname{area} = \frac{1}{2} \int_0^{2\pi} \big( a\cos t \cdot b\cos t - b\sin t \cdot (-a\sin t) \big) \, dt = \frac{1}{2} \int_0^{2\pi} ab \, dt = \pi ab . $$
$a = b = r$ için bu, bir diskin alanı olan $\pi r^2$'dir.
:::

## Ayakkabı bağı formülü

Bir çokgen için eğrisel integral sonlu bir toplama dönüşür. Bir çokgenin köşeleri saat yönünün tersi sırasıyla $\mathbf{p}_1 = (x_1, y_1), \dots, \mathbf{p}_n = (x_n, y_n)$ olsun ve $\mathbf{p}_{n+1} = \mathbf{p}_1$ alın.

::: proposition prop:shoelace (Ayakkabı bağı formülü) {lean="none: the proof needs Green's theorem in general for a polygon, which this library has not stated yet"}
Çokgenin sınırı basit kapalı bir eğri ise alanı şudur:
$$ \operatorname{area} = \frac{1}{2} \sum_{i=1}^{n} \big( x_i \, y_{i+1} - x_{i+1} \, y_i \big) . $$ {#eq:green-shoelace}
:::

::: proof
Çokgen, temel bölge olan üçgenlere kesilebilir, bu yüzden @prop:area-line-integral uygulanır. $\tfrac{1}{2} \int x \, dy - y \, dx$ değerini kenar kenar hesaplayalım. $\mathbf{p}_i$ noktasından $\mathbf{p}_{i+1}$ noktasına giden kenar, $0 \le t \le 1$ için $\mathbf{p}_i + t(\mathbf{p}_{i+1} - \mathbf{p}_i)$ ile verilir. $\Delta x = x_{i+1} - x_i$ ve $\Delta y = y_{i+1} - y_i$ alalım. O zaman $dx = \Delta x \, dt$ ve $dy = \Delta y \, dt$ olur ve şunu buluruz:
$$ x \, dy - y \, dx = \big( (x_i + t \Delta x) \Delta y - (y_i + t \Delta y) \Delta x \big) \, dt = (x_i \Delta y - y_i \Delta x) \, dt . $$
$t$ içeren terimler birbirini götürür. Böylece kenar $\tfrac{1}{2}(x_i \Delta y - y_i \Delta x) = \tfrac{1}{2}(x_i y_{i+1} - x_{i+1} y_i)$ verir ve kenarlar üzerinden toplam, @eq:green-shoelace ile verilen formüldür.
:::

$\tfrac{1}{2}(x_i y_{i+1} - x_{i+1} y_i)$ terimi, köşeleri $\mathbf{0}$, $\mathbf{p}_i$ ve $\mathbf{p}_{i+1}$ olan üçgenin işaretli alanıdır. Bu terim, sütunları $\mathbf{p}_i$ ve $\mathbf{p}_{i+1}$ olan matrisin determinantının yarısıdır ve @thm:det-volume gereğince mutlak değeri, bu iki vektör üzerine kurulan paralelkenarın alanının yarısıdır. $\mathbf{p}_{i+1}$, $\mathbf{p}_i$'ye göre saat yönünün tersindeyse işaret pozitiftir. Yani formül, orijinden görülen üçgenleri işaretiyle toplar. Çokgenin ötelenmesi alanını değiştirmez, bu yüzden üçgenleri orijin yerine herhangi bir noktadan alabiliriz. @fig:green-shoelace içindeki resim, negatif üçgenlerin çokgenin dışında kalan parçaları nasıl çıkardığını gösteriyor. Formülün adı, koordinatları iki sütuna yazdığımızda çarpımların oluşturduğu örüntüden gelir: $x_i y_{i+1}$ ve $x_{i+1} y_i$ çarpımları bir ayakkabının bağcıkları gibi çaprazlanır. Bu kurala **ayakkabı bağı formülü** (shoelace formula) denir.

::: figure fig:green-shoelace {fig=n2-shoelace width=0.95}
Köşeleri $(0, 0)$, $(4, 0)$, $(5, 3)$, $(2, 5)$ ve $(-1, 2)$ olan beşgen için ayakkabı bağı formülü, orijin yerine beşgenin dışındaki $\mathbf{o} = (8, 2)$ noktasından hesaplanmıştır. Solda, $\mathbf{o}$ noktasından üç uzak kenara giden ve işaretli alanı pozitif olan üçgenler var. Sağda, iki yakın kenara giden ve işaretli alanı negatif olan üçgenler var. Pozitif üçgenler beşgeni ve biraz daha fazlasını kaplar, negatif üçgenler ise fazla parçayı tam olarak çıkarır. Toplam 20'dir, yani alana eşittir.
:::

::: example ex:green-pentagon (Bir beşgen)
@fig:green-shoelace içindeki beşgen için $x_i y_{i+1} - x_{i+1} y_i$ biçimindeki beş terim şunlardır:
$$ 0 \cdot 0 - 4 \cdot 0 = 0, \quad 4 \cdot 3 - 5 \cdot 0 = 12, \quad 5 \cdot 5 - 2 \cdot 3 = 19, \quad 2 \cdot 2 - (-1) \cdot 5 = 9, \quad (-1) \cdot 0 - 0 \cdot 2 = 0 . $$
Toplamları 40'tır, yani alan 20'dir.
:::

::: algorithm alg:shoelace (Ayakkabı bağı formülü)
1. girdi: bir çokgenin $(x_1, y_1), \ldots, (x_n, y_n)$ köşeleri
2. $s = 0$ olsun
3. $i = 1, \ldots, n$ için:
4. | $j = i + 1$ olsun, $i = n$ ise $j = 1$ olsun
5. | $x_i y_j - x_j y_i$ değerini $s$'ye ekleyin
6. $s/2$ değerini döndürün
:::

Sonuç işaretli alandır: köşeler saat yönünün tersine dizilmişse pozitif, saat yönünde dizilmişse negatiftir. Örneklerdeki `Area` fonksiyonu algoritmayı izler.

```go file=examples/N2/shoelace/shoelace.go region=shoelace
n := len(x)
s := 0.0
for i := 0; i < n; i++ {
    j := (i + 1) % n // the next corner; the last corner is followed by the first
    s += x[i]*y[j] - x[j]*y[i]
}
return s / 2
```

Fonksiyonun testi beşgeni, alanı 3 olan L biçimli bir altıgeni ve işaretli alanı $-1$ olan saat yönündeki bir kareyi kontrol eder. Ayrıca birim çembere içten çizilen ve alanı $\tfrac{n}{2}\sin(2\pi/n)$ olan düzgün $n$-genleri de kontrol eder:

```text
    n           area  pi - area
    6   2.5980762114   5.44e-01
   12   3.0000000000   1.42e-01
   96   3.1393502030   2.24e-03
 1000   3.1415719828   2.07e-05
```

Hata $1/n^2$ gibi azalır, çünkü sinüsün Taylor serisine göre $\tfrac{n}{2}\sin(2\pi/n) = \pi - \tfrac{2\pi^3}{3n^2} + \dots$ olur.

::: pitfall pit:green-shoelace-simple (Kendini kesen bir çokgen)
@eq:green-shoelace formülü basit kapalı bir sınır ister. Sekiz şekli için formül, saat yönünün tersine dolaşılan ilmeğin alanından saat yönünde dolaşılan ilmeğin alanını çıkarır. Genel olarak her nokta, çokgenin o nokta etrafındaki dolanım sayısıyla sayılır. Bu yüzden büyük bir alanı çevreleyen bir çokgen için sonuç 0 olabilir.
:::

## Planimetre

[Planimetre]{.idx}, bir harita ya da çizim üzerindeki bir bölgenin alanını ölçen mekanik bir araçtır. İzleyici denen bir ucu bölgenin sınırı boyunca bir kez dolaştırırsınız ve küçük bir tekerlek bir sayı kaydeder. Green teoremi bu sayının neden alanla orantılı olduğunu açıklar.

@fig:green-planimeter içindeki resim en basit türü, doğrusal planimetreyi gösteriyor. Uzunluğu $L$ olan bir kol, izleyici $T = (x, y)$ noktasını $x$ ekseni üzerinde kayan bir $E = (e, 0)$ dirseğine bağlar. $\theta$ kolun açısı olsun; böylece $x = e + L\cos\theta$ ve $y = L\sin\theta$ olur. Tekerlek kolun üzerindedir ve ekseni kol boyuncadır. Kol kendi doğrultusuna dik hareket ettiğinde tekerlek yuvarlanır, kendi doğrultusu boyunca hareket ettiğinde ise yuvarlanmadan kayar. Bu yüzden izleyici $d\mathbf{r} = (dx, dy)$ kadar hareket ettiğinde, izleyicideki bir tekerlek $d\mathbf{r}$ vektörünün kolun $\mathbf{n} = (-\sin\theta, \cos\theta)$ birim normali boyunca bileşeni kadar yuvarlanır.

İzleyici $|y| < L$ şeridinde kaldığı sürece $\theta$ açısı $(-\pi/2, \pi/2)$ aralığındadır ve $\sin\theta = y/L$, $\cos\theta = \sqrt{L^2 - y^2}/L$ olur. Tekerleğin toplam yuvarlanması şu eğrisel integraldir:
$$ \int_{\partial D} \mathbf{n} \cdot d\mathbf{r} = \int_{\partial D} -\frac{y}{L} \, dx + \frac{\sqrt{L^2 - y^2}}{L} \, dy . $$
İkinci katsayı yalnızca $y$'ye bağlıdır, bu yüzden $x$'e göre kısmi türevi 0'dır. Vektör alanının skaler rotasyoneli $0 - (-1/L) = 1/L$ olur. Green teoremine göre yuvarlanma $\operatorname{area}(D)/L$ olur. Alet yuvarlanmayı $L$ ile çarpar ve alanı gösterir.

::: figure fig:green-planimeter {fig=n2-planimeter width=0.8}
Doğrusal bir planimetre. $E$ dirseği yatay ray üzerinde kayar ve uzunluğu $L$ olan kol onu bir elipsin sınırındaki $T$ izleyicisine bağlar. $T$ noktasındaki tekerlek, $T$'nin kolun $\mathbf{n}$ normali boyunca hareketi kadar yuvarlanır. Elips etrafında bir tur sonunda toplam yuvarlanma, alan bölü $L$ olur.
:::

Kolun başka bir noktasındaki, dirsekten $\ell$ uzaklıktaki bir tekerlek $\mathbf{n} \cdot d\mathbf{r} - (L - \ell) \, d\theta$ kadar yuvarlanır. $\theta$ açısı bir tur sonunda ilk değerine döner, bu yüzden fazladan terimin integrali 0'dır ve tekerleğin konumu önem taşımaz. Örneklerdeki `Planimeter` fonksiyonu, aletin çok sayıda kısa kenarı olan bir çokgen üzerindeki benzetimini yapar. Testi, yarı eksenleri 2 ve 1 olan elipsi ve uzunluğu $L = 4$ olan bir kolu kullanır. Kenar sayısı $m$'yi, $L$ ile yuvarlanmanın çarpımını ve $2\pi$ alanına göre hatayı yazdırır:

```text
     m       L * roll      error
    16   6.1229349178   1.60e-01
    64   6.2730969811   1.01e-02
   256   6.2825545019   6.31e-04
  1024   6.2831458807   3.94e-05
```

::: check chk:green-area
1. Köşeleri $(1, 1)$, $(4, 2)$ ve $(2, 5)$ olan üçgenin alanını ayakkabı bağı formülüyle hesaplayın.
2. Sekiz şeklindeki bir eğrinin sağ ilmeği olan, $-\pi/2 \le t \le \pi/2$ için $(\cos t, \sin 2t)$ eğrisinin içinde kalan alanı hesaplamak için @eq:green-area eşitliğini kullanın.
:::
