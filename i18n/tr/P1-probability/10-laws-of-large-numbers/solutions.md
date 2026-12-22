---
title: Çözümler
source: content/P1-probability/10-laws-of-large-numbers/solutions.md
source_hash: "9a20770f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lln-modes
1. Evet, 0'a. Her $\varepsilon > 0$ için, $n > \frac1\varepsilon$ olan bütün $n$ değerlerinde $|X_n| \le \frac1n < \varepsilon$ olur, bu yüzden bu $n$ değerleri için $\mathbb{P}(|X_n| > \varepsilon) = 0$ olur.
2. Her $\omega$ sonucunda $|X_n(\omega) - X(\omega)| = \frac1n \to 0$ olur, bu yüzden yakınsama kesin olarak, dolayısıyla hemen hemen kesin olarak da sağlanır.
3. $0.6$'yı içeren parçalar $[\frac12, 1]$ (numara 2), $[\frac12, \frac34]$ (numara 5) ve $[\frac12, \frac58]$ (numara 11) parçalarıdır. Yani $n = 2, 5, 11$ için $X_n(0.6) = 1$ olur.
:::

::: answer chk:lln-weak-law
1. Sınır $\frac{16}{n \cdot 1^2} \le 0.01$ olmalıdır, bu yüzden $n \ge 1600$.
2. Poisson: evet, çünkü varyans sonludur. Cauchy: hayır, çünkü beklenen değer yoktur. $n$ tane Cauchy değişkeninin ortalaması yine Cauchy dağılımına sahiptir, bu yüzden bir değere yerleşmez.
3. Dönüşler bağımsızdır, bu yüzden 8 kırmızıdan sonra da siyah gelme olasılığı aynıdır. Büyük sayılar yasası bir seriyi telafi etmez: onu sonraki çok sayıda dönüş arasında seyreltir (@pit:lln-no-compensation).
:::

::: answer chk:lln-exponential-bounds
1. En çok 450 tura gelmesi $\overline{X}_n - \frac12 \le -0.05$ demektir. @thm:hoeffding teoreminin alt kuyruğu $e^{-2 \cdot 1000 \cdot 0.05^2} = e^{-5} \approx 0.0067$ verir.
2. $\mathbb{P}(X \ge a) = \mathbb{P}(e^{tX} \ge e^{ta})$ adımı $x \mapsto e^{tx}$ fonksiyonunun artan olmasını ister, bu yüzden $t \ge 0$ olmalıdır. $t < 0$ için fonksiyon azalandır ve aynı akıl yürütme $\mathbb{P}(X \le a) \le e^{-ta} \, \mathbb{E}[e^{tX}]$ verir; bu, alt kuyruk için bir sınırdır.
3. $2e^{-2n \cdot 10^{-6}} \le 10^{-6}$ olmalıdır, bu yüzden $n \ge \frac{\ln(2 \cdot 10^6)}{2 \cdot 10^{-6}} \approx 7.25 \cdot 10^6$.
:::

::: answer chk:lln-strong-law
1. $K = \mathbb{E}[(U - \frac12)^4] = \int_{-1/2}^{1/2} y^4 \, dy = \frac{1}{80}$.
2. Bunların her birinde $Y_2$ (ya da $Y_3$) çarpanının indisi başka hiçbir çarpanda yoktur. Bağımsızlık gereğince beklenen değer $\mathbb{E}[Y_1^3] \, \mathbb{E}[Y_2] = 0$ ve $\mathbb{E}[Y_1^2] \, \mathbb{E}[Y_2] \, \mathbb{E}[Y_3] = 0$ olur.
3. $X_i^2$ değişkenleri bağımsız ve aynı dağılımlıdır, beklenen değerleri $\mathbb{E}[X_1^2] = 2$'dir ve $\mathbb{E}[X_1^8] = 8!$ sonludur, bu yüzden @thm:strong-law-fourth-moment uygulanır. Limit 2'dir.
:::

::: answer chk:lln-monte-carlo
1. İntegral, $[0, 1]$ üzerinde düzgün olan $U$ için $\mathbb{E}[\sqrt{1 - U^2}]$'dir ve $\frac\pi4$'e eşittir. Değerler $[0, 1]$ içinde kalır, bu yüzden hata çubuğu $\sqrt{\ln 40 / (2 \cdot 10^4)} \approx 0.0136$ olur.
2. $4 \cdot \mathbf{1}$ değerleri $[0, 4]$ içinde kalır, bu yüzden $4\sqrt{\ln 40 / (2n)} \le 0.001$ olmalıdır, yani $n \ge \frac{16 \ln 40}{2 \cdot 10^{-6}} \approx 2.95 \cdot 10^7$.
3. Hoeffding sınırı yalnızca $n$'ye, değerlerin aralığına ve riske bağlıdır. Noktaların uzayı doldurması gerekmez. Izgara kuralı uzayı dolduran bir ızgara ister ve $d$ boyutunda $n$ noktayla aralık yalnızca $n^{-1/d}$ olur.
:::

::: answer chk:lln-bernstein
1. $B_n f(x) = \mathbb{E}[(\frac{S_n}{n})^2] = \operatorname{Var}(\frac{S_n}{n}) + x^2 = x^2 + \frac{x(1 - x)}{n}$.
2. $B_n f(x)$, $f(\frac{S_n}{n}) \ge 0$ değişkeninin beklenen değeridir ve en az 0 olan bir değişkenin beklenen değeri en az 0'dır.
3. $B_n f(\frac12) - f(\frac12) = \mathbb{E}[|\frac{S_n}{n} - \frac12|]$ olur; burada $S_n$ parametreleri $n$ ve $\frac12$ olan binom dağılımlıdır. $\varphi(y) = y^2$ ile Jensen eşitsizliği $\mathbb{E}[|Y|]^2 \le \mathbb{E}[Y^2] = \frac{1}{4n}$ verir.
:::

## Alıştırmalar

::: solution exr:lln-sample-size
1. Bir zarın varyansı $\frac{35}{12}$'dir. $\frac{35/12}{n \cdot 0.01} \le 0.05$ olmalıdır, bu yüzden $n \ge 5833.3$ olur ve $n = 5834$ atış yeter.
2. Varyans $p(1 - p) \le \frac14$'tür. $\frac{1/4}{n \cdot 10^{-4}} \le 0.1$ olmalıdır, bu yüzden $n \ge 25000$.
3. $\frac{4}{n \cdot 0.25} \le 0.01$ olmalıdır, bu yüzden $n \ge 1600$.
:::

::: solution exr:lln-weak-law-examples
1. Evet: varyans 3'tür ve $\overline{X}_n \to 3$.
2. Evet: varyans $\frac14$'tür ve $\overline{X}_n \to \frac12$.
3. Evet: varyans $\frac23$'tür ve $\overline{X}_n \to 0$.
4. Hayır. Cauchy dağılımının beklenen değeri yoktur ve $\overline{X}_n$ yakınsamaz.
5. Beklenen değer $\int_1^\infty \frac32 x^{-3/2} \, dx = 3$'tür ve $\int_1^\infty \frac32 x^{-1/2} \, dx = \infty$'dur. @thm:weak-law uygulanmaz, ama @exr:lln-truncation alıştırmasındaki Khinchin zayıf yasası uygulanır ve $\overline{X}_n$ olasılıkta 3'e yakınsar. Güçlü yasa (@thm:strong-law) hemen hemen kesin yakınsama verir.
:::

::: solution exr:lln-modes-examples
1. $|X_n| \le \frac1n$ olduğundan $X_n$ kesin olarak, dolayısıyla üç türün hepsinde 0'a yakınsar.
2. $U < 1$ için $U^n \to 0$ olur ve $\mathbb{P}(U < 1) = 1$'dir. Yani $X_n$ hemen hemen kesin olarak, dolayısıyla olasılıkta ve dağılımda da 0'a yakınsar.
3. $U > 0$ için $\frac1n < U$ olur olmaz $X_n = 0$ olur. Yani $X_n$ hemen hemen kesin olarak ve diğer iki türde de 0'a yakınsar. Ama her $n$ için $\mathbb{E}[X_n] = n \cdot \frac1n = 1$'dir ve limitin beklenen değeri 0'dır. Olasılıkta yakınsama ortalamaları korumaz.
4. $X_n$, çift $n$ için $U$, tek $n$ için $-U$'dur. Bunların dağılımları farklıdır, $[0, 1]$ ve $[-1, 0]$ üzerinde düzgündür, bu yüzden dağılım fonksiyonları yakınsamaz ve $X_n$ üç türün hiçbirinde yakınsamaz.
:::

::: solution exr:lln-chernoff-binomial
1. $t \ge 0$ için @thm:chernoff-bound, $g(t) = ta - \ln(1 - p + pe^t)$ olmak üzere $\mathbb{P}(S_n \ge an) \le e^{-tan} (1 - p + pe^t)^n = e^{-n g(t)}$ verir. O zaman $g'(t) = 0$ olması için $\frac{pe^t}{1 - p + pe^t} = a$ olmalıdır, yani $e^t = \frac{a(1 - p)}{p(1 - a)}$; $a > p$ olduğundan bu değer 1'den büyüktür. Bu değeri $g$'de yerine koyun: $1 - p + pe^t = \frac{1 - p}{1 - a}$ ve $g(t) = a \ln \frac{a(1 - p)}{p(1 - a)} - \ln\frac{1 - p}{1 - a} = D(a \| p)$.
2. $D(p \| p) = 0$. $a$'nın fonksiyonu olarak $\frac{\partial D}{\partial a} = \ln\frac ap - \ln\frac{1 - a}{1 - p}$ değeri $a = p$'de 0'dır ve $\frac{\partial^2 D}{\partial a^2} = \frac{1}{a(1 - a)} \ge 4$. $a$ için $p$ çevresinde Taylor teoremiyle $D(a \| p) \ge \frac12 \cdot 4 (a - p)^2 = 2(a - p)^2 > 0$ bulunur. Yani Chernoff sınırı en az Hoeffding sınırı $e^{-2n(a - p)^2}$ kadar iyidir.
3. $D(0.2 \| 0.1) = 0.2 \ln 2 + 0.8 \ln\frac89 \approx 0.0444$ ve sınır $e^{-4.44} \approx 0.012$'dir. Chebyshev $\frac{100 \cdot 0.09}{10^2} = 0.09$ verir. Kesin değer $0.0020$'dir. Chernoff sınırı kesin değerin 6 katı, Chebyshev sınırı 45 katıdır.
:::

::: solution exr:lln-chernoff-poisson
1. $t \ge 0$ için $\mathbb{P}(X \ge a) \le e^{-ta + \lambda(e^t - 1)}$. Üs, $e^t = \frac a\lambda > 1$ noktasında en küçüktür ve orada $-a \ln\frac a\lambda + a - \lambda$ olur. Yani $\mathbb{P}(X \ge a) \le e^{-\lambda} e^a \left(\frac\lambda a\right)^a = e^{-\lambda} \left(\frac{e\lambda}{a}\right)^a$.
2. $e^{-2} (e/3)^6 \approx 0.075$. Kesin değer $0.0166$'dır ve Markov eşitsizliği $\frac26 \approx 0.33$ verir.
:::

::: solution exr:lln-chernoff-normal
1. $t \ge 0$ için $\mathbb{P}(Z \ge a) \le e^{-ta + t^2/2}$ ve $t = a$ alınırsa $e^{-a^2/2}$ bulunur.
2. $e^{-4.5} \approx 0.0111$, gerçek değer $0.00135$'in yaklaşık 8 katıdır. Chebyshev, gerçek değer $0.0027$ iken $\mathbb{P}(|Z| \ge 3) \le \frac19 \approx 0.111$ verir.
3. @thm:mgf-sum-independent gereğince $\overline{Z}_n$'in moment üreten fonksiyonu $e^{t^2/(2n)}$'dir, bu yüzden $\mathbb{P}(\overline{Z}_n \ge \varepsilon) \le e^{-t\varepsilon + t^2/(2n)}$ olur ve $t = n\varepsilon$ alınırsa $e^{-n\varepsilon^2/2}$ bulunur.
:::

::: solution exr:lln-typewriter
1. $k$ numaralı kuşakta uzunluğu $2^{-k}$ olan $2^k$ parça vardır ve bunların numaraları $n = 2^k - 1, \ldots, 2^{k+1} - 2$'dir, yani $0 \le j < 2^k$ için $n + 1 = 2^k + j$. Kuşağın $j$ numaralı parçası $[\frac{j}{2^k}, \frac{j+1}{2^k}]$'dır. Yani $\mathbb{P}(X_n \ne 0) = 2^{-k}$ olur ve $n \to \infty$ iken $k \to \infty$. Her $\varepsilon > 0$ için $\mathbb{P}(|X_n| > \varepsilon) \le 2^{-k} \to 0$.
2. $k$ numaralı kuşağın parçaları $[0, 1]$'i örter, bu yüzden $\omega$ bunlardan birinde yer alır ve o parçanın numarası $n$ için $X_n(\omega) = 1$ olur. $k \ge 2$ için bu kuşağın bir parçası $\omega$'yı içermez, bu yüzden kuşağın bir $n$ değerinde $X_n(\omega) = 0$ olur. Yani dizi hem 0 hem 1 değerini sonsuz kez alır ve yakınsamaz.
3. $n_k = 2^k - 1$ alın; bu, her kuşağın ilk parçası $[0, 2^{-k}]$'dır. $\omega > 0$ için $2^{-k} < \omega$ olur olmaz $X_{n_k}(\omega) = 0$ olur. Yani $\{0\}$ dışında $X_{n_k} \to 0$ olur ve $\{0\}$, olasılığı 0 olan bir olaydır.
:::

::: solution exr:lln-subsequence
Her $k$ için $n \to \infty$ iken $\mathbb{P}(|X_n - X| > 2^{-k}) \to 0$ olur, bu yüzden $\mathbb{P}(|X_{n_k} - X| > 2^{-k}) \le 2^{-k}$ olacak biçimde $n_k > n_{k-1}$ seçebiliriz. Bu olay $A_k$ olsun. O zaman $\sum_k \mathbb{P}(A_k) \le 1 < \infty$ olur ve @thm:borel-cantelli-first gereğince hemen hemen kesin olarak yalnızca sonlu sayıda $A_k$ gerçekleşir. “Sonsuz sayıda $A_k$ gerçekleşir” olayının dışında, bütün büyük $k$ için $|X_{n_k} - X| \le 2^{-k}$ olur, bu yüzden $X_{n_k} \to X$.
:::

::: solution exr:lln-constant-limit
$c$ sabitinin dağılım fonksiyonu $x < c$ için $F(x) = 0$, $x \ge c$ için $F(x) = 1$'dir ve $c$'den farklı her $x$ bir süreklilik noktasıdır. $\varepsilon > 0$ olsun. O zaman şu eşitsizlik vardır:
$$ \mathbb{P}(|X_n - c| > \varepsilon) \le F_n(c - \varepsilon) + 1 - F_n(c + \varepsilon) . $$
$n \to \infty$ iken $F_n(c - \varepsilon) \to 0$ ve $F_n(c + \varepsilon) \to 1$ olur. Yani sağ taraf 0'a gider.
:::

::: solution exr:lln-uncorrelated
1. $\operatorname{Var}(S_n) = \sum_i \operatorname{Var}(X_i) + \sum_{i \ne j} \operatorname{Cov}(X_i, X_j) \le n\sigma^2$. Sonra Chebyshev eşitsizliği, @thm:weak-law ispatındaki gibi, $\mathbb{P}(|\overline{X}_n - \mu| \ge \varepsilon) \le \frac{\sigma^2}{n\varepsilon^2} \to 0$ verir.
2. Her $X_n$, $\frac12$'şer olasılıkla $\pm 1$ değerini alır, bu yüzden $\mathbb{E}[X_n] = 0$ ve $\operatorname{Var}(X_n) = 1$'dir. İki farklı terimin çarpımı, bir $Y_i$'nin tam bir kez göründüğü $Y$ çarpımlarıdır: örneğin $Y_1 \cdot Y_1 Y_2 = Y_2$. Beklenen değeri 0'dır, bu yüzden terimler ikişerli korelasyonsuzdur. Bağımsız değildirler: her sonuçta $X_1 X_2 X_3 = Y_1^2 Y_2^2 = 1$ olur, oysa bağımsız terimlerde $\mathbb{E}[X_1 X_2 X_3] = \mathbb{E}[X_1] \, \mathbb{E}[X_2] \, \mathbb{E}[X_3] = 0$ olurdu. 1. madde gereğince $\overline{X}_n$ olasılıkta 0'a yakınsar.
3. $\operatorname{Var}(S_n) \le n\sigma^2 + 2n \sum_{k \ge 1} c^k = n\left(\sigma^2 + \frac{2c}{1 - c}\right)$, bu yüzden 1. maddedeki sınır daha büyük bir sabitle geçerli kalır.
:::

::: solution exr:lln-hoeffding-poll
1. Chebyshev: $\frac{1/4}{n \cdot 0.0004} \le 0.01$ bize $n \ge 62500$ verir. Hoeffding: $2e^{-2n \cdot 0.0004} \le 0.01$ bize $n \ge \frac{\ln 200}{0.0008} \approx 6623$ verir.
2. Yarı genişlik $\sqrt{\ln 40 / 5000} \approx 0.027$'dir, bu yüzden aralık $[0.493, 0.547]$ olur. Aralık $\frac12$'den küçük değerler içerir, bu yüzden anket bu riskle halkın çoğunun planı desteklediğini söyleyemez.
3. Birleşim sınırı $20 \cdot 0.05 = 1$ verir ve bu hiçbir şey söylemez. Anketler bağımsızsa 20 aralığın hepsinin kendi $p$'sini içerme olasılığı en az $0.95^{20} \approx 0.36$'dır, bu yüzden en az bir aralığın kendi $p$'sini kaçırma olasılığı $0.64$'e kadar çıkabilir. Yılı $0.05$ riskiyle güvenli kılmak için her anketin riski $0.0025$ olmalıdır.
:::

::: solution exr:lln-hoeffding-sum
1. Burada $\sum (b_i - a_i)^2 = 100$'dür ve iki kuyruk birlikte $\mathbb{P}(|S| \ge s) \le 2e^{-2s^2/100}$ verir. $s = 10$ için bu $2e^{-2} \approx 0.27$, $s = 20$ için $2e^{-8} \approx 0.00067$ olur.
2. $\operatorname{Var}(S) = \frac{100}{12} \approx 8.33$. Chebyshev, $s = 10$ için $\frac{8.33}{100} \approx 0.083$, $s = 20$ için $\frac{8.33}{400} \approx 0.021$ verir.
3. 10 avro için Chebyshev, 20 avro için Hoeffding daha iyidir. Hoeffding eşitsizliği yalnızca her hatanın aralığını kullanır ve uzunluğu 1 olan bir aralık $\frac14$'e kadar bir varyansa izin verir; bu, gerçek varyansın üç katıdır. Chebyshev eşitsizliği gerçek varyansı kullanır ama sınırı yalnızca $\frac{1}{s^2}$ gibi azalır. Kuyruğun uç kesiminde üstel azalma kazanır.
:::

::: solution exr:lln-monte-carlo-ball
1. Paketin `BallVolume` fonksiyonu bunu yapar ve `TestBallVolume` testi onu $(2026, 10)$ tohumuyla çalıştırır. $n = 10^4$ için $3.174 \pm 13.9$, $n = 10^5$ için $2.734 \pm 4.40$ ve $n = 10^6$ için $2.557 \pm 1.39$ verir. Gerçek hacim $2.550$'dir.
2. Hoeffding sınırı yalnızca değerlerin $[0, 1024]$ aralığını kullanır. Değerlerin çoğu 0'dır ve $1024^2 \hat p(1 - \hat p)$ varyansı, aralığın karesinin yaklaşık 400'de biridir. Bölüm 11'deki hata çubuğu varyansı kullanır ve test $1.12$, $0.33$ ve $0.10$ yazdırır. Hoeffding eşitsizliğinin hata çubuğu her $n$ için geçerlidir, Bölüm 11'inki ise yalnızca limitte geçerlidir.
3. `TestPiCoverageSmall` testi bunu $(2026, 11)$ tohumuyla yapar: 1000 aralığın 998'i $\pi$'yi içerir. Garanti ortalama 900'dür ve sınır sıkı değildir.
:::

::: solution exr:lln-lean-strong-law
Mathlib teoremi aynı koşullara sahiptir; yalnızca `IndepFun (X i) (X j) μ` yerine `X i ⟂ᵢ[μ] X j` gösterimi kullanılır. Bu yüzden ispat tek satırdır:

```lean
open MeasureTheory ProbabilityTheory Filter Topology Finset

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (X : ℕ → Ω → ℝ) (hint : Integrable (X 0) P)
    (hindep : Pairwise fun i j => IndepFun (X i) (X j) P)
    (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    ∀ᵐ ω ∂P, Tendsto (fun n : ℕ => (∑ i ∈ range n, X i ω) / n) atTop (𝓝 P[X 0]) :=
  strong_law_ae_real X hint hindep hident
```

`MeasureTheory.tendstoInMeasure_of_tendsto_ae` teoremi, sonlu bir ölçü için ve her fonksiyon hemen her yerde güçlü ölçülebilir ise, hemen hemen kesin yakınsamanın ölçüde yakınsamayı gerektirdiğini söyler. Bu, @prop:as-implies-probability önermesidir ve güçlü yasayı zayıf yasaya çevirir. Mathlib yalnızca ikişerli bağımsızlık ister. Etemadi'nin ispatı bu daha güçlü biçimi verir [@etemadi1981].
:::

::: hint exr:lln-strong-law-details
1. $T_n^4$ ifadesini açın. Yalnızca $Y_i^4$ ve $i \ne j$ için $Y_i^2 Y_j^2$ terimlerinin beklenen değeri sıfırdan farklıdır, @thm:strong-law-fourth-moment ispatındaki gibi; bunlardan sırasıyla $n$ ve $3n(n - 1)$ tane vardır.
2. $T_2$ değişkeni $2, 0, 0, -2$ değerlerini alır, bu yüzden $\mathbb{E}[T_2^4] = 8 = 2 \cdot 1 + 3 \cdot 2 \cdot 1$.
3. $\mathbb{P}(|\overline{X}_{k^2} - \mu| > \varepsilon) \le \frac{\sigma^2}{k^2 \varepsilon^2}$ ve $\sum_k \frac{1}{k^2} < \infty$.
4. $X_i \ge 0$ için $S_{k^2} \le S_n \le S_{(k+1)^2}$. $n$'ye bölün ve $\frac{(k + 1)^2}{k^2} \to 1$ olduğunu kullanın.
:::

::: hint exr:lln-bernstein-lipschitz
1. $|B_n f(x) - f(x)| \le L \, \mathbb{E}[|\frac{S_n}{n} - x|]$ ve $y^2$ ile Jensen eşitsizliği $\mathbb{E}[|Y|] \le \sqrt{\mathbb{E}[Y^2]}$ verir.
2. @ex:lln-bernstein-sine örneğindeki Taylor açılımını kullanın. Birinci mertebeden terimin beklenen değeri 0'dır ve ikinci terim en çok $\frac12 \lVert f'' \rVert \frac{x(1 - x)}{n}$ kadardır.
3. $\sin(2\pi x)$ için 2. madde $\frac{4\pi^2}{8n} \approx \frac{4.93}{n}$ verir ve hesaplanan hatalar $\frac{3.9}{n}$'ye yakındır.
:::

::: hint exr:lln-truncation
1. Birinci iddia için birleşim sınırını kullanın. İkincisi için $cn \, \mathbf{1}_{\{|X_1| > cn\}} \le |X_1| \mathbf{1}_{\{|X_1| > cn\}}$ olur ve $X_1$ integrallenebilir olduğundan sağ tarafın beklenen değeri $n \to \infty$ iken 0'a gider.
2. $|\mathbb{E}[Y_{n,1}] - \mu| \le \mathbb{E}[|X_1| \mathbf{1}_{\{|X_1| > \varepsilon^3 n\}}] \to 0$.
3. $Y_{n,1}^2 \le \varepsilon^3 n \, |X_1|$.
4. $\mathbb{P}(|\frac1n \sum_i Y_{n,i} - \mathbb{E}[Y_{n,1}]| > \varepsilon) \le \frac{\varepsilon^3 n \, \mathbb{E}[|X_1|]}{n \varepsilon^2} = \varepsilon \, \mathbb{E}[|X_1|]$. 1. ve 2. maddelerle birlikte, her $\varepsilon$ için $\limsup_n \mathbb{P}(|\overline{X}_n - \mu| > 2\varepsilon) \le \varepsilon \, \mathbb{E}[|X_1|]$ olur. Bu, Khinchin'in yöntemidir [@khinchin1929].
:::

::: hint exr:lln-borel-normal
1. $\{D_1 = d_1, \ldots, D_k = d_k\}$ olayı uzunluğu $10^{-k}$ olan bir aralıktır.
2. @cor:lln-frequency sonucunu $\{D_i = d\}$ olaylarına uygulayın.
3. Uzunluğu $k$ olan bir $w$ bloğu ve bir $r$ sınıfı için, $m = 0, 1, 2, \ldots$ olmak üzere “$w$ bloğu $mk + r$ numaralı yerde başlar” olayları ayrık basamak kümeleri kullanır. Yani bağımsızdırlar ve her birinin olasılığı $10^{-k}$'dır. Bütün yerler üzerindeki sıklık, $k$ sınıf sıklığının ortalamasıdır.
4. Olasılığı 0 olan olayların sayılabilir birleşiminin olasılığı 0'dır. Hiçbir rasyonel sayı 10 tabanında normal değildir, çünkü basamakları yinelenir; örneğin $\frac13 = 0.333\ldots$. Kaynak, Borel'in 1909 tarihli makalesidir [@borel1909].
:::
