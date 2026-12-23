---
title: "Tam sayılar üzerindeki lifler, programla"
source: content/G13-schemes/04-fibre-products/09-fpr-computing.md
source_hash: "84b0fb43"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir lifin biçimi

$f \in \mathbb{Z}[x]$ ve $X = \operatorname{Spec}\mathbb{Z}[x]/(f)$ olsun. $p$ üzerindeki lif, $\bar f$, $f$'nin $p$ modülündeki indirgemesi olmak üzere, $\operatorname{Spec}\mathbb{F}_p[x]/(\bar f)$'dir. @sec:aff-fibres kısmında noktalarını $\bar f$'nin indirgenemez çarpanlarından bulduk. Çoğu zaman yalnızca lifin biçimi gerekir: kaç noktanın kalan sınıfı cismi $\mathbb{F}_{p^d}$ ve katlılığı $e$'dir? Değerleri $\mathbb{F}_{p^d}$'de olan noktalar buna çarpanlara ayırmadan cevap verir. $\mathbb{F}_{p^d}$'nin elemanları, çok katlı kökü olmayan $x^{p^d} - x$'in kökleridir. Demek ki $\gcd(\bar f, x^{p^d} - x)$, $\bar f$'nin, derecesi $d$'yi bölen farklı monik indirgenemez çarpanlarının çarpımıdır.

::: algorithm alg:fpr-fibre (Bir lifin biçimi)
*Girdi:* $f \in \mathbb{Z}[x]$ ve $\bar f \ne 0$ olan bir $p$ asal sayısı. *Çıktı:* bütün $d$ ve $e$ için, $\operatorname{Spec}\mathbb{F}_p[x]/(\bar f)$'nin kalan sınıfı cismi $\mathbb{F}_{p^d}$ ve katlılığı $e$ olan noktalarının $n_{d, e}$ sayısı.

1. $g = \bar f$ ve $d = 1$ koyun.
2. $g$ sabitse durun. $g$ modülünde $x^{p^d}$'yi ve $h = \gcd(g, x^{p^d} - x)$'i hesaplayın.
3. $e = 1, 2, \dots$ için, $h$ sabit olmadığı sürece: $g$'nin yerine $g/h$ koyun, $h' = \gcd(g, h)$ ve $n_{d, e} = (\deg h - \deg h')/d$ olsun ve $h$'nin yerine $h'$ koyun.
4. $d$'ye $1$ ekleyin ve 2. adıma gidin.
:::

*Neden doğrudur.* Adım 2 başladığında $g$'nin derecesi $d$'den küçük bir çarpanı yoktur. Demek ki $h$, derecesi $d$ olan farklı çarpanların çarpımıdır. 3. adımda, $e$ bölmeden sonra $h'$, $e$ kereden çok geçenlerin çarpımıdır. Demek ki $\deg h - \deg h'$, tam olarak $e$ kere geçenlerin sayısının $d$ katıdır. 3. adımın sonunda derecesi $d$ olan bütün çarpanlar $g$'den çıkarılmıştır. Bölmelerin sayısı her $d$ için en çok $\deg f$'dir ve $x^{p^d}$, $x^{p^{d-1}}$'den, $g$ modülünde yaklaşık $\log p$ çarpma gerektirir.

```go file=examples/G13/fibres/fibres.go region=fibre
g := R.Reduce(f)
x := []int{0, 1}
minusX, frob := []int{0, -1}, x
for d := 1; deg(g) > 0; d++ {
    frob = powMod(R, frob, p, g) // x^(p^d) modulo g
    h := gcd(R, g, R.Add(frob, minusX))
    for e := 1; deg(h) > 0; e++ { // h: the factors of degree d that occur e times or more
        g, _ = R.DivMod(g, h)
        next := gcd(R, g, h)
        if n := (deg(h) - deg(next)) / d; n > 0 {
            out = append(out, Points{Deg: d, Mult: e, N: n})
        }
        h = next
    }
}
```

## Bütün asallar üzerinde bir kübik

$f = x^3 - x - 1$ olsun. Program @fig:fpr-cubic-fibres içindeki lifleri verir.

| $p$ | $p$ modülünde $x^3 - x - 1$ | lif |
| --- | --- | --- |
| $2$ | indirgenemez | kalan sınıfı cismi $\mathbb{F}_8$ olan tek bir nokta |
| $5$ | $(x - 2)(x^2 + 2x + 3)$ | cismi $\mathbb{F}_5$ olan tek bir nokta, cismi $\mathbb{F}_{25}$ olan tek bir nokta |
| $23$ | $(x - 3)(x - 10)^2$ | cismi $\mathbb{F}_{23}$ olan iki nokta, biri çift katlı |
| $59$ | $(x - 4)(x - 13)(x - 42)$ | cismi $\mathbb{F}_{59}$ olan üç nokta |

::: figure fig:fpr-cubic-fibres {fig=g13-fpr-cubic-fibres width=1.0}
$59$'a kadarki asal sayılar üzerinde $\operatorname{Spec}\mathbb{Z}[x]/(x^3 - x - 1)$ şeması. Küçük bir nokta, kalan sınıfı cismi $\mathbb{F}_p$ olan bir noktadır. Sayılı bir halka, kalan sınıfı cisminin derecesi bu sayı olan bir noktadır. $23$ üzerinde çift katlı bir nokta vardır.
:::

Bütün liflerde derece çarpı katlılığın toplamı $3$'tür. Geometrik bir bakış için lifi $\overline{\mathbb{F}}_p$'ye taban değişimiyle götürürüz. O zaman kalan sınıfı cisimlerinin dereceleri kaybolur. Geometrik lifin $p \ne 23$ için üç noktası vardır ve $p = 23$ için indirgenmiş değildir. $\bar f$'nin çift katlı bir kökü, ancak ve ancak $p$, $f$'nin diskriminantını, yani $4 - 27 = -23$'ü bölüyorsa vardır. $\mathbb{F}_p$ cismi mükemmeldir, dolayısıyla @prop:fpr-perfect gereğince lif, ancak ve ancak geometrik lif indirgenmiş ise indirgenmiştir. Demek ki $23$, lifi indirgenmiş olmayan biricik asaldır.

Bir $p$ asalı üzerinde üç biçimden hangisi ortaya çıkar? Buna $p$ üzerindeki hiçbir kongrüans koşulunun cevap vermediği ispatlanabilir; nedeni, $S_3$ Galois grubunun değişmeli olmamasıdır. Bunu kullanmıyoruz. @exr:fpr-frequencies alıştırmasında biçimleri sayarsınız.

## Değerleri sonlu bir halkada olan noktaları sayma

Çember için $m$ modülündeki çözümleri sorduk. Bu, bir lif üzerine değil, $C(\mathbb{Z}/m)$ üzerine bir sorudur. Bütün $(x, y)$ ikililerini test etmek $m^2$ adım alır. $x^2$'nin değerine göre sınıflandırmak daha iyidir.

::: algorithm alg:fpr-count (İki karenin bir toplamının çözümleri)
*Girdi:* $m \ge 1$. *Çıktı:* $\mathbb{Z}/m$'de $x^2 + y^2 = 1$ olan $(x, y)$ ikililerinin sayısı.

1. Her $s \in \mathbb{Z}/m$ için $r_s$, $x^2 = s$ olan $x$'lerin sayısı olsun. Bütün $x$'ler üzerinden tek bir geçiş bütün $r_s$'leri verir.
2. $\sum_s r_s\,r_{1 - s}$'yi döndürün.
:::

*Neden doğrudur.* $C$ şeması bir lif çarpımıdır: $\mathbb{A}^1_{\mathbb{Z}}$'nin, $x^2$ ve $1 - y^2$'si eşit olan iki noktasının ikilileri. Demek ki $C(\mathbb{Z}/m)$, $\mathbb{Z}/m$ kümesinin iki kopyasının $\mathbb{Z}/m$ üzerinde lif çarpımıdır (@eq:fpr-functor) ve onu lif lif sayarız. Algoritma $2m$ adım gerektirir.

```go file=examples/G13/fibres/fibres.go region=count
roots := make([]int, m) // roots[s] is the number of x in Z/m with x^2 = s
for x := range m {
    roots[x*x%m]++
}
n := 0
for s := range m {
    n += roots[s] * roots[(1-s+m)%m]
}
return n
```

Sayılar @sec:fpr-opening kısmındaki tablonun sayılarıdır. $N(m)$, $m$ modülündeki çözümlerin sayısı olsun. Çin kalan teoremi gereğince, ortak çarpanı olmayan $m$ ve $n$ için $N(mn) = N(m)N(n)$'dir. Örneğin $N(12) = N(4)N(3) = 8 \cdot 4 = 32$'dir. Program ayrıca $2 \le k \le 11$ için $N(2^k) = 2^{k + 1}$ verir.

::: check chk:fpr-computing
1. @alg:fpr-fibre algoritmasını $f = x^4 + 2x^2 + 1$ ve $p = 3$'e elle uygulayın.
2. $\operatorname{Spec}\mathbb{Z}[x]/(2x - 1)$'in $2$ üzerindeki ve $3$ üzerindeki lifini bulun.
3. $\operatorname{Spec}\mathbb{Z}[x]/(x^3 - x - 1)$'in $5$ üzerindeki lifinin, değerleri $\mathbb{F}_{125}$'te olan kaç noktası vardır? Değerleri $\mathbb{F}_{25}$'te olan kaç noktası vardır?
4. $N(1000)$'i yukarıdaki önermelerden ve $N(5^k) = 5^{k - 1}N(5)$'ten bulun.
:::
