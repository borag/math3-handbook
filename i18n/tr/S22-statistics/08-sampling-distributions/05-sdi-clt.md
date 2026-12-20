---
title: "Normal biçim"
source: content/S22-statistics/08-sampling-distributions/05-sdi-clt.md
source_hash: "81776c7e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 3 ve 4, $\hat{p}$ ve $\bar{x}$ için merkezi ve yayılımı verdi. Olasılıkları hesaplamak için biçime de ihtiyacımız var. Bütün resimlerimizde, bir zar için bile, biçim Bölüm 4'teki normal eğriye yakındı. Bu bir rastlantı değildir.

## Çarpık bir evrenden çana

Bir zarın evreni düzdür. Gerçek evrenlerin çoğu çarpıktır. İşte uydurma bir örnek.

::: example ex:sdi-sport (Spor saatleri)
Uydurma bir okulda öğrenciler haftada tam saat olarak 0 ile 6 saat arasında spor yapıyor. 0, 1, ..., 6 saat için oranlar $0.30, 0.25, 0.15, 0.10, 0.08, 0.07, 0.05$'tir. Ortalama $\mu = 0.25 + 0.30 + 0.30 + 0.32 + 0.35 + 0.30 = 1.82$ saattir ve standart sapma $\sigma \approx 1.81$ saattir. Dağılımın tepesi 0'dadır ve sağda uzun bir kuyruğu vardır.
:::

@fig:sdi-skewed, $n = 1$, 4 ve 16 için $\bar{x}$ değerinin kesin örnekleme dağılımını gösteriyor. $n = 4$ için sağdaki kuyruk daha kısadır. $n = 16$ için çubuklar, merkezi $\mu$ ve standart sapması $\frac{\sigma}{\sqrt{16}} \approx 0.45$ olan normal eğriyi neredeyse izler. Bu genel olarak doğrudur ve olasılığın ana sonuçlarından biridir.

::: figure fig:sdi-skewed {fig=s22-sdi-skewed width=1}
@ex:sdi-sport örneğindeki uydurma okulda ortalama spor saatinin kesin örnekleme dağılımı. (a) $n = 1$, evrenin kendisi. (b) $n = 4$. (c) $n = 16$, ortalaması 1.82 ve standart sapması $\frac{1.81}{4} \approx 0.45$ olan normal eğriyle birlikte. Kesikli çizgi $\mu = 1.82$ değerini işaretler.
:::

::: remark rem:sdi-clt (Merkezî limit teoremi)
Ortalaması $\mu$ ve standart sapması $\sigma > 0$ olan bir evrenden, yerine koyarak, büyüklüğü $n$ olan rastgele örneklemler alın. $n$ büyük olduğunda $\bar{x}$ değerinin örnekleme dağılımı, ortalaması $\mu$ ve standart sapması $\frac{\sigma}{\sqrt{n}}$ olan normal dağılıma yakındır. Özellikle her $z$ için $P\left(\frac{\bar{x} - \mu}{\sigma/\sqrt{n}} \le z\right)$ olasılığı $\Phi(z)$ değerine yakındır ve fark $n$ büyüdükçe 0'a gider. Buna **merkezî limit teoremi** denir. Teoremi ispatsız kullanırız, çünkü ispat bu kitabın sahip olduğundan daha fazla araç ister.
:::

Teorem evrenin biçimi hakkında hiçbir şey söylemez. Boylar, gelirler, spor saatleri ve sıfırlarla birler, örneklem yeterince büyükse hep çan biçimli örneklem ortalamaları verir. Bir örneklem oranı için evren sıfırlardan ve birlerden oluşan bir listedir, bu yüzden teorem $\hat{p}$ için de geçerlidir; merkez $p$, standart sapma $\sqrt{\frac{p(1 - p)}{n}}$ olur.

## Normal eğriden olasılıklar

Merkezî limit teoremiyle, $\hat{p}$ ya da $\bar{x}$ hakkındaki bir olasılık, normal eğrinin altındaki bir alana dönüşür. İstatistikten merkezini çıkarıp standart hatasına bölerek onu bir $z$ puanına çeviririz.

::: example ex:sdi-poll-tail (1000 kişilik bir anket)
Bir kasabada seçmenlerin tam yarısı yeni bir parkı destekliyor. Bir anket 1000 seçmene rastgele soruyor. $\hat{p} \ge 0.52$ olma olasılığı nedir? Burada $\operatorname{SE}(\hat{p}) \approx 0.0158$ olduğundan 0.52'nin $z$ puanı $\frac{0.52 - 0.5}{0.0158} \approx 1.265$ olur. Normal eğri $1 - \Phi(1.265) \approx 0.103$ verir. 520 ya da daha fazla destekçinin kesin binom olasılığı yaklaşık 0.109'dur.
:::

Demek ki gerçek değer %50 iken bir anket, yaklaşık on seferde bir, %52 destek gösterebilir. @fig:sdi-poll kesin dağılımın çubuklarını ve normal eğriyi gösteriyor. Onları birbirinden ayırmak zordur.

::: figure fig:sdi-poll {fig=s22-sdi-poll width=1}
$p = 0.5$ olan 1000 seçmenlik bir anket için $\hat{p}$ değerinin örnekleme dağılımı ve normal eğri. Koyu çubuklar $\hat{p} \ge 0.52$ olan örneklemlerdir. Bunların toplam olasılığı yaklaşık 0.109'dur ve normal eğrinin altında 0.52'nin sağında kalan alan yaklaşık 0.103'tür.
:::

::: proposition prop:sdi-95 (Bir istatistik için %95 kuralı)
Bir istatistiğin örnekleme dağılımı normalse, merkezi $c$ ve standart hatası $\operatorname{SE}$ ise, istatistiğin $c - 1.96\operatorname{SE}$ ile $c + 1.96\operatorname{SE}$ arasında olma olasılığı 0.95'tir.
:::

::: proof
$T$ istatistiği ancak ve ancak $z$ puanı $\frac{T - c}{\operatorname{SE}}$, $-1.96$ ile 1.96 arasındaysa bu aralıktadır. Normal dağılım için bu olasılık, Bölüm 4'te olduğu gibi $\Phi(1.96) - \Phi(-1.96) = 0.95$'tir.
:::

1000 seçmenlik anket için $1.96 \operatorname{SE} \approx 0.031$'dir. Yani bu tür anketlerin yaklaşık %95'inde $\hat{p}$ ile $p$ arasındaki fark en çok 3.1 yüzde puandır. Kesin binom olasılığı yaklaşık 0.946'dır. Bu olgu, Bölüm 9'daki güven aralıklarının temelidir.

## $n$ ne zaman yeterince büyüktür?

Örneklem oranı için yaygın bir kural şudur: $np \ge 10$ ve $n(1 - p) \ge 10$ olduğunda normal eğri iyi bir yaklaşımdır [@diez2019]. Yani en az 10 başarı ve en az 10 başarısızlık bekleriz. Bir örneklem ortalaması için evren ne kadar çarpıksa $n$ o kadar büyük olmalıdır. Bir zar gibi simetrik bir evren için, @fig:sdi-dice içinde görüldüğü gibi çoğu zaman $n = 5$ yeterlidir.

::: pitfall
Nadir bir olay büyük bir örneklem ister. $p = 0.05$ ve $n = 20$ için başarıların $X$ sayısı $0, 1, 2, 3, 4$ değerlerini yaklaşık $0.358, 0.377, 0.189, 0.060, 0.013$ olasılıklarıyla alır. Bu, bir çandan çok uzaktır. Ortalaması 1 ve standart sapması $\sqrt{20 \cdot 0.05 \cdot 0.95} \approx 0.97$ olan normal eğri, imkânsız olan 0'ın altındaki değerlere yaklaşık 0.15 olasılık verir. Burada $np = 1$'dir ve 10'un çok altındadır.
:::

::: check chk:sdi-clt
1. Bir evrenin $\mu = 60$ ve $\sigma = 12$ değerleri var. $n = 36$ olan örneklemler için $\bar{x}$ değerinin 63'ün üzerinde olma olasılığıni normal eğriyle bulun. $\Phi(1.5) \approx 0.933$ değerini kullanın.
2. $n = 50$ ve $p = 0.1$ iken $\hat{p}$ için normal eğri iyi bir yaklaşım mıdır? Pratik kuralı kullanın.
3. $p = 0.5$ olan 1000 seçmenlik bir anket için $\hat{p}$, örneklemlerin yaklaşık %95'inde hangi iki değer arasındadır?
:::
