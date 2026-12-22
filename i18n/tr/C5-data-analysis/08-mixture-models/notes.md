---
title: "Notlar"
source: content/C5-data-analysis/08-mixture-models/notes.md
source_hash: "e6902647"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

K. Pearson iki normal eğrinin ilk karışımını 1894'te, W. F. R. Weldon'ın ölçtüğü Napoli'den 1000 yengecin çarpık histogramına uydurdu. Beş momenti eşitledi ve dokuzuncu dereceden bir denklemi elle çözdü [@pearson1894]. S. Yakowitz ve J. Spragins 1968'de normal dağılımların sonlu karışımlarının tanımlanabilir olduğunu ispatladı [@yakowitz1968].

A. Dempster, N. Laird ve D. Rubin 1977'de genel biçimi verdi, ona adını koydu, olabilirliğin hiçbir zaman azalmadığını ispatladı ve yakınsama hızını eksik bilgi cinsinden verdi [@dempster1977]. Parametrelerin yakınsadığına ilişkin ispatlarında bir boşluk vardı. C. F. J. Wu onu buldu ve 1983'te doğru koşulları verdi [@wu1983]. R. Neal ve G. Hinton 1998'de EM'yi tek bir fonksiyon üzerinde koordinat çıkışı olarak okudu; bu, artımlı ve seyrek çeşitlerini haklı çıkardı [@neal1998].

D. Rubin 1976'da eksik verinin mekanizmalarını tanımladı ve mekanizmanın ne zaman göz ardı edilebileceğini gösterdi [@rubin1976]. G. Schwarz 1978'de Bayes bilgi ölçütünü, bir modelin sonsal olasılığına bir yaklaşım olarak türetti [@schwarz1978]. Old Faithful'un verisi A. Azzalini ve A. W. Bowman'dan [@azzalini1990], penguenler K. Gorman, T. Williams ve W. Fraser'dan [@gorman2014], otomobiller R. Quinlan'dan [@quinlan1993] gelir.

## Buradan nereye

C12 Makine Öğreniminin Matematiği cildi, örtük değişkenli modelleri ve @def:gmm-elbo tanımındaki ELBO'nun basit $q$ dağılımlarından oluşan bir aile üzerinde maksimize edildiği varyasyonel çıkarımı ele alır. Bu bölüm $t$ dağılımlarının ve normal olmayan başka dağılımların karışımlarını, Bayesçi karışımları, EM'nin hızlandırılmış biçimlerini ve rastgele olmayan biçimde eksik veriyi dışarıda bırakır. Sonuncusu, mekanizmanın bir modelini gerektirir. McLachlan ve Peel ilk üçünü ele alır.

## Başka kitaplar

G. McLachlan ve D. Peel [@mclachlan2000], sonlu karışımları tanımlanabilirlik, sınırsız olabilirlik ve bileşenlerin sayısının seçimiyle birlikte derinlemesine ele alır. C. Bishop [@bishop2006, Bölüm 9], Gauss karışımları için EM'yi, k-ortalamalar limitini ve ELBO bakış açısını türetir. T. Hastie, R. Tibshirani ve J. Friedman [@hastie2009, Kısım 8.5], EM'yi iki değişken bloğu üzerinden bir maksimizasyon olarak verir.
