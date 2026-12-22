---
title: Alıştırmalar
source: content/P1-probability/11-central-limit-theorem/exercises.md
source_hash: "3bed82bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:clt-normal-binomial {level=1}
Hilesiz bir madenî parayı 100 kez atın ve $S$, tura sayısı olsun. $\mathbb{P}(S \ge 60)$ değerini normal dağılımla bir kez süreklilik düzeltmesi olmadan, bir kez de süreklilik düzeltmesiyle yaklaşık olarak hesaplayın. Kesin değer $0.02844$'tür. Hangi yaklaşım daha iyidir ve ne kadar?
:::

::: exercise exr:clt-normal-poisson {level=1}
Bir yardım hattına bir günde gelen çağrı sayısı, ortalaması 100 olan bir Poisson dağılımına sahiptir. En çok 90 çağrı gelme olasılığını süreklilik düzeltmesiyle ve düzeltmesiz yaklaşık olarak hesaplayın. Normal yaklaşımın neden kullanılabildiğini @ex:clt-poisson-normal ile ya da @thm:clt ile açıklayın.
:::

::: exercise exr:clt-standardize {level=1}
$U_1, \ldots, U_{50}$, $[0, 1]$ üzerinde bağımsız ve düzgün olsun ve $\overline{U}$ bunların ortalaması olsun.

1. $\overline{U}$'nun ortalamasını ve standart sapmasını verin.
2. $Z_{50}$ standartlaştırılmış toplamını $\overline{U}$ cinsinden yazın.
3. $\mathbb{P}(\overline{U} > 0.55)$ değerini yaklaşık olarak hesaplayın.
:::

::: exercise exr:clt-dice-sum {level=2}
100 hilesiz zar atın. Toplamın en çok 330 olma olasılığını süreklilik düzeltmesiyle yaklaşık olarak hesaplayın. Kesin değer $0.12695$'tir. Sonra toplamın yaklaşık $\%1$ olasılıkla aştığı $c$ sayısını bulun.
:::

::: exercise exr:clt-uniform-twelve {level=2}
$U_1, \ldots, U_{12}$, $[0, 1]$ üzerinde bağımsız ve düzgün olsun ve $W = U_1 + \cdots + U_{12} - 6$ olsun.

1. $\mathbb{E}[W] = 0$ ve $\operatorname{Var}(W) = 1$ olduğunu gösterin.
2. $\mathbb{E}[W^4]$ değerini hesaplayın ve standart normal dağılım için 3 olan değerle karşılaştırın. $Y = \sqrt{12}(U_1 - \frac12)$ için $\mathbb{E}[Y^4] = \frac95$ eşitliğini kullanın.
3. $\mathbb{P}(|W| > 6)$ nedir? Bunu $2 \cdot 10^{-9}$ olan normal değerle karşılaştırın. $W$, kuyruklar için iyi bir normal değişken kaynağı mıdır?
:::

::: exercise exr:clt-monte-carlo-samples {level=2}
$\int_0^1 e^x \, dx = e - 1$ değerini $n$ düzgün nokta ile Monte Carlo yöntemiyle kestirin.

1. $U$, $[0, 1]$ üzerinde düzgün olsun. $e^U$'nun varyansını hesaplayın.
2. Merkezî limit teoremine göre, hatanın yaklaşık $\%95$ olasılıkla en çok $0.001$ olması için kaç nokta gerekir?
3. $1 \le e^U \le e$ için Hoeffding eşitsizliği (@thm:hoeffding) kaç nokta ister?
:::

::: exercise exr:clt-poll-small-p {level=2}
Bir anket, solak insanların oranı $p$'yi kestiriyor. Oranın en çok $0.1$ olduğu biliniyor. Hatanın yaklaşık $\%95$ olasılıkla en çok 3 yüzde puan olması için anketin kaç kişiye sorulması gerekir? $p$ hakkında hiçbir şey varsaymayan @ex:clt-poll ile karşılaştırın.
:::

::: exercise exr:clt-sample-sd {level=2}
$X_1, X_2, \ldots$, ortalaması $\mu$ ve varyansı $\sigma^2 < \infty$ olan bağımsız ve aynı dağılımlı değişkenler olsun ve $s_n$, @sec:clt-uses kısmındaki örneklem standart sapması olsun. Şu eşitliği gösterin:
$$ s_n^2 = \frac{n}{n - 1}\Big(\frac1n \sum_{i=1}^n X_i^2 - \overline{X}_n^2\Big) , $$
ve güçlü yasayı (@thm:strong-law) iki kez kullanarak $s_n$'nin hemen hemen kesin olarak $\sigma$'ya yakınsadığını ispatlayın.
:::

::: exercise exr:clt-maximum-uniform {level=2}
$U_1, U_2, \ldots$, $[0, 1]$ üzerinde bağımsız ve düzgün olsun ve $M_n = \max(U_1, \ldots, U_n)$ olsun. $n(1 - M_n)$'nin, ortalaması 1 olan bir üstel değişkene dağılımda yakınsadığını gösterin. 1000 rastgele sayının en büyüğünün $0.999$'un altında olma olasılığı yaklaşık kaçtır?
:::

::: exercise exr:clt-galton {level=2 compute=true}
`examples/P1/galton` içindeki `Board` fonksiyonunu kullanarak 100 sıradan 100 000 top düşürün.

1. 50 numaralı gözdeki top sayısını, onun ortalaması olan $100000\binom{100}{50}2^{-100}$ ile ve @thm:de-moivre-laplace teoreminin yerel biçimiyle karşılaştırın.
2. Beklenen sayımı en az 5 olan gözler üzerinden ki-kare istatistiğini hesaplayın. Bu gözler kaç tanedir?
3. Hangi gözlerin beklenen sayımı 1'in altındadır? Bir topun 0 numaralı göze düşmesi için ortalama kaç top düşürmek gerekir?
:::

::: exercise exr:clt-sup-distance {level=2 compute=true}
$X_i$, $p = 0.1$ ile Bernoulli olsun. `examples/P1/galton` içindeki `StandardizedSums` ve `SupDistance` fonksiyonlarını 100 000 kopyayla kullanarak $n = 10, 100, 1000$ için $D_n$ değerini kestirin. $\sqrt n \, D_n$ değerini, Berry-Esseen sabiti $0.4748 \cdot 2.733 = 1.298$ ile ve @fig:clt-berry-esseen içindeki resimde $n = 1000$ için verilen $0.841$ kesin değeriyle karşılaştırın. Simülasyon uzaklığı neden biraz fazla kestirir?
:::

::: exercise exr:clt-lean {level=2 lean=true}
Mathlib'de `ProbabilityTheory.tendstoInDistribution_inv_sqrt_mul_sum_sub`, sonlu ikinci momenti olan gerçek değerli bağımsız ve aynı dağılımlı değişkenler için merkezî limit teoremidir. Limiti, ikinci bir olasılık uzayında, ortalaması 0 ve varyansı $\sigma^2$ olan normal dağılıma sahip bir `Y` değişkenidir. İspatı tamamlayın.

```lean
open MeasureTheory ProbabilityTheory Filter Topology

example {Ω Ω' : Type*} [MeasurableSpace Ω] [MeasurableSpace Ω']
    {P : Measure Ω} [IsProbabilityMeasure P] {P' : Measure Ω'} [IsProbabilityMeasure P']
    (X : ℕ → Ω → ℝ) (Y : Ω' → ℝ)
    (hY : HasLaw Y (gaussianReal 0 Var[X 0; P].toNNReal) P')
    (hX : MemLp (X 0) 2 P) (hindep : iIndepFun X P)
    (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    TendstoInDistribution (fun n ω ↦ (√n)⁻¹ * (∑ k ∈ Finset.range n, X k ω - n * P[X 0]))
      atTop Y (fun _ ↦ P) P' := by
  sorry
```

Sonra ifadenin neden $\sigma\sqrt n$'ye değil $\sqrt n$'ye böldüğünü ve @prop:clt-affine önermesinin bunu @thm:clt teoremiyle nasıl bağladığını açıklayın.
:::

::: lean exr:clt-lean
:::

::: exercise exr:clt-berry-esseen-n {level=2}
Hilesiz bir zar için ve $p = 0.1$ olan bir Bernoulli dağılımı için Berry-Esseen sınırının (@eq:clt-berry-esseen) $0.01$'in altına inmesi için $n$ ne kadar büyük olmalıdır? Hilesiz madenî para için gerçek uzaklık yaklaşık $\frac{0.399}{\sqrt n}$'dir. Bunun $0.01$'in altına inmesi için $n$ ne kadar büyük olmalıdır?
:::

::: exercise exr:clt-fixed-point {level=3}
$W$'nin ortalaması 0, varyansı 1 olsun ve 0 civarında sonlu bir moment üreten fonksiyonu $M$ olsun. $W'$, $W$'nin bağımsız bir kopyası olsun ve $\frac{W + W'}{\sqrt 2}$ değişkeninin $W$ ile aynı dağılıma sahip olduğunu varsayın.

1. $M(t) = M(\frac{t}{\sqrt 2})^2$ olduğunu ve sonra her $k \ge 1$ için $M(t) = M(2^{-k/2} t)^{2^k}$ olduğunu gösterin.
2. @thm:clt-mgf teoreminin yöntemini $n = 2^k$ ile kullanarak $M(t) = e^{t^2/2}$ olduğunu ispatlayın. $W$'nin standart normal olduğu sonucunu çıkarın.
:::

::: exercise exr:clt-de-moivre-full {level=3 source=demoivre1738}
De Moivre, $p = \frac12$ ve çift bir $n = 2m$ ile çalıştı ve her olasılığı ortadakiyle karşılaştırdı.

1. $\frac{\mathbb{P}(S_n = m + d)}{\mathbb{P}(S_n = m)} = \prod_{j=1}^{d} \frac{m - j + 1}{m + j}$ olduğunu gösterin.
2. Logaritma alın ve $n \to \infty$ iken ve $\frac{d}{\sqrt n}$ sınırlı kalırken oranın $e^{-2d^2/n}$ değerine yakınsadığını ispatlayın.
3. Stirling formülüyle $\mathbb{P}(S_n = m) \sim \sqrt{\frac{2}{\pi n}}$ olduğunu gösterin. İspattaki $g$ fonksiyonunu kullanmadan, @thm:de-moivre-laplace teoreminin $p = \frac12$ için yerel biçimini sonuç olarak çıkarın.
:::

::: exercise exr:clt-gamma {level=3}
$S_n$, ortalaması 1 olan $n$ bağımsız üstel değişkenin toplamı olsun; gama yoğunluğu $g_n(x) = \frac{x^{n-1}e^{-x}}{(n-1)!}$ olsun ve $f_n(z) = \sqrt n \, g_n(n + \sqrt n z)$, $Z_n = \frac{S_n - n}{\sqrt n}$ değişkeninin yoğunluğu olsun. Stirling formülünü ve $\ln(1 + u)$ açılımını kullanarak her gerçek $z$ için $f_n(z) \to \varphi(z)$ olduğunu ispatlayın. Bu, yoğunluklar için bir yerel limit teoremidir. Sonra $f_n$'nin tepe noktasının $z = -\frac{1}{\sqrt n}$ olduğunu ispatlayın.
:::

::: exercise exr:clt-cauchy {level=3}
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı standart Cauchy değişkenleri olsun. @pit:clt-infinite-variance uyarısındaki, her $n$ için $\overline{X}_n$'nin standart Cauchy olduğu olgusunu kabul edin.

1. Her $n$ için $\mathbb{P}(|\overline{X}_n| > 1) = \frac12$ olduğunu gösterin; yani zayıf yasa geçersizdir.
2. $\frac{S_n}{\sqrt n} = \sqrt n \, \overline{X}_n$ değişkeninin hiçbir rastgele değişkene dağılımda yakınsamadığını gösterin. Her $a$ için $\mathbb{P}(|\sqrt n \, \overline{X}_n| \le a) \to 0$ olduğunu kullanın.
3. Hangi $a_n$ ölçeklemesi $\frac{S_n}{a_n}$'nin dağılımda yakınsamasını sağlar ve hangi dağılıma yakınsar?
:::

::: exercise exr:clt-lindeberg {level=4 source=lindeberg1922}
$X_1, X_2, \ldots$ bağımsız olsun; ortalamaları $\mu_k$, varyansları $\sigma_k^2$ olsun ve $s_n^2 = \sigma_1^2 + \cdots + \sigma_n^2$ olsun.

1. Lyapunov koşulunun Lindeberg koşulunu (@eq:clt-lindeberg) gerektirdiğini ispatlayın. $|X_k - \mu_k| > \varepsilon s_n$ olayında $(X_k - \mu_k)^2$ ile $\frac{|X_k - \mu_k|^{2+\delta}}{(\varepsilon s_n)^\delta}$ değerini karşılaştırın.
2. Lindeberg koşulunun $\max_{k \le n} \frac{\sigma_k^2}{s_n^2} \to 0$ sonucunu verdiğini ispatlayın: tek başına hiçbir terim varyansın sabit bir kısmını taşımaz.
3. $X_k$, $a \ge 0$ için $[-k^a, k^a]$ üzerinde düzgün olsun. Lindeberg koşulunu kontrol edin ve sonucu yazın.
4. $X_k = \pm 2^k$ olsun ve olasılıkları $\frac12$ olsun. 2. maddedeki koşulun sağlanmadığını gösterin. $\frac{S_n}{s_n}$ yaklaşık olarak normal midir?
:::

## Konuşalım

- Yetişkinlerin boylarının neden normal dağılıma yakın olduğunu ama gelirlerinin neden yakın olmadığını bir arkadaşınıza açıklayın. Teoremin hangi koşulları biri için sağlanır, öbürü için sağlanmaz?
- Bir arkadaşınızla tartışın: bir haberde, 1000 kişilik bir anketin “3 puanlık bir hata payı” olduğu söyleniyor. Bu ne anlama gelir, ne anlama gelmez? $\%95$ olasılığını kim seçti?
- Bir tahta, çivi ve küçük bilyelerle bir Galton tahtası yapın ya da bir tanesini simüle edin. Olasılık bilmeyen birine, formül kullanmadan, yığının neden çan biçiminde olduğunu açıklayın.
- “Normal dağılım için 30 gözlem yeter” kuralı birçok derste geçer. Bu kuralın kötü biçimde bozulduğu bir dağılım bulun ve bozulmayı çarpıklıkla açıklayın.
- Bir Monte Carlo kestiriminin üç hata çubuğunu karşılaştırın: Chebyshev, Hoeffding ve merkezî limit teoremi. Hangisini bildirirdiniz ve neden?
