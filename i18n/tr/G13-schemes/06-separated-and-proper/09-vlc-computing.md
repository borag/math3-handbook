---
title: "Programla bir limit bulmak"
source: content/G13-schemes/06-separated-and-proper/09-vlc-computing.md
source_hash: "7c873862"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir seriler cismi üzerinde bir nokta

$\mathbb{P}^n$ için ölçüt, bir programın izleyebileceği bir kural verir. $k((t))$, formel Laurent serilerinin cismi, yani $k[[t]]$'nin kesirler cismi olsun. $\mathbb{P}^n(k((t)))$'nin bir noktası $n + 1$ seriyle verilir. @ex:vlc-projective-space gereğince $t = 0$'daki limiti tek bir bölme gerektirir, sonra $t = 0$ koyarız. Program için bileşenler Laurent polinomlarıdır, dolayısıyla sonlu sayıda terimleri vardır.

::: algorithm alg:vlc-limit (Bir noktanın t = 0'daki limiti)
*Girdi:* $k$ üzerinde, hepsi birden $0$ olmayan $f_0, \dots, f_n$ Laurent polinomları. *Çıktı:* $(f_0 : \dots : f_n)$'nin $t = 0$'da $\mathbb{P}^n(k)$'deki limiti.

1. $m$, bir $f_i$'de katsayısı sıfırdan farklı olan en küçük üs olsun.
2. $f_0, \dots, f_n$'deki $t^m$ katsayılarının vektörünü çıktı olarak verin.
:::

*Neden doğrudur.* $t^{-m}(f_0, \dots, f_n)$ vektörü $k((t))$ üzerinde aynı noktayı verir. Bileşenleri $k[[t]]$'dedir ve bunların en az birinin sabit terimi sıfırdan farklıdır. Demek ki unimodülerdir ve $k[[t]]$ üzerindeki kaldırmayı verir. Limit onun $t = 0$'daki değeridir.

```go file=examples/G13/limits/limits.go region=limit
// Limit returns the limit at t = 0 of the point (f[0] : ... : f[n]). Not all f[i] are 0.
func Limit(f []Laurent) []*big.Rat {
    m := math.MaxInt
    for _, g := range f {
        for e, c := range g {
            if c.Sign() != 0 {
                m = min(m, e)
            }
        }
    }
    p := make([]*big.Rat, len(f))
    for i, g := range f {
        p[i] = new(big.Rat)
        if c, ok := g[m]; ok {
            p[i].Set(c)
        }
    }
    return p
}
```

::: example ex:vlc-limit (Düzlemde bir eğri)
$(t : t^2 : t^3)$ noktası için $m = 1$ ve limit $(1 : 0 : 0)$'dır. $(t : t^2 : t^3) = (1 : t : t^2)$ olduğundan bunu elle görebiliriz. $t = \infty$'da $s = 1/t$ yazarız. Aynı nokta, en küçük üssü $-3$ olan $(s^{-1} : s^{-2} : s^{-3})$'tür ve limit $(0 : 0 : 1)$'dir.
:::

Girdinin bir bileşeni sonsuz sayıda terimi olan bir seriyse, program yalnızca onun sıfırdan farklı ilk terimine ihtiyaç duyar. Ama sonlu sayıda sıfır katsayıdan bir serinin $0$ olduğunu bilemez. Demek ki bütün seriler için bir program, girdinin bir parçası olarak mertebe için bir sınıra ihtiyaç duyar.

## Bütün asallar modülünde bir rasyonel nokta

$\mathbb{P}^n(\mathbb{Q})$'nun bir noktası ve bir $p$ asalı için değerleme $v_p$'dir ve $t$'nin yerini $p$ alır.

::: algorithm alg:vlc-reduce (Bir rasyonel noktanın indirgemesi)
*Girdi:* hepsi birden $0$ olmayan $a_0, \dots, a_n$ rasyonel sayıları ve bir $p$ asalı. *Çıktı:* $(a_0 : \dots : a_n)$'nin $\mathbb{P}^n(\mathbb{F}_p)$'deki indirgemesi.

1. $m$, $a_i \ne 0$ için $v_p(a_i)$ sayılarının en küçüğü olsun.
2. $a_i \ne 0$ ve $v_p(a_i) = m$ ise, $u$ ve $v$ $p$ ile aralarında asal tam sayılar olmak üzere, $a_i = p^m u/v$ yazın. Sonucun $i$'inci bileşeni $\mathbb{F}_p$'de $uv^{-1}$'dir.
3. Öteki bütün bileşenler $0$'dır.
:::

*Neden doğrudur.* $p^{-m}(a_0, \dots, a_n)$ vektörü $\mathbb{Z}_{(p)}$ üzerinde unimodülerdir, dolayısıyla kaldırmayı verir. $v_p(a_i) > m$ olan bileşenler $p$ modülünde $0$'dır.

```go file=examples/G13/limits/limits.go region=reduce
// Reduce returns the reduction modulo the prime p of the point (a[0] : ... : a[n]). Not all a[i] are 0.
func Reduce(a []*big.Rat, p *big.Int) []*big.Int {
    m := math.MaxInt
    for _, x := range a {
        if x.Sign() != 0 {
            m = min(m, Order(x, p))
        }
    }
    r := make([]*big.Int, len(a))
    for i, x := range a {
        r[i] = new(big.Int)
        if x.Sign() != 0 && Order(x, p) == m {
            u, v := unit(x.Num(), p), unit(x.Denom(), p)
            r[i].Mul(u, v.ModInverse(v, p)).Mod(r[i], p)
        }
    }
    return r
}
```

::: example ex:vlc-reduce (Tek bir nokta, iki yöntem)
$P = (2/3 : 4/5)$ olsun. *Değerlemelerle.* Bileşenlerin $2$'deki değerleri $1$ ve $2$'dir. Demek ki $m = 1$'dir ve $P$, $2$ modülünde $(1 : 0)$ olur. $3$'teki değerler $-1$ ve $0$, indirgeme ise $(1 : 0)$'dır. $5$'teki değerler $0$ ve $-1$, indirgeme ise $(0 : 1)$'dir. $7$'de ikisi de $0$'dır. $\mathbb{F}_7$'de $3^{-1} = 5$ ve $5^{-1} = 3$'tür, dolayısıyla bileşenler $10 = 3$ ve $12 = 5$'tir.

*Ortak bir paydayla.* $15$ ile çarpın ve $2$'ye bölün. Bu, $P = (5 : 6)$'yı verir ve bu vektörü her asal modülünde indirgeriz:

| $p$ | $2$ | $3$ | $5$ | $7$ | $11$ | $13$ |
|---|---|---|---|---|---|---|
| $(5 : 6)$ | $(1 : 0)$ | $(2 : 0)$ | $(0 : 1)$ | $(5 : 6)$ | $(5 : 6)$ | $(5 : 6)$ |
| $u = b/a$ | $0$ | $0$ | $\infty$ | $4$ | $10$ | $9$ |

$7$ modülünde birinci yöntem $5/3 = 5 \cdot 5 = 4$'ü, yani aynı değeri verir. Bunlar @fig:vlc-reduction içindeki işaretli noktalardır.
:::

İkinci yöntem bütün asalları bir kerede ele alır, çünkü $\mathbb{Z}$ bir esas ideal bölgesidir. Esas olmayan idealleri olan bir Dedekind bölgesinde, bütün asallarda unimodüler olan ortak bir vektör bulunmayabilir. Birinci yöntem, her seferinde bir asalla, yine işler ve @prop:vlc-dedekind sonuçların birbirine uyduğunu söyler.

Paketin testleri yöntemleri rastgele noktalarda karşılaştırır. Limitin koordinatlara bağlı olmadığını da kontrol ederler. $M(t)$, $k[t]$ üzerinde, $M(0)$ değeri tersinir olan bir matris ve $f$ Laurent polinomlarının bir vektörü olsun. O zaman $M(t)f$'nin limiti $M(0)$ çarpı $f$'nin limitidir, çünkü $M(t)$, $k[[t]]$ üzerinde $\mathbb{P}^n$'nin bir otomorfizmasıdır.

::: check chk:vlc-computing
1. $(t + t^2 : 3t : t^{4})$'ün $t = 0$'daki ve $t = \infty$'daki limitlerini bulun.
2. $(1/2 : 1/3 : 1/4)$'ü iki yöntemle de $2$ modülünde ve $3$ modülünde indirgeyin.
3. $k[t]$ üzerinde $\det M \ne 0$ olan bir $M(t)$ matrisi ve bir $f$ noktası verin; $M(t)f$'nin limiti $M(0)$ çarpı $f$'nin limiti olmasın.
4. $A = \mathbb{Z}[\sqrt{-5}]$ olsun. $A^2$'de $(2 : 1 + \sqrt{-5})$ noktasını veren hiçbir vektörün unimodüler olmadığını gösterin.
:::
