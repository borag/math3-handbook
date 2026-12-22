---
title: Notlar
source: content/C1-numerical-analysis/06-quadrature/notes.md
source_hash: "0bacebce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

I. Newton ve R. Cotes, adlarını taşıyan kuralları on sekizinci yüzyılın başında, eşit aralıklı noktalardaki interpolasyon polinomunu integre ederek buldu. C. F. Gauss 1814'te serbest düğümlerin dereceyi iki katına çıkardığını gördü ve 7 noktaya kadar düğümleri ve ağırlıkları elle hesapladı. C. G. J. Jacobi daha sonra bu kuralları ortogonal polinomlarla açıkladı. L. Euler ve C. Maclaurin, @sec:qdr-euler-maclaurin içindeki toplam formülünü 1730'lu ve 1740'lı yıllarda birbirinden bağımsız olarak buldu. Bu formül, integral almak için değil, yavaş yakınsayan serileri toplamak için bir araçtı. G. Peano 1913'te bir kuralın hatasının çekirdek biçimini verdi.

C. W. Clenshaw ve A. R. Curtis, @sec:qdr-clenshaw-curtis içindeki kuralı 1960'ta önerdi [@clenshaw1960]. Trefethen [@trefethen2008] 2008'de bu kuralın neden neredeyse Gauss kuralı kadar doğru olduğunu açıkladı. G. H. Golub ve J. H. Welsch, 1969'da Gauss kurallarını Jacobi matrisinin özdeğerlerinden hesapladı [@golub1969]. J. N. Lyness ve C. B. Moler, 1967'de türev almak için değişkenin karmaşık değerlerini kullandı [@lynessmoler1967]. W. Squire ve G. Trapp bunu 1998'de @sec:qdr-differences içindeki karmaşık adım türevine dönüştürdü [@squire1998]. Gauss-Kronrod çiftleri üzerine kurulu 1983 tarihli QUADPACK kütüphanesi [@piessens1983] hâlâ birçok sistemin içindedir. Gander ve Gautschi [@gander2000] 2000'de basit uyarlamalı programların nasıl başarısız olduğunu ve nasıl onarılacağını gösterdi.

## Buradan nereye

Bölüm 9, simetrik üç köşegenli matrislerin özdeğerlerini hesaplar. Bu, @sec:qdr-gauss içindeki Golub-Welsch algoritmasına hızını verir. Bölüm 10 ve 11, adi diferansiyel denklemler için yöntemleri bu bölümün kurallarından kurar. Runge-Kutta yöntemi, tek bir adımda yol boyunca hesaplanan değerlerle $\int y'$ için bir kuadratür kuralıdır. Adams yöntemi, tıpkı bir Newton-Cotes kuralı gibi, $y'$ fonksiyonunun geçmiş değerlerinin interpolasyon polinomunu integre eder. @sec:qdr-differences içindeki sonlu farklar, C10 cildinde, Sayısal KDD'de geri döner. Çok boyutlu integrallerde, çarpım kurallarının tıkandığı yerde işi C13 cildi, Monte Carlo Yöntemleri devralır.

## Başka kitaplar

Davis ve Rabinowitz [@davis1984], kuadratür üzerine standart başvuru kitabıdır. Hata teorisini, birçok kuralı ve tabloları içerir. Süli ve Mayers [@suli2003], Newton-Cotes, Gauss ve bileşik kuralları ve Euler-Maclaurin formülünü bu bölümün düzeyinde, tam ispatlarla ele alır. Trefethen [@trefethen2019], Gauss ve Clenshaw-Curtis kuadratürlerini programlarla birlikte kısa bir bölümde karşılaştırır. Higham [@higham2002], sonlu farkların ve kuadratür kurallarındaki toplamların yuvarlama hatalarını tartışır.
