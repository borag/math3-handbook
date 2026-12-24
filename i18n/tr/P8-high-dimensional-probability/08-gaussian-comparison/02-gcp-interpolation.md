---
title: İki Gauss vektörü arasında bir yol
source: content/P8-high-dimensional-probability/08-gaussian-comparison/02-gcp-interpolation.md
source_hash: "9988af83"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ içindeki iki merkezlenmiş Gauss vektörü için $\mathbb{E} f(X)$ ile $\mathbb{E} f(Y)$ değerlerini karşılaştırmak istiyoruz. Bu vektörleri Gauss vektörlerinden oluşan bir yolla birleştirir ve beklenen değerin bu yol boyunca türevini hesaplarız. Fonksiyonlar ve türevleri çok hızlı büyümemelidir. $a$ ve $b$ sabitleriyle bütün $x$ için $\lvert f(x) \rvert \le a e^{b \lvert x \rvert}$ ise $f : \mathbb{R}^n \to \mathbb{R}$ fonksiyonunun büyümesi *ılımlıdır* deriz. O zaman $f(X)$ her $X$ Gauss vektörü için integrallenebilirdir, çünkü $e^{b \lvert X \rvert} \le \prod_i (e^{b X_i} + e^{-b X_i})$ ifadesinin beklenen değeri sonludur.

İlk araç olan **Gauss kısmi integrasyonu** (Gaussian integration by parts), bir $X_i$ çarpanının yerine türevler koyar.

::: lemma lem:gcp-parts (Gauss kısmi integrasyonu) {lean="none: Mathlib has integration by parts on the line, but not this formula for a Gaussian vector"}
$X$, $\mathbb{R}^n$ içinde kovaryans matrisi $\Sigma$ olan merkezlenmiş bir Gauss vektörü olsun. $f : \mathbb{R}^n \to \mathbb{R}$ sürekli türevlenebilir olsun ve $f$ ile birinci kısmi türevlerinin büyümesi ılımlı olsun. O zaman her $i$ için şu geçerlidir:
$$ \mathbb{E} [ X_i f(X) ] = \sum_{j=1}^n \Sigma_{ij} \, \mathbb{E} \, \partial_j f(X) . $$ {#eq:gcp-parts}
:::

Bir standart değişken için iddia $\mathbb{E} g f(g) = \mathbb{E} f'(g)$ eşitliğidir. $\varphi(x) = e^{-x^2/2}/\sqrt{2\pi}$ yoğunluğu $\varphi'(x) = -x \varphi(x)$ eşitliğini sağlar, dolayısıyla bu, kısmi integrasyondur. @exr:gcp-parts buradan her $\Sigma$ için genel duruma geçer. $\Sigma$ matrisi tekil olabilir ve o zaman $X$ vektörünün $\mathbb{R}^n$ üzerinde yoğunluğu yoktur. Bu yüzden ispat $X$ için bir yoğunluk kullanmaz.

Şimdi $X$ ve $Y$, $\mathbb{R}^n$ içinde kovaryans matrisleri $\Sigma^X$ ve $\Sigma^Y$ olan bağımsız merkezlenmiş Gauss vektörleri olsun. $0 \le u \le 1$ için şunu tanımlarız:
$$ Z_u = \sqrt u \, X + \sqrt{1 - u} \; Y . $$ {#eq:gcp-path}
Bu, kovaryans matrisi $u \Sigma^X + (1 - u) \Sigma^Y$ olan merkezlenmiş bir Gauss vektörüdür. Yol $Z_0 = Y$ vektöründen $Z_1 = X$ vektörüne gider. @fig:gcp-path bu yolu gösteriyor. $\mathbb{E} f(Z_u)$ değerinin $u$ değişkeninin bir fonksiyonu olarak incelenmesine **Gauss interpolasyonu** (Gaussian interpolation) denir.

::: figure fig:gcp-path {fig=p8-gcp-path width=1.0 panels=4}
$Z_u = \sqrt u \, X + \sqrt{1-u} \; Y$ vektörünün aynı $300$ örneği, $u = 0$, $\frac13$, $\frac23$ ve $1$ için. $Y$ ve $X$ vektörlerinin koordinatlarının varyansı $1$, korelasyonları ise sırasıyla $-0.6$ ve $0.9$'dur. Elipslerin denklemi $\langle z, \Sigma_u^{-1} z \rangle = 4$'tür; burada $\Sigma_u$, $Z_u$ vektörünün kovaryans matrisidir.
:::

::: lemma lem:gcp-interpolation (Gauss interpolasyonu) {lean="none: not in Mathlib"}
$f : \mathbb{R}^n \to \mathbb{R}$ iki kez sürekli türevlenebilir olsun ve $f$ ile $1$ ve $2$ mertebeli kısmi türevlerinin büyümesi ılımlı olsun. O zaman $\phi(u) = \mathbb{E} f(Z_u)$ fonksiyonu $[0, 1]$ üzerinde sürekli, $(0, 1)$ üzerinde türevlenebilirdir ve türevi şudur:
$$ \phi'(u) = \frac12 \sum_{i,j=1}^n \big( \Sigma^X_{ij} - \Sigma^Y_{ij} \big) \, \mathbb{E} \, \partial_i \partial_j f(Z_u) . $$ {#eq:gcp-interpolation}
:::

::: proof
Bütün $u$ için $\lvert f(Z_u) \rvert \le a e^{b(\lvert X \rvert + \lvert Y \rvert)}$ olur ve bu sınır integrallenebilirdir. Dolayısıyla $\phi$, baskın yakınsaklık gereğince süreklidir (@thm:mct-dominated).

$0 < \delta < \frac12$ ve $\delta < u < 1 - \delta$ olsun. Zincir kuralı şunu verir:
$$ \frac{d}{du} f(Z_u) = \sum_{i=1}^n \partial_i f(Z_u) \Big( \frac{X_i}{2 \sqrt u} - \frac{Y_i}{2 \sqrt{1 - u}} \Big) . $$ {#eq:gcp-chain}
Bunun mutlak değeri, $u$ değerine bağlı olmayan sabitlerle en çok $C_\delta \, e^{b'(\lvert X \rvert + \lvert Y \rvert)}$ olur. Bu yüzden beklenen değerin altında türev alabiliriz (@thm:mct-parameter-derivative) ve $\phi'(u)$, @eq:gcp-chain eşitliğinin sağ tarafının beklenen değeridir.

$(X, Y)$ ikilisi $\mathbb{R}^{2n}$ içinde merkezlenmiş bir Gauss vektörüdür ve $\mathbb{E} X_i Y_j = 0$ olur. @lem:gcp-parts lemmasını bu vektöre ve $(x, y) \mapsto \partial_i f(\sqrt u \, x + \sqrt{1 - u} \; y)$ fonksiyonuna uygulayın. Bu fonksiyonun $x_j$ değişkenine göre türevi $\sqrt u \, \partial_j \partial_i f$, $y_j$ değişkenine göre türevi $\sqrt{1 - u} \; \partial_j \partial_i f$ olur. Böylece şunları elde ederiz:
$$ \mathbb{E} X_i \, \partial_i f(Z_u) = \sqrt u \sum_j \Sigma^X_{ij} \, \mathbb{E} \, \partial_i \partial_j f(Z_u) , \qquad \mathbb{E} Y_i \, \partial_i f(Z_u) = \sqrt{1 - u} \sum_j \Sigma^Y_{ij} \, \mathbb{E} \, \partial_i \partial_j f(Z_u) . $$
Bunları @eq:gcp-chain eşitliğinin beklenen değerinde yerine koyun. Kökler sadeleşir ve @eq:gcp-interpolation elde edilir.
:::

Formül, bir karşılaştırmayı işaretler hakkında bir soruya dönüştürür. Her $(i, j)$ ikilisi için $\Sigma^X_{ij} - \Sigma^Y_{ij}$ ve $\partial_i \partial_j f$ sayıları aynı işaretliyse $\phi$ artar ve $\mathbb{E} f(Y) \le \mathbb{E} f(X)$ olur (@thm:mean-value). Sonraki üç kısım $f$ fonksiyonunu seçer.

::: check chk:gcp-interpolation
1. $g \sim N(0, 1)$ için $\mathbb{E} g^4$ değerini @eq:gcp-parts ile hesaplayın.
2. $f$, @lem:gcp-interpolation içindeki gibi ve dışbükey olsun; $\Sigma^X - \Sigma^Y$ de pozitif yarı tanımlı olsun. $\mathbb{E} f(X)$ ve $\mathbb{E} f(Y)$ değerlerinden hangisi daha büyüktür?
:::
