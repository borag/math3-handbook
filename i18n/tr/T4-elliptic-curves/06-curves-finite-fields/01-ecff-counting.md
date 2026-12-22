---
title: Nokta sayımı
source: content/T4-elliptic-curves/06-curves-finite-fields/01-ecff-counting.md
source_hash: "9e27c6a0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde $q = p^k$, bir $p$ asalının kuvvetidir ve $E$, $\mathbb{F}_q$ üzerinde bir eliptik eğridir (@def:glaw-elliptic-curve). $E(\mathbb{F}_q)$ grubu sonludur. Her $x \in \mathbb{F}_q$ en çok iki nokta verir, bu yüzden $\#E(\mathbb{F}_q) \le 2q + 1$ olur. Bu kısım, bir asal cisim üzerindeki noktaları sayar.

## Legendre sembolüyle sayım

$p$ tek sayı olan bir asal ve $a$ bir tam sayı olsun. Legendre sembolünü $\left(\frac{a}{p}\right)$ ile yazın (@def:qres-legendre). $p \mid a$ ise sembol $0$'dır. Değilse, $a$ mod $p$ bir kare ise $1$, kare değilse $-1$'dir. Sıfırdan farklı bir $a$ karesinin tam olarak iki karekökü vardır.

::: proposition prop:ecff-legendre-count (Legendre sembolüyle sayım)
$p$ tek sayı olan bir asal ve $E$, $\mathbb{F}_p$ üzerinde $[a_1, a_2, a_3, a_4, a_6]$ denklemiyle verilen bir eliptik eğri olsun. $f(x) = 4x^3 + b_2x^2 + 2b_4x + b_6$ olsun; burada $b_2, b_4, b_6$ değerleri @def:glaw-discriminant içindeki gibidir. O zaman
$$ \#E(\mathbb{F}_p) = p + 1 + \sum_{x \in \mathbb{F}_p} \left(\frac{f(x)}{p}\right) . $$ {#eq:ecff-legendre-count}
$y^2 = x^3 + ax + b$ için toplam, $\left(\frac{x^3 + ax + b}{p}\right)$ değerlerinin toplamıdır.
:::

::: proof
Denklemi 4 ile çarpın ve sol tarafı tam kareye tamamlayın. @def:glaw-discriminant içindeki $b_2 = a_1^2 + 4a_2$, $b_4 = 2a_4 + a_1a_3$ ve $b_6 = a_3^2 + 4a_6$ ile denklem şu olur:
$$ (2y + a_1x + a_3)^2 = 4x^3 + b_2x^2 + 2b_4x + b_6 = f(x) . $$
2 tersinir olduğu için, sabit tutulan her $x$ için $y \mapsto 2y + a_1x + a_3$, $\mathbb{F}_p$'nin birebir örten bir dönüşümüdür. Dolayısıyla birinci koordinatı $x$ olan afin noktaların sayısı, $Y^2 = f(x)$ denkleminin $Y$ çözümlerinin sayısına eşittir. $f(x)$ sıfırdan farklı bir kare ise iki, $f(x) = 0$ ise bir, aksi hâlde hiç çözüm yoktur. Her durumda sayı $1 + \left(\frac{f(x)}{p}\right)$'dir. $x$'in $p$ değeri üzerinden toplayıp $O$'yu eklemek @eq:ecff-legendre-count eşitliğini verir. $y^2 = x^3 + ax + b$ için $f = 4(x^3 + ax + b)$ ve $\left(\frac{4}{p}\right) = 1$'dir (@prop:qres-multiplicative).
:::

$\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ için, $x^3 + x + 1$ ifadesinin $x = 0, 1, 2, 3, 4$ noktalarındaki değerleri @ex:glaw-f5-points içindeki gibi $1, 3, 1, 1, 4$'tür. 5 modunda kareler $1$ ve $4$'tür, bu yüzden semboller $1, -1, 1, 1, 1$ olur. Toplam 3'tür ve $\#E(\mathbb{F}_5) = 6 + 3 = 9$ bulunur.

$\left(\frac{f(x)}{p}\right)$ sembolü kabaca rastgele bir işaret gibi davranır. Bu yüzden toplam $p$'ye göre küçük olmalı ve $\#E(\mathbb{F}_p)$ sayısı $p + 1$'e yakın olmalıdır. Bölümün geri kalanı bu hatayı ölçer.

$\mathbb{F}_q$ üzerindeki bir $E$ eliptik eğrisi için hata $a = q + 1 - \#E(\mathbb{F}_q)$'dur. Katsayıları tam sayı olan bir eğri ve iyi indirgemeli (@def:tors-good-reduction) bir $p$ asalı için $a_p = p + 1 - \#\tilde{E}(\mathbb{F}_p)$ yazarız. @eq:ecff-legendre-count gereğince tek sayı olan $p$ için $a_p = -\sum_x \left(\frac{f(x)}{p}\right)$ olur. @sec:ecff-frobenius kısmı $a$'ya uygun adını, yani Frobenius izini verir.

## İki tablo

$y^2 = x^3 - x$ ve $y^2 = x^3 + 1$ eğrilerini alın. Diskriminantları $64$ ve $-432$'dir. Bu yüzden birincisi tek sayı olan $p$ için, ikincisi $p \ge 5$ için $\mathbb{F}_p$ üzerinde bir eliptik eğridir. Tablo, $p \le 23$ için $\#E(\mathbb{F}_p)$ ve $a_p$ değerlerini listeler.

| $p$ | 3 | 5 | 7 | 11 | 13 | 17 | 19 | 23 |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| $x^3 - x$ için $\#E(\mathbb{F}_p)$ | 4 | 8 | 8 | 12 | 8 | 16 | 20 | 24 |
| $x^3 - x$ için $a_p$ | 0 | $-2$ | 0 | 0 | 6 | 2 | 0 | 0 |
| $x^3 + 1$ için $\#E(\mathbb{F}_p)$ | | 6 | 12 | 12 | 12 | 18 | 12 | 24 |
| $x^3 + 1$ için $a_p$ | | 0 | $-4$ | 0 | 2 | 0 | 8 | 0 |

İki örüntü göze çarpar. $y^2 = x^3 - x$ için sayım, $p \equiv 3 \pmod 4$ olan $p = 3, 7, 11, 19, 23$ asallarında $p + 1$'dir. $y^2 = x^3 + 1$ için sayım, $p \equiv 2 \pmod 3$ olan $p = 5, 11, 17, 23$ asallarında $p + 1$'dir. @sec:ecff-supersingular kısmı her iki örüntüyü de ispatlar. Öteki asallarda hata hiç büyük değildir: $p \le 23$ iken $|a_p| \le 8$'dir. Hasse sınırı $|a_p| \le 2\sqrt{p}$, $|a_{19}| \le 8.7$'ye izin verir ve $a_{19} = 8$ buna yaklaşır.

Bu değerler, $\mathbb{Q}$ üzerindeki eğrilerin indirgemelerinin nokta sayılarını da verir. $y^2 = x^3 + 1$ için @ex:tors-x3-plus-1-reduction, tablodaki gibi $p = 5$'te 6 nokta ve $p = 7$'de 12 nokta bulmuştu.

## Algoritma

::: algorithm alg:ecff-count (Legendre sembolüyle nokta sayımı)
Girdi: tek sayı olan bir $p$ asalı ve $a_1, a_2, a_3, a_4, a_6$ tam sayıları.
1. $b_2$, $b_4$, $b_6$ değerlerini ve $f(x) = 4x^3 + b_2x^2 + 2b_4x + b_6$ polinomunun katsayılarını mod $p$ hesaplayın
2. $n \gets p + 1$
3. $x = 0, 1, \dots, p - 1$ için:
4. | $n \gets n + \left(\frac{f(x)}{p}\right)$, Euler ölçütüyle
5. $n$ değerini döndürün
:::

Her sembol, @thm:qres-euler-criterion gereğince mod $p$ bir kuvvet hesabına mal olur. Bu yüzden algoritma $O(p \log p)$ çarpma yapar. Bu, yaklaşık $10^7$'ye kadarki $p$ değerleri için yeterlidir. @sec:ecff-structure bir noktanın mertebesini çok daha hızlı bulur. René Schoof 1985'te çalışma süresi $\log p$ cinsinden polinom olan bir algoritma buldu, biz bunu ele almıyoruz.

```go file=examples/T4/ecfp/count.go region=count
// Count is #E(F_p) for a prime p. For odd p, completing the square gives
// (2y + a1 x + a3)^2 = 4x^3 + b2 x^2 + 2 b4 x + b6, so each x adds
// 1 + (f(x)/p) points and #E(F_p) = p + 1 + sum of (f(x)/p). For p = 2 it
// tries the four pairs (x, y).
func (c Curve) Count(p int64) int64 {
    if p == 2 {
        return c.countSmall(p)
    }
    c2, c1, c0 := c.cubic(p)
    n := p + 1
    for x := range p {
        f := mod(((4*x+c2)*x%p+c1)*x+c0, p) // Horner: 4x^3 + c2 x^2 + c1 x + c0
        n += int64(qres.Legendre(uint64(f), uint64(p)))
    }
    return n
}
```

Birçok asal için aynı anda hesap yapmak üzere `Traces`, sembolün yerine mod $p$ karelerin bir tablosunu kullanır. Bölüm 12'nin kondüktörü 37 olan eğri dediği $y^2 + y = x^3 - x$ eğrisi için $a_2 = -2$, $a_3 = -3$, $a_5 = -2$, $a_7 = -1$ ve $a_{11} = -5$'tir. Diskriminantı 37'dir, yani kötü asal yalnızca 37'dir. @fig:ecff-counts, $10^4$'ten küçük iyi asallar için $a_p/(2\sqrt{p})$ değerlerini çizer. Her değer $[-1, 1]$ aralığındadır ve bu, Hasse sınırıdır.

::: figure fig:ecff-counts {fig=t4-ecff-counts width=0.9}
$y^2 + y = x^3 - x$ için $a_p/(2\sqrt{p})$ oranı. 37 dışındaki, $10^4$'ten küçük 1228 asalın her biri için bir nokta var. Bütün noktalar $-1$ ve $1$ düzeylerindeki doğruların arasında kalır.
:::

::: check chk:ecff-counting
1. $\mathbb{F}_5$ üzerinde $y^2 = x^3 + 2$ eğrisinin noktalarını @eq:ecff-legendre-count ile sayın.
2. @prop:ecff-legendre-count ispatı $p = 2$ için neden geçersizdir?
3. Tablodan $y^2 = x^3 - x$ için $a_5$ değerini bulun ve $2\sqrt{5}$ sınırıyla kontrol edin.
:::
