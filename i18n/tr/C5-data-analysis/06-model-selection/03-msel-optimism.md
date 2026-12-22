---
title: "Eğitim hatasının iyimserliği"
source: content/C5-data-analysis/06-model-selection/03-msel-optimism.md
source_hash: "3db2b01e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Eğitim hatası fazla küçüktür, çünkü her uyum değeri kendi yanıtını görmüştür. Bu kısım bunun ne kadar olduğunu ölçer ve cevabı bir düzeltmeye dönüştürür: Mallows'un Cp ölçütü.

## Örneklem içi hata ve iyimserlik

$x_1, \dots, x_n$ tasarımını sabit tutun ve $y_i = f(x_i) + \varepsilon_i$ olsun; burada $\varepsilon_i$'ler korelasyonsuzdur, beklenen değerleri 0, varyansları $\sigma^2$'dir. $y^0$, aynı noktalarda, $y$'den bağımsız ve onunla aynı dağılımlı ikinci bir yanıt vektörü olsun. Uyum $y$'yi kullanır ve $\hat y_i = \hat f(x_i)$ uyum değerlerini verir.

::: definition def:msel-optimism (İyimserlik)
Uyumun örneklem içi hatası şudur:
$$ \operatorname{Err}_{\text{in}} = \frac{1}{n} \sum_{i=1}^n E\big[(y^0_i - \hat y_i)^2 \mid y\big] . $$
$\operatorname{op} = \operatorname{Err}_{\text{in}} - \overline{\operatorname{err}}$ farkına **eğitim hatasının iyimserliği** (optimism of the training error) denir; bunun $y$ üzerinden beklenen değeri $\omega = E\,\operatorname{op}$, beklenen iyimserliktir.
:::

::: lean def:msel-optimism
:::

Örneklem içi hata yeni noktalar değil, eski noktalarda yeni yanıtlar ister. Sabit bir tasarım için doğru hedeftir ve genel olarak bir modelin seçimi için iyi bir kılavuzdur.

::: theorem thm:msel-optimism (İyimserlik bir kovaryanstır)
Her $\hat y_i$'nin ikinci momenti sonlu ise
$$ \omega = \frac{2}{n} \sum_{i=1}^n \operatorname{Cov}(\hat y_i, y_i) . $$ {#eq:msel-optimism}
:::

::: proof
$f_i = f(x_i)$ alın. $y^0_i - f_i$'nin beklenen değeri 0 olduğundan ve $\hat y_i$'den bağımsız olduğundan
$$ E(y^0_i - \hat y_i)^2 = E(y^0_i - f_i)^2 + E(f_i - \hat y_i)^2 = \sigma^2 + E(f_i - \hat y_i)^2 . $$
Eski yanıt için $y_i - \hat y_i = \varepsilon_i + (f_i - \hat y_i)$'dir, dolayısıyla
$$ E(y_i - \hat y_i)^2 = \sigma^2 + E(f_i - \hat y_i)^2 - 2 E(\varepsilon_i \hat y_i) . $$
$E\varepsilon_i = 0$ olduğundan $E(\varepsilon_i \hat y_i) = \operatorname{Cov}(\varepsilon_i, \hat y_i) = \operatorname{Cov}(y_i, \hat y_i)$'dir. Birinci eşitlikten ikincisini çıkarın, $i$ üzerinden toplayın ve $n$'ye bölün.
:::

::: lean thm:msel-optimism
:::

Bir uyum $y_i$'yi ne kadar sıkı izlerse $\hat y_i$ ile $y_i$'nin kovaryansı o kadar büyük, iyimserlik de o kadar büyük olur. $y$'yi göz ardı eden bir uyum için $\omega = 0$'dır.

## Doğrusal düzleştiriciler ve serbestlik derecesi

Tasarım noktalarındaki doğrusal bir düzleştirici için $\hat y = S y$'dir; burada $n \times n$ boyutundaki $S$ matrisi tasarıma bağlıdır, ama $y$'ye bağlı değildir. En küçük karelerin şapka matrisi böyle bir matristir, ridge regresyonunun $H_\lambda$ matrisi bir başkasıdır.

::: proposition prop:msel-smoother-optimism (Doğrusal bir düzleştiricinin iyimserliği)
Sabit bir $S$ matrisiyle $\hat y = S y$ ise $\omega = 2\sigma^2 \operatorname{tr}(S)/n$'dir.
:::

::: proof
$y$'nin kovaryansı $\sigma^2 I$'dır, dolayısıyla $\operatorname{Cov}(\hat y_i, y_i) = \sum_j S_{ij} \operatorname{Cov}(y_j, y_i) = \sigma^2 S_{ii}$. $i$ üzerinden toplayın ve @thm:msel-optimism teoremini kullanın.
:::

::: lean prop:msel-smoother-optimism
:::

Demek ki $S$'nin izi, doğrusal bir uyumun kaç parametre harcadığını sayar. $p$ sütunlu en küçük kareler için bu $p$'dir. Ridge regresyonu için @def:rgl-effective-df içindeki etkin serbestlik derecesidir. @eq:msel-optimism, sayımı $\operatorname{df} = \sum_i \operatorname{Cov}(\hat y_i, y_i)/\sigma^2$ olarak herhangi bir uyuma genişletir.

## Mallows'un Cp ölçütü

::: definition def:msel-cp (Mallows Cp ölçütü)
$\hat y = Sy$ doğrusal bir düzleştirici olsun ve $\hat\sigma^2$, $\sigma^2$'yi kestirsin. **Mallows Cp ölçütü** (Mallows's Cp) şudur:
$$ C_p = \overline{\operatorname{err}} + \frac{2\hat\sigma^2}{n} \operatorname{tr} S . $$ {#eq:msel-cp}
:::

::: lean def:msel-cp
:::

Mallows ölçütü, $p = \operatorname{tr} S$ ile $\operatorname{RSS}/\hat\sigma^2 - n + 2p$ olarak yazdı. Bu, yukarıdaki Cp'nin $n/\hat\sigma^2$ katının $n$ eksiğine eşittir; dolayısıyla iki biçim de aynı modeli seçer.

::: theorem thm:msel-cp-unbiased (Cp yansızdır)
Sabit bir $S$ matrisiyle $\hat y = Sy$ ve $E\hat\sigma^2 = \sigma^2$ ise $E\,C_p = E\,\operatorname{Err}_{\text{in}}$'dir.
:::

::: proof
İyimserliğin tanımından $E\,\operatorname{Err}_{\text{in}} = E\,\overline{\operatorname{err}} + \omega$'dır. $\operatorname{tr} S$ sabit bir sayı olduğundan, @prop:msel-smoother-optimism gereğince $\omega = 2\sigma^2 \operatorname{tr}(S)/n = E\big[2\hat\sigma^2 \operatorname{tr}(S)/n\big]$'dir.
:::

::: lean thm:msel-cp-unbiased
:::

Teorem $\hat\sigma^2$'nin yalnızca beklenen değeri üzerine bir koşul koyar. Doğrusal model, incelenen en büyük model için geçerliyse, o modelin $\hat\sigma^2 = \operatorname{RSS}/(n - p)$ kestiricisinin beklenen değeri $\sigma^2$'dir ve onu bütün küçük modeller için kullanırız.

Teoremi, @sec:msel-bias-variance kısmındaki simüle edilmiş tasarım üzerinde, 5 dereceli polinomla ve bilinen $\sigma^2 = 0.25$ ile kontrol ediyoruz. 5 tohumundan $y$ ve $y^0$ yanıt vektörlerinin 2000 ikilisini çekeriz. İkililer üzerinden $C_p$'nin ortalaması 0.279, $y^0$ üzerindeki hatanın ortalaması 0.281'dir. Ortalama farkın standart hatası 0.0017'dir, dolayısıyla ikisi simülasyon hatası içinde uyuşur. `TestCpSimulation` testi bunu kontrol eder.

## Şarapların ridge regresyonu

Bölüm 4, Bölüm 1'deki @def:dmx-standardized tanımına göre [[standardized-data|standartlaştırılmış]] 1199 eğitim şarabına ridge regresyonu uydurdu ve onu 400 test şarabı üzerinde ölçtü. $\bar y$ sabit terimi de uydurulmuş bir parametredir, bu yüzden düzleştiricinin izi $1 + \operatorname{df}(\lambda)$'dır. On bir ölçümle en küçük karelerden gelen $\hat\sigma^2 = 0.416$ ile @fig:msel-optimism, üç hatayı $k = -40, \dots, 120$ olmak üzere $\lambda = 10^{k/20}$ ağırlıkları boyunca izler.

::: figure fig:msel-optimism {fig=c5-msel-optimism width=0.85}
1199 eğitim şarabının ridge regresyonu: etkin serbestlik derecesine karşı eğitim hatası, 400 test şarabı üzerindeki test hatası ve Mallows'un Cp ölçütü. Eğitim hatası en küçük karelere kadar hep düşer. Cp test hatasına yakın kalır ve $\operatorname{df} = 10.2$'de en küçüktür.
:::

$\lambda = 10^6$'da uyum neredeyse $\bar y$'dir: eğitim hatası 0.656, test hatası 0.634'tür. $\lambda = 10^{-2}$'de uyum neredeyse en küçük karelerdir ve test hatası 0.436'dır; bu, eğitim hatasının 0.024 üzerindedir. Bu fark örneklem dışıdır, çünkü test şarapları yeni noktalardır. $2\hat\sigma^2 \cdot 12/1199 = 0.008$ değeri ise örneklem içi iyimserliktir ve aynı satırlardaki yeni yanıtlar içindir; dolayısıyla iki sayı farklı şeyleri ölçer.

Cp, $\operatorname{df} = 10.2$ olan $\lambda = 35.5$'te en küçüktür. Orada Cp 0.420, eğitim hatası 0.412 ve test hatası 0.433'tür. Bu, @sec:rgl-choose kısmındaki seçimdir. Sabit terimin sayılması Cp'ye $2\hat\sigma^2/n$ sabitini ekler, dolayısıyla en küçük değerin yerini değiştirmez. Yol üzerindeki en küçük test hatasına, $\operatorname{df} = 8.07$'deki 0.430'a, hiçbir dürüst kural erişemez, çünkü bu değer test kümesini kullanır.

::: check chk:msel-optimism
1. Bir uyum $\hat y = y$ alır. Eğitim hatası, izi ve iyimserliği nedir?
2. $\operatorname{tr} S$ yerine sıfırdan farklı katsayıların sayısı konduğunda, @thm:msel-cp-unbiased lasso için, en azından burada verilen ispat açısından, neden geçerli olmaz?
3. $n = 1199$ ve $\hat\sigma^2 = 0.416$ ile iki modelin Cp değerleri 0.001 farklıdır. Cp'si küçük olan modeli yeğler miydiniz?
:::
