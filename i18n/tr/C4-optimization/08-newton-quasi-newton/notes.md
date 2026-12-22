---
title: Notlar
source: content/C4-optimization/08-newton-quasi-newton/notes.md
source_hash: "d5e857c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Denklemler için Newton yöntemi, on yedinci yüzyılda I. Newton ve J. Raphson'a dayanır ve bu yöntemin tarihini N1'in notları anlatır. Minimizasyon için yöntem $\nabla f = 0$ denklemine uygulanır. C. F. Gauss gezegenlerin ve kuyruklu yıldızların yörüngelerini en küçük karelerle hesapladı ve 1809 tarihli kitabında en küçük kareleri hataların normal yasasından türetti [@gauss1809]. Gauss-Newton yöntemi onun adını taşır. K. Levenberg 1944'te bu yöntemin matrisine birim matrisin bir katını ekledi. Böylece adım kısalır ve negatif gradyana doğru döner [@levenberg1944]. D. Marquardt 1963'te aynı adımı buldu ve sönümlemeyi adımdan adıma değiştiren bir kural verdi [@marquardt1963].

Argonne Ulusal Laboratuvarı'nda fizikçi olan W. Davidon, ilk yarı Newton yöntemini 1959 tarihli bir raporda yazdı [@davidon1959]. Yöntem, ters Hesse matrisinin bir yaklaşığını tutar ve her adımdan sonra bu yaklaşığı gradyanın değişimine göre günceller. Rapor, 1991'de SIAM Journal on Optimization dergisinin ilk sayısında yayımlandı. R. Fletcher ve M. Powell yöntemi 1963'te inceledi ve yöntemin güncellemesine bugün DFP denir. 1970'te dört makale, her biri kendi gerekçesiyle, BFGS güncellemesini buldu [@broyden1970; @fletcher1970; @goldfarb1970; @shanno1970]. Broyden rankı iki olan güncellemelerden oluşan bir ailenin, Fletcher matrisleri pozitif tanımlı tutan bir ailenin, Goldfarb ağırlıklı bir normdaki en küçük değişimin, Shanno ise matrislerin koşullanmasının üzerinde durdu.

P. Wolfe 1969'da yeterli azalma ve eğrilik koşullarını ortaya koydu ve bunların yakınsama verdiğini ispatladı [@wolfe1969]. J. Dennis ve J. Moré 1974'te, birim adımlı bir yarı Newton yönteminin ancak ve ancak matrisleri adımlar boyunca Hesse matrisi gibi davranıyorsa süperlineer yakınsadığını ispatladı [@dennis1974]. J. Nocedal 1980'de yalnızca son $m$ tane $(s_i, y_i)$ çiftini tuttu ve ters güncellemeyi iki döngülü özyinelemeyle uyguladı [@nocedal1980]. Bu değişiklikle yöntem yalnızca $O(mn)$ bellek ister; böylece büyük pürüzsüz problemler için olağan yöntem hâline geldi.

@sec:qnwt-damped kısmındaki sönümlü Newton çözümlemesi S. Boyd ve L. Vandenberghe'yi izler [@boyd2004, Kısım 9.5]. Y. Nesterov ve A. Nemirovski, sınırları yalnızca Newton azalmasına bağlı olan öz-uyumlu fonksiyonları tanımladı.

## Buradan nereye

Bölüm 9, engel fonksiyonları üzerinde sönümlü Newton adımları atar. Öz-uyumluluk bu adımları denetler ve @def:qnwt-decrement tanımındaki azalma, bir merkezleme adımının ne zaman bittiğini söyler. Bölüm 10, kuadratik modeldeki Hesse matrisini $L I$ ile değiştirir ve pürüzsüz olmayan bir terim ekler. Bölüm 11, gradyanı rastgele bir kestirimle değiştirir. Bu tür kestirimlerin farkları gürültülüdür, bu yüzden yarı Newton yönteminin $(s_k, y_k)$ çiftlerini orada kullanmak zordur. Bölüm 12, Hesse matrisinin pozitif tanımlı olmasının gerekmediği dışbükey olmayan problemleri ele alır; orada @sec:qnwt-modified kısmındaki fikirler yeniden karşımıza çıkar.

## Başka kitaplar

J. Nocedal ve S. Wright [@nocedal2006], bu bölümün yöntemleri için standart kaynaktır. Bölüm 3 doğru aramalarını, Bölüm 4 güven bölgelerini, Bölüm 6 ve 7 yarı Newton yöntemlerini ve L-BFGS'yi, Bölüm 10 en küçük kareleri ele alır. S. Boyd ve L. Vandenberghe [@boyd2004, Bölüm 9], dışbükey problemler için Newton yöntemini azalma ve öz-uyumlulukla birlikte verir.
