---
title: Moment üreten fonksiyonlar
source: content/P1-probability/09-generating-functions-and-transforms/04-gf-mgf.md
source_hash: "42ee8a62"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir olasılık üreten fonksiyon, $\{0, 1, 2, \ldots\}$ içindeki değerleri ister. Bir bekleme süresi ya da bir ölçüm herhangi bir gerçek değeri alabilir. $\mathbb{E}[s^X]$ ifadesinde $s = e^t$ koyun. Elde edilen $\mathbb{E}[e^{tX}]$ her rastgele değişken için anlamlıdır. $X \sim \operatorname{Exp}(\lambda)$ (@def:exponential-law) ve $t < \lambda$ için şu bulunur:
$$ \mathbb{E}[e^{tX}] = \int_0^\infty e^{tx} \lambda e^{-\lambda x} \, dx = \lambda \int_0^\infty e^{-(\lambda - t) x} \, dx = \frac{\lambda}{\lambda - t} . $$
Bunu geometrik seri olarak açın: $\frac{\lambda}{\lambda - t} = \sum_{n \ge 0} t^n / \lambda^n$. $t^n / n!$ teriminin katsayısının $\mathbb{E}[X^n]$ momenti olduğunu göreceğiz. Böylece kısmi integrasyon yapmadan $\mathbb{E}[X^n] = n! / \lambda^n$ bulunur. $t \ge \lambda$ için integral sonsuzdur.

## Tanım

::: definition def:mgf (Moment üreten fonksiyon)
$X$ bir rastgele değişken olsun. $X$'in **moment üreten fonksiyon**u (moment generating function), bu beklenen değerin sonlu olduğu her gerçek $t$ sayısı için şöyle tanımlanır:
$$ M_X(t) = \mathbb{E}[e^{tX}] , $$
:::

::: lean def:mgf
:::

Kısaca mgf yazarız. $e^{tX}$ değişkeni pozitiftir, bu yüzden beklenen değeri her zaman $[0, \infty]$ içinde vardır (@def:expectation-general) ve $M_X(0) = 1$ olur. Mgf yalnızca $X$'in dağılımına bağlıdır. @thm:lotus gereğince, kesikli bir $X$ için $M_X(t) = \sum_x e^{tx} p_X(x)$ ve yoğunluğu olan bir $X$ için $M_X(t) = \int e^{tx} f_X(x) \, dx$ olur. Bir sayma değişkeni $X$ için $M_X(t) = G_X(e^t)$ olur.

$M_X(t) < \infty$ olan $t$ değerlerinin $D$ kümesi, 0'ı içeren bir aralıktır. $0 < s < t$ olsun ve $t \in D$ olsun. $X \le 0$ olduğu yerde $e^{sX} \le 1$, $X > 0$ olduğu yerde $e^{sX} \le e^{tX}$ olur. Böylece $e^{sX} \le 1 + e^{tX}$ ve $s \in D$ bulunur. Aynı akıl yürütme negatif değerler için de geçerlidir. Aralık, bütün $\mathbb{R}$ olabilir, sınırlı bir aralık olabilir ya da yalnızca $\{0\}$ noktası olabilir.

::: example ex:gf-mgf-examples (Örnek: klasik dağılımların mgf'leri)
$\lambda > 0$, $0 < p < 1$ ve $q = 1 - p$ olsun.

1. $X \sim \operatorname{Ber}(p)$ için $M_X(t) = q + p e^t$ olur. $X \sim \operatorname{Poisson}(\lambda)$ için $M_X(t) = G_X(e^t) = e^{\lambda (e^t - 1)}$ olur. İkisi de her $t$ için sonludur.
2. $X \sim \operatorname{Unif}(a, b)$ (@def:uniform-law) ve $t \ne 0$ için $M_X(t) = \dfrac{1}{b - a} \displaystyle\int_a^b e^{tx} \, dx = \dfrac{e^{tb} - e^{ta}}{t (b - a)}$ olur ve $M_X(0) = 1$ olur.
3. $X \sim \operatorname{Exp}(\lambda)$ için, yukarıdaki gibi, $t < \lambda$ olduğunda $M_X(t) = \lambda / (\lambda - t)$ olur.
4. $X \sim \operatorname{Gamma}(\alpha, \lambda)$ (@def:gamma-law) ve $t < \lambda$ için, hız parametresi $\lambda - t$ olan gama yoğunluğunun integrali 1'dir. Bu yüzden şu bulunur:
$$ M_X(t) = \frac{\lambda^\alpha}{\Gamma(\alpha)} \int_0^\infty x^{\alpha - 1} e^{-(\lambda - t) x} \, dx = \frac{\lambda^\alpha}{(\lambda - t)^\alpha} = \Big( \frac{\lambda}{\lambda - t} \Big)^\alpha . $$
:::

Sabit bir kaydırma ve ölçekleme için kural doğrudandır: $M_{a + bX}(t) = \mathbb{E}[e^{at} e^{(bt) X}] = e^{at} M_X(bt)$.

::: proposition prop:mgf-normal (Normal dağılımın mgf'si)
$X \sim \mathcal{N}(\mu, \sigma^2)$ ise her gerçek $t$ için $M_X(t) = \exp\big( \mu t + \tfrac12 \sigma^2 t^2 \big)$ olur.
:::

::: proof
Önce $Z \sim \mathcal{N}(0, 1)$ olsun. Tam kareye tamamlayın: $tz - \frac12 z^2 = \frac12 t^2 - \frac12 (z - t)^2$. Böylece şu bulunur:
$$ M_Z(t) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{\infty} e^{tz - z^2/2} \, dz = e^{t^2/2} \cdot \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{\infty} e^{-(z - t)^2/2} \, dz = e^{t^2/2} , $$
Çünkü son integral $\mathcal{N}(t, 1)$ yoğunluğunun integralidir (@thm:normal-density-integrates). @thm:normal-affine gereğince $X$, $\mu + \sigma Z$ ile aynı dağılıma sahiptir. Kaydırma ve ölçekleme kuralı $M_X(t) = e^{\mu t} M_Z(\sigma t) = e^{\mu t + \sigma^2 t^2 / 2}$ sonucunu verir.
:::

::: lean prop:mgf-normal
:::

@fig:gf-mgf-curves iki türden mgf'leri gösteriyor. Ortalaması 0 ve varyansı 1 olan üç dağılımın mgf'leri $t = 0$ noktasında aynı eğimle ve aynı eğrilikle birbirine değer. Üstel ve gama mgf'leri yalnızca $t = \lambda$ noktasının solunda sonludur.

::: figure fig:gf-mgf-curves {fig=p1-mgf-curves width=1}
Moment üreten fonksiyonlar. (a) $\mathcal{N}(0, 1)$, $\operatorname{Unif}(-\sqrt3, \sqrt3)$ ve $\pm 1$ değerlerini her biri $\frac12$ olasılıkla alan dağılımın mgf'leri: $e^{t^2/2}$, $\sinh(\sqrt3 t)/(\sqrt3 t)$ ve $\cosh t$. Üç dağılımın da ortalaması 0 ve varyansı 1'dir, bu yüzden eğriler $t = 0$ noktasında ikinci türeve kadar aynıdır. (b) $\operatorname{Exp}(1)$ dağılımının mgf'si $1/(1 - t)$ ve $\operatorname{Gamma}(2, 1)$ dağılımının mgf'si $1/(1 - t)^2$. İkisi de kesikli çizgi olan $t = 1$ doğrusunda $\infty$'a gider ve sağında sonsuzdur.
:::

## Mgf'den momentler

Adı mgf'nin ne yaptığını söyler: momentleri üretir (@def:moment). İspat, bir beklenen değerle bir sonsuz toplamın yerini değiştirir. Aynı işaretli terimler için buna her zaman izin vardır.

::: lemma lem:gf-series-expectation (Bir serinin beklenen değeri)
$Y_0, Y_1, Y_2, \ldots$ için $Y_k \ge 0$ olan rastgele değişkenler olsun ve $S = \sum_{k \ge 0} Y_k$ olsun, değerleri $[0, \infty]$ içindedir. O zaman $\mathbb{E}[S] = \sum_{k \ge 0} \mathbb{E}[Y_k]$ olur. İki taraf da $+\infty$ olabilir.
:::

::: proof
Genel ispat N6'dadır. Burada bütün $Y_k$ değişkenlerinin tek bir kesikli $X$ değişkeninin fonksiyonu olduğu, yani $Y_k = g_k(X)$ olduğu durumu ele alalım. @thm:lotus gereğince $\mathbb{E}[S] = \sum_x \sum_k g_k(x) p_X(x)$ olur. Terimler negatif değildir, bu yüzden iki toplamın sırası değeri değiştirmez ve sonuç $\sum_k \sum_x g_k(x) p_X(x) = \sum_k \mathbb{E}[Y_k]$ olur.
:::

::: lean lem:gf-series-expectation
:::

::: theorem thm:mgf-moments (Mgf'den momentler)
$h > 0$ olsun ve $(-h, h)$ içindeki her $t$ için $M_X(t) < \infty$ olsun. O zaman $X$'in bütün momentleri sonludur ve $|t| < h$ için şu eşitlik geçerlidir:
$$ M_X(t) = \sum_{n \ge 0} \frac{\mathbb{E}[X^n]}{n!} \, t^n . $$
Böylece $M_X$, $(-h, h)$ üzerinde her mertebeden türeve sahiptir ve her $n$ için $M_X^{(n)}(0) = \mathbb{E}[X^n]$ olur.
:::

::: proof
$|t| < h$ olan bir $t$ seçin ve $u = |t|$ alın. $e^{u|X|} \le e^{uX} + e^{-uX}$ olduğundan $\mathbb{E}[e^{u|X|}] \le M_X(u) + M_X(-u) < \infty$ olur. $e^{u|X|} = \sum_n u^n |X|^n / n!$ serisinin terimleri negatif değildir, bu yüzden @lem:gf-series-expectation şunu verir:
$$ \sum_{n \ge 0} \frac{u^n \, \mathbb{E}[|X|^n]}{n!} = \mathbb{E}[e^{u|X|}] < \infty . $$
Özellikle her $\mathbb{E}[|X|^n]$ sonludur. Şimdi $e^{tX} = \sum_n (tX)^n / n!$ serisinin her terimini pozitif kısmı $P_n$ ve negatif kısmı $N_n$ olarak ayırın. Böylece $(tX)^n / n! = P_n - N_n$ ve $P_n + N_n = u^n |X|^n / n!$ olur. @lem:gf-series-expectation sonucunu $\sum P_n$ ve $\sum N_n$ serilerine uygulayın. İki beklenen değer de sonludur, bu yüzden doğrusallık (@thm:linearity-expectation) şunu verir:
$$ M_X(t) = \mathbb{E}\Big[ \sum_n P_n \Big] - \mathbb{E}\Big[ \sum_n N_n \Big] = \sum_n \big( \mathbb{E}[P_n] - \mathbb{E}[N_n] \big) = \sum_n \frac{t^n \, \mathbb{E}[X^n]}{n!} . $$
Demek ki $M_X$, yakınsaklık yarıçapı en az $h$ olan bir [[power-series]]dir. @thm:power-series-differentiable gereğince $(-h, h)$ üzerinde her mertebeden türeve sahiptir ve 0'daki $n$'inci türev, $t^n$ katsayısının $n!$ katıdır, yani $\mathbb{E}[X^n]$'dir.
:::

::: lean thm:mgf-moments
:::

Böylece $\mathbb{E}[X] = M_X'(0)$ ve $\operatorname{Var}(X) = M_X''(0) - M_X'(0)^2$ olur. @fig:gf-mgf-moments üstel dağılım için serinin ilk iki terimini gösteriyor.

::: example ex:gf-mgf-moments (Örnek: mgf'lerden momentler)
1. $X \sim \operatorname{Exp}(\lambda)$ için $|t| < \lambda$ olduğunda $M_X(t) = \sum_n t^n / \lambda^n$ olur. $t^n$ katsayısı $\mathbb{E}[X^n] / n!$ olduğundan $\mathbb{E}[X^n] = n! / \lambda^n$ bulunur. Özellikle $\mathbb{E}[X] = 1/\lambda$ ve $\operatorname{Var}(X) = 2/\lambda^2 - 1/\lambda^2 = 1/\lambda^2$ olur.
2. $Z \sim \mathcal{N}(0, 1)$ için $e^{t^2/2} = \sum_k t^{2k} / (2^k k!)$ olur. Mertebesi tek sayı olan momentler 0'dır ve $\mathbb{E}[Z^{2k}] = (2k)! / (2^k k!) = 1 \cdot 3 \cdot 5 \cdots (2k - 1)$ olur. Böylece $\mathbb{E}[Z^2] = 1$ ve $\mathbb{E}[Z^4] = 3$ bulunur.
3. $X \sim \operatorname{Poisson}(\lambda)$ için $M_X'(t) = \lambda e^t M_X(t)$ ve $M_X''(t) = (\lambda e^t + \lambda^2 e^{2t}) M_X(t)$ olur. 0'da bunlar $\mathbb{E}[X] = \lambda$ ve $\mathbb{E}[X^2] = \lambda + \lambda^2$ verir. Dolayısıyla @thm:poisson-mean-variance teoremindeki gibi $\operatorname{Var}(X) = \lambda$ olur.
:::

::: figure fig:gf-mgf-moments {fig=p1-mgf-moments width=1}
$\operatorname{Exp}(1)$ dağılımının mgf'si $1/(1 - t)$, $t = 0$ yakınında; teğet $1 + t$ ve parabol $1 + t + t^2$ ile birlikte. 0'daki eğim, $\mathbb{E}[X] = 1$ ortalamasıdır. $t^2$ katsayısı ise $\mathbb{E}[X^2]/2! = 1$'dir.
:::

## Bağımsız değişkenlerin toplamları

@thm:pgf-sum-independent içindeki çarpım kuralı, aynı ispatla mgf'ler için de geçerlidir.

::: theorem thm:mgf-sum-independent (Bir toplamın mgf'si)
$X$ ve $Y$ bağımsız rastgele değişkenler olsun. O zaman $M_X(t)$ ve $M_Y(t)$ değerlerinin ikisinin de sonlu olduğu her $t$ için $M_{X+Y}(t) = M_X(t) \, M_Y(t)$ olur. Bağımsız $X_1, \ldots, X_n$ için $X_1 + \cdots + X_n$ toplamının mgf'si, $n$ mgf'nin çarpımıdır.
:::

::: proof
@prop:jd-functions-independent gereğince $e^{tX}$ ve $e^{tY}$ bağımsızdır. Beklenen değerleri sonludur, bu yüzden @thm:expectation-product-independent, $\mathbb{E}[e^{tX} e^{tY}] = \mathbb{E}[e^{tX}] \, \mathbb{E}[e^{tY}]$ sonucunu verir ve $e^{tX} e^{tY} = e^{t(X+Y)}$ olur. $n$ değişken için $X_1 + \cdots + X_{n-1}$ toplamı $X_n$'den bağımsızdır, bu yüzden $n$ üzerinde tümevarım ikinci iddiayı verir.
:::

::: lean thm:mgf-sum-independent
:::

Örneğin $X_1$ ve $X_2$, $\operatorname{Exp}(1)$ dağılımına sahip bağımsız değişkenler olsun. $X_1 + X_2$ toplamının mgf'si $t < 1$ için $1/(1 - t)^2$'dir. Bu, $\operatorname{Gamma}(2, 1)$ dağılımının mgf'sidir (@fig:gf-mgf-sum). Bir sonraki kısım, bu olgunun toplamın dağılımını belirlediğini gösterir.

::: figure fig:gf-mgf-sum {fig=p1-mgf-sum width=1}
İki bağımsız $\operatorname{Exp}(1)$ değişkeninin toplamı. (a) $\operatorname{Exp}(1)$ dağılımının $e^{-x}$ yoğunluğu ve $\operatorname{Gamma}(2, 1)$ dağılımının $x e^{-x}$ yoğunluğu. (b) $(-1, 0.6)$ üzerinde mgf'leri $1/(1 - t)$ ve $1/(1 - t)^2$. İkinci eğri, birincinin karesidir.
:::

::: pitfall pit:gf-mgf-infinite (Mgf sonsuz olabilir)
Her dağılımın 0 yakınında bir mgf'si olması gerekmez. Standart Cauchy dağılımı (@def:cauchy-law) ve $t > 0$ için $e^{tx} / (\pi (1 + x^2))$ integrandı $x \to \infty$ iken $\infty$'a gider, bu yüzden $M_X(t) = \infty$ olur. Aynısı $t < 0$ için de geçerlidir. Burada $D$ aralığı $\{0\}$'dır ve @thm:mgf-moments hiçbir şey söylemez. Bütün momentleri sonlu olan bir dağılımın her $t > 0$ için $M_X(t) = \infty$ olması da mümkündür; bunu @sec:gf-uniqueness gösterir.
:::

::: check chk:gf-mgf
1. $\mathbb{P}(X = -1) = \mathbb{P}(X = 1) = \frac12$ olan dağılımın mgf'sini bulun ve bunu kullanarak $\mathbb{E}[X^4]$ değerini bulun.
2. $X \sim \mathcal{N}(0, 4)$ olsun. $M_X(t)$ ve $\mathbb{E}[X^2]$ değerlerini bulun.
3. $t < \frac12$ için $M_X(t) = (1 - 2t)^{-3}$ olsun. $\mathbb{E}[X]$ değerini bulun.
:::
