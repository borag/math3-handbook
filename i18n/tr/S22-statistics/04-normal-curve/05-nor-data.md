---
title: "Normale yakın veriler"
source: content/S22-statistics/04-normal-curve/05-nor-data.md
source_hash: "8fcbdab3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Normal eğri bir modeldir. Bazı dağılımlar onu yakından izler, bazıları ise hiç izlemez. Bu kısımda normal eğriyi bir binom dağılımıyla, normale yakın bir örnek listeyle ve normale yakın olmayan bir örnek listeyle karşılaştırıyoruz.

## Başarı sayıları

$X$, hilesiz bir madenî paranın 100 atışındaki tura sayısı olsun. S21'e göre $X$'in ortalaması $np = 50$, standart sapması $\sqrt{np(1 - p)} = \sqrt{25} = 5$'tir. @fig:nor-opening içindeki resimde her $k$ sayısının sütunu, $k - \frac12$ ile $k + \frac12$ arasındaki aralığın üzerinde durur ve yüksekliği $P(X = k)$'dır.

::: proposition prop:nor-bars (Sütunların alanları olarak olasılıklar)
$X$ doğal sayı değerleri alsın ve her $k$ için $k - \frac12$ ile $k + \frac12$ arasına yüksekliği $P(X = k)$ olan bir sütun çizilsin. O zaman $a \le b$ olan doğal sayılar için $P(a \le X \le b)$ olasılığı, $a - \frac12$ ile $b + \frac12$ arasındaki aralığın üzerindeki sütunların alanıdır.
:::

::: proof
Her sütunun genişliği 1'dir, bu yüzden alanı yüksekliği $P(X = k)$'ya eşittir. $a - \frac12$ ile $b + \frac12$ arasındaki aralığın üzerindeki sütunlar tam olarak $k = a, a + 1, \dots, b$ sütunlarıdır ve üst üste binmezler. Bu $k$ değerleri için $X = k$ olayları ayrıktır, bu yüzden olasılıklarının toplamı $P(a \le X \le b)$'dir.
:::

Bu nedenle normal eğriyi sütunlarla karşılaştırmak için alanı $a$ ile $b$ arasında değil, $a - \frac12$ ile $b + \frac12$ arasında almalıyız. Yarım birimlik bu kaydırmaya **süreklilik düzeltmesi** denir.

::: example ex:nor-coin (100 atışta tura sayısı)
(a) $45 \le X \le 55$ için, ortalaması 50 ve standart sapması 5 olan normal eğrinin altında 44.5 ile 55.5 arasındaki alanı alırız. Uçlar için $z = \pm\frac{5.5}{5} = \pm 1.1$ olur, bu yüzden alan $2\Phi(1.1) - 1 = 2 \times 0.8643 - 1 = 0.7286$'dır. Tam binom değeri 0.7287'dir. Düzeltme olmadan $z = \pm 1$ alır ve 0.6827 buluruz. Bu, gerçek değerden çok uzaktır.

(b) $X \ge 60$ için 59.5'in sağındaki alanı alırız ve $z = \frac{9.5}{5} = 1.9$ olur. Alan $1 - \Phi(1.9) = 1 - 0.9713 = 0.0287$'dir. Tam değer 0.0284'tür.
:::

::: remark rem:nor-de-moivre
Bu iyi sonuçların nedeni de Moivre ve Laplace teoremidir. Başarı olasılığı $p$ sabitken ve deneme sayısı $n$ büyükken, binom dağılımının sütunları ortalaması $np$ ve standart sapması $\sqrt{np(1 - p)}$ olan normal eğriyi izler. Bu teorem, Bölüm 8'deki merkezî limit teoreminin özel bir durumudur ve bu kitap onu ispatsız kullanır. Yaygın bir pratik kural, en az 10 beklenen başarı ve en az 10 beklenen başarısızlık ister, yani $np \ge 10$ ve $n(1 - p) \ge 10$ olmalıdır [@diez2019].
:::

::: pitfall pit:nor-small-p (Seyrek bir başarı)
$n = 20$ ve $p = 0.05$ için beklenen başarı sayısı $np = 1$'dir ve 10'un çok altındadır. Dağılım çarpıktır: $P(X = 0) = 0.3585$ ve $P(X = 1) = 0.3774$'tür, 1'den sonra sütunlar sağa doğru azalır. Ortalaması 1 ve standart sapması $\sqrt{0.95} \approx 0.975$ olan normal eğri, $-0.5$'in solunda, yani olamayacak negatif sayılar üzerinde $\Phi(-1.54) \approx 0.062$ alan bırakır. Burada normal eğriyi kullanmayın.
:::

## Veri listeleri

Bir veri listesi için elimizde bir teorem yoktur. Listeyi, ortalaması ve standart sapması listeninkilerle aynı olan normal eğriyle karşılaştırır ve sonuca bakarız.

::: example ex:nor-heights (Normale yakın bir liste)
20 öğrencinin boyları cm cinsinden 156, 160, 162, 164, 165, 166, 167, 168, 169, 170, 170, 171, 172, 173, 174, 176, 178, 180, 184 ve 185'tir. Bu sayılar gerçek değildir, örnek için seçilmiştir. Ortalama $\bar{x} = 170.5$ cm, ortanca 170 cm ve standart sapma ($n$ böleniyle) $\sigma \approx 7.41$ cm'dir.

Ortalamadan en çok bir standart sapma uzakta, yani 163.1 ile 177.9 cm arasında, 20 boyun 13'ü yer alır. Bu %65'tir. En çok iki standart sapma uzakta, yani 155.7 ile 185.3 cm arasında, 20 boyun hepsi yer alır. Normal eğri %68 ve %95 öngörür. 20 değer için bunlar iyi uyumlardır: ilk aralığa bir boy daha girseydi %70 olurdu. Ortalama ile ortanca birbirine yakındır, tıpkı simetrik bir eğride olduğu gibi. @fig:nor-shapes (a) histogramı normal eğriyle birlikte gösterir.
:::

::: figure fig:nor-shapes {fig=s22-nor-shapes width=0.95}
Yoğunluk ölçeğinde 20 değerlik iki örnek liste ve her birinin kendi ortalamasına ve standart sapmasına göre çizilmiş normal eğrisi. (a) Boylar: eğri sütunları izler. (b) Bekleme süreleri: sütunlar sağa çarpıktır ve eğri 0'ın altına taşar.
:::

::: example ex:nor-waits (Normalden uzak bir liste)
Bir kliniğe gelen 20 hastanın bekleme süreleri dakika cinsinden 2, 3, 3, 4, 4, 5, 5, 5, 6, 6, 7, 8, 9, 10, 12, 14, 17, 21, 26 ve 33'tür. Bu sayılar gerçek değildir, örnek için seçilmiştir. Ortalama 10 dakika, ortanca 6.5 dakika ve standart sapma yaklaşık 8.15 dakikadır.

Ortalamadan en çok bir standart sapma uzakta, yani 1.85 ile 18.15 dakika arasında, 20 sürenin 17'si yer alır. Bu %85'tir, %68 değil. Ortalama, ortancanın çok sağındadır. Bu, sağda uzun bir kuyruk olduğunun işaretidir. Ortalaması 10 ve standart sapması 8.15 olan normal eğri, 0'ın solunda $\Phi(-1.23) \approx 0.11$ alan bırakır. Yani hastaların %11'inin negatif süre beklediğini öngörür. @fig:nor-shapes (b) uyumsuzluğu gösterir. Bu liste için normal model yanlıştır.
:::

Bu iki örnek kısa bir test önerir. Bir listenin histogramı yaklaşık simetrikse, tek tepesi varsa ve ortalaması ile ortancası birbirine yakınsa liste normale yakındır. Ayrıca değerlerin yaklaşık %68'i ortalamadan en çok bir, %95'i en çok iki standart sapma uzakta yer alır. Negatif olamayan değerlerden oluşan ve standart sapması ortalaması kadar büyük olan bir liste normale yakın olamaz: normal eğri 0'ın altında büyük bir alan bırakırdı. Bölüm 5'te buna çeyreklerle yapılan bir test ekleyeceğiz.

::: pitfall pit:nor-everything-normal (Her veri normal değildir)
“Normal” sözcüğü, diğer dağılımların tuhaf olduğunu düşündürür. Öyle değildir. Alt sınırı 0 olan ve üst sınırı bulunmayan bir liste, örneğin yukarıdaki bekleme süreleri, çoğu zaman sağa çarpıktır. Normal eğriyi yalnızca histograma baktıktan sonra kullanın.
:::

::: check chk:nor-data
1. Hilesiz bir zar 600 kez atılıyor. Altı gelme sayısının ortalaması 100, standart sapması yaklaşık 9.13'tür. En çok 90 kez altı gelme olasılığını süreklilik düzeltmesiyle tahmin edin.
2. 0 ile 100 arasındaki sınav notlarından oluşan bir listenin ortalaması 85, standart sapması 12'dir. Histogramı normal bir eğriye yakın olabilir mi? 100'ün üstündeki alana bakın.
3. Süreklilik düzeltmesinin sayımlar için gerekli olduğunu ama bir yoğunluk eğrisi için gerekli olmadığını tek cümleyle açıklayın.
:::
