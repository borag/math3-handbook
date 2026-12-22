---
title: "Notlar"
source: content/C5-data-analysis/03-pca/notes.md
source_hash: "3ed7a906"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

K. Pearson 1901'de noktalara en yakın doğruları ve düzlemleri uydurdu [@pearson1901], H. Hotelling 1933'te temel bileşenleri kovaryans matrisinden türetti [@hotelling1933]. C. Eckart ve G. Young 1936'da Frobenius normunda daha düşük ranklı en iyi yaklaşımı ispatladı [@eckart1936]. J. von Neumann 1937'de üniter değişmez normları simetrik ayar fonksiyonlarıyla karakterize etti [@vonneumann1937]. K. Fan özdeğer toplamlarının maksimum biçimini buldu [@fan1951], L. Mirsky ise 1960'ta Eckart ve Young'ın teoremini bütün üniter değişmez normlara genişletti [@mirsky1960].

Bileşenlerin sayısı için kurallar psikolojiden geldi. H. Kaiser kuralını 1960'ta [@kaiser1960], J. Horn paralel analizi 1965'te [@horn1965] önerdi, R. Cattell ise yamaç birikinti grafiğine 1966'da adını verdi [@cattell1966]. C. Davis ve W. Kahan 1970'te sin teta teoremini ispatladı [@davis1970], B. Efron 1979'da bootstrap'ı tanıttı [@efron1979].

I. Schoenberg 1935'te Öklid uzaklık matrislerini karakterize etti [@schoenberg1935], G. Young ve A. Householder 1938'de çift merkezlenmiş matrisle yapılan testi verdi [@younghouseholder1938]. W. Torgerson 1952'de bunu bir psikoloji yöntemi yaptı [@torgerson1952]. J. Gower 1966'da, uzaklıklar noktalardan geldiğinde bunun temel bileşenleri verdiğini gösterdi ve onu temel koordinat analizi olarak adlandırdı [@gower1966]. K. Gabriel biplotu 1971'de tanıttı [@gabriel1971]. M. Tipping ve C. Bishop olasılıksal modeli 1999'da verdi [@tipping1999]. I. Jolliffe'in kitabı bütün konunun standart anlatımıdır [@jolliffe2002].

## Buradan nereye

Bu ciltteki Bölüm 4, temel doğrultuları, ridge regresyonunu bunlar boyunca bir küçültme olarak okumak için kullanır. Bölüm 12 düşük ranklı bir matrisi, elemanlarının birkaçından, rankın dışbükey vekili olarak @cor:eym-nuclear sonucundaki nükleer normla tamamlar. Ayrıca bir veri matrisini düşük ranklı bir parça ile kaba hatalardan oluşan seyrek bir parçaya ayırır. C4 Bölüm 12, @sec:eym-choose kısmındaki iyi huylu, dışbükey olmayan problemleri genel olarak inceler. C12 Makine Öğreniminin Matematiği cildi temel bileşenleri, örneğin çekirdeklerle, daha ileri götürür ve C30 Topolojik Veri Analizi klasik ölçeklemeyle yeniden karşılaşır.

## Başka kitaplar

I. Jolliffe [@jolliffe2002] temel bileşenleri birçok uygulamalı örnekle derinlemesine ele alır, I. Jolliffe ve J. Cadima [@jolliffe2016] kısa ve modern bir derleme verir. T. Hastie, R. Tibshirani ve J. Friedman [@hastie2009, Bölüm 14] temel bileşenleri, çok boyutlu ölçeklemeyi ve bağımsız bileşenler analizini birlikte ele alır. R. Horn ve C. Johnson [@hornjohnson2013] von Neumann'ın üniter değişmez normlar üzerine teoremini ispatlar. G. Stewart [@stewart1993] tekil değer ayrışımının ve Schmidt, Eckart ve Young'ın yaklaşım teoreminin erken tarihini anlatır.
