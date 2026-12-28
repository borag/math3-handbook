---
title: Çember ve elips
source: content/A1-linear-algebra/13-svd/01-circle-to-ellipse.md
source_hash: "b20ce0d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ matrisini $\mathbf{x} = (\cos t, \sin t)$ birim vektörlerine uygulayın. $\lVert A\mathbf{x} \rVert$ uzunluğu $t$ ile değişir ve @fig:circle-ellipse içindeki (c) resmi bunu çizer. Uzunluk $t = \pi/4$ için en büyük, $t = 3\pi/4$ için en küçüktür ve bu iki yön dik açı yapar. En büyük uzunluk $3\sqrt5 \approx 6.71$, en küçük uzunluk $\sqrt5 \approx 2.24$'tür.

::: figure fig:circle-ellipse {fig=a1-circle-ellipse width=0.98}
(a) $\mathbf{v}_1 = (1, 1)/\sqrt2$ ve $\mathbf{v}_2 = (-1, 1)/\sqrt2$ ile birim çember. (b) Çemberin $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ altındaki görüntüsü: yarı eksenleri $A\mathbf{v}_1 = \sigma_1\mathbf{u}_1$ ve $A\mathbf{v}_2 = \sigma_2\mathbf{u}_2$ olan bir elips; gri çember, (b) ölçeğindeki birim çemberdir. (c) Çember boyunca $\lVert A\mathbf{x} \rVert$ uzunluğu: maksimumu $\sigma_1 = 3\sqrt5$ değerine $\mathbf{v}_1$'de, minimumu $\sigma_2 = \sqrt5$ değerine $\mathbf{v}_2$'de ulaşır.
:::

Bu yönleri resim olmadan bulmak için uzunluğun karesini alın. @eq:transpose-dot ile verilen $(A\mathbf{x}) \cdot \mathbf{y} = \mathbf{x} \cdot (A^{\mathsf T}\mathbf{y})$ kuralına göre
$$ \lVert A\mathbf{x} \rVert^2 = (A\mathbf{x}) \cdot (A\mathbf{x}) = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} . $$ {#eq:svd-length-squared}
Uzunluğun karesi, $A^{\mathsf T}A$ matrisinin kuadratik formudur. Bu matris simetriktir, çünkü $(A^{\mathsf T}A)^{\mathsf T} = A^{\mathsf T}A$. Ayrıca pozitif yarı tanımlıdır, çünkü kuadratik formu bir uzunluğun karesidir. Bu yüzden Bölüm 12 geçerlidir. Birim vektörlerde kuadratik form Rayleigh bölümüdür ve @thm:rayleigh gereğince en büyük değeri $A^{\mathsf T}A$ matrisinin en büyük özdeğeridir; bu değere bir özvektörde ulaşılır.

Bizim matrisimiz için
$$ A^{\mathsf T}A = \begin{bmatrix} 3 & 4 \\ 0 & 5 \end{bmatrix}\begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix} = \begin{bmatrix} 25 & 20 \\ 20 & 25 \end{bmatrix} , $$
özdeğerler $45$ ve $5$, birim özvektörler $\mathbf{v}_1 = (1, 1)/\sqrt2$ ve $\mathbf{v}_2 = (-1, 1)/\sqrt2$'dir. $A\mathbf{x}$ vektörünün en büyük uzunluğu $\mathbf{v}_1$'de $\sqrt{45} = 3\sqrt5$, en küçük uzunluğu $\mathbf{v}_2$'de $\sqrt5$'tir. $A^{\mathsf T}A$ matrisinin özdeğerlerinin karekökleri bir ad alır.

::: definition def:singular-value (Tekil değerler)
$A$ gerçek bir $m \times n$ matris olsun, $p = \min(m, n)$ olsun ve $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_n \ge 0$, $A^{\mathsf T}A$ matrisinin özdeğerleri olsun. $A$ matrisinin **tekil değer**leri (singular values) şu $p$ sayıdır:
$$ \sigma_i = \sqrt{\lambda_i} , \qquad i = 1, \dots, p , $$
Bunlar $\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_p \ge 0$ sırasıyla dizilir.
:::

::: lean def:singular-value
:::

Özdeğerler spektral teorem ve @exr:sym-ata gereğince gerçek ve en az 0'dır, bu yüzden karekökler vardır. $n > m$ ise $n$ mertebeli $A^{\mathsf T}A$ matrisinin rankı en çok $m$'dir, dolayısıyla son $n - m$ özdeğeri 0'dır ve tanım bunları dışarıda bırakır. @exr:svd-transpose alıştırması, $A$ ile $A^{\mathsf T}$ matrislerinin tekil değerlerinin aynı olduğunu gösterir.

::: example ex:svd-first-values
Köşegen bir matrisin tekil değerleri, köşegen elemanlarının büyüklükleridir. $D = \begin{bmatrix} 2 & 0 \\ 0 & -3 \end{bmatrix}$ ise $D^{\mathsf T}D = \operatorname{diag}(4, 9)$ olur, dolayısıyla $\sigma_1 = 3$ ve $\sigma_2 = 2$'dir. $-3$'ün işareti karede kaybolur ve sıralama 3'ü öne alır.

$3 \times 1$ matris olarak görülen $\mathbf{a} = (1, 2, 2)$ sütunu için $\mathbf{a}^{\mathsf T}\mathbf{a} = 9$, $1 \times 1$ bir matristir. Tek bir tekil değer vardır: $\sigma_1 = 3 = \lVert \mathbf{a} \rVert$.
:::

## Çemberin görüntüsü

Örnekte $A\mathbf{v}_1 = (3, 9)/\sqrt2$ ve $A\mathbf{v}_2 = (-3, 1)/\sqrt2$ görüntüleri diktir, çünkü $-9 + 9 = 0$. Bu bir rastlantı değildir. @eq:transpose-dot gereğince, $A^{\mathsf T}A$ matrisinin herhangi iki özvektörü $\mathbf{v}_i$, $\mathbf{v}_j$ için
$$ (A\mathbf{v}_i) \cdot (A\mathbf{v}_j) = \mathbf{v}_i^{\mathsf T}A^{\mathsf T}A\mathbf{v}_j = \lambda_j\,\mathbf{v}_i \cdot \mathbf{v}_j . $$ {#eq:svd-images-orthogonal}
Ortonormal özvektörlerde sağ taraf $i \neq j$ iken $0$, $i = j$ iken $\lambda_i = \sigma_i^2$'dir. Demek ki $A\mathbf{v}_i$ görüntüleri birbirine diktir ve uzunlukları $\sigma_i$'dir. $\sigma_i > 0$ iken bir $\mathbf{u}_i$ birim vektörüyle $A\mathbf{v}_i = \sigma_i\mathbf{u}_i$ yazarız. Örnekte $\mathbf{u}_1 = (1, 3)/\sqrt{10}$ ve $\mathbf{u}_2 = (-3, 1)/\sqrt{10}$'dur.

::: proposition prop:ellipse (Birim kürenin görüntüsü)
$A$, tekil değerleri $\sigma_1 \ge \dots \ge \sigma_n$ olan tersinir bir $n \times n$ matris olsun. $\mathbb{R}^n$ uzayının, $A\mathbf{v}_i = \sigma_i\mathbf{u}_i$ koşulunu sağlayan $\mathbf{v}_1, \dots, \mathbf{v}_n$ ve $\mathbf{u}_1, \dots, \mathbf{u}_n$ ortonormal tabanları vardır. Birim kürenin $A$ altındaki görüntüsü
$$ \frac{z_1^2}{\sigma_1^2} + \frac{z_2^2}{\sigma_2^2} + \dots + \frac{z_n^2}{\sigma_n^2} = 1 , $$
elipsoididir; burada $z_1, \dots, z_n$, $\mathbf{u}_1, \dots, \mathbf{u}_n$ tabanındaki koordinatlardır. Yarı eksenleri $\sigma_1\mathbf{u}_1, \dots, \sigma_n\mathbf{u}_n$'dir.
:::

::: proof
@thm:spectral-real (spektral teorem) gereğince simetrik $A^{\mathsf T}A$ matrisinin, özdeğerleri $\sigma_1^2 \ge \dots \ge \sigma_n^2$ olan $\mathbf{v}_1, \dots, \mathbf{v}_n$ ortonormal özvektör tabanı vardır. Bir $\sigma_i$ sıfır olsaydı @eq:svd-images-orthogonal gereğince $\lVert A\mathbf{v}_i \rVert = 0$ olurdu ve $A$ tersinir olmazdı. Demek ki her $\sigma_i > 0$'dır ve $\mathbf{u}_i = A\mathbf{v}_i/\sigma_i$, @eq:svd-images-orthogonal gereğince $n$ tane ortonormal vektördür, yani $\mathbb{R}^n$ için bir tabandır.

@prop:orth-parseval gereğince bir birim vektör, $y_1^2 + \dots + y_n^2 = 1$ olmak üzere $\mathbf{x} = y_1\mathbf{v}_1 + \dots + y_n\mathbf{v}_n$ biçimindedir. Görüntüsü
$$ A\mathbf{x} = y_1\sigma_1\mathbf{u}_1 + \dots + y_n\sigma_n\mathbf{u}_n , $$
olur ve $\mathbf{u}_i$ tabanındaki koordinatları $z_i = \sigma_iy_i$'dir. O zaman $\sum z_i^2/\sigma_i^2 = \sum y_i^2 = 1$ olur. Tersine, elipsoit üzerinde koordinatları $z_i$ olan bir nokta, $y_i = z_i/\sigma_i$ olan birim vektörün görüntüsüdür.
:::

::: lean prop:ellipse
:::

Önerme her boyutta geçerlidir. @fig:svd-sphere-3d içindeki resim bunu $\mathbb{R}^3$ içinde gösterir: küre üzerindeki üç dik birim vektör, bir elipsoidin üç eksenine gider. Tersinir olmayan bir matris için bazı $\sigma_i$ değerleri 0'dır ve elipsoit bu yönlerde basıktır: küre, dolu bir elipse, bir doğru parçasına ya da bir noktaya gider.

::: figure fig:svd-sphere-3d {fig=a1-svd-sphere-3d width=0.95}
Tekil değerleri $2.2$, $1.3$ ve $0.5$ olan $3 \times 3$ bir $A$ matrisi. (a) $\mathbf{v}_1, \mathbf{v}_2, \mathbf{v}_3$ sağ tekil vektörleriyle birim küre. (b) Görüntüsü: yarı eksenleri $\sigma_1\mathbf{u}_1, \sigma_2\mathbf{u}_2, \sigma_3\mathbf{u}_3$ olan bir elipsoit. Arkadaki çizgiler daha açıktır.
:::

::: pitfall pit:svd-not-eigenvalues
Tekil değerler, özdeğerlerin büyüklükleri değildir. $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ matrisinin özdeğerleri 3 ve 5'tir, ama tekil değerleri $3\sqrt5 \approx 6.71$ ve $\sqrt5 \approx 2.24$'tür. Özdeğerler, bir kare matrisin koruduğu yönleri anlatır; tekil değerler ise matrisin en çok ve en az uzattığı yönleri anlatır. Simetrik bir matriste tekil değerler, @exr:svd-symmetric ile gösterildiği gibi, özdeğerlerin büyüklükleri $\lvert \lambda_i \rvert$'dir.
:::

::: check chk:svd-circle
1. $\begin{bmatrix} 0 & 2 \\ 3 & 0 \end{bmatrix}$ matrisinin tekil değerlerini ve $\lVert A\mathbf{x} \rVert$ uzunluğunun en büyük olduğu $\mathbf{x}$ birim vektörlerini bulun.
2. $\begin{bmatrix} 3 & 4 \end{bmatrix}$ satırının tekil değerlerini bulun.
3. Tersinir bir $2 \times 2$ matrisin tekil değerleri 4 ve 1'dir. Birim diskin görüntüsünün alanı kaçtır?
:::
