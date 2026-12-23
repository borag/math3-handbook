---
title: "Üstel toplamların hesaplanması"
source: content/T3-analytic-number-theory/09-exponential-sums/09-anex-computing.md
source_hash: "056306b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir milyon tane $e(n^2\alpha)$ teriminin toplamının kaç basamağı doğrudur?

## İki hata

Bir `float64` sayısının 53 ikilik basamağı vardır. $n = 10^6$ için $n^2\alpha$ sayısı yaklaşık $10^{12}$'dir, dolayısıyla tam kısım için 40 basamak kullanılır ve faz için yalnızca 13 basamak kalır. Bu yüzden yuvarlamadan önce 1 modülünde indirgeriz. 1 modülünde $\alpha$'yı, $\frac{A}{2^{64}} \le \alpha < \frac{A + 1}{2^{64}}$ olan bir $A$ tam sayısı olarak saklarız. İşaretsiz 64 bitlik tam sayıların çarpımı $2^{64}$ modülünde hesaplanır ve bu, 1 modülünde indirgemedir. Demek ki $n^2 A$'nın tek hatası, $A$'nın hatasının $n^2$ katıdır. Bu en çok $n^2 \cdot 2^{-64}$'tür ve $n \le 10^6$ için $6 \cdot 10^{-8}$'den küçüktür. $p \le 10^6$ asalları için $p\alpha$'nın hatası $6 \cdot 10^{-14}$'ten küçüktür.

İkinci hata toplamalardan gelir. Her toplama, kısmi toplamın son basamağındaki birimin yarısını kaybedebilir. Program, kaybolan parçayı saklar ve sonunda ekler.

```go file=examples/T3/exponential/sums.go region=sum
func twoSum(a, b, lost float64) (sum, newLost float64) {
    sum = a + b
    if math.Abs(a) >= math.Abs(b) {
        return sum, lost + ((a - sum) + b)
    }
    return sum, lost + ((b - sum) + a)
}
```

::: algorithm alg:anex-prime-sum (Asallar üzerinden bir toplam)
**Girdi:** bir $N \ge 2$ tam sayısı ve $A = \lfloor 2^{64} \{\alpha\} \rfloor$.

1. $N$'ye kadar tam sayılar üzerinde bloklar hâlinde bir elek çalıştırın.
2. Her $p$ asalı için $2^{64}$ modülünde $B = pA$'yı hesaplayın ve $y = B \, 2^{-64}$ alın; $y \ge \frac12$ ise $y - 1$ alın.
3. $\log p \cdot (\cos 2\pi y + i \sin 2\pi y)$'yi toplama ekleyin ve kaybolan parçayı saklayın.

**Çıktı:** $p \le N$ için $\log p \; e(p\alpha)$'nın toplamı.
:::

```go file=examples/T3/exponential/sums.go region=prime-sum
// PrimeSum returns the sum of log p * e(p a) over the primes p <= N.
func PrimeSum(N int, a Angle) complex128 {
    var s Sum
    arith.Blocks(N, 1<<16, func(b *arith.Block) {
        for i := range b.Mu {
            if n := b.Lo + i; b.Omega[i] == 1 && b.Mu[i] == -1 { // n is a prime
                s.Add(complex(b.Lambda[i], 0) * (Angle(n) * a).E())
            }
        }
    })
    return s.Value()
}
```

`arith.Blocks` fonksiyonu Bölüm 1'dendir.

## İyi kesirler

Teoremler, $\alpha$'ya yakın ve $q$'su iyi bir aralıkta olan bir $\frac aq$ kesrine gerek duyar. $2^{64}$ ve $A$ için Öklid algoritması $\frac{A}{2^{64}}$'ün yakınsayanlarını verir. $q < 2^{21}$ için bunlar $|\alpha - \frac aq| \le \frac{1}{q^2}$'yi sağlar. $\sqrt2$ için paydalar $1, 2, 5, 12, 29, 70, 169, 408, 985, \dots$'tir. Listede büyük bir boşluk varsa iyi bir $q$'su olmayan $N$'ler vardır.

## Vaughan özdeşliğindeki uzunluklar

$\alpha = \frac{\sqrt5 - 1}{2}$ ve $N = 10^6$ için @alg:anex-vaughan-split algoritmasındaki dört toplamın büyüklükleri aşağıdadır. Toplamlarının büyüklüğü 2855.5'tir.

| $U = V$ | birinci | ikinci | üçüncü | dördüncü |
| --- | --- | --- | --- | --- |
| 30 | 3.6 | 89.3 | 552.8 | 3302.3 |
| 100 | 13.2 | 554.2 | 1991.5 | 1120.9 |
| 251 | 36.8 | 771.9 | 1447.7 | 1616.5 |
| 1000 | 63.3 | 3778.9 | 4120.4 | 0.0 |

Burada $251 = \lfloor N^{2/5} \rfloor$, @thm:anex-vinogradov ispatındaki seçimdir. $U = V = 1000$ için II. tip toplam boştur, çünkü $mk > UV = N$'dir. O zaman iki I. tip toplam daha uzundur ve her biri tüm toplamdan büyüktür.

::: check chk:anex-computing
1. $n = 10^8$ için $n^2 A$'nın hatası ne kadar büyüktür? Yöntem hâlâ yeterince iyi midir?
2. @alg:anex-vaughan-split için bir program, asallar üzerinden toplam bilinmeden neden test edilebilir?
:::
