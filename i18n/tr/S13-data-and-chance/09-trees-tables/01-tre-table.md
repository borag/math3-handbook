---
title: Çıktı tabloları
source: content/S13-data-and-chance/09-trees-tables/01-tre-table.md
source_hash: "13a48b9d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7'de iki zarın 36 ikilisini bir tabloda listelemiştik. Aynı fikir iki aşamalı her deney için işe yarar: bir madenî para ile bir zar, iki çark ya da iki penaltı.

## Tabloda iki aşama

::: definition def:tre-table (İki aşamalı deney ve çıktı tablosu) {lean="none: the school names for an experiment whose outcomes are pairs, and the grid that lists the pairs"}
İki adımda yapılan bir deneye, yani önce bir birinci aşama, sonra bir ikinci aşama olan deneye **iki aşamalı deney** denir. Bu deneyin çıktıları ikililerdir: birinci aşamanın sonucu ve ikinci aşamanın sonucu. Bir **çıktı tablosu** bu ikilileri listeler. Birinci aşamanın sonuçları solda aşağı doğru, ikinci aşamanın sonuçları üstte yan yana yazılır ve her hücrede bir ikili bulunur.
:::

Her aşamanın sonuçları eş olasılıklı ise ve birinci aşama ikinciyi değiştirmiyorsa, tablonun hücreleri eş olasılıklı çıktılardır. Bu, iki zar için, bir madenî para ile bir zar için ve iki çark için geçerlidir. Bölüm 8'deki gibi deneyler de bununla uyuşur.

@fig:tre-coin-die bir madenî para ile bir zarın tablosunu gösteriyor.

::: figure fig:tre-coin-die {fig=s13-tre-coin-die width=0.8}
Bir madenî para ile bir zarın tablosu: 2 satır ve 6 sütun, yani 12 çıktı. Boyalı T2, T4 ve T6 hücreleri “tura gelmesi ve çift sayı gelmesi” olayını oluşturur.
:::

::: example ex:tre-coin-die (Bir madenî para ve bir zar)
12 hücre eş olasılıklıdır. “Tura gelmesi ve çift sayı gelmesi” olayının 3 hücresi vardır, bu yüzden olasılığı $\tfrac{3}{12} = \tfrac{1}{4}$'dir. “Yazı gelmesi ya da 6 gelmesi” olayının, Y satırının 6 hücresi ve T6 hücresi olmak üzere 7 hücresi vardır, bu yüzden olasılığı $\tfrac{7}{12}$'dir.
:::

::: example ex:tre-two-colours (Örnek olmayan bir durum: renklerin tablosu)
Bir torbada 2 kırmızı ve 1 mavi pul var. Leo bir pul alıyor, geri koyuyor ve ikinci bir pul alıyor. R ve B satırları ile R ve B sütunlarından oluşan bir tablo çiziyor ve 4 hücrenin her birine $\tfrac{1}{4}$ olasılığını veriyor. Ama kırmızı ve mavi her aşamada eş olasılıklı değildir. Tablo pulları listelemelidir: $\text{R}_1$, $\text{R}_2$ ve B. O zaman $3 \times 3 = 9$ eş olasılıklı hücresi olur.
:::

## İki zarın bir simetrisi

Bölüm 7'deki iki zarın toplamlarının sütun grafiğinde sütunlar 2'den 7'ye kadar yükselir, sonra bir ayna gibi 7'den 12'ye kadar tekrar alçalır. Tablo bunun nedenini açıklar.

::: proposition prop:tre-mirror ($s$ ve $14 - s$ toplamları)
İki zar için $s$ ve $14 - s$ toplamlarının olasılığı aynıdır.
:::

::: proof
Her zarı ters çevirin. Standart bir zarda karşılıklı yüzlerin toplamı 7'dir. Üstteki $a$ yüzü alta gider, karşısındaki $7 - a$ yüzü üste gelir. Böylece $(a, b)$ ikilisi, toplamı $14 - (a + b)$ olan $(7 - a, 7 - b)$ ikilisine gider. Toplamı $s$ olan her hücre, toplamı $14 - s$ olan bir hücreye gider ve yeniden çevirmek onu geri getirir. Bu yüzden iki toplamın hücre sayısı aynıdır ve olasılıkları da aynıdır.
:::

Yani 2 ile 12'nin olasılığı aynıdır, $\tfrac{1}{36}$. 5 ile 9'un olasılığı da aynıdır, $\tfrac{4}{36}$.

::: example ex:tre-spinners (İki çarkın çarpımı)
1\. çarkın 1, 2 ve 3 sayılarının yazılı olduğu üç eşit parçası var. 2. çarkın 1, 2, 3 ve 4 sayılarının yazılı olduğu dört eşit parçası var. Mai iki çarkı da çeviriyor ve iki sayıyı çarpıyor. Çarpımın çift olma olasılığını bulun.

Adım 1. 3 satırlı ve 4 sütunlu tabloyu çizin. Tabloda 12 eş olasılıklı hücre vardır.

Adım 2. Çarpımları yazın. 1. satırda 1, 2, 3, 4; 2. satırda 2, 4, 6, 8; 3. satırda 3, 6, 9, 12 vardır.

Adım 3. Çift çarpımları sayın: 1. satırda 2, 2. satırda 4 ve 3. satırda 2 tane, yani 8 hücre.

Adım 4. Olasılık $\tfrac{8}{12} = \tfrac{2}{3}$'dir. “Çift olmayan” ile kontrol edin: 1, 3, 3 ve 9 olan 4 tek çarpım $1 - \tfrac{4}{12} = \tfrac{2}{3}$ verir.
:::

::: pitfall pit:tre-order ((1, 2) ve (2, 1) ikilileri iki ayrı çıktıdır)
Leo iki zarla “bir 1 ve bir 2” gelmesinin olasılığını istiyor. Bir hücre sayıyor ve $\tfrac{1}{36}$ buluyor. Ama birinci zar 1, ikinci zar 2 gösterebilir ya da tersi olabilir. Bunlar iki ayrı hücredir, bu yüzden olasılık $\tfrac{2}{36} = \tfrac{1}{18}$'dir. Bir zarı kırmızıya boyayın, iki çıktıyı ayırt etmek kolaylaşır.
:::

::: check chk:tre-table
1. İki madenî paranın tablosunu çizin. Bir tura ve bir yazı gelmesinin olasılığını bulun.
2. @fig:tre-coin-die kullanın. Yazı gelmesinin ve 4'ten büyük bir sayı gelmesinin olasılığını bulun.
3. İki zarla 10 toplamının olasılığını bulun. Hangi başka toplamın olasılığı aynıdır?
4. İki çarkın her birinde eşit parçalar üzerinde 1, 2 ve 3 sayıları var. İki sayının eşit olma olasılığını bulun.
:::
