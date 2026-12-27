---
title: Notlar
source: content/S13-data-and-chance/05-box-plots/notes.md
source_hash: "c0bba9cd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Kutu grafiği, bir okul matematiği konusu için genç sayılır. Amerikalı istatistikçi John Tukey onu 1977 tarihli *Exploratory Data Analysis* adlı kitabında “box-and-whisker plot” adıyla çizdi [@tukey1977]. Tukey, uzun hesaplara girişmeden önce verilere bakmak için bir kişinin kurşun kalemle çabucak çizebileceği resimler istiyordu. Kutusunu, çeyreklerimize yakın iki sayı olan iki “menteşe” arasına çizdi. Menteşelerin ötesinde, kutu uzunluğunun bir buçuk katı kadar uzakta sınırlar da kullandı ve bu sınırların ötesindeki değerleri yeniden bakılması gereken değerler olarak işaretledi [@tukey1977]. Hesap makineleri ve bilgisayarlar artık kutu grafiklerini bir anda çiziyor ve bu resim bütün dünyada gazetelere ve okul kitaplarına yayıldı.

::: note {for=history}
Biliyor musunuz? Tukey, bir bilgisayarın sakladığı 0 ya da 1 için İngilizce “binary digit” (ikili basamak) sözlerinin kısaltması olan “bit” sözcüğünü de türetti. Sözcük ilk kez 1948'de, Claude Shannon'ın iletişim üzerine yazdığı ünlü bir makalede basıldı [@miller2026b].
:::

## Buradan nereye

Bölüm 6, büyük bir gruptan örneklemler alır ve bunların ortancalarının ve çeyreklerinin ne kadar değiştiğini sorar. Birçok örneklemin paralel kutu grafikleri bunu bir bakışta gösterir. İstatistiğe ayrılmış sonraki ciltlerde kutu grafikleri birkaç grubu aynı anda karşılaştırır ve soru, iki grup arasındaki bir farkın rastlantının vereceğinden büyük olup olmadığına dönüşür. 1.5 × çeyrekler açıklığı kuralı, aykırı değerler için kullanılan birkaç kuraldan biridir. Sonraki ciltlerde, bunun yerine aritmetik ortalamayı ve standart sapmayı kullanan bir kuralla karşılaşacaksınız.

## Başka kitaplar

Tukey [@tukey1977], kutu grafiklerini gövde-yaprak gösterimlerinin yanında elle çizer ve örnekleri bilimden ve günlük hayattan gelir. Freedman, Pisani ve Purves [@freedman2007], verileri ortanca ve yüzdeliklerle anlatır ve bir özetten fazla anlam çıkarmaya karşı uyarır. Rusczyk, Patrick ve Boppana [@rusczyk2011], bir listeye değer eklendiğinde ya da listeden değer çıkarıldığında listenin ortancasının ve açıklığının nasıl değiştiğini sorar. Kodaira [@kodaira1992], iki veri grubunu sıklık tabloları ve histogramlarıyla karşılaştırır.
