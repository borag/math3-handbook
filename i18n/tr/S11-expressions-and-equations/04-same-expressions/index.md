---
title: İki ifade ne zaman aynıdır?
source: content/S11-expressions-and-equations/04-same-expressions/index.md
source_hash: "350ef643"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Üç arkadaşın her biri bir sayı makinesi yapar. Ayşe'nin A makinesi önce 3 ekler, sonra iki katına çıkarır. Eren'in B makinesi önce iki katına çıkarır, sonra 6 ekler. Cleo'nun C makinesi önce iki katına çıkarır, sonra 3 ekler. @fig:sam-opening içindeki gibi her makineye 5 sayısını koyarlar. A ve B makinelerinin ikisi de 16 verir, C makinesi ise 13 verir. Ayşe şöyle der: “Benim makinemle Eren'in makinesi aynı makinedir.” Her sayı için mi haklıdır, yoksa yalnızca 5 için mi?

::: figure fig:sam-opening {fig=s11-sam-opening width=0.7}
Girdisi 5 olan üç makine. A ve B makineleri aynı çıktıyı verir: 16. C makinesi 13 verir. A ve B her girdi için aynı değeri verir mi?
:::

Harflerle yazarsak A makinesi $2(x + 3)$, B makinesi $2x + 6$, C makinesi de $2x + 3$ hesaplar. Bu bölüm tek bir soru üzerinedir: iki ifade her sayı için ne zaman aynı değeri verir? Bu bölümde üç araç öğreneceksiniz. Bir değer tablosu iki ifadenin farklı olduğunu gösterebilir. Birinci dereceden ifadeler için kullanılan bir kural yalnızca iki değer gerektirir. Sayıların kurallarıyla kurulan bir adım zinciri ise iki ifadenin her sayı için aynı değeri verdiğini ispatlar.

::: note {for=teachers}
Bu bölümde “denk” sözcüğü anlamını kazanır: iki ifade her sayı için aynı değere sahipse denktir. Öğrenci, değerlerin farklı olduğu tek bir tablo sütununun soruyu çözdüğünü görür; ancak değerlerin aynı olduğu hiçbir tablo denkliği ispatlayamaz. İspat, işlem kurallarına dayanır ve eşit ifadelerden oluşan bir zincir olarak yazılır. Birinci dereceden ifadeler için iki değerle yapılan bir test de ispat verir. Şu hatalara dikkat edin. Öğrenci, değerlerin aynı olduğu birkaç sütunu ispat sanır. Öğrenci $(a + b)^2$ ifadesinin $a^2 + b^2$ olduğunu düşünür. Öğrenci $-(n - 1)$ ifadesini $-n - 1$ diye yazar. Öğrenci iki değerli testi birinci dereceden olmayan ifadelerde kullanır. Wu [@wu2020], işlem kurallarının neden her adımın gerekçesi olduğunu ele alır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir değer tablosuyla iki ifadenin denk olup olamayacağına karar vermek;
- dikkatle kontrol edilmiş tek bir karşı örnekle denklik iddiasını çürütmek;
- birinci dereceden iki ifadenin denk olup olmadığını iki değerle denemek ve bu denemenin neden işe yaradığını açıklamak;
- her adımı bir kuralla adlandırılan bir adım zinciriyle iki ifadenin denk olduğunu ispatlamak;
- bir alan modeliyle $(a + b)^2$ ve $a^2 + b^2$ ifadelerinin neden farklı olduğunu açıklamak.

## Başlamadan önce

Bölüm 1'deki [[expression|ifadeler]], [[value-of-expression|ifadenin değeri]] ve [[table-of-values|değer tabloları]] konularını bilmeniz gerekir. Bölüm 3'ten de [[distributive-law|dağılma özelliği]] ile [[like-terms|benzer terimler]] konularını ve [[linear-expression|birinci dereceden ifade]] kavramını bilmeniz gerekir: $ax + b$ biçiminde yazabileceğiniz bir ifade.
