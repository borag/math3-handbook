---
title: Sıra istatistikleri ve kantiller
source: content/P2-statistics/01-descriptive-statistics/03-desc-order.md
source_hash: "bcbcd2ba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ortanca, kırpılmış ortalama, çeyrekler ve ortanca mutlak sapma hep sıralanmış veriden başlar. Bu kısım örneklemin kendisini sıralıyor, sıralanmış her değerin dağılımını buluyor ve kutu grafiği ile kantil grafiklerinin kullandığı örneklem kantillerini tanımlıyor.

## Sıralanmış örneklem

::: definition def:desc-order-statistics (Sıra istatistikleri)
$X_1, \ldots, X_n$ bir örneklem olsun. Her $\omega$ sonucu için $X_1(\omega), \ldots, X_n(\omega)$ sayılarını tekrar eden değerleri koruyarak artan sırada dizin ve bunların $k$-inci olanına $X_{(k)}(\omega)$ deyin. $X_{(1)} \le X_{(2)} \le \cdots \le X_{(n)}$ rastgele değişkenlerinin her birine örneklemin bir **sıra istatistiği** (order statistic) denir.
:::

::: lean def:desc-order-statistics
:::

İlki minimum, sonuncusu maksimumdur: $X_{(1)} = \min_i X_i$ ve $X_{(n)} = \max_i X_i$. Her $X_{(k)}$ bir rastgele değişkendir, çünkü $\{X_{(k)} \le x\}$ olayı “$X_i$'lerden en az $k$ tanesi en çok $x$'tir” olayıdır; bu da $\{X_i \le x\}$ olaylarının ve tümleyenlerinin kesişimlerinin sonlu bir birleşimidir. Aynı betimleme $X_{(k)}$'nın dağılımını da verir.

::: proposition prop:desc-order-statistic-cdf (Bir sıra istatistiğinin dağılımı)
$X_1, \ldots, X_n$, $F$'den alınmış bir b.a.d. örneklem ve $1 \le k \le n$ olsun. Her gerçek $x$ için
$$ \mathbb{P}(X_{(k)} \le x) = \sum_{j = k}^{n} \binom{n}{j} F(x)^j \bigl(1 - F(x)\bigr)^{n - j} . $$
Özel olarak maksimumun dağılım fonksiyonu $F(x)^n$, minimumun dağılım fonksiyonu $1 - (1 - F(x))^n$'dir.
:::

::: proof
$x$'i sabitleyin ve $N(x) = \sum_{i=1}^n \mathbf{1}\{X_i \le x\}$ olsun; bu, örneklem değerlerinden en çok $x$ olanların sayısıdır. Göstergeler @def:independent-random-variables gereğince bağımsızdır ve her biri $F(x)$ olasılığıyla 1 değerini alır. Demek ki $N(x)$, $n$ ve $F(x)$ parametreli [[binomial-distribution|binom dağılımına]] sahiptir. $k$-inci en küçük değer, ancak ve ancak en az $k$ değer en çok $x$ ise en çok $x$'tir. Bu yüzden $\mathbb{P}(X_{(k)} \le x) = \mathbb{P}(N(x) \ge k)$ olur; bu da yukarıdaki toplamdır. $k = n$ için toplamın tek terimi vardır: $F(x)^n$. $k = 1$ için toplam $1 - \mathbb{P}(N(x) = 0) = 1 - (1 - F(x))^n$ olur.
:::

::: lean prop:desc-order-statistic-cdf
:::

$F$'nin bir $f$ yoğunluğu varsa toplamın $x$'e göre türevi alınabilir. Terimler, P1 Bölüm 6'daki bir alıştırmada olduğu gibi teleskopik olarak sadeleşir ve $X_{(k)}$'nın yoğunluğu şudur:
$$ f_{(k)}(x) = n \binom{n - 1}{k - 1} F(x)^{k - 1} \bigl(1 - F(x)\bigr)^{n - k} f(x) . $$
Formülün doğrudan bir okunuşu vardır. $n$ değerden biri $x$'in yakınına düşer ve bu, $n f(x)$ çarpanını verir. Öbür $n - 1$ değerden $k - 1$ tanesi $x$'in altına, $n - k$ tanesi üstüne düşer. $(0, 1)$ üzerindeki düzgün dağılım için $F(x) = x$ olur ve $U_{(k)}$, ortalaması $\frac{k}{n + 1}$ olan $\operatorname{Beta}(k, n + 1 - k)$ beta dağılımına sahiptir. @fig:desc-order-stats içindeki resim bu yoğunlukları $n = 10$ için gösteriyor.

::: figure fig:desc-order-stats {fig=p2-desc-order-stats width=1}
$(0, 1)$ üzerinde 10 bağımsız düzgün değerin $U_{(1)}, U_{(3)}, U_{(5)}, U_{(8)}$ ve $U_{(10)}$ sıra istatistiklerinin yoğunlukları. $U_{(k)}$'nın yoğunluğu $\operatorname{Beta}(k, 11 - k)$ yoğunluğudur ve ortalaması $\frac{k}{11}$ eksen üzerinde işaretlidir. Uç değerler uçlara yakın yığılır.
:::

Düzgün durum her sürekli durumu verir. $F$ sürekliyse $F(X_1), \ldots, F(X_n)$ bağımsızdır ve $(0, 1)$ üzerinde düzgündür. Bu, P1'deki ters dönüşüm teoreminin (@thm:inverse-transform) 2. maddesidir. $F$ azalmadığı için sırayı korur ve $F(X_{(k)})$, $U_{(k)}$'nın dağılımına sahiptir. Dolayısıyla ortalama olarak $X_{(k)}$, $F$'nin $\frac{k}{n + 1}$ olduğu yerde durur. Kısım 7 bunu, sıralanmış veriyi bir modelin kantillerine karşı çizmek için kullanır.

::: example ex:desc-median-of-five (Beş değerin ortancası)
$X_1, \ldots, X_5$, ortancası $m$ olan sürekli bir $F$'den b.a.d. olsun, yani $F(m) = \frac12$ olsun. Burada $N(m)$, $n = 5$ ve $p = \frac12$ ile binom dağılımlıdır. Örneklem ortancası $X_{(3)}$, $N(m) \le 2$ olduğunda $m$'nin üstündedir ve bunun olasılığı $\frac{1 + 5 + 10}{32} = \frac12$'dir. Gerçek ortanca, $N(m) = 0$ veya $N(m) = 5$ olduğunda $[X_{(1)}, X_{(5)}]$ aralığının dışında kalır ve bunun olasılığı $\frac{2}{32}$'dir. Yani $[X_{(1)}, X_{(5)}]$ aralığı, $F$ ne olursa olsun, $m$'yi $\frac{15}{16}$ olasılıkla içerir. Bölüm 8 ortanca için aralıkları bu yolla kurar.
:::

## Örneklem kantilleri

$F$'nin $p$ mertebesinden bir kantili, dağılımın $p$ payının kendisinde ya da altında kaldığı bir noktadır. P1'deki kantil fonksiyonu böyle noktaların en küçüğünü seçer: $F^{-1}(p) = \inf\{x : F(x) \ge p\}$. Aynı kural veriye uygulanınca, verinin kantili için birinci kuralı verir.

::: definition def:desc-sample-quantile (Örneklem kantili)
$0 < p \le 1$ olsun. $p$ mertebesinden **örneklem kantili** (sample quantile), $k = \lceil np \rceil$ olmak üzere $X_{(k)}$ değeridir: örneklemin en az $p$ payının kendisinde ya da altında kaldığı en küçük örneklem değeridir.
:::

::: lean def:desc-sample-quantile
:::

İstatistik programları, sıra istatistikleri arasında aradeğerleme yapan başka kurallar kullanır. Rob Hyndman ve Yanan Fan kullanımda olan dokuz kural saydı [@hyndman1996]. Yaygın bir kural $x_{(k)}$ değerini $\frac{k - 1}{n - 1}$ mertebesine koyar ve bu noktaları doğru parçalarıyla birleştirir:

```go file=examples/P2/describe/describe.go region=linear
h := float64(n-1) * p // the place, counted from 0
k := int(math.Floor(h))
if k >= n-1 {
    return sorted[n-1]
}
return sorted[k] + (h-float64(k))*(sorted[k+1]-sorted[k])
```

S13'teki okul kuralı, yani her yarının ortancası, çeyrekler için üçüncü bir kuraldır. @fig:desc-quantile-conventions içindeki resim ilk ikisini küçük bir örneklemde karşılaştırıyor, tablo ise üçünü de $1, 2, \ldots, 100$ değerlerinde karşılaştırıyor.

| | mertebe $0.25$ | mertebe $0.5$ | mertebe $0.75$ |
| --- | --- | --- | --- |
| $X_{(\lceil np \rceil)}$ | 25 | 50 | 75 |
| doğrusal | 25.75 | 50.5 | 75.25 |
| okul (yarılar) | 25.5 | 50.5 | 75.5 |

::: figure fig:desc-quantile-conventions {fig=p2-desc-quantile-conventions width=1}
1, 2, 4, 7, 11 verisinin iki örneklem kantil fonksiyonu. Basamak fonksiyonu $p \mapsto x_{(\lceil 5p \rceil)}$ fonksiyonudur, soldan süreklidir ve $\frac15$'in her katında bir sıçrama yapar. Kırık çizgi $(\frac{k-1}{4}, x_{(k)})$ noktalarını birleştirir. $p = \frac12$ için ikisi de 4 verir; $p = 0.3$ için basamak fonksiyonu 2, kırık çizgi 2.4 verir.
:::

::: pitfall pit:desc-quantile-convention (İki program, iki çeyrek)
Uyku verileri için okul kuralı $Q_1 = 1.0$ ve $Q_3 = 1.8$ verir. Paketin doğrusal kuralı 1.05 ve 1.7 verir, $\lceil np \rceil$ ise 1.0 ve 1.8 verir. İki kaynaktan gelen çeyrekleri karşılaştırmadan önce aynı kuralı kullandıklarını kontrol edin.
:::

## Kutu grafiği

S13'teki beş sayı özeti $x_{(1)}$, $Q_1$, ortanca, $Q_3$ ve $x_{(n)}$ değerlerini listeler. John Tukey bunu kutu grafiği olarak çizdi [@tukey1977]. Kutu $Q_1$'den $Q_3$'e uzanır ve içindeki bir çizgi ortancayı işaretler. Sınırlar, $Q_1$'in altında ve $Q_3$'ün üstünde $1.5 (Q_3 - Q_1)$ uzaklıktadır. Bıyıklar, sınırların içindeki en uç değerlere kadar uzanır ve sınırların dışındaki her değer bir nokta olarak çizilir.

Uyku verilerinde kutu 1.0'dan 1.8'e uzanır ve sınırlar $1.0 - 1.2 = -0.2$ ve $1.8 + 1.2 = 3.0$ noktalarındadır. 4.6 değeri dışarıda kalır, bu yüzden @fig:desc-opening içindeki kutu grafiği onu bir nokta olarak çizer.

::: check chk:desc-order
1. $X_1, X_2, X_3$, $(0, 1)$ üzerinde b.a.d. ve düzgün olsun. $\mathbb{P}(X_{(3)} \le \frac12)$ ve $\mathbb{P}(X_{(2)} \le \frac12)$ değerlerini bulun.
2. 5, 1, 4, 2, 3 verisinin $0.2$ ve $0.9$ mertebesinden örneklem kantillerini hem tanımla hem doğrusal kuralla bulun.
3. 2, 3, 3, 4, 5, 6, 30 verisinin beş sayı özetini ve sınırlarını bulun. Hangi değerler sınırların dışında kalır?
:::
