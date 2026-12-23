---
title: "Eğriliği hesaplamak"
source: content/G8-riemannian-geometry/04-curvature/07-rcur-computing.md
source_hash: "215ad5e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İkinci yapı denklemi

::: theorem thm:rcur-cartan-second (İkinci yapı denklemi)
$(e_i)$, dual formları $\theta^i$ ve koneksiyon formları $\omega^i_j$ olan ortonormal bir çatı olsun. Şu formlar
$$ \Omega^i_j = d\omega^i_j + \omega^i_k \wedge \omega^k_j $$ {#eq:rcur-cartan-second}
$\Omega^i_j(X, Y) = \langle R(X, Y) e_j, e_i \rangle$, $\Omega^i_j = -\Omega^j_i$ ve $\Omega^i_j \wedge \theta^j = 0$ eşitliklerini sağlar. Özel olarak $i \ne j$ için $K(e_i, e_j) = \Omega^i_j(e_i, e_j)$'dir.
:::

::: proof
Birinci iddia, $TM$ üzerindeki $\nabla$ için @thm:lcc-structure teoremidir, ikincisi @prop:rcur-symmetries önermesinin 1\. maddesidir. $d\theta = -\omega \wedge \theta$'nın türevi şudur:
$$ 0 = -d\omega \wedge \theta + \omega \wedge d\theta = -d\omega \wedge \theta - \omega \wedge \omega \wedge \theta = -\Omega \wedge \theta . $$
$K(e_i, e_j)$'yi elde etmek için birinci iddiada $X = e_i$ ve $Y = e_j$ koyun.
:::

$\Omega \wedge \theta = 0$ denklemi birinci Bianchi özdeşliğidir. Yöntem şudur: bir çatı seçin, birinci yapı denkleminden (@thm:lcc-cartan-first) $\omega$'yı bulun ve türev alın.

## Bükülmüş çarpımlar

::: proposition prop:rcur-warped (Bir bükülmüş çarpımın eğriliği)
$f > 0$ ve $N$'nin boyutu $n - 1$ olmak üzere $I \times N$ üzerinde $g = dr^2 + f(r)^2 g_N$ olsun. $N$'ye teğet olan ortonormal $X, Y$ vektörleri için
$$ K(\partial_r, X) = -\frac{f''}{f} , \qquad K(X, Y) = \frac{K_N - f'^2}{f^2} , $$ {#eq:rcur-warped}
burada $K_N$, $(N, g_N)$'de $X, Y$'nin düzleminin eğriliğidir. Ayrıca $\operatorname{Ric}(\partial_r, X) = 0$ ve
$$ \operatorname{Ric}(\partial_r, \partial_r) = -(n-1) \frac{f''}{f} , \qquad \operatorname{Ric} = \operatorname{Ric}_N - \big( f f'' + (n-2) f'^2 \big) g_N \quad \text{demet: } TN . $$ {#eq:rcur-warped-ricci}
:::

::: proof
$\hat{\theta}^i$, $N$'nin $1$-formlarından oluşan, koneksiyon formları $\hat{\omega}^i_j$ ve eğrilik formları $\hat{\Omega}^i_j$ olan ortonormal bir çatı olsun. $\theta^0 = dr$ ve $\theta^i = f \, \hat{\theta}^i$ koyun. O zaman $d\theta^i = f' \, dr \wedge \hat{\theta}^i - \hat{\omega}^i_j \wedge \theta^j$'dir. Dolayısıyla birinci yapı denklemi şunlarla sağlanır:
$$ \omega^i_0 = f' \, \hat{\theta}^i = -\omega^0_i , \qquad \omega^i_j = \hat{\omega}^i_j . $$
Şimdi @eq:rcur-cartan-second şunu verir:
$$ \Omega^i_0 = f'' \, dr \wedge \hat{\theta}^i + f' \big( d\hat{\theta}^i + \hat{\omega}^i_j \wedge \hat{\theta}^j \big) = -\frac{f''}{f} \, \theta^i \wedge \theta^0 , \qquad \Omega^i_j = \hat{\Omega}^i_j - f'^2 \, \hat{\theta}^i \wedge \hat{\theta}^j . $$
Bu formları çatı üzerinde hesaplayın. $g$'ye göre uzunluğu $1$ olan bir vektör, $g_N$'ye göre uzunluğu $1$ olan bir vektörün $\frac{1}{f}$ katıdır, dolayısıyla $\hat{\Omega}^i_j(e_i, e_j) = K_N / f^2$'dir. $\operatorname{Ric}$ için @eq:rcur-averages toplamlarını alın. $\Omega^i_j$ formlarının $\theta^0$ içeren terimi yoktur, dolayısıyla $\operatorname{Ric}(\partial_r, e_j) = \sum_i \Omega^i_j(e_i, \partial_r) = 0$'dır.
:::

$N = S^{n-1}$ için $f = \sin r$, $r$ ve $\sinh r$ fonksiyonları, @ex:rcur-models içindeki gibi, iki tür düzlem için de $K = 1$, $0$ ve $-1$ verir.

::: example ex:rcur-tanh (Bir silindir gibi biten bir uzay)
$f = \tanh r$ ve $N = S^2$ olsun. O zaman $g$, $\mathbb{R}^3$ üzerinde pürüzsüz bir metriktir, çünkü $f$ tek fonksiyondur ve $f'(0) = 1$'dir (Kısım 1.3). $s = 1/\cosh r$ ile $f' = s^2$ ve $f'' = -2 s^2 \tanh r$'dir. Dolayısıyla $K(\partial_r, X) = 2 s^2$ ve $K(X, Y) = (1 - s^4)/\tanh^2 r = 1 + s^2$'dir. $r = 0$'da ikisi de $2$'dir. $r \to \infty$ iken $S^2 \times \mathbb{R}$'nin değerleri olan $0$'a ve $1$'e yakınsarlar (@fig:rcur-warped).
:::

::: figure fig:rcur-warped {fig=g8-rcur-warped width=1.0}
@ex:rcur-tanh içindeki $dr^2 + \tanh^2 r \, ds^2$ metriği. (a) $f = \tanh r$ profili ve $\mathbb{R}^3$ ile $S^3$'ün $r$ ve $\sin r$ profilleri (kesikli). (b) $\partial_r$'yi içeren düzlemlerin $-f''/f$ eğriliği ve kürelere teğet düzlemlerin $(1 - f'^2)/f^2$ eğriliği.
:::

## Konform bir değişim

::: proposition prop:rcur-conformal (Konform değişim)
$g' = e^{2u} g$ olsun ve $B = -\operatorname{Hess} u + du \otimes du - \frac{1}{2} |du|^2 g$ olsun. O zaman, $4$-doğrusal formlar olarak,
$$ R' = e^{2u} ( R + B \odot g ) . $$ {#eq:rcur-conformal}
Dolayısıyla $X, Y$, $g$'ye göre ortonormal ise düzlemleri için $K' = e^{-2u} \big( K + B(X, X) + B(Y, Y) \big)$'dir. $n = 2$ için bu $K' = e^{-2u} (K - \Delta u)$'dur. $n \ge 3$ için Weyl formları $W' = e^{2u} W$ eşitliğini sağlar.
:::

::: proof
$G = \operatorname{grad} u$ ve $A(Y, Z) = (Yu) Z + (Zu) Y - \langle Y, Z \rangle G$ olsun. O zaman @eq:lcc-conformal gereğince $\nabla' = \nabla + A$'dır. $X, Y$ değişmeli olan ve $p$'de $\nabla X = \nabla Y = \nabla Z = 0$ olan alanlar alın. $p$'de
$$ R'(X, Y)Z - R(X, Y) Z = (\nabla_X A)(Y, Z) - (\nabla_Y A)(X, Z) + A(X, A(Y, Z)) - A(Y, A(X, Z)) . $$
$W$ ile eşleriz. $h = \operatorname{Hess} u$ olsun. İlk iki terimde $h(X, Y) Z$ götürülür ve geriye kalan şudur:
$$ h(X, Z) \langle Y, W \rangle - h(Y, Z) \langle X, W \rangle - \langle Y, Z \rangle h(X, W) + \langle X, Z \rangle h(Y, W) = -(h \odot g)(X, Y, Z, W) . $$
Son iki terimde $A(Y, Z) u = 2 (Yu)(Zu) - \langle Y, Z \rangle |G|^2$'dir. $X, Y$'ye göre simetrik olan terimler götürülür. Geriye kalan, $W$ ile eşlendiğinde, $\big( du \otimes du - \frac{1}{2} |du|^2 g \big) \odot g$'dir, çünkü geriye kalan şudur:
$$ (Yu)(Zu) X - (Xu)(Zu) Y + \big( (Xu) \langle Y, Z \rangle - (Yu) \langle X, Z \rangle \big) G - |G|^2 \big( \langle Y, Z \rangle X - \langle X, Z \rangle Y \big) . $$
@eq:rcur-conformal içindeki $e^{2u}$ çarpanı $\langle \cdot, W \rangle' = e^{2u} \langle \cdot, W \rangle$'dan gelir.

$K'$ için $R'(X, Y, Y, X)$'i $e^{4u}$'ya bölün. $n = 2$ için $B(X, X) + B(Y, Y)$ toplamı $-\Delta u + |du|^2 - |du|^2$'dir. $n \ge 3$ için $R = P \odot g + W$ yazın. O zaman $R' = (P + B) \odot g' + e^{2u} W$'dir ve son formun Ricci formu $0$'dır. @prop:rcur-decomposition içindeki teklik gereğince bu $W'$'dür.
:::

Demek ki boyutu $n \ge 4$ olan ve $W \ne 0$ olan bir metriğin, $g_{ij} = e^{2u} \delta_{ij}$ olan hiçbir haritası yoktur.

::: example ex:rcur-half-space (Yarı uzay)
$x_n > 0$ üzerinde $g$ düz metrik ve $u = -\log x_n$ olsun. O zaman $\operatorname{Hess} u = du \otimes du = x_n^{-2} dx_n^2$ ve $|du|^2 = x_n^{-2}$'dir. Dolayısıyla $B = -\frac{1}{2} x_n^{-2} g = -\frac{1}{2} g'$ ve $R' = -\frac{1}{2} \, g' \odot g'$'dür. Bu, $-1$ sabit eğriliğidir.
:::

## Bir program

$2$\. mertebeden bir jet, bir fonksiyonun bir noktadaki değerini, birinci ve ikinci türevlerini tutar. Çarpım kuralı jetlerin nasıl çarpılacağını söyler. $g_{ij}$'nin formülünü koordinatların jetleri üzerinde hesaplarsanız @eq:rcur-chart içindeki bütün türevleri, yuvarlama dışında hiçbir hata olmadan elde edersiniz.

::: algorithm alg:rcur-riemann (Bir metriğin eğrilik tensörü)
Girdi: $2$\. mertebeden jetler üzerinde bir $g$ metriği ve bir $x$ noktası.

1. $g$'yi $x^1, \dots, x^n$ koordinatlarının jetlerinde hesaplayın.
2. Değerler matrisinin $(g^{mp})$ tersini hesaplayın.
3. Türevleri jetlerden okuyarak @eq:rcur-chart sayılarını döndürün.
:::

```go file=examples/G8/curvature/curvature.go region=riemann

// Riemann returns the metric h at the point x, its inverse, and the tensor R[i][j][k][l] = <R(d_i, d_j)d_k, d_l>.
func Riemann(g Metric, x []float64) (h, inv [][]float64, R [][][][]float64) {
    n, a := len(x), g(Vars(x))
    h = values(a)
    inv = inverse(h)
    // low is <nabla_{d_i} d_j, d_l>, the Christoffel symbol with the upper index lowered
    low := func(l, i, j int) float64 { return (a[j][l].D[i] + a[i][l].D[j] - a[i][j].D[l]) / 2 }
    R = tensor(n)
    each(n, func(i, j, k, l int) {
        s := (a[j][l].H[i][k] + a[i][k].H[j][l] - a[j][k].H[i][l] - a[i][l].H[j][k]) / 2
        for m := range n {
            for p := range n {
                s += inv[m][p] * (low(m, i, k)*low(p, j, l) - low(m, j, k)*low(p, i, l))
            }
        }
        R[i][j][k][l] = s
    })
    return h, inv, R
}
```

Testlerde, $4$ boyuttaki $20$ rastgele metrik için @prop:rcur-symmetries içindeki simetriler en çok $2 \cdot 10^{-16}$ hatayla geçerlidir. Üç model, en çok $10^{-10}$ hatayla, $1$, $0$ ve $-1$ verir ve @prop:rcur-warped ile @prop:rcur-conformal doğrudan hesapla uyuşur.

::: check chk:rcur-computing
1. Hangi $f > 0$ için $I \times S^{n-1}$ üzerindeki $dr^2 + f(r)^2 ds^2$ metriği, her $X$ için $K(\partial_r, X) = 0$ koşulunu sağlar?
2. $u = x^2 + y^2$ ile $e^{2u}(dx^2 + dy^2)$'nin eğriliğini hesaplayın.
3. $S^2 \times S^2$'nin neden $g_{ij} = e^{2u} \delta_{ij}$ olan bir haritası yoktur?
:::
