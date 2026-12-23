---
title: "Yaş, kalan ömür ve denetim paradoksu"
source: content/P4-stochastic-processes/07-renewal-theory/05-renw-age.md
source_hash: "d9917443"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$t$ anında bulduğumuz ampul kaç yaşındadır? $t$'yi kapsayan boşluk $X_{N_t + 1}$'dir. İki parçaya ayrılır ve uzunluğu $L_t$'dir:
$$ A_t = t - S_{N_t} , \qquad R_t = S_{N_t + 1} - t , \qquad L_t = A_t + R_t = X_{N_t + 1} . $$ {#eq:renw-age}
*Yaş*, yani $A_t$, son yenilemeden beri geçen süredir; *kalan ömür*, yani $R_t > 0$, bir sonraki yenilemeye kadar geçecek süredir. @fig:renw-age her ikisini $t$'nin fonksiyonları olarak gösterir.

::: figure fig:renw-age {fig=p4-renw-age width=1.0 panels=2}
@fig:renw-opening içindeki lambada bulunan ampulün yaşı (a) ve kalan ömrü (b). Yaş her yenilemede $0$'a düşer. Kalan ömür yeni boşluğun uzunluğuna sıçrar.
:::

::: algorithm alg:renw-simulate (Bir yenileme sürecini simüle etme)
Boşluklar, toplam $t$'yi geçene kadar çekilir. Son boşluk, $t$ anındaki yaşı ve kalan ömrü verir.

```go file=examples/P4/renewal/renewal.go region=simulate
// Simulate returns the renewal times in (0, t], and the age and the residual life at the time t.
func Simulate(rng *rand.Rand, gap Law, t float64) (times []float64, age, residual float64) {
    last := 0.0
    for {
        next := last + gap(rng)
        if next > t {
            return times, t - last, next - t
        }
        times = append(times, next)
        last = next
    }
}
```
:::

::: lean alg:renw-simulate
:::

::: proposition prop:renw-age-limit (Yaşın ve kalan ömrün limit dağılımları) {lean="none: the proof rests on the key renewal theorem, which is not in Lean yet"}
$X$'in dağılımı aritmetik olmasın ve $\mu < \infty$ olsun.

1. $a, r \ge 0$ için
$$ \mathbb{P}(A_t > a, \ R_t > r) \to \frac1\mu \int_{a + r}^{\infty} \mathbb{P}(X > s) \, ds \quad \text{şu limitte: } t \to \infty . $$ {#eq:renw-joint}
Dolayısıyla $A_t$ ve $R_t$'nin ikisi de dağılımda, $[0, \infty)$ üzerinde yoğunluğu $\mathbb{P}(X > s)/\mu$ olan dağılıma yakınsar.
2. $x \ge 0$ için $\mathbb{P}(L_t \le x) \to \mathbb{E}\big[X \, \mathbf{1}_{\{X \le x\}}\big] / \mu$'dür.
3. $\mathbb{E}[X^2] < \infty$ ise
$$ \mathbb{E}[A_t] \to \frac{\mathbb{E}[X^2]}{2\mu} , \qquad \mathbb{E}[R_t] \to \frac{\mathbb{E}[X^2]}{2\mu} , \qquad U(t) - \frac t\mu \to \frac{\mathbb{E}[X^2]}{2\mu^2} - 1 . $$ {#eq:renw-mean-residual}
:::

::: proof
$g(a, x) \ge 0$, bir $a$ yaşının ve bir boşluğun $x > a$ uzunluğunun ölçülebilir bir fonksiyonu olsun ve $Z(t) = \mathbb{E}[g(A_t, L_t)]$ olsun. $t$'ye kadarki yenilemelerin $n$ sayısına göre ayırın. $\{S_n \le t < S_{n+1}\}$ üzerinde $A_t = t - S_n$ ve $L_t = X_{n+1}$'dir ve $X_{n+1}$, $S_n$'den bağımsızdır. Dolayısıyla
$$ Z(t) = \sum_{n=0}^{\infty} \mathbb{E}\big[z(t - S_n) \, \mathbf{1}_{\{S_n \le t\}}\big] , \qquad z(s) = \mathbb{E}\big[g(s, X) \, \mathbf{1}_{\{X > s\}}\big] , $$ {#eq:renw-age-z}
ve bu, @eq:renw-solution çözümüdür. Aşağıdaki her hâlde $z$, @lem:renw-dri-monotone içindeki gibi iki fonksiyonun farkıdır, dolayısıyla @thm:renw-key uygulanır ve limit $\frac1\mu \int_0^\infty z(s) \, ds$'dir.

1. $b > a$ ve $y - b > r$ ise $g(b, y) = 1$, aksi hâlde $g(b, y) = 0$ olsun. O zaman $z(s) = \mathbf{1}_{\{s > a\}} \mathbb{P}(X > s + r)$'dir. Bu, azalan $\mathbb{P}(X > s + r)$ fonksiyonu eksi azalan $\mathbf{1}_{\{s \le a\}} \mathbb{P}(X > s + r)$ fonksiyonudur ve $\int_0^\infty \mathbb{P}(X > s) \, ds = \mu$ sonludur. $z$'nin integrali $\int_{a + r}^\infty \mathbb{P}(X > s) \, ds$'dir. $R_t > 0$ ve $\mathbb{P}(A_t > 0) \to 1$ olduğundan $r = 0$ ve $a = 0$ hâlleri iki dağılımı verir.
2. $g(b, y) = \mathbf{1}_{\{y \le x\}}$ olsun. O zaman $z(s) = \mathbb{P}(s < X \le x)$, $s$'ye göre azalandır ve integrali $\mathbb{E}[X \mathbf{1}_{\{X \le x\}}]$'dir.
3. $g = x - a$ için $z(s) = \mathbb{E}[(X - s)^+]$ elde ederiz; bu, integrali $\frac12 \mathbb{E}[X^2]$ olan azalan bir fonksiyondur. $g = x$ için $z(s) = \mathbb{E}[X \mathbf{1}_{\{X > s\}}]$ elde ederiz; bu, integrali $\mathbb{E}[X^2]$ olan azalan bir fonksiyondur. Dolayısıyla $\mathbb{E}[L_t] \to \mathbb{E}[X^2]/\mu$'dür ve $\mathbb{E}[A_t] = \mathbb{E}[L_t] - \mathbb{E}[R_t]$ birinci limiti verir. Üçüncüsü @eq:renw-count-residual eşitliğinden çıkar.
:::

## Sonucu okumak

$L_t$'nin limit dağılımının basit bir biçimi vardır. $X$'in yoğunluğu $f$ ise limitin yoğunluğu $x f(x)/\mu$'dür. Uzunluğu $x$ olan bir boşluk, $x$ ile orantılı bir şansla bulunur; bu, $X$'in büyüklük yanlı dağılımıdır. @eq:renw-joint gereğince $t$ noktası o zaman boşlukta düzgün dağılımlıdır: $x$ uzunluğu verildiğinde yaş, limitte, $[0, x]$ üzerinde düzgün dağılımlıdır (@exr:renw-uniform-split).

$\mathbb{E}[X^2] = \mu^2 + \sigma^2$ olduğundan @eq:renw-mean-residual içindeki limitler şunlardır:
$$ \mathbb{E}[R_t] \to \frac\mu2 \Big( 1 + \frac{\sigma^2}{\mu^2} \Big) , \qquad \mathbb{E}[L_t] \to \mu + \frac{\sigma^2}{\mu} . $$ {#eq:renw-inspection}
Bu, genel bir dağılım için denetim paradoksudur. Boşluklar sabit olmadıkça ortalama bekleme $\mu/2$'den fazladır. $\sigma = \mu$ olan üstel boşluklar için $\mu$'ye eşittir. Daha değişken boşluklar için bütün bir ortalama boşluktan daha uzundur.

::: example ex:renw-lamp-inspection (Lambadaki ampul)
Gama ömürleri için $\mu = 2$ ve $\mathbb{E}[X^2] = 6$'dır. Limitler $\mathbb{E}[A_t] \to \frac32$, $\mathbb{E}[R_t] \to \frac32$ ve $\mathbb{E}[L_t] \to 3$'tür; Kısım 7.1'de simüle edilen değerler ise $1.494$, $1.501$ ve bunların $2.995$ toplamıdır. Ayrıca $U(t) - t/2 \to \frac68 - 1 = -\frac14$'tür; bu, $43.8$ ile $43.55$ arasındaki sabittir.

Büyüklük yanlı yoğunluk $\frac12 x \cdot x e^{-x}$'tir, yani şekli $3$ olan gama yoğunluğudur. Demek ki bulduğumuz ampulün ömrü iki değil, üç üstel evrenin ömrüdür (@fig:renw-inspection). Kalan ömrün limit yoğunluğu $\frac12 (1 + s) e^{-s}$'dir.
:::

::: figure fig:renw-inspection {fig=p4-renw-inspection width=1.0 panels=2}
Tipik ampul ve bulunan ampul. (a) $20000$ yeni ampulün ömürlerinin histogramı, $x e^{-x}$ yoğunluğuyla. (b) Simüle edilmiş $20000$ lambada $50$ anında yanan ampullerin ömürleri, büyüklük yanlı $\frac12 x^2 e^{-x}$ yoğunluğuyla. Kesikli çizgiler $2$ ve $3$ ortalamalarını işaretler.
:::

::: check chk:renw-age
1. Limitte, lambadaki ampul hangi olasılıkla 1'den yaşlıdır?
2. Boşlukların dağılımı, $\mu = \frac12$ olmak üzere, $\mathbb{P}(X > x) = (1 + x)^{-3}$'tür. $R_t$'nin limit dağılımını bulun. Ortalaması sonlu mudur?
3. @prop:renw-age-limit önermesindeki dağılım neden aritmetik olmamalıdır? Boşluklar ve $t$ doğal sayı iken $A_t$'ye bakın.
:::
