---
title: Bilgisayarla projektif düzlemler
source: content/G2-classical-geometry/08-projective-plane/07-rpp-compute.md
source_hash: "1e104f19"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Vektörel çarpım, projektif düzlemi programlamayı kolaylaştırır. Bir nokta da bir doğru da üç sayıdan oluşan bir vektördür ve tek bir fonksiyon hem iki noktanın birleştirdiği doğruyu hem de iki doğrunun kesiştiği noktayı hesaplar. examples/G2/projective paketi bunu bir $p$ asal sayısı için $\mathbb{F}_p$ üzerinde yapar ve her hesap kesindir. $\mathbb{Q}$ üzerinde de aynı fonksiyonlar tam sayı vektörleriyle çalışır, çünkü iki tam sayı vektörünün vektörel çarpımı da bir tam sayı vektörüdür.

## Birleştirme ve kesişme

$[x : y : z]$ noktasının $\mathbb{F}_p$ üzerinde $p - 1$ vektörü vardır. Program iki noktayı karşılaştırmak için her vektörü, sıfırdan farklı son koordinatı $1$ olacak biçimde ölçekler. İki vektör, ancak ve ancak aynı vektöre ölçeklenirlerse aynı noktayı verir.

::: algorithm alg:rpp-join-meet (Birleştirme ve kesişme)
1. girdi: $u$ ve $v$ vektörleri; $w = u \times v$ vektörünü her koordinatı $p$ modülünde alarak hesaplayın
2. $w = 0$ ise $u$ ve $v$'nin aynı nokta ya da aynı doğru olduğunu bildirin
3. değilse $w$'yi sıfırdan farklı son koordinatı $1$ olacak biçimde ölçekleyin ve sonucu döndürün
:::

@thm:rpp-join-meet gereğince sonuç, iki noktadan geçen doğru ya da iki doğrunun ortak noktasıdır. Ölçekleme, $p$ modülündeki tersi kullanır. Program bu tersi Fermat'nın küçük teoremiyle $a^{p-2}$ olarak hesaplar.

```go file=examples/G2/projective/projective.go region=join-meet
// Cross returns the cross product of u and v modulo P. For two distinct points
// it is the line through them; for two distinct lines it is their common
// point. It is the zero vector exactly when u and v are the same point.
func (pl Plane) Cross(u, v Vec) Vec {
    return Vec{
        pl.mod(u[1]*v[2] - u[2]*v[1]),
        pl.mod(u[2]*v[0] - u[0]*v[2]),
        pl.mod(u[0]*v[1] - u[1]*v[0]),
    }
}

// Dot returns u . v modulo P. A point x lies on a line l when Dot(l, x) = 0.
func (pl Plane) Dot(u, v Vec) int {
    return pl.mod(u[0]*v[0] + u[1]*v[1] + u[2]*v[2])
}

// Normalize scales v so that its last nonzero coordinate is 1. Two vectors
// give the same point exactly when they normalize to the same vector.
func (pl Plane) Normalize(v Vec) Vec {
    for i := 2; i >= 0; i-- {
        if pl.mod(v[i]) != 0 {
            s := pl.inv(v[i])
            return Vec{pl.mod(v[0] * s), pl.mod(v[1] * s), pl.mod(v[2] * s)}
        }
    }
    return Vec{}
}
```

Üç nokta, bunlardan ikisini birleştiren doğrunun üçüncü noktayla standart iç çarpımı $0$ ise doğrusaldır. Bu, @thm:rpp-collinear-det teoremindeki determinant testidir.

## $\mathbf{P}^2(\mathbb{F}_p)$ düzleminin noktaları

Her noktanın ölçeklenmiş tek bir vektörü vardır. $z \ne 0$ ise bu vektör $(x, y, 1)$'dir. $z = 0$ ve $y \ne 0$ ise $(x, 1, 0)$'dır. Başka durumda $(1, 0, 0)$'dır.

::: algorithm alg:rpp-enumerate (Asal cisim üzerindeki düzlemin noktaları ve doğruları)
1. $\mathbb{F}_p$ içindeki bütün $x, y$ için $(x, y, 1)$ vektörlerini listeleyin: bunlar $z \ne 0$ haritasının $p^2$ noktasıdır
2. bütün $x$ için $(x, 1, 0)$ vektörlerini listeleyin: bunlar sonsuzdaki noktalardan $[1 : 0 : 0]$ dışındaki $p$ tanesidir
3. $(1, 0, 0)$ vektörünü listeleyin
4. doğrular için aynı listeyi kullanın ve bir $l$ doğrusunun üzerindeki noktaları $l \cdot x = 0$ olan $x$ noktaları olarak bulun
:::

@thm:rpp-counts teoreminin gerektirdiği gibi listenin $p^2 + p + 1$ elemanı vardır. Paketin Points, Lines ve LineOf fonksiyonları bu adımları izler. Doğrular için ayrı bir listeye gerek yoktur, çünkü @sec:rpp-duality kısmında görüldüğü gibi bir doğrunun koordinatları bir noktanın koordinatlarıyla aynı türdendir.

Testler $p = 2$, $3$, $5$ ve $7$ için $p^2 + p + 1$ nokta olduğunu, her doğrunun $p + 1$ noktası olduğunu ve birbirinden farklı herhangi iki noktanın vektörel çarpımının ikisinden de geçen bir doğru olduğunu kontrol eder. $p = 2$ için, Fano düzlemindeki gibi her noktanın üç doğru üzerinde olduğunu kontrol ederler.

## Teoremleri kontrol etmek

Bir Pappus konfigürasyonu, $\ell$ ve $m$ adlı iki doğrudan, $\ell$ üzerindeki üç noktadan ve $m$ üzerindeki üç noktadan oluşur. Bu noktaların hiçbiri ortak nokta değildir. Program üç $C_{ij}$ noktasını her biri için dört vektörel çarpımla hesaplar ve determinantla test eder.

```go file=examples/G2/projective/projective.go region=pappus
// Pappus checks Pappus's theorem for the points a1, a2, a3 on one line and
// b1, b2, b3 on another, all six different from the common point. It
// returns true when the three cross points ai bj . aj bi are collinear.
func (pl Plane) Pappus(a, b [3]Vec) bool {
    x := func(i, j int) Vec {
        return pl.Cross(pl.Cross(a[i], b[j]), pl.Cross(a[j], b[i]))
    }
    return pl.Collinear(x(0, 1), x(0, 2), x(1, 2))
}
```

Test, $\mathbf{P}^2(\mathbb{F}_3)$ ve $\mathbf{P}^2(\mathbb{F}_5)$ düzlemlerinin bütün doğru çiftlerini, her doğru üzerindeki noktaların bütün sıralı üçlüleriyle birlikte tarar. Bu, $\mathbb{F}_3$ üzerinde $2808$, $\mathbb{F}_5$ üzerinde $1\,674\,000$ konfigürasyon eder. $\mathbb{F}_7$ üzerinde test $z = 0$ ve $y = 0$ doğrularını alır; bu $44\,100$ konfigürasyon eder. Pappus teoremi hepsinde geçerlidir. İkinci bir test, $[0 : 0 : 1]$ noktasından perspektif olan bütün üçgen çiftleri için Desargues teoremini kontrol eder: $\mathbb{F}_3$ üzerinde $2160$, $\mathbb{F}_5$ üzerinde $612\,000$ çift.

Bu kontroller yeni bir şey ispatlamaz, çünkü @thm:rpp-desargues ve @thm:rpp-pappus bütün cisimleri kapsar. Programı test ederler. Aynı türden, ama çok daha ustaca kurulmuş bir arama, mertebesi $10$ olan bir düzlemin olmadığını gösterdi [@lam1991].

::: check chk:rpp-compute
1. $\mathbb{F}_5^3$ içindeki $(2, 4, 3)$ vektörünü, sıfırdan farklı son koordinatı $1$ olacak biçimde ölçekleyin.
2. $\mathbb{F}_5$ üzerinde $(1, 2, 1)$ ve $(3, 0, 1)$ noktalarından geçen doğruyu @alg:rpp-join-meet ile bulun.
3. $\mathbf{P}^2(\mathbb{F}_5)$ düzleminin bir doğru çifti kaç Pappus konfigürasyonu verir?
:::
