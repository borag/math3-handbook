---
title: "Witt vektörleriyle hesap"
source: content/T5-local-fields/09-witt-vectors/07-lwit-computing.md
source_hash: "1ec621f7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$W_n(\mathbb{F}_q)$'da toplamanın iki yolu vardır. Biri $S_i$ polinomlarını kullanır. Öteki Teichmüller basamaklarından geçer. Birincisi her $A$ halkası için işe yarar, ikincisi daha hızlıdır.

## Polinomlar

::: algorithm alg:lwit-polynomials (Bir işlemin polinomları)
1. girdi: bir $p$ asalı, bir $N$ uzunluğu ve bir $\Phi \in \mathbb{Z}[X, Y]$ polinomu
2. $n = 0, \dots, N - 1$ için: $r = \Phi(w_n(X_0, \dots, X_n), w_n(Y_0, \dots, Y_n)) - \sum_{i < n} p^i\Phi_i^{p^{n - i}}$'yi hesaplayın
3. $r$'nin her katsayısını $p^n$'ye bölün ve sonuca $\Phi_n$ deyin; bir kalan @thm:lwit-integral ile çelişirdi
4. $\Phi_0, \dots, \Phi_{N - 1}$'i döndürün
:::

```go file=examples/T5/witt/witt.go region=polynomials
// Structure returns f_0, ..., f_(size-1) with w_n(f) = phi(w_n(X), w_n(Y)).
func Structure(p, size int, phi func(x, y Poly) Poly) ([]Poly, error) {
    var x, y, f []Poly
    for n := 0; n < size; n++ {
        x, y = append(x, X(n)), append(y, Y(n))
        r := phi(Ghost(p, n, x), Ghost(p, n, y))
        r.AddTo(Ghost(p, n, f), big.NewInt(-1)) // f has only n entries here
        q := big.NewInt(int64(pow(p, n)))
        for m, a := range r {
            b, rest := new(big.Int).QuoRem(a, q, new(big.Int))
            if rest.Sign() != 0 {
                return nil, fmt.Errorf("witt: %v is not divisible by %v", a, q)
            }
            r[m] = b
        }
        f = append(f, r)
    }
    return f, nil
}
```

Burada `Ghost(p, n, f)`, $w_n(f_0, \dots, f_n)$'dir ve eksik bir $f_n$, $0$ sayılır. Sonuçlar ne kadar büyüktür? $X_i$ ve $Y_i$ değişkenlerine $p^i$ ağırlığını verin. Bir tek terimlinin ağırlığı, çarpanlarının ağırlıklarının toplamıdır.

::: proposition prop:lwit-weight ($S_n$'nin ağırlığı ve derecesi) {lean="none: the proof is long and is left to a later pass"}
$S_n$'nin bütün tek terimlilerinin ağırlığı $p^n$'dir. $n \geq 1$ için $S_n$'de $X_0^{p^n - 1}Y_0$'ın katsayısı $-1$'dir. Demek ki $S_n$'nin derecesi $p^n$'dir.
:::

::: proof
$n$ üzerinde tümevarım kullanıyoruz ve $S_0 = X_0 + Y_0$'dır. $w_n(X_0, \dots, X_n)$ ve $w_n(Y_0, \dots, Y_n)$ polinomlarının yalnızca ağırlığı $p^n$ olan tek terimlileri vardır. Aynısı $i < n$ olan $S_i^{p^{n - i}}$ için de geçerlidir, çünkü $S_i$'nin ağırlığı $p^i$'dir. Demek ki bu, $p^nS_n$ için geçerlidir.

Katsayı için $i \geq 1$ iken $X_i = Y_i = 0$ koyun ve $Y_0^2$ modülünde hesaplayın. Birinci iddia gereğince $i \geq 1$ için $S_i$, $Y_0^2$ modülünde $c_iX_0^{p^i - 1}Y_0$ olur. Hiçbir $X_0^{p^i}$ terimi yoktur, çünkü $S_i(X; 0) = X_i$'dir. $1 \leq i < n$ için $S_i^{p^{n - i}}$ kuvveti $Y_0^2$ modülünde $0$'dır. @eq:lwit-integral eşitliğinden geriye şu kalır:
$$ X_0^{p^n} + p^nX_0^{p^n - 1}Y_0 + p^nc_nX_0^{p^n - 1}Y_0 \equiv X_0^{p^n} \pmod{Y_0^2} . $$
Buradan $c_n = -1$ çıkar. Değişkenlerin ağırlığı en az $1$'dir, dolayısıyla ağırlığı $p^n$ olan hiçbir tek terimlinin derecesi $p^n$'den büyük değildir.
:::

Derece her adımda $p$ katına çıkar. Terimlerin sayısı, @fig:lwit-growth ile gösterildiği gibi, çok daha hızlı büyür. $p = 5$ için $S_0, S_1, S_2$ polinomlarının $2$, $6$ ve $134$ terimi vardır. Katsayılar da büyür: $p = 3$ için $S_3$'teki en büyük katsayı mutlak değerce $735103$'tür.

::: figure fig:lwit-growth {fig=t5-lwit-growth width=0.8}
$S_n$'nin $\mathbb{Z}$ üzerindeki terimlerinin sayısı, logaritmik bir ölçekte. $p = 2$ ve $n = 0, \dots, 5$ için $2, 3, 8, 40, 454, 12576$'dır. $p = 3$ ve $n = 0, \dots, 3$ için $2, 4, 24, 640$'tır. Böyle bir ölçekte sabit bir büyüme çarpanı bir doğru üzerinde noktalar verirdi. Burada noktalar yukarı doğru kıvrılır.
:::

## Teichmüller basamakları

$q = p^f$ ve monik indirgenemez bir $\bar g$ polinomuyla $\mathbb{F}_q = \mathbb{F}_p[z]/(\bar g)$ olsun ve $g \in \mathbb{Z}[z]$ monik bir yükseltme olsun. O zaman $\mathcal{O} = \mathbb{Z}_p[z]/(g)$, $K_f$ dallanmamış genişlemesinin tam sayılar halkasıdır ve $\mathcal{O}/p^n\mathcal{O}$, katsayıları $\mathbb{Z}/p^n$'de olan polinomların bir halkasıdır. @cor:lwit-unramified gereğince bu, $W_n(\mathbb{F}_q)$'dur. İzomorfizma @eq:lwit-teichmuller-series ile verilir.

::: algorithm alg:lwit-add (Basamaklarla $W_n(\mathbb{F}_q)$'da toplam)
1. girdi: $x, y \in W_n(\mathbb{F}_q)$
2. $\mathcal{O}/p^n\mathcal{O}$'da $s = \sum_{i < n} [x_i^{1/p^i}]\,p^i + \sum_{i < n} [y_i^{1/p^i}]\,p^i$'yi hesaplayın
3. $i = 0, \dots, n - 1$ için: $a_i$, $s$'nin $p$ modülündeki sınıfı olsun ve $s$'nin yerine $(s - [a_i])/p$ koyun
4. $(a_0, a_1^p, \dots, a_{n - 1}^{p^{n - 1}})$'i döndürün
:::

3\. adımda $s$ elemanı bölmeden önce $p^{n - i}$ modülünde, bölmeden sonra $p^{n - i - 1}$ modülünde bilinir. Bu, geriye kalan basamaklar için yeterlidir. $[a]$ temsilcisi @thm:lcdv-teichmuller teoremindeki gibi bulunur: herhangi bir yükseltme alın ve art arda $n - 1$ kez $q$-uncu kuvvetini alın. $x_i^{1/p^i}$ kökü $x_i$'nin bir kuvvetidir, çünkü Frobenius dönüşümünün $f$-inci kuvveti $\mathbb{F}_q$ üzerinde birim dönüşümdür.

```go file=examples/T5/witt/witt.go region=add
// Value is the element of O with the components x: the sum of the terms
// p^i * [x_i^(1/p^i)].
func (r *Ring) Value(x Vec) []int {
    s := make([]int, r.F)
    for i := r.N - 1; i >= 0; i-- {
        for j, c := range r.Teichmuller(r.frob(x[i], -i)) {
            s[j] = r.mod(r.P*s[j]+c, r.M)
        }
    }
    return s
}

// Components is the inverse of Value: it splits off one digit at a time.
func (r *Ring) Components(s []int) Vec {
    x := make(Vec, r.N)
    s = append([]int(nil), s...)
    for i := range x {
        a := make([]int, r.F)
        for j := range a {
            a[j] = s[j] % r.P
        }
        x[i] = r.frob(a, i)
        for j, c := range r.Teichmuller(a) {
            s[j] = r.mod(s[j]-c, r.M) / r.P
        }
    }
    return x
}
```

Toplam, iki değerin toplamına, çarpım ise onların çarpımına `Components` uygulanarak bulunur. Bir toplam $3n$ temsilci gerektirir. Bunların her biri $q$ üslü $n - 1$ kuvvete, yani $\mathcal{O}/p^n\mathcal{O}$'da yaklaşık $n f\log_2 p$ kare almaya mal olur. Demek ki iş yalnızca $n$'nin bir kuvveti gibi büyür, oysa daha $S_n$'nin derecesi bile $p^n$'dir.

::: example ex:lwit-both-ways (Bir toplam iki yolla)
$p = 2$ ve $\mathbb{F}_4 = \{0, 1, \omega, \omega^2\}$ olsun. $W_3(\mathbb{F}_4)$'te $(1, 0, 0) + (\omega, 0, 0)$'ı hesaplıyoruz.

*Polinomlarla.* $S_0 = 1 + \omega = \omega^2$ ve $S_1 = -1 \cdot \omega = \omega$'dır. $X_0$ ve $Y_0$ dışında bütün değişkenler $0$ ise şu geçerlidir:
$$ S_2 = - X_0^3Y_0 - 2X_0^2Y_0^2 - X_0Y_0^3 , $$ {#eq:lwit-s-two-short}
Bunu @exr:lwit-s-two alıştırmasında bulacaksınız. Değer $\omega + \omega^3 = \omega + 1 = \omega^2$'dir. Demek ki toplam $(\omega^2, \omega, \omega^2)$'dir.

*Basamaklarla.* $\mathcal{O} = \mathbb{Z}_2[\omega]$'da değerlerin toplamı $1 + \omega = -\omega^2$'dir. $8$ modülünde bu, $7\omega^2 = \omega^2 + 2\omega^2 + 4\omega^2$'dir ve $\omega^2$ bir Teichmüller temsilcisidir. Basamaklar $a_0 = a_1 = a_2 = \omega^2$'dir. Bileşenler $\omega^2$, $(\omega^2)^2 = \omega$ ve $(\omega^2)^4 = \omega^2$'dir.
:::

::: check chk:lwit-computing
1. $P_n$'nin bir tek terimlisinde yalnızca $X_i$ çarpanlarını alın. Birlikte ağırlıkları nedir?
2. $W_2(\mathbb{F}_3)$'te $(2, 0) + (2, 0)$ için @alg:lwit-add algoritmasının 2-4. adımlarını yapın.
3. @alg:lwit-add algoritmasının çıktısı neden $g$ yükseltmesinin seçimine bağlı değildir?
:::
