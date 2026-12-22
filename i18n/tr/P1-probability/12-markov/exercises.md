---
title: Alıştırmalar
source: content/P1-probability/12-markov/exercises.md
source_hash: "24d9e1d1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:markov-weather-paths {level=1}
@ex:markov-weather örneğindeki hava durumu zincirinde bugün güneşli.

1. Sonraki üç günün bulutlu, bulutlu, yağmurlu olma olasılığını bulun.
2. @ex:markov-weather-two örneğindeki $P^2$ satırından yararlanarak üç gün sonra yağmur yağma olasılığını, yani $P^3(0, 2)$ değerini bulun.
3. Sonraki üç günün hiçbirinde yağmur yağmama olasılığını bulun.
:::

::: exercise exr:markov-two-state {level=1}
$\{0, 1\}$ üzerindeki bir zincirde $P(0, 1) = a$ ve $P(1, 0) = b$ olsun, $0 < a + b < 2$.

1. $P^n(0, 0) = \frac{b}{a + b} + \frac{a}{a + b} (1 - a - b)^n$ eşitliğini tümevarımla ispatlayın.
2. Durağan dağılımı ve $P^n(0, 0)$ değerinin limitini bulun.
3. $a = b = 1$ için ne olur?
:::

::: exercise exr:markov-doubly-stochastic {level=1}
Sonlu bir $S$ kümesi üzerindeki bir geçiş matrisinin sütunları da 1'e toplanıyorsa bu matrise çift stokastik denir. $S$ üzerindeki düzgün dağılımın bu matris için durağan olduğunu gösterin. Bir deste kâğıt, kâğıtların bir permütasyonunu rastgele seçen bir kuralla karılıyor ve her karışta aynı dağılım kullanılıyor. Destenin $52!$ sıralaması üzerindeki düzgün dağılımın neden durağan olduğunu açıklayın.
:::

::: exercise exr:markov-classes-find {level=1}
$\{1, 2, 3, 4, 5, 6\}$ üzerindeki bir zincirin okları $1 \to 2$, $2 \to 1$, $2 \to 3$, $3 \to 4$, $4 \to 5$, $5 \to 3$, $5 \to 6$ ve $6 \to 6$'dır. Her okun olasılığı pozitiftir ve başka ok yoktur. Haberleşen sınıfları bulun, hangilerinin kapalı olduğunu söyleyin ve her durumun periyodunu bulun.
:::

::: exercise exr:markov-roulette {level=1}
Bir kumarbaz rulette kırmızıya bir birim yatırıyor ve $p = \frac{18}{37}$ olasılıkla kazanıyor. 10 birimle başlıyor ve 0'a ya da 20'ye ulaşınca duruyor. @prop:gamblers-ruin ile iflas olasılığını ve ortalama bahis sayısını bulun. Adil bir oyunla karşılaştırın.
:::

::: exercise exr:markov-function {level=2}
$(X_n)$, $\{1, 2, 3\}$ üzerinde $1 \to 2 \to 3 \to 1$ biçiminde 1 olasılıkla hareket eden ve düzgün dağılımla başlayan zincir olsun. $f(1) = f(2) = a$ ve $f(3) = b$ olmak üzere $Y_n = f(X_n)$ olsun. $(Y_n)$'nin bir Markov zinciri olmadığını gösterin: $\mathbb{P}(Y_2 = a \mid Y_1 = a, Y_0 = a)$ ile $\mathbb{P}(Y_2 = a \mid Y_1 = a, Y_0 = b)$ değerlerini karşılaştırın.
:::

::: exercise exr:markov-patterns {level=2}
Hilesiz bir madenî para atın.

1. Tura, yazı örüntüsü görünene kadar ortalama atış sayısının 4 olduğunu birinci adım analizi ile gösterin.
2. Üst üste üç tura gelene kadar ortalama atış sayısını bulun.
3. TT ve TY örüntülerinin her ardışık atış çiftinde olasılığı aynıdır: $\frac14$. TT'nin ortalamada neden daha uzun sürdüğünü sözlerle açıklayın.
:::

::: exercise exr:markov-reflecting-walk {level=2}
$\{0, 1, \dots, N\}$ üzerindeki bir yürüyüş 0'dan 1'e 1 olasılıkla, $0 < i < N$ için $i$'den $i \pm 1$'e ise $\frac12$'şer olasılıkla gider. $k_i$, $i$'den $N$'ye ulaşmanın ortalama süresi olsun. Birinci adım denklemlerini yazın ve $k_i = N^2 - i^2$ olduğunu gösterin. Demek ki 0'dan başlayan bir yürüyüş $N$ uzaklığına ulaşmak için ortalamada $N^2$ adım ister.
:::

::: exercise exr:markov-period-gcd {level=2}
Bir $i$ durumu, geçiş çizgesinde uzunlukları 3 ve 5 olan iki döngü üzerinde yer alıyor. Zincirin $i$'ye dönmek için, bu döngüleri bir sırayla dolaşmaktan başka yolu yok. $i$'nin periyodunu bulun. $R(i)$ kümesini ve her $n \ge N$ için $n \in R(i)$ olacak en küçük $N$'yi bulun. @exr:markov-large-returns alıştırmasındaki $q^2$ sınırıyla karşılaştırın.
:::

::: exercise exr:markov-biased-walk {level=2}
$(X_n)$, $\mathbb{Z}$ üzerinde $P(i, i + 1) = p$ ve $P(i, i - 1) = q = 1 - p$ olan yürüyüş olsun, $p \ne \frac12$.

1. $P^{2n}(0, 0) = \binom{2n}{n} (pq)^n \le (4pq)^n$ olduğunu ve $4pq < 1$ olduğunu gösterin.
2. @thm:recurrence-criterion ile yürüyüşün geçici olduğu sonucuna varın.
3. Sonucu güçlü büyük sayılar yasası ile açıklayın.
:::

::: exercise exr:markov-king {level=2}
Boş bir satranç tahtasında bir şah, her adımda yasal hamleleri arasından düzgün olarak seçilen bir kareye gidiyor. Köşedeki şahın 3, kenardaki şahın 5, tahtanın içindeki şahın 8 hamlesi var. Durağan dağılımı ve köşeden başlayan şahın köşeye dönmesi için gereken ortalama hamle sayısını bulun.
:::

::: exercise exr:markov-restart {level=2}
@prop:markov-restart önermesini ispatlayın. $A$'yı, $i_m = i$ olan $\{X_0 = i_0, \dots, X_m = i_m\}$ olaylarının ayrık birleşimi olarak yazın ve @eq:markov-path eşitliğini bu yollar üzerinden toplayın.
:::

::: exercise exr:markov-large-returns {level=2}
@lem:markov-aperiodic-power lemmasını ispatlayın. Önce @thm:bezout ve $r$ üzerinden tümevarımla 1'i, $A$'nın sonlu sayıda elemanının $c_1 a_1 + \dots + c_r a_r$ biçiminde tam sayı katsayılı bir doğrusal bileşimi olarak yazın. Sonra pozitif ve negatif terimleri $p - q = 1$ olacak şekilde $p$ ve $q$ içinde toplayın ve her $n \ge q^2$ sayısını $p$ ile $q$'nun kopyalarının toplamı olarak yazın.
:::

::: exercise exr:markov-mean-time-eq {level=2}
@thm:first-step-analysis teoreminin 2. maddesini ispatlayın. $k_i = \sum_{m \ge 1} \mathbb{P}_i(H_A \ge m)$ eşitliğinden (@prop:tail-formula) başlayın ve en küçüklüğü göstermek için 1. maddenin ispatındaki tümevarımı izleyin.
:::

::: exercise exr:markov-central-binomial {level=2}
@lem:markov-central-binomial lemmasını ispatlayın. $a_n = \prod_{k=1}^{n} \frac{2k - 1}{2k}$ olduğunu gösterin ve her çarpanın karesini $\frac{2k - 1}{2k + 1}$ ve $\frac{k - 1}{k}$ ile karşılaştırın.
:::

::: exercise exr:markov-geometric-tail {level=2}
@lem:markov-geometric-tail lemmasını ispatlayın. $P^{m_i}(i, k) > 0$ olacak şekilde $m_i$ seçin, $m$ en büyük $m_i$, $\varepsilon$ en küçük $P^{m_i}(i, k)$ olsun ve $\mathbb{P}_i(H_k > tm)$ için sınırı @prop:markov-restart ile $t$ üzerinden tümevarımla ispatlayın. Sonra kuyruk formülünü ve birinci adım analizini kullanın.
:::

::: exercise exr:markov-tv-formula {level=2}
@prop:markov-tv-formula önermesini ispatlayın. Bir $B$ olayı için $\mu(B) - \nu(B)$ ifadesini, $B \cap B^*$ üzerindeki $\mu(i) - \nu(i)$ toplamıyla karşılaştırın ve iki dağılımın da toplam kütlesinin 1 olduğunu kullanın.
:::

::: exercise exr:markov-lean {level=2 lean=true}
Mathlib'de `Matrix.rowStochastic R n`, elemanları negatif olmayan ve satırları 1'e toplanan kare matrislerin kümesidir. Bunlar, sonlu bir küme üzerinde @def:transition-matrix tanımındaki geçiş matrisleridir. Bu küme, matris çarpımı altında matrislerin bir alt monoididir. İspatları tamamlayın.

```lean
open Matrix

example {n : Type*} [Fintype n] [DecidableEq n] (P Q : Matrix n n ℝ)
    (hP : P ∈ rowStochastic ℝ n) (hQ : Q ∈ rowStochastic ℝ n) :
    P * Q ∈ rowStochastic ℝ n := by
  sorry

example {n : Type*} [Fintype n] [DecidableEq n] (P : Matrix n n ℝ)
    (hP : P ∈ rowStochastic ℝ n) (k : ℕ) :
    P ^ k ∈ rowStochastic ℝ n := by
  sorry
```

Sonra ikinci örneğin bölümün hangi önermesini ifade ettiğini ve birinci örneğin neden onun tümevarım adımı olduğunu açıklayın.
:::

::: lean exr:markov-lean
:::

::: exercise exr:markov-pagerank-compute {level=2 compute=true}
`examples/P1/markov` içindeki `Google` ve `PowerIteration` fonksiyonlarını, @ex:markov-pagerank örneğindeki web üzerinde $d = 0.5$, $0.85$ ve $0.99$ sönümleme değerleriyle ve $10^{-12}$ toleransıyla kullanın. Her $d$ için PageRank'i ve adım sayısını yazın. $d$ büyüdükçe 3, 4 ve 5 numaralı sayfaların PageRank değerleri nasıl değişir ve neden?
:::

::: exercise exr:markov-return-compute {level=2 compute=true}
`examples/P1/markov` içindeki `ReturnFraction` fonksiyonunu kullanarak $\mathbb{Z}^d$ üzerindeki basit rastgele yürüyüşün $10^4$ adım içinde 0'a dönme olasılığını $d = 1, 2, 3$ için $10^4$ yürüyüşle kestirin. 1, 1 ve $0.3405$ dönme olasılıklarıyla karşılaştırın. $d = 1$ için, hiç dönmeyen yürüyüşlerin oranını $a_{5000} = \binom{10000}{5000} 2^{-10000}$ ile karşılaştırın.
:::

::: exercise exr:markov-excursions {level=3}
$(X_n)$, $k$'dan başlayan kalıcı ve indirgenemez bir zincir olsun ve $\tau_1 < \tau_2 < \cdots$, zincirin $k$'yı ziyaret ettiği $n \ge 1$ anları olsun. $L_1 = \tau_1$ ve $r \ge 2$ için $L_r = \tau_r - \tau_{r-1}$ olsun. @prop:markov-restart yardımıyla, her $l_1, \dots, l_r$ pozitif tam sayıları için şu eşitliği gösterin:
$$ \mathbb{P}_k(L_1 = l_1, \dots, L_r = l_r) = \prod_{s=1}^{r} \mathbb{P}_k(T_k = l_s) . $$
Demek ki gezinti uzunlukları bağımsızdır ve her birinin dağılımı $T_k$'nın dağılımıdır. @thm:markov-ergodic teoreminin ispatının size bıraktığı adım budur.
:::

::: exercise exr:markov-coupling-glue {level=3}
@thm:markov-convergence teoreminin ispatında $n < T$ için $Z_n = Y_n$ ve $n \ge T$ için $Z_n = X_n$ olsun.

1. $(Z_n)$'nin geçiş matrisi $P$ ve başlangıç dağılımı $\nu$ olan bir Markov zinciri olduğunu gösterin. İpucu: ikilinin $n$ anına kadarki geçmişi verildiğinde, $T \le n$ olsun ya da olmasın, $Z$'nin sonraki durumunun dağılımı $P(Z_n, \cdot)$'dir.
2. @lem:coupling-inequality lemmasından $d_{TV}(\mu P^n, \nu P^n) \le \mathbb{P}(T > n)$ sonucunu çıkarın.
:::

::: exercise exr:markov-pagerank-rate {level=3}
$G$, $m$ sayfa üzerinde $d$ sönümlemeli PageRank matrisi olsun. $G = (1 - d) U + d Q$ yazın. Burada $U$'nun her satırı düzgün dağılımdır ve $Q$, yalnızca bağlantıları izleyen gezginin matrisidir. Bağlantısı olmayan bir sayfa için $Q$'nun satırı düzgündür.

1. Herhangi iki $\mu$ ve $\nu$ dağılımı için $\mu U = \nu U$ olduğunu, dolayısıyla $\mu G - \nu G = d (\mu - \nu) Q$ olduğunu gösterin.
2. Her $Q$ geçiş matrisi için $\sum_j |(\mu - \nu) Q (j)| \le \sum_i |\mu(i) - \nu(i)|$ olduğunu gösterin.
3. $\pi$ PageRank olmak üzere $d_{TV}(\mu G^n, \pi) \le d^n$ sonucunu çıkarın.
:::

::: exercise exr:markov-tree-reversible {level=3}
$P$, sonlu bir küme üzerinde indirgenemez bir geçiş matrisi olsun ve $P(i, j) > 0$ olması ile $P(j, i) > 0$ olması denk olsun. Böyle her $i \ne j$ çifti için bir $ij$ ayrıtı bulunan çizgenin bir ağaç olduğunu varsayın. Zincirin tersinir olduğunu gösterin. İpucu: bir $r$ kökü seçin, $\pi(r) = 1$ alın ve $\pi$'yi, $r$'den her köşeye giden tek yol boyunca @eq:markov-detailed-balance ile tanımlayın. Sonra normalleştirin.
:::

::: exercise exr:markov-polya-three {level=4 source=polya1921}
Bu alıştırma, @thm:polya-recurrence teoreminin ispatını $d = 3$ için tamamlar. $Q_n$, $i + j + k = n$ olan tüm $\frac{n!}{i! \, j! \, k!} 3^{-n}$ sayılarının en büyüğü olsun.

1. En büyük değerin $i$, $j$, $k$ en çok 1 farkla birbirinden ayrıldığında alındığını gösterin. İpucu: $i \ge j + 2$ ise $(i, j, k)$ ve $(i - 1, j + 1, k)$ için terimleri karşılaştırın.
2. Stirling formülünü (@thm:stirling) kullanarak bir $c$ sabiti ve her $n \ge 1$ için $Q_n \le \frac{c}{n}$ olduğunu gösterin.
3. $\mathbb{Z}^3$ üzerindeki yürüyüş için $\sum_n P^{2n}(0, 0) < \infty$ sonucuna varın.
4. Pólya ayrıca her $d \ge 3$ için $\mathbb{Z}^d$ üzerindeki yürüyüşün geçici olduğunu ispatladı. Argümanı $\mathbb{Z}^4$'e uyarlayın.
:::

## Konuşalım

1. Bir masa oyununda bir pul, zar atışıyla ilerliyor. Pulun konumu bir Markov zinciri midir? Oynanan kâğıtların geri konmadığı bir kâğıt oyunu için ne dersiniz?
2. Hava durumu zinciri tersinir değildir. Gerçek hava tersinir midir? Geriye doğru oynatılan bir gökyüzü filmi neye benzerdi?
3. PageRank, önemli sayfaların bağlantı verdiği bir sayfanın önemli olduğunu söyler. Bu tanım döngüsel midir? Durağan dağılım bunu nasıl çözer?
4. Zengin bir kumarhaneye karşı adil bir oyun oynayan kumarbaz 1 olasılıkla iflas eder, ama servetinin ortalaması başlangıç değerinde kalır. İkisi birden nasıl doğru olabilir?
