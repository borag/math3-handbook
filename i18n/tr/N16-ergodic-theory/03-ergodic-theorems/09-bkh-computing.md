---
title: "Ortalamaları ve üsleri hesaplama"
source: content/N16-ergodic-theory/03-ergodic-theorems/09-bkh-computing.md
source_hash: "6eb51e94"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A_N f(x)$'i hesaplayan bir program üç hata yapar. Yörünge yanlıştır, toplam yuvarlanır ve $N$ sonludur. Bölüm 1 birinci hatayı kesin yörüngelerle ele alır (@alg:mps-exact-orbit). @sec:bkh-speed, üçüncüsü için genel bir sınır olmadığını gösterir. İkincisini gidermek kolaydır.

$s$ toplamı sonraki $v$ değerinden çok daha büyükse $s + v$, her seferinde ve çoğu kez aynı yönde, $v$'nin son bitlerini kaybeder. @alg:erg-average algoritmasının telafili toplamı, kaybolan bitleri ikinci bir $c$ sayısında tutar ve sonunda ekler.

```go file=examples/N16/averages/averages.go region=average
// Average returns the mean of f over the first n points of the orbit of x
// under step. The number c collects the rounding errors of the sum s.
func Average[T any](step func(T) T, f func(T) float64, x T, n int) float64 {
    s, c := 0.0, 0.0
    for i := 0; i < n; i++ {
        v := f(x)
        t := s + v
        if math.Abs(s) >= math.Abs(v) {
            c += (s - t) + v
        } else {
            c += (v - t) + s
        }
        s, x = t, step(x)
    }
    return (s + c) / float64(n)
}
```

Her noktada $f(x) = 0.1$ ve $N = 10^8$ alın. Düz toplam, hatası $-1.9 \cdot 10^{-10}$ olan bir ortalama verir; telafili toplam ise $0.1$ sayısını son bitte hatasız verir.

## En büyük Lyapunov üssü

@cor:bkh-furstenberg-kesten gereğince ergodik bir çarpımın en büyük üssü, hemen hemen her $x$ için $\frac1n \log \lVert M^{(n)}(x) \rVert$'in limitidir. Matrisleri çarpıp logaritmayı sonda alamayız. @ex:bkh-fibonacci örneğindeki matrisler için $1$ tohumuyla, $5432$ numaralı adımda çarpımın bir elemanı en büyük kayan noktalı sayıdan daha büyüktür. Çare, her adımda norma bölmek ve bölenlerin logaritmalarını toplamaktır.

::: algorithm alg:bkh-top-exponent (En büyük Lyapunov üssü)
Girdi: $d \times d$ boyutlu $M_1, \dots, M_N$ matrisleri ve matrisler için bir norm.

1. $W$ birim matris ve $s = 0$ olsun.
2. $n = 1, \dots, N$ için $W$ yerine $M_n W$ koyun ve $r = \lVert W \rVert$ olsun. $r = 0$ ise $-\infty$ çıktısını verin ve durun. Değilse $s$ yerine $s + \log r$, $W$ yerine $\frac1r W$ koyun.
3. $\frac sN$ çıktısını verin.
:::

Kesin aritmetikte çıktı $\frac1N \log \lVert M_N \cdots M_1 \rVert$'dir. $n$ adımından sonra $\lVert W \rVert = 1$ olmak üzere $M_n \cdots M_1 = r_1 \cdots r_n W$ olur. Demek ki $\log \lVert M_n \cdots M_1 \rVert = \log r_1 + \dots + \log r_n$'dir. Her adımın maliyeti bir matris çarpımıdır ve norm, elemanların mutlak değerlerinin en büyüğü ise $W$'nin elemanları $[-1, 1]$ aralığından hiç çıkmaz.

```go file=examples/N16/averages/averages.go region=top-exponent
// TopExponent returns (1/n) log |M_n ... M_1| for the matrices that next
// gives one after the other.
func TopExponent(next func() Matrix, n int) float64 {
    w, sum := Matrix{1, 0, 0, 1}, 0.0
    for i := 0; i < n; i++ {
        w = Mul(next(), w)
        r := Norm(w)
        if r == 0 {
            return math.Inf(-1)
        }
        sum += math.Log(r)
        for j := range w {
            w[j] /= r
        }
    }
    return sum / float64(n)
}
```

Tablo, rastgele Fibonacci matrisleri için üç tohumla çıktıyı gösterir. Karşılaştırılacak sayı $\lambda = 0.12397\ldots$'dir.

| $N$ | tohum $1$ | tohum $2$ | tohum $3$ |
| --- | --- | --- | --- |
| $10^2$ | $0.14205$ | $0.14498$ | $0.11279$ |
| $10^4$ | $0.12920$ | $0.12064$ | $0.12893$ |
| $10^6$ | $0.12447$ | $0.12402$ | $0.12387$ |

$\lambda$'yı bilmiyorsak böyle bir sayı ne kadar iyidir? Uzun bir çalıştırmayı bloklara kesin ve blokların sonuçlarını bağımsız ölçümler olarak ele alın. Burada $10^5$ adımlık $100$ blok, $1$ tohumu için $0.12372$ ve $2$ tohumu için $0.12399$ ortalamasını verir. [[standard-error|Standart hatalar]] $0.000105$ ve $0.000108$'dir. Birinci ortalama $\lambda$'nın $2.5$ standart hata altındadır. Normal dağılıma göre bu büyüklükte ya da daha büyük bir uzaklık yaklaşık $80$ çalıştırmanın birinde ortaya çıkar. İkinci ortalama $\lambda$'nın yalnızca $0.1$ standart hata üstündedir. Demek ki tek bir çalıştırma dördüncü basamağı belirlemez.

::: pitfall pit:bkh-vector (Matrisin yerine bir vektör)
Birçok program bir $v$ vektörünü çarpar ve $\frac1N \log \lVert M^{(N)} v \rVert$'yi hesaplar. Bu, en çok $\frac1N \log \lVert M^{(N)} \rVert + \frac1N \log \lVert v \rVert$'dir ve sonsuza dek daha küçük kalabilir. Satırları $(2, 0)$ ve $(0, \frac12)$ olan sabit matris ve $v = (0, 1)$ için sonuç $- \log 2$'dir, ama $\lambda = \log 2$'dir. Rastgele bir başlangıç vektörüyle bunun olasılığı burada $0$'dır.
:::

::: check chk:bkh-computing
1. $f$ fonksiyonunun değerleri $\pm 1$'dir. Değerlerinin düz toplamı $N \le 10^{15}$ için bir yuvarlama hatası yapar mı?
2. Bütün matrisler ortogonal ve norm operatör normu ise @alg:bkh-top-exponent ne yapar?
3. Normun seçimi çıktının limitini neden değiştirmez?
:::
