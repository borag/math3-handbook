---
title: Notlar
source: content/C1-numerical-analysis/07-direct-methods/notes.md
source_hash: "dde8b344"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Yok etme, matrislerden çok daha eskidir ve Gauss onu en küçük kareler üzerindeki çalışmasında kullanmıştır. Tarihçesi Higham'ın [@higham2002] Bölüm 9 notlarında anlatılır. Bu bölümün sorusu, yani yok etmenin yuvarlama hatalarıyla ne yaptığı, ilk elektronik bilgisayarlarla birlikte ortaya çıktı. 1947'de J. von Neumann ve H. H. Goldstine [@vonneumanngoldstine1947], pozitif tanımlı matrislerin tersinin alınması üzerine uzun bir hata analizi yayımladı. Bu analizde koşul sayısı bugünkü anlamıyla görülür. 1948'de A. M. Turing [@turing1948], yok etmeyi bir matrisin üçgen çarpanlara ayrışımı olarak yazdı ve bu yöntemin hatalarını inceledi. Bu analizler sonucun hatasını doğrudan sınırlıyordu ve sınırları büyük sistemler için fazla kötümserdi.

J. H. Wilkinson bu bakışı değiştirdi. 1961 tarihli makalesi [@wilkinson1961], yok etmenin geri hata analizini verdi. Bu makalede büyüme çarpanı, kısmi pivotlama için $2^{n - 1}$ sınırı ve tam pivotlama için çok daha küçük olan sınır yer alır. 1963 tarihli kitabı [@wilkinson1963], geriye doğru analizi standart yöntem hâline getirdi. C. B. Moler [@moler1967], 1967'de yinelemeli iyileştirmeyi inceledi. Üç köşegenli sistemler için indirgeme bağıntıları, fizikçi L. H. Thomas'ın adını taşır.

Seyrek yok etme, doğrusal programlamada ve güç şebekelerinde başladı. H. M. Markowitz [@markowitz1957], 1957'de pivotları dolguyu azaltacak biçimde seçti. S. Parter [@parter1961], 1961'de yok etmeyi bir matrisin çizgesi üzerinde betimledi. W. F. Tinney ve J. W. Walker [@tinneywalker1967], 1967'de en küçük derece sıralamasını kullandı. En küçük kareler için G. Golub [@golub1965b], 1965'te Householder QR yöntemini önerdi. P. Läuchli [@lauchli1961] ise daha 1961'de normal denklemlerin matristeki bilgiyi nasıl yitirdiğini göstermişti.

## Buradan nereye

Bölüm 8, @sec:dls-sparse içindeki dolgunun çok büyük olduğu seyrek sistemleri, yalnızca $A$ ile çarpan yöntemlerle çözer. Bölüm 9, özdeğerleri QR ayrışımıyla hesaplar. Bölüm 12, kapalı bir yöntemin her adımında Jacobi matrisiyle bir doğrusal denklem sistemi çözer ve bu sistem çoğu zaman bir bant sistemidir. C3 cildi, Sayısal Doğrusal Cebir, konuyu bütün ayrıntılarıyla işler: bloklu algoritmalar, koşul kestirimi, QR ve tekil değer ayrışımının hata analizi ve iç içe bölme ile çalışan seyrek doğrudan çözücüler.

## Başka kitaplar

Higham [@higham2002], bu bölümdeki her algoritmanın yuvarlama hataları için başvuru kitabıdır ve yalnızca andığımız sınırların ispatlarını içerir. Trefethen ve Bau [@trefethenbau1997], LU, Cholesky, en küçük kareler ve kararlılık konularını kısa derslerle ele alır. Golub ve Van Loan [@golubvanloan2013], algoritmaları bloklu biçimleriyle, bant, seyrek ve yapılı sistemlerle birlikte verir. Björck [@bjorck1996], en küçük kareler üzerine standart başvuru kitabıdır.
