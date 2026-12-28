---
title: Bilgisayar grafiğinde doğrusal dönüşümler
source: content/A1-linear-algebra/06-linear-maps/07-graphics.md
source_hash: "1b299057"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üç boyutlu bir sahneyi çizen bir program her nesneyi yerine taşır, sahneyi kameraya bakacak şekilde döndürür ve ekrana izdüşürür. Dönmeler ve boyut değişiklikleri doğrusal dönüşümlerdir. Taşımalar ötelemelerdir ve doğrusal değildir. İzdüşüm de derinliğe böler ve o da doğrusal değildir. Yine de her ekran kartı bu adımların hepsini $4 \times 4$ matrislerin çarpımları olarak yapar. Bu kısım, bunu mümkün kılan fikri gösterir: bir koordinat daha. Bölüm 3 bu fikirle @exr:translation-trick içinde tanıştı.

## Homojen koordinatlar

::: definition def:homogeneous-coordinates (Homojen koordinatlar)
$\mathbb{R}^n$ içindeki $\mathbf{x} = (x_1, \dots, x_n)$ noktasının **homojen koordinatlar**ı (homogeneous coordinates) $n + 1$ sayıdan oluşan $(x_1, \dots, x_n, 1)$ dizisidir. Daha genel olarak, $\mathbb{R}^{n+1}$ içindeki ve $w \neq 0$ olan her $(y_1, \dots, y_n, w)$ vektörü, $\mathbb{R}^n$ içindeki $(y_1/w, \dots, y_n/w)$ noktasını verir.
:::

::: lean def:homogeneous-coordinates
:::

Demek ki bir noktanın birçok homojen koordinatı vardır: $(1, 2, 1)$, $(2, 4, 2)$ ve $(-3, -6, -3)$'ün üçü de düzlemdeki $(1, 2)$ noktasını verir. Noktayı bulmak için son elemana böleriz. Aşağıdaki perspektif izdüşümü bu serbestliği kullanır. Düzlemde fazladan elemanı üçüncü koordinat olarak, uzayda dördüncü koordinat $w$ olarak yazarız.

Düzlemin $(a, b)$ kadar ötelenmesi artık bir matris çarpımı olur:
$$ \begin{bmatrix} 1 & 0 & a \\ 0 & 1 & b \\ 0 & 0 & 1 \end{bmatrix}\begin{bmatrix} x \\ y \\ 1 \end{bmatrix} = \begin{bmatrix} x + a \\ y + b \\ 1 \end{bmatrix} . $$
Bu matris $\mathbb{R}^3$ üzerinde bir doğrusal dönüşümdür. Her $z = c$ yatay düzlemini koruyan ve onu $c(a, b)$ kadar kaydıran bir kaymadır. Düzlemin noktalarının bulunduğu $z = 1$ düzleminde $(a, b)$ kadar kaydırır. Bunu @fig:homogeneous-translation gösteriyor. $\mathbb{R}^2$ içinde doğrusal olmayan bir dönüşüm, $\mathbb{R}^3$ içindeki bir doğrusal dönüşümün izi olur.

::: figure fig:homogeneous-translation {fig=a1-homogeneous-translation width=0.7}
Doğrusal bir dönüşüm olarak öteleme. $z = 1$ düzlemi $\mathbb{R}^2$'nin bir kopyasını taşır ve $(x, y)$ noktası $(x, y, 1)$ konumundadır. Yukarıdaki matrisle verilen $\mathbb{R}^3$ kayması orijini ve $z = 0$ düzlemini sabit tutar, $z = 1$ düzlemini $(a, b)$ kadar kaydırır. $z = 1$ düzlemindeki kare, ötelenmiş kareye gider.
:::

$w = 0$ olan vektörlerin de bir anlamı vardır. Öteleme matrisi $(x, y, 0)$'ı $(x, y, 0)$'a gönderir: öteleme noktaları taşır ama yönleri değiştirmez. Bu yüzden grafik programları noktalar için $w = 1$, ışığın yönü ya da bir yüzeyin normali gibi yönler için $w = 0$ kullanır.

## Afin dönüşümler

Bir doğrusal dönüşümü bir öteleme izlerse, $\mathbf{v} \mapsto A\mathbf{v} + \mathbf{t}$ biçiminde bir afin dönüşüm elde ederiz. Orijinden başka bir nokta etrafında dönmeler, orijinden geçmeyen doğrulara göre yansımalar ve katı cisimlerin bütün hareketleri afin dönüşümlerdir. Homojen koordinatlarda hepsi birer matristir.

::: proposition prop:affine-matrix (Matris olarak afin dönüşümler)
$A$ bir $n \times n$ matris, $\mathbf{t}$ de $\mathbb{R}^n$ içinde bir vektör olsun ve $M$ şu $(n + 1) \times (n + 1)$ matris olsun:
$$ M = \begin{bmatrix} A & \mathbf{t} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix} . $$
O zaman $M$, $\mathbf{v}$'nin homojen koordinatlarını $A\mathbf{v} + \mathbf{t}$'nin homojen koordinatlarına gönderir. $N$ matrisli ikinci bir afin dönüşüm $\mathbf{v} \mapsto B\mathbf{v} + \mathbf{s}$ için $MN$ çarpımı, bileşkenin matrisidir: $\mathbf{v} \mapsto A(B\mathbf{v} + \mathbf{s}) + \mathbf{t}$.
:::

::: proof
@sec:blocks kısmındaki gibi bloklarla çarparız. Birincisi,
$$ \begin{bmatrix} A & \mathbf{t} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix}\begin{bmatrix} \mathbf{v} \\ 1 \end{bmatrix} = \begin{bmatrix} A\mathbf{v} + \mathbf{t} \\ 1 \end{bmatrix} . $$
İkincisi,
$$ \begin{bmatrix} A & \mathbf{t} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix}\begin{bmatrix} B & \mathbf{s} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix} = \begin{bmatrix} AB & A\mathbf{s} + \mathbf{t} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix} , $$
bu da $\mathbf{v} \mapsto AB\mathbf{v} + (A\mathbf{s} + \mathbf{t}) = A(B\mathbf{v} + \mathbf{s}) + \mathbf{t}$ dönüşümünün matrisidir.
:::

::: example ex:rotation-about-point (Bir nokta etrafında dönme)
Düzlemin $\mathbf{c} = (2, 1)$ noktası etrafında saat yönünün tersine $90^\circ$ dönmesinin matrisini bulun. $\mathbf{c}$'yi orijine taşırız, döndürürüz ve geri taşırız. $R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ ile dönüşüm $\mathbf{v} \mapsto R(\mathbf{v} - \mathbf{c}) + \mathbf{c} = R\mathbf{v} + (\mathbf{c} - R\mathbf{c})$ olur. $R\mathbf{c} = (-1, 2)$ olduğundan öteleme kısmı $(3, -1)$'dir ve
$$ M = \begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix}\begin{bmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}\begin{bmatrix} 1 & 0 & -2 \\ 0 & 1 & -1 \\ 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} 0 & -1 & 3 \\ 1 & 0 & -1 \\ 0 & 0 & 1 \end{bmatrix} . $$
Kontrol olarak $M(2, 1, 1) = (2, 1, 1)$: merkez yerinden oynamaz.
:::

Çarpım, her dönüşüm bileşkesinde olduğu gibi sağdan sola, adımların sırasının tersine yazılır. İlk adım sağda durur.

## Bir görüntü işleyicinin hattı

Uzayda matrisler $4 \times 4$'tür. Bir sahneyi çizen programın parçası olan görüntü işleyici, @fig:graphics-pipeline içinde gösterildiği gibi her nesneyi üç adımdan geçirir. [Model matrisi]{.idx} nesneyi bir ölçekleme, bir dönme ve bir öteleme ile dünyaya yerleştirir. [Görünüm matrisi]{.idx} dünyayı, kamera orijinde olacak ve negatif $z$ ekseni boyunca bakacak şekilde taşır. [İzdüşüm matrisi]{.idx} görünümü ekrana gönderir.

::: figure fig:graphics-pipeline {fig=a1-graphics-pipeline width=0.95}
Bir görüntü işleyicinin adımları. (a) Kendi model koordinatlarında bir küp, bir köşesi orijinde. (b) Model matrisi onu dünyaya yerleştirir ve görünüm koordinatlarının orijinde bir nokta olarak çizilen kamera ona bakar; köşelerden kameraya ışınlar gider. (c) İzdüşüm küpü ekrana çizer ve uzak yüz yakın yüzden küçük görünür.
:::

Bir sahnenin, köşe denen milyonlarca noktası olabilir. @prop:affine-matrix ve aşağıdaki perspektif kuralına göre her adım bir $4 \times 4$ matristir ve bütün zincir tek bir çarpımdır. Görüntü işleyici $M = P\,V\,M_{\text{model}}$ matrisini nesne başına bir kez oluşturur, sonra her köşe için bir matris-vektör çarpımı yapar.

## Perspektif

Gözü orijine koyun, negatif $z$ ekseni boyunca baksın ve ekranı gözün $d$ kadar önünde, $z = -d$ düzlemine koyun. Gözden $z < 0$ olan bir $(x, y, z)$ noktasına giden ışın ekranı şu noktada keser:
$$ \left( \frac{d\,x}{-z},\ \frac{d\,y}{-z} \right) , $$ {#eq:perspective}
Bu, benzer üçgenlerden çıkar: nokta $-z$ derinliğinde, ekran $d$ derinliğinde olduğundan bütün uzaklıklar $d/(-z)$ katına iner. @fig:perspective bunu yandan gösteriyor. Dönüşüm $z$'ye böler, bu yüzden doğrusal da değildir, afin de değildir: uzak bir nesne küçük görünür. Ama homojen koordinatlarda bölme bedavadır. Şu matris
$$ P = \begin{bmatrix} d & 0 & 0 & 0 \\ 0 & d & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & -1 & 0 \end{bmatrix} $$
$(x, y, z, 1)$'i $(d\,x,\ d\,y,\ 1,\ -z)$'ye gönderir. Bu vektörde $w = -z$'dir ve $w$'ye bölmek $\bigl(d\,x/(-z),\ d\,y/(-z),\ 1/(-z)\bigr)$ noktasını verir. İlk iki elemanı @eq:perspective ifadesidir. Üçüncü eleman $1/(-z)$ göze yakın noktalar için daha büyüktür, bu yüzden görüntü işleyici hangi yüzeyin hangisini gizlediğine karar vermek için onu kullanabilir.

::: figure fig:perspective {fig=a1-perspective width=0.95}
Perspektif izdüşümü. (a) Yandan görünüş: göz orijinde, ekran $d$ derinliğinde. Aynı yükseklikte olan ve 2 ile 4 derinliğindeki noktalar $2 : 1$ oranındaki yüksekliklere izdüşer. (b) Gözün altındaki bir zeminin ızgarası. Gözden uzaklaşan doğrular uzayda paraleldir ama görüntüleri ekranın tek bir noktasında, kaçış noktasında buluşur.
:::

Örneğin $d = 2$ ile $(1, 2, -4)$ noktası $(2, 4, 1, 4)$'e ve ekranın $(0.5, 1)$ noktasına gider. Daha uzaktaki $(1, 2, -4 - t)$ noktaları $\bigl(2/(4 + t),\ 4/(4 + t)\bigr)$ noktasına gider ve bu nokta $t$ büyüdükçe $(0, 0)$'a yaklaşır.

Bu, bir çizimdeki kaçış noktalarını açıklar. Uzaydaki bir $\mathbf{p} + t\mathbf{u}$ doğrusunun homojen koordinatları $(\mathbf{p} + t\mathbf{u}, 1)$'dir ve aynı noktayı $(\mathbf{p}/t + \mathbf{u},\ 1/t)$ de verir. $t$ büyüdükçe bu, doğrunun yönü olan $(\mathbf{u}, 0)$'a yaklaşır. Yani yönü $\mathbf{u}$ olan bütün doğruların görüntüleri tek bir noktaya, $(\mathbf{u}, 0)$'ın izdüşümüne yaklaşır. $\mathbf{u} = (0, 0, -1)$ için bu nokta, @fig:perspective içinde olduğu gibi ekranın merkezidir.

## Algoritma

::: algorithm alg:graphics-pipeline (Bir sahneyi izdüşürmek)
1. her nesne için $M_{\text{model}}$ model matrisini ölçeklemelerin, dönmelerin ve ötelemelerin çarpımı olarak kurun
2. kameranın $V$ görünüm matrisini ve $P$ izdüşüm matrisini kurun
3. $M = P\,V\,M_{\text{model}}$ çarpımını kurun
4. nesnenin her $\mathbf{p}$ köşesi için $\mathbf{q} = M(\mathbf{p}, 1)$ olsun
5. | $q_w \le 0$ ise $\mathbf{p}$'yi atlayın: gözün arkasındadır
6. | ekranın $(q_x/q_w,\ q_y/q_w)$ noktasını çizin
:::

Go dilinde bir noktaya son koordinat olarak 1 verilir ve öteleme ile doğrusal dönüşümler $4 \times 4$ matrisler olur:

```go file=examples/A1/graphics/transform.go region=homogeneous
// Point returns the homogeneous coordinates (x, y, z, 1) of a point.
func Point(x, y, z float64) Vec4 { return Vec4{x, y, z, 1} }

// Translate returns the matrix of the translation by (a, b, c): the
// identity with the vector of the translation in its last column.
func Translate(a, b, c float64) Mat4 {
    m := Identity()
    m[0][3], m[1][3], m[2][3] = a, b, c
    return m
}

// Linear returns the matrix that applies the 3 by 3 matrix l to the
// first three coordinates and keeps w.
func Linear(l [3][3]float64) Mat4 {
    m := Identity()
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            m[i][j] = l[i][j]
        }
    }
    return m
}

// Apply returns the product m p.
func (m Mat4) Apply(p Vec4) Vec4 {
    var q Vec4
    for i := 0; i < 4; i++ {
        for j := 0; j < 4; j++ {
            q[i] += m[i][j] * p[j]
        }
    }
    return q
}

```

`Compose` fonksiyonu adımları etki ettikleri sırayla alır ve her yeni adımı soldan çarpar:

```go file=examples/A1/graphics/transform.go region=compose
// Mul returns the product ab, the matrix of the map "first b, then a".
func Mul(a, b Mat4) Mat4 {
    var c Mat4
    for i := 0; i < 4; i++ {
        for k := 0; k < 4; k++ {
            for j := 0; j < 4; j++ {
                c[i][j] += a[i][k] * b[k][j]
            }
        }
    }
    return c
}

// Compose returns one matrix for the steps in the order in which they
// act: Compose(model, view, proj) is the product proj view model.
func Compose(steps ...Mat4) Mat4 {
    c := Identity()
    for _, s := range steps {
        c = Mul(s, c) // the new step acts after the steps before it
    }
    return c
}

```

Kamera matrisi ve 5. ile 6. adımlardaki $w$'ye bölme:

```go file=examples/A1/graphics/transform.go region=project
// Perspective returns the matrix of a camera at the origin that looks
// along the negative z-axis at the screen z = -d. It sends (x, y, z, 1)
// to (d x, d y, 1, -z), so the division by w = -z gives the point
// (d x / (-z), d y / (-z)) of the screen, and 1/(-z) for the depth.
func Perspective(d float64) Mat4 {
    return Mat4{{d, 0, 0, 0}, {0, d, 0, 0}, {0, 0, 0, 1}, {0, 0, -1, 0}}
}

// Project divides by w and returns the point (x/w, y/w) of the screen.
// It returns false for w <= 0: such a point lies behind the camera, or it
// is a direction, which has no place on the screen.
func Project(p Vec4) (x, y float64, ok bool) {
    if p[3] <= 0 {
        return 0, 0, false
    }
    return p[0] / p[3], p[1] / p[3], true
}

```

Gerçek görüntü işleyiciler iki sayı daha içeren bir izdüşüm matrisi kullanır: çizdikleri en yakın ve en uzak derinlik. Derinliği sabit bir aralığa ölçeklerler. Biçimi buradaki $P$ ile aynıdır: son satır $-z$'yi $w$'ye kopyalar. Dosyanın testleri yukarıdaki örneği, kaçış noktasını ve adımların sırasını kontrol eder.

::: pitfall pit:transform-order
Çarpanların sırası önemlidir. Orijin etrafında döndürüp sonra ötelemek, önce öteleyip sonra döndürmekle aynı değildir: ikincisi nesneyi orijin çevresinde bir çember üzerinde dolaştırır. Çarpımı ilk adım sağda olacak şekilde yazın ya da adımları kendi sıralarında alan `Compose` gibi bir fonksiyon kullanın.
:::

::: pitfall pit:w-zero
$w$'ye bölme bir matris çarpımı değildir, bu yüzden bütün çarpımlardan sonra en sona gelir. $w = 0$ olan bir nokta bir yöndür ve ekranda yeri yoktur. İzdüşümden sonra $w < 0$ olan bir nokta gözün arkasında kalır. $w$'ye bölmek ekranda bir nokta verir ama yanlış bir nokta verir, bu yüzden görüntü işleyici onu önce ayıklamalıdır.
:::

Bu kitabın Lean kütüphanesi homojen koordinatları `Fin n ⊕ Unit` indeks tipiyle yazar, böylece fazladan koordinatın kendi indeksi olur ve @prop:affine-matrix içindeki matrisi Mathlib'in `Matrix.fromBlocks` fonksiyonuyla dört bloktan kurar. Önermenin iki ifadesi bunun ardından blok çarpımı kurallarından çıkar.

::: lean prop:affine-matrix
:::

::: check chk:graphics
1. Düzlemin $(-1, 3)$ kadar ötelenmesinin $3 \times 3$ matrisini yazın ve onu $(2, 2)$ noktasına uygulayın.
2. Düzlemin $(1, 1)$ noktası etrafında $180^\circ$ dönmesinin matrisini bulun.
3. $d = 1$ ile $(3, 0, -6)$ noktası ekranda nerede görünür? Peki $(3, 0, -12)$ noktası?
:::
