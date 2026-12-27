---
title: "Aynı biçim, farklı büyüklük: benzerlik ve ölçek"
source: content/S12-geometry-and-transformations/06-similar-shapes/index.md
source_hash: "189c6947"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai bir nehrin kıyısında duruyor. Karşı kıyıda bir $T$ ağacı var ve nehrin ne kadar geniş olduğunu öğrenmek istiyor. Karşıya geçemez, yeterince uzun bir ipi de yok. Elinde dört çubuk ve bir şerit metre var.

$A$ çubuğunu kendi kıyısına, ağacın tam karşısına koyuyor. Kıyı boyunca 12 m yürüyor ve $B$ çubuğunu oraya koyuyor. 4 m daha yürüyor ve $C$ çubuğunu koyuyor. Sonra nehirden uzaklaşacak şekilde dik açıyla dönüyor ve $B$ çubuğu ağacı gizleyene kadar yürüyor. Oraya $D$ çubuğunu koyuyor ve $CD = 5$ m buluyor. @fig:simf-opening Mai'nin çubuklarını gösteriyor.

::: figure fig:simf-opening {fig=s12-simf-opening width=0.55}
Yukarıdan görünen nehir. $A$ çubuğu $T$ ağacının karşısındadır. $A$, $B$ ve $C$ çubukları kıyıdadır ve $D$ noktasından $B$ çubuğu ağacı gizler. Sorulan, $AT$ genişliğidir.
:::

$TAB$ ve $DCB$ üçgenlerinin büyüklüğü aynı değil. Küçük olanı Mai'nin kıyısında ve onu ölçebiliyor. Ama ikisinin biçimi aynı ve nehrin genişliğini bu bilgi verir. Bu bölümde iki şeklin ne zaman aynı biçimde olduğunu öğrenecek ve bunun için bir kural ispatlayacaksınız. Mai bu kuralla genişliği @sec:simf-two-angles içinde bulur.

Bölüm 5'te, ötelemeler, yansımalar ve dönmeler bir şekli ötekinin üzerine taşıyorsa iki şekil eşti. Bu bölümde bir hareket daha ekliyoruz: bir noktadan büyütme. Büyütme biçimi korur, büyüklüğü değiştirir. Ölçekli çizimlerle S9'da tanıştınız. Şimdi bunların neden işe yaradığını ispatlıyorsunuz.

::: note {for=teachers}
Bölüm, $k$ ölçek çarpanlı ve bir merkezli büyütmeyi tanımlar. Bir büyütme ile izometriler zinciri bir şekli ötekine taşıyorsa iki şekle benzer der. Bölüm 4'ten bir bilgi alır: hareketler uzunlukları ve açıları korur. Büyütmenin her doğru parçasını kendisine paralel ve uzunluğu $k$ katı olan bir doğru parçasına taşıdığı, Öklid'in VI. Kitabındaki gibi üçgenlerin alanlarıyla @sec:simf-parallel-cut içinde ispatlanır. Bölüm, AA benzerlik kuralını bundan ve Bölüm 5'in AKA eşlik kuralından çıkarır, sonra alanlar için $k^2$ ve hacimler için $k^3$ kurallarını ispatlar. Son kısım, S7'nin vaat ettiği gibi, her çemberin aynı $\pi$ değerine sahip olduğunu ispatlar. Sık yapılan hatalar, kenarları yanlış sırayla eşleştirmek, çarpmak yerine her kenara bir sayı eklemek ve bir alanı $k^2$ yerine $k$ ile çarpmaktır. Kiselev [@kiselev2006] ve Jacobs [@jacobs2003] aynı fikir sırasını izler. Japonya'daki dokuzuncu sınıf programı [@kodaira1992b] yükseklik ve uzaklık konusunda çok sayıda problem içerir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir şekli bir merkezden bir ölçek çarpanıyla kâğıt üzerinde ve kareli zeminde büyütmek, bir büyütmenin merkezini ve ölçek çarpanını bulmak;
- iki şeklin ne zaman benzer olduğunu söylemek ve benzer üçgenlerin eksik kenarlarını harflerin sırasından bulmak;
- bir üçgenin bir kenarına paralel bir doğrunun öbür iki kenarı aynı oranda kestiğini ispatlamak;
- üçgenler için AA benzerlik kuralını ispatlamak ve onunla gölgelerden yükseklikleri, nehirlerin genişliklerini bulmak;
- alanların neden $k^2$ ile, hacimlerin neden $k^3$ ile değiştiğini açıklamak ve her çemberin aynı $\pi$ değerine sahip olduğunu ispatlamak.

## Başlamadan önce

Bölüm 4'ten [[rigid-motion|izometrileri]] ve bunların uzunlukları ve açıları koruduğu bilgisini (@prop:mov-basic) bilmeniz gerekir. Bölüm 5'ten [[congruent-figures|eş şekilleri]], [[asa-test|AKA eşlik kuralını]] (@thm:cng-asa) ve bir [[parallelogram|paralelkenarın]] kenarlarıyla ilgili bilgileri (@thm:cng-parallelogram) bilmeniz gerekir. Bölüm 1'den [[corresponding-angles|yöndeş açıları]] ve [[vertically-opposite-angles|ters açıları]], Bölüm 2'den [[angle-sum-of-triangle|üçgenin iç açıları toplamını]] bilmeniz gerekir. S9, Bölüm 10'dan [[scale-factor|ölçek çarpanını]] (@def:scl-factor) ve [[ratio|oranları]] bilmeniz gerekir. S7'den bir üçgenin [[area|alanını]], yani tabanın [[height-of-shape|yükseklikle]] çarpımının yarısını (@prop:cutm-triangle), ve bir çemberin [[circumference|uzunluğunu]] bilmeniz gerekir.
