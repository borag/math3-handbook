---
title: Hazır mısınız?
source: content/D12-algorithms/00-front/02-d12-are-you-ready.md
source_hash: "dcfaa657"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, kitabın D1 Ayrık Matematik, P1 Olasılık, N1 Analiz, F1 İspatlar ve okul matematiğinden kullandığı becerileri denetler. 15 soru içerir. Soruları kalemle ve bilgisayarsız çözün. Çoğu kişi için yaklaşık 40 dakika yeterlidir. Cevaplar kitabın sonunda, @sec:d12-answers kısmındadır ve her cevap, becerinin öğretildiği kısmı belirtir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabında belirtilen kısmı okuyun. 1'den 4'e kadar olan sorular ve 6. soru Bölüm 1'den itibaren gereklidir. 5. soru Bölüm 2 için, 7'den 9'a kadar olan sorular Bölüm 4, 6 ve 9 için, 10. soru Bölüm 5 ve 7 için, 11. soru Bölüm 9 için gereklidir. 12'den 14'e kadar olan sorular Bölüm 1, 2, 4 ve 10 için, 15. soru Bölüm 3 için gereklidir.

## Büyüme ve maliyet

1. Şu fonksiyonları en yavaştan en hızlıya doğru büyüme sırasına koyun: $n^2$, $n \log_2 n$, $2^n$, $\sqrt{n}$, $n^3/1000$ ve $\log_2 n$. Sonra $3n^2 + 10n + 5 = \Theta(n^2)$ olduğunu ispatlayın.
2. D1'deki ikili aramayı $2, 3, 5, 7, 11, 13, 17, 19, 23, 29$ listesinde (konumlar 0'dan 9'a kadar) önce $x = 19$ için, sonra $x = 4$ için çalıştırın. Hangi elemanları $x$ ile karşılaştırır? Döngünün her turundan önce geçerli olan, $\mathit{lo}$ ve $\mathit{hi}$ ile ilgili bir özellik belirtin.
3. Sıralı $2, 5, 8$ ve $1, 3, 9, 10$ listelerini birleştirmeli sıralamanın yaptığı gibi birleştirin. Birleştirme kaç karşılaştırma yapar? $n$ sayı üzerinde birleştirmeli sıralamanın en kötü durumdaki karşılaştırma sayısı için indirgeme bağıntısını yazın.
4. Ana teoremi kullanarak $T(n) = 4T(n/2) + n$, $T(n) = 2T(n/2) + n$ ve $T(n) = T(n/2) + 1$ bağıntılarının büyüme mertebesini bulun.
5. Üç sayıyı karşılaştırmalarla sıralayan her yöntemin en kötü durumda neden 3 karşılaştırmaya ihtiyaç duyduğunu açıklayın.
6. $T(1) = 1$ olsun ve $n = 2, 4, 8, \dots$ için $T(n) = 2T(n/2) + n$ olsun. $k$ üzerinde tümevarımla $T(2^k) = 2^k (k + 1)$ olduğunu ispatlayın.

## Çizgeler

$G$ çizgesinin köşeleri $a, b, c, d, e, f$ ve ayrıtları $ab$, $ac$, $bd$, $be$, $cd$ ve $ef$'tir.

7. $G$ üzerinde $a$'dan başlayarak genişlik öncelikli aramayı çalıştırın ve her köşenin $a$'ya uzaklığını yazın.
8. $G$ üzerinde $a$'dan başlayarak derinlik öncelikli aramayı çalıştırın ve her köşenin komşularını alfabetik sırayla alın. Arama köşelere hangi sırayla ulaşır? $G$'nin hangi ayrıtı arama ağacının bir ayrıtı değildir?
9. Başka bir çizgede köşeler $s, a, b, c, t$ ve ayrıtların ağırlıkları $w(sa) = 4$, $w(sb) = 1$, $w(ab) = 2$, $w(ac) = 1$, $w(bc) = 5$ ve $w(ct) = 3$'tür. $s$'den başlayarak Dijkstra algoritmasını çalıştırın. Köşeleri hangi sırayla kesinleştirir ve $s$'den $t$'ye uzaklık kaçtır?
10. 9\. sorudaki çizge üzerinde Kruskal algoritmasını çalıştırın. Hangi ayrıtları alır ve ağacın ağırlığı kaçtır? Birleştir-bul yapısı hangi küme birleşimlerini yapar?
11. Dört işçi ve dört iş verilmiştir. 1. işçi $p$ ve $q$ işlerini, 2. işçi $p$ işini, 3. işçi $p$ ve $q$ işlerini, 4. işçi $q$, $r$ ve $s$ işlerini yapabilir. Hall teoremini kullanarak işçilerin hepsinin birbirinden farklı iş alamayacağını gösterin. Sonra üç işçinin her birine farklı bir iş verin.

## Olasılık ve toplamlar

12. $1, 2, \dots, n$ sayılarının bir permütasyonu düzgün rastgele seçiliyor. Gösterge değişkenlerini kullanarak ve beklenen değerin doğrusallığından yararlanarak, $\pi(i) = i$ olan $i$ konumlarının beklenen sayısını ve $\pi(i) > \pi(i + 1)$ olan $i < n$ konumlarının beklenen sayısını bulun.
13. Hilesiz bir zar altı gelene kadar atılıyor. $k$'den fazla atışın gerekmesi olasılığı kaçtır? Beklenen atış sayısı kaçtır?
14. $H_n = 1 + 1/2 + \dots + 1/n$ olsun. Toplamı bir integralle karşılaştırarak $\ln(n + 1) \le H_n \le 1 + \ln n$ olduğunu ispatlayın. İki sınırı $n = 4$ için kontrol edin.

## Karmaşık sayılar

15. $\omega = \cos(2\pi/8) + i \sin(2\pi/8)$ olsun. $\omega^0, \omega^1, \dots, \omega^7$ sekiz sayısını $x + iy$ biçiminde yazın. Bu sayıların karelerinin, her biri iki kez çıkan dört sayı, yani $1, i, -1, -i$ olduğunu ve $\omega^0 + \omega^1 + \dots + \omega^7 = 0$ olduğunu gösterin.
