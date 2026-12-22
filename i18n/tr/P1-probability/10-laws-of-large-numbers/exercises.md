---
title: Alıştırmalar
source: content/P1-probability/10-laws-of-large-numbers/exercises.md
source_hash: "d57330b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lln-sample-size {level=1}
@thm:weak-law biçimindeki Chebyshev eşitsizliğini kullanarak her durumda bir $n$ örneklem büyüklüğü bulun.

1. Bir zar hilesizdir. Zarın kaç kez atılması, atışların ortalamasının en az $0.95$ olasılıkla $3.5$'ten en çok $0.1$ uzakta olmasını sağlar?
2. Bir madenî para bilinmeyen bir $p$ olasılığıyla tura geliyor. Kaç atış, her $p$ için, tura sıklığının en az $0.9$ olasılıkla $p$'den en çok $0.01$ uzakta olmasını sağlar?
3. Bir makine şişeleri ortalama 500 ml ve standart sapma 2 ml ile dolduruyor. Kaç şişe, ortalama içeriğin en az $0.99$ olasılıkla 500 ml'den en çok $0.5$ ml uzakta olmasını sağlar?
:::

::: exercise exr:lln-weak-law-examples {level=1}
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun. Her dağılım için @thm:weak-law teoreminin uygulanıp uygulanmadığını söyleyin. Uygulanıyorsa $\overline{X}_n$ dizisinin limitini verin.

1. Ortalaması $3$ olan Poisson (@def:poisson).
2. Hızı $2$ olan üstel (@def:exponential-law).
3. $\{-1, 0, 1\}$ üzerinde düzgün.
4. Cauchy dağılımı (@def:cauchy-law).
5. $[1, \infty)$ üzerinde $\frac{3}{2} x^{-5/2}$ yoğunluğu. Burada ortalama sonlu, varyans sonsuzdur. @sec:lln-weak-law kısmındaki hangi sonuç uygulanır?
:::

::: exercise exr:lln-modes-examples {level=1}
$U$, $[0, 1]$ üzerinde düzgün olsun. Her dizi için olasılıkta, hemen hemen kesin ve dağılımda yakınsayıp yakınsamadığına karar verin ve limiti bulun.

1. $X_n = \frac{U}{n}$.
2. $X_n = U^n$.
3. $X_n = n \, \mathbf{1}_{\{U \le 1/n\}}$. Ayrıca $\mathbb{E}[X_n]$ değerini hesaplayın. $\mathbb{E}[X_n]$, limitin beklenen değerine yakınsar mı?
4. $X_n = (-1)^n U$.
:::

::: exercise exr:lln-chernoff-binomial {level=2}
$S_n$, $n$ ve $p$ parametreli binom dağılımlı olsun ve $p < a < 1$ olsun.

1. $(1 - p + pe^t)^n$ moment üreten fonksiyonuyla @thm:chernoff-bound teoremini kullanarak $\mathbb{P}(S_n \ge an) \le e^{-n D(a \| p)}$ olduğunu gösterin. Burada $D(a \| p) = a \ln\frac ap + (1 - a) \ln\frac{1 - a}{1 - p}$.
2. $D(a \| p) > 0$ olduğunu ve $D(a \| p) \ge 2(a - p)^2$ olduğunu gösterin. @thm:hoeffding ile karşılaştırın.
3. $n = 100$, $p = 0.1$ ve $a = 0.2$ için Chernoff sınırını, $\mathbb{P}(|S_n - 10| \ge 10)$ için Chebyshev sınırını ve $0.0020$ olan kesin değeri hesaplayın.
:::

::: exercise exr:lln-chernoff-poisson {level=2}
$X$, ortalaması $\lambda$ olan Poisson dağılımlı olsun; yani $\mathbb{E}[e^{tX}] = e^{\lambda(e^t - 1)}$.

1. $a > \lambda$ için $\mathbb{P}(X \ge a) \le e^{-\lambda} \left( \frac{e\lambda}{a} \right)^a$ olduğunu gösterin.
2. Sınırı $\lambda = 2$ ve $a = 6$ için hesaplayın; $0.0166$ olan kesin değerle ve Markov eşitsizliğiyle karşılaştırın.
:::

::: exercise exr:lln-chernoff-normal {level=2}
$Z$ standart normal olsun ve $\mathbb{E}[e^{tZ}] = e^{t^2/2}$ olsun (@prop:mgf-normal).

1. $a > 0$ için $\mathbb{P}(Z \ge a) \le e^{-a^2/2}$ olduğunu gösterin.
2. $a = 3$ için $0.0111$ sınırını, $0.00135$ olan gerçek değerle ve $\mathbb{P}(|Z| \ge 3)$ için Chebyshev sınırıyla karşılaştırın.
3. $Z_1, \ldots, Z_n$ bağımsız ve standart normal olsun. Aynı yöntemle $\mathbb{P}(\overline{Z}_n \ge \varepsilon)$ değerini sınırlayın.
:::

::: exercise exr:lln-typewriter {level=2}
@ex:lln-typewriter örneğindeki iddiaları tam olarak ispatlayın.

1. Her $n \ge 1$ için $n + 1 = 2^k + j$ yazın; burada $k \ge 1$ ve $0 \le j < 2^k$. $n$ numaralı parçanın $[\frac{j}{2^k}, \frac{j + 1}{2^k}]$ olduğunu, $\mathbb{P}(X_n \ne 0) = 2^{-k}$ olduğunu ve $X_n$'in olasılıkta 0'a yakınsadığını gösterin.
2. Her $\omega \in [0, 1]$ ve her $k \ge 1$ için $2^k \le n + 1 < 2^{k+1}$ ve $X_n(\omega) = 1$ olacak şekilde bir $n$ bulunduğunu gösterin. Hiçbir $\omega$ için $X_n(\omega)$ dizisinin yakınsamadığı sonucuna varın.
3. $X_{n_k}$ hemen hemen kesin olarak 0'a yakınsayacak biçimde bir $n_1 < n_2 < \cdots$ alt dizisi bulun.
:::

::: exercise exr:lln-subsequence {level=2}
$X_n$ olasılıkta $X$'e yakınsasın. $X_{n_k}$ hemen hemen kesin olarak $X$'e yakınsayacak biçimde bir $n_1 < n_2 < \cdots$ alt dizisi bulunduğunu gösterin. $n_k$ değerini $\mathbb{P}(|X_{n_k} - X| > 2^{-k}) \le 2^{-k}$ olacak şekilde seçin ve @thm:borel-cantelli-first teoremini kullanın.
:::

::: exercise exr:lln-constant-limit {level=2}
$c$ bir sayı olsun ve $X_n$ dağılımda $c$'ye yakınsasın. $X_n$'in olasılıkta da $c$'ye yakınsadığını gösterin. Demek ki limit sabit olduğunda iki yakınsama türü aynıdır; @ex:lln-flip örneğinde durum böyle değildi.
:::

::: exercise exr:lln-uncorrelated {level=2}
$X_1, X_2, \ldots$ aynı $\mu$ ortalamasına ve en çok $\sigma^2$ olan varyanslara sahip olsun ve $i \ne j$ için $\operatorname{Cov}(X_i, X_j) = 0$ olsun (@def:covariance).

1. $\operatorname{Var}(S_n) \le n\sigma^2$ olduğunu ve $\overline{X}_n$'in olasılıkta $\mu$'ye yakınsadığını gösterin.
2. $Y_1, Y_2, \ldots$ bağımsız ve aynı dağılımlı olsun, $\mathbb{P}(Y_i = 1) = \mathbb{P}(Y_i = -1) = \frac12$ olsun. $X_1, X_2, \ldots$ dizisi, üçerli bloklar hâlinde $Y_1, Y_2, Y_1 Y_2, Y_3, Y_4, Y_3 Y_4, \ldots$ olsun. $X_n$ değişkenlerinin ikişerli korelasyonsuz olduğunu ama bağımsız olmadığını gösterin ve $\overline{X}_n$ dizisinin limitini bulun.
3. Şimdi yalnızca, $0 \le c < 1$ olan bir $c$ sabiti için $\operatorname{Cov}(X_i, X_j) \le c^{|i - j|}$ olsun. Zayıf yasanın yine geçerli olduğunu gösterin.
:::

::: exercise exr:lln-hoeffding-poll {level=2}
Bir anket, bağımsız seçilen $n$ kişiye bir planı destekleyip desteklemediklerini soruyor. $p$, desteğin gerçek oranı olsun.

1. Anket oranının en az $0.99$ olasılıkla $p$'den en çok $0.02$ uzakta olması için gereken $n$ değerini Chebyshev ile ve @thm:hoeffding ile bulun.
2. Anket $n = 2500$ kullanıyor ve $0.52$ oranını buluyor. $\delta = 0.05$ riskiyle Hoeffding aralığını verin. İnsanların çoğunun planı desteklediğini söyleyebilir misiniz?
3. Bir gazete yılda her biri $0.05$ riskli 20 böyle anket yapıyor. Birleşim sınırını kullanarak yılın aralıklarından en az birinin kendi $p$ değerini kaçırma olasılığını sınırlayın.
:::

::: exercise exr:lln-hoeffding-sum {level=2}
Bir dükkân 100 faturanın her birini en yakın avroya yuvarlıyor. Yuvarlama hataları bağımsız ve $[-0.5, 0.5]$ üzerinde düzgündür. $S$ toplam hata olsun.

1. @thm:hoeffding teoreminin ilk biçimini kullanarak $\mathbb{P}(|S| \ge 10)$ ve $\mathbb{P}(|S| \ge 20)$ değerlerini sınırlayın.
2. Aynı olasılıkları Chebyshev eşitsizliğiyle sınırlayın. $[-0.5, 0.5]$ üzerindeki düzgün dağılımın varyansı $\frac{1}{12}$'dir.
3. 10 avro için hangi sınır, 20 avro için hangi sınır daha iyidir? Her eşitsizliğin kullandığı bilgiyle açıklayın.
:::

::: exercise exr:lln-monte-carlo-ball {level=2 compute=true}
Bu alıştırma `examples/P1/montecarlo` paketini kullanır.

1. $\mathbb{R}^{10}$ içindeki birim yuvarın hacmi $\frac{\pi^5}{120} \approx 2.550$'dir. $[-1, 1]^{10}$ küpünde düzgün biçimde $n$ nokta çeken ve yuvardaki noktaları sayan bir program yazın. $n = 10^4, 10^5, 10^6$ için hacim kestirimini, yani oranın $1024$ katını, $\delta = 0.05$ ile bir Hoeffding hata çubuğuyla birlikte verin.
2. Oran yaklaşık $0.0025$'tir. Hata çubuğunun hacme göre neden büyük olduğunu açıklayın. Bunu Bölüm 11'deki $1.96 \cdot 1024 \cdot \sqrt{\hat p (1 - \hat p)/n}$ hata çubuğuyla karşılaştırın.
3. Paketteki `Pi` fonksiyonunu $n = 1000$ ve $\delta = 0.1$ ile 1000 kez çalıştırın. $\pi$ değerini içeren aralıkları sayın ve garantiyle karşılaştırın.
:::

::: exercise exr:lln-lean-strong-law {level=2 lean=true}
Mathlib'de `ProbabilityTheory.strong_law_ae_real`, gerçek değişkenler için güçlü yasadır. Koşulları şunlardır: `X 0` integrallenebilirdir, `X i` değişkenleri ikişerli bağımsızdır ve her `X i`, `X 0` ile aynı dağılıma sahiptir (`ProbabilityTheory.IdentDistrib`). İspatı tamamlayın.

```lean
open MeasureTheory ProbabilityTheory Filter Topology Finset

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (X : ℕ → Ω → ℝ) (hint : Integrable (X 0) P)
    (hindep : Pairwise fun i j => IndepFun (X i) (X j) P)
    (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    ∀ᵐ ω ∂P, Tendsto (fun n : ℕ => (∑ i ∈ range n, X i ω) / n) atTop (𝓝 P[X 0]) := by
  sorry
```

Sonra `MeasureTheory.tendstoInMeasure_of_tendsto_ae` teoreminin bu sonucu zayıf yasaya nasıl çevirdiğini sözle açıklayın. Mathlib teoremi yalnızca ikişerli bağımsızlık ister. Bunu @thm:strong-law ile karşılaştırın.
:::

::: lean exr:lln-lean-strong-law
:::

::: exercise exr:lln-strong-law-details {level=3}
$Y_1, Y_2, \ldots$ bağımsız ve aynı dağılımlı olsun; $\mathbb{E}[Y_i] = 0$, $\mathbb{E}[Y_i^2] = \sigma^2$ ve $\mathbb{E}[Y_i^4] = K < \infty$ olsun, ayrıca $T_n = Y_1 + \cdots + Y_n$ olsun.

1. $\mathbb{E}[T_n^4] = nK + 3n(n - 1)\sigma^4$ eşitliğinin tam olarak sağlandığını gösterin.
2. Formülü $n = 2$ için ve her biri $\frac12$ olasılıkla $Y_i = \pm 1$ iken dört sonucu listeleyerek kontrol edin.
3. Yalnızca ikinci momentle, kareler boyunca bir güçlü yasa: $X_i$ değişkenleri bağımsız ve aynı dağılımlı ve sonlu varyanslı iken $\overline{X}_{k^2}$'nin hemen hemen kesin olarak $\mu$'ye yakınsadığını gösterin. Chebyshev eşitsizliğini ve @lem:lln-fast-convergence lemmasını kullanın.
4. Şimdi ayrıca $0 \le X_i \le 1$ olsun. $k^2 \le n < (k + 1)^2$ için $\frac{k^2}{n} \overline{X}_{k^2} \le \overline{X}_n \le \frac{(k + 1)^2}{n} \overline{X}_{(k+1)^2}$ olduğunu gösterin. $\overline{X}_n$'in hemen hemen kesin olarak $\mu$'ye yakınsadığı sonucuna varın.
:::

::: exercise exr:lln-bernstein-lipschitz {level=3}
$f : [0, 1] \to \mathbb{R}$ fonksiyonu, tüm $s, t$ için $|f(s) - f(t)| \le L |s - t|$ koşulunu sağlasın.

1. @eq:lln-bernstein-mean ve Jensen eşitsizliğini kullanarak $|B_n f(x) - f(x)| \le L \sqrt{\frac{x(1 - x)}{n}} \le \frac{L}{2\sqrt n}$ olduğunu gösterin.
2. $f$ sürekli bir ikinci türeve sahip olsun. $|B_n f(x) - f(x)| \le \frac{\lVert f'' \rVert}{8n}$ olduğunu gösterin; burada $\lVert f'' \rVert$, $|f''|$ fonksiyonunun $[0, 1]$ üzerindeki en büyük değeridir.
3. @fig:lln-bernstein içindeki hatalarla ve N1'in @exr:fs-bernstein-lipschitz alıştırmasıyla karşılaştırın.
:::

::: exercise exr:lln-truncation {level=4 source=khinchin1929}
Khinchin'in zayıf yasası: $X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun, $\mathbb{E}[|X_1|] < \infty$ olsun ve ortalaması $\mu$ olsun. O zaman varyans üzerine hiçbir koşul olmadan $\overline{X}_n$ olasılıkta $\mu$'ye yakınsar [@khinchin1929].

1. $n \ge 1$ ve $i \le n$ için $Y_{n,i} = X_i \mathbf{1}_{\{|X_i| \le \varepsilon^3 n\}}$ olsun. $\mathbb{P}(Y_{n,i} \ne X_i \text{ olan bir } i \le n) \le n \, \mathbb{P}(|X_1| > \varepsilon^3 n)$ olduğunu ve bunun 0'a gittiğini gösterin. $n \mathbb{P}(|X_1| > cn) \le \frac1c \mathbb{E}[|X_1| \mathbf{1}_{\{|X_1| > cn\}}]$ eşitsizliğini kullanın.
2. $\mathbb{E}[Y_{n,1}] \to \mu$ olduğunu gösterin.
3. $\operatorname{Var}(Y_{n,1}) \le \mathbb{E}[Y_{n,1}^2] \le \varepsilon^3 n \, \mathbb{E}[|X_1|]$ olduğunu gösterin.
4. Chebyshev eşitsizliğini $\frac1n \sum_{i \le n} Y_{n,i}$ değişkenine uygulayın ve ispatı bitirin.
:::

::: exercise exr:lln-borel-normal {level=4 source=borel1909}
Bir $x \in [0, 1)$ sayısında, $b$ tabanındaki açılımda $k$ basamaklık her blok $b^{-k}$ limit sıklığına sahipse $x$ sayısına $b$ tabanında normal denir. 1909'da Émile Borel, hemen hemen her sayının her tabanda normal olduğunu ispatladı [@borel1909].

1. $U$, $[0, 1)$ üzerinde düzgün olsun ve 10 tabanındaki basamakları $D_1, D_2, \ldots$ olsun. @thm:cp-coin-tossing teoremindeki gibi, basamakların bağımsız ve aynı dağılımlı ve $\{0, \ldots, 9\}$ üzerinde düzgün olduğunu gösterin.
2. @cor:lln-frequency sonucunu kullanarak her basamağın hemen hemen kesin $\frac{1}{10}$ limit sıklığına sahip olduğunu gösterin.
3. $k$ basamaklık bir blok için “blok $i$ numaralı yerde başlar” olayları bağımsız değildir. $i$ yerlerini $i \bmod k$ değerine göre $k$ sınıfa ayırın ve güçlü yasayı her sınıfta uygulayın.
4. Sayılabilir çoklukta taban, blok ve uzunluk vardır. @thm:union-bound ile hemen hemen her sayının her tabanda normal olduğu sonucuna varın. 10 tabanında normal olmayan bir sayı söyleyin.
:::

## Konuşalım

- Bir arkadaşınıza “çok sayıda atıştan sonra tura sıklığı $\frac12$ civarındadır” ile “çok sayıda turadan sonra yazı gelme olasılığı artar” arasındaki farkı açıklayın. Hangisi büyük sayılar yasasıdır?
- Bir arkadaşınızla tartışın: bir sigortacı da bir kumarhane de büyük sayılar yasasına dayanır. Yasanın işlemesi için müşterilerinden neye ihtiyaçları var? Bir sel durumundaki gibi riskler bağımlı olduğunda ne ters gidebilir?
- Olasılık bilmeyen birine 2000 kişilik bir anketin 100 milyon nüfuslu bir ülkeyi neden betimleyebildiğini açıklayın. Ülkenin büyüklüğü önemli mi?
- Haberlerde çok sayıda durumun ortalamasını kullanan bir iddia bulun. İddianın inandırıcı olması için örneklemin ne kadar büyük olması gerektiğini söylemek üzere Hoeffding eşitsizliğini kullanın.
- Küçük proje: üzerine çeyrek daire çizilmiş bir kareye pirinç atarak $\pi$ sayısını kestirin. Taneleri sayın, bir hata çubuğu verin ve atışların bağımsız ve düzgün olup olmadığını tartışın.
