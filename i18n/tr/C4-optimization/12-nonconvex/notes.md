---
title: "Notlar"
source: content/C4-optimization/12-nonconvex/notes.md
source_hash: "6c996466"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

B. T. Polyak 1963'te, gradyan minimuma olan farkı sınırladığında gradyan inişinin doğrusal yakınsadığını ispatladı; bu, @sec:ncvx-pl kısmının eşitsizliğidir [@polyak1963]. Aynı yıl S. Łojasiewicz, gerçek analitik fonksiyonların gradyan akışları üzerine bir çalışmada, bu fonksiyonlar için kendi eşitsizliğini ispatladı [@lojasiewicz1963]. K. Kurdyka 1998'de onu, o-minimal bir yapıda tanımlanabilen fonksiyonlara genişletti [@kurdyka1998]. H. Karimi, J. Nutini ve M. Schmidt 2016'da PL eşitsizliğini, kuvvetli dışbükeylik olmadan doğrusal hızlar veren başka koşullarla karşılaştırdı ve onun en zayıflar arasında olduğunu buldu [@karimi2016]. P.-A. Absil, R. Mahony ve B. Andrews 2005'te Łojasiewicz eşitsizliğini, iniş yöntemlerinin yinelemelerinin analitik fonksiyonlar için yakınsadığını ispatlamak için kullandı [@absil2005].

S. A. Piyavskii [@piyavskii1972] ve B. O. Shubert [@shubert1972], Lipschitz fonksiyonları için testere dişi yöntemini 1972'de birbirinden bağımsız olarak buldu. A. H. Land ve A. G. Doig 1960'ta tam sayılı programlar için dal ve sınır yöntemini önerdi [@land1960]. K. G. Murty ve S. N. Kabadi 1987'de yerel sorunun bile zor olduğunu gösterdi: bir noktanın, bir kuadratik programın ya da dördüncü dereceden bir polinomun yerel minimum noktası olup olmadığına karar vermek NP-zordur [@murty1987].

P. Baldi ve K. Hornik 1989'da doğrusal sinir ağlarının hata yüzeyini inceledi ve kötü yerel minimumu olmadığını ispatladı [@baldi1989]. Eyer noktalarına ilgi makine öğrenmesiyle geri geldi. R. Ge, F. Huang, C. Jin ve Y. Yuan 2015'te, gürültü eklenmiş stokastik gradyan inişinin kesin eyer noktalarından polinom zamanda kaçtığını ispatladı [@ge2015]. J. D. Lee ve ortak yazarları 2016'da rastgele başlangıçların kesin eyer noktalarından kaçındığını [@lee2016], S. S. Du ve ortak yazarları ise kaçışın üstel zaman alabileceğini gösterdi [@du2017]. C. Jin ve ortak yazarları 2017'de, pertürbasyonlu gradyan inişinin boyuttan neredeyse bağımsız sayıda adımla kaçtığını ispatladı [@jin2017]. Y. Carmon ve ortak yazarları birinci mertebeden yöntemler için bununla eşleşen alt sınırları ispatladı [@carmon2020]. J. Sun, Q. Qu ve J. Wright [@sun2018] ile R. Ge, J. D. Lee ve T. Ma [@ge2016], faz geri kazanımının ve matris tamamlamanın iyi huylu olduğunu ispatladı.

## Buradan nereye

Bölümün son kısmı sonraki ciltlerin adını verir: temel bileşenler ve regresyon için C5, tam sayılı programlama için C7 ve sinir ağlarının eğitimi için makine öğrenmesi üzerine olan cilt.

## Başka kitaplar

Y. Nesterov [@nesterov2018, Kısım 1.1], bir küp üzerinde Lipschitz fonksiyonlarının global minimizasyonunun alt sınırını @prop:ncvx-lower-bound-dimension içindeki gibi ispatlar ve dışbükey olmayan fonksiyonlar için yerel yöntemleri ele alır. J. Nocedal ve S. J. Wright [@nocedal2006, Bölüm 4], negatif eğriliği kullanan güven bölgesi yöntemlerini verir. S. Boyd ve L. Vandenberghe [@boyd2004], çok değişkende dal ve sınır yönteminin sınırları olan dışbükey gevşetmeleri ele alır.
