---
title: Yoğunlukların, yüklerin ve enerjilerin hesaplanması
source: content/N20-geometric-measure-theory/05-densities-marstrand/09-mdns-computing.md
source_hash: "75379860"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Rasyonel bir noktada bölüm

$D$, $b$ tabanında $q \ge 2$ basamaktan oluşan bir küme olsun. $\nu$ de $[0, 1]$ içinde, basamakları $D$'den olan bir açılımı bulunan sayıların kümesinin doğal ölçüsü olsun. $\nu$'nün nokta kütlesi olmadığı için bir yuvarın kütlesi $F(x + r) - F(x - r)$ olur; burada $F(t) = \nu([0, t])$ ile tanımlıdır. $t \in [0, 1)$ sayısının ilk basamağı $a$ ve kalanı $t' = bt - a$ ise şu geçerlidir:
$$ F(t) = \frac{\# \{ d \in D : d < a \}}{q} + \begin{cases} \frac1q F(t') & \text{eğer } a \in D , \\ 0 & \text{eğer } a \notin D . \end{cases} $$ {#eq:mdns-digit-rule}
Paydası $N$ olan rasyonel bir $t$ için kalanların paydası da aynıdır. Bu yüzden en çok $N$ tane kalan vardır ve bunlardan biri tekrar eder.

::: algorithm alg:mdns-density (Bir yuvarın kütlesi, kesin olarak)
Girdi: $b$, $D$ ve rasyonel $x$ ile $r > 0$ sayıları. Çıktı: kesin $\nu(\overline{B}(x, r))$ kütlesi ve $s = \log q/\log b$ olmak üzere $(2r)^s$ ile bölümü.
1. $t = x + r$ ve $t = x - r$ için 2 ile 4 arasındaki adımları (2 ve 4 dâhil) uygulayın. $t \le 0$ için $F(t) = 0$, $t \ge 1$ için $F(t) = 1$ alın.
2. @eq:mdns-digit-rule eşitliğini tekrar tekrar uygulayın. İlk terimlerin $\Sigma$ toplamını ve $k$ basamaktan sonraki $w = q^{-k}$ ağırlığını tutun, her kalan için ikisini de saklayın.
3. Bir basamak $D$'de değilse $\Sigma$'yı döndürün.
4. Bir $t'$ kalanı, eski $\Sigma_1, w_1$ değerleri ve yeni $\Sigma_2, w_2$ değerleriyle yeniden ortaya çıkarsa $\Sigma_1 + w_1 F(t') = \Sigma_2 + w_2 F(t')$ olur. Bu denklemi $F(t')$ için çözün ve $\Sigma_1 + w_1 F(t')$ değerini döndürün.
5. İki değeri birbirinden çıkarın ve $(2r)^s$ ile bölün.
:::

Örneğin $\frac14$ sayısının kalanları $\frac14, \frac34, \frac14$ olur. Denklem $F(\frac14) = \frac14 + \frac14 F(\frac14)$ biçimindedir, dolayısıyla $F(\frac14) = \frac13$ bulunur.

```go file=examples/N20/densities/densities.go region=distribution
// Distribution returns the mass of [0, t] for the natural measure of the set
// of all numbers in [0, 1] with digits from the given list in the given base.
// The list has at least two digits. The remainders of a rational t repeat, and
// then the mass x beyond the repeated remainder solves a linear equation.
func Distribution(base int64, digits []int64, t *big.Rat) *big.Rat {
    one := big.NewRat(1, 1)
    if t.Sign() <= 0 {
        return new(big.Rat)
    }
    if t.Cmp(one) >= 0 {
        return one
    }
    sum, w := new(big.Rat), one
    seen := map[string][2]*big.Rat{}
    for {
        if p, ok := seen[t.RatString()]; ok {
            x := new(big.Rat).Sub(sum, p[0])
            x.Quo(x, new(big.Rat).Sub(p[1], w))
            return x.Add(p[0], x.Mul(x, p[1]))
        }
        seen[t.RatString()] = [2]*big.Rat{sum, w}
        u := new(big.Rat).Mul(t, big.NewRat(base, 1))
        a := new(big.Int).Quo(u.Num(), u.Denom()).Int64()
        t = u.Sub(u, big.NewRat(a, 1))
        below, hit := int64(0), false
        for _, d := range digits {
            if d < a {
                below++
            }
            hit = hit || d == a
        }
        w = new(big.Rat).Mul(w, big.NewRat(1, int64(len(digits))))
        sum = new(big.Rat).Add(sum, new(big.Rat).Mul(w, big.NewRat(below, 1)))
        if !hit {
            return sum
        }
    }
}
```

Testler, @sec:mdns-opening ve @sec:mdns-density kısımlarındaki uç değerleri bir periyodun ince bir ızgarası üzerinde bulur. Dört köşeli küme için `Corner` fonksiyonu, $0$ çevresindeki bir yuvarın içinde kalan kareleri ve çemberin kestiği kareleri sayar. Bu, kütle için bir alt sınır ve bir üst sınır verir.

## Yükler

Aynı dosyadaki `Loads` fonksiyonu, @lem:mdns-greedy içindeki inşanın birim karede $s = 1$ için olan hâlidir ve en küçük kenarı birim alan doğal sayılarla çalışır. @fig:mdns-frostman içindeki $21$ kare için toplam yük, iki sıralamanın her birinde $\frac18$'lik $7$ birimdir.

## Sonlu aşamaların enerjileri

Cantor kümesinin $k$ numaralı adımının $2^k$ sol uç noktası vardır. Bunların her birine $2^{-k}$ kütlesini verin ve $E_k(t)$, $x = y$ ikilileri dışarıda bırakılarak alınan $t$ mertebeli enerji olsun. Bu ikililerle birlikte enerji $\infty$ olurdu. Şunları elde ederiz:

| $k$ | $E_k(0.5)$ | $E_k(s)$, $s = 0.6309$ | $E_k(0.7)$ |
| --- | --- | --- | --- |
| $4$ | $2.040$ | $2.650$ | $3.073$ |
| $6$ | $2.702$ | $3.988$ | $5.016$ |
| $8$ | $3.199$ | $5.327$ | $7.277$ |
| $10$ | $3.572$ | $6.665$ | $9.908$ |

Aynı yarıdaki ikililer, $k - 1$ numaralı adımın $\frac13$ oranlı iki kopyasıdır. Dolayısıyla şu geçerlidir:
$$ E_k(t) = \frac{3^t}{2} E_{k-1}(t) + J_k(t) , \qquad \tfrac12 \le J_k(t) \le \tfrac12 \cdot 3^t , $$
burada $J_k$, farklı yarılardaki, aralarındaki uzaklık $\frac13$ ile $1$ arasında olan ikililerden gelir. $t < s$ için $\frac{3^t}{2}$ çarpanı $1$'den küçüktür ve enerjiler sınırlı kalır. Enerjiler $t = s$ için doğrusal biçimde, $t > s$ için ise $(3^t/2)^k$ gibi büyür.

::: check chk:mdns-computing
1. $t = \frac{5}{36}$ sayısının $3$ tabanında kaç farklı kalanı olabilir?
2. Cantor ölçüsü için $F(\frac{1}{10})$ değerini @alg:mdns-density ile hesaplayın.
3. $E_k(t)$ içinde $x = y$ ikililerini neden dışarıda bırakıyoruz ve $\nu$'nün kendisi için buna neden gerek yoktur?
:::
