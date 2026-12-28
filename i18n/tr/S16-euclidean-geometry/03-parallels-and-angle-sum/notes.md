---
title: Notlar
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/notes.md
source_hash: "03fd7ef9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Öklid, *Elemanlar*'ı İskenderiye'de, milattan yaklaşık 300 yıl önce yazdı. Beşinci postülatı şöyle der: iki doğruyu kesen bir doğrunun bir tarafta oluşturduğu iç açıların toplamı iki dik açıdan küçükse, bu iki doğru sınırsız uzatıldığında o tarafta kesişir [@heath1908]. Bu, @thm:pll-euclid-fifth ile verilen önermedir. Öklid, I. Kitabın ilk 28 önermesini bu postülat olmadan ispatlar. 16. önerme dış açı eşitsizliğidir (@thm:pll-exterior-inequality). 27. ve 28. önermeler, @sec:pll-alternate kısmındaki paralellik koşullarıdır. 29. önerme, yani bunların karşıtı olan @thm:pll-parallel-alternate, Öklid'in postülatı ilk kullandığı yerdir. 32. önerme iç açılar toplamıdır. Teoremlerimizin sırası Öklid'in sırasıdır.

Bu postülat öbür dördünden daha uzundur ve onlar kadar apaçık değildir; matematikçiler en başından beri onu öbür dördünü kullanarak ispatlamaya çalıştı. Milattan sonra beşinci yüzyılda Proklos, I. Kitap üzerine bir şerh yazdı. Batlamyus'un bir denemesini aktarır, onu reddeder ve kendi ispatını verir [@heath1908]. İspatı önce, iki paralelden birini kesen bir doğrunun ötekini de kestiğini savunur. Bu, @exr:pll-proclus alıştırmasındaki önermedir ve postülatın başka bir biçimidir. Proklos'un bu önerme için verdiği gerekçe, söylemeden, iki paralel doğrunun birbirinden hiçbir zaman çok uzaklaşmadığını varsayar. Sonraki ispatların çoğu da aynı yerde yanıldı: her biri, gücü postülata eşit olan bir önermeyi varsaydı. Aksiyom 6'nın bu biçimi, onu 1795'te yayımladığı Öklid baskısında kullanan John Playfair'e aittir [@oconnor1999pl].

1733'te İtalyan rahip Giovanni Girolamo Saccheri, “Her kusurdan arındırılmış Öklid” adlı bir kitap yayımladı [@oconnor2009sa]. @exr:pll-saccheri içindeki dörtgeni inceledi. Bu dörtgenin eşit olan iki açısı dik, geniş ya da dardır. Saccheri geniş durumun imkânsız olduğunu ispatladı ve bir çelişki umarak dar durum üzerinde birçok sayfa harcadı. Gerçek bir çelişki bulamadı ama bu yolda yeni bir geometrinin pek çok teoremini ispatladı. Adrien-Marie Legendre, bir üçgenin iç açıları toplamının en çok $180^\circ$ olduğunu postülatı kullanmadan ispatladı (@exr:pll-legendre). Bunu ve postülatın kendisi için birkaç ispatı, ilki 1794'te çıkan okul kitabının baskılarına koydu. Postülat için verdiği her ispatta bir boşluk vardı [@oconnor1999le].

Carl Friedrich Gauss, 1817 dolaylarında dar durumlu bir geometride çelişki olmadığına ikna olmuştu ama bunu yayımlamadı [@oconnor1996ne]. Cevap 1829 ve 1832'de basılı olarak geldi. Kazan'daki Nikolay Lobaçevski böyle bir geometriyi 1829'da yayımladı [@oconnor2000lo]. Macaristan'da János Bolyai ise onu 1831 ve 1832'de, babasının bir kitabına ek olarak yayımladı [@oconnor2004bo]. Onların geometrisinde, bir doğrunun dışındaki bir noktadan birçok paralel geçer ve her üçgenin iç açıları toplamı $180^\circ$'den küçüktür. Tarihçiler, Gauss'un bölümün başındaki ölçüm üçgenini Aksiyom 6'yı sınamak için tasarladığından emin değildir, ama bu ölçüm böyle bir sınama olabilirdi [@miller1972; @breitenberger1984; @scholz2004].

Son adım, Öklid geometrisi çelişkisizse yeni geometrinin de çelişkisiz olduğunun ispatıydı. Eugenio Beltrami 1868'de, Öklid uzayının içinde kurulmuş bir model verdi [@oconnor1996ne]. Böylece Aksiyom 6, öbür aksiyomlardan çıkmaz. David Hilbert bunu 1899'da geometri aksiyomlarına aldı [@hilbert1902] ve paralellik aksiyomunu Playfair'in biçiminde yazdı. Hikâyenin Yunanlarla ilgili kısmı [@heath1921v1] içinde anlatılır.

## Buradan nereye

Lobaçevski ve Bolyai'nin geometrisine bugün hiperbolik geometri denir. Bu geometride bir üçgenin iç açıları toplamı $180^\circ$'den pozitif bir sayı kadar eksiktir ve bu sayı üçgenin alanıyla orantılıdır. Küçük üçgenlerin iç açıları toplamı $180^\circ$'ye yakındır, bu yüzden uzayın küçük bir parçasındaki bir ölçüm iki geometriyi birbirinden ayıramaz. Doğru olarak büyük çemberlerin alındığı bir kürede ise iç açılar toplamı, @rem:pll-sphere içindeki gibi $180^\circ$'den büyüktür. Genel görelilik teorisinde uzayın geometrisi içindeki maddeye bağlıdır, bu yüzden hikâyenin Gauss'a verdiği soru bir fizik sorusudur.

Bu kitapta Aksiyom 6 hep bizimle kalır. Bölüm 4, iç açılar toplamını hem dik ya da geniş açılı bir üçgende en uzun kenarın bu açının karşısında olduğunu ispatlamak için hem de dik üçgenlerin eşlik kuralında kullanır. Bölüm 5, paralelkenarlarla ilgili her teorem için @thm:pll-parallel-alternate teoremini kullanır. Bölüm 6, farklı büyüklükte benzer üçgenlere ihtiyaç duyar; John Wallis 1663'te bu üçgenlerin var olmasının paralellik aksiyomunun bir başka biçimi olduğunu gösterdi [@oconnor1996ne]. @thm:pll-polygon-sum teoremindeki iç açılar toplamları, Bölüm 8'deki çevre açılarla yeniden karşımıza çıkar.

## Başka kitaplar

Kiselev [@kiselev2006] aynı sıraya sahiptir: paralellerden önce dış açı eşitsizliği, sonra aksiyom, sonra iç açılar toplamı ve çokgenler. Jacobs [@jacobs2003] paralel doğrular ve iç açılar toplamı üzerine, iki sütunlu ispatlarla birçok alıştırma verir. Hadamard [@hadamard2008] bu bölümün teoremlerini özenle ispatlar ve bir kısmı açı toplamları üzerine olan, daha zor birçok alıştırma içerir. Rusczyk [@rusczyk2006], @exr:pll-star ve @exr:pll-bisectors-angle tarzında, yarışmalardan alınmış açı problemlerinden oluşan bir bölüm içerir.
