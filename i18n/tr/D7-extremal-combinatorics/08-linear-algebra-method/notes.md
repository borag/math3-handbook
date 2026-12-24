---
title: Notlar
source: content/D7-extremal-combinatorics/08-linear-algebra-method/notes.md
source_hash: "a71a53f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Fisher, blok tasarımları için eşitsizliğini 1940'ta ispatladı [@fisher1940]. K. N. Majumdar, büyüklükler üzerindeki koşulu 1953'te kaldırdı [@majumdar1953]. E. R. Berlekamp, kesişimleri çift olan kümeleri 1969'da inceledi [@berlekamp1969]; kulüpleriyle birlikte kasabalar bu soruların daha sonraki bir biçimidir. R. L. Graham ve H. O. Pollak teoremlerini 1971'de, telefon ağlarında yönlendirme üzerine bir makalede ispatladı [@grahampollak1971]. H. Tverberg kısa ispatı 1982'de verdi [@tverberg1982].

Nokta kümeleri için polinomlarla çalışan yöntem 1977'de D. G. Larman, C. A. Rogers ve J. J. Seidel ile başladı [@larman1977]. Ek polinomları A. Blokhuis ekledi [@blokhuis1984]. D. K. Ray-Chaudhuri ve R. M. Wilson, tasarımlar üzerine çalışmalarında kapsama matrislerini kullandı [@raychaudhuri1975]. P. Frankl ve Wilson bir asal modülündeki biçimi buldu ve bu bölümdeki ilk iki kullanımı, yani Ramsey çizgelerini ve uzayın kromatik sayısını verdi [@franklwilson1981]. Erdős 1947'de çok daha büyük Ramsey çizgelerinin var olduğunu göstermişti [@erdos1947], ama ispatı böyle bir çizgeyi adıyla vermez. V. Grolmusz 2000'de sınırın 6 modülünde geçerli olmadığını gösterdi [@grolmusz2000]. Onun aileleri @exr:ldim-mod-six alıştırmasındaki ailelerdir.

K. Borsuk sorusunu 1933'te sordu [@borsuk1933]. J. Kahn ve G. Kalai'nin cevabı üç sayfalık bir makaledir [@kahnkalai1993]. Bu makale 1325 boyutunu verir. Bir süre, bu boyut için yapılan sayımdaki bir çarpan hakkında bir kuşku vardı. T. Jenrich, hakem denetiminden geçmemiş 2018 tarihli bir ön baskıda sayımı baştan sona inceledi ve doğruladı [@jenrich2018]. Tam ispat @sec:ldim-borsuk kısmında elinizdedir. A. Nilli, iki sayfalık bir notta boyutu küçülterek 946'ya indirdi [@nilli1994]. A. Hinrichs ve C. Richter 298'e ulaştı [@hinrichs2003]. A. V. Bondarenko, 65 boyutta en az 84 parça gerektiren 416 noktalı bir iki uzaklıklı küme buldu [@bondarenko2014]. T. Jenrich ve A. E. Brouwer bu noktaların 64 boyuttaki 352 tanesini aldı ve bunlar en az 71 parça gerektirir [@jenrich2014]. Bu, Aralık 2026'da hakemli bir makalede bildiğimiz en küçük boyuttur.

2026 tarihli iki metin daha fazlasını iddia ediyor. İkisi de hakem denetiminden geçmemiştir ve bu bölümdeki hiçbir şey onlara dayanmaz. M. Grinsztajn'ın Mayıs 2026 tarihli bir el yazması, 63 boyutta en az 65 parça gerektiren 321 noktalı bir küme iddia ediyor [@grinsztajn2026]. OpenAI'nin 23 Eylül 2026 tarihli bir ön baskısı, 9 boyutta, çapı daha küçük olan on kümenin birleşimi olmayan sonsuz bir kompakt küme iddia ediyor [@openai2026g].

B. Bollobás küme ikilileri için eşitsizliği 1965'te ispatladı [@bollobas1965] ve en küçük zayıf doygun çizgeleri 1968'de sordu [@bollobas1968]. L. Lovász 1977'de alt uzayları ve dış çarpımları bu soru çevresine getirdi [@lovasz1977]. Kümelerle ifade edilen çarpık biçim, Frankl'ın 1982 tarihli bir makalesindedir [@frankl1982]. G. Kalai zayıf doygun çizgeler için sınırı katı çatılar teorisiyle ispatladı [@kalai1984]. N. Alon, @exr:ldim-parts alıştırmasındaki gibi parçalara ayrılan kümeleri ele aldı [@alon1985a].

## Buradan nereye

Bu ciltteki Bölüm 9, polinomları yeniden kullanır. Orada işi bir polinomun sıfırları yapar ve boyut sayımı yalnızca ilk adımdır. D19'daki tasarım teorisi Fisher eşitsizliğinden başlar ve kapsama matrisleri orada geri döner. D5 bu eşitsizliği tasarımlar için kod teorisi içinde ispatlar ve Steiner sistemlerini ele alır. @thm:ldim-eventown içindeki $U \subseteq U^{\perp}$ alt uzayları, D5'in öz-ortogonal kodlarıdır. D3 çizgeleri matrislerinin özdeğerleriyle inceler ve @sec:ldim-graham-pollak kısmındaki negatif özdeğerler üzerine açıklama oraya aittir. Bütün $x_i x_j$ çarpımlarından oluşan vektörler, A2'deki tensör çarpımının ilk örneklerinden biridir.

## Başka kitaplar

J. Matoušek doğrusal cebirin kısa kullanımlarını [@matousek2010] kitabında topladı. Kitabın okunması kolaydır ve içinde Oddtown, Graham ve Pollak'ın teoremi ve Borsuk problemi vardır. S. Jukna yöntemi, bilgisayar bilimindeki kullanımlarıyla birlikte [@jukna2011] kitabında, Bölüm 13 ve 14'te ele alır. M. Aigner ve G. M. Ziegler, Graham ve Pollak'ın teoremini ve Borsuk problemine karşı örneği [@aigner2018] kitabında verir. L. Babai ve P. Frankl'ın ders notları [@babai1992] bütün konu için klasik kaynaktır.

Mathlib bu bölümün doğrusal cebirini içerir [@mathlib2026]. Bağımsız vektörler için sınır `LinearIndependent.fintype_card_le_finrank` adını taşır ve @exr:ldim-lean onu kullanır. Sayıların kuvvetlerinden oluşan determinant `Matrix.det_vandermonde` adını taşır.
