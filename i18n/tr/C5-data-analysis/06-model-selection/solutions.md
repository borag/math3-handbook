---
title: "Çözümler"
source: content/C5-data-analysis/06-model-selection/solutions.md
source_hash: "a3a0172f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:msel-opening
1. Büyüktür. Ortalama, 0 dereceli uyumdur ve sütunları doğrunun sütunları arasındadır, bu yüzden doğrunun eğitim hatası en çok onunki kadardır.
2. 11 dereceli en küçük kareler uyumu aynı zamanda derecesi en çok 12 olan bir polinomdur. 12 dereceli uyum, RSS'yi onu içeren bir küme üzerinde minimize eder.
3. Hayır. Beygir gücü en çok 200 olan 332 test otomobilinde 2. derecenin test hatası 19.6, 12. dereceninki 1786'dır. 12 dereceli eğri eğitim otomobillerinin arasında da savrulur.
:::

::: answer chk:msel-bias-variance
1. Yanlılık $-f(x_0)$, varyans 0'dır.
2. $\sigma^2 p / n$'dir, çünkü $x_i$'deki varyans $\sigma^2 \lVert s(x_i) \rVert^2$'dir. Burada $s(x_i)$, $H$ şapka matrisinin $i$ satırıdır ve $\sum_i \lVert s(x_i) \rVert^2 = \operatorname{tr}(H^{\mathsf T} H) = \operatorname{tr} H = p$'dir.
3. $k = n$ için $N_n(x_0)$ kümesi bütün satırları içerir, dolayısıyla uyum her noktada $\bar y$'dir; bu, sabit sütun üzerinde en küçük karelerdir.
:::

::: answer chk:msel-optimism
1. Eğitim hatası 0'dır, $S = I$'nın izi $n$'dir ve iyimserlik $2\sigma^2$'dir: örneklem içi hata $E(y^0_i - y_i)^2 = 2\sigma^2$'dir.
2. Sıfırdan farklı katsayıların kümesi $y$'ye bağlıdır, dolayısıyla lasso sabit bir $S$ ile $Sy$ biçiminde değildir. Bu yüzden @prop:msel-smoother-optimism uygulanamaz. @exr:msel-stein, $X = I$ için sayımın ortalamada yine de doğru olduğunu gösterir.
3. Yalnızca bu nedenle değil. $\operatorname{tr} S$'nin bir birimi $C_p$'ye $2\hat\sigma^2/n = 0.00069$ ekler ve birbirine benzeyen iki model arasında $C_p$'nin gürültüsü 0.001'den büyüktür.
:::

::: answer chk:msel-criteria
1. AIC için $-2\ell$, 2'den çok düşmelidir. BIC için $\log 100 = 4.61$'den çok düşmelidir.
2. @eq:msel-gauss-loglik içindeki öteki her terim, aynı satırlar üzerindeki bütün modeller için aynıdır. Demek ki bir model RSS'siyle yalnızca $n \log \operatorname{RSS}$ üzerinden kazanır ve önemli olan RSS değerlerinin farkı değil, oranıdır.
3. Hayır. $\log \text{mpg}$'nin yoğunluğu ile mpg'nin yoğunluğu $1/\text{mpg}$ Jacobi çarpanıyla ayrılır, dolayısıyla iki log-olabilirlik farklı ölçeklerdedir. Karşılaştırmadan önce $\log \text{mpg}$ için olan modelin AIC'sine $2\sum_i \log y_i$ ekleyin.
:::

::: answer chk:msel-cv
1. $9 \cdot 100 = 900$ satır.
2. $\operatorname{tr}(H)/n = p/n$.
3. Ortalamalar ve ölçekler, standartlaştırmaya giren her satırın ölçümlerini kullanır. Dışarıda tutulan satırlar buna katılırsa bir katın uyumu onlara bağlı olur; bu, @pit:msel-select-outside içindeki tuzağın hafif bir biçimidir.
:::

::: answer chk:msel-pitfalls
1. Birinci katın dışarıda tutulan 120 şarabı.
2. Her katın içinde, seçilen öznitelikler dışarıda tutulan satırlar için, $m$ ne olursa olsun, gürültüdür. Dışarıda tutulan satırların etiketleri, kuralın gördüğü her şeyden bağımsızdır.
3. Her dış kat $10 \cdot 20 = 200$ uyum ve bir yeniden uydurma yapar, dolayısıyla $5 \cdot 201 = 1005$ uyum gerekir. Son modelin bütün satırlar üzerinde seçimi 201 uyum daha gerektirir.
:::

::: answer chk:msel-bootstrap
1. Yaklaşık $50(1 - 0.364) = 31.8$ farklı otomobil.
2. Yalın kestirimde örneklemdeki bir satır kendisinin en yakın komşusudur, dolayısıyla kaybı 0'dır ve satırların yaklaşık $\%63$'ü 0 alır. $\widehat{\operatorname{Err}}^{(1)}$'de her satır onu içermeyen örneklemlerden öngörülür, bu yüzden hiçbir zaman kendisini öngörmez.
3. Hayır. Eğitim hatası 0'dır, dolayısıyla $\widehat{\operatorname{Err}}^{(.632)} = 0.632\,\widehat{\operatorname{Err}}^{(1)}$'dir; oysa bu uyum için dürüst bir kestirim $\widehat{\operatorname{Err}}^{(1)}$'e yakın ya da ondan büyüktür. Uyumda güçlü bir aşırı uyum olduğunda .632 kestiricisi fazla küçüktür.
:::

## Alıştırmalar

::: solution exr:msel-mean-model
Eğitim hatası $\frac1n\sum_i (y_i - \bar y)^2 = \frac{n-1}{n} s^2$'dir. Veriden bağımsız yeni bir $Y^0$ için $Y^0 - \bar y$'nin beklenen değeri 0, varyansı $\tau^2 + \tau^2/n$'dir. Demek ki beklenen test hatası $\tau^2(1 + 1/n)$, beklenen eğitim hatası ise $\tau^2 (n-1)/n$'dir.
:::

::: solution exr:msel-df-ls
$\operatorname{tr}(AB) = \operatorname{tr}(BA)$ gereğince $\operatorname{tr} H = \operatorname{tr}\big((X^{\mathsf T} X)^{-1} X^{\mathsf T} X\big) = \operatorname{tr} I_p = p$'dir. İyimserlik $2 \cdot 20 \cdot 3 / 50 = 2.4$'tür.
:::

::: solution exr:msel-left-out
$n$ çekilişin her biri satırı $1 - 1/n$ olasılığıyla kaçırır, dolayısıyla satır $(1 - 1/n)^n$ olasılığıyla dışarıda kalır. $n = 50$ için bu 0.364'tür ve bir örneklem yaklaşık $50 \cdot 0.364 = 18.2$ otomobili dışarıda bırakır.
:::

::: solution exr:msel-bias-variance-random
$X^0 = x$ koşulu altında çalışın. O zaman $X^0$ eğitim verisinden ve $\varepsilon^0$'dan bağımsız olduğundan @thm:msel-bias-variance $x_0 = x$ ile uygulanır. Koşullu hata $\sigma^2 + b(x)^2 + v(x)$'tir. $X^0$ üzerinden beklenen değeri alın. $X^0$, 201 nokta üzerinde düzgün dağılımlıysa beklenen değer noktalar üzerinden ortalamadır.
:::

::: solution exr:msel-knn-weights
Uyum, $N_k(x_0)$ üzerinde $s_j = w_j$ ile doğrusaldır, dolayısıyla @eq:msel-smoother-bv gereğince varyansı $\sigma^2 \sum_j w_j^2$'dir. Cauchy-Schwarz eşitsizliği gereğince $1 = (\sum_j w_j)^2 \le k \sum_j w_j^2$'dir ve eşitlik ancak ve ancak bütün $w_j$'ler eşitse sağlanır. Demek ki en küçük varyans $\sigma^2/k$'dir.
:::

::: solution exr:msel-correlated
Şimdi $\operatorname{Cov}(\hat y_i, y_i) = \sum_j S_{ij} \Sigma_{ji} = (S\Sigma)_{ii}$'dir. @thm:msel-optimism teoreminin ispatı yalnızca $E\varepsilon_i = 0$'ı ve $y^0$'ın $y$'den bağımsızlığını kullandı ve $\sigma^2$ yerine $\operatorname{Var}\varepsilon_i = \Sigma_{ii}$ ile de geçerlidir. Demek ki $\omega = 2\operatorname{tr}(S\Sigma)/n$'dir. İki satır gürültülerini paylaşıyorsa o ikili için $\Sigma_{ij} = \sigma^2$'dir ve iyimserlik $2\sigma^2 (S_{ij} + S_{ji})/n$ kadar büyür. Bir satırı ikizinden öngören bir uyum, eğitim verisi üzerinde olduğundan daha iyi görünür.
:::

::: solution exr:msel-distinct-once
1. Satırı alan çekilişlerin sayısı, $n$ denemeli ve olasılığı $1/n$ olan binom dağılımına sahiptir. Dolayısıyla bu sayı $n \cdot \frac1n (1 - 1/n)^{n-1} = (1 - 1/n)^{n-1}$ olasılığıyla 1'dir. Bu, $(1 - 1/n)^n / (1 - 1/n) \to e^{-1}$'dir.
2. $n + 1$ sayının geometrik ortalaması $(1 - 1/n)^{n/(n+1)}$, aritmetik ortalaması $\frac{1 + n - 1}{n + 1} = \frac{n}{n+1} = 1 - \frac{1}{n+1}$'dir. Demek ki $(1 - 1/n)^{n/(n+1)} \le 1 - 1/(n+1)$'dir ve $n + 1$'inci kuvvetini almak $(1 - 1/n)^n \le (1 - 1/(n+1))^{n+1}$ verir.
:::

::: solution exr:msel-gcv-ls
En küçük kareler için $S = H$ ve $\operatorname{tr} H = p$'dir, dolayısıyla $\operatorname{GCV} = \frac{\operatorname{RSS}/n}{(1 - p/n)^2}$'dir. Küçük $p/n$ için $(1 - p/n)^{-2} \approx 1 + 2p/n$ ve $\operatorname{GCV} \approx \frac{\operatorname{RSS}}{n} + \frac{2p}{n} \cdot \frac{\operatorname{RSS}}{n}$'dir. Bu, $\hat\sigma^2 = \operatorname{RSS}/n$ ile $C_p$'dir.
:::

::: solution exr:msel-knn-shortcut
$x_i$ satırı, $1/k$ ağırlığıyla, $N_k(x_i)$ içindeki $k$ noktadan biridir, dolayısıyla $S_{ii} = 1/k$'dir. O zaman $\hat y_i = y_i/k + \frac{k-1}{k} m_i$ ve
$$ \frac{y_i - \hat y_i}{1 - 1/k} = \frac{\frac{k-1}{k}(y_i - m_i)}{\frac{k-1}{k}} = y_i - m_i . $$
$k$-en yakın komşunun $x_i$'deki birini dışarıda bırakan uyumu, en yakın $k$ öteki noktayı kullanır, bu yüzden farklıdır.
:::

::: solution exr:msel-lean
Özdeşlik, üç gerçek değişkenli bir polinom özdeşliğidir, dolayısıyla `ring` onu ispatlar. İspat, el kitabının Mathlib sürümüyle denetimden geçti.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.Ring

example (y c m : ℝ) :
    (y - c) ^ 2 = (y - m) ^ 2 + 2 * (y - m) * (m - c) + (m - c) ^ 2 := by
  ring
```
:::

::: solution exr:msel-ridge-cv
`TestRidgeCV` testi üç eğriyi hesaplar. 10-katlı çapraz doğrulama, $\operatorname{df}(\lambda) = 10.12$ ve 0.4225 hatasıyla $\lambda = 39.8$'i seçer. Birini dışarıda bırakan çapraz doğrulama, $\operatorname{df}(\lambda) = 10.03$ ve 0.4215 hatasıyla $\lambda = 44.7$'yi seçer. GCV, $\operatorname{df}(\lambda) = 10.20$ ve 0.4199 hatasıyla $\lambda = 35.5$'i seçer; bu, @sec:msel-optimism kısmında $C_p$'nin seçtiği ağırlığın aynısıdır. Üç seçimin de test hatası 0.433'tür. Birini dışarıda bırakan çapraz doğrulama ve GCV, 1199 şarabın hepsinin ölçeklemesini kullanır; bu ölçekleme yalnızca ölçümleri kullanır ve 10-katlı seçim iki ölçeklemede de aynıdır. 1199 satırla üç kestirim birbirine yakındır ve hemen hemen aynı uyumu seçerler.
:::

::: solution exr:msel-cars-folds
1-6 ve 8-10 tohumları 2. dereceyi seçer. 7 tohumu 1. dereceyi seçer. Kat başına beş otomobille, artığı büyük olan tek bir otomobil bir kat hatasını, birbirine yakın iki derece arasındaki seçimi değiştirecek kadar oynatabilir. `TestCarsCV` testi on seçimi kontrol eder.
:::

::: solution exr:msel-stein
1. Varyansı $\sigma^2$ olan normal yoğunluğu $\varphi$ ile gösterin. Öteki koordinatlar sabitken $\operatorname{Cov}(g_i, y_i) = E[g_i(y)(y_i - \mu_i)]$ ve $(y_i - \mu_i)\varphi(y_i - \mu_i) = -\sigma^2 \varphi'(y_i - \mu_i)$'dir. $y_i$'ye göre kısmi integrasyon türevi $g_i$'ye taşır; $g_i$ en çok doğrusal büyüdüğü için sınır terimleri sıfırdır. Demek ki $\operatorname{Cov}(g_i, y_i) = \sigma^2 E[\partial g_i/\partial y_i]$'dir.
2. @thm:msel-optimism gereğince $\omega = \frac{2}{n}\sum_i \operatorname{Cov}(\hat y_i, y_i) = \frac{2\sigma^2}{n} E\sum_i \partial g_i/\partial y_i$'dir. $2\sigma^2 \operatorname{df}/n$ ile karşılaştırın.
3. $S_\lambda(t)$'nin türevi $\lvert t \rvert > \lambda$ için 1, $\lvert t \rvert < \lambda$ için 0'dır. Demek ki $\sum_i \partial g_i/\partial y_i$, olasılığı 0 olan bir küme dışında, sıfırdan farklı katsayıların sayısıdır.
:::

::: solution exr:msel-cp-sigma
1. $\mathbf f = X\beta$ ise $y - Hy = (I - H)\varepsilon$ ve $E\lVert (I - H)\varepsilon \rVert^2 = \sigma^2 \operatorname{tr}(I - H) = \sigma^2(n - p)$'dir. O zaman teorem her düzleştiriciye uygulanır, çünkü yalnızca $E\hat\sigma^2 = \sigma^2$ olmasını gerektirir.
2. Şimdi $y - Hy = (I - H)\mathbf f + (I - H)\varepsilon$ ve $E\operatorname{RSS} = \lVert (I - H)\mathbf f \rVert^2 + \sigma^2(n - p) > \sigma^2 (n-p)$'dir. Demek ki $E\hat\sigma^2 > \sigma^2$'dir ve $C_p$ örneklem içi hatayı $2(E\hat\sigma^2 - \sigma^2)\operatorname{tr}(S)/n$ kadar fazla kestirir. Fazlalık $\operatorname{tr} S$ ile büyür, dolayısıyla $C_p$ küçük modelleri kayırır.
:::

::: solution exr:msel-sherman-morrison
$h = S_{ii} = x_i^{\mathsf T} A^{-1} x_i$ ve $u = A^{-1} x_i$ alın. Formül $A_{-i}^{-1} = A^{-1} + u u^{\mathsf T}/(1 - h)$ verir. Dolayısıyla
$$ \hat b_{-i} = \Big(A^{-1} + \frac{u u^{\mathsf T}}{1 - h}\Big)(X^{\mathsf T} y - y_i x_i) = \hat b - y_i u + \frac{u\,(\hat y_i - h y_i)}{1 - h} , $$
burada $u^{\mathsf T} X^{\mathsf T} y = x_i^{\mathsf T} \hat b = \hat y_i$ ve $u^{\mathsf T} x_i = h$ kullanıldı. O zaman $x_i^{\mathsf T} \hat b_{-i} = \hat y_i - h y_i + \frac{h(\hat y_i - h y_i)}{1 - h} = \frac{\hat y_i - h y_i}{1 - h}$'dir. Sonuç olarak $y_i - x_i^{\mathsf T}\hat b_{-i} = \frac{y_i - h y_i - \hat y_i + h y_i}{1 - h} = \frac{y_i - \hat y_i}{1 - h}$'dir.
:::

::: solution exr:msel-gcv-rotation
1. $\tilde S = W S W^{*} = F U^{\mathsf T} U D U^{\mathsf T} U F^{*} = F D F^{*}$. $F D F^{*}$'ın $(j, l)$ elemanı $\frac1n \sum_k d_k e^{2\pi \mathrm{i} k(j - l)/n}$'dir ve yalnızca $n$ modülünde $j - l$'ye bağlıdır. Demek ki $\tilde S$ daireseldir ve köşegen elemanlarının hepsi $\frac1n \sum_k d_k = \operatorname{tr}(S)/n$'ye eşittir.
2. $\tilde y - \tilde S\tilde y = W(y - Sy)$'dir ve $W$ üniterdir.
3. $\tilde S_{ii} = \operatorname{tr}(S)/n$ ile kısayol, 2. madde gereğince $\frac1n\sum_i \lvert \tilde y_i - (\tilde S\tilde y)_i \rvert^2 / (1 - \operatorname{tr}(S)/n)^2 = \frac{\lVert y - Sy \rVert^2/n}{(1 - \operatorname{tr}(S)/n)^2}$ verir. Bu GCV'dir. Dönme her satırın etkisini eşit olarak yayar, dolayısıyla hiçbir satırın $S_{ii}$'si alışılmadık ölçüde büyük değildir.
:::

::: solution exr:msel-aic
1. $\ell$'yi, $\nabla\ell(\hat\theta) = 0$ olan $\hat\theta$ çevresinde açın: büyük sayılar yasası gereğince $J_n = -\nabla^2 \ell \approx nI$ ile $\ell(\theta_0) \approx \ell(\hat\theta) - \frac12 (\hat\theta - \theta_0)^{\mathsf T} J_n (\hat\theta - \theta_0)$'dır.
2. $T(\theta) = -2n E\log f_\theta(Z)$'nin gradyanı $\theta_0$'da 0'dır, çünkü $\theta_0$, $D(g \,\|\, f_\theta)$'yı minimize eder; Hesse matrisi $2nI$'dır. İkinci mertebeden bir açılım iddiayı verir.
3. @thm:mle-asymptotic-normal teoreminin @sec:mle-asymptotic kısmındaki çok parametreli biçimi gereğince $\sqrt n(\hat\theta - \theta_0)$, $N(0, I^{-1})$'e dağılımda yakınsar; dolayısıyla $n(\hat\theta - \theta_0)^{\mathsf T} I (\hat\theta - \theta_0)$, beklenen değeri $p$ olan $\chi^2_p$'ye yakınsar. 1. ve 2. maddeler gereğince $2\ell(\hat\theta) - 2\ell(\theta_0)$ ve $T(\hat\theta) - T(\theta_0)$ farkları bu formdan, olasılıkta 0'a yakınsayan terimlerle ayrılır, dolayısıyla limit dağılımları aynıdır. @thm:msel-aic teoreminin varsayımı gereğince beklenen değerleri $p$'ye yakınsar; demek ki $E[-2\ell(\hat\theta)] = T(\theta_0) - p + o(1)$ ve $E\,T(\hat\theta) = T(\theta_0) + p + o(1)$'dir. Çıkarın.
4. Şimdi $\sqrt n(\hat\theta - \theta^*)$, $N(0, J^{-1} K J^{-1})$'e yakınsar ve matrisi $J$ olan her kuadratik formun limitteki beklenen değeri $\operatorname{tr}(J \cdot J^{-1} K J^{-1}) = \operatorname{tr}(J^{-1} K)$'dir. Doğru bir modelde $K = J = I$'dır ve ceza yine $2p$'dir.
:::

::: solution exr:msel-ambroise
1. Binlerce gürültü geni ve az sayıda dokuyla, bazı genler verilen dokuların iki sınıfını rastlantıyla ayırır. Bütün dokular üzerinde seçim onları bulur ve bu genler dışarıda tutulan dokuları da ayırır, çünkü o dokular seçime katılmıştır. @fig:msel-pitfall, hatanın 1000 özniteliğin 100'üyle 0.010'a düştüğünü gösterir.
2. Katların içinde: her kat için genleri öteki dokular üzerinde seçin, kuralı öteki dokulara uydurun ve kat üzerindeki hataları sayın. Bootstrap: her örneklem için genleri yalnızca örneklem üzerinde seçin, kuralı yalnızca örnekleme uydurun ve onu örneklemin içermediği dokular üzerinde ölçün. Sonra Efron ve Tibshirani'nin .632+ ağırlıklarını kullanarak eğitim hatasıyla birleştirin [@efron1997]. İkisinde de dışarıda tutulan dokular yalnızca hataları saymak için kullanılır.
3. Dışarıda tutulan etiket genlerden ve öteki bütün satırlardan bağımsızdır, dolayısıyla $\hat c$ öngörüsünden bağımsızdır. O zaman $P(\text{hata}) = P(\hat c = 0)P(\text{etiket} = 1) + P(\hat c = 1)P(\text{etiket} = 0) = \frac12$'dir.
:::
