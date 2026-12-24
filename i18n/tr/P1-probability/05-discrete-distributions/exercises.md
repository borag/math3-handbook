---
title: Alıştırmalar
source: content/P1-probability/05-discrete-distributions/exercises.md
source_hash: "e82d1a11"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dl-classic {level=1}
Her maddede dağılımı adlandırın, sonra olasılığı hesaplayın.

1. Hilesiz bir madenî paranın 6 atışında en az 2 tura.
2. Hilesiz bir zarın 10 atışında tam olarak 4 altı.
3. Hilesiz bir zarın dördüncü atışında ilk altının gelmesi.
4. $X \ge 3$; burada $X$, bir futbol maçındaki gol sayısıdır ve $\operatorname{Poisson}(1.5)$ ile modellenir.
:::

::: exercise exr:dl-lotto-prizes {level=1}
@ex:dl-lotto örneğindeki piyangoda bir oyuncu en az 3 doğru sayıyla ödül kazanıyor.

1. Tam olarak 4 ve tam olarak 5 doğru sayı olasılıklarını bulun.
2. Ödül kazanma olasılığını bulun.
3. @prop:dl-hypergeometric-mean-variance ile doğru sayıların ortalama sayısını bulun.
:::

::: exercise exr:dl-which-law {level=1}
Her rastgele değişken için dağılımı ve parametrelerini yazın ya da altı dağılımdan hiçbirinin neden uymadığını açıklayın.

1. 52 kartlık bir desteden dağıtılan 8 kartın içindeki kırmızı kart sayısı.
2. Beşinci turaya kadar yapılan madenî para atışı sayısı.
3. İnsanların %10'unun solak olduğu büyük bir kentten rastgele seçilen 40 kişinin içindeki solak sayısı.
4. Bir ülkeye bir yıl içinde düşen 1 kg'dan büyük göktaşı sayısı.
5. Üst üste iki turanın ikinci kez göründüğü ana kadar yapılan madenî para atışı sayısı.
6. @ex:dl-lotto örneğindeki kutudan rastgele seçilen bir ampulün bozuk olduğunu gösteren gösterge değişkeni.
:::

::: exercise exr:dl-typos-book {level=1}
Bir kitap 300 sayfadır. Her sayfadaki baskı hatası sayısı $\operatorname{Poisson}(0.4)$ dağılımına uyar ve sayfalar bağımsızdır.

1. Bir sayfada hiç baskı hatası olmama olasılığını bulun.
2. Hiç baskı hatası olmayan sayfaların sayısının dağılımını ve ortalamasını bulun.
3. Bir sayfada en az 2 baskı hatası olma olasılığını bulun.
:::

::: exercise exr:dl-binomial-indicators {level=2}
$X = I_1 + \cdots + I_n$, $n$ bağımsız denemedeki başarı sayısı olsun. Burada $I_i$, $i$'inci denemedeki başarının gösterge değişkenidir ve $\mathbb{P}(I_i = 1) = p$'dir.

1. @thm:linearity-expectation ile $\mathbb{E}[X] = np$ olduğunu ispatlayın.
2. $i \ne j$ için $\mathbb{E}[I_i I_j] = p^2$ ve $\mathbb{E}[I_i^2] = p$ olduğunu gösterin.
3. $X^2$'yi açın ve $\operatorname{Var}(X) = np(1-p)$ olduğunu ispatlayın. @thm:binomial-mean-variance teoreminin ispatıyla karşılaştırın.
:::

::: exercise exr:dl-memoryless-characterization {level=2}
$N$, değerleri $\{1, 2, 3, \ldots\}$ kümesinde olan ve $\mathbb{P}(N > 1) < 1$ koşulunu sağlayan bir rastgele değişken olsun. $N$'nin belleksiz olduğunu varsayın: $\mathbb{P}(N > m) > 0$ olan bütün $m, n \ge 0$ için $\mathbb{P}(N > m + n \mid N > m) = \mathbb{P}(N > n)$.

1. $q = \mathbb{P}(N > 1)$ olsun. Her $n \ge 0$ için $\mathbb{P}(N > n) = q^n$ olduğunu gösterin.
2. $N \sim \operatorname{Geom}(1 - q)$ olduğu sonucuna varın; $q = 0$ durumu $N = 1$ demektir.
3. Değerleri $\{0, 1, 2, \ldots\}$ kümesinde olan ve $\mathbb{P}(N = 0) > 0$ koşulunu sağlayan bir değişkenin, sabit 0 olmadıkça bu özelliğe sahip olamayacağını gösterin.
:::

::: exercise exr:dl-poisson-mode {level=2}
1. $X \sim \operatorname{Bin}(n, p)$ olsun. $\mathbb{P}(X = k) / \mathbb{P}(X = k - 1)$ oranını hesaplayın ve bunu kullanarak @prop:dl-binomial-mode önermesini yeniden ispatlayın.
2. $X \sim \operatorname{Poisson}(\lambda)$ olsun. Sabit bir $k \ge 1$ için $\mathbb{P}(X = k)$'yı en büyük yapan $\lambda$ değerini bulun.
3. Bir sayım $\operatorname{Poisson}(\lambda)$ dağılımına uyuyor ve 3 değerini gözlemliyoruz. Hangi $\lambda$ bu gözlemi en olası yapar?
:::

::: exercise exr:dl-geometric-variance {level=2}
$N \sim \operatorname{Geom}(p)$ olsun.

1. Geometrik seriyi iki kez türeterek $\mathbb{E}[N(N-1)]$ değerini bulun ve $\operatorname{Var}(N)$'yi çıkarın.
2. @exr:exp-tail-moments alıştırmasındaki $\mathbb{E}[N^2] = \sum_{n \ge 1} (2n - 1) \mathbb{P}(N \ge n)$ formülüyle $\mathbb{E}[N^2]$ değerini yeniden bulun.
3. Hangi $p$ değerleri için $N$'nin standart sapması ortalamasından büyüktür?
:::

::: exercise exr:dl-hypergeometric-symmetry {level=2}
1. $\operatorname{Hyp}(N, K, n)$ ve $\operatorname{Hyp}(N, n, K)$ dağılımlarının, binom katsayılarıyla yapılan bir hesapla aynı dağılım olduğunu gösterin.
2. Eşitliği hesap yapmadan açıklayın: $N$ topun $K$ tanesini kırmızıya boyayın ve $N$ topun $n$ tanesini çekilmiş diye işaretleyin.
3. @prop:dl-hypergeometric-mean-variance önermesindeki varyans formülünün $K$ ve $n$ bakımından simetrik olduğunu kontrol edin.
:::

::: exercise exr:dl-lean-poisson-limit {level=2 lean=true}
Mathlib, $n p_n \to r$ koşulunu sağlayan gerçek sayılar $p_n$ için Poisson limitini `ProbabilityTheory.tendsto_choose_mul_pow_of_tendsto_mul_atTop` teoremi olarak yazar. Bu teorem $k$'yı açık bir argüman olarak alır. İspatı tamamlayın ve ifadeyi @thm:poisson-limit ile karşılaştırın. Kitaptaki hangi hipotez eksik?

```lean
open Filter Topology ProbabilityTheory

example (p : ℕ → ℝ) (r : ℝ) (k : ℕ)
    (hr : Tendsto (fun n : ℕ => (n : ℝ) * p n) atTop (𝓝 r)) :
    Tendsto (fun n : ℕ => (n.choose k : ℝ) * p n ^ k * (1 - p n) ^ (n - k)) atTop
      (𝓝 (Real.exp (-r) * r ^ k / k.factorial)) := by
  sorry
```
:::

::: lean exr:dl-lean-poisson-limit
:::

::: exercise exr:dl-horsekick-compute {level=2 compute=true}
Bu alıştırma `examples/P1/horsekick` paketini kullanır.

1. `Deaths` tablosunda `Fit` ve `Expected` fonksiyonlarını çalıştırın ve @sec:dl-rare-events kısmındaki sayıları kontrol edin.
2. $0$, $1$, $2$ ve “3 ya da daha çok” hücreleri üzerinde $(\text{gözlenen} - \text{öngörülen})^2 / \text{öngörülen}$ toplamını hesaplayan bir fonksiyon yazın.
3. $\operatorname{Poisson}(0.61)$ dağılımından 200 kolordu-yılından oluşan 10 000 tablo simüle edin, her birine yeniden bir Poisson dağılımı uydurun ve toplamını hesaplayın. Toplamların hangi oranı gerçek verinin 0.32 değerine eşit ya da ondan büyüktür? Bu oran uyum hakkında ne söyler?
:::

::: exercise exr:dl-poisson-sum {level=3}
$X \sim \operatorname{Poisson}(\lambda)$ ve $Y \sim \operatorname{Poisson}(\mu)$ bağımsız olsun.

1. $X + Y \sim \operatorname{Poisson}(\lambda + \mu)$ olduğunu ispatlayın. $\mathbb{P}(X + Y = n) = \sum_{k=0}^{n} \mathbb{P}(X = k) \mathbb{P}(Y = n - k)$ eşitliğini ve binom teoremini kullanın.
2. $X + Y = n$ verildiğinde $X$'in koşullu dağılımının $\operatorname{Bin}\big(n, \frac{\lambda}{\lambda + \mu}\big)$ olduğunu gösterin.
3. Madde 1'i @sec:dl-rare-events kısmındaki dilim modeliyle açıklayın.
:::

::: exercise exr:dl-poisson-thinning {level=3}
Bir dükkâna bir günde giren müşteri sayısı $N$, $\operatorname{Poisson}(\lambda)$ dağılımına uyar. Her müşteri, diğerlerinden ve $N$'den bağımsız olarak $p$ olasılığıyla bir şey satın alır. $B$ alıcı sayısı, $L = N - B$ ise diğerlerinin sayısı olsun.

1. $\mathbb{P}(B = b, L = l) = \mathbb{P}(N = b + l) \binom{b + l}{b} p^b (1 - p)^l$ olduğunu gösterin.
2. $B \sim \operatorname{Poisson}(\lambda p)$, $L \sim \operatorname{Poisson}(\lambda (1 - p))$ olduğunu ve $B$ ile $L$'nin bağımsız olduğunu ispatlayın.
3. $B$ ve $L$'nin bağımsızlığının neden şaşırtıcı olduğunu açıklayın. $N$ sabit bir sayı olduğunda bu bağımsızlık geçerli mi?
:::

::: exercise exr:dl-matchbox {level=3 source=feller1968}
Bir adam her cebinde bir kutu olmak üzere iki kibrit kutusu taşır ve her kutuda başlangıçta $M$ kibrit vardır. Kibrite her ihtiyaç duyduğunda, geçmişten bağımsız olarak her biri için $\frac12$ olasılıkla rastgele bir cep seçer. Bir gün bir kutuyu alır ve boş olduğunu görür [@feller1968].

1. O anda diğer kutuda $r = 0, 1, \ldots, M$ için $u_r = \binom{2M - r}{M} 2^{-(2M - r)}$ olasılığıyla $r$ kibrit bulunduğunu gösterin. Bir cebin seçilmelerinin negatif binom dağılımını kullanın.
2. $M = 50$ için $u_0$ değerini hesaplayın.
3. $\sum_r u_r = 1$ olduğunu, toplamı hesaplamadan, $u_r$'lerin anlamından yararlanarak gösterin.
:::

::: exercise exr:dl-binomial-parity {level=3}
$X \sim \operatorname{Bin}(n, p)$ olsun.

1. $q = 1 - p$ için $(q + p)^n$ ve $(q - p)^n$ ifadelerini açın ve $\mathbb{P}(X \text{ çifttir}) = \frac12 \big(1 + (1 - 2p)^n\big)$ olduğunu ispatlayın.
2. Sabit bir $p \in (0, 1)$ için $n \to \infty$ iken limiti bulun. $p = 1$ için ne olur?
3. $X \sim \operatorname{Poisson}(\lambda)$ olsun. $\mathbb{P}(X \text{ çifttir})$ olasılığını aynı yolla bulun ve madde 1'deki limitle, $p = \lambda / n$ alarak karşılaştırın.
:::

::: exercise exr:dl-horse-kicks-corps {level=4 source=bortkiewicz1898}
Bortkiewicz 10 kolordunun 20 yıllık verilerini birleştirdi [@bortkiewicz1898]. Kolorduların riskleri farklı olsaydı, bir kolordu-yılının sayımı Poisson dağılımlarının bir karışımı olurdu.

1. $\Lambda$, $\lambda_1, \ldots, \lambda_m$ değerlerini $w_1, \ldots, w_m$ olasılıklarıyla alan rastgele bir hız olsun. $\Lambda = \lambda_j$ verildiğinde $X$, $\operatorname{Poisson}(\lambda_j)$ olsun. $\mathbb{E}[X] = \mathbb{E}[\Lambda]$ ve $\operatorname{Var}(X) = \mathbb{E}[\Lambda] + \operatorname{Var}(\Lambda)$ olduğunu gösterin.
2. Verinin örneklem ortalaması 0.61, örneklem varyansı 0.6079'dur. Madde 1, kolordular arasındaki risk yayılımı hakkında ne düşündürüyor?
3. Bortkiewicz'in kolorduya ve yıla göre tablosunu kitapta ya da sonraki bir çalışmada bulun. Her kolorduya bir Poisson dağılımı uydurun ve kolorduların farklı olup olmadığını tartışın. Tam bir cevap için bir istatistik dersindeki bir test gerekir; bu yüzden gerekçenizi ve sınırlarını yazın.
:::

## Konuşalım

- Çok nedenli ve seyrek bir olay olan at tekmesi ölümlerinin sayımının neden basit bir formülü izleyebildiğini bir arkadaşınıza açıklayın. Formülün bozulması için ne değişmeliydi?
- Bir arkadaşınızla tartışın: bir piyango tam olarak 3 doğru sayıya yaklaşık 57'de 1 olasılıkla ödül veriyor. 2 avroya satılan ve 3 doğru sayı için 10 avro ödeyen bir bilet iyi bir bahis midir? Başka neyi bilmeniz gerekir?
- Haberlerde seyrek olayların sayımlarını bulun: kazalar, goller, depremler ya da sunucu arızaları. Sayımların ortalamasını ve varyansını karşılaştırın ve bir Poisson dağılımının uyup uymayacağına karar verin.
- Olasılık bilmeyen birine, onuncu atışta ilk altının gelme şansının neden önceki dokuz başarısız atışa bağlı olmadığını ve birçok oyuncunun neden bağlı olduğuna inandığını açıklayın.
- Küçük proje: bir kitabın 50 sayfasındaki baskı hatalarını ya da nadir bir sözcüğün kullanımlarını sayın. Bir Poisson dağılımı uydurun ve gözlenen sayımları bir tabloda tahmin edilen sayımlarla karşılaştırın.
