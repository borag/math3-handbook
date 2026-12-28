---
title: Üstel aileler
source: content/P2-statistics/03-point-estimation/06-pest-exponential-families.md
source_hash: "129285bf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:pest-factorization-cases içinde Bernoulli, normal ve üstel modellerin yeterli istatistikleri, örneklemin büyüklüğü ne olursa olsun sabit boyutluydu: bir ya da iki toplam. Her durumda yoğunluğun logaritması, $\theta$'nın bir fonksiyonu ile $x$'in bir fonksiyonunun çarpımlarının toplamıdır. Bu biçimdeki modellere üstel aileler denir ve bunlar P1'deki klasik dağılımların çoğunu kapsar.

## Tanım

::: definition def:pest-exponential-family (Üstel aile)
Kütle ya da yoğunluk fonksiyonları $f(x; \theta)$ olan bir $\{P_\theta : \theta \in \Theta\}$ modeli, $x$'in bazı $h \ge 0$, $T_1, \dots, T_k$ fonksiyonları ve $\theta$'nın bazı $\eta_1, \dots, \eta_k$, $B$ fonksiyonları için her $x$ ve $\theta$ değerinde şu eşitliği sağlıyorsa, bu modele $k$ parametreli bir **üstel aile** (exponential family) denir:
$$ f(x; \theta) = h(x) \exp\Big( \sum_{j=1}^k \eta_j(\theta) \, T_j(x) - B(\theta) \Big) $$
$\eta = (\eta_1, \dots, \eta_k)$'nın kendisini parametre olarak kullandığımızda aile doğal biçimdedir:
$$ f(x; \eta) = h(x) \exp\big( \eta \cdot T(x) - A(\eta) \big) , \qquad A(\eta) = \ln \int h(x) \, e^{\eta \cdot T(x)} \, dx , $$
kütle fonksiyonlarında integralin yerine toplam yazılır. O zaman $\eta$ **doğal parametre** (natural parameter), $A$ ise **log-normalleştirici** (log-normalizer) olur. Doğal parametre uzayı, $A(\eta) < \infty$ olan $\eta$'ların kümesidir.
:::

::: lean def:pest-exponential-family
:::

$A$ fonksiyonu serbestçe seçilmez. $f$'yi bir kütle ya da yoğunluk fonksiyonu yapan sabitin logaritmasıdır, bu yüzden $h$ ve $T$ tarafından belirlenir. $h(x) > 0$ olan küme bütün parametreler için aynıdır. Bu güçlü bir kısıttır ve @pit:pest-expfam-support uyarısında ona döneceğiz.

::: example ex:pest-expfam-cases
1. Bernoulli. $x \in \{0, 1\}$ ve $0 < p < 1$ için $p^x (1 - p)^{1 - x} = \exp\big( x \ln \frac{p}{1 - p} + \ln(1 - p) \big)$. Böylece $T(x) = x$, $h = 1$ olur ve doğal parametre log bahis oranı $\eta = \ln \frac{p}{1-p}$'dir. O zaman $1 - p = \frac{1}{1 + e^\eta}$ ve $A(\eta) = \ln(1 + e^\eta)$ olur.
2. Poisson. $e^{-\lambda} \frac{\lambda^x}{x!} = \frac{1}{x!} \exp(x \ln \lambda - \lambda)$. Böylece $T(x) = x$, $h(x) = \frac{1}{x!}$, $\eta = \ln \lambda$ ve $A(\eta) = e^\eta$ olur.
3. Üstel. $x > 0$ için $\lambda e^{-\lambda x} = \exp(-\lambda x + \ln \lambda)$. Böylece $T(x) = x$, $\eta = -\lambda$ ve $\eta < 0$ için $A(\eta) = -\ln(-\eta)$ olur.
4. Normal.
$$ \frac{1}{\sqrt{2\pi}\sigma} e^{-(x - \mu)^2 / (2\sigma^2)} = \frac{1}{\sqrt{2\pi}} \exp\Big( \frac{\mu}{\sigma^2} x - \frac{1}{2\sigma^2} x^2 - \frac{\mu^2}{2\sigma^2} - \ln \sigma \Big) . $$
Böylece $k = 2$, $T(x) = (x, x^2)$ ve $\eta = \big( \frac{\mu}{\sigma^2}, -\frac{1}{2\sigma^2} \big)$ olur.
5. Gama. $x > 0$ için $\frac{\beta^\alpha}{\Gamma(\alpha)} x^{\alpha - 1} e^{-\beta x} = \frac1x \exp\big( \alpha \ln x - \beta x + \alpha \ln\beta - \ln \Gamma(\alpha) \big)$, burada $T(x) = (\ln x, x)$ ve $\eta = (\alpha, -\beta)$'dır.
:::

Beta dağılımı, $T(x) = (\ln x, \ln(1 - x))$ olan iki parametreli bir ailedir (@exr:pest-beta-family).

## Yeterli istatistikler ve momentler

Bir üstel aileden alınan örneklem yine bir üstel ailedir ve çarpanlara ayırma teoremi onun yeterli istatistiğini doğrudan verir.

::: proposition prop:pest-expfam-sufficient (Bir üstel ailenin yeterli istatistikleri) {lean="none: this library has only the joint function of the sample, not that the vector of sums is sufficient"}
$X_1, \dots, X_n$, @def:pest-exponential-family içindeki gibi $k$ parametreli bir üstel aileden alınmış bir örneklem olsun. O zaman örneklemin ortak fonksiyonu şudur:
$$ \prod_{i=1}^n f(x_i; \theta) = \Big( \prod_{i=1}^n h(x_i) \Big) \exp\Big( \sum_{j=1}^k \eta_j(\theta) \sum_{i=1}^n T_j(x_i) - n B(\theta) \Big) , $$
ve toplamlar vektörü $\big( \sum_i T_1(X_i), \dots, \sum_i T_k(X_i) \big)$, $\theta$ için yeterlidir.
:::

::: proof
Üstellerin çarpımı toplamın üstelidir, bu da formülü verir. Formül, @thm:pest-factorization içindeki $g(t(x); \theta) \, h_n(x)$ biçimindedir. Burada $t(x)$ toplamlar vektörü, $h_n(x) = \prod_i h(x_i)$ ve $g(t; \theta) = \exp\big( \sum_j \eta_j(\theta) t_j - n B(\theta) \big)$'dır.
:::

Yani her $n$ için veri $k$ sayıya iner: Bernoulli, Poisson ve üstel modellerde $\sum_i X_i$, normal modelde $(\sum_i X_i, \sum_i X_i^2)$, gama modelinde $(\sum_i \ln X_i, \sum_i X_i)$.

Log-normalleştirici, $T$'nin momentlerini taşır. @fig:pest-expfam içindeki resim bunu Poisson modeli için gösterir.

::: proposition prop:pest-expfam-moments (Log-normalleştiriciden momentler)
$f(x; \eta) = h(x) \exp(\eta \, T(x) - A(\eta))$, doğal biçimde tek parametreli bir aile olsun ve $\eta$, doğal parametre uzayının bir iç noktası olsun. O zaman $T$'nin 0 civarında bir moment üreten fonksiyonu vardır ve şunlar geçerlidir:
$$ E_\eta T = A'(\eta) , \qquad \operatorname{Var}_\eta T = A''(\eta) . $$
Özel olarak $A$, doğal parametre uzayının iç kısmında dışbükeydir.
:::

::: proof
İspatı yoğunluklar için yazıyoruz; kütle fonksiyonlarında integralleri toplamlarla değiştirin. $\eta + s$ doğal parametre uzayında kalacak kadar küçük $s$ için şu geçerlidir:
$$ E_\eta e^{sT} = \int h(x) \, e^{(\eta + s) T(x) - A(\eta)} \, dx = e^{A(\eta + s) - A(\eta)} \int h(x) \, e^{(\eta + s) T(x) - A(\eta + s)} \, dx = e^{A(\eta + s) - A(\eta)} , $$
çünkü son integral, $\eta + s$ parametreli dağılımın toplam kütlesidir. Böylece $T$'nin moment üreten fonksiyonu $M(s) = e^{A(\eta + s) - A(\eta)}$, $s = 0$ civarında sonludur (@def:mgf). O zaman $M$'nin 0'da her mertebeden türevi vardır ve $A(\eta + s) = A(\eta) + \ln M(s)$ için de aynısı geçerlidir. @thm:mgf-moments gereğince $E_\eta T = M'(0) = A'(\eta)$ ve $E_\eta T^2 = M''(0) = A''(\eta) + A'(\eta)^2$ olur. Böylece $\operatorname{Var}_\eta T = A''(\eta) \ge 0$ ve $A$ dışbükeydir.
:::

::: lean prop:pest-expfam-moments
:::

::: figure fig:pest-expfam {fig=p2-pest-expfam width=0.75}
Doğal biçimdeki Poisson modelinin log-normalleştiricisi $A(\eta) = e^\eta$. $\operatorname{Poisson}(2)$'nin parametresi olan $\eta = \ln 2$ noktasında teğet doğrunun eğimi $A'(\ln 2) = 2$'dir, yani dağılımın ortalaması. $A''(\ln 2) = 2$ eğriliği ise varyanstır.
:::

Poisson modelinde $A(\eta) = e^\eta$ olduğundan $A'(\eta) = A''(\eta) = e^\eta = \lambda$ olur: @thm:poisson-mean-variance içindeki gibi ortalama da varyans da $\lambda$'dır. Tek bir fonksiyonun türevleri, hiçbir toplam ya da integral gerekmeden ortalamayı ve varyansı verir.

Önerme, aileyi momentler yöntemine de bağlar. Tek parametreli bir ailede $T$ için moment denklemi şudur:
$$ A'(\hat\eta) = \frac1n \sum_{i=1}^n T(X_i) . $$
$T$ sabit olmadığında $A'' > 0$ olduğundan $A'$ artandır ve bu denklemin en çok bir çözümü vardır. Bölüm 4, bu çözümün aynı zamanda en çok olabilirlik kestiricisi olduğunu gösterir; yani üstel ailelerde iki yöntem aynı sonucu verir.

::: pitfall pit:pest-expfam-support (Yer değiştiren bir destek üstel aile değildir)
$(0, \theta)$ üzerindeki düzgün dağılımın yoğunluğu $\frac1\theta 1\{0 < x < \theta\}$'dır. Gösterge fonksiyonu $\theta$'ya ve $x$'e birlikte bağlıdır ve $h(x) \exp(\eta(\theta) T(x) - B(\theta))$ biçiminde yazılamaz. Böyle bir biçimde yoğunluğun pozitif olduğu küme $h > 0$ olan kümedir ve bu küme $\theta$ ile değişmez. Bu yüzden düzgün model, tek boyutlu $M_n$ yeterli istatistiğine sahip olmasına rağmen bir üstel aile değildir.
:::

::: check chk:pest-exponential-families
1. $k = 1, 2, \dots$ için $(1 - p)^{k-1} p$ geometrik dağılımını bir üstel aile olarak yazın. $T$, $\eta$ ve $A(\eta)$'yı belirtin.
2. $A(\eta) = \ln(1 + e^\eta)$ ifadesini kullanarak bir Bernoulli değişkeninin varyansını $p$'nin fonksiyonu olarak bulun.
3. $\{\mathcal{N}(\theta, \theta^2) : \theta > 0\}$ modeli bir üstel aile midir? $T$'yi verin.
:::
