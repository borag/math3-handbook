---
title: "Lasso"
source: content/C5-data-analysis/04-ridge-lasso/03-rgl-lasso.md
source_hash: "944d519c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ridge regresyonu bir katsayıyı hiçbir zaman 0 yapmaz, çünkü her küçültme çarpanı pozitiftir. Ölçümleri atabilmek için C4'ün [[lasso|lasso]]su, $b$'nin uzunluğunun karesi yerine onun 1-normunu koyar. Bu kısım bir vektörün lassoyu ne zaman çözdüğünü ifade eder ve 1-normun neden sıfırlar verdiğini gösterir.

## Problem

$\lambda > 0$ olsun. Bu bölümde lasso şu fonksiyonu minimize eder:
$$ F(b) = \frac{1}{2n} \lVert y - Xb \rVert^2 + \lambda \lVert b \rVert_1 . $$ {#eq:rgl-lasso}
Bu, $X/\sqrt{n}$ matrisi ve $y/\sqrt{n}$ vektörüyle @eq:prox-lasso problemidir. $1/n$ çarpanı, $\lambda$'nın ölçeğini satır sayısından bağımsız kılar. Dolayısıyla lassonun ağırlığı ile @eq:rgl-ridge içindeki ridge regresyonunun ağırlığı farklı ölçeklerdedir.

$F$ fonksiyonu dışbükey ve süreklidir ve $F(b) \ge \lambda \lVert b \rVert_1$ olur. Bu yüzden $F(b) \le F(0)$ olan küme kapalı ve sınırlıdır ve $F$'nin bir minimum noktası vardır. $X$'in rankı $p$ ise kuadratik kısım kesin dışbükeydir ve minimum noktası tektir. Şaraplarda rank 11'dir. Bundan sonra $\hat\beta_\lambda$, @eq:rgl-lasso için bir minimum noktasını gösterir; $\lambda$'sız $\hat\beta$ ise yine en küçük karelerdir.

## Optimallik koşulları

::: theorem thm:rgl-lasso-kkt (Lassonun optimallik koşulları)
Bir $\hat b$ vektörü @eq:rgl-lasso fonksiyonunu ancak ve ancak, $r = y - X \hat b$ artığıyla, her $j$ için şu koşul sağlanıyorsa minimize eder:
$$ \frac{1}{n} x_j^{\mathsf T} r = \lambda \operatorname{sign}(\hat b_j) \ \text{ eğer } \hat b_j \ne 0 , \qquad \Big\lvert \frac{1}{n} x_j^{\mathsf T} r \Big\rvert \le \lambda \ \text{ eğer } \hat b_j = 0 . $$ {#eq:rgl-kkt}
:::

::: proof
$F$ fonksiyonu dışbükeydir; bu yüzden @prop:cvxf-optimality-subgradient gereğince $\hat b$ noktası onu ancak ve ancak $0 \in \partial F(\hat b)$ ise minimize eder. Kuadratik kısım türevlenebilirdir, gradyanı $-X^{\mathsf T}(y - Xb)/n$'dir ve alt diferansiyeli bu gradyandır. @prop:cvxf-subdifferential-rules önermesinin 1. ve 2. kuralları gereğince
$$ \partial F(\hat b) = -\frac{1}{n} X^{\mathsf T} r + \lambda \, \partial \lVert \cdot \rVert_1 (\hat b) . $$
@eq:cvxf-l1-subdifferential gereğince $\partial \lVert \cdot \rVert_1(\hat b)$, $\hat b_j \ne 0$ olan yerlerde $g_j = \operatorname{sign}(\hat b_j)$, $\hat b_j = 0$ olan yerlerde $g_j \in [-1, 1]$ olan $g$ vektörlerinin kümesidir. Dolayısıyla $0 \in \partial F(\hat b)$, böyle bir $g$ için $X^{\mathsf T} r / n = \lambda g$ demektir. Eleman eleman yazıldığında bu, @eq:rgl-kkt koşuludur.
:::

::: lean thm:rgl-lasso-kkt
:::

$x_j^{\mathsf T} r / n$ sayısı, $j$ sütununun artıkla kovaryansıdır. Bir çözümde, modeldeki her sütunun artıkla kovaryansı, işareti sütunun katsayısının işareti olmak üzere $\pm\lambda$'dır. Modelin dışındaki hiçbir sütunun kovaryansı mutlak değerce daha büyük değildir. En küçük kareler bu kovaryansların hepsini 0 yapar. Lasso ise her katsayıyı, uyumdaki kazancın 1-normun birimi başına $\lambda$ fiyatını artık karşılamadığı noktada durdurur.

## Yuvarın köşeleri

Ridge regresyonunda olduğu gibi, cezanın yerine bir yuvar konabilir. $t = \lVert \hat\beta_\lambda \rVert_1$ olsun. O zaman $\hat\beta_\lambda$, @prop:rgl-ridge-prior önermesinin 1. maddesindeki akıl yürütme gereğince $\lVert b \rVert_1 \le t$ yuvarı üzerinde $\lVert y - Xb \rVert^2$ ifadesini minimize eder. 1-normun yuvarının eksenler üzerinde köşeleri vardır ve @fig:rgl-balls içindeki resim bunun ne sağladığını gösterir.

::: figure fig:rgl-balls {fig=c5-rgl-balls width=0.9}
İki değişkenli bir $\lVert y - Xb \rVert^2$ kuadratik fonksiyonunun düzey kümeleri, yani $(1.6, 0.4)$ en küçük kareler noktasının çevresindeki elipsler ve bunların yarıçapı 1 olan bir yuvara değen en küçüğü. Solda: 2-normun yuvarı; değme noktası yaklaşık $(0.92, 0.39)$'dur. Sağda: 1-normun yuvarı; değme noktası $(1, 0)$ köşesidir.
:::

Elipsler, en küçük kareler noktasından başlayarak yuvara değene kadar büyür. Yuvarlak bir yuvara, genel olarak hiçbir koordinatı 0 olmayan bir noktada değerler. 1-normun yuvarına ise elipslerin konumlarının bütün bir aralığı için bir köşede değerler ve köşede bir koordinat 0'dır. $p$ boyutta 1-normun yuvarının, üzerinde birçok koordinatın sıfır olduğu köşeleri, ayrıtları ve yüzleri vardır; bu yüzden lassonun birçok katsayısı 0'dır.

## Ortonormal sütunlar

Sütunlar ortogonal olduğunda üç kestiriciyi karşılaştırmak kolaydır. O zaman her katsayı, bir en küçük kareler katsayısının fonksiyonudur.

::: theorem thm:rgl-orthonormal (Ortonormal sütunlar)
$X^{\mathsf T} X = n I$ olsun ve $z = X^{\mathsf T} y / n$ en küçük kareler katsayıları olsun. Her $j$ için:

1. @eq:rgl-lasso lassosunun tek çözümü $\hat\beta_{\lambda, j} = S_\lambda(z_j)$'dir, yani $\lambda$ eşiğinde yumuşak eşiklemedir (@def:prox-soft-thresholding);
2. $\lambda$ ağırlıklı @eq:rgl-ridge ridge regresyonu $n z_j / (n + \lambda)$ verir;
3. $\frac{1}{2n} \lVert y - Xb \rVert^2$ ile $b$'nin sıfırdan farklı elemanlarının sayısının $\frac{\lambda^2}{2}$ katının toplamını minimize eden noktanın elemanı, $\lvert z_j \rvert > \lambda$ ise $z_j$, $\lvert z_j \rvert < \lambda$ ise 0'dır; bu, sert eşiklemedir.
:::

::: proof
$X^{\mathsf T} X = n I$ ve $X^{\mathsf T} y = n z$ ile kareyi açın:
$$ \frac{1}{2n} \lVert y - Xb \rVert^2 = \frac{1}{2n} \lVert y \rVert^2 - z^{\mathsf T} b + \frac12 \lVert b \rVert^2 = \frac12 \lVert b - z \rVert^2 + \frac{1}{2n} \lVert y \rVert^2 - \frac12 \lVert z \rVert^2 . $$ {#eq:rgl-orthonormal}
Son iki terim $b$'ye bağlı değildir. Dolayısıyla üç problemin her biri, tek değişkenli problemlerin toplamıdır.

1. Lasso, her $j$ için $\frac12 (b_j - z_j)^2 + \lambda \lvert b_j \rvert$ ifadesini minimize eder. Bunun tek minimum noktası, @prop:prox-soft-thresholding gereğince $\operatorname{prox}_{\lambda \lvert \cdot \rvert}(z_j) = S_\lambda(z_j)$'dir.
2. @eq:rgl-orthonormal eşitliğini $2n$ ile çarpın: ridge regresyonu her $j$ için $n (b_j - z_j)^2 + \lambda b_j^2$ ifadesini minimize eder. $2n(b_j - z_j) + 2\lambda b_j$ türevi $b_j = n z_j / (n + \lambda)$ noktasında sıfırdır.
3. Her $j$ için $b_j \ne 0$ seçiminin maliyeti en az $\frac{\lambda^2}{2}$'dir ve en küçük maliyet $b_j = z_j$ noktasındadır. $b_j = 0$ seçiminin maliyeti $\frac12 z_j^2$'dir. Birincisi ancak ve ancak $\lvert z_j \rvert > \lambda$ ise daha küçüktür.
:::

::: lean thm:rgl-orthonormal
:::

@fig:rgl-soft içindeki resim üç dönüşümü, lasso ve sert eşikleme için $\lambda = 1$, ridge regresyonu için $\lambda = n$ ile çizer. Yumuşak eşikleme süreklidir, ama her büyük katsayıyı 0'a doğru $\lambda$ kadar kaydırır; bu, kaybolmayan bir yanlılıktır. Sert eşikleme büyük katsayıları olduğu gibi bırakır, ama $\pm\lambda$'da sıçrar; bu yüzden verideki küçük bir değişiklik bir değişkeni ekleyebilir ya da çıkarabilir. Ridge regresyonu hiçbir zaman 0 vermez. 3. maddedeki ceza değişkenleri sayar ve genel bir $X$ için bu problemin minimum noktası, büyüklüğünü ağırlığın seçtiği en iyi alt kümedir; bu, $2^p$ alt küme üzerinde bir aramadır. Lasso onun dışbükey akrabasıdır.

::: figure fig:rgl-soft {fig=c5-rgl-soft width=0.6}
Ortonormal sütunlar için üç kestiricinin katsayısı, $z$ en küçük kareler katsayısına karşı: lassonun $S_1(z)$ yumuşak eşiklemesi (sürekli çizgi), 1 eşiğinde sert eşikleme (kesikli çizgi) ve $\lambda = n$ ile $z/2$ ridge regresyonu (noktalı çizgi). Açık renkli çizgi $z$'nin kendisidir.
:::

::: check chk:rgl-lasso
1. $(3, -0.5, 1)$ en küçük kareler katsayılarına 1 eşiğinde yumuşak eşikleme uygulayın.
2. $\lambda = 0.1$ ağırlıklı lassonun bir çözümünde bir sütun için $x_j^{\mathsf T} r / n = 0.07$'dir. Sütunun katsayısı nedir?
3. Farklı satır sayılarına sahip uyumları aynı $\lambda$ için karşılaştırdığımızda, $1/n$ çarpanı olmayan @eq:rgl-lasso neden sorun çıkarır?
:::
