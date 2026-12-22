---
title: mgf, dağılımı belirler
source: content/P1-probability/09-generating-functions-and-transforms/05-gf-uniqueness.md
source_hash: "ec0c6f19"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir pgf, bir sayımın dağılımını belirler, çünkü katsayıları olasılıklardır (@prop:gf-pgf-properties). Bir mgf için olasılıkları okuyabileceğimiz katsayılar yoktur. @thm:mgf-moments ile verilen seri yalnızca momentleri verir. Yine de mgf, 0'ın yakınında sonluysa dağılımı belirler.

::: theorem thm:mgf-uniqueness (Mgf'nin tekliği)
$h > 0$ olsun ve $X$ ile $Y$, $(-h, h)$ aralığındaki her $t$ için $M_X(t) = M_Y(t) < \infty$ olan rastgele değişkenler olsun. O zaman $X$ ve $Y$ aynı dağılıma sahiptir: $F_X = F_Y$.
:::

::: lean thm:mgf-uniqueness
:::

İspat için karmaşık analiz ya da Fourier dönüşümü gerekir ve P3'ün Bölüm 6'sında gelir. Sayımlar için ispat @prop:gf-pgf-properties ile yapılır: $s = e^t$ koyun. O zaman pgf'ler, $[e^{-h}, 1]$ kapalı aralığını içeren $(e^{-h}, e^h)$ aralığında eşit olur. Genel değişkenler için bu kitapta teoremi ispatsız kullanırız ve her kullanımı işaretleriz.

Teorem, @thm:mgf-sum-independent sonucunu bir toplamın dağılımını bulma yöntemine dönüştürür. Mgf'lerin çarpımını hesaplayın ve sonucu bir tabloda tanıyın.

::: example ex:gf-mgf-uniqueness-apps (Örnek: üstel değişkenlerin toplamları)
$X_1, \ldots, X_r$, $\operatorname{Exp}(\lambda)$ dağılımlı bağımsız değişkenler olsun. Toplamın mgf'si $t < \lambda$ için $(\lambda / (\lambda - t))^r$ olur. Bu, $\operatorname{Gamma}(r, \lambda)$ dağılımının mgf'sidir. @thm:mgf-uniqueness gereğince $X_1 + \cdots + X_r \sim \operatorname{Gamma}(r, \lambda)$ olur. Aynı biçimde, bağımsız $\operatorname{Gamma}(\alpha, \lambda)$ ve $\operatorname{Gamma}(\beta, \lambda)$ değişkenlerinin toplamı $\operatorname{Gamma}(\alpha + \beta, \lambda)$ dağılımına sahiptir.
:::

@exr:gf-normal-sum, @prop:mgf-normal ile aynı yöntemi kullanır ve bağımsız normal değişkenlerin toplamının normal olduğunu gösterir.

## Momentler dağılımı belirlemez

@thm:mgf-moments ve @thm:mgf-uniqueness birlikte şunu söyler: mgf 0'ın yakınında sonluysa momentler mgf'yi, mgf de dağılımı belirler. Bu koşul gereklidir. Her mertebeden momentleri aynı, yoğunlukları farklı iki dağılım vardır.

::: example ex:gf-lognormal (Örnek: momentleri aynı olan iki dağılım)
$Z \sim \mathcal{N}(0, 1)$ ve $X = e^Z$ olsun. @thm:density-transform gereğince $X$'in yoğunluğu $x > 0$ için $f(x) = \frac{1}{x \sqrt{2\pi}} e^{-(\log x)^2 / 2}$ olur. Momentleri $\mathbb{E}[X^n] = \mathbb{E}[e^{nZ}] = M_Z(n) = e^{n^2/2}$ olur ve hepsi sonludur. Şunu tanımlayın:
$$ g(x) = f(x) \big( 1 + \sin(2\pi \log x) \big) , \qquad x > 0 . $$
O zaman $g \ge 0$ olur. $n = 0, 1, 2, \ldots$ için $\int_0^\infty x^n f(x) \sin(2\pi \log x) \, dx = 0$ olduğunu gösteriyoruz. $n = 0$ için bu, $g$'yi bir yoğunluk yapar. Her $n$ için de $g$'ye $f$ ile aynı $n$'inci momenti verir. $x = e^y$ dönüşümünü yapın:
$$ \int_0^\infty x^n f(x) \sin(2\pi \log x) \, dx = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{\infty} e^{ny - y^2/2} \sin(2\pi y) \, dy . $$
$ny - y^2/2 = n^2/2 - (y - n)^2/2$ yazın ve $y = n + u$ dönüşümünü yapın. $n$ bir tam sayı olduğu için $\sin(2\pi (n + u)) = \sin(2\pi u)$ olur. Bu durumda integral $\frac{e^{n^2/2}}{\sqrt{2\pi}} \int e^{-u^2/2} \sin(2\pi u) \, du$ olur. İntegrand $u$'ya göre tek fonksiyon olduğundan integral 0'dır.
:::

$f$ ve $g$ yoğunlukları farklıdır, dolayısıyla dağılımlar da farklıdır (@fig:gf-mgf-infinite). $e^{n^2/2}$ momentleri öyle hızlı büyür ki $\sum_n \mathbb{E}[X^n] t^n / n!$ serisi her $t > 0$ için ıraksar. Gerçekten de her $t > 0$ için $M_X(t) = \infty$ olur, çünkü $e^{tx}$, $f(x)$'in azalmasından daha hızlı büyür.

::: figure fig:gf-mgf-infinite {fig=p1-mgf-infinite width=1}
0'ın yakınında mgf'si olmayan dağılımlar. (a) $t = 0.5$ için $e^{tx} f(x)$ integrandı. Standart normal yoğunlukta bu, sonlu bir alanı çevreleyen bir tümsektir. Standart Cauchy yoğunluğunda ise büyük $x$ için sınırsız yükselir. (b) Lognormal $f$ yoğunluğu ve $f(x)(1 + \sin(2\pi \log x))$ yoğunluğu. Her mertebeden momentleri aynıdır.
:::

::: pitfall pit:gf-moments-law (Eşit momentler eşit dağılım demek değildir)
Ortalaması ve varyansı aynı olan iki dağılım genellikle farklıdır. Her mertebeden momentlerin eşit olması bile, @ex:gf-lognormal örneğinin gösterdiği gibi, dağılımı belirlemez. @thm:mgf-uniqueness teoremini kullanmak için bir mgf'nin $(-h, h)$ aralığında sonlu olduğunu kontrol edin. Sınırlı değişkenler için bu her zaman geçerlidir ve momentler dağılımı belirler.
:::

::: check chk:gf-uniqueness
1. $X$ ve $Y$ bağımsızdır, $X \sim \operatorname{Poisson}(2)$ ve $X + Y \sim \operatorname{Poisson}(5)$. Mgf'leri kullanarak $Y$'nin dağılımını bulun.
2. $X$'in mgf'si $e^{2t + 8t^2}$. $X$'in dağılımını adlandırın.
3. @ex:gf-lognormal örneği, @thm:mgf-uniqueness teoremiyle neden çelişmez?
:::
