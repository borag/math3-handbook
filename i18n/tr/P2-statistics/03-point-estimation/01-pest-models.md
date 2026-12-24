---
title: İstatistiksel modeller
source: content/P2-statistics/03-point-estimation/01-pest-models.md
source_hash: "e7b1ea31"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Minh, küçük bir gölde kaç balık yaşadığını öğrenmek istiyor. Balıkları sayamaz ama bir kısmını yakalayabilir. $M = 50$ balık yakalıyor, her birine bir etiket takıyor ve onları bırakıyor. Bir hafta sonra $n = 40$ balık yakalıyor ve bunların $k = 8$ tanesinde etiket var. Etiketli balıklar gölün $\frac{50}{N}$ oranındaki kısmıdır; burada $N$, balıkların bilinmeyen sayısıdır. İkinci yakalamada bu oran $\frac{8}{40}$'tır. İki oran eşitse $N = \frac{40 \cdot 50}{8} = 250$ olur.

Bu akıl yürütme bir modeli gizler. İkinci yakalamanın gölden alınmış rastgele bir örneklem olduğunu, yani 40 balıktan oluşan her kümenin aynı şansa sahip olduğunu varsayar. O zaman yakalamadaki etiketli balıkların $K$ sayısı hipergeometrik dağılıma (@def:hypergeometric) sahiptir:
$$ P_N(K = k) = \frac{\binom{M}{k} \binom{N - M}{n - k}}{\binom{N}{n}} , \qquad E_N K = \frac{nM}{N} $$
Bu, @prop:dl-hypergeometric-mean-variance gereğince böyledir. Dağılım bilinmeyen $N$'ye bağlıdır. Veri $N$ hakkında bir şey söyler, çünkü $N$'nin farklı değerleri $k = 8$ değerini az ya da çok olası yapar. $\hat N = \frac{nM}{k}$ kestirimi, $E_N K = k$ denklemini çözer. @fig:pest-capture içindeki resim sorunun iki yüzünü gösterir: bir $N$ değeri için $K$'nin dağılımını ve her $N$ için gözlenen $k = 8$ değerinin olasılığını.

::: figure fig:pest-capture {fig=p2-pest-capture width=1}
$M = 50$ etiketli balık ve $n = 40$ balıklık ikinci yakalamayla yakalama modeli. (a) $N = 250$ olduğunda yakalamadaki etiketli balık sayısı $K$'nin hipergeometrik dağılımı, ortalaması 8. (b) Gözlenen sayının $P_N(K = 8)$ olasılığı, $N$'nin fonksiyonu olarak. En büyük değerini, birbirine eşit çıktığı $N = 249$ ve $N = 250$ noktalarında alır ve büyük $N$ için yavaşça azalır.
:::

## Modeller ve parametreler

Balık problemi, bu kitaptaki her problemle aynı biçimdedir. Veri, rastgele bir nesnenin bir değeridir. Bu nesnenin dağılımı bilinmez ama bilinen bir aileye ait olduğunu varsayarız.

::: definition def:pest-model (İstatistiksel model)
$X$, $\mathcal{X}$ kümesinde, yani örnek uzayda değer alan rastgele bir nesne olsun. $X$ için bir **istatistiksel model** (statistical model), $\mathcal{X}$ üzerindeki dağılımların $\{P_\theta : \theta \in \Theta\}$ ailesidir. $\theta$ indisi parametredir, $\Theta$ kümesi de parametre uzayıdır. $\Theta$, bir $k$ için $\mathbb{R}^k$'nin bir alt kümesi olduğunda model parametriktir. $X$'in, $\theta$'nın bilinmeyen bir değeri, yani gerçek değer için $P_\theta$ dağılımına sahip olduğunu varsayarız.
:::

::: lean def:pest-model
:::

$X$, $P_\theta$ dağılımına sahip olduğunda bir olasılığı $P_\theta(X \in B)$ ile, ortalamayı ve varyansı da $E_\theta$ ve $\operatorname{Var}_\theta$ ile yazarız. Alt indis, bu sayıların her birinin $\theta$'nın bir fonksiyonu olduğunu hatırlatır.

::: example ex:pest-models-list
Bu modeller bölümde birçok kez geri gelir.

1. Normal model. $X = (X_1, \dots, X_n)$ ve $X_i$'ler $\mathcal{N}(\mu, \sigma^2)$ dağılımıyla (@def:normal-law) bağımsızdır. Parametre $\theta = (\mu, \sigma^2)$ ve $\Theta = \mathbb{R} \times (0, \infty)$'dur.
2. Bernoulli modeli. $X_i$'ler $\operatorname{Bernoulli}(p)$ dağılımıyla (@def:bernoulli) bağımsızdır ve $\Theta = [0, 1]$'dir. Ayşe'nin madenî parası, $n = 10$ ile bu modeldir.
3. Poisson ve üstel modeller. $X_i$'ler $\operatorname{Poisson}(\lambda)$ dağılımıyla (@def:poisson) ya da $\lambda$ hızlı üstel dağılımla (@def:exponential-law) bağımsızdır. İkisinde de $\Theta = (0, \infty)$'dur.
4. Düzgün model. $X_i$'ler bağımsızdır ve $(0, \theta)$ üzerinde düzgündür (@def:uniform-law), $\Theta = (0, \infty)$'dur.
5. Seri numarası modeli. Bir fabrika makinelerine $1, 2, \dots, N$ numaralarını veriyor. Geri koymadan, rastgele seçilmiş $n$ numara görüyoruz. Parametre $N$'dir ve $\Theta = \{n, n + 1, \dots\}$'dir.
6. Yakalama modeli. Veri, yukarıdaki hipergeometrik dağılıma sahip $K$ sayısıdır. $M$ ve $n$ bilinir, parametre $N \ge \max(M, n)$'dir.
:::

İlk dört modelde veri bir [[iid-sample|b.a.d. örneklem]]dir (@def:desc-iid-sample): hepsi aynı dağılıma sahip bağımsız rastgele değişkenler $X_1, \dots, X_n$. Bölümün çoğu bu tür örneklemlerle çalışır. Gözlemlerin bu aynı dağılımının bir yoğunluğu ya da kütle fonksiyonu $f(x; \theta)$ olduğunda, $X = (X_1, \dots, X_n)$ örnekleminin ortak yoğunluğu ya da kütle fonksiyonu şudur:
$$ f(x_1, \dots, x_n; \theta) = \prod_{i=1}^n f(x_i; \theta) , $$
Bunun nedeni gözlemlerin bağımsız olmasıdır. Seri numarası ve yakalama modellerinde gözlemler bağımsız değildir, çünkü her balık ya da makine yalnızca bir kez görülebilir.

Çoğu zaman $\theta$'nın kendisini değil, $\theta$'ya bağlı bir sayıyı isteriz. Normal modelde standart sapma $\sigma$'yı ya da $P_\theta(X_1 > 0) = \Phi(\mu/\sigma)$ olasılığını isteyebiliriz. Genel olarak, bilinen bir $g$ fonksiyonu için $g(\theta)$'yı isteriz.

## Tanımlanabilir modeller

Bir modelde aynı dağılımı veren iki parametre değeri olabilir. O zaman ne kadar veri toplansa da bu ikisi ayırt edilemez.

::: definition def:pest-identifiable (Tanımlanabilir model)
$\{P_\theta : \theta \in \Theta\}$ modeli, $\theta \mapsto P_\theta$ dönüşümü birebir olduğunda **tanımlanabilir** (identifiable) modeldir: $\theta \ne \theta'$ ise $P_\theta \ne P_{\theta'}$ olur, yani bir $B$ olayı için $P_\theta(X \in B) \ne P_{\theta'}(X \in B)$ olur.
:::

::: lean def:pest-identifiable
:::

@ex:pest-models-list içindeki altı modelin hepsi tanımlanabilir. Normal model için $\mathcal{N}(\mu, \sigma^2)$ dağılımının ortalaması $\mu$, varyansı $\sigma^2$'dir. Bu yüzden iki farklı çift, momentleri farklı iki dağılım verir. Yakalama modeli için $K$'nin ortalaması $\frac{nM}{N}$, $N$ ile değişir.

::: example ex:pest-mixture-labels
Tom iki türden balıkların uzunluklarını ölçüyor. Balıkların $\lambda$ oranındaki kısmı birinci türdendir ve uzunlukları $\mathcal{N}(\mu, 1)$ dağılımına uyar. Geri kalanların uzunlukları $\mathcal{N}(\nu, 1)$ dağılımına uyar. Bir uzunluğun yoğunluğu şudur:
$$ f(x; \lambda, \mu, \nu) = \lambda \varphi(x - \mu) + (1 - \lambda) \varphi(x - \nu) , $$
Burada $\varphi$, standart normal yoğunluktur. $(\lambda, \mu, \nu)$ parametresi ile $(1 - \lambda, \nu, \mu)$ parametresi aynı yoğunluğu verir: yalnızca iki türün adlarının yerini değiştirmiş oluruz. Bu yüzden $\Theta = (0, 1) \times \mathbb{R}^2$ olan model tanımlanabilir değildir. Bunu daha küçük bir parametre uzayıyla, örneğin $\mu < \nu$ koşuluyla onarabiliriz. Bu koşulla model tanımlanabilirdir ama ispat için ortalama ve varyanstan fazlası gerekir. @sec:pest-moments kısmında bu modelin erken bir uydurmasıyla karşılaşacağız.
:::

$P_\theta = P_{\theta'}$ ise her istatistik $\theta$ altında ve $\theta'$ altında aynı dağılıma sahiptir. Bu yüzden hiçbir kestirici bu ikisini ayıramaz (@sec:pest-consistency).

## Yakalama modeline yeniden bakış

Balıklara dönelim. Gözlenen $k$ sayısı hangi $N$ için en olasıdır? $N$ ve $N - 1$ için olasılıkları karşılaştırın. Binom katsayıları şunu verir:
$$ \frac{P_N(K = k)}{P_{N-1}(K = k)} = \frac{\binom{N-M}{n-k}}{\binom{N-1-M}{n-k}} \cdot \frac{\binom{N-1}{n}}{\binom{N}{n}} = \frac{(N - M)(N - n)}{N (N - M - n + k)} . $$
$N^2$, $-NM$ ve $-Nn$ terimleri sadeleştikten sonra oran ancak ve ancak $N \le \frac{nM}{k}$ ise en az 1'dir. Demek ki olasılık, $\frac{nM}{k}$ sayısının tam kısmında en büyüktür. Minh'in sayılarıyla $\frac{nM}{k} = 250$'dir ve @fig:pest-capture içindeki (b) resmi 249 ile 250'deki eşitliği gösterir.

Demek ki “ortalamayı eşleştir” ve “veriyi en olası yap” gibi iki farklı fikir burada aynı cevabı verir. Bölüm 4 ikinci fikri genel olarak inceler. Bu bölüm başka bir soru sorar: $\hat N = \frac{nM}{K}$ gibi bir kuralımız olduğunda bu kural ne kadar iyidir?

::: pitfall pit:pest-model-assumption (Model yanlış olabilir)
Bir kestirici hakkındaki her sonuç model altında geçerlidir. Balık probleminde etiketli balıklar ağdan kaçmayı öğrenebilir, iki yakalama arasında balıklar ölebilir ya da doğabilir, ikinci yakalama yalnızca bir koydan gelebilir. O zaman $K$ hipergeometrik dağılıma sahip olmaz ve büyük yakalamalarla bile $\frac{nM}{K}$, $N$'den çok uzak olabilir. Bu bölümdeki hiçbir formül bu kusurları ortaya çıkarmaz. Modeli, problemin bilgisiyle ve mümkünse veriyle kontrol edin.
:::

::: check chk:pest-models
1. Bir madenî paranın 20 atışındaki tura sayısı için bir istatistiksel model yazın. $\mathcal{X}$, $\theta$ ve $\Theta$ nedir?
2. $\{\mathcal{N}(\theta^2, 1) : \theta \in \mathbb{R}\}$ modeli tanımlanabilir mi? $\theta \in [0, \infty)$ için ne olur?
3. $M = 30$, $n = 20$ ve $k = 7$ olan yakalama modelinde $k$'yi en olası yapan $N$ değerini bulun.
:::
