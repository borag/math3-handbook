---
title: Notlar
source: content/D1-discrete-mathematics/03-binomial/notes.md
source_hash: "e7c45f41"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Binom katsayılarının üçgeni B. Pascal'dan çok daha eskidir. Hindistan'da Pingala'nın dize kuralları üzerine yazılan şerhler, bunların arasında Halayudha'nın onuncu yüzyıldaki şerhi, bir vezindeki uzun ve kısa heceleri saymak için bu üçgeni kurmuştur. İran'da el-Kerecî ve daha sonra Ömer Hayyam bu üçgeni 1000 ile 1100 yıllarında biliyordu. Çin'de Jia Xian on birinci yüzyılda onu kök almak için kullandı. Yang Hui 1261'de, Zhu Shijie ise 1303'te bu üçgeni bastırdı. Avrupa'da basılı olarak 1527'den beri görülür. Pascal'ın 1654'te yazılan ve 1665'te basılan *Aritmetik üçgen üzerine inceleme* adlı eseri üçgenin özelliklerini dikkatle ispatladı ve onu şans problemlerinde kullandı. Üçgen onun adını aldı. [@knuth2011, Kısım 7.2.1.7] bu tarihi ayrıntılı anlatır.

@thm:vandermonde özdeşliği, onu 1772'de yayımlayan A.-T. Vandermonde'un adını taşır, ama Zhu Shijie 1303'te aynı özdeşliği ifade etmişti. “Hokey sopası” adı yenidir ve @fig:pascal-identities içindeki resimde görülen biçimden gelir.

J. Bertrand oy sayımı problemini 1887'de ortaya attı ve bir indirgeme bağıntısıyla çözdü. Aynı yıl D. André, oyların kötü sıralarını sayarak doğrudan bir ispat verdi. Kısım 5'teki yansıma yoluyla ispat çoğu kez André'nin yansıma yöntemi diye anılır. Ancak [@renault2008], André'nin kendi argümanının yolların bir yansımasını değil, oyların bir permütasyonunu kullandığını gösterir. W. Feller, yansıma ilkesini olasılığın standart bir aracı hâline getirdi [@feller1968, Bölüm III]. Bu ilke orada rastgele yürüyüşlerde işe yarar.

E. Lucas, Kısım 6'daki teoremi 1878'de yazdığı uzun bir makalede ispatladı [@lucas1878]. E. Kummer 1852'de ilgili bir kural bulmuştu: $\binom{n}{k}$ sayısını bölen $p$'nin en büyük kuvveti $p^c$'dir. Burada $c$, $k$ ile $n - k$ sayıları $p$ tabanında toplanırken oluşan elde sayısıdır. @fig:sierpinski-pascal içindeki örüntü Sierpinski üçgenidir; adını, onu 1915'te tuhaf özellikleri olan bir eğri olarak inceleyen W. Sierpinski'den alır.

@prop:central-binomial-bounds içindeki sınırlar ve $\binom{2n}{n}$ sayısını bölen asallar P. Çebişev'e kadar uzanır. Çebişev 1852'de $n$ ile $2n$ arasında her zaman bir asal bulunduğunu ispatladı. 1932'de P. Erdős, yalnızca merkezî binom katsayısını ve @exr:bin-primes-product içindeki sınırı kullanan kısa bir ispat buldu. [@aigner2018, Bölüm 2] bu ispatı verir.

## Buradan nereye

Bölüm 5, Kısım 3'teki alterne toplamları içerme ve dışlama ilkesi için kullanır. Bölüm 7, $(1 + x)^n$ ifadesinin katsayılarını üreteç fonksiyonların ilk örneği olarak ele alır. Ayrıca Kısım 5'teki Catalan sayılarını başka birçok yoldan sayar. Bölüm 8, Kısım 2'nin $j^2$ için yaptığı gibi, kuvvetleri Stirling sayılarıyla binom katsayılarının toplamı olarak yazar. Bölüm 16 faktöriyellerin ve kuvvetlerin büyümesini, Kısım 4'tekilere benzer tahminlerle karşılaştırır. P1 Olasılık, @fig:binomial-rows içindeki satırları binom dağılımına dönüştürür ve de Moivre-Laplace teoremini ispatlar. Yansıma ilkesi P1'de rastgele yürüyüşler için temel bir araçtır. Lucas teoremi ise sayılar kuramında ve sonlu cisimlerin incelenmesinde yeniden karşımıza çıkar.

## Başka kitaplar

[@graham1994, Bölüm 5], binom özdeşlikleri için standart başvuru kaynağıdır. Çok daha fazla özdeşlik ve bunları bulmak için bir yöntem içerir. [@lovasz2003, Bölüm 3], Pascal üçgenini ve kafes yollarını bu bölümün hızında ele alır. [@stanley2012, Bölüm 1], katsayıları sayımsal kombinatorik içine yerleştirir. [@feller1968, Bölüm III], kafes yollarını, yansımayı ve oy sayımlarını olasılığın bir parçası olarak işler.
