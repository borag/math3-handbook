---
title: "Uyumu hesaplamak"
source: content/C5-data-analysis/02-linear-models/02-linm-computing.md
source_hash: "7e7cde9f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A1, $\hat\beta$'yı hesaplamanın iki yolunu verdi. Birincisi $X^{\mathsf T} X$ ve $X^{\mathsf T} y$'yi oluşturur ve normal denklemleri Cholesky ile çözer. İkincisi $X = QR$ ayrışımını yapar; burada $Q \in \mathbb{R}^{n \times p}$'nin sütunları ortonormaldir ve $R$ üst üçgendir. Sonra $R \hat\beta = Q^{\mathsf T} y$ üçgen sistemini çözer (@thm:least-squares-qr). Kesin aritmetikte ikisi aynı sonucu verir. Kayan noktada vermez ve aradaki farkın ne kadar olduğunu tasarımın $\kappa_2(X) = \sigma_1/\sigma_p$ [[condition-number|koşul sayısı]] söyler.

## Neden QR

$X^{\mathsf T} X$ matrisinin tekil değerleri $\sigma_j^2$'dir, bu yüzden $\kappa_2(X^{\mathsf T} X) = \kappa_2(X)^2$ olur (@prop:dls-normal-equations-condition). Onu kayan noktada oluşturmak, bağıl büyüklüğü $u = 2^{-53}$ [[unit-roundoff|birim yuvarlamasına]] yakın bir hata yapar. Koşul sayısı $\kappa^2$ olan bir matriste bu hata, çözümü $u \kappa^2$'ye yakın bir bağıl miktarda değiştirebilir. Householder QR, $X^{\mathsf T} X$'i oluşturmaz. C3, onun verdiği çözümün, birkaç yuvarlama birimi kadar değiştirilmiş veri için kesin en küçük kareler çözümü olduğunu ispatladı (@thm:qrl-ls-backward-stable). Problemin duyarlılığıyla birlikte (@thm:qrl-ls-perturbation) hatası en çok şu ifadenin makul bir katıdır:
$$ u \Bigl( \frac{\kappa}{\cos\theta} + \kappa^2 \tan\theta \Bigr) , $$ {#eq:linm-qr-error}
Burada $\theta$, $y$ ile $X$'in sütun uzayı arasındaki açıdır. Uyum yakın olduğunda $\theta$ küçüktür ve QR yaklaşık $\log_{10} \kappa$ basamak kaybeder; bu, normal denklemlerin kaybettiğinin yarısıdır.

$[\mathbf{1} \ \text{ağırlık} \ \text{hp}]$ tasarımlı otomobiller için, ağırlık libre cinsindenken $\kappa_2(X) = 11474$'tür. Uyum yakın değildir: $\sin\theta = \lVert r \rVert / \lVert y \rVert = 0.171$. O zaman $u \kappa / \cos\theta = 1.3 \cdot 10^{-12}$ ve $u \kappa^2 \tan\theta = 2.5 \cdot 10^{-9}$ olur; yani @eq:linm-qr-error içinde ikinci terim baskındır ve her iki yöntemin de $u\kappa^2$'ye yakın bir sınırı vardır. Go programında iki uyum $6.6 \cdot 10^{-16}$ farkla aynıdır.

@sec:linm-basis, $\kappa > 10^{10}$ olan ve normal denklemlerin hiçbir doğru basamak vermediği tasarımlarla karşılaşır; bu yüzden paket uyumu QR ile yapar.

::: algorithm alg:linm-qr-fit (Householder QR ile en küçük kareler)
**Girdi:** rankı $p$ olan $X \in \mathbb{R}^{n \times p}$, $n \ge p$ olmak üzere, ve $y \in \mathbb{R}^n$.

1. Householder yansımalarıyla $X = QR$ ayrışımını yapın (@alg:qrl-householder-qr) ve yansımaları saklayın.
2. Yansımaları $y$'ye uygulayarak $c = Q^{\mathsf T} y$'yi elde edin.
3. $R$ ve $c$'nin ilk $p$ satırıyla $R \hat\beta = c$ sistemini geriye doğru yerine koymayla çözün.
4. $\hat\beta$'yı, $r = y - X\hat\beta$ artıklarını, $\mathrm{RSS} = \lVert r \rVert^2$'yi ve $h_{ii} = \lVert q_i \rVert^2$ şapka değerlerini döndürün; burada $q_i^{\mathsf T}$, $n \times p$ boyutlu $Q$ çarpanının $i$. satırıdır.

**Çıktı:** uyum. Maliyet, ayrışım için yaklaşık $2np^2 - \frac23 p^3$ flop, geri kalanı için $O(np)$'dir.
:::

$H = Q Q^{\mathsf T}$ olduğundan şapka değerleri bedavaya gelir. Go fonksiyonu `examples/C3/qr` paketini çağırır.

```go file=examples/C5/linmodel/linmodel.go region=qr-fit
h := qr.HouseholderQR(X)
c := h.QTVec(y) // Qᵀy; its last n - p entries are the residual in the rotated basis
p := X.Cols
beta := make([]float64, p)
for i := p - 1; i >= 0; i-- { // back substitution with R
    s := c[i]
    for j := i + 1; j < p; j++ {
        s -= h.R.At(i, j) * beta[j]
    }
    beta[i] = s / h.R.At(i, i)
}
```

## Merkezleme

11474 koşul sayısı, verinin birimlerinden ve yerinden gelir. Ağırlık 1613 ile 5140 libre arasında, 0'dan uzaktadır, bu yüzden sütunu neredeyse birler sütununun bir katıdır.

::: theorem thm:linm-centring (Merkezleme ve koşul sayısı)
$x \in \mathbb{R}^n$ sabit olmasın; ortalaması $m = \frac1n \sum_i x_i$ ve $v = \frac1n \sum_i (x_i - m)^2$ olsun ve $X = [\mathbf{1} \ x]$ olsun. O zaman
$$ \kappa_2(X) + \frac{1}{\kappa_2(X)} = \frac{1 + v + m^2}{\sqrt{v}} . $$ {#eq:linm-centring}
Kaydırılmış $x - c \mathbf{1}$ sütunları arasında koşul sayısı $c = m$ için en küçüktür ve o zaman $\kappa_2(X) = \max(\sqrt{v}, 1/\sqrt{v})$ olur. Sütun ayrıca $v = 1$ olacak biçimde ölçeklenirse $\kappa_2(X) = 1$ olur.
:::

::: proof
$X^{\mathsf T} X$ matrisinin elemanları $n$, $\sum_i x_i = nm$ ve $\sum_i x_i^2 = n(v + m^2)$'dir, dolayısıyla
$$ X^{\mathsf T} X = n \begin{bmatrix} 1 & m \\ m & v + m^2 \end{bmatrix} . $$
İzi $T = n(1 + v + m^2)$, determinantı $D = n^2 (v + m^2 - m^2) = n^2 v > 0$'dır. $\lambda_1 \ge \lambda_2 > 0$ özdeğerleri $\sigma_1^2$ ve $\sigma_2^2$'dir; bu yüzden $\kappa = \kappa_2(X)$ ile $\kappa^2 = \lambda_1/\lambda_2$ olur. O zaman
$$ \Bigl( \kappa + \frac1\kappa \Bigr)^2 = \frac{\lambda_1}{\lambda_2} + 2 + \frac{\lambda_2}{\lambda_1} = \frac{(\lambda_1 + \lambda_2)^2}{\lambda_1 \lambda_2} = \frac{T^2}{D} = \frac{(1 + v + m^2)^2}{v} . $$
@eq:linm-centring eşitliğinin iki tarafı da pozitiftir, dolayısıyla @eq:linm-centring elde edilir.

$x - c\mathbf{1}$ kaydırması $v$'yi korur ve $m$'yi $m - c$ yapar, bu yüzden sağ taraf $c = m$ için en küçüktür. $t \mapsto t + 1/t$, $[1, \infty)$ üzerinde arttığından ve $\kappa \ge 1$ olduğundan, $\kappa$ da orada en küçüktür. $m = 0$ için $\kappa + 1/\kappa = \sqrt{v} + 1/\sqrt{v}$ denklemi $\kappa = \max(\sqrt{v}, 1/\sqrt{v})$ verir.
:::

::: lean thm:linm-centring
:::

Libre cinsinden ağırlık için $m = 2977.6$ ve $\sqrt{v} = 848.3$'tür ve @eq:linm-centring, $\kappa_2([\mathbf{1} \ x]) = 11299.6$ verir. Merkezlemeden sonra $\kappa_2 = 848.3$ olur: birimler hâlâ önemlidir. 1000 libre biriminde $\kappa_2 = 12.40$, merkezlemeden sonra ise $\kappa_2 = 1/0.8483 = 1.179$'dur. @exr:linm-centring ikinci bir ispat verir.

$x$'in kaydırılması yalnızca sabit terimi değiştirir; bu terim merkezlemeden sonra ortalama yakıt ekonomisi olan 23.446'dır.

$[\mathbf{1} \ \text{ağırlık} \ \text{hp}]$ için $\kappa_2$, iki sütun da merkezlendiğinde 11474'ten 849.0'a, ayrıca varyansları 1 olacak biçimde ölçeklendiklerinde 3.71'e iner. Geri kalanı yok olmaz. Korelasyonu $\rho$ olan standartlaştırılmış iki sütun için $X^{\mathsf T} X$ matrisi, blokları $1$ ve $\begin{bmatrix} 1 & \rho \\ \rho & 1 \end{bmatrix}$ olan blok köşegen matrisin $n$ katıdır. Özdeğerleri $n$, $n(1 + \rho)$ ve $n(1 - \rho)$'dur, dolayısıyla
$$ \kappa_2(X) = \sqrt{\frac{1 + \rho}{1 - \rho}} = \sqrt{\frac{1.8645}{0.1355}} = 3.71 $$
olur; burada $\rho = 0.8645$, ağırlık ile beygir gücünün korelasyonudur. Hiçbir birim ya da başlangıç noktası değişikliği bunu ortadan kaldırmaz ve Bölüm 4 böyle tasarımları ele alır.

::: check chk:linm-computing
1. $X^{\mathsf T} X$ matrisinin koşul sayısı neden $\kappa_2(X)^2$'dir?
2. $x = (0, 2)$ için $\kappa_2([\mathbf{1} \ x])$'i @eq:linm-centring ile bulun.
3. Ağırlığı merkezlediğimizde $\hat\beta_0$, $\hat\beta_1$ ve artıklardan hangileri değişir?
:::
