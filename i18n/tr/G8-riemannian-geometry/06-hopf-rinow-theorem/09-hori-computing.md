---
title: "En kısa jeodezikleri hesaplamak"
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/09-hori-computing.md
source_hash: "fa3b5356"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:hori-closed-geodesic teoreminin ispatı ilmeğin nasıl bulunacağını söylemez. `examples/G8/completeness` paketi bir ilmeği adım adım kısaltır.

## Bir ilmeği kısaltmak

$M$, $\mathbb{R}^n$'nin bir bölgesinin bir izometri grubuna göre bölüm uzayı olsun, örneğin bir simit ya da $C_\lambda$ silindiri. $T$ grubun bir elemanı olsun. Program, $x_n = T(x_0)$ olmak üzere, bölgenin $x_0, \dots, x_{n-1}$ noktalarını tutar. Komşular arasındaki en kısa jeodezikler bunları $M$'de bir ilmek yapar.

::: algorithm alg:hori-shorten (Bir ilmeği kısaltmak)
Girdi: bir $g$ metriği, bir $T$ izometrisi, $n \ge 2$ ve yakın komşularla $x_0, \dots, x_{n-1}$ noktaları ve bir $\varepsilon > 0$ sayısı.

1. Sırayla $i = 0, 1, \dots, n - 1$ için, $x_i$'nin yerine $x_{i-1}$'den $x_{i+1}$'e en kısa jeodeziğin ortasını koyun. Burada $x_{-1} = T^{-1}(x_{n-1})$ ve $x_n = T(x_0)$'dır. Bu, tek bir taramadır.
2. On taramadan sonra $\sum_i d(x_i, x_{i+1})$ uzunluğunu hesaplayın.
3. On tarama ilmeği $\varepsilon$'dan az kısalttığında durun.
:::

::: proposition prop:hori-shorten (Bir tarama ne yapar?)
$M$ kompakt ve bağlantılı olsun, $\delta$'yı @lem:hori-near-loops lemmasından alın ve bir ilmeğin bütün komşuları birbirine $\frac{\delta}{2}$'den yakın olsun.

1. Hiçbir adım ilmeği uzatmaz ve komşuların en büyük uzaklığını büyütmez. İlmek sınıfında kalır.
2. Bir ilmek, taramaların bir alt dizisinin limitiyse ya bir kapalı jeodeziktir ya da sabittir.
:::

::: proof
$x$'in komşuları $p$ ve $q$ olsun ve $m$ orta nokta olsun. O zaman $d(p, m) + d(m, q) = d(p, q) \le d(p, x) + d(x, q)$'dur ve $d(p, m) = d(m, q) = \frac{1}{2} d(p, q)$, $d(p, x)$ ile $d(x, q)$'nun büyüğünü aşmaz. $p$'den $x$'e giden parça da $p$'den $m$'ye giden parça da $p$'ye $\frac{\delta}{2}$'den yakın kalır, öbür iki parça da $q$'ya aynı ölçüde yakın kalır. Dolayısıyla eski ve yeni ilmek birbirine $\delta$'dan yakındır ve aynı sınıftadırlar.

2 için, $z$ limit ilmek olsun. Bir $S$ taraması noktalara sürekli olarak bağlıdır. İlmeklerin uzunlukları azalarak bir $\ell$ limitine gider, dolayısıyla $L(z) = \ell$ ve $L(S(z)) = \ell$'dir. Demek ki $z$'nin taramasının hiçbir adımı uzunluğu değiştirmez. Dolayısıyla her adımda $d(p, x) + d(x, q) = d(p, q)$'dur. O zaman $x$'teki iki parça, $p$'den $q$'ya en kısa jeodeziği oluşturur. Demek ki ilmeğin $x$'te köşesi yoktur ve adım $x$'i yalnızca ilmek boyunca hareket ettirir. Bu, sırayla her nokta için geçerlidir, dolayısıyla $z$'nin köşesi yoktur. Bazı komşular eşit ve $\ell > 0$ ise $S(S(z))$'yi kullanın: aynı eğridir ve bütün komşuları farklıdır.
:::

```go file=examples/G8/completeness/completeness.go region=shorten
// Sweep moves each point of the loop in turn to the middle of the geodesic between its two neighbours.
func Sweep(g Metric, T Deck, loop [][]float64, steps int) {
    for i := range loop {
        p, q := neighbours(T, loop, i)
        loop[i], _ = geodesics.Flow(g, p, between(g, p, q, steps, 1e-7), 0.5, steps)
    }
}

// Shorten sweeps in rounds of ten until one round makes the loop shorter by less than tol. It returns the length and
// the number of sweeps, at most most.
func Shorten(g Metric, T Deck, loop [][]float64, steps, most int, tol float64) (float64, int) {
    last, k := Length(g, T, loop, steps), 0
    for k < most {
        for range 10 {
            Sweep(g, T, loop, steps)
        }
        k += 10
        next := Length(g, T, loop, steps)
        if last-next < tol {
            return next, k
        }
        last = next
    }
    return last, k
}
```

`between` fonksiyonu $\exp_p(v) = q$ olan $v$ vektörünü @alg:rgeo-shooting içindekilere benzer adımlarla bulur. `neighbours`, `loop[i]`'den önceki ve sonraki noktaları döndürür, `Length` ise parçaların uzunluklarını toplar.

## En kısa ilmek hangisidir?

Limit bir en kısa ilmek olmak zorunda değildir ve başlangıca bağlı olabilir. Dolayısıyla program birkaç başlangıç dener.

::: algorithm alg:hori-classes (Bir simit üzerinde en kısa ilmekler)
Girdi: $\mathbb{R}^2/\mathbb{Z}^2$ üzerinde bir $g$ metriği, bir $(a, b) \ne (0, 0)$ sınıfı ve $m$ ve $n$ sayıları.

1. $x$'ten $x + (a, b)$'ye giden, her birinin üzerinde $n$ nokta bulunan $m$ paralel doğru parçası alın.
2. Her ilmeğe on tarama uygulayın ve en kısa sonucu tutun.
3. Bu ilmeğe @alg:hori-shorten algoritmasını uygulayın.
:::

```go file=examples/G8/completeness/completeness.go region=classes
// Shortest looks for a shortest loop of the class (a, b) on the torus R^2/Z^2 with the metric g.
func Shortest(g Metric, a, b float64, m, n int) ([][]float64, float64) {
    T := Shift(a, b)
    var best [][]float64
    length := math.Inf(1)
    for i := range m {
        s := float64(i) / float64(m) / (a*a + b*b)
        loop := Line(T, []float64{-b * s, a * s}, n)
        if l, _ := Shorten(g, T, loop, 3, 10, 1e-4); l < length {
            best, length = loop, l
        }
    }
    length, _ = Shorten(g, T, best, 4, 100, 1e-6)
    return best, length
}
```

Testler sonuçları bilinen uzunluklarla karşılaştırır.

- *Düz simit, $(1, 2)$ sınıfı.* Bir doğru parçasının sekiz noktası, her koordinatta en çok $0.2$ kadar, rastgele hareket ettirilir. 40 taramadan sonra uzunluk $2.236067977$'dir ve $\sqrt5$'e yakındır.
- *$C_2$ silindiri.* $x = y$ doğrusu üzerindeki dört nokta, uzunluğu $0.97890$ olan bir ilmek verir. 320 taramadan sonra uzunluk $0.693147$'dir; bu $\log 2$'dir (@ex:hori-cylinder-geodesic).
- *@ex:hori-horn içindeki boynuz.* On iki nokta $r = 0$ çemberi üzerinde başlar. İlk nokta 5 taramadan sonra $r = 0.585$'te, 15 taramadan sonra $r = 1.066$'dadır. Uzunluklar $3.416$ ve $2.143$'tür. İlmek kayıp gider.

::: example ex:hori-bump (Tümseği olan bir simit)
$\mathbb{R}^2/\mathbb{Z}^2$'nin metriği, $h = \frac{1}{2} \sin^2(\pi x) \sin^2(\pi y)$'nin grafiğinin $g = dx^2 + dy^2 + dh^2$ metriği olsun. $g \ge dx^2 + dy^2$'dir, dolayısıyla $(a, b)$ sınıfının her ilmeğinin uzunluğu en az $\sqrt{a^2 + b^2}$'dir. $y = 0$ ve $x = 0$ doğrularının uzunluğu $1$'dir, çünkü orada $h = 0$'dır. Demek ki bu, $(1, 0)$ ve $(0, 1)$ sınıflarının en kısa uzunluğudur ve program bu doğruları bulur.

$(1, 1)$ sınıfı için program, tümseğin çevresinden dolaşan, uzunluğu $1.4679$ olan bir ilmek bulur (@fig:hori-shorten). $x = y$ köşegeni tepenin üzerinden geçer. $(x, y) \mapsto (y, x)$ yansıması $g$'yi koruduğundan @prop:rgeo-fixed-set gereğince bir kapalı jeodeziktir. Uzunluğu $1.8394$'tür. Köşegen üzerinde başlayan taramalar onun üzerinde kalır, yakınında başlayan taramalar ondan uzaklaşır.

Ne ispatlanmıştır? Hesabın hataları dışında, en kısa uzunluk $\sqrt2 = 1.4142$ ile $1.4679$ arasındadır. Sayılar, başka hiçbir ilmeğin daha kısa olmadığını ispatlamaz.
:::

::: figure fig:hori-shorten {fig=g8-hori-shorten width=1.0}
Tümseği olan simit üzerinde $(1, 1)$ sınıfının ilmekleri, yüksekliğin seviye eğrileriyle. (a) 8 noktalı bir ilmek (noktalar; son nokta yine ilk noktadır) ve bir, iki, üç ve dört taramadan sonraki ilmekler. (b) Programın ilmeği ve tepenin üzerinden geçen kapalı jeodezik (kesikli).
:::

::: check chk:hori-computing
1. Noktalar bir kapalı jeodezik üzerindedir, ama aralarındaki uzaklıklar eşit değildir. Bir tarama ne yapar?
2. $S^2$'nin ekvatorun kuzeyindeki bir paraleli üzerinde, komşuları birbirine yakın noktalarla başlayın. İlmeklerin uzunluklarına ne olur?
3. Tümseği olan simit üzerinde $(1, 2)$ sınıfının bir en kısa ilmeğinin uzunluğu için bir üst sınır ve bir alt sınır verin.
:::
