---
title: Kütleyi kaybetmenin üç yolu
source: content/N6-measure/06-convergence-theorems/01-mct-escape.md
source_hash: "095d98e0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde $(X, \mathcal{A}, \mu)$ bir ölçü uzayıdır ve $\mathbb{R}$ ya da $[0, \infty)$ üzerinde ölçü, Lebesgue ölçüsü $m$'dir. Ölçü açık olduğunda $\int f \, d\mu$ yerine $\int f$ yazarız.

## Üç dizi

@fig:mct-opening içindeki üç diziyi yeniden alın:
$$ s_n = \mathbf{1}_{[n, n + 1]}, \qquad t_n = n \mathbf{1}_{(0, 1/n)}, \qquad w_n = \tfrac1n \mathbf{1}_{[0, n]} \qquad (n \ge 1). $$
Her birinin integrali $1$'dir: genişliği $1$ ve yüksekliği $1$ olan, genişliği $\frac1n$ ve yüksekliği $n$ olan, genişliği $n$ ve yüksekliği $\frac1n$ olan birer dikdörtgen. Her biri, her $x \ge 0$ noktasında $0$'a yakınsar:

- $n > x$ olur olmaz $s_n(x) = 0$ olur;
- $t_n(0) = 0$ ve $x > 0$ için $\frac1n \le x$ olur olmaz $t_n(x) = 0$ olur;
- $0 \le w_n(x) \le \frac1n$.

Demek ki bunların her biri için $\int \lim_n f_n = 0$ ama $\lim_n \int f_n = 1$ olur. Kütle üç farklı yönde sonsuza gider. Tümsek sağa doğru kaçar, iğne yukarı doğru çıkar, plato ise o kadar ince yayılır ki hiçbir nokta ondan pay almaz. Üçüncü dizi üstelik düzgün yakınsar, çünkü $\sup w_n = \frac1n$. Yani $[a, b]$ üzerinde Riemann integrali için yeterli olan düzgün yakınsaklık (@prop:nsp-integral-limit), ölçüsü sonsuz bir küme üzerinde yeterli değildir.

## Zarflar

Her $n$ için $|f_n| \le g$ ise $g$ fonksiyonu $(f_n)$ dizisinin bir zarfıdır. En küçük zarf $\sup_n |f_n|$'dir. Bir zarf integrallenebilirse en küçüğü de integrallenebilirdir ve @sec:mct-dominated, bu durumda hiç kütle kaybedilemeyeceğini gösterir. Sonraki örnekteki üç zarf integrallenebilir değildir ve @sec:mct-dominated kısmındaki @fig:mct-no-envelope üçüncüsünü çizer.

::: example ex:mct-envelopes
1. Tümsekler $[0, \infty)$ aralığını örter, bu yüzden $[0, \infty)$ üzerinde $\sup_n s_n = 1$ olur ve integrali $\infty$'dur.
2. $x \in (\frac{1}{k + 1}, \frac1k)$ için $n \le k$ iken $t_n(x) = n$, $n > k$ iken $t_n(x) = 0$ olur. Böylece orada $\sup_n t_n = k$ olur ve
$$ \int_{1/(K + 1)}^{1} \sup_n t_n \, dm = \sum_{k=1}^{K} k \Big(\frac1k - \frac1{k + 1}\Big) = \sum_{k=1}^{K} \frac{1}{k + 1}. $$
3. $x \in (k - 1, k]$ için $n \ge k$ iken $w_n(x) = \frac1n$, $n < k$ iken $0$ olur. Böylece orada $\sup_n w_n = \frac1k$ olur ve
$$ \int_0^K \sup_n w_n \, dm = \sum_{k=1}^{K} \frac1k. $$
:::

Madde 2 ve 3'teki integraller harmonik serinin kısmi toplamlarıdır, bu yüzden $K \to \infty$ iken sonsuza ıraksarlar. Her dizinin en küçük zarfının integrali $\infty$'dur.

::: algorithm alg:mct-escape (Üç dizinin zarf integralleri)
1. girdi: bir $K$ kesme düzeyi
2. $A = 0$ ve $B = 0$ olsun
3. $k = 1, 2, \dots, K$ için:
4. | $A = A + \frac1k$ olsun (platoların $(k - 1, k]$ üzerindeki zarfı)
5. | $B = B + k \big(\frac1k - \frac1{k + 1}\big)$ olsun (iğnelerin $(\frac1{k + 1}, \frac1k)$ üzerindeki zarfı)
6. $K$, $A$ ve $B$'yi döndürün: tümseklerin $[0, K]$ üzerindeki, platoların $[0, K]$ üzerindeki ve iğnelerin $(\frac1{K + 1}, 1]$ üzerindeki zarf integralleri
:::

Adım 3 ile 5 arası, Go paketinin tam kesirlerle çalışan şu satırlarıdır.

```go file=examples/N6/limits/limits.go region=escape
spread, spike = new(big.Rat), new(big.Rat)
for j := int64(1); j <= int64(k); j++ {
    spread.Add(spread, big.NewRat(1, j))
    width := new(big.Rat).Sub(big.NewRat(1, j), big.NewRat(1, j+1))
    spike.Add(spike, width.Mul(width, big.NewRat(j, 1)))
}
```

$K = 4$ için $4$, $\frac{25}{12}$ ve $\frac{77}{60}$ değerlerini döndürür. $K = 1000$ için son ikisi yaklaşık $7.49$ ve $6.49$ olur. $\ln K$ gibi, yavaş ama sınırsız büyürler.

## Teoremlerin neleri dışladığı

Bu bölümün her teoremi, üç kaçıştan bazılarını yasaklar. Son satır, @sec:mct-uniform-integrability kısmında tanımlanan düzgün integrallenebilirliği kullanır.

| Teorem | Varsayım | Tümsek | İğne | Plato |
| --- | --- | --- | --- | --- |
| Monoton yakınsaklık | $0 \le f_1 \le f_2 \le \cdots$ | artan değil | artan değil | artan değil |
| Baskın yakınsaklık | integrallenebilir bir zarf | zarf integrallenebilir değil | zarf integrallenebilir değil | zarf integrallenebilir değil |
| Vitali | düzgün integrallenebilir, $\mu(X) < \infty$ | $\mu(X) = \infty$ | düzgün integrallenebilir değil | $\mu(X) = \infty$ |

Fatou lemması üçüne de izin verir. Kütlenin limitte kaybedilebileceğini ama asla yaratılamayacağını söyler.

::: check chk:mct-escape
1. $[0, \infty)$ üzerinde $f_n = \mathbf{1}_{[n, 2n]}$ için $\int \lim_n f_n$ ve $\lim_n \int f_n$ değerlerini bulun ve en küçük zarfı bulun.
2. $t_n = n \mathbf{1}_{(0, 1/n)}$ dizisi $(0, 1]$ üzerinde düzgün yakınsar mı?
3. $f_n = n^2 \mathbf{1}_{(0, 1/n)}$ olsun. $\lim_n \int f_n$ değerini bulun. Kütle hangi yöne gider?
:::
