---
title: "Parantezlerle hesaplama"
source: content/G12-lie-groups/02-exponential-map/08-gexp-computing.md
source_hash: "709700fc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dynkin serisindeki kelimelerin sayısı dereceyle birlikte hızla büyür. Derece üzerinde bir özyineleme çok daha az parantez gerektirir.

::: proposition prop:gexp-recursion (Kısımlar için bir özyineleme) {lean="none: the statement uses the parts of the Baker, Campbell and Hausdorff series, which this library has not defined yet"}
$\kappa(z) = \frac{z}{2} \coth \frac{z}{2} = \sum_{p \ge 0} b_{2p} z^{2p} = 1 + \frac{z^2}{12} - \frac{z^4}{720} + \frac{z^6}{30240} - \cdots$ olsun. $Z(s) = (sX) * (sY)$ eğrisi, küçük $s$ için şu denklemi çözer:
$$ Z' = \kappa(\operatorname{ad} Z)(X + Y) + \tfrac{1}{2} [X - Y, Z] , \qquad Z(0) = 0 . $$ {#eq:gexp-ode}
Demek ki $Z_1 = X + Y$'dir ve $n \ge 1$ için
$$ (n + 1) Z_{n + 1} = \tfrac{1}{2} [X - Y, Z_n] + \sum_{p \ge 1} b_{2p} T_{2p, n} , \qquad T_{j, n} = \sum_{k = 1}^{n} [Z_k, T_{j - 1, n - k}] , $$ {#eq:gexp-recursion}
burada $T_{0, 0} = X + Y$ ve $n \ge 1$ için $T_{0, n} = 0$'dır. Burada $n < j$ için $T_{j, n} = 0$'dır.
:::

::: proof
$A = \operatorname{ad} Z(s)$ ve $g(s) = \exp Z(s)$ olsun. @thm:gexp-bch-integral ispatında $\frac{e^A - 1}{A} Z' = X + e^{s \operatorname{ad} X} Y$'dir. $e^{-s \operatorname{ad} Y} Y = Y$ olduğundan son terim $\operatorname{Ad}(g) Y = e^A Y$'dir. Demek ki
$$ Z' = \frac{A}{e^A - 1} X + \frac{A}{1 - e^{-A}} Y = \big( \kappa(A) - \tfrac{1}{2} A \big) X + \big( \kappa(A) + \tfrac{1}{2} A \big) Y , $$
bu, @eq:gexp-ode denklemidir. $Z = \sum s^n Z_n$ koyun. O zaman $T_{j, n}$, $(\operatorname{ad} Z)^j (X + Y)$ içinde $s^n$'nin katsayısıdır ve @eq:gexp-ode içinde $s^n$'nin katsayısı @eq:gexp-recursion eşitliğidir.
:::

::: algorithm alg:gexp-bch ($X * Y$'nin derece derece kısımları)
Girdi: $\mathfrak{g}$'nin parantezi, $X$ ve $Y$ elemanları, bir $N$ derecesi.

1. $\cosh \frac{z}{2}$'nin serisini $\frac{2}{z} \sinh \frac{z}{2}$'ninkine bölerek $b_0, b_2, \dots$ sayılarını hesaplayın.
2. $n = 1, \dots, N - 1$ için, $1 \le j \le n$ olan $T_{j, n}$'leri, sonra @eq:gexp-recursion ile $Z_{n + 1}$'i hesaplayın.

Çıktı: yaklaşık $N^3/6$ parantezden sonra $Z_1, \dots, Z_N$. $C(|X| + |Y|) < \ln 2$ için toplamın hatası en çok @eq:gexp-remainder sınırıdır.
:::

```go file=examples/G12/bch/bch.go region=parts
// Parts returns Z[1], ..., Z[n], the homogeneous parts of X * Y. T[j][m] is the part of degree m+1 of
// (ad Z)^j (X + Y).
func Parts(br Bracket, x, y Vec, n int) []Vec {
    b, zero := CothCoefficients(n), make(Vec, len(x))
    d, z := Comb(1, x, -1, y), make([]Vec, n+1)
    z[0], z[1] = zero, Comb(1, x, 1, y)
    T := [][]Vec{{z[1]}}
    for m := 1; m < n; m++ {
        T[0] = append(T[0], zero)
        T = append(T, make([]Vec, m))
        next := Comb(0.5, br(d, z[m]), 0, zero)
        for j := 1; j <= m; j++ {
            t := zero
            for k := 1; k <= m-j+1; k++ {
                t = Comb(1, t, 1, br(z[k], T[j-1][m-k]))
            }
            T[j] = append(T[j], t)
            next = Comb(1, next, b[j], t)
        }
        z[m+1] = Comb(1/float64(m+1), next, 0, zero)
    }
    return z
}
```

Parantez bir argümandır, dolayısıyla aynı kod hem vektörel çarpım hem matrisler için çalışır. Testler $Z_2$, $Z_3$ ve $Z_4$'ü $200$ rastgele matris çifti için @eq:gexp-low ile karşılaştırır. $90^\circ$'lik iki dönme için, açıların toplamı $\ln 2$'nin çok üstünde olduğu hâlde, $3$, $6$ ve $12$ derecelerinden sonraki hatalar $0.0599$, $0.0040$ ve $0.000020$'dir.

::: algorithm alg:gexp-dexp (Üstel dönüşümün türevi ve onun tersi)
Girdi: $\operatorname{ad} X$'in bir tabandaki $A$ matrisi ve bir $v$ vektörü.

1. $A/2^m$'nin satır toplamı normu en çok $\frac{1}{2}$ olan en küçük $m \ge 0$'ı seçin. $\beta$'nın ve $e^{-z}$'nin serilerini $A/2^m$'de derece $18$'e kadar toplayın.
2. $m$ kez ikiye katlayın: $\beta(2B) = \frac{1}{2}(I + e^{-B}) \beta(B)$ ve $e^{-2B} = (e^{-B})^2$.
3. $\beta(A) x = v$'yi yok etmeyle çözün. Bir pivot yuvarlama farkıyla $0$ ise $\exp$'in $X$'te yerel difeomorfizma olmadığını bildirin.

Çıktı: $\beta(A)$ ve $\exp X(t)$'nin sol hızının $v$ olduğu $x = X'$ hızı.
:::

$\beta(2B)$ formülü $1 - e^{-2z} = (1 + e^{-z})(1 - e^{-z})$ özdeşliğidir. $100$ rastgele matris üzerinde sonuç, $e^{X(t)}$'nin bir fark bölümüyle $10^{-8}$ duyarlıkla uyuşur.

## Ayırma yöntemleri

$A, B \in \mathfrak{g}$ olsun. $\exp(tA)$ ve $\exp(tB)$'nin kapalı biçimleri olduğunu, $\exp(t(A + B))$'nin ise olmadığını varsayın. Bir ayırma yöntemi, uzunluğu $h = \frac{1}{n}$ olan $n$ adım atar ve her adımda şu çarpımlardan birini kullanır:
$$ P_h = \exp(hA) \exp(hB) , \qquad S_h = \exp(\tfrac{h}{2} A) \exp(hB) \exp(\tfrac{h}{2} A) $$ {#eq:gexp-splitting}
$P_h^n$ kuvvetleri $\exp(A + B)$'ye yakınsar. Matrisler için bu, [[lie-product-formula|Lie çarpım formülüdür]] (@eq:lgp-lie-product). Sıradaki önerme onu her Lie grubu için ispatlar ve hızı verir.

::: proposition prop:gexp-splitting (Bir ayırma yönteminin hatası) {lean="none: the statement uses the logarithm of a matrix, which Mathlib does not have"}
$h = \frac{1}{n}$ ve $n \to \infty$ için
$$ \log P_h^n = A + B + \tfrac{h}{2} [A, B] + O(h^2) , \qquad \log S_h^n = A + B - \tfrac{h^2}{24} [A, [A, B]] - \tfrac{h^2}{12} [B, [A, B]] + O(h^4) , $$
burada $\log$, $\exp$ altındaki görüntüsü kuvvet olan $n \log P_h$ ya da $n \log S_h$ vektörüdür.
:::

::: proof
@eq:gexp-low gereğince $\log P_h = h(A + B) + \frac{h^2}{2} [A, B] + O(h^3)$'tür. $(\exp V)^n = \exp(nV)$ olduğundan $n = \frac{1}{h}$ ile çarpın. $S_h$ için @eq:gexp-low eşitliğini iki kez kullanın: önce $\frac{h}{2} A$ ve $hB$ için, sonra sonuç ve $\frac{h}{2} A$ için. Derecesi $2$ olan terimler birbirini götürür, derecesi $3$ olanlar formülü verir. @exr:gexp-symmetric gereğince derecesi $4$ olan terim yoktur.
:::

Demek ki maliyeti hemen hemen aynı olan ikinci bir yöntemin hatası $h$ yerine $h^2$ mertebesindedir. $\exp A$ ve $\exp B$ için $90^\circ$'lik iki dönmeyi alın. $1$, $2$, $4$, $8$ ve $16$ adımdan sonra birinci yöntem ile $\exp(A + B)$ dönmesi arasındaki açılar $62.35^\circ$, $29.18^\circ$, $14.34^\circ$, $7.14^\circ$ ve $3.57^\circ$'dir. İkinci yöntem için bunlar $18.63^\circ$, $4.38^\circ$, $1.08^\circ$, $0.27^\circ$ ve $0.07^\circ$'dir (@fig:gexp-splitting).

::: figure fig:gexp-splitting {fig=g12-gexp-splitting width=0.85}
Bir ayırma yönteminin sonucu ile $\exp(A + B)$ arasındaki açının $n$ adım sayısına göre grafiği, logaritmik ölçeklerle. Soluk doğruların eğimleri, iki hatanın büyük $n$ için yaklaştığı $-1$ ve $-2$'dir.
:::

::: check chk:gexp-computing
1. $n = 2$ ile @eq:gexp-recursion eşitliğinden $Z_3$'ü bulun. Neden $T_{2, 2} = 0$'dır?
2. $[A, B] = 0$ ise $\log P_h^n$ nedir?
3. $n = 16$ için birinci yöntemin hatası $3.57^\circ$'dir. Yaklaşık $0.5^\circ$ için kaç adım gerekir ve ikinci yöntem kaç adım gerektirir?
:::
