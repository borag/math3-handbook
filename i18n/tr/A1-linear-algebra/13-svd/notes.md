---
title: Notlar
source: content/A1-linear-algebra/13-svd/notes.md
source_hash: "e2a90be7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Tekil değer ayrışımı iki yıl içinde iki kez bulundu. İtalyan geometrici Eugenio Beltrami, öğrenciler için yazdığı çift doğrusal formlar üzerine bir makalede, 1873'te bu ayrışımı tekil değerleri birbirinden farklı olan kare gerçek matrisler için yayımladı [@beltrami1873]. $\mathbf{y}^{\mathsf T}A\mathbf{x}$ formunu $\sigma_1x_1y_1 + \dots + \sigma_nx_ny_n$ toplamına çeviren, $\mathbf{x}$ ve $\mathbf{y}$ değişkenlerindeki ortogonal değişken değişimlerini nasıl seçeceğimizi sordu ve bizim yaptığımız gibi $\sigma_i^2$ değerlerini $\det(A^{\mathsf T}A - \lambda I)$ polinomunun kökleri olarak buldu. Camille Jordan aynı sonuca 1874'te başka bir yoldan ulaştı. Bu yol @prop:ellipse içindeki maksimuma yakındı; Jordan tekrarlanan değerleri de ele aldı [@jordan1874]. Sylvester 1889'da soruya geri döndü, Erhard Schmidt ise 1907'de soruyu integral denklemlerine genişletti. Orada @thm:eckart-young içindeki en iyi yaklaşım ortaya çıkar [@schmidt1907]. Gilbert Stewart bu erken tarihi anlatır [@stewart1993].

Tekil değer adı integral denklemleri teorisinden gelir ve ayrışım yarım yüzyıl boyunca saf matematikte kaldı. 1936'da Carl Eckart ve Gale Young, psikolojik test verileri üzerinde çalışırken, kesilmiş toplamın daha düşük rankta en iyi yaklaşım olduğunu yeniden ispatladılar [@eckart1936]. Sözde tersin iki kâşifi vardır: E. H. Moore onu 1920'de az kişinin okuduğu uzun bir makalede tanımladı, Roger Penrose ise 1955'te dört denklemiyle yeniden buldu [@penrose1955].

Bilgisayarlar için ayrışım, ancak kararlı bir biçimde hesaplanabildiğinde yararlı oldu. Magnus Hestenes, @alg:svd-jacobi içindeki tek taraflı Jacobi yöntemini 1958'de önerdi [@hestenes1958]. Gene Golub ve William Kahan, iki köşegenli matrisler üzerinden giden yöntemi 1965'te yayımladı [@golub1965]. Golub ve Christian Reinsch'in 1970 tarihli programı, LAPACK'in ve çoğu kütüphanenin tekil değer ayrışımı rutinlerinin atasıdır. @sec:image-compression kısmının sonundaki rastgele yöntemler 2000'li yıllara dayanır [@halko2011].

## Buradan nereye

Bölüm 14, tekil değer ayrışımını bir veri tablosuna uygular. Tablonun sütunları merkezlendiğinde sağ tekil vektörler temel bileşenlerdir ve @thm:eckart-young bunların veri için en iyi alt uzayı gerdiğini söyler. C3 cildi bu bölümün koşul sayısı ve tekil değer ayrışımı üzerine kurulur: algoritmaların kayan noktalı sayılardaki hatasını ve LAPACK yöntemlerini inceler. İstatistikte sözde ters, uzunluğu en küçük olan en küçük kareler çözümünü verir ve tekil değer ayrışımı, sütunları neredeyse doğrusal bağımlı olan bir doğrusal modeli uydurmanın standart yoludur. Makine öğrenmesinde düşük ranklı yaklaşım, büyük bir puan tablosunun iki ince matrisin çarpımıyla değiştirildiği öneri sistemlerinde ve sinir ağlarının ağırlık matrislerinin sıkıştırılmasında görülür.

Tekil değer ayrışımı, sonlu boyutlu iç çarpım uzayları arasındaki doğrusal dönüşümler için de vardır. Bu durumda ortogonal matrislerin yerini ortonormal tabanlar alır. Sonsuz boyutlu uzaylardaki operatörler için ayrışım, kompakt operatörlerin Schmidt ayrışımına dönüşür; bu, fonksiyonel analizin bir konusudur.

## Başka kitaplar

[@strang2023, Bölüm 7], tekil değer ayrışımını doğrusal cebirin merkezine koyar; @fig:svd-subspaces içindeki dört alt uzay resmini ve pek çok uygulamayı verir. [@trefethenbau1997, Ders 4 ve 5], tekil değer ayrışımını ve sayısal çalışmadaki kullanımlarını kısa ve açık biçimde anlatır; Ders 31 ise Golub ve Kahan yöntemini açıklar. [@golubvanloan2013, Bölüm 8], Jacobi yöntemleri de dâhil olmak üzere algoritmaları derinlemesine ele alır. [@higham2002, Bölüm 7], doğrusal denklem sistemlerinin koşul sayısını çözümler. [@hornjohnson2013, Bölüm 7], tekil değerler arasındaki eşitsizlikleri ispatlar. Bunların arasında @lem:weyl-singular ve @exr:svd-interlacing içindeki iç içe geçme de vardır.
