---
title: "Poisson parantezleri"
source: content/C8-classical-mechanics/08-canonical-transformations/02-cano-poisson.md
source_hash: "47df2f11"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$(N, \omega)$ bir simplektik manifold, örneğin $T^*Q$ olsun. $N$ üzerindeki her pürüzsüz $g$ fonksiyonunun bir $X_g$ alanı vardır. Başka bir $f$ fonksiyonunun $X_g$'nin akışı boyunca nasıl değiştiğini soruyoruz.

## Tanım ve kurallar

::: definition def:cano-poisson-bracket (Poisson parantezi) {lean="none: math3-lean has this definition for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$N$ üzerindeki iki pürüzsüz $f$ ve $g$ fonksiyonunun **Poisson parantezi** (Poisson bracket) şu pürüzsüz fonksiyondur:
$$ \{f, g\} = \omega(X_f, X_g) . $$ {#eq:cano-bracket}
:::

$i_{X_f}\omega = df$ olduğundan $\omega(X_f, X_g) = df(X_g)$'dir. Demek ki
$$ \{f, g\} = df(X_g) = X_gf , $$ {#eq:cano-bracket-derivative}
yani $f$'nin $g$'nin akışı boyunca değişim hızıdır. Kanonik koordinatlarda @eq:dfm-hamilton-equations şunu verir:
$$ \{f, g\} = \sum_{i = 1}^n \Bigl( \frac{\partial f}{\partial q^i}\frac{\partial g}{\partial p_i} - \frac{\partial f}{\partial p_i}\frac{\partial g}{\partial q^i} \Bigr) = (\nabla f)^{\mathsf T}J\,\nabla g . $$ {#eq:cano-bracket-coordinates}
Özel olarak koordinatların kendilerinin parantezleri şunlardır:
$$ \{q^i, q^j\} = 0 , \qquad \{p_i, p_j\} = 0 , \qquad \{q^i, p_j\} = \delta^i_j . $$ {#eq:cano-canonical-brackets}
[@landau1976, §42] gibi bazı kitaplar zıt işareti kullanır.

::: proposition prop:cano-bracket-rules (Parantez kuralları) {lean="none: math3-lean proves this for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$N$ üzerindeki pürüzsüz $f, g, h$ fonksiyonları için:

1. parantez $\mathbb{R}$ üzerinde çift doğrusaldır ve $\{g, f\} = -\{f, g\}$'dir;
2. $\{fg, h\} = f\{g, h\} + \{f, h\}g$ ve bir $c$ sabiti için $\{f, c\} = 0$'dır;
3. $F$, $\mathbb{R}^k$'nin $(f_1, \dots, f_k)$'nin değerlerini içeren açık bir kümesi üzerinde pürüzsüzse
$$ \{F(f_1, \dots, f_k), h\} = \sum_{j = 1}^k \frac{\partial F}{\partial x_j}(f_1, \dots, f_k)\,\{f_j, h\} . $$ {#eq:cano-bracket-chain}
:::

Bunu @exr:cano-bracket-rules alıştırmasında ispatlarsınız. 2\. kuralla polinomların parantezlerini türev almadan hesaplayabiliriz. Örneğin
$$ \{q^2, p^2\} = 2q\{q, p^2\} = 4qp . $$ {#eq:cano-square-bracket}

## Parantez için bir program

Bir programla verilen fonksiyonlar için merkezî farklar kullanırız.

::: algorithm alg:cano-bracket (Bir noktada Poisson parantezi)
1. girdi: $z = (q, p) \in \mathbb{R}^{2n}$'nin $f$ ve $g$ fonksiyonları, bir $z$ noktası ve bir $d > 0$ adımı
2. bir $f$ fonksiyonu ve bir $i$ indisi için $\delta_if = \bigl( f(z + de_i) - f(z - de_i) \bigr)/(2d)$ olsun
3. $s = 0$ olsun
4. $i = 1, \dots, n$ için: $\delta_if \cdot \delta_{n + i}g - \delta_{n + i}f \cdot \delta_ig$'yi $s$'ye ekleyin
5. $s$'yi döndürün
:::

```go file=examples/C8/symplectic/symplectic.go region=bracket
n := len(z) / 2
diff := func(f Function, i int) float64 {
    a := append([]float64(nil), z...)
    b := append([]float64(nil), z...)
    a[i] += d
    b[i] -= d
    return (f(a) - f(b)) / (2 * d)
}
sum := 0.0
for i := 0; i < n; i++ {
    sum += diff(f, i)*diff(g, n+i) - diff(f, n+i)*diff(g, i)
}
return sum
```

Pürüzsüz fonksiyonlar için hata kesin aritmetikte $O(d^2)$'dir; yuvarlama ise, $\varepsilon$ makine duyarlığı olmak üzere, $\varepsilon/d$ büyüklüğünde bir hata ekler. $f$ ve $g$ derecesi en çok $2$ olan polinomlarsa merkezî farklar kesindir ve yalnızca yuvarlama kalır.

## Alanların parantezi

::: proposition prop:cano-bracket-fields (Hamilton alanlarının parantezleri) {lean="none: math3-lean proves this for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$N$ üzerindeki pürüzsüz $f$ ve $g$ fonksiyonları için
$$ [X_f, X_g] = -X_{\{f, g\}} . $$ {#eq:cano-bracket-fields}
:::

::: proof
$Y$ pürüzsüz bir alan olsun. @thm:dfm-hamiltonian-flow gereğince $\mathcal{L}_{X_f}\omega = 0$'dır. Demek ki @prop:tlie-product-rule önermesinin 3. maddesi şunu verir:
$$ X_f\bigl( \omega(X_g, Y) \bigr) = \omega([X_f, X_g], Y) + \omega(X_g, [X_f, Y]) . $$
Burada $\omega(X_g, \cdot) = dg$'dir. Demek ki ilk terim $X_f(Yg)$, son terim $[X_f, Y]g = X_f(Yg) - Y(X_fg)$'dir. Buradan $\omega([X_f, X_g], Y) = Y(X_fg)$ çıkar. @eq:cano-bracket-derivative gereğince $X_fg = \{g, f\} = -\{f, g\}$'dir. Demek ki $i_{[X_f, X_g]}\omega = -d\{f, g\}$'dir; iddia da budur.
:::

Eksi işareti iki kabulümüze, $i_{X_H}\omega = dH$ ve $[X, Y]f = X(Yf) - Y(Xf)$'ye aittir. Onu $f = \frac12q^2$ ve $g = p$ üzerinde test edelim. O zaman $X_f = -q\,\partial_p$ ve $X_g = \partial_q$'dur, dolayısıyla $[X_f, X_g] = -[\partial_q, -q\,\partial_p] = \partial_p$'dir. Öbür yanda $\{f, g\} = q$ ve $X_q = -\partial_p$'dir.

@prop:vff-bracket-gap gereğince iki alanın parantezi dört akışın bıraktığı boşluktur. $z$'den başlayın, $s$ süresi boyunca $X_f$'yi, sonra $s$ süresi boyunca $X_g$'yi, sonra $-s$ süresi boyunca $X_f$'yi ve $-s$ süresi boyunca $X_g$'yi izleyin. Bir haritada son nokta şudur:
$$ z + s^2[X_f, X_g](z) + O(s^3) = z - s^2X_{\{f, g\}}(z) + O(s^3) . $$ {#eq:cano-gap}

@fig:cano-commutator bunu sarkaç için, bir sürüklenme ve bir darbeyle gösteriyor. $f = \frac12p^2$ ve $g = -\cos q$ için $\{f, g\} = -p\sin q$ ve $-X_{\{f, g\}} = (\sin q, -p\cos q)$ alanını elde ederiz.

::: figure fig:cano-commutator {fig=c8-cano-commutator width=1.0}
$f = \frac12p^2$ ve $g = -\cos q$ için $(1, 0.8)$ noktasından başlayan dört akışın bıraktığı boşluk. (a) $s = 0.5$ için, $X_f$, $X_g$, $X_{-f}$, $X_{-g}$ sırasıyla kollar. Bunlar kapanmaz. (b) $s$'nin beş değeri için boşluğun $s^2$'ye bölümü. $-X_{\{f, g\}}(1, 0.8) = (0.841, -0.432)$ vektörüne (ok) yakınsar.
:::

## Jacobi özdeşliği

::: theorem thm:cano-jacobi-identity (Jacobi özdeşliği) {lean="none: math3-lean proves this for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$N$ üzerindeki pürüzsüz $f, g, h$ fonksiyonları için
$$ \{f, \{g, h\}\} + \{g, \{h, f\}\} + \{h, \{f, g\}\} = 0 . $$ {#eq:cano-jacobi}
:::

Bunu @exr:cano-jacobi alıştırmasında ispatlarsınız. Özdeşlik, $\{\cdot, h\}$'nin parantezin de bir türetmesi olduğunu söyler. Antisimetriyle şu hâli alır:
$$ \{\{f, g\}, h\} = \{\{f, h\}, g\} + \{f, \{g, h\}\} . $$ {#eq:cano-jacobi-derivation}

Demek ki $N$ üzerindeki pürüzsüz fonksiyonlar Poisson paranteziyle gerçek bir Lie cebiri oluşturur (@def:lgp-lie-algebra). @eq:cano-bracket-fields gereğince $f \mapsto X_f$ dönüşümü parantezi ters çevirir. $f \mapsto -X_f$ dönüşümü onu korur. $N$ bağlantılıysa $X_f = 0$ olan fonksiyonlar sabitlerdir [@arnold1989, §40].

::: check chk:cano-poisson
1. $H = \frac1{2m}p^2 + U(q)$ için $\{q, H\}$ ve $\{p, H\}$'yi hesaplayın. Neyi tanıyorsunuz?
2. $a, b \ge 0$ tam sayıları için $\{qp, q^ap^b\}$'yi hesaplayın.
3. $f$ ve $g$ yalnızca $q$'nun fonksiyonları olsun. $\{f, g\}$ ve $\{f, p_ig\}$'yi bulun.
:::
