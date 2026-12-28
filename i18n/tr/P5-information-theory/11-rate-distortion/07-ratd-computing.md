---
title: Fonksiyonun hesaplanması
source: content/P5-information-theory/11-rate-distortion/07-ratd-computing.md
source_hash: "a5a1acee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bozulma tablosunun $R(D)$ için kısa bir formül vermesi gerekmez. Ama $R(D)$, doğrusal bir koşul altında dışbükey bir fonksiyonun en küçük değeridir, bu yüzden bir bilgisayar onu bulabilir. Önce koşulu kaldırırız. Her bozulma birimine, bit cinsinden, bir $s > 0$ bedeli koyar ve $I(p, W) + s \, d(p, W)$'nin en küçük değerini ararız.

@fig:ratd-slope anlamı gösteriyor. Bütün $(d(p, W), I(p, W))$ noktaları $R$ eğrisinin üzerinde ya da yukarısındadır. $I + s \, d = c$ olan test kanalları, eğimi $-s$ olan bir doğru üzerindedir. En küçük $c$, eğriye hâlâ değen en alttaki doğruya aittir.

::: figure fig:ratd-slope {fig=p5-ratd-slope width=0.8}
$p = 0.2$ olan paranın $R$ eğrisi ve eğimi $-\log 9 = -3.17$ olan teğeti. Doğru eğriye $D = 0.1$'de değer ve dikey ekseni $A(s) = 0.570$'te keser. Hiçbir test kanalı doğrunun altında değildir.
:::

## Dağılımlar üzerinden bir minimum

Cevaplar üzerinde bir $r$ dağılımı ve bir $s > 0$ eğimi için şöyle olsun:
$$ Z_r(x) = \sum_{\hat x} r(\hat x) \, 2^{-s \, d(x, \hat x)} , \qquad F(r) = - \sum_x p(x) \log Z_r(x) . $$ {#eq:ratd-free}
$d$ sonlu olduğundan $0 < Z_r(x) \le 1$'dir. $r$ dağılımı bir test kanalı da verir:
$$ W^r(\hat x \mid x) = \frac{r(\hat x) \, 2^{-s \, d(x, \hat x)}}{Z_r(x)} . $$ {#eq:ratd-tilted}
Bu kanal bozulması küçük olan cevapları yeğler; $s$ ne kadar büyükse bunu o kadar çok yapar.

::: theorem thm:ratd-slope (Bir eğim) {lean="none: not in Mathlib"}
$p$, $\mathcal{X}$ üzerinde bir dağılım, $d$ bir bozulma fonksiyonu ve $s > 0$ olsun.

1. Sonraki satırdaki en küçük değerler vardır ve eşittir:
$$ A(s) := \min_W \big( I(p, W) + s \, d(p, W) \big) = \min_r F(r) . $$ {#eq:ratd-slope}
$r$ en iyi bir dağılımsa $W^r$ en iyi bir matristir ve $r$ onun çıktısının dağılımıdır.
2. $A(0) = 0$ koyun. Her $D > D_{\min}$ için $R(D) = \max_{s \ge 0} \big( A(s) - s D \big)$'dir.
:::

::: proof
*Madde 1.* Bir $W$ matrisi ve bir $r$ dağılımı için, $\infty$ değerine izin vererek, $G(W, r) = \sum_x p(x) D(W_x \,\Vert\, r) + s \, d(p, W)$ olsun. $q$, $W$'nin çıktı dağılımı olsun. @lem:cpty-compensation gereğince
$$ G(W, r) = I(p, W) + s \, d(p, W) + D(q \,\Vert\, r) . $$ {#eq:ratd-g-one}
Demek ki sabit bir $W$ için en iyi $r$, $q$'dur ve en küçük değer $I(p, W) + s \, d(p, W)$'dir. Şimdi $r$'yi sabitleyin. $s \, d(x, \hat x) = -\log 2^{-s d(x, \hat x)}$ yerine koyar ve şunu elde ederiz:
$$ G(W, r) = \sum_x p(x) \sum_{\hat x} W(\hat x \mid x) \log \frac{W(\hat x \mid x)}{r(\hat x) \, 2^{-s d(x, \hat x)}} = F(r) + \sum_x p(x) \, D(W_x \,\Vert\, W^r_x) . $$ {#eq:ratd-g-two}
Demek ki sabit bir $r$ için en iyi $W$, $W^r$'dir ve en küçük değer $F(r)$'dir.

$r$ dağılımları kompakt bir küme oluşturur ve $F$ onun üzerinde süreklidir, bu yüzden en iyi bir $r$ vardır. Test kanalları da kompakt bir küme oluşturur, bu yüzden en iyi bir $W$ vardır. @eq:ratd-slope eşitliğinin iki tarafı da $G$'nin bütün $(W, r)$ çiftleri üzerinden en küçük değeridir, demek ki eşittirler. $r$ en iyiyse $W^r$, $I(p, W^r) + s \, d(p, W^r) + D(q \,\Vert\, r) = F(r) = A(s)$ sağlar. İlk iki terimin toplamı en az $A(s)$'dir. Demek ki $D(q \,\Vert\, r) = 0$, yani $q = r$'dir ve $W^r$ en iyisidir.

*Madde 2.* $W$, $D$ için en iyi bir matris olsun. $s > 0$ için $A(s) \le I(p, W) + s \, d(p, W) \le R(D) + sD$'dir ve $s = 0$ için bu açıktır. Demek ki bütün $s \ge 0$ için $R(D) \ge A(s) - sD$'dir.

Eşitlik için $(D, R(D))$'den geçen ve eğrinin altında kalan bir doğruya ihtiyacımız var. $D_1 < D < D_2$ için dışbükeylik, $D_1$'den $D$'ye olan eğimin en çok $D$'den $D_2$'ye olan eğim kadar olduğunu söyler. $-s$, birinci türden eğimlerin supremumu olsun. O zaman bütün $D' \ge D_{\min}$ için $R(D') \ge R(D) - s(D' - D)$'dir. $R$ artmadığı için $s \ge 0$'dır. Bozulması $D'$ olan her $W$ matrisi için $I(p, W) + s D' \ge R(D') + s D' \ge R(D) + sD$ elde ederiz. Demek ki $A(s) \ge R(D) + sD$'dir.
:::

Bir $r$ dağılımının en iyisi olduğunu nasıl görürüz? Kapasite için @thm:cpty-kkt teoremindeki test vardı. Burada durum benzerdir. Her cevap için şöyle olsun:
$$ c_r(\hat x) = \sum_x p(x) \, \frac{2^{-s \, d(x, \hat x)}}{Z_r(x)} . $$ {#eq:ratd-factor}
O zaman $\sum_{\hat x} r(\hat x) c_r(\hat x) = \sum_x p(x) \frac{Z_r(x)}{Z_r(x)} = 1$'dir.

::: theorem thm:ratd-kkt (En iyi dağılım için test) {lean="none: not in Mathlib"}
Bir $r$ dağılımı @eq:ratd-slope içinde ancak ve ancak bütün $\hat x$ cevapları için $c_r(\hat x) \le 1$ ise en iyidir. O zaman $r(\hat x) > 0$ olan her cevap için $c_r(\hat x) = 1$'dir. Her $r$ dağılımı için
$$ F(r) - A(s) \le \log \max_{\hat x} c_r(\hat x) . $$ {#eq:ratd-stop}
:::

::: proof
$r$ ve $r'$ dağılımlar olsun. Logaritma için Jensen eşitsizliği (@prop:jensen-finite) gereğince
$$ F(r) - F(r') = \sum_x p(x) \log \frac{Z_{r'}(x)}{Z_r(x)} \le \log \sum_x p(x) \frac{Z_{r'}(x)}{Z_r(x)} = \log \sum_{\hat x} r'(\hat x) \, c_r(\hat x) . $$
Son toplam en çok $c_r$'nin maksimumudur. En iyi bir $r'$ için bu @eq:ratd-stop eşitsizliğidir. Demek ki her yerde $c_r \le 1$ olması $F(r) \le A(s)$ verir.

Tersine, $r$ en iyi olsun. Ağırlığın bir $\lambda$ kısmını bir $\hat x$ cevabına taşıyın, yani $r_\lambda = (1 - \lambda) r + \lambda \delta_{\hat x}$ alın. O zaman $Z_{r_\lambda}(x) = Z_r(x) + \lambda (2^{-s d(x, \hat x)} - Z_r(x))$'tir ve $F(r_\lambda)$'nın $\lambda = 0$'daki türevi şudur:
$$ - \log e \, \sum_x p(x) \, \frac{2^{-s d(x, \hat x)} - Z_r(x)}{Z_r(x)} = - \log e \, \big( c_r(\hat x) - 1 \big) . $$
Bu negatif olamaz, demek ki $c_r(\hat x) \le 1$'dir. $c_r$'nin $r$ altındaki ortalaması 1'dir, bu yüzden $r > 0$ olan her yerde $c_r = 1$'dir.
:::

::: example ex:ratd-unknown (“Bilinmiyor” cevabı)
Hilesiz bir bite 0, 1 ya da “?” cevabı verilebilir. Doğru bir cevabın maliyeti 0, “?” işaretinin maliyeti 1, yanlış bir bitin maliyeti 3'tür. Ne zaman “?” demeliyiz?

$z = 2^{-s}$ yazın. Simetri gereğince $r$ her bite $u$ ağırlığını, “?” işaretine $1 - 2u$ ağırlığını versin. O zaman iki $x$ için de $Z_r(x) = u(1 + z^3) + (1 - 2u) z$'dir. Bir bitin çarpanı $\frac{1 + z^3}{2 Z_r}$, “?” işaretinin çarpanı $\frac z{Z_r}$'dir. Demek ki $1 + z^3$ ile $2z$'yi karşılaştırırız. $(z - 1)(z^2 + z - 1) = 0$ ise eşittirler; $s > 0$ için bu, $z = \frac{\sqrt 5 - 1}2 = 0.618$ ve $s = 0.694$ demektir.

Daha büyük bir $s$ için en iyi dağılımda $u = \frac12$'dir ve “?” ortaya çıkmaz. Daha küçük bir $s$ için en iyi dağılım her zaman “?” der. $s = 0.694$'te $[0, \frac12]$ içindeki her $u$ testi geçer. Demek ki $R$ eğrisinin bu eğimde düz bir parçası vardır. Bu parça $1 - h(\frac D3)$ eğrisi üzerindeki $(0.573, 0.296)$ noktasından $(1, 0)$ noktasına gider. Bu parçada iki tür cevabın bir karışımı en iyisidir.
:::

## Yineleme

İspattaki iki minimum nasıl hesap yapılacağını gösterir. Herhangi bir $r$ dağılımı alın, onun için en iyi $W$'ye, sonra bu $W$ için en iyi $r$'ye gidin. Richard Blahut bu yöntemi, kapasite için olanla birlikte, 1972'de buldu [@blahut1972]. Yeni dağılım $\sum_x p(x) W^r(\hat x \mid x) = r(\hat x) \, c_r(\hat x)$'tir. Demek ki bir adım her ağırlığı çarpanıyla çarpar.

```go file=examples/P5/distortion/distortion.go region=step
// Step returns the law after r in the iteration for the source p, the table d
// and the slope -s. It also returns F(r) and a lower bound for the least
// value of F.
func Step(p []float64, d [][]float64, s float64, r []float64) (next []float64, value, low float64) {
    c := make([]float64, len(r)) // the factors
    for x, row := range d {
        z := 0.0
        for a, w := range r {
            z += w * math.Exp2(-s*row[a])
        }
        value -= p[x] * math.Log2(z)
        for a := range r {
            c[a] += p[x] * math.Exp2(-s*row[a]) / z
        }
    }
    next = make([]float64, len(r))
    most := 0.0
    for a, w := range r {
        next[a] = w * c[a]
        most = max(most, c[a])
    }
    return next, value, value - math.Log2(most)
}
```

::: theorem thm:ratd-blahut (Blahut'un yinelemesi) {lean="none: not in Mathlib"}
$s > 0$ olsun, $r_1$, $\hat{\mathcal{X}}$ üzerindeki düzgün dağılım olsun ve $r_{t+1}(\hat x) = r_t(\hat x) \, c_{r_t}(\hat x)$ olsun. Bütün ağırlıklar pozitif kalır, $F(r_{t+1}) \le F(r_t)$'dir ve her $t \ge 1$ için
$$ 0 \le F(r_t) - A(s) \le \frac{\log \lvert \hat{\mathcal{X}} \rvert}t . $$ {#eq:ratd-blahut}
:::

::: proof
*Hiçbir adım yukarı gitmez.* Her $c_r(\hat x)$ çarpanı pozitiftir, bu yüzden ağırlıklar pozitif kalır. $W_t = W^{r_t}$ olsun. Çıktı dağılımı $r_{t+1}$'dir. @eq:ratd-g-two ve @eq:ratd-g-one gereğince
$$ F(r_{t+1}) \le G(W_t, r_{t+1}) \le G(W_t, r_t) = F(r_t) . $$

*Bir adımın kazancı.* $r^*$ en iyi bir dağılım ve $Z^* = Z_{r^*}$ olsun. $r^*(\hat x) > 0$ olan bir cevap için $\pi(x \mid \hat x) = p(x) \, 2^{-s d(x, \hat x)} / Z^*(x)$ sayılarının toplamı $c_{r^*}(\hat x) = 1$'dir. Demek ki $\mathcal{X}$ üzerinde bir dağılım oluştururlar ve $\sum_{\hat x} r^*(\hat x) \, \pi(x \mid \hat x) = p(x)$'tir. $Z_t = Z_{r_t}$ ve her $\pi(\cdot \mid \hat x)$ dağılımı için Jensen eşitsizliği ile
$$ F(r_t) - A(s) = \sum_{\hat x} r^*(\hat x) \sum_x \pi(x \mid \hat x) \log \frac{Z^*(x)}{Z_t(x)} \le \sum_{\hat x} r^*(\hat x) \log \sum_x \frac{p(x) \, 2^{-s d(x, \hat x)}}{Z_t(x)} . $$
$x$ üzerinden son toplam $c_{r_t}(\hat x) = \frac{r_{t+1}(\hat x)}{r_t(\hat x)}$'tir.

*Adımlar üzerinden toplam.* Bunu $t = 1, \ldots, T$ için toplayın. Logaritmaların toplamı teleskopiktir:
$$ \sum_{t=1}^T \big( F(r_t) - A(s) \big) \le \sum_{\hat x} r^*(\hat x) \log \frac{r_{T+1}(\hat x)}{r_1(\hat x)} \le \log \lvert \hat{\mathcal{X}} \rvert , $$
çünkü $r_{T+1}(\hat x) \le 1$ ve $r_1(\hat x) = \frac1{\lvert \hat{\mathcal{X}} \rvert}$'dir. Farklar artmaz, bu yüzden sonuncusu en çok ortalamaları kadardır.
:::

Teorem $F(r_t)$ değeri hakkındadır. $r_t$ dağılımları hakkında bir iddiada bulunmaz. @eq:ratd-stop sınırı, @sec:cpty-blahut kısmındaki gibi, ne zaman duracağımızı söyler: her adımdan sonra $A(s)$'yi içeren bir aralık biliriz.

::: example ex:ratd-iteration (Para bir kez daha)
$p = 0.2$ ve $s = \log 9$ olsun. $r_1 = (0.5, 0.5)$ hilesiz başlangıcı için iki $x$'te de $Z_{r_1}(x) = \frac12 (1 + \frac19) = \frac59$'dur. Çarpanlar $\frac95 (0.8 + \frac{0.2}9) = 1.48$ ve $\frac95 (\frac{0.8}9 + 0.2) = 0.52$'dir, demek ki $r_2 = (0.74, 0.26)$'dır.

| $t$ | 1 | 2 | 3 | 5 | 10 | 20 |
| --- | --- | --- | --- | --- | --- | --- |
| $r_t(1)$ | 0.5 | 0.26 | 0.1820 | 0.1394 | 0.1257 | 0.1250 |
| $F(r_t)$ | 0.84800 | 0.61272 | 0.57840 | 0.57051 | 0.56993 | 0.56993 |
| alt sınır | 0.28240 | 0.46816 | 0.52760 | 0.55942 | 0.56939 | 0.56992 |

Limit $A(s) = 0.56993$'tür. $D = 0.1$ ile bu $R(0.1) = A(s) - 0.1 \, s = 0.56993 - 0.31699 = 0.2529$ verir; bu, @ex:ratd-coin içindeki değerdir.
:::

Bütün eğriyi çizmek için yinelemeyi birçok $s$ eğimi için çalıştırın. Her çalışma bir $r$ dağılımı, $W^r$ de eğriye yakın bir nokta verir.

::: check chk:ratd-computing
1. $p = 0.2$ olan para ve $s = \log 9$ için, $r = (0.875, 0.125)$ dağılımının en iyisi olduğunu @thm:ratd-kkt ile kontrol edin.
2. Bir çalışma $F(r) = 0.8132$ ve $\max c_r = 1.0007$ ile bitiyor. $A(s)$ hangi sayıların arasındadır?
3. 256 cevap varsa ve farkın en çok 0.01 olması gerekiyorsa @eq:ratd-blahut kaç adım ister?
4. @ex:ratd-unknown içinde yanlış bir bitin maliyeti 3 yerine 2 olsun. “?” ne zaman kullanılır?
:::
