---
title: "Yanlılık ve varyans"
source: content/C5-data-analysis/06-model-selection/02-msel-bias-variance.md
source_hash: "8a57257a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sabit bir noktada test hatası üç parçaya ayrılır: hiçbir uyumun gideremeyeceği gürültü, uyumun yanlılığının karesi ve uyumun varyansı. Bu kısım bu ayrılmayı ispatlar ve parçaları, gerçeği bildiğimiz simüle veriler üzerinde hesaplar.

## Bir noktadaki ayrışım

$Y = f(x) + \varepsilon$ olsun; burada $f$ gerçek regresyon fonksiyonudur ve $\varepsilon$ gürültüsünün beklenen değeri 0, varyansı $\sigma^2$'dir. Sabit bir $x_0$ noktasındaki $\hat f(x_0)$ uyum değeri rastgeledir, çünkü eğitim verisi rastgeledir.

::: theorem thm:msel-bias-variance (Yanlılık-varyans ayrışımı)
$Y^0 = f(x_0) + \varepsilon^0$, $x_0$'da yeni bir yanıt olsun; burada $\varepsilon^0$'ın beklenen değeri 0, varyansı $\sigma^2$'dir ve $\varepsilon^0$ eğitim verisinden bağımsızdır. Ayrıca $E \hat f(x_0)^2 < \infty$ olsun. O zaman
$$ E\big(Y^0 - \hat f(x_0)\big)^2 = \sigma^2 + \big(f(x_0) - E \hat f(x_0)\big)^2 + \operatorname{Var} \hat f(x_0) . $$ {#eq:msel-bias-variance}
:::

::: proof
$c = \hat f(x_0)$ ve $m = f(x_0)$ alın. Bütün gerçek sayılar için
$$ (y - c)^2 = (y - m)^2 + 2(y - m)(m - c) + (m - c)^2 . $$
$y = Y^0$ ile $y - m = \varepsilon^0$ olur. $(y - m)^2$'nin beklenen değeri $\sigma^2$'dir. $m - c$ çarpanı yalnızca eğitim verisine bağlıdır, dolayısıyla $\varepsilon^0$'dan bağımsızdır ve ortadaki terimin beklenen değeri $2\,E\varepsilon^0\,E(m - c) = 0$'dır. Son terimin beklenen değeri, $m$'nin bir kestiricisi olarak $c$'nin hata kareler ortalamasıdır. @thm:pest-bias-variance gereğince bu, $\operatorname{Var} c + (m - E c)^2$'dir.
:::

::: lean thm:msel-bias-variance
:::

Üç terim farklı davranır. $\sigma^2$ gürültüsü uyuma bağlı değildir. Yanlılığın karesi $\big(f(x_0) - E\hat f(x_0)\big)^2$, ortalama uyumun gerçek değerden ne kadar uzak olduğunu ölçer ve model büyüdükçe genellikle düşer. Varyans, uyumun bir eğitim kümesinden ötekine ne kadar oynadığını ölçer ve model büyüdükçe genellikle yükselir. @eq:msel-bias-variance ile verilen **yanlılık-varyans ayrışımı** (bias-variance decomposition), $x_0$ noktaları üzerinden ortalaması alındığında, beklenen test hatasının son iki terimin toplamının en küçük olduğu yerde en küçük olduğunu söyler.

## Doğrusal düzleştiriciler

Birçok uyum yanıtlara göre doğrusaldır. $x_1, \dots, x_n$ tasarımı sabit olsun ve bağımsız gürültüyle $y_i = f(x_i) + \varepsilon_i$ olsun. Tasarıma ve $x_0$'a bağlı olan, ama $y$'ye bağlı olmayan bir $s(x_0)$ vektörü için $\hat f(x_0) = s(x_0)^{\mathsf T} y$ ise, uyum bir doğrusal düzleştiricidir. O zaman $\mathbf f = (f(x_1), \dots, f(x_n))$ ile
$$ E \hat f(x_0) = s(x_0)^{\mathsf T} \mathbf f , \qquad \operatorname{Var} \hat f(x_0) = \sigma^2 \lVert s(x_0) \rVert^2 . $$ {#eq:msel-smoother-bv}
Bir taban üzerinde en küçük kareler doğrusal bir düzleştiricidir. $X$'in satırları $b(x_i)^{\mathsf T}$ ve rankı $p$ ise $s(x_0)^{\mathsf T} = b(x_0)^{\mathsf T} (X^{\mathsf T} X)^{-1} X^{\mathsf T}$'dir. Ridge regresyonu $X^{\mathsf T} X$ yerine $X^{\mathsf T} X + \lambda I$ koyar. Demek ki @eq:msel-smoother-bv iki terimi de simülasyon olmadan, kapalı biçimde verir.

## Gerçeği bilinen simüle veriler

$f(x) = e^x \cos 4x$ ve $\sigma = 0.5$ alın. 50 tasarım noktası $x_i = 2u_i - 1$'dir; burada $u_1, \dots, u_{50}$, 2 tohumuyla SplitMix64'ten gelen düzgün dağılımlı sayılardır. Yanlılığın karesinin ve varyansın ortalamasını $[-1, 1]$'in eşit aralıklı 201 noktası üzerinden alırız. @fig:msel-bias-variance sonucu 0 ile 12 arası dereceli polinomlar için gösterir.

::: figure fig:msel-bias-variance {fig=c5-msel-bias-variance width=1}
$f(x) = e^x \cos 4x$ ve $\sigma = 0.5$ ile simüle veriler, 2 tohumundan 50 nokta. Solda: simüle edilmiş bir yanıt (tohum 3), gerçek (kesikli) ve 5 dereceli uyum. Sağda: 0 ile 12 arası dereceler için yanlılığın karesi, varyans ve toplamları; $[-1, 1]$'in 201 noktası üzerinden ortalama, logaritmik ölçekte. Toplam 5. derecede en küçüktür.
:::

0\. derecede yanlılığın karesi 1.02, varyans 0.005'tir. 5. derecede yanlılığın karesi 0.0019, varyans 0.038'dir ve bunların 0.040 olan toplamı en küçüktür. 12. derecede varyans 0.399'dur. $d$ derecesinin 50 tasarım noktası üzerinden ortalama varyansı, aşağıdaki soruların ikincisinin gösterdiği gibi, tam olarak $\sigma^2 (d + 1)/50$'dir. $d \ge 1$ için ızgara daha çoğunu verir, çünkü $[-1, 1]$'in uçlarına ulaşır; orada noktalar seyrektir ve polinomlar savrulur.

Sabiti cezalandırılmayan ridge regresyonu, $1, x, \dots, x^{12}$ kuvvetleri üzerinde aynı ödünleşimi sürekli bir ağırlıkla yapar. $\lambda = 0$'da 12 dereceli uyumdur. $k = -40, \dots, 12$ olmak üzere $\lambda = 10^{k/4}$ değerleri arasında toplam $\lambda = 0.01$'de en küçüktür; orada yanlılığın karesi 0.0053, varyans 0.051, toplam 0.057'dir. $\lambda = 1$'de yanlılığın karesi 0.17, varyans 0.022'dir.

## En yakın komşular

$k \le n$ olmak üzere k-en yakın komşu regresyonu $x_0$'da, $x_0$'a en yakın $k$ tasarım noktasındaki yanıtların ortalamasını öngörür. Bu noktaların kümesine $N_k(x_0)$ deyin ve eşitlikleri satırların sırasıyla bozun. $k$ büyüklüğü derecenin rolünü ters sırayla oynar: küçük bir $k$ esnek bir uyum verir.

::: proposition prop:msel-knn-bias-variance (En yakın komşuların yanlılığı ve varyansı)
Sabit bir tasarım ve varyansı $\sigma^2$ olan bağımsız gürültü için, $x_0$'daki k-en yakın komşu uyumu şunları sağlar:
$$ E\hat f(x_0) - f(x_0) = \frac{1}{k} \sum_{j \in N_k(x_0)} f(x_j) - f(x_0) , \qquad \operatorname{Var} \hat f(x_0) = \frac{\sigma^2}{k} . $$
:::

::: proof
$N_k(x_0)$ kümesi yalnızca tasarıma bağlıdır; bu yüzden uyum, $j \in N_k(x_0)$ için $s_j(x_0) = 1/k$, ötekiler için $s_j(x_0) = 0$ olan doğrusal bir düzleştiricidir. O zaman @eq:msel-smoother-bv beklenen değeri verir ve varyans $\sigma^2 \cdot k \cdot (1/k)^2 = \sigma^2/k$'dir.
:::

::: lean prop:msel-knn-bias-variance
:::

Gerçek ne olursa olsun varyans $1/k$ gibi düşer. $k$ komşu $x_0$'a yakın kaldıkça yanlılık küçüktür; komşular eğrinin $f$'nin farklı olduğu parçalarına ulaştıkça büyür. @fig:msel-knn iki terimi simüle veriler üzerinde gösterir.

::: figure fig:msel-knn {fig=c5-msel-knn width=0.85}
@fig:msel-bias-variance içindeki simüle veriler üzerinde k-en yakın komşu regresyonu için yanlılığın karesi, $0.25/k$ varyansı ve toplamları; $[-1, 1]$'in 201 noktası üzerinden ortalama, 1 ile 50 arasındaki $k$'ye karşı. Toplam $k = 9$'da en küçüktür, 0.049'dur.
:::

$k = 1$'de toplam 0.26'dır ve neredeyse tamamı varyanstır. $k = 9$'da en küçüktür ve 0.049'dur; bu, 5. derecenin 0.040'ının biraz üzerindedir. $k = 50$'de her öngörü bütün yanıtların ortalamasıdır, yani 0 dereceli uyumdur ve yanlılığın karesi 1.02'dir.

::: check chk:msel-bias-variance
1. Bir uyum veriyi göz ardı eder ve her zaman 0 öngörür. $x_0$'daki yanlılığı ve varyansı nedir?
2. Sabit bir tasarımın $p$ sütunuyla en küçük karelerde $\sum_i \lVert s(x_i) \rVert^2 = p$'dir. Tasarım noktaları üzerinden ortalama varyans nedir?
3. $k = n$'deki k-en yakın komşu uyumu neden 0 dereceli polinomla aynıdır?
:::
