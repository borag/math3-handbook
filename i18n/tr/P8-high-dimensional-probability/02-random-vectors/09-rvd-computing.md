---
title: Hesaplama
source: content/P8-high-dimensional-probability/02-random-vectors/09-rvd-computing.md
source_hash: "17f34054"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kürenin ya da yuvarın rastgele bir noktasını nasıl çekeriz? $[-1, 1]^n$ küpünün bir noktasını çekmek kolaydır ve yuvarın dışındaki noktalar reddedilebilir. $3$ boyutunda yuvarın hacmi, küpün hacminin $\%52$'sidir, ama $20$ boyutunda payı yalnızca $2.5 \cdot 10^{-8}$ olur. @lem:rvd-direction her boyut için bir yöntem verir.

::: algorithm alg:rvd-sphere (Kürenin ve yuvarın rastgele bir noktası)
Girdi: bir $n \ge 1$ boyutu.

1. $n$ tane bağımsız standart normal sayı $x = (x_1, \ldots, x_n)$ çekin ve $r = \lvert x \rvert$ değerini hesaplayın. $r = 0$ ise yeniden çekin.
2. Küre için $\theta = x / r$ döndürün.
3. Yuvar için $u$ sayısını $[0, 1]$ üzerinde düzgün dağılımla çekin ve $u^{1/n} \theta$ döndürün.
:::

```go file=examples/P8/vectors/vectors.go region=sphere
// Sphere returns a random point of the unit sphere of dimension n - 1.
func Sphere(rng *rand.Rand, n int) []float64 {
    x := Gauss(rng, n)
    r := Norm(x)
    for r == 0 { // has the probability 0, and is possible for floats
        x = Gauss(rng, n)
        r = Norm(x)
    }
    for i := range x {
        x[i] /= r
    }
    return x
}

// Ball returns a random point of the unit ball of dimension n.
func Ball(rng *rand.Rand, n int) []float64 {
    x := Sphere(rng, n)
    r := math.Pow(rng.Float64(), 1/float64(n))
    for i := range x {
        x[i] *= r
    }
    return x
}
```

Adım 2, @lem:rvd-direction gereğince doğrudur. Adım 3 için kutupsal koordinatları kullanın (@thm:cvar-polar). Yuvarın düzgün dağılımlı bir noktasının uzunluğu ve yönü bağımsızdır ve yön düzgün dağılımlıdır. Uzunluk, $\rho^n = \mathbb{P}(u^{1/n} \le \rho)$ olasılığıyla en çok $\rho$ olur. Büyük $n$ için $u^{1/n}$, @ex:rvd-ball-shell örneğindeki gibi $1$'e yakındır.

::: example ex:rvd-sample (Bir örneklemin uzunlukları ve açıları)
`LengthsAndAngles` fonksiyonu, $1$ tohumuyla standart Gauss vektörü çiftleri çeker. İlk vektörün uzunluğunu ve iki vektör arasındaki açıyı kaydeder.

| $n$ | çift sayısı | ortalama uzunluk | standart sapma | en küçük ve en büyük | ortalama açı | standart sapma |
| --- | --- | --- | --- | --- | --- | --- |
| $3$ | $200\,000$ | $1.594$ | $0.673$ | $0.04$, $5.46$ | $90.0^\circ$ | $39.1^\circ$ |
| $100$ | $20\,000$ | $9.974$ | $0.703$ | $7.23$, $12.93$ | $90.0^\circ$ | $5.75^\circ$ |
| $1000$ | $2000$ | $31.640$ | $0.716$ | $28.64$, $34.22$ | $90.0^\circ$ | $1.79^\circ$ |

Ortalama uzunluklar, örnekleme hatası farkıyla @ex:rvd-gaussian-length ile uyuşur. $N$ çift için bu hata $0.7 / \sqrt N$ mertebesindedir ve burada $0.0016$, $0.005$ ve $0.016$ olur. Uzunluğun standart sapması neredeyse hiç değişmez. İki büyük boyutta açının standart sapması, bir radyanın $\sqrt n$ ile bölümüne yakındır.
:::

İki bağımsız standart Gauss vektörünün uzaklığı, $\sqrt2 \, \lvert g \rvert$ ile aynı dağılıma sahiptir. Bu yüzden nokta sayısı $n$'ye göre üstel bir büyüklüğün yanında küçükse, bir nokta bulutundaki bütün uzaklıklar $\sqrt{2n}$ değerine yakındır. O zaman bir noktanın en yakın komşusu, en uzak komşusundan neredeyse hiç daha yakın değildir.

::: check chk:rvd-computing
1. $[-1, 1]^n$ küpünün düzgün dağılımlı bir noktası, uzunluğuna bölündüğünde neden küre üzerinde düzgün dağılımlı değildir?
2. $\{ x \in \mathbb{R}^n : 1 \le \lvert x \rvert \le 2 \}$ kümesinin düzgün dağılımlı bir noktasını nasıl çekersiniz?
:::
