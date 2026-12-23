---
title: Cramér-Rao alt sınırı
source: content/P2-statistics/04-maximum-likelihood/04-mle-cramer-rao.md
source_hash: "38903bc4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3, yansız kestiricileri varyanslarına göre karşılaştırdı ve bazı modellerde Lehmann ve Scheffé teoremiyle en iyisini buldu. Bu kısım, her [[unbiased-estimator|yansız kestirici]] için varyansın bir alt sınırını verir. Alt sınır yalnızca modele, Fisher bilgisi aracılığıyla bağlıdır. Bir kestirici bu sınıra ulaştığında hiçbir yansız kestirici ondan daha iyi olamaz.

## Alt sınır

::: theorem thm:mle-cramer-rao (Cramér-Rao alt sınırı)
@sec:mle-information içindeki düzenlilik koşullarını varsayın ve $0 < I(\theta) < \infty$ olsun. $T = t(X_1, \dots, X_n)$, $\operatorname{Var}_\theta T < \infty$ olan ve $g(\theta)$ için yansız bir kestirici olsun. Ayrıca $\frac{d}{d\theta} \int t(x) f_n(x; \theta) \, dx = \int t(x) \frac{\partial}{\partial\theta} f_n(x; \theta) \, dx$ olduğunu varsayın; burada $f_n$ örneklemin ortak yoğunluğudur. O zaman $g$ türevlenebilirdir ve şu eşitsizlik geçerlidir:
$$ \operatorname{Var}_\theta T \ge \frac{g'(\theta)^2}{n \, I(\theta)} \qquad \text{şu değerlerin her biri için: } \theta \in \Theta . $$
:::

::: proof
$S_n = S_n(\theta)$ örneklemin skoru olsun. @prop:mle-score-mean-zero içindeki gibi, $S_n f_n = \frac{\partial}{\partial\theta} f_n$ olur. $T$ üzerine yaptığımız varsayıma göre
$$ g'(\theta) = \frac{d}{d\theta} E_\theta T = \int t(x) \frac{\partial}{\partial\theta} f_n(x; \theta) \, dx = E_\theta (T S_n) . $$
$E_\theta S_n = 0$ olduğundan $E_\theta(T S_n) = \operatorname{Cov}_\theta(T, S_n) = E_\theta[(T - g(\theta)) S_n]$ olur. Cauchy-Schwarz eşitsizliği (@thm:cauchy-schwarz-expectation) şunu verir:
$$ g'(\theta)^2 = \big( E_\theta[(T - g(\theta)) S_n] \big)^2 \le E_\theta (T - g(\theta))^2 \; E_\theta S_n^2 = \operatorname{Var}_\theta T \cdot n I(\theta) , $$
burada son eşitlik @prop:mle-information-additive gereğince geçerlidir. $n I(\theta) > 0$ ile bölün.
:::

::: lean thm:mle-cramer-rao
:::

$\frac{g'(\theta)^2}{n I(\theta)}$ sayısına $g(\theta)$ için **Cramér-Rao alt sınırı** (Cramér-Rao bound) denir. $g(\theta) = \theta$ için bu sayı $\frac{1}{n I(\theta)}$ olur, yani örneklemin bilgisinin tersidir. Alt sınır, yansızlığı yalnızca ortalamanın $g'(\theta)$ türevi aracılığıyla kullanır. Yanlılığı $b(\theta)$ olan bir kestirici için aynı ispat $\operatorname{Var}_\theta T \ge \frac{(g'(\theta) + b'(\theta))^2}{n I(\theta)}$ sonucunu verir (@exr:mle-biased-bound).

::: example ex:mle-poisson-bound
Poisson sayımları için $I(\lambda) = \frac1\lambda$ olur. Bu yüzden $n$ sayımdan elde edilen, $\lambda$ için her yansız kestiricinin varyansı en az $\frac{\lambda}{n}$ kadardır. Örneklem ortalamasının varyansı $\frac{\operatorname{Var} X}{n} = \frac\lambda n$ olduğundan alt sınıra ulaşır. Örneklem varyansı $S^2$ de $\lambda$ için yansızdır, çünkü dağılımın ortalaması ve varyansı ikisi de $\lambda$'dır. Varyansı, Poisson dağılımının dördüncü merkezî momentinden $\frac{\lambda}{n} + \frac{2\lambda^2}{n-1}$ bulunur. @fig:mle-cramer-rao içindeki resim, $n = 10$ için bu ikisini ve ortalamalarını karşılaştırır. $\lambda = 2$ için üç varyans $0.2$, $0.42$ ve $1.09$'dur.
:::

::: figure fig:mle-cramer-rao {fig=p2-mle-cramer-rao width=1}
$n = 10$ sayımdan bir Poisson ortalaması için üç yansız kestiricinin varyansları: örneklem ortalaması $\bar X$, örneklem varyansı $S^2$ ve bunların ortalaması. Örneklem ortalamasının varyansı $\frac\lambda n$'dir ve bu, Cramér-Rao alt sınırıdır.
:::

## Etkin kestiriciler

::: definition def:mle-efficient (Etkin kestirici)
$g(\theta)$ için yansız bir $T$ kestiricisinin varyansı her $\theta \in \Theta$ için Cramér-Rao alt sınırı $\frac{g'(\theta)^2}{n I(\theta)}$'ya eşitse $T$'ye bir **etkin kestirici** (efficient estimator) denir.
:::

::: lean def:mle-efficient
:::

Etkin bir kestirici, Bölüm 3'teki en küçük varyanslı yansız kestiricidir, ama karşıtı doğru değildir: en iyi yansız kestirici alt sınıra ulaşmak zorunda değildir. @thm:mle-cramer-rao ispatı, alt sınıra ne zaman ulaşıldığını söyler. Cauchy-Schwarz eşitsizliğinde eşitlik yalnızca iki rastgele değişken orantılıysa sağlanır.

::: corollary cor:mle-efficiency (Alt sınıra ne zaman ulaşılır)
@thm:mle-cramer-rao varsayımları altında ve $g'(\theta) \neq 0$ iken, $g(\theta)$ için yansız bir $T$ kestiricisi ancak ve ancak şu koşulu sağlayan bir $a(\theta) \neq 0$ fonksiyonu varsa etkindir:
$$ S_n(\theta) = a(\theta) \, \big( T - g(\theta) \big) \qquad \text{olasılık 1 ile, şu değerlerin her biri için: } \theta . $$
Bu geçerliyse model, yeterli istatistiği $T$ olan bir üstel ailedir.
:::

::: proof
Cauchy-Schwarz eşitsizliğinde eşitlik ancak ve ancak $S_n$ ile $T - g(\theta)$ olasılık 1 ile doğrusal bağımlıysa sağlanır. Hiçbiri olasılık 1 ile 0'a eşit değildir: $\operatorname{Var} S_n = nI(\theta) > 0$ ve alt sınıra göre $\operatorname{Var} T > 0$. Bu yüzden eşitlik ancak ve ancak bir $a(\theta) \neq 0$ sayısı için $S_n = a(\theta)(T - g(\theta))$ ise sağlanır. Bu her $\theta$ için geçerliyse bir $\theta_0$ noktası alın ve $\theta$'ya göre integral alın:
$$ \ln f_n(x; \theta) - \ln f_n(x; \theta_0) = T(x) \int_{\theta_0}^\theta a(u) \, du - \int_{\theta_0}^\theta a(u) g(u) \, du . $$
Böylece $f_n(x; \theta) = f_n(x; \theta_0) \exp(\eta(\theta) T(x) - B(\theta))$ olur ve bu, @def:pest-exponential-family tanımının biçimidir.
:::

::: lean cor:mle-efficiency
:::

Sonuç, @ex:mle-information-examples örneğini açıklar. Bernoulli, Poisson ve normal modellerinde $T = \bar X$ için skor $a(\theta)(\bar X - \theta)$ biçimindedir ve $a$ sırasıyla $\frac{n}{p(1-p)}$, $\frac{n}{\lambda}$ ve $\frac{n}{\sigma^2}$'dir. Bu yüzden $\bar X$ etkindir, varyansı $\frac{1}{nI}$'dir ve $I$, tek bir gözlemin varyansının tersidir.

Üstel ailelerin dışında etkinlik nadirdir; bu ailelerin içinde bile, afin bir dönüşüm farkıyla, yalnızca tek bir $g$ fonksiyonu için geçerlidir. Poisson modeli ve $g(\lambda) = e^{-\lambda}$ için alt sınır $\frac{\lambda e^{-2\lambda}}{n}$'dir. $\frac{n}{\lambda}(\bar X - \lambda)$ skoru, hiçbir $T$ istatistiği için $a(\lambda)(T - e^{-\lambda})$ biçiminde değildir. Bu yüzden Bölüm 3'e göre bir en iyi kestirici var olsa da, $e^{-\lambda}$ için hiçbir yansız kestirici alt sınıra ulaşmaz.

::: pitfall pit:mle-cr-regularity (Alt sınır düzenlilik koşullarını ister)
$(0, \theta)$ üzerindeki düzgün modelde $T = \frac{n+1}{n} \max_i X_i$ kestiricisi yansızdır ve varyansı $\frac{\theta^2}{n(n+2)}$'dir. Bu varyans $\frac{1}{n^2}$ gibi azalır, yani $\frac{c(\theta)}{n}$ biçimindeki her alt sınırdan daha hızlıdır. Bunda bir çelişki yoktur: $(0, \theta)$ desteği $\theta$ ile birlikte kayar ve türev ile integralin yer değiştirmesi geçerli olmaz. Destek üzerinde $\ln f = -\ln\theta$ ile hesaplanan biçimsel “bilgi” $E S^2 = \frac{1}{\theta^2}$, $\frac{\theta^2}{n}$ alt sınırını verir ve $T$'nin varyansı her $n$ için bu sınırın altında kalır. Alt sınırı kullanmadan önce koşulları kontrol edin.
:::

::: check chk:mle-cramer-rao
1. $n$ Bernoulli denemesinden $p$ için Cramér-Rao alt sınırını bulun. Hangi kestirici ona ulaşır?
2. $\sigma = 2$ bilinen bir normal örneklemde, $n = 25$ için $\mu$ için alt sınır nedir?
3. $n = 5$ iken $X_1$, bir Poisson ortalamasının etkin kestiricisi midir? Varyansını alt sınırla karşılaştırın.
:::
