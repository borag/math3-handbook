---
title: "Kutu grafikleri: iki grubu karşılaştırmak"
source: content/S13-data-and-chance/05-box-plots/index.md
source_hash: "a2e851fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

7A ve 7B sınıflarının öğrencileri spor dersinde durarak uzun atlama yapıyor. Her öğrenci bir kez atlıyor ve öğretmen uzunluğu santimetre cinsinden yazıyor. Her sınıfta 15 öğrenci var. @fig:box-opening 30 atlayışı, aynı ölçek üzerinde iki nokta grafiği olarak gösteriyor.

::: figure fig:box-opening {fig=s13-box-opening width=1}
7A sınıfındaki 15 öğrencinin ve 7B sınıfındaki 15 öğrencinin durarak uzun atlama sonuçları, santimetre cinsinden.
:::

Hangi sınıf daha uzağa atlıyor? 7A'nın noktaları biraz daha sağda gibi görünüyor ama iki grup ölçeğin büyük bölümünde üst üste biniyor. 7B'nin en iyi atlayışı olan 160 cm, 7A'nın çoğu atlayışından daha uzun. 30 noktayla cevabı görmek zor, 300 noktayla daha da zor olurdu. Bu bölümde her sınıfı, beş sayıdan kurulan küçük bir resimle, yani bir kutu grafiğiyle çizmeyi öğreneceksiniz. Aynı ölçek üzerindeki iki kutu grafiği, her grubun nerede durduğunu ve ne kadar yayıldığını bir bakışta gösterir.

::: note {for=teachers}
Bu bölüm, Bölüm 4'teki çeyrekleri bir resme dönüştürür. İlk kısım beş sayı özetini tanımlar ve her değere bir sayı eklemenin ya da her değeri pozitif bir sayıyla çarpmanın beş sayıya da aynısını yaptığını ispatlar. İkinci kısım kutu grafiklerini çizer ve bir örnekle farklı verilerin aynı kutu grafiğine sahip olabileceğini ispatlar. Üçüncü kısım, aykırı değerler için sınırlarıyla birlikte 1.5 × çeyrekler açıklığı kuralını verir ve birim değişiminin kuralın işaretlediği değerleri değiştirmediğini ispatlar. Dördüncü kısım iki grubu paralel kutu grafikleriyle karşılaştırır. Bir grubun ortancası diğer grubun üst çeyreğinin üzerindeyse, birinci grubun en az yarısının o çeyreğin üzerinde olduğunu ispatlar. Sık yapılan hatalar şunlardır: sıralanmamış verilerden kutu grafiği çizmek ve daha uzun bir parçayı daha fazla değer diye okumak. Diğerleri de kurala göre aykırı olan bir değeri hata sayıp silmek ve daha yüksek bir ortancayı “bu grubun her öğrencisi daha iyi” diye okumaktır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilerin beş sayı özetini bulmak;
- bir kutu grafiği çizmek ve beş sayıyı ondan geri okumak;
- aykırı değerleri bulmak için 1.5 × çeyrekler açıklığı kuralını kullanmak ve onları bir kutu grafiğinde çizmek;
- iki grubu aynı ölçek üzerindeki kutu grafikleriyle, merkez, yayılım ve üst üste binme hakkında tam cümlelerle karşılaştırmak.

## Başlamadan önce

Bölüm 4'ten [[quartile|çeyrekleri]], [[data-range|açıklığı]] ve [[interquartile-range|çeyrekler açıklığını]], Bölüm 3'ten [[data-median|ortancayı]] ve [[outlier|aykırı değeri]] bilmeniz gerekir. Bölüm 2'den [[dot-plot|nokta grafiğine]] ihtiyacınız var.
