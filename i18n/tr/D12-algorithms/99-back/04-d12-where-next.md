---
title: Sonraki adım
source: content/D12-algorithms/99-back/04-d12-where-next.md
source_hash: "371c6e32"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık bir algoritmanın doğruluğunu bir değişmezle ispatlayabilir, maliyetini en kötü durumda, beklenen değerde ve amortize olarak sınırlayabilirsiniz. İndirgeme bağıntılarını Akra-Bazzi teoremiyle çözebilir, hızlı Fourier dönüşümüyle çarpma yapabilir, yığınlar, dengeli ağaçlar, özet tabloları ve birleştir-bul yapısı arasında seçim yapabilirsiniz. Açgözlü algoritmalar ve dinamik programlar tasarlayabilir, en büyük akışları ve en küçük kesimleri hesaplayabilir, metinlerde önek fonksiyonu ve sonek dizileriyle arama yapabilirsiniz. Cook-Levin teoremini ispatladınız ve sağlanabilirliğin zorluğunu düzeneklerle başka problemlere taşıyabilirsiniz. Bu beceriler birkaç yolu açar.

## D14 Hesaplama Karmaşıklığı

Bölüm 11, P ve NP sınıflarını Turing makineleri ve kullandıkları zamanla tanımladı ve iki sınıfın eşit olup olmadığını açık bıraktı. D14 bellek alanı, polinom hiyerarşisi, rastgele sınıflar, devreler ve sayma konularıyla ve sorunun neden zor olduğunu açıklayan engellerle devam eder. Dönüm noktası PCP teoremidir. Bu kitabın yanında F5 ve D4 de gerekir.

## D15 Rastgele Algoritmalar

Rastgele hızlı sıralama, rastgele seçim, özetleme ve Rabin ile Karp'ın parmak izleri, beklenen değerle yapılan bir analizle rastgele seçimler kullandı. D15 rastgeleliği bir tasarım yöntemi yapar: daraltmayla en küçük kesim, iki seçimin gücü, polinom özdeşliği testi, rastgele yürüyüşler, özetler ve Markov zinciri Monte Carlo. Bunun için D4 ve P4 de gerekir.

## C7 Kombinatoryal Optimizasyon

En büyük akış en küçük kesim teoremi, König teoremi ve matroidler üzerine Rado ile Edmonds teoremi, gizlenmiş hâlde doğrusal programlamanın dualite ifadeleridir. C7 bunu çokyüzlüler, tam birimodülerlik ve Edmonds'ın eşleme algoritmasıyla kesinleştirir. Bölüm 12'deki NP-zor problemler için, gezgin satıcı problemi için Christofides ve Serdyukov algoritmasına kadar yaklaşım algoritmaları verir. Bunun için C4 ve D3 de gerekir.

## D13 Kısmi Sıralı Kümeler, Kafesler ve Matroidler

Bölüm 7'deki açgözlü algoritma her ağırlıklı matroidde optimaldir ve yalnızca matroidlerde optimaldir. D13 matroidleri başlı başına inceler; rankları, kapanışları, minörleri, dualiteleri ve Tutte polinomuyla birlikte, D2'deki kısmi sıralı kümeler ve kafeslerle ele alır. D2 ve D3 gerekir.

## F5 Hesaplanabilirlik

Bölüm 11 zamanı tanımlamak için Turing makinelerini kullandı ve Bölüm 5 Ackermann fonksiyonuyla tanıştı. F5, bir makinenin hangi fonksiyonları hesaplayabildiğini sorar. Durma probleminin karar verilemez olduğunu ispatlar, Ackermann fonksiyonunun dışında kaldığı ilkel özyinelemeli fonksiyonları inceler ve Gödel'in birinci eksiklik teoremini ispatlar. İkinci teorem için ispatlanabilirlik üzerine iki koşulu literatürden alır. F2 gerekir.

## Daha sonra

D16 Sözderastgelelik, rastgeleliğin bir algoritmadan ne zaman çıkarılabileceğini sorar. D24 Devre ve İspat Karmaşıklığı, Bölüm 11'deki sınıfları birbirinden ayıracak alt sınırlar arar. D25 Olasılıksal Olarak Denetlenebilir İspatlar, birçok NP-zor problemin yaklaşık olarak çözülmesinin de zor olduğunu gösterir. D26 İnce Taneli Karmaşıklık, düzenleme uzaklığı ve tüm çiftler arası en kısa yollar gibi problemlerin neden Bölüm 6 ve 8'deki algoritmalardan daha hızlı algoritmalara direndiğini sorar. NP'deki problemlerin zorluğu aynı zamanda C9 Kriptografi'nin de temelidir.
