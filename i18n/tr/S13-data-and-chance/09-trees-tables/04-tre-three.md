---
title: Üç aşama ve deneyle kontrol
source: content/S13-data-and-chance/09-trees-tables/04-tre-three.md
source_hash: "98c1b503"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai üç madenî para atıyor. Leo şöyle diyor: “0, 1, 2 ya da 3 tura gelebilir, bu yüzden her birinin olasılığı $\tfrac{1}{4}$.” Mai bir ağaç şeması çiziyor ve sınıf kontrol etmek için üç madenî parayı 400 kez atıyor.

## Üç aşama

::: proposition prop:tre-three (Üç aşama için çarpma kuralı)
Bir deneyin ilk aşamasının $m$ sonucu olsun ve bunların her birinden sonra ikinci aşamanın $n$ sonucu olsun. Ayrıca her sonuç ikilisinden sonra üçüncü aşamanın $k$ sonucu olsun. O zaman deneyin $m \times n \times k$ çıktısı vardır.
:::

::: proof
İlk iki aşamayı tek bir aşama olarak alın. @thm:tre-product gereğince bu aşamanın $m \times n$ sonucu vardır. Bunların her birinden sonra üçüncü aşamanın $k$ sonucu vardır, bu yüzden @thm:tre-product ikinci kez kullanılınca $(m \times n) \times k$ çıktı elde edilir.
:::

Aynı biçimde dört aşama $m \times n \times k \times l$ çıktı verir ve böyle sürer. @fig:tre-three-coins içinde üç madenî paranın $2 \times 2 \times 2 = 8$ yolu görülüyor.

::: figure fig:tre-three-coins {fig=s13-tre-three-coins width=0.8}
Üç madenî paranın ağaç şemasında 8 yol vardır. Tura sayısı bir yolda 3, üç yolda 2, üç yolda 1 ve bir yolda 0'dır.
:::

::: example ex:tre-three-coins (Tura sayısı)
8 yol eş olasılıklıdır. Bu yüzden $P(\text{0 tura}) = \tfrac{1}{8}$, $P(\text{1 tura}) = \tfrac{3}{8}$, $P(\text{2 tura}) = \tfrac{3}{8}$ ve $P(\text{3 tura}) = \tfrac{1}{8}$ olur. Leo'nun dört sonucu eş olasılıklı değildir. En az bir tura gelme olasılığı $1 - \tfrac{1}{8} = \tfrac{7}{8}$'dir.
:::

::: example ex:tre-three-goals (Leo'nun üç penaltısı)
Bölüm 8'de bir simülasyon, üç penaltıda üç gol için 0.35 vermişti. Şimdi sayıyoruz. Üç rastgele rakamdan oluşan bir bloğun, @prop:tre-three gereğince, $10 \times 10 \times 10 = 1000$ eş olasılıklı sonucu vardır. Üç gol, 0 ile 6 arasında üç rakam demektir ve bu $7 \times 7 \times 7 = 343$ blokta olur. Bu yüzden olasılık $\tfrac{343}{1000} = 0.343$'tür. Üç kaçırma $3 \times 3 \times 3 = 27$ blokta olur ve olasılığı 0.027'dir.
:::

## Deneyle kontrol

Bir ağaç şeması olasılıkları, bir deney ise göreli sıklıkları verir. Ağaç şeması doğruysa birçok denemenin göreli sıklıkları, Bölüm 8'deki gibi, onun olasılıklarına yaklaşmalıdır.

::: example ex:tre-check (Üç madenî paranın ağaç şemasını kontrol etmek)
@ex:tre-three-coins içindeki olasılıkları bir deneyle kontrol edin.

Adım 1. Öngörün. Üç madenî paranın 400 atışında yaklaşık $\tfrac{1}{8} \times 400 = 50$ atışta 0 tura, 150 atışta 1 tura, 150 atışta 2 tura ve 50 atışta 3 tura beklenir.

Adım 2. Deneyi yapın. 20 öğrencinin her biri üç madenî parayı 20 kez atar. Sınıf 0 turayı 52 kez, 1 turayı 148 kez, 2 turayı 152 kez ve 3 turayı 48 kez elde eder.

Adım 3. Göreli sıklıkları bulun: $\tfrac{52}{400} = 0.13$, $\tfrac{148}{400} = 0.37$, $\tfrac{152}{400} = 0.38$ ve $\tfrac{48}{400} = 0.12$.

Adım 4. Bunları @fig:tre-check içindeki gibi 0.125, 0.375, 0.375 ve 0.125 ile karşılaştırın. Her göreli sıklık olasılığına en çok 0.01 uzaklıktadır, bu yüzden deney ağaç şemasıyla uyuşur.
:::

::: figure fig:tre-check {fig=s13-tre-check width=0.85}
Sınıfın üç madenî paralık 400 atışı. Sütunlar 0, 1, 2 ve 3 turanın göreli sıklıklarıdır. Kesikli işaretler ağaç şemasından gelen $\tfrac{1}{8}$, $\tfrac{3}{8}$, $\tfrac{3}{8}$ ve $\tfrac{1}{8}$ olasılıklarıdır.
:::

::: example ex:tre-reject (Örnek olmayan bir durum: Leo'nun modeli kontrolden geçemez)
Leo'nun modeli her tura sayısına 0.25 olasılık verir, bu yüzden 400 atışta yaklaşık 100 atışta 0 tura öngörür. Sınıf 52 elde etti, yani göreli sıklık 0.13 oldu. Bu, 0.25'ten çok uzaktır ve aynısı 3 tura için de geçerlidir. Deney Leo'nun modeliyle uyuşmaz, ağaç şemasıyla uyuşur.
:::

Bir deney, bir olasılığın tam doğru olduğunu ispatlayamaz. Ama birçok deneme ile bir öngörü arasındaki büyük bir fark, modelin yanlış olduğunu ya da madenî paraların hilesiz olmadığını gösterir.

::: pitfall pit:tre-small-check (Kontrol için çok deneme gerekir)
Leo üç madenî parayı 8 kez atıyor ve iki kez 3 tura elde ediyor. $\tfrac{1}{8}$ veren ağaç şemasının yanlış olduğunu söylüyor. Ama 8 deneme çok azdır: Bölüm 8'e göre, birkaç denemenin göreli sıklıkları çok değişir. Kontrol için sınıfın 400 denemesi gibi çok deneme gerekir.
:::

::: check chk:tre-three
1. “Bir madenî para atın, bir zar atın ve 4 eşit parçalı bir çarkı çevirin” deneyinin kaç çıktısı vardır?
2. Üç madenî parayla en çok bir tura gelme olasılığını bulun.
3. Bir ailenin üç çocuğu var. Üçünün de kız olma olasılığını bulun.
4. Sınıf üç madenî parayı 800 kez atıyor. Tam 2 tura gelen yaklaşık kaç atış beklemelidir?
:::
