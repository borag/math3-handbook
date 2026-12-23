---
title: "Temel yenileme teoremi"
source: content/P4-stochastic-processes/07-renewal-theory/03-renw-elementary.md
source_hash: "2d64c608"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$N_t / t$'nin hemen hemen kesin yakınsaması, tek başına, $U(t)/t$ ortalamalarının limitini vermez. Wald özdeşliği verir.

::: theorem thm:renw-elementary (Temel yenileme teoremi) {lean="none: the proof joins the strong law with Wald's identity and the case of infinite mean, a long argument that is not in Lean yet"}
Her yenileme süreci için $t \to \infty$ iken $\dfrac{U(t)}{t} \to \dfrac1\mu$'dür. Bu, **temel yenileme teoremi**dir (elementary renewal theorem) ve $\mu = \infty$ için de geçerlidir.
:::

::: proof
*Alt sınır.* $\mu < \infty$ olsun. $S_{N_t + 1} > t$ olduğundan @eq:renw-wald $\mu (U(t) + 1) > t$ verir. Dolayısıyla $U(t)/t > 1/\mu - 1/t$ ve $\liminf U(t)/t \ge 1/\mu$'dür. $\mu = \infty$ için bu sınır aşikârdır.

*Üst sınır.* $t$'yi kapsayan boşluk uzun olabilir, dolayısıyla boşlukları keseriz. $c > 0$ olsun ve ortalaması $\mu_c \in (0, c]$ olan $X_n^c = \min(X_n, c)$'yi alalım. Bunlar, sayıları $N_t^c$ ve yenileme fonksiyonu $U^c$ olan bir $(S_n^c)$ yenileme sürecinin boşluklarıdır. Daha kısa boşluklar daha çok yenileme verir, dolayısıyla $N_t \le N_t^c$'dir. $S^c_{N^c_t} \le t$ olduğundan $t$'den sonraki yenileme en geç $t$'den $c$ sonra gelir. Kesilmiş boşluklar için @eq:renw-wald gereğince $\mu_c \, (U^c(t) + 1) = \mathbb{E}[S^c_{N^c_t + 1}] \le t + c$'dir. Dolayısıyla her $c$ için $U(t) \le U^c(t) \le (t + c)/\mu_c$ ve $\limsup U(t)/t \le 1/\mu_c$'dir. $c \to \infty$ iken monoton yakınsaklık gereğince $\mu_c \to \mu$'dür.
:::

@fig:renw-function içinde $U(t) - t/\mu$ farkının bir limiti vardır. Bunu görmek için $U$ için bir denkleme ihtiyacımız var.

## Yenileme denklemi

İlk boşluğa bakın. $X_1 > t$ ise $N_t = 0$'dır. $X_1 = x \le t$ ise $N_t$, $1$ ile $X_1$'de başlayan sürecin $t - x$'e kadarki sayısının toplamıdır ve bu sürecin dağılımı aynıdır. $X$'in $F$ dağılım fonksiyonuyla şunu elde ederiz:
$$ U(t) = F(t) + \mathbb{E}\big[U(t - X) \, \mathbf{1}_{\{X \le t\}}\big] . $$ {#eq:renw-function-equation}
Başka birçok ortalama böyle bir denklemi sağlar. Verilmiş bir $z : [0, \infty) \to \mathbb{R}$ fonksiyonu için bir **yenileme denklemi** (renewal equation) şudur:
$$ Z(t) = z(t) + \mathbb{E}\big[Z(t - X) \, \mathbf{1}_{\{X \le t\}}\big] \quad (t \ge 0) . $$ {#eq:renw-equation}
Bilinmeyen, $Z$ fonksiyonudur. $[0, \infty)$ üzerindeki bir fonksiyona, her $[0, t]$ aralığında sınırlıysa *yerel sınırlı* denir.

::: proposition prop:renw-equation (Yenileme denklemi) {lean="none: uniqueness for the renewal equation needs the convolution powers of the gap law, which are not in Lean yet"}
$z$ ölçülebilir ve yerel sınırlı olsun. O zaman @eq:renw-equation denkleminin yalnız bir ölçülebilir, yerel sınırlı çözümü vardır ve o şudur:
$$ Z(t) = \mathbb{E}\Big[\sum_{n=0}^{N_t} z(t - S_n)\Big] . $$ {#eq:renw-solution}
:::

::: proof
$T > 0$'ı sabitleyin ve $B = \sup_{[0, T]} |z|$ olsun. $t \le T$ için @eq:renw-solution içindeki toplamın, her birinin büyüklüğü en çok $B$ olan $N_t + 1$ terimi vardır. Dolayısıyla $|Z(t)| \le B (1 + U(T))$'dir ve $Z$ yerel sınırlıdır.

*Bir çözümdür.* $n = 0$ olan terim $z(t)$'dir. Ötekiler yalnızca $X_1 \le t$ ise ortaya çıkar. $X_1 = x \le t$ verildiğinde, $n \ge 1$ için $S_n - X_1$ zamanları aynı dağılımlı bir yenileme süreci oluşturur, dolayısıyla öteki terimlerin ortalaması $Z(t - x)$'tir. $X_1$'in dağılımı üzerinden integral alın.

*Yalnız bir çözüm vardır.* $D$, yerel sınırlı iki çözümün farkı olsun. $D(t) = \mathbb{E}[D(t - X) \mathbf{1}_{\{X \le t\}}]$ eşitliğini sağlar. Bunu, her seferinde yeni bağımsız bir boşlukla, $n$ kez uygularız ve $D(t) = \mathbb{E}[D(t - S_n) \mathbf{1}_{\{S_n \le t\}}]$ elde ederiz. Dolayısıyla $|D(t)| \le \sup_{[0, t]} |D| \cdot \mathbb{P}(S_n \le t)$'dir ve bu, $n \to \infty$ iken $0$'a yakınsar. Demek ki $D = 0$'dır.
:::

$X$'in bir $f$ yoğunluğu varsa denklem $Z(t) = z(t) + \int_0^t Z(t - s) f(s) \, ds$ biçimindedir. Bir ızgara üzerinde $t = mh$'deki değer yalnızca ondan önceki değerlere bağlıdır.

::: algorithm alg:renw-equation (Bir ızgara üzerinde bir yenileme denklemini çözme)
İntegralin yerine yamuk kuralı konur. Bilinmeyen $Z(mh)$, $s = 0$ olan terimde ortaya çıkar ve sol tarafa taşınır. Maliyet $n^2$ mertebesindedir.

```go file=examples/P4/renewal/renewal.go region=equation
// Equation solves Z(t) = z(t) + (integral of Z(t-s) f(s) over 0 < s < t) at the times 0, h, ..., nh, where f is the
// density of the gaps.
func Equation(z, f func(float64) float64, h float64, n int) []float64 {
    Z, d := make([]float64, n+1), make([]float64, n+1)
    for j := range d {
        d[j] = f(float64(j) * h)
    }
    Z[0] = z(0)
    for m := 1; m <= n; m++ {
        sum := Z[0] * d[m] / 2
        for j := 1; j < m; j++ {
            sum += Z[m-j] * d[j]
        }
        Z[m] = (z(float64(m)*h) + h*sum) / (1 - h*d[0]/2)
    }
    return Z
}
```
:::

::: lean alg:renw-equation
:::

Ortalaması $1$ olan üstel boşluklar için çözüm $U(t) = t$'dir. $h = 0.0025$ adımıyla program $[0, 10]$ üzerinde en çok $4 \cdot 10^{-5}$ hatayla doğrudur. Lambada $h = 0.1$, $0.05$ ve $0.01$ için hatalar $0.0124$, $0.0031$ ve $0.00012$'dir, dolayısıyla $h^2$ gibi azalırlar.

## Sayının dalgalanmaları

$S_n$ için merkezî limit teoremi, @eq:renw-inverse ile, $N_t$ için de bir merkezî limit teoremi verir.

::: corollary cor:renw-clt-counts (Yenileme sayıları için merkezî limit teoremi) {lean="none: the passage from the central limit theorem for the renewal times to the counts is long and is not in Lean yet"}
$0 < \sigma^2 = \operatorname{Var}(X) < \infty$ olsun. O zaman $t \to \infty$ iken
$$ \frac{N_t - t/\mu}{\sqrt{\sigma^2 t / \mu^3}} \to N(0, 1) \quad \text{dağılımda.} $$
:::

::: proof
$u \in \mathbb{R}$'yi sabitleyin ve $n = n(t)$, $n \ge t/\mu + u \sqrt{\sigma^2 t / \mu^3}$ olan en küçük doğal sayı olsun. Büyük $t$'ler için pozitiftir. Sonuçtaki oran ancak ve ancak $N_t < n$, yani $S_n > t$ ise $u$'dan küçüktür, çünkü $N_t$ bir doğal sayıdır. Şimdi $n = t/\mu + u \sqrt{\sigma^2 t/\mu^3} + O(1)$'dir, dolayısıyla $n \sim t/\mu$ ve
$$ \frac{t - n \mu}{\sigma \sqrt n} = \frac{- u \, \sigma \sqrt{t/\mu} + O(1)}{\sigma \sqrt n} \to -u . $$
Merkezî limit teoremi (@thm:clt) gereğince $(S_n - n \mu)/(\sigma \sqrt n)$'nin dağılım fonksiyonları $N(0, 1)$'inkine yakınsar. $\Phi$ limiti sürekli olduğundan düzgün yakınsarlar. Dolayısıyla
$$ \mathbb{P}(S_n > t) = \mathbb{P}\Big( \frac{S_n - n \mu}{\sigma \sqrt n} > \frac{t - n \mu}{\sigma \sqrt n} \Big) \to 1 - \Phi(-u) = \Phi(u) . $$
Bu, her $u$ için $\mathbb{P}(\text{oran} < u)$'nun yakınsamasıdır. $\Phi$ sürekli olduğundan dağılımda yakınsama çıkar.
:::

Lamba için $\sigma^2 = 2$ ve $\mu = 2$'dir, dolayısıyla $N_t$'nin varyansı $t/4$'e yakındır. On yılda lamba, $\sqrt{21.9} \approx 4.7$ standart sapmayla, $43.6$ yeni ampule ihtiyaç duyar. $52$ ampullük bir stok yaklaşık $0.97$ olasılıkla yeter (@exr:renw-stock).

::: check chk:renw-elementary
1. $Z(t) = \mathbb{P}(N_t \text{ çift sayıdır})$ olsun. $Z$ için, boşlukları $X_1 + X_2$ olan, @eq:renw-equation biçiminde bir denklem bulun. İkinci yenilemeye göre koşullayın.
2. Boşlukları kesmezsek @thm:renw-elementary teoremindeki üst sınırın ispatı nerede bozulur?
3. Boşluklar $[0, 1]$ üzerinde düzgün dağılımlıdır. $t \le 1$ için @eq:renw-function-equation denklemini çözün. İpucu: türev alın.
:::
