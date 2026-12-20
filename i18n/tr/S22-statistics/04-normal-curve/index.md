---
title: "Normal eğri"
source: content/S22-statistics/04-normal-curve/index.md
source_hash: "b0532097"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hilesiz bir madenî parayı 100 kez atın ve tura sayısını sayın. Tura sayısının 45 ile 55 arasında olma olasılığı nedir? S21'de binom dağılımıyla tanıştınız, bu yüzden cevabı 11 terimli bir toplam olarak yazabilirsiniz:
$$ P(45 \le X \le 55) = \sum_{k=45}^{55} \binom{100}{k} \left(\frac12\right)^{100} . $$
Her terimde 29 ya da 30 basamaklı bir binom katsayısı vardır. Bir bilgisayar toplamı 0.7287 olarak verir. @fig:nor-opening, 30 ile 70 arasındaki tura sayılarının olasılıklarını genişliği 1 olan sütunlar olarak gösteriyor. Böylece her sütunun alanı o sütunun olasılığıdır.

::: figure fig:nor-opening {fig=s22-nor-opening width=0.95}
Hilesiz bir madenî paranın 100 atışında $k$ tura gelme olasılıkları, $k = 30$ ile 70 arasında. Koyu sütunlar 45 ile 55 arasındaki sayılardır ve toplam alanları 0.7287'dir. Düzgün eğri, ortalaması 50 ve standart sapması 5 olan normal eğridir.
:::

Sütunların üst kenarları, çan biçimindeki düzgün bir eğrinin yakınında durur. Bu eğrinin altında 44.5 ile 55.5 arasında kalan alan da, dört ondalık basamağa kadar, 0.7287'dir. Bu alanı kısa bir tablodan alınan tek bir sayıyla bulabiliriz ve büyük binom katsayılarına ihtiyacımız kalmaz. Bu eğri normal eğridir ve bu bölümün konusudur. Madenî para atışlarının sayılarını, bilimdeki birçok ölçümü ve Bölüm 8'de örneklem ortalamasının örneklemden örnekleme nasıl değiştiğini anlatır.

::: note {for=teachers}
Kısım 1, Bölüm 2'deki yoğunluk ölçeğinde çizilmiş histogramı, alanın oran olduğu bir yoğunluk eğrisine dönüştürür. Kısım 2, standart normal eğrinin formülünü verir ve eğrinin biçimini S18'deki $e^x$ kurallarından ispatlar. Formül ve 1'e eşit toplam alan, bir açıklama içinde ispatsız kullanılır. Kısım 3, $\Phi$'yi tanımlar, bir tablo verir ve alanlar için kuralları eğrinin simetrisinden ispatlar. Kısım 4, her normal eğriyi standart eğriden S17'deki dönüşümlerle elde eder ve 68-95-99.7 kuralını ispatlar. Kısım 5, verileri normal eğriyle karşılaştırır. Sık yapılan hata, eğrinin bir yüksekliğini olasılık sanmaktır. Yalnızca alanların oran olduğunu vurgulayın ve her alan sorusuna bir çizimle başlayın.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. yoğunluk eğrisinin ne olduğunu ve altındaki bir alanın neden bir oran olduğunu açıklamak;
2. standart normal eğrinin biçimini söylemek ve eğrinin simetrik olduğunu, 0'da en yüksek değeri aldığını ve iki yanda azaldığını ispatlamak;
3. standart normal eğrinin altındaki alanları $\Phi$ tablosu ile $\Phi(-z) = 1 - \Phi(z)$ ve $\Phi(b) - \Phi(a)$ kurallarıyla bulmak;
4. ortalaması ve standart sapması herhangi bir değer olan bir normal eğrinin altındaki alanları bulmak ve 68-95-99.7 kuralını kullanmak;
5. bir veri listesinin normale yakın olup olmadığına karar vermek ve bazı listelerin neden normal olmadığını söylemek.

## Başlamadan önce

Bölüm 2'den, bir sütunun alanının içindeki verilerin oranı olduğu, yoğunluk ölçeğinde çizilmiş histogramlar gerekir. Bölüm 3'ten bir listenin $\bar{x}$ ortalaması ve $\sigma$ standart sapması gerekir. S18'den $e$ sayısı ve $b > 1$ için $b^x$ grafiğinin biçimi gerekir (@thm:expf-shape). S17'den grafiklerin dönüşümleri gerekir (@thm:tr-horizontal, @thm:tr-vertical-stretch, @thm:tr-horizontal-stretch, @thm:tr-combined). S21'den, ortalaması $np$ ve standart sapması $\sqrt{np(1 - p)}$ olan binom dağılımı gerekir.
