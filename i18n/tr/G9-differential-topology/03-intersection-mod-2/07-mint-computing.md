---
title: Kesin sayımlar
source: content/G9-differential-topology/03-intersection-mod-2/07-mint-computing.md
source_hash: "9400dfdf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayarda bir yüzey, üçgenlerden oluşan bir liste olarak bulunur. Verilen bir nokta içeride midir? Bir ışınla kesişmelerin paritesi bu soruyu cevaplar, ama bir ayrıttan ya da bir köşeden geçen bir ışın sayımı bozar. Bu kısım sayımı kesin hâle getirir ve kötü ışınlardan arama yapmadan nasıl kaçınılacağını gösterir.

## Bir nokta ve bir ağ

Bir *ağ*, $\mathbb{R}^3$ içinde, köşeleri bir doğru üzerinde olmayan üçgenlerin sonlu bir listesidir. Her ayrıt çift sayıda üçgene aitse ağa *kapalı* denir. İki ayrıt ancak aynı iki uca sahipse eşit sayılır. Üçgenler birbirini kesebilir. $\mathbf{y}$ hiçbir üçgenin üzerinde olmayan bir nokta olsun. $\mathbf{y} + s\mathbf{v}$, $s > 0$ ışını hiçbir ayrıtla kesişmiyorsa $\mathbf{v}$ yönüne $\mathbf{y}$ için *iyi* deriz. Kötü yönler, $\mathbf{0}$'dan geçen sonlu sayıda düzlem üzerindedir.

::: proposition prop:mint-mesh (İyi ışınlar aynı sonucu verir) {lean="none: Mathlib has no triangle meshes"}
$\mathbf{y}$, kapalı bir ağın hiçbir üçgeni üzerinde olmasın.

1. $\mathbf{y}$'den iyi bir yönde çıkan bir ışının kestiği üçgenlerin sayısı, bütün iyi yönler için aynı pariteye sahiptir.
2. Ağ, sınırı olmayan ve pürüzsüz bir üçgenlemesi olan kompakt bir $X$ yüzeyinin sürekli bir $f \colon X \to \mathbb{R}^3$ dönüşümünden gelsin ve $f$, $X$'in her üçgeni üzerinde afin olsun. O zaman bu parite $W_2(f, \mathbf{y})$'dir.
:::

::: proof
1. $\mathbf{v}_0$ ve $\mathbf{v}_1$ iyi olsun. Bir $\mathbf{w}$ yönü için $E_i$, $\mathbf{y}$'den geçen ve $\mathbf{v}_i$ ile $\mathbf{w}$ yönlerini içeren düzlem olsun; burada $i = 0, 1$. Hemen her $\mathbf{w}$ iyidir ve ikinci bir özelliği vardır: $E_i$, $\mathbf{y} + \mathbb{R}\mathbf{v}_i$ doğrusu üzerindeki köşeler dışında ağın hiçbir köşesini içermez. $\mathbf{v}_i$ iyi olduğundan o köşeler $\mathbf{y}$'nin arkasındadır. Işını $E_i$ içinde $\mathbf{v}_i$'den $\mathbf{w}$'ye, $\pi$'den küçük olan açı boyunca döndürün. Işın hiçbir köşeyle karşılaşmaz. Bir ayrıtla yalnızca tek tek anlarda karşılaşır ve orada ayrıt $E_i$ düzleminin içinden geçip öbür tarafa çıkar.

Böyle bir anı ve ayrıtlarından biri ışınla karşılaşan bir $T$ üçgenini ele alalım. $T$'nin düzlemi $\mathbf{y}$'yi içermiyorsa $T \cap E_i$, ayrıtta başlayan ve ışından bir tarafa doğru ayrılan bir doğru parçasıdır. Demek ki $T$, bu anın bir tarafında kesilir, öbür tarafında kesilmez ve ışın üzerinde bir ayrıtı vardır. $T$'nin düzlemi $\mathbf{y}$'yi içeriyorsa $T \cap E_i$ ışının üzerindedir ve $T$'nin iki ayrıtını birleştirir; önceki ve sonraki ışınlar ise $T$'yi kesmez. Demek ki $2$ modunda değişim, ışın üzerindeki bir ayrıt ile bu ayrıta sahip bir üçgenden oluşan ikililerin sayısıdır. Ağ kapalı olduğu için bu sayı çifttir.

2. $\mathbf{v}$ iyi olsun. Işının üzerinde $f$, her noktanın yakınında afindir ve ışına transversaldir, çünkü düzlemi ışını içeren bir üçgen kesilmez. Demek ki @def:mint-winding-number içindeki $u$ yönü $u^{-1}(\mathbf{v})$ yakınında pürüzsüzdür ve orada regülerdir; noktaların sayısı da kesilen üçgenlerin sayısıdır.
:::

Paritenin $1$ olduğu küme, kapalı bir ağın *içi*dir. @fig:mint-ray, düzlemdeki bir çokgen için iyi bir ışın ve kötü bir ışın gösteriyor.

::: figure fig:mint-ray {fig=g9-mint-ray width=0.8}
Bir çokgen ve içindeki bir $\mathbf{y}$ noktası. İyi ışın üç kenarı keser. Yatay ışın iki köşeden geçer ve kestiği kapalı kenarların sayımı yanlış bir parite verir. Kesikli ışın, yatay ışının küçük bir açıyla itilmiş hâlidir.
:::

İyi bir yönü nasıl buluruz? $\mathbf{v}(\varepsilon) = (1, \varepsilon, \varepsilon^2)$ alalım. Uçları $\mathbf{y} + \mathbf{a}$ ve $\mathbf{y} + \mathbf{b}$ olan bir ayrıt, ışını ancak $\det(\mathbf{a}, \mathbf{b}, \mathbf{v}(\varepsilon)) = 0$ ise bozabilir. $\mathbf{n} = \mathbf{a} \times \mathbf{b}$ ile bu determinant şudur:
$$ \det(\mathbf{a}, \mathbf{b}, \mathbf{v}(\varepsilon)) = n_0 + n_1\varepsilon + n_2\varepsilon^2 . $$ {#eq:mint-push}
$\mathbf{n} \neq \mathbf{0}$ ise bu determinant bütün küçük $\varepsilon > 0$ için $0$'dan farklıdır ve işareti, $0$ olmayan ilk $n_i$'nin işaretidir. $\mathbf{n} = \mathbf{0}$ ise ayrıt $\mathbf{y}$'den geçen bir doğru üzerindedir ve küçük $\varepsilon > 0$ için ışın bu doğru üzerinde değildir. Demek ki $\mathbf{v}(\varepsilon)$ bütün küçük $\varepsilon > 0$ için iyidir ve hiçbir zaman bir $\varepsilon$ değerine ihtiyaç duymayız.

::: algorithm alg:mint-ray-parity (Nokta içeride mi?)
Girdi: kapalı bir ağ ve bir $\mathbf{y}$ noktası, bütün koordinatlar tam sayı.

1. Her üçgen için $\mathbf{y}$'yi $\mathbf{0}$'a taşıyın. Köşeler $\mathbf{a}, \mathbf{b}, \mathbf{c}$ olsun. $\mathbf{0}$ üçgene aitse durun: nokta ağın üzerindedir.
2. $d$, $\det(\mathbf{a}, \mathbf{b}, \mathbf{c})$'nin işareti olsun. $d = 0$ ise üçgen kesilmez.
3. @eq:mint-push ile verilen determinantın işaretlerini $(\mathbf{a}, \mathbf{b})$, $(\mathbf{b}, \mathbf{c})$ ve $(\mathbf{c}, \mathbf{a})$ için hesaplayın. Üçgen, ancak ve ancak üçü de $d$ ise kesilir.
4. Nokta, ancak ve ancak kesilen üçgenlerin sayısı tek ise içeridedir.
:::

Adım 3, Cramer kuralıdır. $d \neq 0$ ve $\mathbf{v} = \alpha\mathbf{a} + \beta\mathbf{b} + \gamma\mathbf{c}$ ise $\det(\mathbf{a}, \mathbf{b}, \mathbf{v}) = \gamma\det(\mathbf{a}, \mathbf{b}, \mathbf{c})$ olur, diğerleri de böyledir; ışın üçgeni ancak ve ancak $\alpha, \beta, \gamma > 0$ ise keser. Süre, üçgenlerin sayısına göre doğrusaldır. Koordinatlar en çok $2^{19}$ iken farklar en çok $2^{20}$, determinantlar en çok $6 \cdot 2^{60} < 2^{63}$ olur. Bu yüzden 64 bitlik tam sayılar yeterlidir ve hiçbir şey yuvarlanmaz.

```go file=examples/G9/intersection/mesh.go region=ray
// side returns the sign of det(a, b, v) for the direction v = (1, e, e*e),
// for all small e > 0. With n = a x b the determinant is n0 + n1 e + n2 e e,
// so the first coordinate of n that is not 0 decides.
func side(a, b Vec) int {
    for _, x := range a.cross(b) {
        if x != 0 {
            return sign(x)
        }
    }
    return 0
}

// crossed reports whether the ray from the origin in the direction
// (1, e, e*e) crosses the triangle abc, for all small e > 0.
func crossed(a, b, c Vec) bool {
    d := sign(a.cross(b).dot(c))
    return d != 0 && side(a, b) == d && side(b, c) == d && side(c, a) == d
}

// Inside returns the number modulo 2 of the triangles that the ray from y
// crosses. For a closed mesh this is the winding number modulo 2 at y.
func (m Mesh) Inside(y Vec) (bool, error) {
    odd := false
    for _, t := range m {
        if !(y.fits() && t[0].fits() && t[1].fits() && t[2].fits()) {
            return false, ErrSize
        }
        a, b, c := t[0].sub(y), t[1].sub(y), t[2].sub(y)
        if onTriangle(a, b, c) {
            return false, ErrOnMesh
        }
        if crossed(a, b, c) {
            odd = !odd
        }
    }
    return odd, nil
}
```

Test, programı bir küp için ve sekiz küpten oluşan kare bir halka, yani bir simit için $1000$ noktada kesin cevapla karşılaştırır. Koordinatlar küçük tam sayılardır, bu yüzden $(1, 0, 0)$ yönündeki birçok ışın ayrıtlardan ve köşelerden geçer.

## Simit üzerinde iki ilmek

Aynı itme, $T^2 = \mathbb{R}^2/\mathbb{Z}^2$ üzerindeki iki kapalı çokgenin kesişmelerini de belirler.

::: algorithm alg:mint-torus-parity (Simit üzerinde kesişmeler)
Girdi: simit üzerinde, düzlemdeki köşelerle verilen iki kapalı çokgen $P$ ve $Q$; burada son köşe, ilk köşe artı $(a, b)$ ya da $(c, d)$ sınıfıdır.

1. $P$'nin her kenarı ve $Q$'nun her kenarı için, ikisinin kesişebileceği $\mathbb{Z}^2$ kaydırmalarını listeleyin.
2. $Q$'nun kenarını $(\varepsilon, \varepsilon^2)$ kadar itin. Bütün küçük $\varepsilon > 0$ için her kenarın uçları öbür kenardan geçen doğrunun farklı taraflarındaysa bir kesişme sayın.
3. Sayımın paritesi $I_2(P, Q)$'dur.
:::

Küçük $\varepsilon > 0$ için, itmeden sonra bir çokgenin hiçbir köşesi öbürünün üzerinde değildir, bu yüzden bütün kesişmeler transversaldir. Bir çokgen, her köşede yavaşlayıp duran yeni bir parametrelemeden sonra pürüzsüz bir dönüşümdür ve itme bir homotopidir. Demek ki sayımın paritesi @eq:mint-two-maps ile verilen paritedir ve @prop:mint-torus-loops gereğince bu, $2$ modunda $ad - bc$'dir.

```go file=examples/G9/intersection/torus.go region=torus
// turn returns the sign of det(d, w + k t) for t = (e, e*e) and all small
// e > 0. The determinant is d0 w1 - d1 w0 - k d1 e + k d0 e e.
func turn(d, w Point, k int64) int {
    for _, x := range []int64{d[0]*w[1] - d[1]*w[0], -k * d[1], k * d[0]} {
        if x != 0 {
            return sign(x)
        }
    }
    return 0
}

// meet reports whether the segment pq crosses the segment rs, moved by
// (e, e*e), for all small e > 0.
func meet(p, q, r, s Point) bool {
    d, f := minus(q, p), minus(s, r)
    return turn(d, minus(r, p), 1) != turn(d, minus(s, p), 1) &&
        turn(f, minus(p, r), -1) != turn(f, minus(q, r), -1)
}
```

Test, @ex:mint-torus içindeki dört sınıfın düz ilmeklerinin kesişmelerini sayar ve tablodaki sayıları, yani $1, 1, 1, 1, 2, 1$ sayılarını bulur. $200$ rastgele kapalı çokgen çifti için sayımlar daha büyüktür ve parite, @prop:mint-torus-loops ile söylendiği gibi, her seferinde $ad - bc$'nin paritesidir.

::: check chk:mint-computing
1. @alg:mint-ray-parity, üst yüzü olmayan bir küp için ne cevap verir?
2. İki eşit küp aynı ağ listesindedir. Hangi noktalar içeridedir?
3. $\mathbf{a} = (1, 0, 0)$ ve $\mathbf{b} = (2, 0, 1)$ için @eq:mint-push ile verilen determinantın işaretini hesaplayın.
:::
