---
title: Birkaç ortalamayı karşılaştırmak
source: content/P2-statistics/11-analysis-of-variance/01-anova-one-way.md
source_hash: "6bf40da8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan'ın sorusu, benzerleri arasında yalnızca biridir. Bir doktor üç tedaviyi, bir mühendis dört alaşımı, bir öğretmen kesirleri öğretmenin beş yolunu karşılaştırır. Her durumda $k$ birim grubu $k$ işlem görür ve biz işlemlerin ortalama yanıtı değiştirip değiştirmediğini bilmek isteriz. S22'de bu türden deneylerle ve işlemleri rastgele vermenin nedeniyle karşılaştık.

## Model

$i$ grubundaki $j$ biriminin yanıtını $Y_{ij}$ ile yazın; burada $i = 1, \ldots, k$ ve $j = 1, \ldots, n_i$. Birimlerin toplam sayısı $N = n_1 + \cdots + n_k$ olur.

::: definition def:anova-one-way-model (Tek yönlü model)
Şu modele **tek yönlü varyans analizi** (one-way analysis of variance) modeli denir:
$$ Y_{ij} = \mu + \alpha_i + \varepsilon_{ij} , \qquad i = 1, \ldots, k , \quad j = 1, \ldots, n_i , $$ {#eq:anova-one-way}
burada $\varepsilon_{ij}$ hataları bağımsız ve $\mathcal{N}(0, \sigma^2)$ dağılımlıdır, parametreler de $\sum_i n_i\alpha_i = 0$ yan koşulunu sağlar. $\alpha_i$ sayısına $i$ grubunun **işlem etkisi** (treatment effect) denir, $\mu_i = \mu + \alpha_i$ ise $i$ grubunun ortalamasıdır.
:::

::: lean def:anova-one-way-model
:::

$\mu_1, \ldots, \mu_k$ grup ortalamaları $k$ serbest sayıdır. Model onları $k + 1$ parametreyle yazar, bu yüzden $\mu$ ile $\alpha_i$ değerlerini belirlemek için bir koşul gerekir. Yan koşulla birlikte $\mu = \frac1N\sum_i n_i\mu_i$, grup ortalamalarının ağırlıklı ortalamasıdır ve $\alpha_i = \mu_i - \mu$ olur. Model, grupların yalnızca ortalamalarıyla farklılaştığını varsayar: $\sigma^2$ varyansı bütün gruplarda aynıdır. @sec:anova-assumptions bunu kontrol eder.

Canan'ın sorusu şu sıfır hipotezidir:
$$ H_0 : \alpha_1 = \cdots = \alpha_k = 0 , $$
yani $\mu_1 = \cdots = \mu_k$. Alternatif hipotez, en az iki ortalamanın farklı olduğudur.

## Kestirimler

$i$ grubunun ortalaması için $\overline{Y}_{i\cdot} = \frac{1}{n_i}\sum_j Y_{ij}$, genel ortalama için $\overline{Y}_{\cdot\cdot} = \frac1N\sum_{i,j} Y_{ij}$ yazın. Nokta, ortalaması alınan indisi gösterir. $\sum_{i,j}(Y_{ij} - \mu_i)^2$ toplamı her grup için bir tane olmak üzere $k$ toplama ayrılır ve $i$ grubunun toplamı $\mu_i = \overline{Y}_{i\cdot}$ olduğunda en küçüktür. Böylece en küçük kareler kestirimleri şunlardır:
$$ \hat\mu_i = \overline{Y}_{i\cdot} , \qquad \hat\mu = \overline{Y}_{\cdot\cdot} , \qquad \hat\alpha_i = \overline{Y}_{i\cdot} - \overline{Y}_{\cdot\cdot} . $$
Bunlar yan koşulu sağlar, çünkü $\sum_i n_i\overline{Y}_{i\cdot} = N\overline{Y}_{\cdot\cdot}$. Her $\hat\mu_i$ yansızdır ve varyansı $\frac{\sigma^2}{n_i}$'dir.

::: example ex:anova-lan-estimates (Canan'ın kestirimleri)
Canan'ın kg cinsinden hasadı şöyle: A: 20, 22, 19, 23, 21; B: 24, 26, 23, 25, 27; C: 22, 20, 24, 21, 23; D: 27, 24, 29, 26, 24. Grup ortalamaları 21, 25, 22 ve 26'dır, genel ortalama 23.5'tir. Kestirilen etkiler $\hat\alpha = (-2.5, 1.5, -1.5, 2.5)$ olur ve toplamları 0'dır.
:::

::: example ex:anova-unequal-groups (Eşit büyüklükte olmayan gruplar)
Bir öğretmen üç yöntemi 4, 8 ve 12 öğrencilik sınıflarda dener. Ortalama puanlar 60, 66 ve 72'dir. Genel ortalama $\frac{4 \cdot 60 + 8 \cdot 66 + 12 \cdot 72}{24} = 68$ olur; üç grup ortalamasının sade ortalaması olan 66 değildir. Etkiler $\hat\alpha = (-8, -2, 4)$'tür ve $4 \cdot (-8) + 8 \cdot (-2) + 12 \cdot 4 = 0$ olur. $\mu_1$ kestirimi en az duyarlı olandır; varyansı $\frac{\sigma^2}{4}$'tür ve $\hat\mu_3$'ün varyansının üç katıdır.
:::

Başka kitaplar $\sum_i \alpha_i = 0$ yan koşulunu kullanır; bu koşul $\mu$'yü $\mu_i$ değerlerinin sade ortalaması yapar. Öğretmen için bu koşul $\mu = 66$ ve $(-6, 0, 6)$ etkilerini verir. İki koşul aynı $\mu_i$ grup ortalamalarını verir ve aşağıdaki $H_0$ testi yalnızca bunlara bağlıdır. Gruplar eşit büyüklükteyse iki koşul birbiriyle örtüşür.

## Neden birçok t testi değil

Canan, grupları ikişer ikişer, @prop:hyt-two-sample içindeki iki örneklem $t$ testiyle karşılaştırabilirdi. $k = 4$ için $\binom42 = 6$ çift vardır. Her testin düzeyi 0.05'tir ama altı testten en az birinin ret vermesi olasılığı daha büyüktür. Bu olasılık, @def:hyt-fwer içindeki [[family-wise-error-rate|aile bazında hata oranı]]dır.

::: pitfall pit:anova-many-t-tests (Birçok t testi, olmayan farkları bulur)
Ortalamaları eşit, her biri 5 birimlik dört gruptan oluşan 20 000 veri kümesi simüle ettik ve her birine 0.05 düzeyinde altı $t$ testi uyguladık. Veri kümelerinin $\%20.5$'inde en az bir test ret verdi. On grup ve 45 çiftle bu oran $\%63$'e çıktı. Grup sayısı arttıkça bir “fark” bulmamız daha da kesinleşir.
:::

Altı test bağımlıdır, çünkü her grup ortalaması üçüne girer; bu yüzden oran $1 - 0.95^6 = 0.26$'nın altındadır. Yine de nominal düzeyin dört katıdır. Varyans analizi, bütün veriye tek bir soru sorar ve testin düzeyi kesin olarak $\alpha$'dır. Test ret verdiğinde @sec:anova-contrasts, aile bazında hata oranını kontrol ederek hangi ortalamaların farklı olduğunu söyler.

::: check chk:anova-one-way
1. Bir çalışmada 4, 6 ve 10 birimlik 3 grup vardır. $N$'yi ve modelin $\mu_1, \mu_2, \mu_3, \sigma^2$ parametrelerinin sayısını bulun.
2. Grup ortalamaları 10, 12 ve 15'tir. $\sum_i n_i\alpha_i = 0$ yan koşuluyla $\hat\mu$ ve $\hat\alpha_i$ değerlerini bulun.
3. Yan koşul neden gereklidir?
:::
