---
title: "Sayıları hesaplamak"
source: content/G7-algebraic-varieties/07-bezout-theorem/08-bzt-computing.md
source_hash: "a1d6bc8f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir program olarak yedi kural

@thm:bzt-rules teoreminin ispatı bir algoritmadır, ama sayının sonlu olduğunu varsayar. Bir program bunu önceden bilmez. @thm:bzt-bezout yardım eder: $f$ ve $g$'nin dereceleri $d$ ve $e$ ise ve $i_p(f, g)$ sonluysa $i_p(f, g) \le de$'dir. Bunu görmek için $f$ ve $g$'yi en büyük ortak bölenlerine bölün. Bu bölen $p$'de $0$ değildir, dolayısıyla sayı aynı kalır. Sonra teoremi, bölme sonucunda elde edilen iki polinom için kullanın.

::: algorithm alg:bzt-number (Orijindeki kesişim sayısı)
*Girdi:* dereceleri $d$ ve $e$ olan, sıfırdan farklı $f, g \in k[x, y]$ polinomları. *Çıktı:* $i_0(f, g)$, bir tam sayı ya da $\infty$.

1. $n = 0$ koyun.
2. $f(0, 0) \ne 0$ ya da $g(0, 0) \ne 0$ ise $n$'yi döndürün.
3. $r$ ve $s$, $f(x, 0)$ ve $g(x, 0)$'ın dereceleri olsun; sıfır polinomu için $-1$ alın. $r > s$ ise $f$ ile $g$'nin yerlerini değiştirin.
4. $r = s = -1$ ise $\infty$'u döndürün.
5. $r = -1$ ise $g(x, 0)$'ın $0$'daki sıfırının mertebesini $n$'ye ekleyin ve $f$'nin yerine $f/y$ koyun.
6. $r \ge 0$ ise $g$'nin yerine $g - cx^{s - r}f$ koyun; burada $c$, $g(x, 0)$'ın baş terimini yok eder. Sonuç $0$ ise $\infty$'u döndürün.
7. $n > de$ ise $\infty$'u döndürün. Değilse 2. adıma gidin.
:::

```go file=examples/G7/bezout/bezout.go region=number
n := 0
for n <= limit {
    if f[[3]int{}] != 0 || g[[3]int{}] != 0 { // a constant term
        return n
    }
    r, a := f.bottom() // the degree of f(x, 0) and its leading coefficient
    s, b := g.bottom() // the degree is -1 if y divides the polynomial
    if r > s {
        f, g, r, s, a, b = g, f, s, r, b, a
    }
    if r < 0 && s < 0 {
        return Infinite // y divides both
    }
    if r < 0 { // f = y f_1, and i(y, g) is the order of g(x, 0)
        n += g.order()
        f = f.shift(0, -1)
        continue
    }
    g = g.minus(f.shift(s-r, 0), b*inverse(a, p), p)
    if len(g) == 0 {
        return Infinite // f divides g
    }
}
return Infinite
```

Adım 5, $n$'ye en az $1$ ekler. Adım 6, $r + s$'yi azaltır, dolayısıyla art arda sonlu kez yapılır. Bu nedenle algoritma sona erer. 4. adımda $y = 0$ doğrusu ortak bir bileşendir ve 6. adımdaki $0$ sonucu, $f$'nin $g$'yi böldüğü anlamına gelir. Öteki adımlar kuralları izler, dolayısıyla çıktı doğrudur.

Bütün adımlar katsayıların cisminde kalır ve bu cismi içeren cebirsel kapalı bir cisim üzerindeki sayıyı verir. Program $\mathbb{F}_p$ üzerinde çalışır. Başka bir nokta için önce koordinatları değiştirir. $\mathbb{F}_{101}$ üzerinde @ex:bzt-cusp-node örneğinin iki noktası için $4$ ve $5$'i, @ex:bzt-fourteen için $14$'ü ve @pit:bzt-points için $16$'yı bulur.

## Tek bir resültanttan bütün sayılar

@prop:bzt-resultant, bütün ortak noktaların sayılarını, bir Sylvester matrisinin tek bir determinantından verir (A5, @exr:splf-sylvester).

::: algorithm alg:bzt-resultant (İnterpolasyonla resültant)
*Girdi:* katsayıları $\mathbb{F}_p$'de olan, dereceleri $d, e \ge 1$ olan $F$ ve $G$ formları; burada $de < p$'dir ve $[0 : 1 : 0]$ hiçbirinin üzerinde değildir. *Çıktı:* $R = \operatorname{Res}_y(F, G)$ için $R(x, 1)$ polinomu.

1. $a = 0, 1, \dots, de$ için $F(a, y, 1)$ ve $G(a, y, 1)$'in Sylvester matrisinin determinantını hesaplayın. Bu, $R(a, 1)$'dir.
2. Derecesi en çok $de$ olan ve bu değerleri alan polinomu döndürün.
:::

```go file=examples/G7/bezout/bezout.go region=resultant
values := make([]int, d*e+1)
for a := range values {
    values[a] = sylvester(f.column(a, d, p), g.column(a, e, p), p)
}
return interpolate(values, p)
```

$F$'deki $y^d$'nin ve $G$'deki $y^e$'nin katsayıları sabit olduğundan 1. adım doğrudur. Demek ki matrisin boyu bütün $a$'lar için aynıdır. $de < p$ olduğundan 2. adımda $de + 1$ tane $a$ sayısı $\mathbb{F}_p$'de farklıdır.

$R = 0$ ise eğrilerin ortak bir bileşeni vardır. Değilse her $a \in \mathbb{F}_p$ için $R(x, 1)$'i olabildiğince çok kez $x - a$'ya bölün. Bu, $R$'nin $[a : 1]$'deki mertebesini verir ve $[1 : 0]$'daki mertebe $de - \deg R(x, 1)$'dir. Geriye kalan çarpanın $\mathbb{F}_p$'de sıfırı yoktur ve bu çarpan $\mathbb{P}^2(\mathbb{F}_p)$'nin dışındaki ortak noktalara aittir.

@ex:bzt-ellipses için program $9(5x^2 - 4)^2$'nin katsayılarını döndürür. İki programı ayrıca $\mathbb{F}_{101}$ üzerinde, dereceleri en az $1$, en çok $4$ olan $100$ rastgele eğri çifti üzerinde test ettik. Kurallar, $\mathbb{P}^2(\mathbb{F}_{101})$'deki ortak noktalardaki sayıları verir. Resültant için, $\mathbb{P}^1(\mathbb{F}_{101})$'deki sıfırlarındaki mertebelerinin toplamı bu sayıların toplamıyla aynı olana dek koordinatları değiştirdik. Bu, $\mathbb{P}^2(\mathbb{F}_{101})$'in dışındaki hiçbir ortak nokta böyle bir sıfırın üzerinde olmadığında gerçekleşir. $R$'nin derecesi her durumda $de$ idi.

::: check chk:bzt-computing
1. $f = y^2 - x^2$ ve $g = y^2 - x^3$ için @alg:bzt-number algoritmasını izleyin.
2. $f = x + xy$ ve $g = x + x^2$ için onu izleyin. 7. adım olmasaydı ne olurdu?
3. $\mathbb{F}_{101}$ üzerinde iki koniğin resültantı $R(x, 1) = (x - 3)q(x)$'tir; burada $q$, $\mathbb{F}_{101}$ üzerinde indirgenemezdir ve derecesi $3$'tür. Koniklerin kaç ortak noktası vardır ve bunların kaçı $\mathbb{P}^2(\mathbb{F}_{101})$'dedir?
:::
