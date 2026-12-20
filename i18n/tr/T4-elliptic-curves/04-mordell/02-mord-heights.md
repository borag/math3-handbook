---
title: $\mathbb{Q}$ ve $E(\mathbb{Q})$ üzerinde yükseklikler
source: content/T4-elliptic-curves/04-mordell/02-mord-heights.md
source_hash: "159ebabb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yükseklik, bir sayıyı yazmak için kaç rakam gerektiğini ölçer. Rasyonel sayılar için ölçü, payın ve paydanın büyük olanıdır.

::: definition def:mord-height (Rasyonel sayının yüksekliği)
Bir $x \neq 0$ rasyonel sayısını $q > 0$ olmak üzere en sade biçimde $p/q$ olarak yazın ve $0 = 0/1$ yazın. $x$'in yüksekliği şudur:
$$ H(x) = \max(|p|, q) , $$
logaritmik yüksekliği ise $h(x) = \log H(x)$'tir.
:::

Böylece $H(3) = 3$, $H(-\tfrac{22}{7}) = 22$ ve $H(\tfrac{999}{1000}) = 1000$ olur: yükseklik, $x$'in bir gerçek sayı olarak büyüklüğünü dikkate almaz. $H(x) \geq 1$ olduğundan $h(x) \geq 0$ olur.

::: proposition prop:mord-finite-height (Yüksekliği sınırlı sonlu sayıda rasyonel sayı)
Her $M \geq 1$ gerçek sayısı için, $H(x) \leq M$ olan en çok $(2M + 1)M$ tane $x$ rasyonel sayısı vardır. Özel olarak, her $B$ gerçek sayısı için $\{x \in \mathbb{Q} : h(x) \leq B\}$ kümesi sonludur.
:::

::: proof
En sade biçimi $x = p/q$ olan bir sayı için $H(x) \leq M$ ise, $p$ sayısı $[-M, M]$ aralığındaki $2\lfloor M \rfloor + 1$ tam sayıdan biridir ve $q$ sayısı $[1, M]$ aralığındaki $\lfloor M \rfloor$ tam sayıdan biridir. Farklı $x$ sayıları farklı $(p, q)$ ikilileri verir. İkinci iddia için $M = e^B$ alın.
:::

Bu sınır kabadır; kesin sayımlar daha küçüktür. Yüksekliği en çok 1 olan üç rasyonel sayı vardır: $-1$, $0$ ve $1$. Yüksekliği en çok 2 olan yedi, yüksekliği en çok 10 olan 127 rasyonel sayı vardır (@fig:mord-rationals).

::: figure fig:mord-rationals {fig=t4-mord-rationals width=0.95}
$[-10, 10]$ aralığında yüksekliği en çok 10 olan 127 rasyonel sayı. Küçük yüksekliklere daha uzun çizgiler karşılık gelir. Sayılar, paydası küçük olan küçük kesirlerin yakınında yoğunlaşır ve $\pm 10$'a doğru seyrekleşir. Sınırlı her yükseklik sonlu bir küme verir.
:::

## Bir noktanın naif yüksekliği

$O$ dışındaki bir $E(\mathbb{Q})$ noktasının $x$-koordinatı rasyoneldir. Bu koordinatın yüksekliği, $E(\mathbb{Q})$ üzerindeki ilk yüksekliktir.

::: definition def:mord-naive-height (Naif yükseklik)
$E$, bir Weierstrass denklemiyle verilen $\mathbb{Q}$ üzerinde bir eliptik eğri olsun. Bir $P \in E(\mathbb{Q})$ noktasının **naif yükseklik**i (naive height) şudur:
$$ h(P) = h(x(P)) = \log H(x(P)) \quad \text{şu koşulda: } P \neq O , \qquad h(O) = 0 . $$
:::

Naif yükseklik, izomorfizma farkı dışında yalnızca eğriye değil, denkleme de bağlıdır. @sec:mord-height-lemmas kısmı, izin verilebilir bir değişken dönüşümünün onu sınırlı bir miktar kaydırdığını gösterir. Her noktada $h(P) \geq 0$ olur.

@sec:mord-statement kısmındaki planın ilk özelliği @prop:mord-finite-height önermesinden çıkar. Her $x$ en çok iki $(x, y)$ noktası verir, çünkü $y$ kuadratik bir denklemin çözümüdür. Dolayısıyla her $B$ için $h(P) \leq B$ olan noktalar kümesi sonludur ve en çok $2(2e^B + 1)e^B + 1$ elemanı vardır.

::: example ex:mord-37a-heights (Kondüktörü 37 olan eğri üzerinde katların yükseklikleri)
$y^2 + y = x^3 - x$ eğrisi üzerinde $P = (0, 0)$ alın. $n \leq 12$ için $nP$ katlarının $x$-koordinatları ve naif yükseklikleri şöyledir. Logaritmalar dört basamağa yuvarlanmıştır.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| $x(nP)$ | 0 | 1 | $-1$ | 2 | $\tfrac14$ | 6 | $-\tfrac59$ | $\tfrac{21}{25}$ | $-\tfrac{20}{49}$ | $\tfrac{161}{16}$ | $\tfrac{116}{529}$ | $\tfrac{1357}{841}$ |
| $H$ | 1 | 1 | 1 | 2 | 4 | 6 | 9 | 25 | 49 | 161 | 529 | 1357 |
| $h(nP)$ | 0 | 0 | 0 | 0.6931 | 1.3863 | 1.7918 | 2.1972 | 3.2189 | 3.8918 | 5.0814 | 6.2710 | 7.2130 |

Böylece $h(5P) = \log 4$ olur. Aşağıdaki paketin test ettiği değer budur.
:::

Yükseklikler $n^2$'nin bir katı gibi büyür: $h(13P) = 8.2271$ ve $h(20P) = 20.3433$ iken $0.0511 \cdot 20^2 = 20.44$ olur (@fig:mord-height-growth). Nedeni, $x(2P)$ değerinin $x(P)$ cinsinden dereceleri 4 ve 3 olan iki polinomun oranı olmasıdır. $x(P)$'nin payı ve paydası cinsinden bunlar dördüncü dereceden iki ikili form olur, dolayısıyla ikiye katlama $h$ değerini yaklaşık 4 ile çarpar.

::: figure fig:mord-height-growth {fig=t4-mord-height-growth width=0.85}
$y^2 + y = x^3 - x$ üzerinde $P = (0, 0)$ ve $1 \le n \le 20$ için $h(nP)$ naif yükseklikleri ve @sec:mord-canonical kısmındaki $0.0511\,n^2$ parabolü. Noktalar parabolün çevresinde sınırlı bir miktarda dağılır.
:::

## Naif yüksekliklerin hesaplanması

`examples/T4/height` paketi yükseklikleri kesin tam sayılarla hesaplar. Noktaları ve toplamları Bölüm 2'deki `ellcurve` paketinden alır ve kendi başına eğri aritmetiği yapmaz.

::: algorithm alg:mord-naive (Bir noktanın naif yüksekliği)
Girdi: $\mathbb{Q}$ üzerinde bir $E$ eliptik eğrisi ve bir $P \in E(\mathbb{Q})$ noktası.
1. $P = O$ ise: 0 döndürün
2. $x(P)$'yi $q > 0$ olmak üzere en sade biçimde $p/q$ olarak yazın
3. $\log \max(|p|, q)$ değerini döndürün
:::

Büyük bir tam sayının logaritması, ilk 60 bitinden ve bit uzunluğundan alınır, çünkü bir kayan noktalı sayı binlerce bitlik bir tam sayıyı tutamaz.

```go file=examples/T4/height/height.go region=naive
// Height is h(r) = log max(|p|, q) for r = p/q in lowest terms, q > 0.
func Height(r *big.Rat) float64 {
    p, q := new(big.Int).Abs(r.Num()), r.Denom() // big.Rat keeps p/q reduced
    if p.Cmp(q) > 0 {
        return LogAbs(p)
    }
    return LogAbs(q)
}

// Naive is the naive height h(P) = h(x(P)), with h(O) = 0.
func Naive(P ellcurve.Point[*big.Rat]) float64 {
    if P.Inf {
        return 0
    }
    return Height(P.X)
}
```

::: check chk:mord-heights
1. $H(\tfrac52)$ ve $H(-\tfrac{10}{4})$ kaçtır?
2. Hangi rasyonel sayıların yüksekliği 1'dir?
3. @ex:mord-37a-heights örneğindeki $nP$ katlarından hangilerinin naif yüksekliği 0'dır ve bu neden planın ilk özelliğiyle çelişmez?
:::
