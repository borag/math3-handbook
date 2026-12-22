---
title: Çözümler
source: content/P1-probability/09-generating-functions-and-transforms/solutions.md
source_hash: "e88ea771"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gf-pgf
1. $(1 + s)^3 / 8 = (\frac12 + \frac12 s)^3$, $\operatorname{Bin}(3, \frac12)$ dağılımının olasılık üreten fonksiyonudur. $s^2$'nin katsayısı $\mathbb{P}(X = 2) = \frac38$'dir ve $G'(1) = 3 \cdot 2^2 / 8 = \frac32$'dir.
2. $G(s) = \frac{1}{n + 1} (1 + s + \cdots + s^n) = \dfrac{1 - s^{n+1}}{(n + 1)(1 - s)}$.
3. (a) Evet: 1 olasılıkla $X = 2$ olur. (b) Hayır: $s^2$'nin katsayısı $-\frac12 < 0$'dır ve @prop:gf-pgf-properties gereğince olasılık üreten fonksiyonun katsayıları olasılıklardır. (c) Evet: $s \, e^{s-1}$, $s$ ile $\operatorname{Poisson}(1)$ dağılımının olasılık üreten fonksiyonunun çarpımıdır. Bu yüzden $Y \sim \operatorname{Poisson}(1)$ olmak üzere $1 + Y$'nin olasılık üreten fonksiyonudur.
:::

::: answer chk:gf-sums
1. $(\frac12 + \frac12 s)^3 (\frac12 + \frac12 s)^5 = (\frac12 + \frac12 s)^8$, yani $X + Y \sim \operatorname{Bin}(8, \frac12)$.
2. $X + Y \sim \operatorname{Poisson}(3)$, yani $\mathbb{P}(X + Y = 1) = 3 e^{-3} \approx 0.149$.
3. @prop:gf-random-sum gereğince olasılık üreten fonksiyon $G_N(\frac23 + \frac13 s) = \big( \frac12 + \frac12 (\frac23 + \frac13 s) \big)^{10} = (\frac56 + \frac16 s)^{10}$'dur. Saklanan mektupların sayısının dağılımı $\operatorname{Bin}(10, \frac16)$'dır.
:::

::: answer chk:gf-branching
1. $G(s) = \frac12 + \frac12 s^2$, yani $\mu = 1$. Burada $p_1 = 0 < 1$'dir ve @thm:extinction-probability $q = 1$ verir.
2. $G(s) = (\frac14 + \frac34 s)^2$. $G(s) = s$ denklemi $9s^2 - 10 s + 1 = 0$'dır ve kökleri $\frac19$ ile 1'dir. Yani $q = \frac19$.
3. Süreç ancak ve ancak üç ailenin her biri tükenirse tükenir. Üç aile bağımsızdır ve her biri $q$ olasılığıyla tükenir.
:::

::: answer chk:gf-mgf
1. $M_X(t) = \frac12 (e^t + e^{-t}) = \cosh t = \sum_k t^{2k} / (2k)!$. $t^4$'ün katsayısı $\frac{1}{4!}$'tür, yani $\mathbb{E}[X^4] = 1$. Bu, $X^4 = 1$ olmasından da açıktır.
2. @prop:mgf-normal gereğince $M_X(t) = e^{2t^2}$. Sonra $M_X''(t) = (4 + 16 t^2) e^{2t^2}$, yani $\mathbb{E}[X^2] = 4$.
3. $M_X'(t) = 6 (1 - 2t)^{-4}$, yani $\mathbb{E}[X] = 6$. Bu, $\operatorname{Gamma}(3, \frac12)$ dağılımının moment üreten fonksiyonudur ve beklenen değeri $3 / \frac12 = 6$'dır.
:::

::: answer chk:gf-uniqueness
1. @thm:mgf-sum-independent gereğince $M_Y(t) = e^{5(e^t - 1)} / e^{2(e^t - 1)} = e^{3(e^t - 1)}$, yani $\operatorname{Poisson}(3)$ dağılımının moment üreten fonksiyonudur. @thm:mgf-uniqueness gereğince $Y \sim \operatorname{Poisson}(3)$.
2. $\mu = 2$ ve $\sigma^2 = 16$ için $e^{2t + 8t^2} = e^{\mu t + \sigma^2 t^2/2}$ olur. Bu yüzden @prop:mgf-normal ve @thm:mgf-uniqueness gereğince $X \sim \mathcal{N}(2, 16)$.
3. Teorem, $(-h, h)$ aralığında sonlu olan bir moment üreten fonksiyon ister. Lognormal dağılımın moment üreten fonksiyonu her $t > 0$ için sonsuzdur, bu yüzden teorem uygulanmaz.
:::

::: answer chk:gf-forward
1. $M_X(t) = e^{e^t - 1}$. $e^t = 4$ için sınır $4^{-4} e^{3} = e^3 / 256 \approx 0.078$'dir. Kesin değer $1 - e^{-1} (1 + 1 + \frac12 + \frac16) \approx 0.019$'dur.
2. Cauchy dağılımı için her $t > 0$ değerinde $M_X(t) = \infty$'dur, bu yüzden sınır yalnızca $\mathbb{P}(X \ge a) \le \infty$ der.
:::

## Alıştırmalar

::: solution exr:gf-classic-pgfs
1. $G(s) = \mathbb{E}[s^{X+1}] = s (q + ps)^n$. Sonra $G'(s) = (q + ps)^n + nps (q + ps)^{n-1}$ ve $G'(1) = 1 + np$.
2. $G(s) = \mathbb{E}[(s^2)^Y] = e^{\lambda (s^2 - 1)}$. Sonra $G'(1) = 2\lambda$.
3. Başarısızlık sayısı $X$ için $k \ge 0$ olmak üzere $\mathbb{P}(X = k) = q^k p$'dir. Bu yüzden $|s| < 1/q$ için $G(s) = \sum_k p (qs)^k = \dfrac{p}{1 - qs}$ ve $G'(1) = pq/(1 - q)^2 = q/p$.
:::

::: solution exr:gf-read-pmf
1. $\frac14 (s + s^2)^2 = \frac14 s^2 + \frac12 s^3 + \frac14 s^4$. Yani $\mathbb{P}(X = 2) = \frac14$, $\mathbb{P}(X = 3) = \frac12$ ve $\mathbb{P}(X = 4) = \frac14$'tür ve beklenen değer 3'tür. $X$, her biri $\frac12$ olasılıkla 1 ya da 2 olan iki bağımsız değişkenin toplamıdır.
2. $\frac{1}{2 - s} = \frac12 \sum_{k \ge 0} (s/2)^k$. Yani $k \ge 0$ için $\mathbb{P}(X = k) = 2^{-(k+1)}$: $X + 1 \sim \operatorname{Geom}(\frac12)$. Beklenen değer $G'(1) = 1/(2 - 1)^2 = 1$'dir.
:::

::: solution exr:gf-classic-mgfs
1. $M(t) = G(e^t) = (q + p e^t)^n$, her $t$ için sonludur.
2. $M(t) = \sum_{k \ge 1} q^{k-1} p e^{tk} = \dfrac{p e^t}{1 - q e^t}$, $q e^t < 1$ için, yani $t < \log(1/q)$ için sonludur.
3. $|t| < 1$ için $M(t) = \frac12 \int_0^\infty e^{(t - 1) x} \, dx + \frac12 \int_0^\infty e^{-(t + 1) x} \, dx = \frac12 \big( \frac{1}{1 - t} + \frac{1}{1 + t} \big) = \frac{1}{1 - t^2}$. $|t| \ge 1$ için integrallerden biri sonsuzdur. $1 + t^2 + t^4 + \cdots$ serisi $\mathbb{E}[X] = 0$ ve $\mathbb{E}[X^2] = 2! \cdot 1 = 2$ verir, yani $\operatorname{Var}(X) = 2$.
:::

::: solution exr:gf-dice-three
@ex:gf-three-dice içindeki gibi, $G(s)^3$ içinde $s^9$'un katsayısı, $(1 - 3s^6 + \cdots)(1 - s)^{-3}$ içinde $s^6$'nın katsayısıdır, yani $\binom82 - 3 \binom22 = 28 - 3 = 25$. Böylece $\mathbb{P}(\text{toplam} = 9) = \frac{25}{216}$, toplam 10 için ise $\frac{27}{216}$'dır. Altı bölüntü eşit olasılıklı değildir. Eşit olasılıklı olanlar 216 sıralı sonuçtur. $6 + 2 + 1$ gibi üç farklı yüzlü bir bölüntü 6 sıralı sonuçtan gelir, $3 + 3 + 3$ ise bir sonuçtan gelir. 9'un bölüntülerinin sayıları $6, 6, 3, 3, 6, 1$'dir, 10'unkiler ise $6, 6, 3, 3, 6, 3$'tür.
:::

::: solution exr:gf-normal-sum
1. @thm:mgf-sum-independent ve @prop:mgf-normal gereğince $M_{X+Y}(t) = e^{(\mu_1 + \mu_2) t + (\sigma_1^2 + \sigma_2^2) t^2 / 2}$, yani $\mathcal{N}(\mu_1 + \mu_2, \sigma_1^2 + \sigma_2^2)$ dağılımının moment üreten fonksiyonudur. Bu fonksiyon her $t$ için sonludur, bu yüzden @thm:mgf-uniqueness dağılımı verir.
2. @thm:normal-affine gereğince $-Y \sim \mathcal{N}(-\mu_2, \sigma_2^2)$ ve $-Y$, $X$'ten bağımsızdır. Yani $X - Y \sim \mathcal{N}(\mu_1 - \mu_2, \sigma_1^2 + \sigma_2^2)$. Varyanslar fark için de toplanır.
3. $W$ ve $H$ boylar olsun. O zaman $W - H \sim \mathcal{N}(-13, 113)$ ve $\mathbb{P}(W > H) = \mathbb{P}(W - H > 0) = 1 - \Phi(13 / \sqrt{113}) \approx 1 - \Phi(1.22) \approx 0.11$.
:::

::: solution exr:gf-exponential-moments
1. $|t| < \lambda$ için $M(t) = \frac{1}{1 - t/\lambda} = \sum_n t^n / \lambda^n$. @thm:mgf-moments gereğince $t^n$'in katsayısı $\mathbb{E}[X^n] / n!$'dir, yani $\mathbb{E}[X^n] = n! / \lambda^n$.
2. $m_n = \mathbb{E}[X^n] = \int_0^\infty x^n \lambda e^{-\lambda x} \, dx$ olsun. $u = x^n$ ve $dv = \lambda e^{-\lambda x} dx$ ile kısmi integrasyon, $n \ge 1$ için $m_n = [-x^n e^{-\lambda x}]_0^\infty + n \int_0^\infty x^{n-1} e^{-\lambda x} \, dx = \frac{n}{\lambda} m_{n-1}$ verir. $m_0 = 1$ ile tümevarım $m_n = n! / \lambda^n$ verir.
3. $m = 1/\lambda$ için $\mathbb{E}[(X - m)^3] = \mathbb{E}[X^3] - 3m \mathbb{E}[X^2] + 3m^2 \mathbb{E}[X] - m^3 = \frac{6}{\lambda^3} - \frac{6}{\lambda^3} + \frac{3}{\lambda^3} - \frac{1}{\lambda^3} = \frac{2}{\lambda^3}$. Pozitif değer, uzun sağ kuyruğu gösterir.
:::

::: solution exr:gf-pgf-variance
1. $G(s) = ps/(1 - qs)$, $G'(s) = p/(1 - qs)^2$ ve $G''(s) = 2pq/(1 - qs)^3$. Yani $G'(1) = 1/p$ ve $G''(1) = 2q/p^2$, ve $\operatorname{Var}(X) = \frac{2q}{p^2} + \frac1p - \frac{1}{p^2} = \frac{2q + p - 1}{p^2} = \frac{q}{p^2}$.
2. $H = G^r$ olsun. O zaman $H' = r G^{r-1} G'$ ve $H'' = r(r-1) G^{r-2} (G')^2 + r G^{r-1} G''$. $s = 1$ noktasında, $G(1) = 1$ ile: $H'(1) = r/p$ ve $H''(1) = r(r-1)/p^2 + 2rq/p^2$. Yani beklenen değer $r/p$'dir ve varyans $\frac{r(r-1) + 2rq}{p^2} + \frac{r}{p} - \frac{r^2}{p^2} = \frac{r(2q + p - 1)}{p^2} = \frac{rq}{p^2}$'dir.
:::

::: solution exr:gf-branching-compute
1. `Law{0.25, 0.25, 0.5}.Extinction(1e-12, 1000)` 0.5 döndürür. Testin tohumu, $n = 100$, $M = 1000$ ve 10 000 çalıştırma ile `Frequency` 0.5026 döndürür.
2. Dağılımı $k < 20$ için $p_k = e^{-1.5} 1.5^k / k!$ ile kurun ve kalanı 20'ye koyun. Yineleme, $10^{-12}$ toleransıyla 55 adımda $q = 0.41719$ değerine ulaşır. Aynı ayarlarla simülasyon 0.4130 verir. 10 000 çalıştırmadan elde edilen bir oranın standart sapması yaklaşık $\sqrt{0.42 \cdot 0.58 / 10\,000} \approx 0.005$'tir, bu yüzden fark bir standart sapmanın içindedir.
3. `Extinction(0, n)` $n$ adım yapar ve $q_n$ döndürür. $1 - q_n$ değerleri 0.158, 0.0194 ve 0.00199'dur, karşılaştırılacak değerler ise $2/n = 0.2$, 0.02 ve 0.002'dir. Kritik durumda $1 - q_n$, $2/(\sigma^2 n)$ gibi yavaşça 0'a düşer ve burada $\sigma^2 = 1$'dir. Testin tohumu ve 10 000 çalıştırma ile 100 kuşak sonra hayatta kalanların oranı 0.0181'dir, bu da $1 - q_{100} = 0.0194$'e yakındır.
:::

::: solution exr:gf-lean-mgf-normal
Teorem, varsayımı dağılım ve $t$ noktası üzerine alır:

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} {X : Ω → ℝ}
    (μ : ℝ) (v : NNReal) (hX : HasLaw X (gaussianReal μ v) P) (t : ℝ) :
    mgf X P t = Real.exp (μ * t + v * t ^ 2 / 2) :=
  mgf_gaussianReal hX t
```

$v$ varyansı, $\ge 0$ gerçek sayıların tipi olan `NNReal` içindedir ve Lean onu formülde $\mathbb{R}$'ye çevirir. $v = 0$ için `gaussianReal μ 0` dağılımı $\mu$ noktasındaki nokta kütlesidir ve formül, $\mu$ sabitinin moment üreten fonksiyonu olan $e^{\mu t}$ değerini verir. Kitap @def:normal-law içinde $\sigma > 0$ ister, bu yüzden Mathlib'in ifadesi biraz daha geneldir.
:::

::: solution exr:gf-binary-branching
1. $G(s) = q + ps^2$ ve $\mu = 2p$. $ps^2 - s + q = 0$ denkleminin kökleri $s = 1$ ve $s = q/p$'dir, çünkü toplamları $1/p$ ve çarpımları $q/p$'dir.
2. @thm:extinction-probability gereğince $q_{\text{ext}}$, $[0, 1]$ içindeki en küçük sabit noktadır. $p \le \frac12$ ise $q/p \ge 1$'dir ve $[0, 1]$ içindeki en küçük sabit nokta 1'dir. $p > \frac12$ ise en küçük sabit nokta $q/p < 1$'dir. Her iki durumda da bu değer $\min(1, q/p)$'dir.
3. $p = 0.6$ için tükenme olasılığı $0.4 / 0.6 = \frac23$'tür. İkinci kuşağa kadar tükenme olasılığı $q_2 = G(G(0)) = G(0.4) = 0.4 + 0.6 \cdot 0.16 = 0.496$'dır.
:::

::: solution exr:gf-random-sum-mean
1. $G_S = G_N \circ G_X$, yani $G_S'(s) = G_N'(G_X(s)) \, G_X'(s)$. $s$ artarak 1'e yakınsasın. O zaman $G_X(s) \to 1$ olur ve @prop:gf-pgf-moments gereğince $\mathbb{E}[S] = \mathbb{E}[N] \, \mathbb{E}[X_1]$.
2. $G_S'' = G_N''(G_X) (G_X')^2 + G_N'(G_X) \, G_X''$. $m = \mathbb{E}[X_1]$ ile $s = 1$ noktasında bu, $\mathbb{E}[S(S - 1)] = \mathbb{E}[N(N - 1)] m^2 + \mathbb{E}[N] \, \mathbb{E}[X_1 (X_1 - 1)]$ verir. @prop:gf-pgf-moments gereğince şu bulunur:
$$ \operatorname{Var}(S) = \mathbb{E}[N(N-1)] m^2 + \mathbb{E}[N] \, \mathbb{E}[X_1(X_1 - 1)] + \mathbb{E}[N] m - \mathbb{E}[N]^2 m^2 . $$
$\mathbb{E}[N(N-1)] = \operatorname{Var}(N) + \mathbb{E}[N]^2 - \mathbb{E}[N]$ ve $\mathbb{E}[X_1(X_1 - 1)] = \operatorname{Var}(X_1) + m^2 - m$ yazın. $\mathbb{E}[N]^2 m^2$, $\mathbb{E}[N] m^2$ ve $\mathbb{E}[N] m$ içeren terimler birbirini götürür ve $\operatorname{Var}(S) = \mathbb{E}[N] \operatorname{Var}(X_1) + \operatorname{Var}(N) m^2$ kalır.
3. $N \sim \operatorname{Poisson}(\lambda)$ ve $X_i \sim \operatorname{Ber}(p)$ için: $\lambda p (1 - p) + \lambda p^2 = \lambda p$, yani $\operatorname{Poisson}(\lambda p)$ dağılımının varyansı.
:::

::: hint exr:gf-extinction-markov
1. $\mathbb{P}(Z_n \ge 1) \le \mathbb{E}[Z_n] = \mu^n \to 0$ ve $\{Z_n \ge 1\}$, azalarak tükenmeme olayına iner. Tükenme zamanı $T$ için, @prop:tail-formula gereğince $\mathbb{E}[T] = \sum_{n \ge 0} \mathbb{P}(T > n) \le \sum_n \mu^n$.
2. $H(s) = G(s) - s$ için $H(1) = 0$'dır ve bir $k \ge 2$ için $p_k > 0$ ise $G'$ kesin artan olduğundan $[0, 1)$ üzerinde $H'(s) = G'(s) - 1 < G'(1) - 1 = 0$'dır. Her $k \ge 2$ için $p_k = 0$ ise $\mu = p_1 < 1$'dir. Yani $H$ kesin azalandır ve $s < 1$ için $H(s) > 0$'dır. $q_n$'in limiti $q$ bir sabit noktadır, bu yüzden $q = 1$.
3. $H(1) = 0$ ve $H'(1) = \mu - 1 > 0$, bu yüzden 1'e yakın $s < 1$ için $H(s) < 0$'dır. $H(0) = p_0 \ge 0$ olduğundan @thm:intermediate-value bir $s_0 < 1$ sabit noktası verir ve $G$ artan olduğundan tümevarımla her $n$ için $q_n \le s_0$'dır.
:::

::: hint exr:gf-mgf-sum
1. @thm:mgf-sum-independent gereğince $M_{\bar X}(t) = \mathbb{E}[e^{(t/n)(X_1 + \cdots + X_n)}] = M(t/n)^n$.
2. $\big( e^{\mu t/n + \sigma^2 t^2 / (2n^2)} \big)^n = e^{\mu t + (\sigma^2/n) t^2/2}$, yani $\bar X \sim \mathcal{N}(\mu, \sigma^2/n)$. Üstel dağılım için $(1 - t/(n\lambda))^{-n}$, $\operatorname{Gamma}(n, n\lambda)$ dağılımının moment üreten fonksiyonudur.
3. @thm:mgf-moments ve $\log(1 + x) = x + O(x^2)$ ile $n \log M(t/n) = n \big( mt/n + O(1/n^2) \big) \to mt$. $e^{mt}$ limiti, $m$ sabitinin moment üreten fonksiyonudur: ortalama $\bar X$, $m$'ye yakınsar. Bölüm 10 bu büyük sayılar yasasını ispatlar, Bölüm 11 ise serinin bir sonraki terimini kullanır.
:::

::: hint exr:gf-generation-variance
1. $G_{n+1}'(s) = G_n'(G(s)) \, G'(s)$ ve $G_{n+1}''(s) = G_n''(G(s)) \, G'(s)^2 + G_n'(G(s)) \, G''(s)$. $s = 1$ noktasında $G_n''(1) = v_n + \mu^{2n} - \mu^n$ ve $G''(1) = \sigma^2 + \mu^2 - \mu$ eşitliklerini kullanın.
2. Formülün indirgeme bağıntısını ve $v_1 = \sigma^2$ koşulunu sağladığını kontrol edin.
3. $Z_n$, 1'e yakın bir olasılıkla 0'dır ve küçük bir olay üzerinde büyüktür. $1 = \mathbb{E}[Z_n]$ beklenen değeri, nadir büyük değerlerden gelir.
:::

::: hint exr:gf-loaded-dice-impossible
Toplamın olasılık üreten fonksiyonu $s^2 a(s) \, b(s) = \frac{1}{11} s^2 (1 + s + \cdots + s^{10})$ olurdu. $s \ne 1$ için $1 + s + \cdots + s^{10} = (1 - s^{11})/(1 - s)$ ifadesi 0 değildir ve $s = 1$ noktasında değeri 11'dir. Yani $a(s) \, b(s)$'in gerçek kökü yoktur. $s^{10}$'un katsayısı $a_5 b_5 = \frac{1}{11} > 0$'dır, bu yüzden $a$ ve $b$'nin ikisi de 5. derecedendir. Derecesi tek sayı olan gerçek katsayılı bir polinomun gerçek bir kökü vardır (@thm:intermediate-value), bu bir çelişkidir.
:::

::: hint exr:gf-sicherman-dice
1. İlk zarın olasılık üreten fonksiyonu $\frac16 (s + 2s^2 + 2s^3 + s^4) = \frac16 s (1 + s)(1 + s + s^2)$, ikincisininki $\frac16 s (1 + s)(1 + s + s^2)(1 - s + s^2)^2$'dir. Çarpım $\big( \frac16 s (1 + s)(1 + s + s^2)(1 - s + s^2) \big)^2$'dir.
2. Her olasılık üreten fonksiyonun 6 katı, tam sayı üslü dört çarpanın çarpımıdır. $s = 1$ noktasındaki 6 değeri, bir $1 + s$ çarpanını ve bir $1 + s + s^2$ çarpanını zorunlu kılar, pozitif yüzler ise bir $s$ çarpanını zorunlu kılar. Yalnızca $1 - s + s^2$'nin üssü serbesttir ve 0, 1 ya da 2 değerlerini alır.
:::

::: hint exr:gf-family-names
1. $\sum_{k \ge 1} \frac15 (\frac35)^{k-1} = \frac15 \cdot \frac52 = \frac12$. Sonra $G(s) = \frac12 + \frac{s}{5 - 3s}$ ve $\mu = G'(1) = \frac{5}{(5 - 3)^2} = \frac54$.
2. $G(s) = s$ denklemi $(5 - 3s)(s - \frac12) = s$ verir, yani $6s^2 - 11s + 5 = 0$ ve kökleri $\frac56$ ile 1'dir. Yani $q = \frac56$.
3. $q^m = (\frac56)^m$. $m = 10$ için bu yaklaşık 0.16'dır.
4. Watson, $q$'nun $G$'nin bir sabit noktası olduğunu gösterdi ve 1 sabit noktasını aldı. @thm:extinction-probability, $q$'nun en küçük sabit nokta olduğunu ve $\mu > 1$ iken 1'den küçük olduğunu gösterir.
:::
