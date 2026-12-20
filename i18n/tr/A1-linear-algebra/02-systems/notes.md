---
title: Notlar
source: content/A1-linear-algebra/02-systems/notes.md
source_hash: "12dc9803"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Yok etmenin bilinen en eski anlatımı, yaklaşık iki bin yıl önce derlenmiş, yöntemleriyle birlikte problemlerden oluşan Çin kaynaklı bir derleme olan *Matematik Sanatı Üzerine Dokuz Bölüm* adlı eserin 8. bölümündedir. Bölümün girişindeki tahıl problemi buradan gelir. Kitabın yöntemi *fangcheng*, bir sistemin katsayılarını bir tahta üzerinde sayma çubuklarından oluşan sütunlar olarak yazar ve elemanları, bütün sütunları çaprazlama çarpıp çıkararak sıfırlar. Bu, @ex:nine-chapters içindeki kesirsiz yok etmedir. Yöntem ayrıca negatif sayıları, onları toplama ve çıkarma kurallarıyla birlikte, bu sayılar Avrupa'da kabul görmeden çok önce işler [@hart2011, Bölüm 1].

Avrupa'da bilinmeyenleri birer birer yok etmenin okul kitaplarındaki kuralı, *Arithmetica Universalis* adıyla basılan Isaac Newton'ın cebir derslerinde (1707) görülür ve on sekizinci yüzyılın ders kitapları aracılığıyla yayılır [@grcar2011]. Carl Friedrich Gauss (1809), gezegenlerin yörüngelerini hesaplarken en küçük kareler yönteminin normal denklemlerini çözmek için yok etmeyi kullandı ve bunun için astronomların ve haritacıların benimsediği bir gösterim getirdi [@grcar2011]. Grcar, yöntemin yirminci yüzyılın ortasında, elektronik bilgisayarların ilk kullanıcıları arasında Gauss'un adını nasıl taşımaya başladığını izler [@grcar2011]. Pivotların altını olduğu kadar üstünü de sıfırlayan türün adı, bir haritacılık el kitabında onu anlatan jeodezici Wilhelm Jordan'dan (1888) gelir. Althoen ve McLaughlin, B.-I. Clasen'in aynı yöntemi aynı yıl yayımladığını buldu [@althoen1987].

Gustav Kirchhoff (1845), @sec:networks kısmındaki akım yasalarını öğrenciyken ortaya koydu [@kirchhoff1845]. David Hilbert (1894), bugün adını taşıyan matrisi Legendre polinomları üzerine bir makalede inceledi [@hilbert1894]. Bu matrisin bilgisayar programlarını test etmek için kullanılması çok daha sonra olmuştur [@higham2002, Bölüm 28]. @thm:rref-unique teoreminin sütunlar üzerinde tümevarımla ispatı, Thomas Yuster'in (1984) tek sayfalık bir notundan alınmıştır [@yuster1984]. Yok etmedeki yuvarlama hatalarının, kısmi pivotlamanın uygulamada neden işe yaradığını gösteren çözümlemesi, 1950'lerde ve 1960'larda sayısal analizin başlıca başarılarından biriydi; Trefethen ve Bau kısa bir anlatım verir [@trefethenbau1997, Ders 22].

## Buradan nereye

Bölüm 3, her satır işlemini bir matrisle çarpma olarak yazar ve yok etmeyi $A = LU$ ayrışımına dönüştürür. Bölüm 4, $A\mathbf{x} = \mathbf{0}$ denkleminin çözüm kümesine sıfır uzayı adını verir. Bölüm 5, temel çözümlerin onun bir tabanı olduğunu gösterir. Bölüm 6, @thm:rank-nullity teoremini her doğrusal dönüşüm için rank-sıfırlık teoremine dönüştürür. @sec:homogeneous kısmının sonundaki kare matris için denk koşullar, Bölüm 3 ve Bölüm 7'de tersinir bir matris için uzun koşullar listesine dönüşür.

Yok etme, bilgisayarların yoğun sistemleri hâlâ çözme biçimidir: çoğu bilimsel yazılımın çağırdığı LAPACK kütüphanesinin rutinleri, onu kısmi pivotlamayla kullanır ve sayıların hızlı bellekte kalması için bloklar hâlinde düzenler. Akışkanların ya da yapıların simülasyonundan gelenler gibi büyük seyrek sistemler, sıfırları koruyan yok etmeyle ya da yinelemeli yöntemlerle çözülür; bu yöntemler C3 Sayısal Doğrusal Cebir cildinin konusudur. Kısmi pivotlamalı yok etmenin, en kötü durumda bütün basamakları kaybettiği hâlde uygulamada karşılaşılan bir matriste çok basamak kaybedip kaybedemeyeceği hâlâ tam olarak açıklanmış değildir. Trefethen ve Bau bilinenleri tartışır [@trefethenbau1997, Ders 22].

Bu kitapla birlikte gelen Lean kütüphanesinde satır indirgeme, hesaplayan bir fonksiyondur ve @sec:row-reduction kısmındaki teoremler bu fonksiyon hakkında ispatlanır. Modül, kitabın rankını, yani pivot sayısını, Mathlib'in boyutla tanımladığı rankla bağlar.

## Başka kitaplar

Strang [@strang2023, Bölüm 2], yok etmeyi ve $A = LU$ ayrışımını baştan itibaren sütun resmiyle ve çok sayıda şekille geliştirir. Hefferon [@hefferon2020, Bölüm Bir, Kısım I], bu bölümün olgularını, indirgenmiş biçimin tekliği için farklı bir ispatla özenle ispatlar ve kitabı ücretsiz okunabilir. Trefethen ve Bau [@trefethenbau1997, Ders 20 ile 22 arası], yok etmenin işlemlerini sayar ve bu cildi bitirmiş bir okur için kararlılığını açıklar. Hart [@hart2011], sayma tahtasının hikâyesini, *Dokuz Bölüm*'deki problemlerin çevirileriyle birlikte tam olarak anlatır.
