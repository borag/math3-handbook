---
title: Asimptotik normallik
source: content/P2-statistics/04-maximum-likelihood/06-mle-asymptotic.md
source_hash: "eaba792d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tutarlılık, en çok olabilirlik kestiricisinin $\theta_0$'a yaklaştığını söyler. Bir standart hata için ne kadar yaklaştığını ve hangi dağılımla yaklaştığını bilmemiz gerekir. Yanıt her düzenli modelde aynıdır: hata yaklaşık olarak normaldir ve varyansı $\frac{1}{n I(\theta_0)}$'dır. Bu, @sec:mle-cramer-rao içindeki Cramér-Rao alt sınırıdır. Bu yüzden büyük örneklemlerde hiçbir düzenli yansız kestirici daha iyisini yapamaz.

::: definition def:mle-asymptotic-normal (Asimptotik normal kestirici)
$\hat\theta_n$ kestirici dizisine, şu koşul sağlanıyorsa asimptotik varyansı $v(\theta) > 0$ olan, $\theta$ için bir **asimptotik normal kestirici** (asymptotically normal estimator) denir:
$$ \sqrt n \, (\hat\theta_n - \theta) \to \mathcal N(0, v(\theta)) \quad \text{dağılımda, şu dağılım altında: } P_\theta , \text{ şu değerlerin her biri için: } \theta \in \Theta . $$
:::

::: lean def:mle-asymptotic-normal
:::

Varyansı $\sigma^2$ olan bir dağılımın örneklem ortalaması, merkezî limit teoremine (@thm:clt) göre $v = \sigma^2$ ile asimptotik normaldir. Asimptotik normal bir kestirici tutarlıdır, çünkü $\hat\theta_n - \theta = \frac{1}{\sqrt n} \cdot \sqrt n(\hat\theta_n - \theta)$ olasılıkta 0'a yakınsar.

## Teorem

::: theorem thm:mle-asymptotic-normal (En çok olabilirlik kestiricisinin asimptotik normalliği) {lean="none: Mathlib has no asymptotic theory of the likelihood; the proof is long"}
@sec:mle-information içindeki düzenlilik koşullarını ve $0 < I(\theta_0) < \infty$ varsayımını kabul edin. Ayrıca $\frac{\partial^3}{\partial\theta^3} \ln f(x; \theta)$ üçüncü türevinin var olduğunu ve $E_{\theta_0} K(X) < \infty$ ile aşağıdaki eşitsizliği sağlayan bir $\delta > 0$ ve bir $K$ fonksiyonunun bulunduğunu varsayın:
$$ \Big| \frac{\partial^3}{\partial\theta^3} \ln f(x; \theta) \Big| \le K(x) \qquad \text{şu değerlerin her biri için: } x \text{ ve } |\theta - \theta_0| < \delta . $$
$\hat\theta_n$, olasılıkta $\hat\theta_n \to \theta_0$ ve $P_{\theta_0}(S_n(\hat\theta_n) = 0) \to 1$ koşullarını sağlayan kestiriciler olsun. O zaman şu geçerlidir:
$$ \sqrt n \, (\hat\theta_n - \theta_0) \to \mathcal N\Big(0, \frac{1}{I(\theta_0)}\Big) \quad \text{dağılımda, şu dağılım altında: } P_{\theta_0} . $$
:::

::: proof
$B_n$, $S_n(\hat\theta_n) = 0$ ve $|\hat\theta_n - \theta_0| < \delta$ olayı olsun. Varsayımlara göre $P(B_n) \to 1$. $B_n$ üzerinde, $S_n$ için $\theta_0$ noktasında Taylor teoremi (@thm:taylor-lagrange), $\theta_0$ ile $\hat\theta_n$ arasında öyle bir $\theta_n^*$ noktası verir ki
$$ 0 = S_n(\hat\theta_n) = S_n(\theta_0) + (\hat\theta_n - \theta_0) \, S_n'(\theta_0) + \tfrac12 (\hat\theta_n - \theta_0)^2 \, S_n''(\theta_n^*) . $$
Denklemi hata için çözün ve $\sqrt n$ ile çarpın:
$$ \sqrt n \, (\hat\theta_n - \theta_0) = \frac{ \frac{1}{\sqrt n} S_n(\theta_0) }{ -\frac1n S_n'(\theta_0) - \frac12 (\hat\theta_n - \theta_0) \frac1n S_n''(\theta_n^*) } . $$
Her parçanın limitini bulalım.

1. Pay, $\frac{1}{\sqrt n} \sum_i S(\theta_0; X_i)$ ifadesidir. Bu, ortalaması 0 (@prop:mle-score-mean-zero) ve varyansı $I(\theta_0)$ olan b.a.d. terimlerin ölçeklenmiş toplamıdır. Merkezî limit teoremine göre dağılımda $\mathcal N(0, I(\theta_0))$'a yakınsar.
2. Paydanın ilk terimi, $-\frac{\partial^2}{\partial\theta^2} \ln f(X_i; \theta_0)$ b.a.d. terimlerinin ortalamasıdır. Zayıf büyük sayılar yasasına ve @thm:mle-information-identity teoremine göre olasılıkta $I(\theta_0)$'a yakınsar.
3. $B_n$ üzerinde $|\frac1n S_n''(\theta_n^*)| \le \frac1n \sum_i K(X_i)$ olur ve bu, olasılıkta $E K(X)$'e yakınsar. Bu terim $\hat\theta_n - \theta_0 \to 0$ ile çarpılır, bu yüzden paydanın ikinci terimi olasılıkta 0'a yakınsar.

Böylece payda olasılıkta $I(\theta_0) > 0$'a yakınsar. [[slutsky-theorem|Slutsky teoremi]]ne (@thm:sdist-slutsky) göre oran, $\frac{1}{I(\theta_0)} \mathcal N(0, I(\theta_0)) = \mathcal N(0, \frac{1}{I(\theta_0)})$'a yakınsar. $B_n$ dışında formül geçersiz olabilir, ama $P(B_n^c) \to 0$ ve olasılığı 0'a giden olaylar üzerindeki bir değişiklik, dağılımda limiti değiştirmez.
:::

İspat, düzeneği gösterir. Gerçek değerdeki skor, bağımsız terimlerin toplamıdır. Bu yüzden varyansı $nI$ olan yaklaşık bir normal değişkendir. Skorun eğimi yaklaşık olarak $-nI$ sabitidir. Bu yüzden skorun kökü olan $\hat\theta_n$, yaklaşık olarak $\theta_0 + \frac{S_n(\theta_0)}{nI(\theta_0)}$ değerindedir. Hata, $nI$'ya bölünmüş bir normal değişkendir ve varyansı $\frac{nI}{(nI)^2} = \frac{1}{nI}$'dır.

::: example ex:mle-exponential-asymptotic
Üstel dağılımın hız parametresi için $\ln f = \ln\lambda - \lambda x$ ve $\frac{\partial^2}{\partial\lambda^2} \ln f = -\frac{1}{\lambda^2}$ olur, yani $I(\lambda) = \frac{1}{\lambda^2}$. Üçüncü türev $\frac{2}{\lambda^3}$'tür ve her $\lambda_0 > 0$ civarında sınırlıdır. Bu yüzden en çok olabilirlik kestiricisi $\hat\lambda_n = \frac{1}{\bar X_n}$ için $\sqrt n(\hat\lambda_n - \lambda) \to \mathcal N(0, \lambda^2)$ olur. $n = 50$ ve $\lambda = 1$ için $\hat\lambda$'nın standart sapması yaklaşık $\frac{1}{\sqrt{50}} \approx 0.141$'dir.
:::

Burada kesin dağılım bilinir ve bu, yaklaşımı kontrol etmemizi sağlar. $G = \sum_i X_i$ toplamının dağılımı $\operatorname{Gamma}(n, \lambda)$'dır ve $\hat\lambda = \frac nG$. $n = 50$ ve $\lambda = 1$ için $\hat\lambda$'nın tam beklenen değeri $\frac{n}{n-1} \approx 1.020$, tam standart sapması $0.147$'dir. @fig:mle-asymptotic içindeki resim, $Z = \sqrt{50}(\hat\lambda - 1)$ değişkeninin kesin dağılımını normal limitle karşılaştırır.

::: figure fig:mle-asymptotic {fig=p2-mle-asymptotic width=1}
$\lambda = 1$ ve $n = 50$ iken üstel dağılımın hız parametresinin en çok olabilirlik kestiricisi için $Z = \sqrt{50}\,(\hat\lambda - 1)$ değişkeninin kesin dağılımı. Genişliği 0.5 olan kutularla, gama dağılımından hesaplanmıştır. Eğri, $\mathcal N(0, 1)$ normal limitidir. Tam dağılım sağa yatıktır.
:::

::: pitfall pit:mle-asymptotic-tails (Normal limit en kötü kuyruklarda uyar)
@fig:mle-asymptotic içindeki resimde merkez iyi uyar, kuyruklar ise uymaz. Tam olasılıklar $P(Z > 2) = 0.050$ ve $P(Z < -2) = 0.006$'dır. Limitte ise her biri için $0.023$ çıkar. $0.056$ toplamı limitin $0.046$ değerine yakındır ama bu toplamın iki yana bölünüşü yanlıştır. Uyum başka bir ölçekte daha iyidir: $\ln \hat\lambda$, $\hat\lambda$'dan normale daha yakındır ve @sec:mle-standard-errors içindeki profil olabilirlik çarpıklığa uyum sağlar.
:::

## Parametrenin fonksiyonları

Değişmezlik nedeniyle $g(\theta)$'nın en çok olabilirlik kestiricisi $g(\hat\theta_n)$'dir. $g$'nin sürekli bir türevi varsa ve $g'(\theta_0) \neq 0$ ise [[delta-method|delta yöntemi]] (@prop:sdist-delta-method) şunu verir:
$$ \sqrt n \, \big( g(\hat\theta_n) - g(\theta_0) \big) \to \mathcal N\Big( 0, \frac{g'(\theta_0)^2}{I(\theta_0)} \Big) . $$
Asimptotik varyans, $g(\theta)$ için Cramér-Rao alt sınırının $n$ katıdır. Üstel model ve $g(\lambda) = \frac1\lambda$ ortalaması için formül $\frac{\lambda^{-4}}{\lambda^{-2}} = \frac{1}{\lambda^2}$ verir. Bu, $\sqrt n \, \bar X_n$'nin tam varyansıdır.

Asimptotik varyansı her $\theta$ için $\frac{1}{I(\theta)}$'ya eşit olan asimptotik normal bir kestiriciye asimptotik olarak etkin denir. Teorem, düzenli modellerde en çok olabilirlik kestiricisinin asimptotik olarak etkin olduğunu söyler. Momentler yöntemi genel olarak etkin değildir. Gama dağılımının şekil parametresi için moment kestiricisinin asimptotik varyansı, en çok olabilirlik kestiricisininkinden büyüktür. @exr:mle-gamma-compute aradaki farkı simülasyonla ölçer.

## Birden çok parametre

$\mathbb R^k$ içinde bir parametre için gradyan ve Hesse matrisiyle aynı ispat şunu verir:
$$ \sqrt n \, (\hat\theta_n - \theta_0) \to \mathcal N_k\big( 0, I(\theta_0)^{-1} \big) , $$
yani limit, $\mathbb R^k$ içinde kovaryans matrisi $I(\theta_0)^{-1}$ olan bir normal dağılımdır. Tek bir $\theta_j$ koordinatı için asimptotik varyans, $(I^{-1})_{jj}$ köşegen elemanıdır. Bu değer en az $\frac{1}{I_{jj}}$'dir; diğer koordinatlar bilinseydi elde edeceğimiz varyans budur. Bilinmeyen bozucu parametreler kesinlikten bir şey götürür; bilgi matrisi köşegen ise, @sec:mle-information kısmındaki normal modelde olduğu gibi, böyle bir kayıp olmaz.

::: check chk:mle-asymptotic
1. Bernoulli denemelerinden $p$'nin en çok olabilirlik kestiricisinin ve $\ln\frac{p}{1-p}$'nin en çok olabilirlik kestiricisinin asimptotik varyansını bulun.
2. Poisson modeli için $\sqrt n(e^{-\bar X_n} - e^{-\lambda})$'nın asimptotik dağılımını bulun.
3. $(0, \theta)$ üzerindeki düzgün model neden @thm:mle-asymptotic-normal teoremini sağlamaz?
:::
