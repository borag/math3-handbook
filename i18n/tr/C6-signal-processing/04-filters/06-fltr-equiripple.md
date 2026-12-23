---
title: "En büyük hatanın en küçüğü"
source: content/C6-signal-processing/04-filters/06-fltr-equiripple.md
source_hash: "0ae6b20e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

I. tipten bir filtrenin genliği $x = \cos \omega$'nın bir polinomudur. Derecesi $K$ olan bir polinom, bir aralıkta $1$'e, başka bir aralıkta $0$'a ne kadar yaklaşabilir?

## Kompakt bir küme üzerinde almaşma

C1, tek bir aralık için, en iyi polinomun hatasının dönüşümlü işaretleri olduğunu ispatladı (@thm:bap-equioscillation). Bu, her kompakt küme için ve bir ağırlıkla geçerlidir.

$r \ge 1$ olsun ve $X \subset \mathbb{R}$, en az $r + 1$ noktası olan bir kompakt küme olsun. $f$ ve $W$, $X$ üzerinde gerçek sürekli fonksiyonlar ve $W > 0$ olsun. Derecesi en çok $r - 1$ olan, dolayısıyla $r$ katsayısı olan bir $p$ polinomu için şunları alın:
$$ e(x) = W(x) \big( f(x) - p(x) \big), \qquad \lVert e \rVert = \max_{x \in X} \lvert e(x) \rvert , \qquad E = \min_p \lVert e \rVert . $$ {#eq:fltr-error}
Minimum, $\max_X W \lvert g \rvert$ normuyla $X$ üzerindeki sürekli fonksiyonlara uygulanan @thm:bap-existence gereğince vardır. $e(x_0), \dots, e(x_r)$'nin büyüklüğü $\lVert e \rVert$ ve işaretleri dönüşümlüyse, $e$'nin $X$'in $x_0 < x_1 < \dots < x_r$ noktalarında *almaştığını* söyleriz. $X$ üzerinde $e = 0$ ise $r + 1$ noktadan oluşan her küme geçerli sayılır.

::: proposition prop:fltr-lower-bound (Alt sınır) {lean="none: Mathlib has no de la Vallee Poussin bound for the error of a best polynomial approximation with alternating signs on a compact set"}
$p$'nin derecesi en çok $r - 1$ olsun ve $e(x_0), \dots, e(x_r)$, $X$'in $x_0 < \dots < x_r$ noktalarında, dönüşümlü işaretlerle, sıfırdan farklı olsun. O zaman $\min_i \lvert e(x_i) \rvert \le E$'dir.
:::

Bu, @prop:bap-de-la-vallee-poussin önermesini genişletir ve onu @exr:fltr-lower-bound alıştırmasında ispatlarsınız. Noktalar $X$'in farklı aralıklarında bulunabilir, çünkü bir polinom boşluklarda da tanımlıdır.

::: theorem thm:fltr-alternation (Kompakt küme üzerinde almaşma teoremi) {lean="none: Mathlib has no Chebyshev alternation theorem for best uniform approximation by polynomials on a compact set with a weight"}
$r$, $X$, $f$ ve $W$ yukarıdaki gibi olsun. Derecesi en çok $r - 1$ olan bir $p$ polinomunun hatası, ancak ve ancak $e$, $X$'in $r + 1$ noktasında almaşıyorsa en küçüktür, yani $\lVert e \rVert = E$'dir. Böyle tam olarak bir polinom vardır.
:::

Bu, **kompakt küme üzerinde almaşma teoremi**dir (alternation theorem on a compact set).

::: proof
*Almaşma yeterlidir.* $e = 0$ ise $E = 0$'dır ve $p$ en iyisidir. Aksi durumda @prop:fltr-lower-bound $\lVert e \rVert = \min_i \lvert e(x_i) \rvert \le E$ verir ve tanım gereği $E \le \lVert e \rVert$'dir.

*Almaşma gereklidir.* $p$ en iyi olsun. $E = 0$ ise ispatlanacak bir şey yoktur, bu yüzden $E > 0$ olsun. $X_+ = \{ e = E \}$ ve $X_- = \{ e = -E \}$ kümeleri kompakt ve ayrıktır ve en az biri boş değildir. $X_+ \cup X_-$'yi soldan sağa dolaşın ve, işaretin değiştiği yerde yeni bir koşu başlayacak biçimde, koşulara kesin. İki kümenin uzaklığı pozitiftir, dolayısıyla koşuların $k$ sayısı sonludur. $k \ge r + 1$ ise ardışık $r + 1$ koşunun her birinden bir nokta almaşmayı verir.

$k \le r$ olduğunu varsayın. Herhangi iki komşu koşunun kesin olarak arasında birer tane olmak üzere $z_1 < \dots < z_{k-1}$ sayılarını seçin.
$$ q(x) = \pm (z_1 - x)(z_2 - x) \cdots (z_{k-1} - x) $$
polinomunun derecesi $k - 1 \le r - 1$'dir. İşaretini tam olarak koşuların arasında değiştirir, dolayısıyla öndeki işaret doğru seçilince $X_+ \cup X_-$ üzerinde $e(x)\, q(x) > 0$'dır. Küçük $\varepsilon > 0$ için $p + \varepsilon q$'nun $p$'den daha iyi olduğunu gösteriyoruz. Bunun hatası $e - \varepsilon W q$'dur.

$X_0 = \{ x \in X : e(x)\, q(x) \le 0 \}$ kümesi kompakttır ve üzerinde $\lvert e \rvert < E$'dir. Demek ki bir $E' < E$ ile $X_0$ üzerinde $\lvert e \rvert \le E'$'dür. $\varepsilon$'u, $X$ üzerinde $\varepsilon W \lvert q \rvert < E - E'$ olacak kadar küçük seçin. O zaman $X_0$ üzerinde $\lvert e - \varepsilon W q \rvert < E$'dir. $X$'in öteki noktalarında $e$ ve $\varepsilon W q$ sayılarının işareti aynıdır ve bunlar $0$ değildir. Demek ki
$$ \lvert e - \varepsilon W q \rvert < \max( \lvert e \rvert, \varepsilon W \lvert q \rvert ) \le E . $$
Dolayısıyla kompakt $X$ kümesinin her yerinde $\lvert e - \varepsilon Wq \rvert < E$'dir ve maksimumu $E$'den küçüktür. Bu, $p$'nin seçimiyle çelişir.

*Biriciklik.* $p_1$ ve $p_2$, hataları $e_1$ ve $e_2$ olan en iyi polinomlar olsun. $\frac12 (p_1 + p_2)$ ortalamasının hatası $\frac12 (e_1 + e_2)$'dir, dolayısıyla o da en iyidir. Onun $r + 1$ almaşma noktasında $\frac12 (e_1 + e_2) = \pm E$'dir. $\lvert e_1 \rvert, \lvert e_2 \rvert \le E$ olduğundan ikisi de aynı işaretle $\pm E$'ye eşittir ve $r + 1$ noktada $p_1 = p_2$'dir. Derecesi en çok $r - 1$ olan, sıfırdan farklı bir polinomun en çok $r - 1$ sıfırı vardır, dolayısıyla $p_1 = p_2$'dir. $E = 0$ ise $X$ üzerinde $p_1 = f = p_2$'dir ve aynı sayma uygulanır.
:::

::: example ex:fltr-two-intervals (Üç katsayılı filtre)
$W = 1$ ile $[0, \frac{\pi}{3}]$ ve $[\frac{2\pi}{3}, \pi]$ bantlarını alın. $x$ değişkeninde $X = [-1, -\frac12] \cup [\frac12, 1]$'dir; solda $f = 0$, sağda $f = 1$'dir. $p(x) = \frac12 + ax$ için $1$ ve $\frac12$'deki hatalar $\frac12 - a$ ve $\frac12 - \frac a2$'dir. $a = \frac23$ için bunların büyüklükleri eşit, işaretleri zıttır. $e = f - p$ hatası her aralıkta doğrusaldır, dolayısıyla uçlarda en büyüktür:

| $x$ | $-1$ | $-\frac12$ | $\frac12$ | $1$ |
| --- | --- | --- | --- | --- |
| $f(x)$ | $0$ | $0$ | $1$ | $1$ |
| $p(x)$ | $-\frac16$ | $\frac16$ | $\frac56$ | $\frac76$ |
| $e(x)$ | $\frac16$ | $-\frac16$ | $\frac16$ | $-\frac16$ |

Hata dört noktada almaşır. Derecenin 1 olması $r = 2$ demektir ve üç nokta yeter. Demek ki $p$, derecesi 1 olan en iyi polinomdur ve derecesi 2 olanların da en iyisidir. @eq:fltr-type-one gereğince filtre katsayıları $(\frac13, \frac12, \frac13)$'tür. Kesilmiş ideal filtre $(\frac1\pi, \frac12, \frac1\pi)$'nin hatası daha büyüktür: $\frac12 - \frac1\pi = 0.182$.
:::

Bir alçak geçiren filtre için $X = [-1, \cos \omega_s] \cup [\cos \omega_p, 1]$ ve $r = K + 1$'dir. En iyi hatanın aynı yükseklikte en az $K + 2$ ekstrem noktası vardır. Böyle bir filtreye **eşit dalgalanmalı filtre** (equiripple filter) denir. Her bantta sabit bir ağırlık iki hatanın oranını belirler: geçirme bandında $W = 1$ ve durdurma bandında $W = \frac{\delta_p}{\delta_s}$ ile en büyük hataların oranı $\delta_p : \delta_s$'dir.

## Değiş tokuş yöntemi

C1'in [[remez-algorithm|Remez algoritması]] almaşma noktalarını arar. Onu bantlardaki çok sayıda frekanstan oluşan sonlu bir $X$ kümesi üzerinde çalıştırıyoruz. Bu küme kompakttır, dolayısıyla @thm:fltr-alternation uygulanır.

::: algorithm alg:fltr-exchange (Değiş tokuş yöntemi)
**Girdi:** $f(x)$ ve $W(x)$ değerleriyle sonlu bir $X$ kümesi ve katsayıların $r$ sayısı.

1. $X$'in $r + 1$ noktasını, $x_0 < \dots < x_r$'yi, yani referansı seçin
2. derecesi en çok $r - 1$ olan $p$'yi ve bir $\delta$ sayısını, $i = 0, \dots, r$ için $W(x_i) \big( f(x_i) - p(x_i) \big) = (-1)^i \delta$ olacak biçimde bulun
3. $X$ üzerinde $e = W(f - p)$'yi hesaplayın; bir tolerans farkıyla $\lVert e \rVert = \lvert \delta \rvert$ ise durun
4. $X$'in $\lvert e \rvert \ge \lvert \delta \rvert$ olan noktalarını tutun. $e$'nin işareti aynı olan komşuları koşular hâlinde gruplayın ve her koşudan $\lvert e \rvert$'si en büyük olan noktayı alın
5. $r + 1$'den çok nokta olduğu sürece birinci ile sonuncudan $\lvert e \rvert$'si küçük olanı atın; kalan noktalarla 2. adıma gidin

**Çıktı:** $p$ ve hatanın $\lvert \delta \rvert$ düzeyi.
:::

2\. adım için $\mu_i = \prod_{j \ne i} \frac{1}{x_i - x_j}$ koyun. $x_0, \dots, x_r$'de interpolasyon için Lagrange formülü, $\sum_i \mu_i\, p(x_i)$'nin $x^r$'nin katsayısı olduğunu gösterir, dolayısıyla derecesi en çok $r - 1$ olan bir polinom için bu $0$'dır. Bu, $p$'yi denklemlerden çıkarır:
$$ \delta = \frac{\sum_i \mu_i\, f(x_i)}{\sum_i (-1)^i \mu_i / W(x_i)} . $$ {#eq:fltr-level}
$\mu_i$'lerin işaretleri dönüşümlüdür, dolayısıyla paydanın bütün terimlerinin işareti aynıdır ve payda $0$ değildir. Sonra $p$, interpolasyonla bulunur.

```go file=examples/C6/filters/exchange.go region=level
m := len(idx)
mu, y := make([]float64, m), make([]float64, m)
num, den, s := 0.0, 0.0, 1.0
for i, a := range idx {
    mu[i] = 1
    for j, b := range idx {
        if j != i {
            mu[i] /= 2 * (x[a] - x[b])
        }
    }
    num += mu[i] * f[a]
    den += mu[i] * s / v[a]
    s = -s
}
d = num / den
```

$2$ çarpanı $\mu_i$'leri iyi bir aralıkta tutar ve $\delta$'da sadeleşir. `v` dilimi ağırlıkları içerir.

**Yöntem neden durur.** $\delta \ne 0$ olsun ve 3. adımın durdurmadığını varsayın. Eski referans noktalarında $\lvert e \rvert = \lvert \delta \rvert$'dır ve işaretler dönüşümlüdür. Demek ki en az $r + 1$ koşu vardır ve 5. adım, işaretleri dönüşümlü $r + 1$ tane $x_i'$ noktasıyla biter. Bunlardan biri için $\lvert e(x_i') \rvert = \lVert e \rVert > \lvert \delta \rvert$'dır, çünkü daha küçük bir uç varken en büyük bir değer hiç atılmaz. $\delta'$ bir sonraki düzey, $\mu_i'$ yeni çarpımlar olsun. @eq:fltr-level içinde $f$'nin yerine $f - p$ koyabiliriz; bu, paydaki toplamı değiştirmez. Demek ki
$$ \lvert \delta' \rvert = \frac{\sum_i \lvert \mu_i' \rvert\, \lvert e(x_i') \rvert / W(x_i')}{\sum_i \lvert \mu_i' \rvert / W(x_i')} . $$ {#eq:fltr-level-grows}
Bu, en az $\lvert \delta \rvert$ olan sayıların ağırlıklı bir ortalamasıdır ve bunlardan biri daha büyüktür. Düzey her adımda büyür, dolayısıyla hiçbir referans geri gelmez. Sonlu bir kümenin sonlu sayıda referansı vardır ve yöntem durur. Sonunda $e$ referansta almaşır ve @thm:fltr-alternation gereğince $p$, $X$ üzerindeki en iyi polinomdur. İlk referans $\delta = 0$ verirse başka birini seçin.

$X$ kümesi bantların bir parçasıdır. Demek ki $\lvert \delta \rvert$, bantların bütünü üzerindeki en küçük hata için bir alt sınırdır ve $p$'nin bantların bütünü üzerindeki en büyük hatası bir üst sınırdır.

::: example ex:fltr-equiripple (33 ve 67 katsayı)
@ex:fltr-kaiser örneğindeki bantlar ve 33 katsayı için $K = 16$ ve $r = 17$'dir. Birkaç adım sonra düzey $0.02128$, yani $-33.44$ dB'dir. Hatanın dönüşümlü işaretli 18 ekstremumu vardır (@fig:fltr-equiripple). Bunların dördü bantların uçlarıdır.

Bantlar $\frac{\pi}{2}$ çevresinde simetriktir. Demek ki $p(x)$ ile birlikte $1 - p(-x)$ de bir en iyi polinomdur ve biriciklik $p(x) + p(-x) = 1$ verir. $p$'nin, $\frac12$ sabiti dışında, üssü çift sayı olan bütün kuvvetleri yok olur ve $a_{16}$ katsayısı da yok olur. Uçlardaki iki filtre katsayısı $0$'dır ve 31 katsayı aynı işi görür.

67 katsayıyla düzey $-60.99$ dB'dir; bu, belirtimimiz için yeter. Tek sayı olan 65 ve 63, $-58.01$ dB verir.
:::

::: figure fig:fltr-equiripple {fig=c6-fltr-equiripple width=1}
$0.45\pi$'ye kadar ve $0.55\pi$'den başlayan bantlar için 33 katsayılı en iyi filtre. (a) Genlik. (b) Geçirme bandında $1 - A$, durdurma bandında $-A$ hatası. 18 ekstremumun hepsinin yüksekliği $0.0213$'tür.
:::

::: example ex:fltr-three-methods (Üç yöntem, tek bir belirtim)
Yalnızca tek sayı olan katsayı sayılarını hesaba katıyoruz. 60 dB için değiş tokuş yöntemi 67, pencere 75, en küçük kareler 83 katsayı gerektirir (@fig:fltr-lengths). @thm:fltr-alternation gereğince 65 katsayılı, I. tipten hiçbir filtre bunu yapamaz.

Telefon için Kaiser kuralı 40 dB'de 99 katsayı verdi, değiş tokuş yöntemi ise 87 katsayı gerektirir. Gecikmesi $43$ örnek ya da $5.4$ milisaniyedir.
:::

::: figure fig:fltr-lengths {fig=c6-fltr-lengths width=0.72}
$0.45\pi$'ye kadar ve $0.55\pi$'den başlayan bantlar için üç tasarımın zayıflaması, katsayı sayısına karşı. Her pencerenin biçimi, kendi uzunluğu için Kaiser kuralından gelir. İnce doğru 60 dB'dedir.
:::

::: check chk:fltr-equiripple
1. $W = 1$ ile $X = [0, 1] \cup [2, 3]$ üzerinde $f(x) = x$ için en iyi sabiti bulun. Hata nerede almaşır?
2. $K = 3$ olan bir filtre için ağırlıklı bir hatanın, $X$'in artan beş noktasındaki değerleri $0.2, -0.1, 0.3, -0.2, 0.15$'tir. En küçük $E$ hatası için bundan ne çıkar?
3. @thm:fltr-alternation neden $X$'in en az $r + 1$ noktası olması koşulunu gerektirir?
:::
