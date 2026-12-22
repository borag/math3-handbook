---
title: Çözümler
source: content/P1-probability/05-discrete-distributions/solutions.md
source_hash: "dbcdf402"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dl-binomial
1. Gelen altıların sayısı $\operatorname{Bin}(6, \frac16)$ dağılımına sahiptir. Böylece $\mathbb{P}(X = 2) = \binom62 \frac{1}{36} \big(\frac56\big)^4 = \frac{9375}{46656} \approx 0.201$ olur ve beklenen değer $6 \cdot \frac16 = 1$'dir.
2. 4 atışta en az bir altı gelme olasılığı $1 - (\frac56)^4 \approx 0.518$'dir. İki zarın 24 atışında en az bir çift altı gelme olasılığı $1 - (\frac{35}{36})^{24} \approx 0.491$'dir. Birincisi daha olasıdır.
3. $n - X$ başarısızlıkları sayar. Her deneme, birbirinden bağımsız olarak, $1 - p$ olasılığıyla başarısızdır. Bu yüzden $n - X \sim \operatorname{Bin}(n, 1 - p)$ olur. Formüllerle, $\mathbb{P}(n - X = k) = \binom{n}{n-k} p^{n-k} (1-p)^k$ ve $\binom{n}{n-k} = \binom{n}{k}$.
:::

::: answer chk:dl-geometric
1. İlk kaçırma $\operatorname{Geom}(0.2)$ dağılımına sahiptir. Böylece olasılık $0.8^4 \cdot 0.2 = 0.08192$ ve beklenen değer $1/0.2 = 5$ atıştır.
2. @thm:geometric-memoryless teoremine göre $\mathbb{P}(T > 10 \mid T > 4) = \mathbb{P}(T > 6) = (1 - p)^6$. Ayrıca $\mathbb{P}(T \text{ çifttir}) = \sum_{j \ge 1} (1 - p)^{2j - 1} p = \frac{p(1 - p)}{1 - (1 - p)^2} = \frac{1 - p}{2 - p}$.
3. $r = 1$ için $n \ge 1$ olmak üzere $\binom{n - 1}{0} p (1 - p)^{n - 1} = (1 - p)^{n-1} p$ olur. Bu, geometrik olasılıktır.
:::

::: answer chk:dl-hypergeometric
1. Kadın sayısı $\operatorname{Hyp}(10, 6, 4)$ dağılımına sahiptir. Böylece $\mathbb{P}(X = 2) = \binom62 \binom42 / \binom{10}{4} = \frac{90}{210} = \frac37 \approx 0.429$ ve beklenen değer $4 \cdot \frac{6}{10} = 2.4$'tür.
2. As sayısı $\operatorname{Hyp}(52, 4, 13)$ dağılımına sahiptir ve $p = \frac{1}{13}$'tür. Beklenen değer $13 \cdot \frac{1}{13} = 1$, varyans $13 \cdot \frac{1}{13} \cdot \frac{12}{13} \cdot \frac{39}{51} = \frac{12}{17} \approx 0.706$'dır.
3. $N$ topun hepsini çekersek $K$ kırmızı topun hepsini çekmiş oluruz. Bu yüzden her sonuç için $X = K$ olur.
:::

::: answer chk:dl-poisson
1. $\mathbb{P}(X = 0) = e^{-3} \approx 0.050$ ve $\mathbb{P}(X \ge 2) = 1 - e^{-3}(1 + 3) \approx 0.801$.
2. $\lambda e^{-\lambda} = \frac{\lambda^2}{2} e^{-\lambda}$ eşitliği, $\lambda > 0$ olduğundan $\lambda = 2$ verir. Bu durumda $\operatorname{Var}(X) = 2$'dir.
3. Beklenen değer $1000 \cdot 0.003 = 3$'tür. Böylece $\mathbb{P}(X \le 1) \approx e^{-3}(1 + 3) \approx 0.199$ olur. Kesin binom değeri yaklaşık $0.1987$'dir.
:::

::: answer chk:dl-rare-events
1. Dört sayfa uzunluğu 4 olan bir aralıktır, bu yüzden hata sayısı $\operatorname{Poisson}(2)$ dağılımına sahiptir. Hiç hata olmama olasılığı $e^{-2} \approx 0.135$, beklenen değer 2'dir.
2. $[0, 1]$ ve $[1, 2]$ aralıkları, sondaki bir dilim farkıyla, ayrık dilim kümeleri kullanır. $[0, 2]$ ve $[1, 3]$ aralıkları ise $[1, 2]$ aralığının dilimlerini paylaşır. $[1, 2]$ içinde çok sayıda olay olursa iki sayım da büyük olur. Örneğin iki sayımın da 0 olma olasılığı limitte $e^{-3\lambda}$'dır, ama iki olasılığın çarpımı $e^{-4\lambda}$'dır.
3. $200 \big(1 - e^{-0.61}(1 + 0.61)\big) \approx 25.0$. Veride böyle $22 + 3 + 1 = 26$ kolordu-yılı vardır.
:::

::: answer chk:dl-table
1. (a) $\operatorname{Geom}(\frac16)$. (b) $\operatorname{Hyp}(52, 13, 5)$. (c) Yaklaşık olarak $\operatorname{Poisson}(\lambda)$; burada $\lambda$, kitaptaki ortalama baskı hatası sayısıdır. (d) $\operatorname{Bin}(20, \frac12)$.
2. $T_2 > 5$, 5 atışta en çok bir tura geldiği anlamına gelir. Böylece $\mathbb{P}(T_2 > 5) = \mathbb{P}(X_5 \le 1) = \frac{1 + 5}{32} = \frac{3}{16}$.
3. $\operatorname{Poisson}(4)$ dağılımının beklenen değeri 4, varyansı 4'tür. $\operatorname{NegBin}(2, \frac12)$ için de öyledir: $r/p = 4$ ve $rq/p^2 = 4$. Binom dağılımı için $q = 1$ gerekirdi, Bernoulli dağılımının beklenen değeri ise en çok 1'dir. Beklenen değeri 4 olan geometrik dağılımın varyansı 12'dir ve hipergeometrik dağılımın varyansı beklenen değerinden küçüktür.
:::

## Alıştırmalar

::: solution exr:dl-classic
1. $\operatorname{Bin}(6, \frac12)$: $1 - \frac{1 + 6}{64} = \frac{57}{64} \approx 0.891$.
2. $\operatorname{Bin}(10, \frac16)$: $\binom{10}{4} \big(\frac16\big)^4 \big(\frac56\big)^6 \approx 0.0543$.
3. $\operatorname{Geom}(\frac16)$: $\big(\frac56\big)^3 \frac16 = \frac{125}{1296} \approx 0.0965$.
4. $\operatorname{Poisson}(1.5)$: $1 - e^{-1.5}(1 + 1.5 + 1.125) \approx 0.191$.
:::

::: solution exr:dl-lotto-prizes
1. $\mathbb{P}(X = 4) = \binom64 \binom{43}{2} / \binom{49}{6} = \frac{13\,545}{13\,983\,816} \approx 0.00097$ ve $\mathbb{P}(X = 5) = \binom65 \binom{43}{1} / \binom{49}{6} = \frac{258}{13\,983\,816} \approx 0.000018$.
2. $\mathbb{P}(X = 3) \approx 0.017650$, $\mathbb{P}(X = 4)$, $\mathbb{P}(X = 5)$ ve $\mathbb{P}(X = 6)$ değerlerini toplayın: ödül kazanma olasılığı yaklaşık $0.0186$'dır, yani 54'te 1.
3. $\mathbb{E}[X] = 6 \cdot \frac{6}{49} = \frac{36}{49} \approx 0.73$.
:::

::: solution exr:dl-which-law
1. $\operatorname{Hyp}(52, 26, 8)$.
2. $\operatorname{NegBin}(5, \frac12)$.
3. $N$ kişilik bir şehir için tam olarak $\operatorname{Hyp}(N, N/10, 40)$ ve @prop:hypergeometric-binomial-limit önermesine göre yaklaşık olarak $\operatorname{Bin}(40, 0.1)$.
4. Yaklaşık olarak $\operatorname{Poisson}(\lambda)$: çok sayıda olası göktaşı vardır ve her birinin şansı küçüktür. $\lambda$ ortalaması veriden gelmelidir.
5. Hiçbiri. Komşu yerlerdeki “üst üste iki tura” olayları bir atışı paylaşır, bu yüzden aynı şansa sahip bağımsız denemeler değildir.
6. $\operatorname{Ber}(0.05)$.
:::

::: solution exr:dl-typos-book
1. $e^{-0.4} \approx 0.670$.
2. Her sayfada hiç baskı hatası olmama olasılığı, öbür sayfalardan bağımsız olarak $e^{-0.4}$'tür. Bu yüzden böyle sayfaların sayısı $\operatorname{Bin}(300, e^{-0.4})$ dağılımına sahiptir ve beklenen değeri $300 e^{-0.4} \approx 201$'dir.
3. $1 - e^{-0.4}(1 + 0.4) \approx 0.062$.
:::

::: solution exr:dl-binomial-indicators
1. $\mathbb{E}[I_i] = \mathbb{P}(I_i = 1) = p$, dolayısıyla doğrusallıktan $\mathbb{E}[X] = np$.
2. $I_i I_j$, $\{I_i = 1\} \cap \{I_j = 1\}$ olayının gösterge değişkenidir. $i \ne j$ için iki olay bağımsızdır, bu yüzden $\mathbb{E}[I_i I_j] = p^2$. Ayrıca $I_i^2 = I_i$ olduğundan $\mathbb{E}[I_i^2] = p$.
3. $X^2 = \sum_i I_i^2 + \sum_{i \ne j} I_i I_j$ ve ikinci toplamda $n(n-1)$ sıralı ikili vardır. Böylece $\mathbb{E}[X^2] = np + n(n-1)p^2$ ve $\operatorname{Var}(X) = np + n(n-1)p^2 - n^2 p^2 = np - np^2 = np(1 - p)$. @thm:binomial-mean-variance teoreminin ispatı aynı toplamı binom katsayılarıyla hesaplar. Gösterge değişkenleri, $k \binom{n}{k} = n \binom{n-1}{k-1}$ özdeşliğinin yerine bağımsızlığı kullanır.
:::

::: solution exr:dl-memoryless-characterization
1. Koşullu olasılığın tanımına göre bu özellik, $\mathbb{P}(N > m) > 0$ olduğunda $\mathbb{P}(N > m + n) = \mathbb{P}(N > m) \, \mathbb{P}(N > n)$ der. $\mathbb{P}(N > m) = 0$ olduğunda, $\{N > m + n\} \subseteq \{N > m\}$ olduğundan iki taraf da 0'dır. Böylece eşitlik bütün $m, n \ge 0$ için geçerlidir. Ayrıca $N \ge 1$ olduğundan $\mathbb{P}(N > 0) = 1$. $n$ üzerinden tümevarımla, eşitlikte $m$ yerine $n$, $n$ yerine 1 alınarak $\mathbb{P}(N > n + 1) = \mathbb{P}(N > n) \, q = q^{n+1}$ bulunur.
2. $n \ge 1$ için $\mathbb{P}(N = n) = \mathbb{P}(N > n - 1) - \mathbb{P}(N > n) = q^{n - 1}(1 - q)$. $q < 1$ olduğundan bu $\operatorname{Geom}(1 - q)$ dağılımıdır. $q = 0$ olduğunda $\mathbb{P}(N = 1) = 1$ olur ve bu $\operatorname{Geom}(1)$ dağılımıdır.
3. $m = 0$ alın ve $\mathbb{P}(N > 0) > 0$ olduğunu varsayın. O zaman her $n$ için $\mathbb{P}(N > n) = \mathbb{P}(N > n) \, \mathbb{P}(N > 0)$ olur. $\mathbb{P}(N = 0) > 0$ ise $\mathbb{P}(N > 0) < 1$ olur, dolayısıyla her $n$ için $\mathbb{P}(N > n) = 0$ olur ve $n = 0$ için bu, $\mathbb{P}(N > 0) > 0$ ile çelişir. Demek ki $\mathbb{P}(N > 0) = 0$, yani 1 olasılıkla $N = 0$ olur.
:::

::: solution exr:dl-poisson-mode
1. $\frac{\mathbb{P}(X = k)}{\mathbb{P}(X = k - 1)} = \frac{\binom{n}{k}}{\binom{n}{k-1}} \cdot \frac{p}{q} = \frac{(n - k + 1) p}{k q}$. Bu oran ancak ve ancak $(n - k + 1) p > k(1 - p)$, yani $k < (n + 1)p$ ise 1'den büyüktür. Böylece olasılıklar $\lfloor (n+1)p \rfloor$ değerine kadar artar, sonra azalır. $(n + 1)p$ bir tam sayıysa iki değer eşit olur. Bu, $k + 1$ yerine $k$ alınmış hâliyle @prop:dl-binomial-mode önermesidir.
2. $\lambda \mapsto e^{-\lambda} \lambda^k$ fonksiyonunun türevi $e^{-\lambda} \lambda^{k-1} (k - \lambda)$'dır. Bu türev $\lambda < k$ için pozitif, $\lambda > k$ için negatiftir. Bu yüzden $\mathbb{P}(X = k)$ değerini en büyük yapan $\lambda = k$'dir.
3. Madde 2'ye göre $\lambda = 3$. Bu, en çok olabilirlik kestiriminin ilk örneğidir.
:::

::: solution exr:dl-geometric-variance
1. $q = 1 - p$ olsun. $\sum_{n \ge 0} q^n = \frac{1}{1-q}$ eşitliğinin iki kez türevini alın (@thm:power-series-differentiable): $\sum_{n \ge 2} n(n-1) q^{n-2} = \frac{2}{(1 - q)^3}$. Böylece $\mathbb{E}[N(N-1)] = \sum_{n \ge 2} n(n-1) q^{n-1} p = pq \frac{2}{p^3} = \frac{2q}{p^2}$. Sonra $\mathbb{E}[N^2] = \frac{2q}{p^2} + \frac1p$ ve $\operatorname{Var}(N) = \frac{2q}{p^2} + \frac1p - \frac{1}{p^2} = \frac{2q + p - 1}{p^2} = \frac{q}{p^2}$.
2. $\mathbb{P}(N \ge n) = q^{n-1}$. Böylece $\mathbb{E}[N^2] = \sum_{n \ge 1} (2n - 1) q^{n-1} = \frac{2}{p^2} - \frac1p = \frac{2 - p}{p^2}$; bu, madde 1'deki değerin aynısıdır.
3. Hiçbir $p$ için olmaz: $q < 1$ olduğundan standart sapma $\frac{\sqrt{q}}{p}$, beklenen değer $\frac1p$'den küçüktür.
:::

::: solution exr:dl-hypergeometric-symmetry
1. Binom katsayılarını faktöriyellerle yazın:
$$ \frac{\binom{K}{k} \binom{N-K}{n-k}}{\binom{N}{n}} = \frac{K! \, (N - K)! \, n! \, (N - n)!}{k! \, (K - k)! \, (n - k)! \, (N - K - n + k)! \, N!} . $$
$K$ ile $n$ yer değiştirdiğinde sağ taraf değişmez.
2. İki dağılım da hem kırmızı hem çekilmiş olan topları sayar. Önce $K$ topu boyayıp sonra rastgele $n$ top çekebiliriz ya da önce $n$ topu işaretleyip sonra rastgele $K$ topu boyayabiliriz. Her iki durumda da küme çifti, bir $K$-kümesi ile bir $n$-kümesinden oluşan düzgün rastgele bir çifttir, bu yüzden kesişimlerinin büyüklüğü aynı dağılıma sahiptir.
3. $p = K/N$ ile $np(1 - p)\frac{N - n}{N - 1} = \frac{nK(N - K)(N - n)}{N^2 (N - 1)}$ olur ve bu $K$ ile $n$ bakımından simetriktir.
:::

::: solution exr:dl-lean-poisson-limit
Teorem $k$ sayısını ve $n p_n$ üzerindeki hipotezi alır, bu yüzden ispat tek satırdır:

```lean
open Filter Topology ProbabilityTheory

example (p : ℕ → ℝ) (r : ℝ) (k : ℕ)
    (hr : Tendsto (fun n : ℕ => (n : ℝ) * p n) atTop (𝓝 r)) :
    Tendsto (fun n : ℕ => (n.choose k : ℝ) * p n ^ k * (1 - p n) ^ (n - k)) atTop
      (𝓝 (Real.exp (-r) * r ^ k / k.factorial)) := by
  exact tendsto_choose_mul_pow_of_tendsto_mul_atTop k hr
```

Mathlib'deki ifade $p_n \in [0, 1]$ ya da $r > 0$ koşulunu istemez. Limit, gerçek sayılar hakkında bir olgudur. $n p_n \to r$ koşulundan $p_n \to 0$ çıkar, dolayısıyla yeterince büyük $n$ için $p_n \in [0, \frac12]$ olur ve ilk terimler bir limit için önemli değildir. Kitap $p_n \in [0, 1]$ koşuluna yalnızca $\operatorname{Bin}(n, p_n)$ dağılımından söz edebilmek için ihtiyaç duyar.
:::

::: solution exr:dl-horsekick-compute
1. Paketin `TestFit` ve `TestExpected` testleri $n = 200$, ortalama 0.61, varyans 0.6079 değerlerini ve öngörülen sayıları kontrol eder.
2. Paketin `Merge`, `ChiSquare` ve `Statistic` fonksiyonları bunu yapar. Veri için `Statistic(Deaths, 4)` yaklaşık 0.32'dir.
3. `Exceed` fonksiyonu tabloları simüle eder. Poisson değerlerini ters dönüşüm yöntemiyle üretir, her tabloya yeniden bir Poisson dağılımı uydurur ve 4 hücre üzerindeki toplamını hesaplar. $(2026, 5)$ tohumuyla ve 10 000 tabloyla, toplamı en az 0.32 olan tabloların oranı yaklaşık 0.85'tir. Yani gerçek bir Poisson dağılımından gelen tabloların %85'i veriden daha kötü uyum gösterir. Veri, Poisson modelinden kuşku duymak için bir neden vermez.
:::

::: hint exr:dl-poisson-sum
1. Toplam $e^{-(\lambda + \mu)} \frac{1}{n!} \sum_{k} \binom{n}{k} \lambda^k \mu^{n-k}$ olur.
2. $\mathbb{P}(X = k) \mathbb{P}(Y = n - k)$ değerini, madde 1'deki $\mathbb{P}(X + Y = n)$ değerine bölün. Faktöriyeller $\binom{n}{k}$ verir.
3. Zamanı, bir olay şansı $(\lambda + \mu)/n$ olan dilimlere bölün ve her olaya $\frac{\lambda}{\lambda + \mu}$ olasılığıyla $X$ türünü verin.
:::

::: hint exr:dl-poisson-thinning
1. $\{B = b, L = l\} = \{N = b + l\} \cap \{b + l \text{ müşteriden tam olarak } b \text{ tanesi alışveriş yapar}\}$.
2. $e^{-\lambda} = e^{-\lambda p} e^{-\lambda(1-p)}$ ve $\lambda^{b + l} = (\lambda p)^b (\lambda(1-p))^l / (p^b (1-p)^l)$ yazın. Ortak olasılık, $b$'nin bir fonksiyonu ile $l$'nin bir fonksiyonunun çarpımına ayrışır.
3. Sabit bir $N = n$ için $B + L = n$ olur, yani $L$, $B$'nin bir fonksiyonudur. O zaman büyük bir $B$, küçük bir $L$ gerektirir.
:::

::: hint exr:dl-matchbox
1. İlk cebin seçilmesine “başarı” deyin. Birinci kutuyu boş bulduğu an, birinci cebin $(M + 1)$'inci kez seçildiği andır ve o ana kadar ikinci cep $M - r$ kez seçilmiştir. Bu yüzden o ana kadarki seçim sayısı $2M - r + 1$'dir ve sonuncusu bir başarıdır. Bu, $\binom{2M - r}{M} 2^{-(2M - r + 1)}$ verir. Cepler yer değiştirdiğinde de aynısı geçerlidir ve iki durum ayrıktır.
2. $u_0 = \binom{100}{50} 2^{-100} \approx 0.0796$.
3. 1 olasılıkla bir anda bir kutuyu boş bulur ve diğer kutuda o zaman 0 ile $M$ arasında bir $r$ sayısı vardır.
:::

::: hint exr:dl-binomial-parity
1. $(q + p)^n + (q - p)^n = 2 \sum_{k \text{ çift}} \binom{n}{k} p^k q^{n-k}$.
2. $|1 - 2p| < 1$ olduğundan limit $\frac12$'dir. $p = 1$ için $X = n$ olur ve olasılık $n$'nin çift ya da tek olmasına göre 1 ya da 0'dır.
3. $\sum_{k \text{ çift}} e^{-\lambda} \frac{\lambda^k}{k!} = e^{-\lambda} \cosh \lambda = \frac12(1 + e^{-2\lambda})$ ve $(1 - 2\lambda/n)^n \to e^{-2\lambda}$.
:::

::: hint exr:dl-horse-kicks-corps
1. Her $j$ için @thm:poisson-mean-variance formüllerine göre $\mathbb{E}[X] = \sum_j w_j \lambda_j$ ve $\mathbb{E}[X(X - 1)] = \sum_j w_j \lambda_j^2$. Bölüm 8, koşullu varyansla genel formülü verir.
2. Madde 1, $\operatorname{Var}(X) \ge \mathbb{E}[X]$ verir. Örneklem varyansı ortalamanın biraz altındadır, bu yüzden veri risklerde bir yayılma olduğuna dair bir işaret göstermez. 200 kolordu-yılla küçük bir yayılma dışarıda bırakılamaz.
3. Her biri 20 yıllık 10 ortalamayı karşılaştırın. Ortak 0.61 hızı altında her ortalamanın varyansı, @thm:poisson-mean-variance ve bağımsız değerlerin ortalamasının varyansı (Bölüm 7) gereğince $0.61/20$'dir. 10 ortalamanın bundan daha çok yayılıp yayılmadığını sorun.
:::
