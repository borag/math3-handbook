---
title: Notlar
source: content/S22-statistics/03-standard-deviation/notes.md
source_hash: "bfc30261"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Ortalama kare hata fikri yaklaşık iki yüzyıl eskidir ama standart sapma adı 1893'te ortaya çıktı. Karl Pearson, 31 Ocak 1893 tarihli bir derste bu adı, “root mean square error” ve “mean error” gibi daha eski adların yerine kullandı [@miller2026s]. 1894 tarihli bir makalede standart sapmayı $\sigma$ ile yazdı [@miller2026s]. Ronald Fisher, 1918 tarihli bir makalede standart sapmanın karesine varyans adını verdi [@fisher1918].

Kısım 4'teki eşitsizlik, onu 1867'de bağımsız rastgele niceliklerin toplamları için ispatlayan ve ondan bir büyük sayılar yasası türeten Pafnuti Chebyshev'in (Çebişev) adını taşır [@chebyshev1867]. Irénée-Jules Bienaymé aynı eşitsizliği 1853'te yayımlamıştı [@bienayme1853]. Bu yüzden bazı kitaplar ona Bienaymé ve Chebyshev eşitsizliği der.

## Buradan nereye

Bölüm 4, bir histograma normal eğri uydurmak için ortalamayı ve standart sapmayı kullanır. Bölüm 5, her değeri ortalamadan kaç standart sapma uzakta olduğuyla, yani z puanı olarak ölçer. Bölüm 6, korelasyon katsayısını bu tür z puanlarının çarpımlarından kurar. Bölüm 8, 9 ve 10, bir örneklem ortalamasının yayılımını bulmak için evrenin standart sapmasını, onu tahmin etmek için de örneklem standart sapması $s$'yi kullanır.

## Başka kitaplar

Freedman, Pisani ve Purves [@freedman2007], standart sapmayı $n$ böleniyle tanımlar ve $n - 1$ ile olan sürüme SD+ der. Standart sapmayı anlatan bölümlerinde, standart sapmayı bir histogramdan gözle tahmin etmeye yönelik birçok alıştırma vardır. OpenIntro kitabı [@diez2019], ikinci bölümünde örneklem varyansını baştan $n - 1$ ile tanımlar. Her iki kitap da aynı örnekleri ispat olarak değil, araç olarak kullanır. Bu yüzden bu bölümün ispatları onlara bir katkı sağlar.
