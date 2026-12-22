---
title: "Notlar"
source: content/C5-data-analysis/02-linear-models/notes.md
source_hash: "2fbb0a16"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

A. M. Legendre en küçük kareler yöntemini 1805'te, kuyruklu yıldızların yörüngeleri üzerine bir ekte yayımladı [@legendre1805]. C. F. Gauss 1809'da ona normal hatalarla olasılıksal bir temel verdi ve onu 1795'ten beri kullandığını ileri sürdü [@gauss1809]. İkisi de normal denklemleri yok etmeyle çözdü; bu yöntem, Householder'ın 1958'deki yansımalarına [@householder1958] ve Golub'un 1965'teki QR yöntemine [@golub1965b] kadar 150 yıl boyunca kullanıldı.

Spline'lar regresyona yaklaşım teorisi yoluyla girdi. @eq:linm-cox-de-boor yinelemesini 1972'de M. G. Cox [@cox1972] ve C. de Boor [@deboor1972] birbirinden bağımsız olarak buldu; de Boor'un çalışması B-spline'ları spline'larla hesap yapmanın standart tabanı yaptı [@deboor1978]. @exr:linm-bases-same içindeki Marsden özdeşliği 1970'tendir [@marsden1970].

P. J. Huber dayanıklı istatistiği 1964 tarihli makalesiyle kurdu [@huber1964]. Normal modelin yakınındaki en kötü durumda en iyi sonucu veren konum kestiricisini aradı ve $\rho_c$'yi buldu (@exr:linm-huber). F. R. Hampel çöküş noktasını 1968 tarihli tezinde ve 1971 tarihli bir makalede tanımladı [@hampel1971]; P. J. Rousseeuw 1984'te, regresyonda çöküş noktası $1/2$'ye yakın olan en küçük ortanca kare ve en küçük kırpılmış kareler kestiricilerini önerdi [@rousseeuw1984].

R. Koenker ve G. Bassett regresyon kantillerini 1978'de tanımladı [@koenker1978]. En küçük mutlak sapmalar daha eskidir: R. J. Boscovich 1757'de, Dünya'nın biçimiyle ilgili ölçümlere bir doğruyu bu yöntemle uydurdu [@stigler1986].

## Buradan nereye

Bölüm 3, öngörücülerdeki en çok varyansın doğrultularını bulur (@sec:eym-svd). Bölüm 4 en küçük karelere cezalar ekler: ridge regresyonu ve çözümleri regresyon kantilleri gibi köşelerde bulunan lasso. Bölüm 6, bir polinomun derecesi ya da düğümlerin sayısı gibi modeller arasında çapraz doğrulamayla seçim yapar. Bölüm 8 eksik altı beygir gücünü EM ile doldurur, Bölüm 11 ise bir taban açılımının yerine, sonsuz sayıda taban fonksiyonu kullanabilen bir çekirdek koyar.

## Başka kitaplar

Hastie, Tibshirani ve Friedman [@hastie2009] taban açılımlarını, spline'ları ve düzleştirmeyi birçok örnekle ele alır. Seber ve Lee [@seber2003] doğrusal modelin teorisini tanılarıyla birlikte tam olarak verir. Huber [@huber1981] dayanıklı istatistiğin, de Boor [@deboor2001] ise spline'larla hesaplamanın klasiğidir.
