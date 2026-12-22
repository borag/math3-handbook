---
title: Alıştırmalar
source: content/P1-probability/08-conditional-expectation/exercises.md
source_hash: "c0c7dd22"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ce-table {level=1}
$(X, Y)$ ikilisinin ortak olasılık kütle fonksiyonu aşağıdadır.

| | $y = 0$ | $y = 1$ | $y = 2$ |
| --- | --- | --- | --- |
| $x = 0$ | 0.1 | 0.2 | 0.1 |
| $x = 1$ | 0.2 | 0.1 | 0.3 |

1. $p_{Y \mid X}(\cdot \mid 0)$ ve $p_{Y \mid X}(\cdot \mid 1)$ fonksiyonlarını bulun.
2. $x = 0, 1$ için $\mathbb{E}[Y \mid X = x]$ değerini bulun, $\mathbb{E}[Y \mid X]$ değerini $X$'in bir fonksiyonu olarak yazın ve kule kuralını kontrol edin.
3. $p_{X \mid Y}(\cdot \mid 2)$ fonksiyonunu bulun.
4. $X$ ve $Y$ bağımsız mıdır?
:::

::: exercise exr:ce-density {level=1}
$(X, Y)$, $[0, 1]^2$ karesi üzerinde $x + y$ yoğunluğuna sahip olsun.

1. $f_X$ ve $f_{Y \mid X}(\cdot \mid x)$ fonksiyonlarını bulun.
2. $\mathbb{E}[Y \mid X = x]$ değerini bulun ve kule kuralını kontrol edin.
3. $\mathbb{P}(Y > \frac12 \mid X = 0)$ ve $\mathbb{P}(Y > \frac12 \mid X = 1)$ değerlerini bulun.
:::

::: exercise exr:ce-dice {level=1}
İki hilesiz zarı atın. Zarlar $X_1$ ve $X_2$ olsun ve $S = X_1 + X_2$ olsun.

1. $\mathbb{E}[S \mid X_1]$ ve $\operatorname{Var}(S \mid X_1)$ değerlerini bulun.
2. $S = 9$ verildiğinde $X_1$'in koşullu dağılımını bulun.
3. $\mathbb{E}[X_1 \mid S] = \mathbb{E}[X_2 \mid S]$ eşitliğinin neden doğru olduğunu açıklayın ve buradan $\mathbb{E}[X_1 \mid S] = \frac{S}{2}$ sonucunu çıkarın.
:::

::: exercise exr:ce-two-heads {level=2}
Arka arkaya iki tura gelene kadar hilesiz bir madenî parayı atın ve $T$ atış sayısı olsun.

1. İlk atışa göre, ilk atış turaysa ikinci atışa göre koşullandırarak $m = \mathbb{E}[T]$ değerinin $m = \frac12 (1 + m) + \frac14 \cdot 2 + \frac14 (2 + m)$ eşitliğini sağladığını gösterin. $m$ değerini bulun.
2. $\mathbb{P}(T > 2k) \le (\frac34)^k$ olduğunu gösterin ve böylece $m < \infty$ olduğunu sonuçlandırın.
3. Tura, yazı örüntüsü görünene kadar gereken ortalama atış sayısını bulun. Bu sayı neden daha küçüktür?
4. Tura olasılığı $p$ olan bir madenî para için $\mathbb{E}[T]$ değerini bulun.
:::

::: exercise exr:ce-normal-regression {level=2}
Babaların boyu $X$ ile yetişkin oğullarının boyu $Y$, ortalamaları 175 cm, standart sapmaları 7 cm ve korelasyonu $\rho = 0.5$ olan iki değişkenli normal dağılıma sahiptir.

1. Bir babanın boyu 189 cm'dir. Oğlunun ortalama boyunu ve koşullu standart sapmasını bulun.
2. $X = 189$ verildiğinde oğlun babasından uzun olma olasılığını bulun. $\Phi(1.15) \approx 0.875$ değerini kullanın.
3. Bir oğlun boyu 189 cm'dir. Babasının ortalama boyunu bulun.
4. Madde 1 ve 3'ün neden birbiriyle çelişmediğini açıklayın.
:::

::: exercise exr:ce-binning-sim {level=2 compute=true}
Bu alıştırma, @sec:ce-densities kısmındaki `examples/P1/condmean` paketini kullanır.

1. $Y \ge 0$ olan $(X, Y)$ noktasının, birim diskin üst yarısında $\frac2\pi$ yoğunluğu vardır. $-1 \le a < b \le 1$ için şunu gösterin:
$$ \mathbb{E}[Y \mid a \le X < b] = \frac{\int_a^b (1 - x^2) \, dx}{2 \int_a^b \sqrt{1 - x^2} \, dx} . $$
2. Kestirimi $10^3$ ve $10^5$ nokta ve 10 kutuyla çalıştırın. Kutular üzerindeki en büyük hata nasıl değişir ve neden?
3. $10^5$ nokta ile 50 kutu kullanın. Hangi kutular daha kötüdür ve neden?
4. Programı, $\mathbb{E}[\,|X| \mid Y = y]$ değerini $Y$'nin kutularıyla kestirecek biçimde değiştirin ve kesin fonksiyonu bulun.
:::

::: exercise exr:ce-lean-tower {level=2 lean=true}
Mathlib'de `Y`'nin bir σ-cebir `m`'ye göre koşullu beklenen değeri, `MeasureTheory.condExp` içinden `P[Y | m]` ile yazılır. Bu, @def:ce-general tanımında $\sigma(X)$ yerine `m` σ-cebirinin konmasıyla elde edilir. `hm : m ≤ m₀` koşulu, `m`'nin olaylar σ-cebirinin bir parçası olduğunu söyler. Kule kuralı `MeasureTheory.integral_condExp` teoremidir. İspatı tamamlayın.

```lean
open MeasureTheory

example {Ω : Type*} [m₀ : MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (m : MeasurableSpace Ω) (hm : m ≤ m₀) (Y : Ω → ℝ) :
    ∫ ω, (P[Y | m]) ω ∂P = ∫ ω, Y ω ∂P := by
  sorry
```
:::

::: lean exr:ce-lean-tower
:::

::: exercise exr:ce-prediction {level=2}
$\mathbb{E}[X^2]$ ve $\mathbb{E}[Y^2]$ sonlu olsun ve $\operatorname{Var}(X) > 0$ olsun.

1. $\mathbb{E}[(Y - a - bX)^2]$ değerinin $b = \operatorname{Cov}(X, Y)/\operatorname{Var}(X)$ ve $a = \mathbb{E}[Y] - b \, \mathbb{E}[X]$ için en küçük olduğunu ve en küçük değerin $\operatorname{Var}(Y)(1 - \rho^2)$ olduğunu gösterin. Burada $\rho$ korelasyondur.
2. Bazı $\alpha$ ve $\beta$ sayıları için $\mathbb{E}[Y \mid X] = \alpha + \beta X$ ise $\alpha = a$ ve $\beta = b$ olduğunu gösterin.
3. @sec:ce-discrete kısmındaki dört atış için $Y$'nin $X$'ten en iyi doğrusal kestiricisini bulun.
:::

::: exercise exr:ce-poisson-split {level=2}
Bir dükkânın bir günde $N$ müşterisi var ve $N$, ortalaması $\lambda$ olan bir Poisson dağılımına sahiptir (@def:poisson). Her müşteri, diğerlerinden ve $N$'den bağımsız olarak $p$ olasılıkla bir şey alır. $K$ alışveriş yapanların sayısı olsun, $L = N - K$ olsun ve $q = 1 - p$ olsun.

1. $\mathbb{P}(K = k, L = l) = e^{-p\lambda} \frac{(p\lambda)^k}{k!} \cdot e^{-q\lambda} \frac{(q\lambda)^l}{l!}$ olduğunu gösterin. Bu, $K$ ve $L$ hakkında ne söyler?
2. $\mathbb{E}[K \mid N]$ ve $\mathbb{E}[N \mid K]$ değerlerini bulun.
:::

::: exercise exr:ce-general-check {level=2}
$U$, $(0, 1)$ aralığında düzgün olsun ve @ex:ce-general-examples içindeki gibi $W = \max(U, \frac12)$ olsun.

1. Orada verilen, $\mathbb{E}[U \mid W]$ değerinin $g(W)$ versiyonu için @def:ce-general tanımının 2. özelliğini kontrol edin.
2. $\tilde g$, $0.7$ noktası dışında $g$'ye eşit olsun ve $\tilde g(0.7) = 5$ olsun. $\tilde g(W)$ de bir versiyon mudur?
3. $g$'yi $\frac12$ noktasında değiştirip yine de bir versiyon elde edebilir misiniz?
:::

::: exercise exr:ce-variance-zero {level=2}
$\mathbb{E}[Y^2] < \infty$ olsun ve $X$ kesikli olsun ya da $(X, Y)$ bir ortak yoğunluğa sahip olsun.

1. $\mathbb{E}[\operatorname{Var}(Y \mid X)] = \mathbb{E}[(Y - \mathbb{E}[Y \mid X])^2]$ olduğunu gösterin.
2. Buradan, $\operatorname{Var}(\mathbb{E}[Y \mid X]) = \operatorname{Var}(Y)$ eşitliğinin ancak ve ancak $Y = \mathbb{E}[Y \mid X]$ eşitliği 1 olasılıkla geçerliyken sağlandığını sonuçlandırın.
:::

::: exercise exr:ce-slice-limit {level=3}
$(X, Y)$ bir $f$ ortak yoğunluğuna sahip olsun, $y$ bir sayı olsun ve $x$, $f_X(x) > 0$ olan bir nokta olsun. $f_X$ ve $F(s) = \int_{-\infty}^{y} f(s, t) \, dt$ fonksiyonunun $x$ noktasında sürekli olduğunu varsayın. Şunu gösterin:
$$ \lim_{h \to 0^+} \mathbb{P}(Y \le y \mid x \le X \le x + h) = \int_{-\infty}^{y} f_{Y \mid X}(t \mid x) \, dt . $$
:::

::: exercise exr:ce-random-sum-variance {level=3}
1. $N$, ortalaması $\lambda$ olan bir Poisson rastgele değişkeni olsun ve $\mathbb{E}[X_1^2] < \infty$ koşuluyla aynı dağılıma sahip bağımsız $X_1, X_2, \dots$ terimlerinden bağımsız olsun. $S = X_1 + \cdots + X_N$ için $\operatorname{Var}(S) = \lambda \, \mathbb{E}[X_1^2]$ olduğunu gösterin.
2. Hilesiz bir madenî parayı atın, $X_i$ değişkeni $i$'inci atışta tura gelmesinin göstergesi olsun ve $N$ ilk turanın geldiği atış olsun. $N$'nin bir durma zamanı olduğunu ve $S = 1$ olduğunu gösterin. $\operatorname{Var}(S)$ değerini $\mathbb{E}[N] \sigma^2 + \mu^2 \operatorname{Var}(N)$ ile karşılaştırın.
3. @thm:wald-identity ispatının hangi adımının madde 2'de başarısız olduğunu açıklayın.
:::

::: exercise exr:ce-wald-proof {level=3}
$X_1, X_2, \dots$ aynı dağılıma sahip, ortalaması $\mu$ olan bağımsız değişkenler olsun ve $N$ bir durma zamanı olsun: her $n$ için $\{N = n\}$ olayı $X_1, \dots, X_n$ ile belirlenir.

1. $\{N \ge i\}$ olayının $X_i$'den bağımsız olduğunu gösterin.
2. Bir $m$ sayısı için $N \le m$ olsun. $S = \sum_{i=1}^{m} X_i \mathbf{1}_{\{N \ge i\}}$ eşitliğinden $\mathbb{E}[S] = \mathbb{E}[N] \mu$ olduğunu ispatlayın.
3. $X_i$ değişkenleri negatif olmasın ve $\mathbb{E}[N] < \infty$ olsun, $N$ için bir sınır olmasın. Madde 2'yi $\min(N, m)$ için uygulayın ve $m \to \infty$ yapın.
:::

::: exercise exr:ce-mean-independence {level=3}
$\mathbb{E}[Y \mid X] = \mathbb{E}[Y]$ olduğunda $Y$'ye $X$'ten ortalamada bağımsız deyin. $X$ kesikli olsun ve $X$ ile $Y$'nin ikinci momentleri sonlu olsun.

1. Bağımsızlığın ortalamada bağımsızlığı gerektirdiğini gösterin.
2. Ortalamada bağımsızlığın $\operatorname{Cov}(X, Y) = 0$ olmasını gerektirdiğini gösterin.
3. $X$, $\{-1, 0, 1\}$ üzerinde düzgün olsun ve $Y = X^2$ olsun. $\operatorname{Cov}(X, Y) = 0$ olduğunu ama $Y$'nin $X$'ten ortalamada bağımsız olmadığını gösterin. $X$, $Y$'den ortalamada bağımsız mıdır?
4. İlk gerektirmenin tersine çevrilemeyeceğini göstermek için @prop:independent-conditioning sonrasındaki örneği kullanın.
:::

::: exercise exr:ce-conditional-jensen {level=3}
$X$ kesikli olsun, $\varphi$ $\mathbb{R}$ üzerinde dışbükey olsun ve $Y$ ile $\varphi(Y)$ beklenen değerlere sahip olsun.

1. Koşullu Jensen eşitsizliğini ispatlayın: $\varphi(\mathbb{E}[Y \mid X]) \le \mathbb{E}[\varphi(Y) \mid X]$.
2. Buradan $\mathbb{E}\big[\mathbb{E}[Y \mid X]^2\big] \le \mathbb{E}[Y^2]$ ve $\mathbb{E}\big[|\mathbb{E}[Y \mid X]|\big] \le \mathbb{E}[|Y|]$ sonuçlarını çıkarın.
3. Madde 2'yi @fig:ce-projection içindeki resimle karşılaştırın.
:::

::: exercise exr:ce-borel-kolmogorov {level=4 source=kolmogorov1933}
Bu alıştırma, Kolmogorov'un 1933'te açıkladığı [@kolmogorov1933, Bölüm V] @rem:ce-borel-kolmogorov içindeki paradoksu işler. Bir nokta birim küre üzerinde düzgündür; boylamı $\Lambda \in [-\pi, \pi)$, enlemi $\Phi \in [-\frac\pi2, \frac\pi2]$ olsun.

1. Açılar $d\lambda$ ve $d\varphi$ kadar değiştiğinde $(\cos\varphi \cos\lambda, \cos\varphi \sin\lambda, \sin\varphi)$ noktası $\cos \varphi \, d\lambda$ ve $d\varphi$ kadar yer değiştirir. $(\Lambda, \Phi)$ ikilisinin neden $\frac{1}{4\pi} \cos \varphi$ yoğunluğuna sahip olduğunu açıklayın.
2. $|\Phi| < \varepsilon$ verildiğinde $\Lambda$'nın koşullu dağılımını ve $\varepsilon \to 0$ iken limitini bulun.
3. $|\Lambda| < \varepsilon$ verildiğinde $\Phi$'nin koşullu dağılımını ve limitini bulun.
4. Küreyi, madde 3'teki büyük çember ekvator olacak biçimde çevirin. Madde 2 ve 3'ün iki olay ailesini yeni resimde anlatın ve farklı cevapları açıklayın.
5. Bir aygıt noktanın enlemini küçük bir hatayla ölçüyor ve “ekvator üzerinde” diye bildiriyor. Hangi cevap geçerlidir? Boylamı ölçen bir aygıt meridyen hakkında ne bildirirdi?
:::

## Konuşalım

- Bir arkadaşınıza, zar ve madenî paralarla, grup ortalamalarının ortalamasının neden genel ortalama olduğunu açıklayın. Grup ortalamalarının düz ortalaması ne zaman yanlış cevap verir?
- Bir arkadaşınızla tartışın: bir okul, öğrencilerinin ikinci yıl birinci yıla göre daha az ilerlediğini bildiriyor ve bir haber öğretmenleri suçluyor. Ortalamaya dönüş bunu nasıl açıklayabilir? Hangi veriler soruyu çözerdi?
- Borel ve Kolmogorov paradoksunu bir grupta tartışın. “Bir büyük çember üzerinde düzgün bir nokta” iyi konmuş bir soru mudur? Her kişi bir cevabı savunsun.
