---
title: İstatistikler ve dağılımları
source: content/P2-statistics/02-sampling-laws/01-sdist-statistics.md
source_hash: "6e87866e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan, büyük bir sevkiyattan 16 torba pirinci tartıyor ve ortalama ağırlığı hesaplıyor. Bulduğu sayı, hangi 16 torbayı seçtiğine bağlıdır. Başka 16 torba başka bir ortalama verir. Canan tartmadan önce ortalama bir rastgele değişkendir ve bir dağılımı vardır. Bu dağılım Canan'a, kendi ortalamasının bütün sevkiyatın ortalamasından ne kadar uzak olabileceğini söyler.

## İstatistikler

Örneklem, $X_1, \ldots, X_n$ rastgele değişkenlerinin bir listesidir. Bu kitabın çoğunda $X_i$ değişkenleri bağımsızdır ve hepsinin dağılımı aynıdır: evrenin dağılımı. Böyle bir örnekleme b.a.d. (bağımsız ve aynı dağılımlı) örneklem deriz. Dağılımın, ortalaması $\mu$ ve varyansı $\sigma^2$ gibi bilinmeyen sayıları vardır. Bu sayılar parametrelerdir.

::: definition def:sdist-statistic (İstatistik)
$X_1, \ldots, X_n$ bir örneklem olsun. $g$, $\mathbb{R}^n$'den $\mathbb{R}^m$'ye giden ve bilinmeyen parametrelere bağlı olmayan sabit bir fonksiyon olmak üzere, $T = g(X_1, \ldots, X_n)$ rastgele değişkenine **istatistik** (statistic) denir.
:::

::: lean def:sdist-statistic
:::

İstatistik, veriyi gördüğümüzde hesaplayabileceğimiz bir sayı ya da sayı listesidir. Bölüm 1'deki örneklem ortalaması ve [[sample-variance|örneklem varyansı]] (@def:desc-sample-variance) istatistiklerdir:
$$ \overline{X} = \frac1n \sum_{i=1}^n X_i , \qquad S^2 = \frac{1}{n - 1} \sum_{i=1}^n (X_i - \overline{X})^2 . $$ {#eq:sdist-mean-variance}
En büyük değer $\max_i X_i$, ortanca ve $(\overline{X}, S^2)$ ikilisi de öyledir. Örneklem büyüklüğünü belirtmemiz gerektiğinde $\overline{X}_n$ ve $S_n^2$ yazarız. $g$ fonksiyonu ölçülebilir olmalıdır; bu kitaptaki bütün fonksiyonlar öyledir.

::: definition def:sdist-sampling-distribution (Örnekleme dağılımı)
Bir $T$ istatistiğinin **örnekleme dağılımı** (sampling distribution), $T$'nin bir rastgele değişken olarak dağılımıdır: değer kümeleri $B$ için $\mathbb{P}(T \in B)$ olasılıkları.
:::

::: lean def:sdist-sampling-distribution
:::

Örnekleme dağılımı, örneklemin dağılımına ve $n$'ye bağlıdır. Sabit bir dağılım için $T$'nin bir örneklemden ötekine nasıl değiştiğini söyler.

::: pitfall pit:sdist-statistic-parameter (Bir istatistik bilinmeyen parametre içeremez)
$\frac{\overline{X} - \mu}{\sigma / \sqrt n}$ niceliği bir rastgele değişkendir ama $\mu$ ya da $\sigma$ bilinmiyorsa bir istatistik değildir: onu veriden hesaplayamayız. Bu tür nicelikleri sık kullanırız, çünkü istatistiğin dağılımı bilinmediğinde bile onların dağılımı çoğu zaman bilinir. Bölüm 5 bunlara pivot der.
:::

## Örneklem ortalamasının ortalaması ve varyansı

Sonraki iki sonuç, varyansı sonlu olan her dağılım için geçerlidir. Normal dağılım gerektirmezler.

::: proposition prop:sdist-mean-of-mean (Örneklem ortalamasının ortalaması ve varyansı)
$X_1, \ldots, X_n$ b.a.d. olsun, ortalamaları $\mu$ ve varyansları $\sigma^2 < \infty$ olsun. O zaman
$$ \mathbb{E}[\overline{X}] = \mu , \qquad \operatorname{Var}(\overline{X}) = \frac{\sigma^2}{n} . $$
:::

::: proof
Beklenen değer doğrusaldır, bu yüzden $\mathbb{E}[\overline{X}] = \frac1n \sum_i \mathbb{E}[X_i] = \frac{n\mu}{n} = \mu$. $X_i$ değişkenleri bağımsızdır, bu yüzden toplamlarının varyansı varyansların toplamıdır (@thm:variance-of-sum). $\operatorname{Var}(cY) = c^2 \operatorname{Var}(Y)$ ile,
$$ \operatorname{Var}(\overline{X}) = \frac{1}{n^2} \sum_{i=1}^n \operatorname{Var}(X_i) = \frac{n\sigma^2}{n^2} = \frac{\sigma^2}{n} . $$
:::

::: lean prop:sdist-mean-of-mean
:::

P1 bu sonuçla @ex:jd-sample-mean olarak karşılaşmıştı. $\overline{X}$'in standart sapması $\frac{\sigma}{\sqrt n}$'dir, yani ortalamanın standart hatasıdır. Standart hatayı yarıya indirmek için Canan'ın torba sayısını dört katına çıkarması gerekir.

::: proposition prop:sdist-unbiased-s2 (Örneklem varyansı yansızdır)
$X_1, \ldots, X_n$ b.a.d. olsun, varyansları $\sigma^2 < \infty$ olsun ve $n \ge 2$ olsun. O zaman $\mathbb{E}[S^2] = \sigma^2$.
:::

::: proof
Ortalama $\mu$ olsun. $X_i - \mu = (X_i - \overline{X}) + (\overline{X} - \mu)$ yazın, karesini alın ve $i$ üzerinden toplayın. Çapraz terimlerin toplamı $2(\overline{X} - \mu) \sum_i (X_i - \overline{X}) = 0$ olur, çünkü $\sum_i (X_i - \overline{X}) = n\overline{X} - n\overline{X} = 0$. Böylece
$$ \sum_{i=1}^n (X_i - \overline{X})^2 = \sum_{i=1}^n (X_i - \mu)^2 - n (\overline{X} - \mu)^2 . $$ {#eq:sdist-sum-squares}
Beklenen değerleri alın. Her $\mathbb{E}[(X_i - \mu)^2]$ değeri $\sigma^2$'dir ve @prop:sdist-mean-of-mean gereğince $\mathbb{E}[(\overline{X} - \mu)^2] = \operatorname{Var}(\overline{X}) = \frac{\sigma^2}{n}$'dir. Sağ tarafın ortalaması $n\sigma^2 - \sigma^2 = (n - 1)\sigma^2$ olur. $n - 1$'e bölün.
:::

::: lean prop:sdist-unbiased-s2
:::

İspat, $n - 1$ bölenini açıklar. Verinin ortasında duran $\overline{X}$'ten sapmalar, ortalama olarak $\mu$'dan sapmalardan daha küçüktür. Kayıp, $n$ terimin her biri için $\overline{X}$'in bir varyansı kadardır, yani toplam $\sigma^2$. Bölüm 3, ortalaması doğru olan bir kestiriciye yansız der.

::: example ex:sdist-two-dice (İki zarın ortalamasının kesin dağılımı)
Minh hilesiz bir zarı iki kez atıyor. $\overline{X} = \frac{X_1 + X_2}{2}$ ortalaması $1, 1.5, \ldots, 6$ değerlerini alır. 36 sonucun hepsi eşit olasılıklıdır ve toplamı $s$ olan sonuçların sayısı $6 - |s - 7|$'dir, bu yüzden
$$ \mathbb{P}\Big(\overline{X} = \frac{s}{2}\Big) = \frac{6 - |s - 7|}{36} , \qquad s = 2, \ldots, 12 . $$
Bütün örnekleme dağılımı budur: tepesi 3.5'te olan bir çadır. Tek bir zar için $\mu = 3.5$ ve $\sigma^2 = \frac{35}{12}$'dir, bu yüzden @prop:sdist-mean-of-mean gereğince $\mathbb{E}[\overline{X}] = 3.5$ ve $\operatorname{Var}(\overline{X}) = \frac{35}{24} \approx 1.46$ olur. İki sayının örneklem varyansı $S^2 = \frac{(X_1 - X_2)^2}{2}$'dir. @prop:sdist-unbiased-s2 önermesinin söylediği gibi, ortalaması $\frac{35}{12}$'dir.
:::

## Simülasyonla örnekleme dağılımları

İki zar için sonuçları sıralayabilirdik; 16 torba pirinç için sıralayamayız. S22, Bölüm 8'deki gibi, bir bilgisayar dağılımı yine de gösterebilir: $n$ büyüklüğünde bir örneklem çekin, istatistiği hesaplayın, değerini kaydedin ve bunu çok kez tekrarlayın. Değerlerin histogramı, örnekleme dağılımının yoğunluğuna yaklaşır.

@fig:sdist-mean-histograms içindeki resim, üstel örneklemlerin ortalaması için sonucu gösterir. Tek bir çekilişin dağılımı çarpıktır ve sağ kuyruğu uzundur. 4 çekilişin ortalaması daha az çarpıktır ve 16 çekilişin ortalaması bir normal eğriye yakındır. @prop:sdist-mean-of-mean önermesinin öngördüğü gibi, yayılım $\frac{1}{\sqrt n}$ gibi küçülür.

::: figure fig:sdist-mean-histograms {fig=p2-sdist-mean-histograms width=1}
Ortalaması 1 olan üstel dağılımdan, $n = 1, 4, 16$ büyüklüğünde 20 000 örneklem için $\overline{X}$ histogramları. Her panelde eğri, ortalaması 1 ve varyansı $\frac1n$ olan normal yoğunluktur. 20 000 ortalamanın standart sapmaları 1.00, 0.50 ve 0.25'tir. Histogramların çarpıklığı 2.0, 1.0 ve 0.5'tir; bu da $\frac{2}{\sqrt n}$'dir.
:::

Bu olgulardan ikisi her dağılım için geçerlidir: $\overline{X}$'in ortalaması $\mu$'da kalır ve standart sapması $\frac{\sigma}{\sqrt n}$'dir. Biçim ise farklıdır. Merkezî limit teoremi (@thm:clt) gereğince normal biçime yaklaşır, ama her sabit $n$ için örneklemin dağılımına bağlıdır. Bir dağılım ailesi için biçim her $n$ için kesin olarak bilinir: $X_i$ değişkenleri normalse $\overline{X}$ de normaldir. Bölümün geri kalanı normal örneklemler için kesin dağılımları bulur, sonra @sec:sdist-large-samples kısmında herhangi bir dağılımdan gelen büyük örneklemlere döner.

::: check chk:sdist-statistics
1. Ayşe'nin sınıfındaki boyların bilinmeyen ortalaması $\mu$'dur. Şunlardan hangileri istatistiktir: $\overline{X}$, $\overline{X} - \mu$, $\max_i X_i - \min_i X_i$, $\frac{\overline{X}}{S}$?
2. Bir dağılımda $\sigma = 12$'dir. $\overline{X}$'in standart hatasının en çok 1.5 olması için $n$ ne kadar büyük olmalıdır?
3. Tom, $\sigma^2 = 10$ olan bir dağılımdan alınan 5 büyüklüğündeki örneklemler için $\frac1n \sum_i (X_i - \overline{X})^2$ değerini hesaplıyor. İstatistiğinin ortalaması nedir?
:::
