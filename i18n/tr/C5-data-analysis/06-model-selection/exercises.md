---
title: "Alıştırmalar"
source: content/C5-data-analysis/06-model-selection/exercises.md
source_hash: "3a322632"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:msel-mean-model {level=1}
Bir model her yanıtı $n$ eğitim yanıtının $\bar y$ ortalamasıyla öngörür. $s^2$ örneklem varyansı olmak üzere, eğitim hatasının $\frac{n-1}{n} s^2$ olduğunu gösterin. Yanıtlar bağımsız, beklenen değerleri $\mu$ ve varyansları $\tau^2$ ise beklenen test hatasının $\tau^2 (1 + 1/n)$ olduğunu gösterin.
:::

::: exercise exr:msel-df-ls {level=1}
$X$, rankı $p$ olan $n \times p$ boyutunda bir matris ve $H = X(X^{\mathsf T} X)^{-1} X^{\mathsf T}$ olsun. $\operatorname{tr} H = p$ olduğunu, dolayısıyla $p$ sütunlu en küçük karelerin serbestlik derecesinin $p$ olduğunu gösterin. $p = 3$, $n = 50$ ve $\sigma^2 = 20$ için @prop:msel-smoother-optimism önermesindeki iyimserlik nedir?
:::

::: exercise exr:msel-left-out {level=1}
Verilen bir satırın büyüklüğü $n$ olan bir bootstrap örnekleminin dışında kalma olasılığını bulun. Bunu $n = 50$ için hesaplayın ve 50 eğitim otomobilinden çekilen bir bootstrap örnekleminin dışında kalan otomobillerin beklenen sayısını verin.
:::

::: exercise exr:msel-bias-variance-random {level=2}
@thm:msel-bias-variance teoremini rastgele bir nokta için ispatlayın. $X^0$ eğitim verisinden ve $\varepsilon^0$'dan bağımsız olsun ve $Y^0 = f(X^0) + \varepsilon^0$ olsun. Beklenen test hatasının $\sigma^2 + E\big[b(X^0)^2\big] + E\big[v(X^0)\big]$ olduğunu gösterin; burada $b(x)$ ve $v(x)$, $\hat f(x)$'in yanlılığı ve varyansıdır. $X^0$, @fig:msel-bias-variance içindeki 201 nokta üzerinde düzgün dağılımlıysa, bu o noktalar üzerinden ortalamadır.
:::

::: exercise exr:msel-knn-weights {level=2}
@prop:msel-knn-bias-variance önermesini, toplamı 1 olan sabit $w_j \ge 0$ ağırlıklarıyla $\hat f(x_0) = \sum_{j \in N_k(x_0)} w_j y_j$ ağırlıklı uyumuna genişletin. Varyansının $\sigma^2 \sum_j w_j^2$ olduğunu ve böyle bütün ağırlıklar arasında varyansın $w_j = 1/k$ için en küçük olduğunu gösterin.
:::

::: exercise exr:msel-correlated {level=2}
@prop:msel-smoother-optimism önermesini, gürültünün kovaryans matrisi $\sigma^2 I$ yerine $\Sigma$ iken ispatlayın. $\omega = 2 \operatorname{tr}(S\Sigma)/n$ olduğunu gösterin. Bu, iki satırın aynı gürültüyü paylaştığı yinelenmiş satırlar için ne verir?
:::

::: exercise exr:msel-distinct-once {level=2}
Bu alıştırma @prop:msel-bootstrap-distinct önermesini genişletir.

1. Verilen bir satırın, büyüklüğü $n$ olan bir bootstrap örnekleminde tam olarak bir kez bulunma olasılığının $(1 - 1/n)^{n-1}$ olduğunu ve bunun $1/e$'ye yakınsadığını gösterin.
2. $(1 - 1/n)^n$'nin $n$ ile arttığını, dolayısıyla @prop:msel-bootstrap-distinct önermesindeki olasılığın 0.632'ye doğru düştüğünü gösterin. $1, 1 - 1/n, \dots, 1 - 1/n$ biçimindeki $n + 1$ sayı için aritmetik ve geometrik ortalama eşitsizliğini kullanın.
:::

::: exercise exr:msel-gcv-ls {level=2}
$p$ sütunlu en küçük kareler için $\operatorname{GCV} = \frac{\operatorname{RSS}/n}{(1 - p/n)^2}$ olduğunu gösterin. Küçük $p/n$ için bunu, $\hat\sigma^2 = \operatorname{RSS}/n$ alarak, @eq:msel-cp içindeki $C_p$ ile karşılaştırın.
:::

::: exercise exr:msel-knn-shortcut {level=2}
$x_i$ tasarım noktasındaki k-en yakın komşu uyumu, $x_i$'nin kendisini ve ona en yakın $k - 1$ öteki noktayı kullansın; eşitlik olmasın. $S_{ii} = 1/k$ olduğunu ve $(y_i - \hat y_i)/(1 - S_{ii})$'nin $y_i - m_i$'ye eşit olduğunu gösterin; burada $m_i$, en yakın $k - 1$ öteki noktadaki yanıtların ortalamasıdır. Demek ki kısayol, $k$-en yakın komşunun değil, $(k-1)$-en yakın komşunun birini dışarıda bırakan artığını verir. `TestLOOShortcut` testi bunu 50 simüle nokta üzerinde $k = 5$ için kontrol eder.
:::

::: exercise exr:msel-lean {level=2 lean=true}
@thm:msel-bias-variance teoreminin ispatındaki özdeşliği Lean'de, Mathlib ile ispatlayın.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.Ring

example (y c m : ℝ) :
    (y - c) ^ 2 = (y - m) ^ 2 + 2 * (y - m) * (m - c) + (m - c) ^ 2 := by
  sorry
```
:::

::: lean exr:msel-lean
:::

::: exercise exr:msel-ridge-cv {level=2 compute=true}
1199 eğitim şarabının, $k = -40, \dots, 120$ olmak üzere $\lambda = 10^{k/20}$ ağırlıklarıyla ve sabit terim cezalandırılmadan yapılan ridge regresyonu için üç kestirim hesaplayın. Bunlar, 6 tohumunun katlarıyla, her katın kendi eğitim satırlarıyla standartlaştırdığı 10-katlı çapraz doğrulama hatası, @alg:msel-loocv-smoother ile birini dışarıda bırakan hata ve GCV'dir. Her biri hangi ağırlığı, hangi $\operatorname{df}(\lambda)$ ile seçer ve üç seçimin test hataları nedir?
:::

::: exercise exr:msel-cars-folds {level=2 compute=true}
50 eğitim otomobili üzerinde 1 ile 12 arası dereceli polinomların 10-katlı çapraz doğrulamasını 1'den 10'a kadar olan kat tohumlarıyla yineleyin. Her tohum hangi dereceyi seçer? Bu, kat başına beş otomobil hakkında ne söyler?
:::

::: exercise exr:msel-stein {level=3}
$\varepsilon \sim N(0, \sigma^2 I)$ ile $y = \mu + \varepsilon$ ve $\hat y = g(y)$ olsun; burada her $g_i$ türevlenebilirdir ve kısmi türevleri sınırlıdır.

1. Stein lemmasını $\operatorname{Cov}(\hat y_i, y_i) = \sigma^2 E\big[\partial g_i / \partial y_i\big]$ biçiminde, $y_i$'ye göre kısmi integrasyonla ispatlayın.
2. @thm:msel-optimism teoreminden, $g$'nin serbestlik derecesinin $E \sum_i \partial g_i / \partial y_i$ olduğu sonucunu çıkarın.
3. $g_i(y) = S_\lambda(y_i)$ yumuşak eşikleme, yani $X = I$ ile lasso olsun. Serbestlik derecesinin, sıfırdan farklı katsayıların beklenen sayısı olduğunu gösterin. Yumuşak eşikleme $\pm\lambda$'da türevlenebilir değildir, ama Lipschitz'dir ve lemma ona genişler.
:::

::: exercise exr:msel-cp-sigma {level=3}
Bu alıştırma @thm:msel-cp-unbiased teoremindeki $\hat\sigma^2$ hakkındadır.

1. En büyük modelin $p$ sütunu olsun ve $\mathbf f$ onun sütun uzayında bulunsun. En büyük modelin $\hat\sigma^2 = \operatorname{RSS}/(n - p)$ kestiricisinin beklenen değerinin $\sigma^2$ olduğunu, dolayısıyla daha küçük her doğrusal düzleştiricinin $C_p$'sinin yansız olduğunu gösterin.
2. $\mathbf f$ o sütun uzayında bulunmuyorsa $E\hat\sigma^2 > \sigma^2$ olduğunu gösterin. O zaman $C_p$ hangi yönde yanılır ve küçük modelleri mi, büyük modelleri mi kayırır?
:::

::: exercise exr:msel-sherman-morrison {level=3}
@thm:msel-smoother-loocv teoremini ikinci bir yolla ispatlayın. $(A - x x^{\mathsf T})^{-1} = A^{-1} + \frac{A^{-1} x x^{\mathsf T} A^{-1}}{1 - x^{\mathsf T} A^{-1} x}$ Sherman-Morrison formülünü kullanarak $\hat b_{-i} = A_{-i}^{-1}(X^{\mathsf T} y - y_i x_i)$'yi $\hat b$ cinsinden yazın ve $y_i - x_i^{\mathsf T} \hat b_{-i}$'yi hesaplayın.
:::

::: exercise exr:msel-gcv-rotation {level=3}
$S$, $U$ ortogonal olmak üzere $S = U D U^{\mathsf T}$ olan simetrik bir düzleştirme matrisi olsun. $F$, $j, k = 0, \dots, n-1$ için elemanları $F_{jk} = e^{2\pi \mathrm{i} jk/n}/\sqrt n$ olan $n \times n$ boyutundaki üniter Fourier matrisi ve $W = F U^{\mathsf T}$ olsun.

1. $\tilde S = W S W^{*} = F D F^{*}$'ın dairesel bir matris olduğunu, dolayısıyla bütün köşegen elemanlarının $\operatorname{tr}(S)/n$'ye eşit olduğunu gösterin.
2. $\tilde y = W y$ olsun. $\lVert \tilde y - \tilde S \tilde y \rVert = \lVert y - S y \rVert$ olduğunu gösterin.
3. @eq:msel-loocv-shortcut kısayolunu, kare yerine $\lvert \cdot \rvert^2$ ile, $\tilde y$ ve $\tilde S$'ye uygulayın ve sonucun GCV olduğunu gösterin [@golub1979].
:::

::: exercise exr:msel-aic {level=4 source=akaike1974}
@thm:msel-aic teoreminden sonraki taslağı, Akaike'nin yaptığı gibi tamamlayın.

1. $\hat\theta - \theta_0 \approx (nI)^{-1} \nabla\ell(\theta_0)$ ile $-2\ell(\theta_0) + 2\ell(\hat\theta) \approx n(\hat\theta - \theta_0)^{\mathsf T} I (\hat\theta - \theta_0)$ olduğunu gösterin.
2. $T$'nin gradyanının $\theta_0$'da sıfır, Hesse matrisinin ise $2nI$ olduğunu kullanarak $T(\hat\theta) - T(\theta_0) \approx n(\hat\theta - \theta_0)^{\mathsf T} I (\hat\theta - \theta_0)$ olduğunu gösterin.
3. @thm:mle-asymptotic-normal teoreminin @sec:mle-asymptotic kısmındaki çok parametreli biçiminin limit dağılımını kullanarak iki farkın da $\chi^2_p$'ye dağılımda yakınsadığını gösterin. @thm:msel-aic teoreminde beklenen değerler üzerine yapılan varsayımla sonuca varın.
4. $g$ ailede olmadığında cezanın $2\operatorname{tr}(J^{-1} K)$ olduğunu gösterin; burada $J$ ortalama Hesse matrisi, $K$ ise bir gözlemin en iyi $\theta$'daki skorunun kovaryansıdır.
:::

::: exercise exr:msel-ambroise {level=4 source=ambroise2002}
Ambroise ve McLachlan, birkaç düzine doku ve binlerce gen içeren, genlerin bir sınıflandırıcı için seçildiği gen ifadesi verilerini inceledi.

1. Bütün dokular üzerinde yapılan seçimden sonra kestirilen bir kural hatasının, genlerden bağımsız etiketler için bile neden 0'a yakın olabileceğini @fig:msel-pitfall ile açıklayın.
2. İki onarım önerdiler: çapraz doğrulamanın her katının içinde seçim ve Efron ile Tibshirani'nin 1997 tarihli makalesindeki [@efron1997] .632+ bootstrap'i, her bootstrap örnekleminin içinde seçimle. İkisini de algoritma olarak anlatın ve her adımın hangi satırları kullanabileceğini söyleyin.
3. Sinyal içermeyen veri ve dengeli iki sınıf için, kural öteki satırlarla ne yapmış olursa olsun, herhangi bir kuralın dışarıda tutulan bir satır üzerindeki beklenen hata oranının 1/2 olduğunu gösterin.
:::

## Konuşalım

- Test kümesi de çapraz doğrulama da otomobiller için 2. dereceyi seçti, AIC ise 7. dereceyi seçti. Hangisini bildirirdiniz ve ötekiler hakkında ne söylerdiniz?
- Bir makale, 40 hastadan ve 20 000 genden, çapraz doğrulama hatası $\%3$ olan bir sınıflandırıcı bildiriyor. Buna inanmadan önce hangi soruları sorardınız?
- Bir standart hata kuralı daha basit bir modeli yeğler. Bu istatistiksel bir kural mıdır, yoksa bir beğeni meselesi midir?
