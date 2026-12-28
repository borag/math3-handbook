---
title: "Toplam sembolü"
source: content/S20-sequences-and-series/06-sigma-notation/index.md
source_hash: "529217f3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tom, ilk 20 kare sayının toplamını, yani $1 + 4 + 9 + 16 + \dots + 400$ toplamını yazmak istiyor. Bütün terimleri yazarsa toplam iki satırı doldurur. Yalnızca birkaç terimi ve üç nokta yazarsa okuyucu kuralı tahmin etmek zorunda kalır. Matematikçiler bu toplamı tek ve kısa bir satırda, $\sum_{k=1}^{20} k^2$ olarak yazar. Bu satır her terimi, hiçbir belirsizlik bırakmadan verir. Parçaları ne anlama gelir ve onunla nasıl hesap yaparız?

::: figure fig:sig-opening {fig=s20-sig-opening width=0.9}
20 çubuk olarak gösterilmiş $1, 4, 9, \dots, 400$ kare sayıları. $k$ konumundaki çubuğun yüksekliği $k^2$'dir. $\sum_{k=1}^{20} k^2$ işareti tek satırda şunu söyler: 20 çubuğun hepsinin yüksekliğini toplayın.
:::

@fig:sig-opening içinde her çubuk bir terimdir ve $\sum$ işareti hepsini toplar. Bu bölümde toplamları bu işaretle okumayı ve yazmayı öğreneceksiniz. Bir toplamın terimlerini sayacağız, sayan harfi değiştireceğiz ve uzun bir toplamı birkaç kısa toplamdan hesaplamamızı sağlayan kuralları ispatlayacağız. Sonunda terimlerinin neredeyse hepsinin birbirini götürdüğü toplamlarla tanışacağız.

::: note {for=teachers}
@sec:sig-symbol, $\sum$ işaretini ve toplam indisini tanıtır, üç noktalı bir toplamdan işaretli bir toplama ve tersine geçişi alıştırır. @sec:sig-counting terimleri sayar, boş toplamı tanımlar ve indisin nasıl kaydırılacağını ve tersine çevrileceğini gösterir. @sec:sig-rules sabit, çarpan, iki toplamın toplamı ve bölünmüş aralık için kuralları ispatlar ve çarpımların toplamının toplamların çarpımı olmadığı konusunda uyarır. @sec:sig-known, Bölüm 3, 4 ve 5'teki toplamları yeni gösterimle bir araya getirir ve kurallarla birleştirir. @sec:sig-telescoping, farkların toplamının teleskopik olduğunu ispatlar ve toplam alma ile fark almanın birbirinin tersi olduğunu gösterir. Sık görülen hatalar, kaydırmadan sonra terim sayısını yanlış bulmak ve indis harfinin toplamın dışında kalmasıdır. Öğrencilerden her toplamı hesaplamadan önce ilk iki terimini ve son terimini yazmalarını isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $\sum$ işaretiyle yazılmış bir toplamı okumak ve üç noktalı bir toplamı bu biçimde yazmak;
2. bir toplamın terimlerini saymak ve toplam indisini kaydırarak ya da tersine çevirerek değiştirmek;
3. sabit, çarpan, toplam ve bölünmüş aralık kurallarını kullanarak bilinen toplamlardan yeni toplamlar hesaplamak;
4. teleskopik bir toplam bulmak ve terimlerini götürerek hesaplamak.

## Başlamadan önce

Bölüm 1'den bir [[number-sequence|diziyi]], onun [[sequence-term|terimlerini]], [[nth-term]] formülünü ve [[difference-sequence|farklar dizisini]] bilmeniz gerekir. Bölüm 2'den bir [[arithmetic-sequence]] ile terimlerinin sayısını veren @prop:ari-count önermesini bilmeniz gerekir. Bölüm 3'ten [[sum-of-first-terms|ilk n terimin toplamını]], [[arithmetic-series|aritmetik seriyi]] ve @prop:gau-first-n ile @prop:gau-odd formüllerini bilmeniz gerekir. S18'den @prop:cmpd-sum önermesindeki kuvvetlerin toplamını bilmeniz gerekir.
