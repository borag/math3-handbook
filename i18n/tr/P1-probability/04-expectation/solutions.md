---
title: Çözümler
source: content/P1-probability/04-expectation/solutions.md
source_hash: "5df4f535"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:exp-discrete
1. $\mathbb{E}[X] = -1 \cdot 0.3 + 0 \cdot 0.5 + 2 \cdot 0.2 = 0.1$.
2. Kazanç $0.001$ olasılıkla $998$, aksi hâlde $-2$ olur. Bu yüzden beklenen kazanç $1000 \cdot 0.001 - 2 = -1$ avrodur.
3. Hayır. @prop:harmonic-diverges gereğince $\sum_n n \cdot \frac{6}{\pi^2 n^2} = \frac{6}{\pi^2} \sum_n \frac1n = \infty$ olur. Yani $\mathbb{E}[X] = \infty$.
:::

::: answer chk:exp-densities
1. Yoğunluk sınırlı bir aralıkta sınırlıdır, bu yüzden ortalama vardır. $\frac32 x^3$ integrandı tek fonksiyondur, bu yüzden $\mathbb{E}[X] = 0$ olur.
2. $\int_1^\infty x (a - 1) x^{-a} \, dx = (a - 1) \int_1^\infty x^{1 - a} \, dx$ integrali ancak ve ancak $a > 2$ ise sonludur ve o zaman ortalama $\frac{a - 1}{a - 2}$ olur.
3. $|x| f(x)$ integrali ıraksar, çünkü $x f(x)$ yaklaşık $\frac{1}{\pi x}$ gibi azalır. İki yarı da sonsuz olduğunda simetri yardımcı olamaz.
:::

::: answer chk:exp-general
1. $\psi_1(1.7) = \min(1, 1.5) = 1$, $\psi_2(1.7) = \min(2, \frac64) = 1.5$ ve $\psi_3(1.7) = \min(3, \frac{13}{8}) = 1.625$.
2. Hayır: $\mathbb{E}[|X|] = 3 + \infty = \infty$. @def:expectation-general gereğince beklenen değeri yoktur, ancak değere $-\infty$ denebilir.
3. @ex:exp-general-bus örneğindeki akıl yürütmeyle $\mathbb{E}[W] = \frac13 \cdot 0 + \frac23 \cdot 1 = \frac23$.
:::

::: answer chk:exp-linearity
1. Sonuçlardan: $2, \ldots, 12$ toplamları, $1, 2, \ldots, 6, \ldots, 1$ sonuç sayılarıyla birlikte $\frac{252}{36} = 7$ verir. Doğrusallıkla: $3.5 + 3.5 = 7$.
2. $I_k$, $k$ numaralı zarda altı gelmesinin gösterge değişkeni olsun. O zaman ortalama $10 \cdot \frac16 = \frac53$ olur.
3. $\mathbb{E}[1/X] = \frac13 (1 + \frac12 + \frac13) = \frac{11}{18} \approx 0.61$ ve $1 / \mathbb{E}[X] = \frac12$. Birincisi daha büyüktür.
:::

::: answer chk:exp-variance
1. Ortalama 5'tir ve $(X - 5)^2 = 25$ her zaman geçerlidir, bu yüzden $\operatorname{Var}(X) = 25$ ve $\sigma = 5$.
2. Ortalama $\frac95 \cdot 20 + 32 = 68$ Fahrenheit derecedir ve standart sapma $\frac95 \cdot 5 = 9$ Fahrenheit derecedir.
3. Doğrusallıkla $\mathbb{E}[X(X - 1)] + \mathbb{E}[X] = \mathbb{E}[X^2]$ olur. $\mathbb{E}[X]^2$'yi çıkarın ve @prop:variance-formula kullanın.
:::

::: answer chk:exp-inequalities
1. $\mathbb{P}(T \ge 120) \le \frac{60}{120} = \frac12$.
2. $\mathbb{P}(|X - 50| \ge 10) \le \frac{25}{100} = \frac14$, bu yüzden $\mathbb{P}(40 < X < 60) \ge \frac34$.
3. İspat $a \mathbf{1}_A \le X$ eşitsizliğini kullanır ve bu, $X < 0$ olan yerlerde bozulur. Eşit olasılıklı $X = \pm 1$ için $\mathbb{P}(X \ge 1) = \frac12$ olur, ama $\mathbb{E}[X] / 1 = 0$'dır.
:::

::: answer chk:exp-jensen
1. Karekök $(0, \infty)$ üzerinde içbükeydir, bu yüzden $\mathbb{E}[\sqrt X] \le \sqrt{\mathbb{E}[X]}$ olur ($X > 0$ için; 0 değerini de içeren durum, $[0, \infty)$ üzerinde aynı biçimde çıkar).
2. $\varphi(\mathbb{E}[X]) = 2.5^2 = 6.25$ ve $\mathbb{E}[X^2] = \frac{1 + 4 + 9 + 16}{4} = 7.5$.
3. $m = 2$ için $c = 1$, $m = -1$ için $c = -1$. $m = 0$ için her $c \in [-1, 1]$ işe yarar.
:::

::: answer chk:exp-tail
1. $n = 1, \ldots, 6$ için $\mathbb{P}(X \ge n) = \frac{7 - n}{6}$, bu yüzden $\mathbb{E}[X] = \frac{6 + 5 + 4 + 3 + 2 + 1}{6} = 3.5$.
2. $\mathbb{E}[X] = \int_0^\infty (1 + x)^{-2} \, dx = 1$. Üs 1 olursa $\int_0^\infty (1 + x)^{-1} \, dx = \infty$ olur, bu yüzden ortalama sonsuzdur.
3. $\sum_{n=1}^{20} 1 + 2^{20} \cdot \mathbb{P}(N > 20) = 20 + 1 = 21$ avro.
:::

## Alıştırmalar

::: solution exr:exp-means-variances
1. $\mathbb{E}[X] = \frac1n \cdot \frac{n(n + 1)}{2} = \frac{n + 1}{2}$ ve $\mathbb{E}[X^2] = \frac{(n + 1)(2n + 1)}{6}$. Böylece şu bulunur:
$$ \operatorname{Var}(X) = \frac{(n + 1)(2n + 1)}{6} - \frac{(n + 1)^2}{4} = \frac{(n + 1)\big(2(2n + 1) - 3(n + 1)\big)}{12} = \frac{n^2 - 1}{12} . $$
$n = 6$ için bu $\frac{35}{12}$ olur, @ex:exp-variance-examples örneğindeki gibi.
2. $\mathbb{E}[X] = \int_0^1 3x^3 \, dx = \frac34$ ve $\mathbb{E}[X^2] = \int_0^1 3x^4 \, dx = \frac35$, bu yüzden $\operatorname{Var}(X) = \frac35 - \frac{9}{16} = \frac{3}{80}$.
3. $\mathbb{E}[X] = -\frac14 + \frac14 = 0$ ve $\operatorname{Var}(X) = \mathbb{E}[X^2] = \frac14 + \frac14 = \frac12$.
:::

::: solution exr:exp-lotus-compute
Yoğunluk $[0, 2]$ üzerinde $\frac12$'dir.

- $\mathbb{E}[X^3] = \frac12 \int_0^2 x^3 \, dx = \frac12 \cdot 4 = 2$, karşılığında $1^3 = 1$.
- $\mathbb{E}[e^X] = \frac12 \int_0^2 e^x \, dx = \frac{e^2 - 1}{2} \approx 3.19$, karşılığında $e \approx 2.72$.
- $\mathbb{E}\big[\frac{1}{1 + X}\big] = \frac12 \int_0^2 \frac{dx}{1 + x} = \frac{\ln 3}{2} \approx 0.55$, karşılığında $\frac12$.

Her durumda fonksiyonun ortalaması daha büyüktür. Üç fonksiyon da $[0, 2]$ üzerinde dışbükeydir ve @thm:jensen bunu açıklar.
:::

::: solution exr:exp-indicators
1. $\mathbf{1}_A$ yalnızca 0 ve 1 değerlerini alır, ayrıca $0^k = 0$ ve $1^k = 1$. Böylece $\mathbf{1}_A^k = \mathbf{1}_A$ ve ortalaması $\mathbb{P}(A)$'dır.
2. $p = \mathbb{P}(A)$ ile $\operatorname{Var}(\mathbf{1}_A) = p(1 - p)$. Bu, $p = \frac12$ noktasında $\frac14$ maksimumu olan bir paraboldür.
3. Her özdeşliğin iki yanı da 0 ya da 1'dir. Bir sonucun $A$ ve $B$ içinde ya da dışında olmasının dört durumunu kontrol edin. Doğrusallık $\mathbb{E}[\mathbf{1}_A \mathbf{1}_B] = \mathbb{P}(A \cap B)$ ve $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cap B)$ verir. Bu, @thm:probability-properties teoremindeki kuraldır.
:::

::: solution exr:exp-markov-chebyshev
1. $\mathbb{P}(X \ge 20) \le \frac{5}{20} = \frac14$.
2. $X \ge 20$ ise $|X - 5| \ge 15$ olur, bu yüzden $\mathbb{P}(X \ge 20) \le \frac{4}{225} \approx 0.018$.
3. $\mathbb{P}(|X - 5| \ge 4) \le \frac{4}{16} = \frac14$ ve $\{1 < X < 9\}$ kümesi $\{|X - 5| \ge 4\}$ kümesinin tümleyenidir. Yani $\mathbb{P}(1 < X < 9) \ge \frac34$.
:::

::: solution exr:exp-geometric-tail
1. $N \ge n$, ilk $n - 1$ atışın yazı olduğu anlamına gelir, bu yüzden $\mathbb{P}(N \ge n) = (1 - q)^{n - 1}$. @prop:tail-formula gereğince $\mathbb{E}[N] = \sum_{n \ge 1} (1 - q)^{n - 1} = \frac{1}{1 - (1 - q)} = \frac1q$.
2. $\min(N, m) \ge n$ eşitsizliği ancak ve ancak $N \ge n$ ve $n \le m$ ise geçerlidir. Böylece şu bulunur:
$$ \mathbb{E}[\min(N, m)] = \sum_{n=1}^{m} (1 - q)^{n - 1} = \frac{1 - (1 - q)^m}{q} . $$
3. $q = \frac12$ için ortalama $2(1 - 2^{-m})$ ve $\mathbb{E}[N] = 2$'dir. $1 - 2^{-m} \ge 0.99$, yani $2^m \ge 100$ gerekir, bu yüzden $m \ge 7$.
:::

::: solution exr:exp-affine-variance
1. $\mu = \mathbb{E}[X]$ olsun. Doğrusallıkla $\mathbb{E}[aX + b] = a\mu + b$, bu yüzden $(aX + b) - (a\mu + b) = a(X - \mu)$. Sonra yine doğrusallıkla $\operatorname{Var}(aX + b) = \mathbb{E}[a^2 (X - \mu)^2] = a^2 \operatorname{Var}(X)$.
2. $aX + b$'nin standart sapması $10a$'dır, bu yüzden $a = 1.5$. Ortalama $1.5 \cdot 50 + b = 100$ olur, yani $b = 25$.
3. $\mathbb{E}[Z] = (\mu - \mu)/\sigma_X = 0$ ve madde 1'de $a = 1/\sigma_X$, $b = -\mu/\sigma_X$ alınarak $\operatorname{Var}(Z) = \operatorname{Var}(X)/\sigma_X^2 = 1$.
:::

::: solution exr:exp-empty-boxes
1. $I_k$, “$k$ numaralı kutu boştur” olayının gösterge değişkeni olsun. Her top $k$ numaralı kutuyu $1 - \frac1n$ olasılıkla ıskalar ve toplar bağımsızdır, bu yüzden $\mathbb{P}(I_k = 1) = (1 - \frac1n)^n$. Doğrusallıkla boş kutuların beklenen sayısı $n (1 - \frac1n)^n$ olur.
2. $\ln\big((1 - \frac1n)^n\big) = n \ln(1 - \frac1n) = -\frac{\ln(1 - 1/n)}{-1/n} \to -1$, çünkü $\ln$'nin 1'deki türevi 1'dir. $\exp$'in sürekliliğiyle $(1 - \frac1n)^n \to e^{-1}$. Yani kutuların yaklaşık $\%37$'si boş kalır.
3. $k$ numaralı kutuda ancak ve ancak $n$ toptan biri oraya gider ve diğer $n - 1$ top onu ıskalarsa tam olarak bir top vardır. Olasılık $n \cdot \frac1n (1 - \frac1n)^{n-1} = (1 - \frac1n)^{n-1}$'dir. Beklenen sayı $n(1 - \frac1n)^{n-1}$'dir ve bu da yaklaşık $\frac{n}{e}$ eder.
:::

::: solution exr:exp-best-constant
1. $X - c = (X - \mu) + (\mu - c)$ yazın ve açın:
$$ \mathbb{E}[(X - c)^2] = \mathbb{E}[(X - \mu)^2] + 2(\mu - c) \, \mathbb{E}[X - \mu] + (\mu - c)^2 = \operatorname{Var}(X) + (\mu - c)^2 , $$
çünkü $\mathbb{E}[X - \mu] = 0$.
2. $(\mu - c)^2$ terimi en az 0'dır ve yalnızca $c = \mu$ için 0'dır. Yani $c = \mu$ en küçük hata kareler ortalamasını verir ve bu hata $\operatorname{Var}(X)$'tir.
3. $\mu = 2$ ve $\operatorname{Var}(X) = \frac{4 + 1 + 9}{3} = \frac{14}{3}$. 1 tahmini $\frac{14}{3} + 1 = \frac{17}{3}$ verir ve bu daha büyüktür.
:::

::: solution exr:exp-exponential-moments
$k = 0$ için iki yan da 1'dir. $k \ge 1$ olsun. Kısmi integrasyon şunu verir:
$$ \int_0^b x^k \lambda e^{-\lambda x} \, dx = \Big[-x^k e^{-\lambda x}\Big]_0^b + k \int_0^b x^{k-1} e^{-\lambda x} \, dx . $$
$-b^k e^{-\lambda b}$ sınır terimi $b \to \infty$ iken 0'a gider. Böylece $\mathbb{E}[X^k] = \frac{k}{\lambda} \mathbb{E}[X^{k-1}]$ ve tümevarımla $\mathbb{E}[X^k] = \frac{k}{\lambda} \cdot \frac{(k-1)!}{\lambda^{k-1}} = \frac{k!}{\lambda^k}$.

$m = \frac1\lambda$ alınırsa doğrusallıktan şu bulunur:
$$ \mathbb{E}[(X - m)^3] = \mathbb{E}[X^3] - 3m \, \mathbb{E}[X^2] + 3m^2 \, \mathbb{E}[X] - m^3 = \frac{6 - 6 + 3 - 1}{\lambda^3} = \frac{2}{\lambda^3} . $$
Bu pozitiftir: üstel dağılımın sağda uzun bir kuyruğu vardır.
:::

::: solution exr:exp-running-means
1. $\tan$, $(-\frac\pi2, \frac\pi2)$ üzerinde artan olduğundan her $x$ için $\tan(\pi(u - \frac12)) \le x$ eşitsizliği ancak ve ancak $u \le \frac12 + \frac1\pi \arctan x$ ise geçerlidir. Yani dağılım fonksiyonu $\frac12 + \frac1\pi \arctan x$'tir. Türevi $\frac{1}{\pi(1 + x^2)}$, yani Cauchy yoğunluğudur.
2. Paketin `Means` fonksiyonu birikimli ortalamaları hesaplar. `TestTable` testi bunları $(2026, 4)$ tohumuyla yazdırır ve @sec:exp-densities kısmındaki tabloyu verir. Normal sütun 0'a gider. Cauchy sütunu durulmaz.
3. `FarFraction` fonksiyonu çalıştırmaları yapar. $(2026, 4)$ tohumuyla 400 Cauchy çalıştırmasının 197'si, 400 normal çalıştırmanın hiçbiri $[-1, 1]$ dışında biter. 1000 standart Cauchy örneğinin ortalaması standart Cauchy dağılımına sahiptir, bu yüzden $1 - \frac2\pi \arctan 1 = \frac12$ olasılıkla $[-1, 1]$ dışındadır ve 197, 200'e yakındır. 1000 normal örneğin ortalamasının standart sapması $\frac{1}{\sqrt{1000}} \approx 0.03$'tür. Chebyshev eşitsizliğiyle bunun $[-1, 1]$ dışında olma olasılığı en çok $0.001$'dir, bu yüzden 400 çalıştırmada en çok $0.4$ böyle çalıştırma bekleriz.
:::

::: solution exr:exp-lean-chebyshev
Mathlib teoreminin ifadesi şudur:

```lean
theorem ProbabilityTheory.meas_ge_le_variance_div_sq {Ω : Type*} {mΩ : MeasurableSpace Ω}
    {μ : Measure Ω} [IsFiniteMeasure μ] {X : Ω → ℝ} (hX : MemLp X 2 μ) {c : ℝ} (hc : 0 < c) :
    μ {ω | c ≤ |X ω - μ[X]|} ≤ ENNReal.ofReal (variance X μ / c ^ 2)
```

Bir olasılık ölçüsü sonlu bir ölçüdür, bu yüzden `IsFiniteMeasure P` örneği `IsProbabilityMeasure P` örneğinden gelir ve ispat tek satırdır:

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (X : Ω → ℝ) (hX : MemLp X 2 P) (t : ℝ) (ht : 0 < t) :
    P {ω | t ≤ |X ω - P[X]|} ≤ ENNReal.ofReal (variance X P / t ^ 2) :=
  meas_ge_le_variance_div_sq hX ht
```

Bir kümenin ölçüsü $[0, \infty]$ içinde bir değerdir, bu yüzden sınır `ENNReal.ofReal` içine sarılır. Teorem, kümenin ölçülebilir olmasını istemez. Nedeni Bölüm 1'in Lean notlarında verilmiştir.
:::

::: hint exr:exp-jensen-cases
1. @lem:exp-supporting-line lemmasındaki destek doğrusunu $m = \mathbb{E}[X]$ noktasında alın. Bu nokta, @thm:jensen teoreminin ispatındaki gibi $I$ içindedir. $\varphi(x) \ge \varphi(m) + c(x - m)$ eşitsizliğini $p_X(x)$ ile çarpın ve $x$ üzerinden toplayın. Seriler mutlak yakınsaktır.
2. Aynısını, $p_X(x)$ yerine $f_X(x) \, dx$ ve has olmayan integraller ile yapın.
3. Kesin dışbükey bir $\varphi$ için $\varphi(x) \ge \varphi(m) + c(x - m)$ eşitsizliği $x \ne m$ iken kesindir. $\mathbb{P}(X \ne m) > 0$ ise $\varphi(X) - \varphi(m) - c(X - m) \ge 0$ farkı pozitif bir olasılıkla pozitiftir, bu yüzden ortalaması pozitiftir (farkın en az $\frac1n$ olduğu olaylarda olasılığın sürekliliğini kullanın).
:::

::: hint exr:exp-cauchy-no-mean
1. İntegrand tek fonksiyondur.
2. Madde 1'den $\int_{-b}^{2b} = \int_{b}^{2b}$ ve $\int_b^{2b} \frac{x \, dx}{\pi(1 + x^2)} = \frac{1}{2\pi} \ln \frac{1 + 4b^2}{1 + b^2}$.
3. Bir $k > 0$ sabiti için $-b$ ve $kb$ uçlarını kullanın. Bu $\frac{\ln k}{\pi}$ verir. $k = e^{\pi L}$ seçin.
4. $|x|^r f(x)$, 0 yakınında sınırlıdır ve $|x|^{r - 2}$ gibi azalır, ayrıca $r - 2 < -1$.
:::

::: hint exr:exp-lyapunov
$Y = |X|^r \ge 0$ ve $p = s/r > 1$ alın. $y^p$ fonksiyonu $[0, \infty)$ üzerinde dışbükeydir. Jensen $\mathbb{E}[Y]^p \le \mathbb{E}[Y^p] = \mathbb{E}[|X|^s]$ verir. Destek doğrusu yöntemi $[0, \infty)$ üzerinde de işe yarar. Ya da Jensen'i $Y + \varepsilon$ için uygulayın ve $\varepsilon \to 0$ yapın. İki yanın $1/s$ kuvvetini alın.
:::

::: hint exr:exp-tail-moments
1. $k^2 = \sum_{n=1}^{k} (2n - 1)$. $\mathbb{E}[N^2] = \sum_k k^2 p(k)$ yazın ve negatif olmayan çift toplamın sırasını, @prop:tail-formula önermesinin ispatındaki gibi değiştirin.
2. @prop:tail-formula önermesinin 2. maddesinin ispatındaki gibi kısmi integrasyon yapın. Bunu $-x(1 - F(x))$ yerine $-x^k (1 - F(x))$ ile yapın.
3. $\mathbb{E}[N^2] = \sum_n (2n - 1)(1 - q)^{n-1} = \frac{2 - q}{q^2}$, bu yüzden $\operatorname{Var}(N) = \frac{1 - q}{q^2}$.
:::

::: hint exr:exp-st-petersburg
1. @sec:exp-tail kısmından $\mathbb{P}(Y > b) \le \frac2b$ ve birleşim sınırı en çok $\frac{2n}{b_n} = \frac{2}{\log_2 n}$ verir.
2. Kesilmiş kazanç, $2^k \le b_n$ olan atışları tutar. Her biri ortalamaya 1, $\mathbb{E}[Y'^2]$ değerine $2^k$ ekler. Bir geometrik toplam $\mathbb{E}[Y'^2] \le 2 b_n$ verir.
3. $\operatorname{Var}(S_n') \le 2 n b_n$, bu yüzden $\mathbb{P}(|S_n' - n \mathbb{E}[Y']| > \varepsilon b_n) \le \frac{2}{\varepsilon^2 \log_2 n}$. Ayrıca $n \mathbb{E}[Y'] / b_n \to 1$ ve madde 1'deki olayın dışında $S_n = S_n'$ olur. Bu, Feller'in yöntemidir [@feller1945].
4. $n$ oyunun her biri için $\log_2 n$ avro fiyat, toplam kazancın toplam fiyata oranı olasılıkta 1'e gittiği anlamında adildir. Adil fiyat oyun sayısıyla birlikte büyür.
:::
