---
title: Notlar
source: content/P2-statistics/11-analysis-of-variance/notes.md
source_hash: "8bf8301a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Ronald Fisher varyans sözcüğünü 1918'de, bir varyansı farklı nedenlere bağlı parçalara ayıran, özelliklerin kalıtımı üzerine bir makalede kullanıma soktu [@fisher1918; @miller2026v]. Varyans analizinin ilk tablosu, Fisher'ın Student'in 1923 tarihli tahıl çeşitleri denemeleri makalesine eklediği bir notta göründü [@miller2026v]. Fisher'ın 1925 tarihli kitabı yöntemi geniş çevrelere tanıttı. Kitabın VII. Bölümü, @ex:anova-seed-lots içindeki gibi sınıf içi korelasyonları ve varyans analizini ele alır. Bölüm “bir neden grubuna bağlanabilen varyansın, öbür gruplara bağlanabilen varyanstan ayrılmasını” anlatır ve $z = \frac12\ln F$ için bir tablo verir [@fisher1925].

George Snedecor 1934'te kareler ortalamalarının oranını doğrudan tablolaştırdı ve ona Fisher'ın adından hareketle $F$ adını verdi [@snedecor1934; @miller2026f]. ANOVA kısaltması, John Tukey'in 1949 tarihli bir makalesinde bulunur [@miller2026v]. Tukey aynı makalede, $F$ testinden sonra tek tek ortalamaların, sıralanmış ortalamalar arasındaki boşluklarla karşılaştırılmasını önerdi [@tukey1949]. Henry Scheffé 1953'te bütün kontrastlar için yöntemini verdi ve onu Tukey'inkiyle karşılaştırdı [@scheffe1953]. Fisher'ın tekrarlama, rastgeleleştirme ve yerel kontrol ilkeleri, Rothamsted'deki tarla denemelerinden ve deney tasarımı üzerine 1935 tarihli kitabından gelir [@fisher1935; @krishnan1997].

## Buradan nereye

Bölüm 12, normal doğrusal modeli genel olarak geliştirir: merkezî olmayan dağılımlar, Cochran teoremi ve herhangi bir doğrusal hipotezin $F$ testi. Tek yönlü $F$ testi bunun bir sonucu olarak çıkar. P7, dengeli tek yönlü bir düzen için varyans analizini rastgele etkilere ve varyans bileşenlerine genişletir. Genel karma modeller ve tekrarlı ölçümler, P7'nin ele almadığı başka genişletmelerdir. Makine öğrenmesinde, iç içe modellerin aynı karşılaştırması modeller arasında seçim yapar ve bir varyansın parçalara ayrılması her girdinin ne kadarını açıkladığını ölçer.

## Başka kitaplar

Fisher'ın 1925 tarihli kitabı, yöntemi onun ilk öğrettiği biçimde, dönemin çözümlü örnekleriyle gösterir [@fisher1925]. Scheffé'nin 1953 tarihli makalesi, çoklu karşılaştırmanın üç yöntemini kısa ve açık biçimde anlatır [@scheffe1953]. Fisher'ın deney tasarımı üzerine 1935 tarihli kitabı, rastgele blokları ve Latin karesini baştan, rastgeleleştirmenin gerekçeleri ve her tasarımın analiziyle birlikte açıklar [@fisher1935]. Krishnan'ın Fisher'ın çalışmaları üzerine kısa derlemesi, bu tasarımları varyans analizleriyle birlikte onun katkıları arasında sayar [@krishnan1997].

## Lean

@thm:anova-decomposition sonlu bir toplam özdeşliğidir: $Y_{ij} - \overline{Y} = (\overline{Y}_{i\cdot} - \overline{Y}) + (Y_{ij} - \overline{Y}_{i\cdot})$ yerine koymasından sonra çapraz terim `Finset.sum_sub_distrib` ve `Finset.mul_sum` ile yok olur. @thm:anova-f-null ve @thm:anova-two-way-decomposition ispatları, alt uzaylara ortogonal izdüşümleri, yani Mathlib'deki `Submodule.orthogonalProjection` işlevini ve izdüşürülmüş bir normal vektörün dağılımını kullanır. Mathlib'de bu dağılım yoktur. @thm:anova-scheffe, Cauchy-Schwarz eşitsizliğine, yani `inner_mul_le_norm_mul_norm` önermesine dayanır. `Math3/P2/Ch11Anova.lean` adlı bir Lean modülü bu dört sonucu ispatlayabilir.
