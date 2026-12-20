---
title: Bilgisayarla küresel üçgenler
source: content/G2-classical-geometry/07-spherical-geometry/07-sph-compute.md
source_hash: "2b5d5589"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

examples/G2/sphere paketi, bir üçgenin kenarlarını, açılarını ve alanını köşelerinden hesaplar; ayrıca stereografik izdüşümü hesaplar. Paketin testleri oktant üçgenini, @sec:sph-trigonometry kısmındaki teoremleri ve küçük üçgenleri kontrol eder.

## arccos kullanmadan uzaklıklar

$d(x, y) = \arccos \langle x, y \rangle$ formülü kesindir ama birbirine yakın noktalarda duyarlığını kaybeder. Küçük bir $d$ için iç çarpım $\cos d \approx 1 - d^2/2$ olur. $1$'in yakınında float64 türündeki sayıların aralığı yaklaşık $10^{-16}$'dır. Bu yüzden $d^2$'nin hatası yaklaşık $10^{-16}$, $d$'nin hatası yaklaşık $10^{-8}$ olur. Dünya üzerinde bu $6$ cm eder ve birbirinden $1$ mm uzaktaki iki noktanın uzaklığı $0$ çıkar.

Birim vektörler için $|x \times y| = \sin d$ ve $\langle x, y \rangle = \cos d$ olur. Bu yüzden $d$, düzlemdeki $(\langle x, y \rangle, |x \times y|)$ noktasının açısıdır. atan2 fonksiyonu bu açıyı $[0, \pi]$ aralığındaki her $d$ için tam duyarlıkla hesaplar. Bir köşedeki açı için aynı fonksiyon @sec:sph-trigonometry kısmındaki normallerle kullanılır.

::: algorithm alg:sph-solve (Bir üçgeni köşelerinden çözün)
1. her kenar için uzunluğunu, iki köşesinin vektörel çarpımının uzunluğu ile iç çarpımının atan2'si olarak hesaplayın
2. öbür köşeleri $A$ ve $B$ olan her $C$ köşesi için $C \times A$ ve $C \times B$ normallerini hesaplayın
3. $C$ köşesindeki açıyı, iki normalin vektörel çarpımının uzunluğu ile iç çarpımının atan2'si olarak hesaplayın
:::

```go file=examples/G2/sphere/sphere.go region=solve
// Dist returns the spherical distance arccos <x, y> of two points. It uses
// atan2, which keeps its precision for points that are close together.
func Dist(x, y Vec) float64 {
    return math.Atan2(Norm(Cross(x, y)), Dot(x, y))
}

// Angle returns the angle at the vertex c of the triangle abc: the angle
// between the planes through 0, c, a and through 0, c, b.
func Angle(a, b, c Vec) float64 {
    n1, n2 := Cross(c, a), Cross(c, b)
    return math.Atan2(Norm(Cross(n1, n2)), Dot(n1, n2))
}
```

Oktant üçgeni için paketin Solve fonksiyonu üç kenarı ve üç açıyı $10^{-12}$ duyarlıkla $\pi/2$ olarak verir. Simetrisi olmayan bir üçgen için test, @thm:sph-law-cosines, @thm:sph-dual-law-cosines ve @thm:sph-law-sines teoremlerini $10^{-12}$ duyarlıkla kontrol eder.

::: example ex:sph-london-tokyo (Londra'dan Tokyo'ya)
Londra'nın enlemi $51.5074^\circ$ K, boylamı $0.1278^\circ$ B'dir. Tokyo'nun enlemi $35.6762^\circ$ K, boylamı $139.6503^\circ$ D'dir. Enlemi $\varphi$ ve boylamı $\lambda$ olan nokta $(\cos \varphi \cos \lambda, \cos \varphi \sin \lambda, \sin \varphi)$ noktasıdır. Program iç çarpımı $0.0704$, uzaklığı $1.5003$ verir; bu da $85.96^\circ$ eder. Yarıçapı $6371$ km olan bir kürede bu $9559$ km'dir.

Büyük çember rotası Londra'dan $31.7^\circ$ yön açısıyla ayrılır ve $70.9^\circ$ K enlemine kadar çıkar. Pusula yönünü hiç değiştirmeyen bir gemi ise bunun yerine bir loksodrom izler. Londra'dan Tokyo'ya loksodromun uzunluğu $11\,294$ km'dir; bu, büyük çemberden $\%18$ daha uzundur. @fig:sph-navigation içindeki resim iki rotayı da gösterir.
:::

::: figure fig:sph-navigation {fig=g2-sph-navigation width=0.5}
Kuzey Asya'nın üzerinden bakılan bir küre üzerinde Londra'dan Tokyo'ya rotalar. Renkli çizilen büyük çember rotasının uzunluğu $9559$ km'dir ve $70.9^\circ$ K enlemine ulaşır. Siyah çizilen loksodrom pusula yönünü hiç değiştirmez ve uzunluğu $11\,294$ km'dir.
:::

## Bir üçgenin alanı

Paket, @thm:sph-girard teoremini test etmek için alanı bu teoremi kullanmadan da hesaplar. Üçgeni $k$ kez dörde böler ve $\mathbb{R}^3$ içinde aynı köşelere sahip $4^k$ düz üçgenin alanlarını toplar.

::: algorithm alg:sph-area (Bir üçgenin alanı iki yolla)
1. Girard ile: @alg:sph-solve ile bulunan üç açıyı toplayın ve $\pi$ çıkarın
2. bölerek: $k = 0$ ise $(B - A) \times (C - A)$ uzunluğunun yarısını döndürün
3. değilse üçgeni kenarlarının küreye itilmiş orta noktalarıyla dörde bölün ve $k - 1$ ile hesaplanan dört alanın toplamını döndürün
:::

```go file=examples/G2/sphere/sphere.go region=area
// FlatArea cuts the triangle ABC k times into four, with the midpoints of the
// sides pushed out to the sphere, and returns the sum of the areas of the
// 4^k flat triangles with the same corners.
func FlatArea(A, B, C Vec, k int) float64 {
    if k == 0 {
        return Norm(Cross(Vec{B[0] - A[0], B[1] - A[1], B[2] - A[2]},
            Vec{C[0] - A[0], C[1] - A[1], C[2] - A[2]})) / 2
    }
    mid := func(u, v Vec) Vec { return Unit(Vec{u[0] + v[0], u[1] + v[1], u[2] + v[2]}) }
    ab, bc, ca := mid(A, B), mid(B, C), mid(C, A)
    return FlatArea(A, ab, ca, k-1) + FlatArea(ab, B, bc, k-1) +
        FlatArea(ca, bc, C, k-1) + FlatArea(ab, bc, ca, k-1)
}
```

Oktant üçgeni için $k = 0, 1, \dots, 5$ değerlerinde düz alanlar şöyledir:
$$0.8660, \quad 1.3022, \quad 1.4944, \quad 1.5510, \quad 1.5658, \quad 1.5695,$$
Girard teoremi ise $\pi/2 = 1.5708$ verir. Hata her adımda yaklaşık $4$ kat azalır. Test bunu $7$'ye kadar olan $k$ değerleri için kontrol eder.

::: check chk:sph-compute
1. Program $C$ köşesindeki açıyı neden teğet vektörlerin iç çarpımının $\arccos$ değeri olarak hesaplamaz?
2. İki şehir ekvator üzerinde, $0^\circ$ ve $90^\circ$ D boylamlarındadır. Yarıçapı $6371$ km olan bir kürede büyük çember uzaklığını ve loksodrom uzaklığını bulun.
3. Oktant üçgeni @alg:sph-area algoritmasıyla bir kez bölünüyor. Ortadaki düz üçgenin eşkenar olduğunu gösterin ve kenarını bulun.
:::
