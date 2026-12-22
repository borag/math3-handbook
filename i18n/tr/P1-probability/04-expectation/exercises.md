---
title: Alıştırmalar
source: content/P1-probability/04-expectation/exercises.md
source_hash: "4f2b0f7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:exp-means-variances {level=1}
Her rastgele değişkenin ortalamasını ve varyansını bulun.

1. $\{1, 2, \ldots, n\}$ üzerinde düzgün olan $X$.
2. $[0, 1]$ üzerinde yoğunluğu $3x^2$ olan $X$.
3. $\mathbb{P}(X = -1) = \mathbb{P}(X = 1) = \frac14$ ve $\mathbb{P}(X = 0) = \frac12$ olan $X$.
:::

::: exercise exr:exp-lotus-compute {level=1}
$X$, $[0, 2]$ üzerinde düzgün olsun. @thm:lotus ile $\mathbb{E}[X^3]$, $\mathbb{E}[e^X]$ ve $\mathbb{E}\big[\frac{1}{1 + X}\big]$ değerlerini bulun. Her birini, $\mathbb{E}[X] = 1$ değerinin aynı fonksiyondaki değeriyle karşılaştırın.
:::

::: exercise exr:exp-indicators {level=1}
$A$ ve $B$ olay olsun.

1. Her $k \ge 1$ için $\mathbb{E}[\mathbf{1}_A^k] = \mathbb{P}(A)$ olduğunu gösterin.
2. $\mathbb{P}(A)$ hangi değeri aldığında $\operatorname{Var}(\mathbf{1}_A)$ en büyük olur?
3. $\mathbf{1}_A \mathbf{1}_B = \mathbf{1}_{A \cap B}$ ve $\mathbf{1}_{A \cup B} = \mathbf{1}_A + \mathbf{1}_B - \mathbf{1}_{A \cap B}$ olduğunu gösterin. Beklenen değerleri alın ve @thm:probability-properties ile karşılaştırın.
:::

::: exercise exr:exp-markov-chebyshev {level=1}
Bir dükkândaki bir saatlik müşteri sayısı $X \ge 0$ olsun ve ortalaması 5 olsun.

1. Markov eşitsizliği ile $\mathbb{P}(X \ge 20)$ değerini sınırlayın.
2. Şimdi ayrıca $\operatorname{Var}(X) = 4$ olsun. Chebyshev eşitsizliği ile $\mathbb{P}(X \ge 20)$ değerini sınırlayın.
3. $\mathbb{P}(1 < X < 9)$ değerini alttan sınırlayın.
:::

::: exercise exr:exp-geometric-tail {level=2}
$N$, tura gelme olasılığı $q \in (0, 1]$ olan bir madenî parayı ilk turaya kadar atma sayısı olsun.

1. $\mathbb{P}(N \ge n)$ değerini bulun ve @prop:tail-formula ile $\mathbb{E}[N]$ değerini bulun.
2. $m \ge 1$ tam sayısı için kuyruk formülüyle $\mathbb{E}[\min(N, m)]$ değerini bulun.
3. Bir oyuncu ilk turaya kadar, ama en çok $m$ kez atıyor. $q = \frac12$ iken atma sayısının ortalamasının $\mathbb{E}[N]$ değerinin en az $\%99$'u olması için $m$ ne kadar büyük olmalıdır?
:::

::: exercise exr:exp-affine-variance {level=2}
1. $\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$ eşitliğini, $\mathbb{E}[X^2] - \mathbb{E}[X]^2$ formülünü kullanmadan @def:variance ile ispatlayın.
2. Bir sınav skoru $X$'in ortalaması 50, standart sapması 10'dur. $aX + b$'nin ortalaması 100 ve standart sapması 15 olacak şekilde $a > 0$ ve $b$ sayılarını bulun.
3. $\sigma_X > 0$ olsun. $Z = (X - \mu)/\sigma_X$ değişkeninin ortalamasının 0 ve varyansının 1 olduğunu gösterin.
:::

::: exercise exr:exp-empty-boxes {level=2}
$n$ topu $n$ kutuya atın. Her top, diğer toplardan bağımsız olarak, düzgün rastgele seçilen bir kutuya gitsin.

1. Gösterge değişkenleri kullanarak boş kutuların beklenen sayısının $n (1 - \frac1n)^n$ olduğunu gösterin.
2. Bu sayının $n$'ye bölümünün $\frac1e$'ye yakınsadığını gösterin.
3. İçinde tam olarak bir top bulunan kutuların beklenen sayısını bulun.
:::

::: exercise exr:exp-best-constant {level=2}
$\mathbb{E}[X^2] < \infty$ ve $\mu = \mathbb{E}[X]$ olsun.

1. Her $c$ sayısı için $\mathbb{E}[(X - c)^2] = \operatorname{Var}(X) + (\mu - c)^2$ olduğunu gösterin.
2. Ortalamanın, hata kareler ortalaması anlamında $X$ için en iyi sabit tahmin olduğu sonucuna varın.
3. $X$, $\{0, 1, 5\}$ üzerinde düzgün olsun. $\mu$ tahmininin hata kareler ortalamasını, ortanca 1 tahminininkiyle karşılaştırın.
:::

::: exercise exr:exp-exponential-moments {level=2}
$X$, $\lambda > 0$ hızıyla üstel olsun. $k$ üzerinden tümevarımla ve kısmi integrasyonla, $k = 0, 1, 2, \ldots$ için $\mathbb{E}[X^k] = \frac{k!}{\lambda^k}$ olduğunu ispatlayın. Sonra üçüncü merkezî momenti $\mathbb{E}[(X - \frac1\lambda)^3]$ bulun.
:::

::: exercise exr:exp-running-means {level=2 compute=true}
Bu alıştırma `examples/P1/runningmean` paketini kullanır.

1. $U$, $(0, 1)$ aralığında düzgün olsun. $\tan(\pi(U - \frac12))$ değişkeninin dağılım fonksiyonunun $\frac12 + \frac1\pi \arctan x$ olduğunu, yani Cauchy dağılımına sahip olduğunu gösterin.
2. $10^6$ Cauchy örneğinin ve $10^6$ standart normal örneğin birikimli ortalamalarını hesaplayan bir program yazın. Bunları $n = 10, 100, \ldots, 10^6$ için yazdırın ve @sec:exp-densities kısmındaki tabloyla karşılaştırın.
3. Her biri 1000 örnekten oluşan 400 çalıştırma yapın ve iki dağılım için de son ortalaması $[-1, 1]$ dışında kalan çalıştırmaları sayın. Sayıları açıklayın.
:::

::: exercise exr:exp-lean-chebyshev {level=2 lean=true}
Mathlib'de `X` değişkeninin `P` ölçüsüne göre beklenen değeri `P[X]` integralidir ve `variance X P` varyanstır. `MemLp X 2 P` koşulu $\mathbb{E}[X^2] < \infty$ olduğunu söyler. Chebyshev eşitsizliği `ProbabilityTheory.meas_ge_le_variance_div_sq` teoremidir. İspatı tamamlayın.

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (X : Ω → ℝ) (hX : MemLp X 2 P) (t : ℝ) (ht : 0 < t) :
    P {ω | t ≤ |X ω - P[X]|} ≤ ENNReal.ofReal (variance X P / t ^ 2) := by
  sorry
```
:::

::: lean exr:exp-lean-chebyshev
:::

::: exercise exr:exp-jensen-cases {level=3}
@thm:jensen teoremini, bu bölümün iki durumunda @def:expectation-general kullanmadan ispatlayın.

1. $X$ kesikli olsun ve değerlerini açık bir $I$ aralığından alsın. $\varphi$, $I$ üzerinde dışbükey olsun ve $\sum |x| \, p_X(x) < \infty$ ile $\sum |\varphi(x)| \, p_X(x) < \infty$ sağlansın. $\varphi(\mathbb{E}[X]) \le \mathbb{E}[\varphi(X)]$ eşitsizliğini yalnızca toplamlarla ispatlayın.
2. Aynısını yoğunluğu olan $X$ için yalnızca integrallerle yapın.
3. $\varphi$ kesin dışbükey olsun. Eşitliğin yalnızca $\mathbb{P}(X = \mathbb{E}[X]) = 1$ iken geçerli olduğunu gösterin.
:::

::: exercise exr:exp-cauchy-no-mean {level=3}
$f(x) = \frac{1}{\pi(1 + x^2)}$ Cauchy yoğunluğu olsun.

1. Her $b > 0$ için $\int_{-b}^{b} x f(x) \, dx = 0$ olduğunu gösterin.
2. $b \to \infty$ iken $\int_{-b}^{2b} x f(x) \, dx \to \frac{\ln 2}{\pi}$ olduğunu gösterin.
3. Her $L$ sayısı için, uçları sonsuza götürmenin integrallerin $L$'ye yakınsayacağı bir yolunu bulun. Bunun, Cauchy dağılımının ortalamasının olmadığını neden gösterdiğini açıklayın.
4. $0 < r < 1$ için $\mathbb{E}[|X|^r] < \infty$ olduğunu gösterin.
:::

::: exercise exr:exp-lyapunov {level=3}
$0 < r < s$ olsun ve $\mathbb{E}[|X|^s] < \infty$ olsun. $(0, \infty)$ üzerinde $\varphi(y) = y^{s/r}$ ile @thm:jensen teoremini kullanarak şu eşitsizliği ispatlayın:
$$ \big(\mathbb{E}[|X|^r]\big)^{1/r} \le \big(\mathbb{E}[|X|^s]\big)^{1/s} . $$
$\mathbb{P}(X = 0) > 0$ durumuna dikkat edin. @prop:exp-lower-moments ile karşılaştırın.
:::

::: exercise exr:exp-tail-moments {level=3}
1. $N$ değerlerini $\{0, 1, 2, \ldots\}$ kümesinden alsın. $\mathbb{E}[N^2] = \sum_{n \ge 1} (2n - 1) \, \mathbb{P}(N \ge n)$ olduğunu gösterin.
2. $X \ge 0$ parçalı sürekli bir yoğunluğa sahip olsun. $k \ge 1$ için $\mathbb{E}[X^k] = \int_0^\infty k x^{k-1} \, \mathbb{P}(X > x) \, dx$ olduğunu gösterin.
3. Tura gelme olasılığı $q$ olan bir madenî parada ilk turanın geldiği atış $N$'nin varyansını bulmak için madde 1'i kullanın.
:::

::: exercise exr:exp-st-petersburg {level=4 source=feller1945}
@sec:exp-tail kısmındaki St Petersburg oyununda bir oyunun ödemesi $Y = 2^N$'dir [@bernoulli1738]. $S_n$, $n$ bağımsız oyunun toplam ödemesi olsun. William Feller 1945'te $\frac{S_n}{n \log_2 n} \to 1$ olduğunu olasılıkta yakınsama anlamında gösterdi: her $\varepsilon > 0$ için $\mathbb{P}\big(\big|\frac{S_n}{n \log_2 n} - 1\big| > \varepsilon\big) \to 0$.

1. $b_n = n \log_2 n$ olsun ve her ödemeyi $b_n$ noktasında kesin: $Y \le b_n$ ise $Y' = Y$, değilse $Y' = 0$. $n$ ödemeden en az birinin $b_n$'yi aşma olasılığının 0'a yakınsadığını gösterin.
2. $\mathbb{E}[Y'] = \log_2 b_n + O(1)$ ve $\operatorname{Var}(Y') \le \mathbb{E}[Y'^2] \le 2 b_n$ olduğunu gösterin.
3. Kesilmiş ödemelerin toplamı $S_n'$ için Chebyshev eşitsizliğini ve bağımsız değişkenlerin varyanslarının toplandığı bilgisini (Bölüm 7) kullanarak ispatı bitirin.
4. Sonuç, $n$ oyun oynadığınızda oyun başına adil fiyat hakkında ne söylüyor?
:::

## Konuşalım

- Hiç 3.5 göstermeyen bir zar için 3.5 ortalamasının neden anlamlı olduğunu bir arkadaşınıza açıklayın. @fig:exp-balance içindeki denge resmini kullanın.
- Bir arkadaşınızla tartışın: St Petersburg oyununu bir kez oynamak için 20 avro öder miydiniz? Peki bir milyon oyun için oyun başına 20 avro? Cevaplarınızı @sec:exp-tail kısmındaki üç cevapla karşılaştırın.
- Olasılık bilmeyen birine “ortalama gelir” ile “tipik bir gelir” arasındaki farkı açıklayın. Bir kasabaya bir milyarder taşındığında bu ikisinden hangisi daha çok değişir?
- Haberlerde yalnızca ortalama olarak verilen bir nicelik bulun. Yayılımı hakkında neyi bilmeniz gerekirdi? Başka veri olmadan ortalamanın size ne söylediğini söylemek için Chebyshev eşitsizliğini kullanın.
- Küçük proje: 100 bekleme süresi toplayın (otobüs, asansör ya da bir web sayfası için). Birikimli ortalamayı ve standart sapmayı hesaplayın, birikimli ortalamayı $n$'ye karşı çizin ve bir değere oturup oturmadığını gösterin.
