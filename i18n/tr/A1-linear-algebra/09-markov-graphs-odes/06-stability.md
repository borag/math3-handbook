---
title: Kararlılık
source: content/A1-linear-algebra/09-markov-graphs-odes/06-stability.md
source_hash: "47960aa9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Aşağı sarkan bir sarkaç küçük bir itişten sonra geri döner. Ucunun üzerinde dengelenmiş bir kurşun kalem ise devrilir. İkisi de başlangıçta durgundur ve fark, ancak bir şey onları ittiğinde ortaya çıkar. Bir durgunluk durumunun yakınında birçok sistem $\mathbf{x}' = A\mathbf{x}$ denklemini izler. Burada $\mathbf{x}$, durgunluk noktasından olan küçük uzaklıktır. Böyle her uzaklık sönüp gidiyorsa durgunluk güvenlidir. Bu kısım, $A$'nın özdeğerlerinin bunu belirlediğini ve yinelemeler için aynı sorunun benzer bir cevabı olduğunu gösterir.

## Kararlı sistemler

::: definition def:stable (Kararlı)
Her çözüm için $t \to \infty$ iken $\mathbf{x}(t) \to \mathbf{0}$ oluyorsa $\mathbf{x}' = A\mathbf{x}$ sistemine **kararlı** (stable) denir. Her çözüm için $k \to \infty$ iken $\mathbf{u}_k \to \mathbf{0}$ oluyorsa $\mathbf{u}_{k+1} = A\mathbf{u}_k$ yinelemesi de kararlıdır.
:::

::: lean def:stable
:::

Birçok kitap buna “asimptotik kararlı” der ve “kararlı” sözünü, çözümlerin sınırlı kalmasından oluşan daha zayıf özellik için saklar. Köşegenleştirilebilir bir matris için cevap @eq:dyn-solution ve @eq:eig-recurrence içindedir. Karmaşık özdeğerlere ve özvektörlere izin veririz ve $e^{(a+bi)t} = e^{at}(\cos bt + i\sin bt)$ karmaşık üstelini kullanırız. $\cos^2 bt + \sin^2 bt = 1$ olduğundan bunun büyüklüğü $|e^{(a+bi)t}| = e^{at}$ olur. Bu tanımla, karmaşık $\lambda$ için de $(e^{\lambda t})' = \lambda e^{\lambda t}$ olur ve @prop:dyn-diagonalizable karmaşık sayılarla geçerli kalır.

::: proposition prop:stability (Özdeğerlerden kararlılık)
$A$, karmaşık sayılar üzerinde köşegenleştirilebilir ve özdeğerleri $\lambda_1, \dots, \lambda_n$ olan gerçek bir $n \times n$ matris olsun.

1. $\mathbf{x}' = A\mathbf{x}$ sistemi, ancak ve ancak her özdeğerin gerçek kısmı negatifse kararlıdır.
2. $\mathbf{u}_{k+1} = A\mathbf{u}_k$ yinelemesi, ancak ve ancak her özdeğer için $|\lambda_i| < 1$ ise kararlıdır.
:::

::: proof
1. Bir özvektör tabanında $\mathbf{x}_0 = \sum c_i\mathbf{v}_i$ yazın. $\mathbf{x}(t) = \sum c_ie^{\lambda_i t}\mathbf{v}_i$ çözümünün terimlerinin büyüklükleri $|c_i|e^{(\operatorname{Re}\lambda_i)t}\|\mathbf{v}_i\|$ olur. Her gerçek kısım negatifse her terim $\mathbf{0}$'a yaklaşır ve $\mathbf{x}(t)$ de öyle. Bir $\lambda = a + bi$ için $a \ge 0$ ise ve özvektörü $\mathbf{v}$ ise, $e^{\lambda t}\mathbf{v}$ büyüklüğü $e^{at}\|\mathbf{v}\| \ge \|\mathbf{v}\|$ olan bir çözümdür. $A$ gerçek olduğundan bu çözümün gerçek kısmı ve sanal kısmı gerçek çözümlerdir. $e^{\lambda t}\mathbf{v}$ sıfıra yaklaşmadığı için bu ikisi birden $\mathbf{0}$'a yaklaşmaz. Yani sistem kararlı değildir.
2. $e^{\lambda_i t}$ yerine büyüklüğü $|\lambda_i|^k$ olan $\lambda_i^k$ ile aynı ispat yürür.
:::

::: lean prop:stability
:::

Önerme, köşegenleştirilebilir olsun olmasın her $A$ için de geçerlidir, ama ispat için @rem:eig-jordan içindeki Jordan biçimi gerekir. @ex:dyn-exp-examples içindeki $\lambda I + N$ matrisi için çözümler $te^{\lambda t}$ içerir. $\lambda < 0$ ise bu terim 0'a yaklaşır, çünkü üstel, $t$ çarpanına üstün gelir. Genel ispatı A2 cildi verir.

## İz ve determinant

$2 \times 2$ bir matris için test hiç özdeğer gerektirmez.

::: corollary cor:dyn-trace-det ($2 \times 2$ bir sistemin kararlılığı)
Gerçek bir $2 \times 2$ $\mathbf{x}' = A\mathbf{x}$ sistemi, ancak ve ancak $\operatorname{tr} A < 0$ ve $\det A > 0$ ise kararlıdır.
:::

::: proof
Özdeğerler gerçekse, ikisi ancak ve ancak toplamları $\operatorname{tr} A$ negatif ve çarpımları $\det A$ pozitifse negatiftir. Özdeğerler $b \ne 0$ olmak üzere $a \pm bi$ ise $\operatorname{tr} A = 2a$ ve $\det A = a^2 + b^2 > 0$ olur ve gerçek kısım $a$ ancak ve ancak $\operatorname{tr} A < 0$ iken negatiftir. Köşegenleştirilebilir olmayan ve çift özdeğeri $\lambda$ olan matrislerde $\operatorname{tr} A = 2\lambda$ ve $\det A = \lambda^2$ olur. @prop:stability sonrasındaki açıklamaya göre bunlar ancak ve ancak $\lambda < 0$ ise kararlıdır.
:::

::: lean cor:dyn-trace-det
:::

@fig:trace-det-stability, @sec:linear-odes kısmındaki dört tür portreyi @fig:trace-det-plane içindeki iz-determinant düzlemine yerleştirir. $\det A = 0$ ekseninin altında eyerler yer alır. Eksenin üstünde $\det A = (\operatorname{tr} A)^2/4$ parabolü düğümleri spirallerden ayırır ve pozitif $\det$ ekseninde merkezler bulunur. Kararlı sistemler, eksenin üstünde solda kalan çeyreği doldurur.

::: figure fig:trace-det-stability {fig=a1-trace-det-stability width=0.75}
$2 \times 2$ sistemleri $\mathbf{x}' = A\mathbf{x}$ için iz-determinant düzlemi. Kararlı sistemler, $\operatorname{tr} A < 0$ ve $\det A > 0$ olan renkli çeyreği doldurur. $\det A = (\operatorname{tr} A)^2/4$ parabolü düğümleri (gerçek özdeğerler) spirallerden (karmaşık özdeğerler) ayırır, eyerler iz ekseninin altında yer alır ve merkezler pozitif determinant ekseni üzerindedir. Noktalar @fig:phase-gallery içindeki dört matrisi gösterir.
:::

::: example ex:dyn-spring (Sönümlü bir yay)
Sürtünmeli bir yay üzerindeki bir kütle, $k > 0$ ve $c \ge 0$ olmak üzere $y'' + cy' + ky = 0$ denklemine uyar. Sistem olarak $A = \begin{bmatrix} 0 & 1 \\ -k & -c \end{bmatrix}$ olur ve $\operatorname{tr} A = -c$, $\det A = k > 0$ bulunur. Sistem ancak ve ancak $c > 0$ ise kararlıdır: her sürtünme kütleyi durgunluğa getirir. $c^2 < 4k$ için $(\operatorname{tr} A, \det A)$ noktası parabolün üstünde kalır, portre bir spiraldir ve kütle azalan genlikle salınır. $c^2 > 4k$ için portre bir düğümdür ve kütle salınmadan sürünerek geri döner. $c = 0$ için portre bir merkezdir ve kütle sonsuza dek salınır.
:::

## Yinelemeler

Bir yineleme için $\operatorname{Re}\lambda = 0$ doğrusunun yerini $|\lambda| = 1$ çemberi alır. Bir Markov zinciri, 1 özdeğerine sahip olduğu için @def:stable anlamında hiçbir zaman kararlı değildir ve gerçekten de durumları $\mathbf{0}$'a değil $\mathbf{q}$'ya yaklaşır. Ama $\mathbf{e}_k = \mathbf{x}_k - \mathbf{q}$ hatası $\mathbf{e}_{k+1} = P\mathbf{e}_k$ koşulunu sağlar ve eleman toplamı 0'dır. Böyle vektörlerin alt uzayında, düzenli bir zincirin özdeğerleri @thm:perron-positive gereğince $|\lambda| < 1$ sağlar ve hataların yinelemesi kararlıdır.

$\mathbf{x}' = A\mathbf{x}$ sistemini çözen bir bilgisayar onu bir yinelemeyle değiştirir. En basit yöntem olan [Euler yöntemi]{.idx}, küçük bir $h$ zaman adımı alır ve o süre boyunca $A\mathbf{x}$ okunu izler:
$$ \mathbf{x}_{k+1} = \mathbf{x}_k + hA\mathbf{x}_k = (I + hA)\mathbf{x}_k . $$
$I + hA$ matrisi, $e^{hA}$ serisinin ilk iki teriminden oluşur ve @sec:matrix-exponential gereğince $e^{hA}$ kesin adımı verir. Özdeğerleri $1 + h\lambda_i$ olduğundan, @prop:stability gereğince yöntem ancak ve ancak her $|1 + h\lambda_i| < 1$ ise kararlıdır. Sistemin kendisi kararlıyken bu koşul bozulabilir, kararlı değilken de sağlanabilir. Bir program iki yinelemeyi karşılaştırır.

::: algorithm alg:phase-portrait (Euler adımları ve kesin çözüm)
1. $\mathbf{x}_0$ noktasından başlayıp $k = 0, \dots, n - 1$ için $\mathbf{x}_{k+1} = \mathbf{x}_k + hA\mathbf{x}_k$ Euler adımlarını hesaplayın
2. @alg:expm ile $E = e^{hA}$ matrisini bir kez hesaplayın ve $\mathbf{y}_0 = \mathbf{x}_0$ noktasından $\mathbf{y}_{k+1} = E\mathbf{y}_k$ kesin örneklerini hesaplayın
3. iki nokta listesini de döndürün
:::

```go file=examples/A1/ode/phase.go region=euler
pts := [][]float64{x0}
x := x0
for range n {
    ax := mulVec(a, x)
    y := make([]float64, len(x))
    for i := range x {
        y[i] = x[i] + h*ax[i] // one step along the arrow Ax
    }
    x = y
    pts = append(pts, x)
}
return pts
```

```go file=examples/A1/ode/phase.go region=exact
step := Expm(a, h) // computed once
pts := [][]float64{x0}
for k := range n {
    pts = append(pts, mulVec(step, pts[k]))
}
return pts
```

::: example ex:dyn-euler-center (Bir merkez üzerinde Euler yöntemi)
$J = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ için çözümler çemberlerdir. Euler matrisi $I + hJ = \begin{bmatrix} 1 & -h \\ h & 1 \end{bmatrix}$, özdeğerleri $1 \pm hi$ ve büyüklükleri $\sqrt{1 + h^2} > 1$ olan bir dönme-ölçekleme matrisidir. Yani her Euler adımı uzunluğu $\sqrt{1 + h^2}$ ile çarpar ve noktalar dışa doğru spiral çizer. $h = 0.25$ ile $t = 6.25$'e kadar olan 25 adım, yaklaşık bir tur, uzunluğu $(1.0625)^{12.5} \approx 2.13$ ile çarpar. @fig:euler-vs-exact spirali gösteriyor.
:::

::: figure fig:euler-vs-exact {fig=a1-euler-vs-exact width=0.6}
$\mathbf{x}' = J\mathbf{x}$ için $(1, 0)$ noktasından başlayan Euler yöntemi: $h = 0.25$ adımları (noktalar, 25 adım) ve $h = 0.1$ adımları (iç spiral, 63 adım). Karşılaştırma, birim çember üzerindeki $e^{khJ}\mathbf{x}_0$ kesin örnekleriyledir (vurgu renginde). Kesin adımlar çember üzerinde kalır, Euler adımları ondan ayrılır.
:::

Kararlı bir sistem için tehlike, büyük bir adımdır. $x' = -10x$ için Euler adımı $1 - 10h$ ile çarpar ve yineleme yalnızca $h < 0.2$ için kararlıdır. $h = 0.3$ adımı $-2$ çarpanını verir ve her gerçek çözüm sönmesine rağmen sayılar işaret değiştiren sıçramalarla patlar. Özdeğerlerinin büyüklükleri çok farklı olan bir sistem, yani bir [katı sistem]{.idx}, Euler yöntemine çok küçük bir $h$ dayatır ve sayısal analiz onun için başka yöntemler kullanır.

::: pitfall pit:dyn-transient (Kararlı, küçük demek değildir)
$A = \begin{bmatrix} -1 & 20 \\ 0 & -1 \end{bmatrix}$ matrisinin çift özdeğeri $-1$'dir ve $\mathbf{x}' = A\mathbf{x}$ kararlıdır. Ama $e^{tA} = e^{-t}\begin{bmatrix} 1 & 20t \\ 0 & 1 \end{bmatrix}$ olur ve $(0, 1)$ noktasından başlayınca ilk eleman $20te^{-t}$, sönmeden önce $t = 1$ anında $20/e \approx 7.4$ değerine ulaşır. Özdeğerler uzun vadeyi belirler, yol boyunca çözümlerin büyüklüğünü değil.
:::

::: check chk:dyn-stability
1. $A = \begin{bmatrix} -3 & 2 \\ 1 & -2 \end{bmatrix}$ için $\mathbf{x}' = A\mathbf{x}$ kararlı mıdır? Aynı $A$ için $\mathbf{u}_{k+1} = A\mathbf{u}_k$ kararlı mıdır?
2. $x' = -4x$ için Euler yöntemi hangi $h > 0$ adımlarında kararlıdır?
3. $2 \times 2$ bir matrisin izi $-1$, determinantı $-6$'dır. $\mathbf{x}' = A\mathbf{x}$ nasıl bir portreye sahiptir?
:::
