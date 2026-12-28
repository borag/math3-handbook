---
title: Notlar
source: content/D1-discrete-mathematics/13-colorings-planar/notes.md
source_hash: "376f8528"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

F. Guthrie, 1852'de İngiltere'nin ilçelerinin haritasını boyarken dört rengin yeterli olduğunu fark etti. A. Cayley soruyu 1878'de Londra Matematik Derneği'nde gündeme getirdi ve 1879'da A. B. Kempe bir ispat yayımladı [@kempe1879]. 1890'da P. J. Heawood, Kempe'nin akıl yürütmesinin işlemediği bir harita buldu. Bu akıl yürütmeden beş renk ispatını kurtardı.

Soru bundan sonra 86 yıl açık kaldı. G. D. Birkhoff ve H. Heesch, soruyu çözen iki aracı geliştirdi. İndirgenebilir bir konfigürasyon, en küçük bir karşı örnekte bulunamaz. Yük boşaltma, bir çizge üzerinde yüklerin yerini değiştirir ve bir indirgenebilir konfigürasyonun mutlaka bulunduğunu gösterir. K. Appel ve W. Haken bu programı 1976'da bir bilgisayarın yardımıyla tamamladı [@appel1977]. N. Robertson, D. Sanders, P. Seymour ve R. Thomas 1997'de aynı türden daha kısa bir ispat verdi [@robertson1997]. G. Gonthier de bu ispatı 2005'te Coq ispat asistanında baştan sona kontrol etti [@gonthier2008]. R. Wilson bütün hikâyeyi genel okuyucu için anlatır [@wilson2014].

Dışbükey cisimler için $v - e + f = 2$ formülü, L. Euler'in 1750'de C. Goldbach'a yazdığı bir mektupta görülür. D. Richeson'ın kitabı, bu formülün ve onun birçok ispatının tarihidir [@richeson2008].

J. Mycielski, üçgen içermeyen ve kromatik sayısı büyük olan çizgeler için yapısını 1955'te verdi [@mycielski1955]. @exr:col-mycielski onun iki sayfalık notunu izler.

## Buradan nereye

D3 Çizge Teorisi, Brooks teoremini, Vizing teoremini ve Kuratowski teoremini ispatlar. Ayrıca başka yüzeyler üzerine çizilen çizgelerin boyamalarını inceler. Orada dört rengin yerini Heawood sınırı alır. Bölüm 15'teki olasılıksal yöntem, en kısa döngüsü uzun olan ve aynı zamanda kromatik sayısı büyük olan çizgeler verir. Bu, P. Erdős'ün 1959'dan kalma bir sonucudur. D12 Algoritmalar, kromatik sayının hesaplanmasının neden zor olduğu sorusuna döner. Bir çizgenin 3 renkle boyanıp boyanamayacağına karar vermek NP-tamdır. Düzlemsellik testi ise çizgenin büyüklüğüyle orantılı bir sürede yapılır.

## Başka kitaplar

D. West'in *Introduction to Graph Theory* kitabı [@west2001, Bölüm 5 ile 7 arası], bu konuları daha ayrıntılı işler ve çok sayıda alıştırma içerir. R. Diestel'in *Graph Theory* kitabı [@diestel2017, Bölüm 4 ve 5], standart lisansüstü ders kitabıdır ve düzlemin topolojisini özenle ele alır. L. Lovász, J. Pelikán ve K. Vesztergombi [@lovasz2003, Bölüm 13], düzlemsel çizgelerin ve beş renk teoreminin kısa ve okur dostu bir anlatımını verir. *Proofs from THE BOOK* [@aigner2018] kitabında Euler formülü ve düzlem çizgelerinin beş renkle boyanması üzerine bölümler vardır.
