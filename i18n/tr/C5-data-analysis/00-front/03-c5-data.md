---
title: "Bu kitabın verileri"
source: content/C5-data-analysis/00-front/03-c5-data.md
source_hash: "245f3d2f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitap boyunca herkese açık dokuz veri kümesi kullanılır. Kopyalar `examples/C5/data/` klasöründeki CSV dosyalarıdır; bir başlık satırları vardır, değerler virgülle ayrılır ve eksik bir eleman için `NA` değeri yazılır. Her dosya 300 KB'den küçüktür. Bu klasörün `README.md` dosyası her dosyanın kaynağını, DOI'sini ya da adresini, lisansını, indirilme tarihini ve SHA-256 özetini kaydeder. `examples/C5` ve `figs/C5` programları yalnızca bu dosyaları okur. Bir veri kümesiyle ilk kez karşılaşan bir bölüm onun kaynağını, büyüklüğünü ve bir satırının anlamını yineler.

## Iris

Fisher ve Anderson'ın iris verisi [@fisher1936; @anderson1935] 150 çiçeğin santimetre cinsinden dört ölçümünü verir: çanak yaprağın ve taç yaprağın uzunluğu ve genişliği. Bir satır bir çiçektir; türü setosa, versicolor ve virginica türlerinden biridir ve her türden 50 çiçek vardır. Kaynak, UCI Machine Learning Repository'nin `bezdekIris.data` dosyasıdır; DOI'si 10.24432/C56C76, lisansı CC BY 4.0'dır. Bu dosya, daha eski olan `iris.data` dosyasının 35 ve 38 numaralı satırlarını düzeltir ve A1 Bölüm 14'ün dosyasıdır. `iris.csv` kopyası bir başlık ekler ve türün önündeki `Iris-` ön ekini atar. Onu Bölüm 1, 3 ve 7 kullanır.

## Palmer penguenleri

Gorman, Williams ve Fraser'ın penguen verisi [@gorman2014], Antarktika'daki Palmer İstasyonu yakınındaki üç adada yaşayan üç türden 344 kuşu anlatır. Bir satır bir kuştur; türünü, adasını, gaga uzunluğunu, gaga derinliğini, yüzgeç uzunluğunu, vücut kütlesini, cinsiyetini ve yılını verir. 342 kuşun dört vücut ölçümünün hepsi vardır, bunların 333'ünün cinsiyeti de vardır. Kaynak, palmerpenguins R paketinin `penguins.csv` dosyasıdır; DOI'si 10.5281/zenodo.3960218, lisansı CC0'dır. `penguins.csv` kopyası bu dosyanın değiştirilmemiş hâlidir. Onu Bölüm 1, 3, 5, 7 ve 8 kullanır.

## Old Faithful

Azzalini ve Bowman'ın gayzer verisi [@azzalini1990], Old Faithful gayzerinin Ağustos 1985'teki 299 püskürmesini verir. Bir satır bir püskürmedir; püskürmeden önceki bekleme süresini ve püskürmenin süresini dakika cinsinden verir. Kaynak, MASS R paketinin `geyser` veri kümesidir; lisansı GPL-2 ya da GPL-3'tür ve Rdatasets projesinin CSV kopyası kullanılmıştır. Geceleyin bazı süreler yalnızca kısa, orta ya da uzun olarak kaydedilmiştir ve MASS bunları 2, 3 ve 4 dakika olarak kodlar. `geyser.csv` kopyası satır numaralarını atar ve kodlanmış 78 süre, yani 23 kısa, 2 orta ve 53 uzun süre için 1 olan `duration_coded` sütununu ekler. Bekleme süreleri eksiksizdir; süreler ise her kullanımda yalnızca süresi ölçülmüş 221 püskürmeyle sınırlanır. Onu Bölüm 1 ve 8 kullanır.

## Kırmızı şaraplar

Cortez ve arkadaşlarının şarap verisi [@cortez2009], Portekiz'in Vinho Verde bölgesinden 1599 kırmızı şarabı verir. Bir satır bir şaraptır; asitlik ve alkol gibi 11 kimyasal ölçümünü ve 0 ile 10 arasında bir kalite notunu verir. Kaynak, UCI deposunun `winequality-red.csv` dosyasıdır; DOI'si 10.24432/C56S3T, lisansı CC BY 4.0'dır. Kopya, noktalı virgüllerin yerine virgül, sütun adlarındaki boşlukların yerine de alt çizgi kullanır. Onu Bölüm 1, 4, 6 ve 10 kullanır.

## Meme tümörleri

Street, Wolberg ve Mangasarian'ın Wisconsin tanı verisi [@street1993], 212'si kötü huylu ve 357'si iyi huylu 569 meme tümörünü anlatır. Bir satır bir tümördür; bir kimlik numarasını, `M` ya da `B` tanısını ve bir görüntüdeki hücre çekirdeklerinin 30 ölçümünü verir. Bunlar 10 niceliğin ortalaması, standart hatası ve en büyük üç değerinin ortalamasıdır. Kaynak, UCI deposunun `wdbc.data` dosyasıdır; DOI'si 10.24432/C5DW2B, lisansı CC BY 4.0'dır. `wdbc.csv` kopyası, `wdbc.names` dosyasındaki adlarla bir başlık ekler. 30 ölçüm iki sınıfı bir hiperdüzlemle ayırır, bu yüzden Bölüm 5'in lojistik uyumları ortalamalardan oluşan 10 sütunu kullanır. Onu Bölüm 5 ve 11 kullanır.

## El yazısı rakamlar

Alpaydin ve Kaynak'ın rakamları [@alpaydin1998], UCI deposundaki Optical Recognition of Handwritten Digits veri kümesinin 1797 el yazısı rakamdan oluşan test kümesidir. DOI'si 10.24432/C50P49, lisansı CC BY 4.0'dır. Kitap her rakamı iki biçimde tutar.

- `digits8x8.csv`, `optdigits.tes` dosyasından: bir satır, 8'e 8 bloktan oluşan bir görüntüdür; 0 ile 16 arasında 64 sayımı ve rakamı verir. `p` harfinden sonra $8i + j$ gelen sütun, 0'dan başlayarak sayılan $i$ satırındaki ve $j$ sütunundaki bloğu tutar. Onu Bölüm 3, 5, 9, 10 ve 12 kullanır.
- `digits32-part1.csv` ve `digits32-part2.csv`, `optdigits-orig.windep` dosyasından: aynı rakamlar, aynı sırayla, 32'ye 32 piksellik ikili bit eşlemler olarak; 899 satır ve 898 satır. Bir satır, 256 onaltılık basamakla yazılmış bir bit eşlem ve rakamdır. `digits8x8.csv` dosyasındaki her sayım, 4'e 4 piksellik bir blokta değeri 1 olan piksellerin sayısıdır. Bit eşlemleri Bölüm 10 kullanır.

## Otomobiller

Quinlan'ın Auto MPG verisi [@quinlan1993] 398 otomobil verir. Bir satır bir otomobildir; galon başına milini, silindir sayısını, motor hacmini, beygir gücünü, ağırlığını, ivmelenmesini, model yılını, menşeini ve adını verir. Altı otomobilin beygir gücü eksiktir, yani 392 satır eksiksizdir. Kaynak, UCI deposunun `auto-mpg.data` dosyasıdır; DOI'si 10.24432/C5859H, lisansı CC BY 4.0'dır. `auto-mpg.csv` kopyası virgül kullanır, bir başlık ekler ve eksik beygir gücü için `NA` yazar. Onu Bölüm 1, 2, 6, 8 ve 11 kullanır.

## Zachary'nin karate kulübü

Zachary [@zachary1977], bir üniversite karate kulübünün 34 üyesi arasındaki bağları, kulüp ikiye bölünmeden önce kaydetti. Kaynak, NetworkX Python paketinin `karate_club_graph` fonksiyonudur; lisansı BSD 3-Clause'dur. `karate-edges.csv` dosyasında bir satır, 78 bağdan biridir ve iki üyesiyle verilir. `karate-members.csv` dosyasında bir satır, bir üye ve bu üyenin bölünmeden sonra katıldığı kulüptür. Üyeler, makaledeki gibi, 1'den 34'e kadar numaralanmıştır. NetworkX her bağ için bir ağırlık verir, ama 7 çiftte matrisinin iki elemanı birbirinden farklıdır, bu yüzden kopya ağırlıkları dışarıda bırakır. Onu Bölüm 9 kullanır.

## Dünya şehirleri

`cities.csv` dosyası, GeoNames yer adları dizininin [@geonames] `cities15000` dosyasından, altı kıtada 20 büyük şehir verir; lisansı CC BY 4.0'dır. Bir satır bir şehirdir; adını, ülke kodunu, GeoNames kimlik numarasını, enlemini ve boylamını verir. Bölüm 3, şehirler arasındaki uzaklıkları çok boyutlu ölçekleme için kullanır.

## Simüle veriler

Simüle veriler yalnızca bir teorem, gerçeğin bilinmesine ihtiyaç duyduğunda ortaya çıkar; örneğin lasso için seyrek bir vektör ya da tamamlama için rankı bilinen bir matris. Metin, resim yazısı ve program böyle verilere simüle der. Program tohumu sabitler, bu yüzden her çalıştırma aynı sayıları verir. Simüle veriler `examples/C5/data/` içinde saklanmaz.
