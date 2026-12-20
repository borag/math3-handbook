---
title: Notlar
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/notes.md
source_hash: "6eccf8eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Dört merkezden ikisi Öklid'in *Elemanlar* adlı kitabındadır. IV. Kitabın 4. önermesi, verilen bir üçgenin içine bir çember çizer: Öklid iki açının açıortayını çizer, kesişme noktasını merkez alır ve üç kenara inilen dikmelerin eşit olduğunu gösterir [@joyce1996iv4]. 5. önerme, iki orta dikmeyle bir üçgenin çevresine bir çember çizer [@joyce1996iv5]. Öklid üçüncü orta dikmenin de aynı noktadan geçtiğini söylemez, ama ispatları bunu gösterir [@heath1908].

Arşimet, milattan önce üçüncü yüzyılda, düzlemsel şekillerin dengesi üzerine bir kitap yazdı. Orada bir üçgenin ağırlık merkezinin her kenarortay üzerinde olduğunu, yani kenarortayların kesiştiği noktada bulunduğunu ispatladı [@heath1897]. @rem:ctr-balance içindeki ince şeritlerle yapılan akıl yürütme, onun ispatının kısa bir biçimidir.

Yüksekliklerin noktadaş olması *Elemanlar* içinde yoktur. Yunan matematikçileri bunu biliyor olabilir: Arşimet'e atfedilen bir önerme ve Pappus'un bir bölümü bunu ispatsız kullanır. Basılmış en eski ispatlardan biri Pierre Hérigone'un 1634 tarihli *Cursus Mathematicus* kitabındadır. @thm:ctr-orthocentre içindeki daha büyük üçgenle yapılan ispat, 1804'te François-Joseph Servois tarafından basıldı ve Carl Friedrich Gauss onu 1810'da yeniden verdi. İngilizcedeki “orthocentre” (diklik merkezi) adı ancak 1860'larda ortaya çıktı [@mackay1883].

Leonhard Euler, yalnızca dört merkezi bilinen bir üçgeni çizmek istedi. 1767'de yayımlanan bir makalede merkezler arasındaki uzaklıkları kenarlar cinsinden hesapladı ve bu arada $O$, $G$ ve $H$ noktalarının doğrusal olduğunu ve $GH = 2\,OG$ olduğunu buldu [@euler1767]. İspatında uzun hesaplar kullandı. @thm:ctr-euler-line içindeki benzer üçgenlerle yapılan ispat çok daha sonradır.

Dokuz nokta çemberini birkaç kişi buldu. Charles Brianchon ve Jean-Victor Poncelet dokuz noktayı 1821'de yayımladı [@brianchon1821]. Karl Feuerbach 1822'de çemberin iç teğet çembere ve kenarlarının doğrularına dışarıdan teğet olan üç çembere değdiğini ispatladı [@oconnor2010fe]. Coxeter ve Greitzer bu hikâyeyi anlatır ve Feuerbach teoremini ispatlar [@coxeter1967].

## Buradan nereye

Bölüm 10, $\operatorname{area} = r s$ formülünün kullandığı alan bilgilerini alan aksiyomlarından ispatlar. Bölüm 11, bu bölümdeki cetvel ve pergelle çizimlerin doğru olduğunu ispatlar. Bölüm 12 ise ağırlık merkezi ve çevrel çemberin merkezi hakkındaki bilgileri koordinatlarla yeniden ispatlar. Ağırlık merkezi N2'de, çift katlı integrallerle hesaplanan bir levhanın kütle merkezi olarak geri döner.

Bu bölümdeki dört merkez yalnızca başlangıçtır. Clark Kimberling'in *Encyclopedia of Triangle Centers* kitabı, benzer biçimde tanımlanan on binlerce üçgen noktasını sıralar ve bunların birçoğu Euler doğrusu üzerindedir. Bu bölümün yönteminin genel bir biçimi de vardır: 1678 tarihli Ceva teoremi. Köşelerden karşı kenarlara çizilen $AD$, $BE$, $CF$ doğru parçaları ancak ve ancak şu eşitlik sağlanırsa bir noktada kesişir:
$$ \frac{BD}{DC} \cdot \frac{CE}{EA} \cdot \frac{AF}{FB} = 1 . $$
Kenarortaylarda her oran 1'dir. Açıortaylarda, Bölüm 6'daki açıortay teoremi $\tfrac{c}{b} \cdot \tfrac{a}{c} \cdot \tfrac{b}{a} = 1$ çarpımını verir.

## Başka kitaplar

Kiselev [@kiselev2006], bir üçgenin özel noktalarına ayrılmış kısa bir kısımda dört noktadaşlık teoremini ispatlar. Jacobs [@jacobs2003], noktadaşlık teoremleri üzerine, çok sayıda çizim alıştırması içeren bir bölüm sunar. Hadamard [@hadamard2008], Euler doğrusunu ve dokuz nokta çemberini ispatlar ve daha zor birçok problem verir. Coxeter ve Greitzer [@coxeter1967] kitaplarına bu noktalarla, Ceva teoremiyle ve dokuz nokta çemberiyle başlar. Rusczyk [@rusczyk2006], merkezleri yarışma problemlerinde kullanır.
