---
title: Notlar
source: content/D1-discrete-mathematics/01-counting/notes.md
source_hash: "ccc949f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Toplama ilkesi ve çarpma ilkesi saymanın kendisi kadar eskidir ve bunları ilk kullanan kişinin adını kimse söyleyemez. Hindistan'daki, Orta Doğu'daki ve Avrupa'daki ilk metinler bu ilkeleri birçok sayımda kullandı. Bir alfabeyle yazılabilecek kelimeleri, bir listeden karıştırılabilecek tatları ve bir şiirin ölçülerini saydılar. Bu sayımlar Bölüm 2'nin konusudur ve o bölüm bu hikâyenin bir kısmını anlatır.

El sıkışma sayımı basılı olarak çizge teorisinin çoğundan daha eskidir. Euler bunu 1736'da Königsberg'in yedi köprüsü üzerine yazdığı makalesinde yazdı. Makale 1741'de yayımlandı [@euler1741]. Kasabanın dört parçasındaki köprü sayılarının toplamının köprü sayısının iki katı olduğunu gözlemledi, çünkü her köprünün iki ucu vardır. @prop:handshake-count ispatı, onun argümanının başka sözcüklerle anlatılmasıdır. @ex:cnt-soccer-ball içindeki $v - e + f = 2$ formülü de onundur ve daha sonraki bir makalesinden gelir.

İki yoldan sayma birçok adla anılır. Bazı kitaplar buna Fubini ilkesi der. Bu ad, çift integralde integral sırasının değişmesi hakkındaki teoremden gelir, çünkü @eq:cnt-double bir çift toplamın sırasını aynı biçimde değiştirir. Bazıları ise buna iki yolla sayma der. [@aigner2018] bu konuya bir bölüm ayırır ve bölümdeki ispatlar birkaç satıra sığar.

Eşleme yoluyla ispat, yirminci yüzyılda başlı başına bir yöntem oldu. [@stanley2012] birçok alıştırmada bir eşleme ya da bir iki yoldan sayma ile kombinatoryal bir ispat ister ve her alıştırmayı zorluğuna göre derecelendirir. [@benjamin2003] iki yüzden fazla özdeşliği ispatlar ve her birini bir kümenin iki yoldan sayılmasıyla gösterir.

@exr:cnt-permutation-matrices içindeki, satır ve sütun toplamları verilmiş 0 ve 1 tabloları, istatistikte uzun bir geçmişe sahiptir. Orada bunlar toplamları sabit tablolardır. Anand, Dumir ve Gupta, toplamların 2 olduğu durumun sayısını 1966'da üreteç fonksiyonlarla buldu [@anand1966]. Genel toplamlar için kapalı bir formül bilinmiyor.

## Buradan nereye

Bölüm 2 çarpma ilkesini dizilimleri ve seçimleri saymak için kullanır; Bölüm 3, @ex:cnt-complement-bijection örneğindeki $s(n, k)$ sayısının binom katsayısı olduğunu gösterir. Bölüm 4 toplama ilkesini güvercin yuvası ilkesine dönüştürür, Bölüm 5 de toplama ilkesini kesişen kümeler için düzeltir. El sıkışma sayımı, çizgelerle ilgili ilk teorem olarak Bölüm 9'da yeniden karşımıza çıkar. P1 Olasılık, bir sayımı başka bir sayıma böler. Elemanları eşit olasılıklı sonlu bir küme üzerindeki her olasılık, bu bölümdeki bir sayımdır. D2 Kombinatorik, eşleme yoluyla ispatı başlıca aracı yapar.

## Başka kitaplar

[@lovasz2003, Bölüm 1] aynı ilkeleri birçok bilmeceyle işler ve bu bölüme en yakın kitaptır. [@levin2019, Bölüm 1] çevrimiçi ve ücretsizdir, ipuçlu birçok alıştırma içerir. [@stanley2012, Bölüm 1] daha zordur ve çok daha ileri gider. İlk kısmı daha ilk sayfadan eşlemelerle sayar. [@benjamin2003], bu bölümü okuyan birinin hemen başlayabileceği sayma ispatları kitabıdır.
