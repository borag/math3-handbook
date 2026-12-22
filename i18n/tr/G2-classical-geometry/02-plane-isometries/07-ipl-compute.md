---
title: Bilgisayarla izometriler
source: content/G2-classical-geometry/02-plane-isometries/07-ipl-compute.md
source_hash: "beed9ea3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir program, bir izometriyi @thm:ipl-affine teoremindeki $(A, b)$ ikilisi olarak saklayabilir. Kayan noktalı sayılarla $A = I$ gibi bir test, yuvarlama yüzünden bozulur. Biz bunun yerine kesin rasyonel sayıları, yani Go dilinin `big.Rat` tipini kullanırız. Birçok izometrinin verisi rasyoneldir. İki rasyonel noktanın yerini değiştiren yansımanın matrisi, @def:ipl-reflection tanımındaki formül gereğince rasyoneldir. $\cos\theta = 3/5$ ve $\sin\theta = 4/5$ olan dönme matrisi de rasyoneldir. Bir Pisagor üçlüsünden gelen her öbür dönme matrisi de öyledir. Bu tür dönüşümlerin bir çarpımı yine rasyoneldir.

`examples/G2/isom` paketinde, `A` ve `B` alanlarına sahip bir `Isometry` tipi ile `Compose`, `Reflect` ve `Bisector` fonksiyonları vardır. `Reflect(p, n)` çağrısı, `p` noktasından geçen ve normal vektörü `n` olan doğruya göre yansımayı verir. `Bisector(p, q)` ise `p` ile `q` noktalarının yerini değiştiren yansımayı verir.

::: algorithm alg:ipl-classify (Bir izometrinin türü)
Girdi: $A$ matrisi $O(2)$ içinde olan bir $f(x) = Ax + b$ izometrisi. Çıktı: @thm:ipl-chasles teoremine göre türü.

1. $\det A = 1$ ise: $A \ne I$ olduğunda dönmeyi, $b = 0$ olduğunda birim dönüşümü, aksi hâlde ötelemeyi döndürün.
2. $\det A = -1$ ise: $Ab + b = 0$ olduğunda yansımayı, aksi hâlde kayan yansımayı döndürün.
:::

2\. adım $f$'nin karesini kullanır. Yön değiştiren bir $f$ için $A$ matrisi bir $S_\varphi$'dir ve $S_\varphi^2 = I$ olduğundan $f(f(x)) = x + (Ab + b)$ olur. Bir yansımanın karesi birim dönüşümdür. $\mathbf{v}$ vektörlü bir kayan yansımanın karesi ise $\tau_{2\mathbf{v}}$'dir ve bu birim dönüşüm değildir.

```go file=examples/G2/isom/isom.go region=classify
// Classify returns the type of the isometry f, by the theorem of Chasles.
func Classify(f Isometry) Kind {
    if f.A.Det().Sign() > 0 {
        switch {
        case !f.A.IsIdentity():
            return Rotation
        case f.B.IsZero():
            return Identity
        default:
            return Translation
        }
    }
    // f f is the translation by A B + B. It is the identity exactly
    // when f is a reflection.
    if f.A.Apply(f.B).Add(f.B).IsZero() {
        return Reflection
    }
    return Glide
}
```

İkinci algoritma, @thm:ipl-three-reflections ispatını $O$, $\mathbf{e}_1$ ve $\mathbf{e}_2$ noktalarıyla izler.

::: algorithm alg:ipl-decompose (Bir izometri için yansımalar)
Girdi: bir $f$ izometrisi. Çıktı: $k \le 3$ olmak üzere $f = r_1 r_2 \cdots r_k$ eşitliğini sağlayan $r_1, \ldots, r_k$ yansımaları.

1. $g = f$ olsun ve liste boş olsun.
2. Sırayla $p = O$, $\mathbf{e}_1$, $\mathbf{e}_2$ için: $g(p) \ne p$ ise $r$, $g(p)$ ile $p$'nin yerini değiştiren yansıma olsun, $r$'yi listeye ekleyin ve $g$ yerine $rg$ yazın.
3. Listeyi döndürün.
:::

```go file=examples/G2/isom/isom.go region=decompose
// Decompose returns reflections r1, ..., rk with k <= 3 and f = r1 r2 ... rk.
// Each step makes one more of the points O, E1, E2 fixed, as in the proof of
// the three reflections theorem.
func Decompose(f Isometry) []Isometry {
    var rs []Isometry
    g := f
    for _, p := range []Vec{V(0, 0), V(1, 0), V(0, 1)} {
        q := g.Apply(p)
        if !q.Equal(p) {
            r := Bisector(q, p)
            rs = append(rs, r)
            g = Compose(r, g)
        }
    }
    return rs
}
```

Liste olabildiğince kısadır. $f$ bir yansıma ise ve $f(O) \ne O$ ise, $f$'nin aynası $O$ ile $f(O)$'nun orta dikmesidir. Bu yüzden ilk adım $f$'nin kendisini bulur ve durur. Aynısı sonraki adımlar için de geçerlidir. Yön koruyan ve birim dönüşümden farklı bir $f$ için, @cor:ipl-orientation gereğince çift sayıda yansıma, yani iki yansıma bulunur. Bir kayan yansıma üç yansıma alır ve @sec:ipl-classification kısmındaki tabloya göre bu en azdır.

Paketin test dosyası, iki algoritmayı da @thm:ipl-chasles teoremindeki her tür üzerinde kontrol eder. Ayrıca küçük tam sayı verileriyle, en çok altı yansımanın $200$ rastgele çarpımını oluşturur. Her çarpım için matrisin ortogonal olduğunu, determinantın @cor:ipl-orientation sonucundaki işarete sahip olduğunu ve `Decompose` yansımalarının çarpıldığında dönüşümü geri verdiğini kontrol eder.

::: check chk:ipl-compute
1. @alg:ipl-classify algoritmasını $f(x, y) = (y + 1, x + 1)$ üzerinde elle çalıştırın.
2. @alg:ipl-decompose algoritmasını $\tau_{(2, 0)}$ ötelemesi üzerinde elle çalıştırın. Hangi aynaları bulur?
3. @alg:ipl-classify algoritmasının 2. adımında $A \ne I$ olup olmadığının neden test edilmesine gerek yoktur?
:::
