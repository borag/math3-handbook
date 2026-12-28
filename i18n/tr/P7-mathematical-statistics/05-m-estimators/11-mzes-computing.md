---
title: Hesaplama
source: content/P7-mathematical-statistics/05-m-estimators/11-mzes-computing.md
source_hash: "deae14a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Huber'in kestirimi ağırlıklı bir ortalamadır: denklemi, $w_i = \psi(x_i - \theta)/(x_i - \theta)$ olmak üzere $\sum_i w_i (x_i - \theta) = 0$'dır. Ağırlıklar $\theta$'ya bağlıdır, bu yüzden ikisini sırayla hesaplarız. Bu yönteme yinelemeli yeniden ağırlıklandırılmış en küçük kareler denir. Sabit bir $c > 0$ kesme değeri için, $w(0) = 1$ olmak üzere, $w(r) = \min(1, \frac{c}{\lvert r \rvert})$ olsun.

::: algorithm alg:mzes-irls (Ağırlıklı ortalamalarla Huber'in kestirimi)
Girdi: $x_1, \ldots, x_n$ verileri, bir $c$ kesme değeri, bir başlangıç ($j = 0$ için $\theta_j$ değeri). Çıktı: $L(\theta) = \sum_i \rho(x_i - \theta)$'nın bir en alçak noktasına yakın bir nokta.

1. Şimdiki $\theta_j$ değeri için $w_i = w(x_i - \theta_j)$ ağırlıklarını hesaplayın.
2. $\theta_{j+1} = \sum_i w_i x_i \big/ \sum_i w_i$ olsun.
3. Değişim küçük olana kadar tekrarlayın.
:::

```go file=examples/P7/mest/mest.go region=irls
for range rounds {
    num, den := 0.0, 0.0
    for _, v := range x {
        w := 1.0
        if r := math.Abs(v - theta); r > c {
            w = c / r // the weight psi(r)/r
        }
        num += w * v
        den += w
    }
    theta = num / den
    path = append(path, theta)
}
```

::: proposition prop:mzes-irls (Ölçüt hiçbir zaman büyümez) {lean="none: Mathlib has convex functions, but not this algorithm"}
1. @alg:mzes-irls algoritmasının her turunda $L(\theta_{j+1}) \le L(\theta_j)$ olur. Eşitlik yalnızca $\theta_{j+1} = \theta_j$ ise sağlanır ve o zaman $\theta_j$, $L$'nin bir en alçak noktasıdır.
2. Dizinin her limit noktası $L$'nin bir en alçak noktasıdır. En alçak nokta tekse dizi ona yakınsar.
:::

::: proof
*Madde 1.* Huber'in kaybı, $g'(u) = \frac12 w(\sqrt u)$ olmak üzere $\rho(r) = g(r^2)$'dir. Bu türev büyümez, bu yüzden $g$ içbükeydir ve teğetlerinin altında kalır. $r_i = x_i - \theta_j$ olmak üzere $r_i^2$'deki teğet şunu verir:
$$ \rho(x_i - \theta) \le \rho(r_i) + \tfrac12 w_i \big( (x_i - \theta)^2 - r_i^2 \big) , $$
ve $\theta = \theta_j$ için eşitlik vardır. $i$ üzerinden toplam, $L$'ye $\theta_j$'de değen karesel bir $Q(\theta) \ge L(\theta)$ fonksiyonudur. En alçak noktası $\theta_{j+1}$'dir. $W = \sum_i w_i > 0$ olmak üzere şu sağlanır:
$$ L(\theta_{j+1}) \le Q(\theta_{j+1}) = L(\theta_j) - \tfrac12 W \, (\theta_{j+1} - \theta_j)^2 . $$
$\theta_{j+1} = \theta_j$ ise $\sum_i w_i r_i = \sum_i \psi(r_i) = 0$'dır. Bu toplam $-L'(\theta_j)$'dir ve $L$ dışbükeydir, dolayısıyla $\theta_j$ bir en alçak noktadır.

*Madde 2.* $T$, bir turun dönüşümü olsun. $T$ süreklidir. Bir $\theta_{j_l}$ alt dizisi $\theta^*$'a yakınsasın. $L(\theta_j)$ sayıları büyümez, dolayısıyla yakınsar. Bu yüzden $L(T(\theta^*)) = \lim_l L(\theta_{j_l + 1}) = L(\theta^*)$ olur ve 1. madde gereğince $\theta^*$ bir en alçak noktadır. İlk turdan sonra bütün $\theta_j$'ler verinin en küçük ve en büyük değerleri arasındadır. Demek ki en alçak nokta tekse, her alt dizinin ona yakınsayan bir alt dizisi vardır.
:::

::: example ex:mzes-newcomb-rounds (Newcomb'un verileri için dört tur)
$27$ ortancasından, $c = 1.345 \cdot 4.448 = 5.982$ kesme değeriyle başlarız.

| Tur | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| $\theta$ | $27$ | $27.316$ | $27.369$ | $27.378$ | $27.380$ |
| $L(\theta)$ | $1297.18$ | $1293.67$ | $1293.57$ | $1293.57$ | $1293.57$ |

Sonunda $-44$ değerinin ağırlığı $0.084$, $-2$'ninki $0.204$'tür. Standart hata için @eq:mzes-hats kestirimlerini kullanın. $\hat V$ matrisi, verinin kesme değerinin içinde kalan payıdır, burada $\frac{50}{66}$'dır; $\hat S$ ise kesilmiş uzaklıkların karelerinin ortalamasıdır. $\sqrt{\hat S / n} \big/ \hat V$ sonucu $0.64$'tür, ortalamanınki olan $1.32$'nin yaklaşık yarısıdır. Bu hesap ölçeği bilinen sayar. Simetrik dağılımlarda bu, limitte fark yaratmaz (@exr:mzes-huber-scale).
:::

Regresyonda $\theta$ bir vektördür ve adım 2, ağırlıklı en küçük kareler uyumudur. $\psi$ monoton değilse denklemin birkaç sıfırı olabilir. O zaman, @thm:mzes-one-step teoreminde olduğu gibi, iyi bir başlangıç ve az sayıda adım kullanın.

::: check chk:mzes-computing
1. $c$ bütün uzaklıklardan büyükse @alg:mzes-irls bir turdan sonra ne döndürür?
2. Verinin tablosundan, $16$ değerin $27.38$ çevresindeki kesme aralığının dışında olduğunu kontrol edin.
3. Döngü neden ölçeği değiştirmez? Değiştirseydi $L$'ye ne olabilirdi?
:::
