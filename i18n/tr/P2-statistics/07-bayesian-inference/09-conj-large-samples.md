---
title: "Büyük örneklemler ve Bayes faktörleri"
source: content/P2-statistics/07-bayesian-inference/09-conj-large-samples.md
source_hash: "d6572597"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:conj-sensitivity örneğinde üç önsel dağılım, 100 denemeden sonra neredeyse aynı sonsal dağılımı verdi. Bu kısım, sonsal dağılımın gerçek değerde yoğunlaştığını ispatlar, aldığı normal biçimi gösterir ve sonra iki modelin karşılaştırılmasına geçer.

## Sonsal dağılım yoğunlaşır

::: proposition prop:conj-concentration (Beta-binom modelinde yoğunlaşma)
$X_1, X_2, \dots$ bağımsız Bernoulli($p_0$) denemeleri olsun, $K_n = X_1 + \dots + X_n$ olsun ve önsel dağılım $\operatorname{Beta}(a, b)$ olsun. Her $\varepsilon > 0$ için, 1 olasılıkla,
$$ P(|p - p_0| > \varepsilon \mid K_n) \to 0 \quad \text{şu durumda: } n \to \infty . $$
:::

::: proof
Sonsal dağılım $\operatorname{Beta}(a + K_n, b + n - K_n)$ dağılımıdır. Ortalaması $m_n$, varyansı $v_n$ olsun. Sonsal dağılıma uygulanan Chebyshev eşitsizliği (@thm:chebyshev-inequality) şunu verir:
$$ P(|p - p_0| > \varepsilon \mid K_n) \le \frac{E((p - p_0)^2 \mid K_n)}{\varepsilon^2} = \frac{v_n + (m_n - p_0)^2}{\varepsilon^2} . $$
Bir $\operatorname{Beta}(c, d)$ dağılımının varyansı $\frac{c}{c+d}\frac{d}{c+d}\frac{1}{c+d+1} \le \frac{1}{4(c + d + 1)}$ değerindedir. Bu yüzden $v_n \le \frac{1}{4(a + b + n + 1)} \to 0$ olur. @prop:conj-posterior-mean-weights gereğince $m_n = w_n \frac{K_n}{n} + (1 - w_n)\frac{a}{a+b}$ ve $w_n \to 1$ bulunur. Güçlü büyük sayılar yasasından (@thm:strong-law), 1 olasılıkla $\frac{K_n}{n} \to p_0$ olur, dolayısıyla $m_n \to p_0$ olur. Böylece sınır 0'a yakınsar.
:::

::: lean prop:conj-concentration
:::

Aynı sonuç, önsel dağılım gerçek değerin her komşuluğuna pozitif kütle verdiği sürece geniş bir model ve önsel dağılım sınıfı için de geçerlidir. @pit:conj-zero-prior bu koşulun neden gerektiğini gösterir.

## Normal biçim

Sonsal dağılım yalnızca yoğunlaşmaz, aynı zamanda normal hâle gelir. Düzgün önsel için $\operatorname{Beta}(K_n + 1, n - K_n + 1)$ sonsal dağılımının ortalaması $\frac{K_n + 1}{n + 2}$, varyansı ise $\frac{\hat p(1 - \hat p)}{n}$ değerine yakındır. Burada $\hat p = \frac{K_n}{n}$ olur. Bu değer, $I(p) = \frac{1}{p(1-p)}$ Fisher bilgisiyle $\frac{1}{n I(\hat p)}$ eder. Yani sonsal dağılım $\operatorname{N}(\hat p, \frac{1}{n I(\hat p)})$ dağılımına yakındır (@fig:conj-bvm). Bu, en çok olabilirlik kestiricisinin büyük örneklemlerde sahip olduğu dağılımdır (@thm:mle-asymptotic-normal); yalnızca $\hat p$ ile $p$'nin rolleri yer değiştirmiştir.

::: figure fig:conj-bvm {fig=p2-conj-bvm width=0.8}
Düzgün önsel dağılımdan elde edilen, $p$'nin sonsal dağılımı (düz çizgi) ve $\operatorname{N}(\hat p, \frac{\hat p(1-\hat p)}{n})$ normal dağılımı (kesikli çizgi). (a) 20 denemede 6 başarı: $\operatorname{Beta}(7, 15)$ sonsal dağılımı sağa çarpıktır. (b) 200 denemede 60 başarı: iki eğri neredeyse çakışır.
:::

Bernstein-von Mises teoremi bunu kesinleştirir. Sonlu boyutlu parametreli pürüzsüz bir model ve $\theta_0$ gerçek değerinde sürekli pozitif yoğunluğa sahip bir önsel dağılım alın. Verilerin $\theta_0$'ı ondan uzak değerlerden ayırt edebildiğini de varsayın. Yani her $\varepsilon > 0$ için, $\theta_0$'ı $|\theta - \theta_0| \ge \varepsilon$ olan bütün $\theta$'lara karşı test eden ve iki hata olasılığı da $n \to \infty$ iken 0'a yakınsayan testler vardır. İkinci hata olasılığı bunu $\theta$'ya göre düzgün biçimde yapmalıdır. Bernoulli denemeleri için, $|\hat p - p_0| \ge \frac{\varepsilon}{2}$ olduğunda reddeden test bunu sağlar. Bu koşullar altında sonsal dağılım ile $\operatorname{N}(\hat\theta_n, \frac{1}{n I(\theta_0)})$ toplam varyasyon uzaklığında yakındır ve bunun olasılığı 1'e yakınsar. P7 bunu ispatlar. Bunun bir sonucu olarak büyük örneklemlerde bir inanılır aralık, Bölüm 5'teki Wald aralığına yakındır ve bu yüzden belirtilen kapsamaya yakın bir kapsama sahiptir.

## Bayes faktörleri

Aynı veri için, her biri kendi önsel dağılımına sahip $M_0$ ve $M_1$ modellerini karşılaştırmak için, verinin her modeldeki marjinal yoğunluğunu @eq:conj-marginal ile hesaplayın.

::: definition def:conj-bayes-factor (Bayes faktörü)
$m_0(x)$ ve $m_1(x)$, verinin $M_0$ ve $M_1$ modellerindeki marjinal yoğunlukları olsun. $M_0$'ın $M_1$'e karşı **Bayes faktörü** (Bayes factor) $B_{01}(x) = \frac{m_0(x)}{m_1(x)}$ değeridir.
:::

::: lean def:conj-bayes-factor
:::

Modellerin önsel olasılıkları $P(M_0)$ ve $P(M_1)$ ise Bayes kuralı şunu verir:
$$ \frac{P(M_0 \mid x)}{P(M_1 \mid x)} = B_{01}(x) \cdot \frac{P(M_0)}{P(M_1)} : $$
sonsal bahis oranı, önsel bahis oranı ile Bayes faktörünün çarpımıdır. Yani $B_{01}$, önsel bahis oranı ne olursa olsun, verinin bahis oranını ne kadar kaydırdığını ölçer. $\theta = \theta_0$ biçimindeki bir nokta hipotezi, bütün önsel kütlesi $\theta_0$ noktasında olan $M_0$ modelidir; bu yüzden $m_0(x) = f(x \mid \theta_0)$ olur. @sec:hyt-logic dilinde $M_0$ bir [[null-hypothesis|sıfır hipotezi]]dir ve $B_{01}$ onun lehindeki kanıtı ölçer; bir test ise yalnızca onun aleyhindeki kanıtı ölçer.

::: example ex:conj-bayes-factor-seeds (Oran yarıya eşit mi?)
Minh'in 20 tohumdan 14'ünün çimlenmesi için $M_0: p = \frac12$ ile $M_1: p \sim \operatorname{Unif}(0, 1)$ modellerini karşılaştırın. O zaman $m_0 = \binom{20}{14} 2^{-20}$ ve $m_1 = \int_0^1 \binom{20}{14} p^{14}(1-p)^6 \, dp = \frac{1}{21}$ olur. Böylece $B_{01} = 21 \binom{20}{14} 2^{-20} = 0.78$ bulunur. Önsel bahis oranı 1 ise $P(M_0 \mid x) = \frac{0.78}{1.78} = 0.44$ olur. Veri $M_1$'i destekler ama yalnızca az bir farkla.
:::

## Lindley paradoksu

Bir Bayes faktörü ile bir [[p-value|p-değeri]] keskin biçimde ayrışabilir. Lindley bu etkiyi 1957'de anlattı [@lindley1957].

::: example ex:conj-lindley (Çok deneme, küçük bir etki)
$n = 10\,000$ denemede $k = 5100$ başarı var. $z = \frac{k - n/2}{\sqrt{n}/2} = 2.0$ istatistiği iki yönlü p-değeri olarak $0.046$ verir, bu yüzden [[significance-level|anlamlılık düzeyi]] $\%5$ olan bir test $p = \frac12$ hipotezini reddeder. $M_1$ altında düzgün önsel dağılımla, @ex:conj-bayes-factor-seeds örneğindeki hesap şunu verir:
$$ B_{01} = (n + 1)\binom{n}{k}2^{-n} = 10.8 . $$
Veri, $p = \frac12$ hipotezini 10.8 çarpanıyla destekler.
:::

Paradoksun basit bir nedeni vardır. $M_1$ altında düzgün önsel dağılım kütlesini $[0, 1]$ üzerine yayar ve bu kütlenin çoğu, verinin dışladığı $0.3$ ya da $0.8$ gibi değerlerdedir. $\frac12$ noktası veriyi bu ortalamadan daha iyi öngördü. Stirling formülünden, sabit bir $z$ için $B_{01} \approx \sqrt{\frac{2n}{\pi}} e^{-z^2/2}$ olur. Yani sabit bir p-değeri için $B_{01}$, $\sqrt n$ gibi büyür ve yeterince büyük bir örneklem, sabit herhangi bir p-değerinin $M_0$'ı desteklemesini sağlar.

::: pitfall pit:conj-bayes-factor-prior (Bayes faktörü önsel dağılıma bağlıdır)
Düz bir önsel dağılımla elde edilen sonsal dağılım çoğu zaman olabilirlik fonksiyonuna yakındır ve önsel dağılımın etkisi azdır. Bayes faktörü böyle değildir: $m_1(x)$, olabilirlik fonksiyonunun önsel dağılım üzerindeki ortalamasıdır ve daha geniş bir önsel dağılım onu düşürür. $M_1$ altında uygun olmayan bir önsel, $B_{01}$ değerini keyfî bir sabite bağımlı kılar ve kullanılamaz.
:::

::: check chk:conj-large-samples
1. @prop:conj-concentration ispatında hangi adım güçlü yasaya ihtiyaç duyar, hangisi yalnızca cebirle yapılır?
2. @ex:conj-bayes-factor-seeds örneğindeki $M_1$ altında, her $k$ için neden $m_1(x) = \frac{1}{21}$ olur?
:::
