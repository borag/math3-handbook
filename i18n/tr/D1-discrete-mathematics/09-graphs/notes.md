---
title: Notlar
source: content/D1-discrete-mathematics/09-graphs/notes.md
source_hash: "86b2ac6b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Çizge teorisi, Euler'in Königsberg köprüleri üzerine yazdığı makaleyle başlar. Euler bu makaleyi 1736'da sunmuş, makale 1741'de yayımlanmıştır [@euler1741]. Euler bir çizge çizmedi. Kara parçalarına harflerle ad verdi ve her yürüyüşü bir kelime olarak yazdı. [@biggs1986], makaleyi İngilizce olarak ve daha pek çok erken dönem metniyle birlikte yeniden basar. İlk iki yüz yılın tarihini okumak için en iyi yer burasıdır.

İngilizcedeki “graph” (çizge) sözcüğü kimyadan gelir. Sylvester, 1878'de kimyacıların atomları harflerle, bağları çizgilerle gösteren formüllerini cebirin değişmezleriyle karşılaştırdı ve böyle bir çizime “graph” dedi [@sylvester1878]. Petersen çizgesi, Kempe'nin 1886 tarihli bir makalesinde yer alır. Petersen onu 1898'de, ayrıtları üç mükemmel eşlemeye bölünemeyen bir kübik çizge örneği olarak kullandı. Bunu Bölüm 12 açıklar. Çizgeler üzerine yazılan ilk kitap, 1936'da Kőnig tarafından yazıldı.

@thm:graph-havel-hakimi teoremindeki sınama iki kez bulundu: 1955'te Havel [@havel1955] ve 1962'de Hakimi [@hakimi1962] tarafından. Erdős ve Gallai, @exr:graph-erdos-gallai alıştırmasındaki eşitsizlikleri 1960'ta verdi. Onların teoreminin birçok kısa ispatı bilinir. Alıştırmanın çözümü, Choudum'un 1986 tarihli ispatını izler [@choudum1986].

Çizge izomorfizması, NP sınıfında olup P sınıfında olduğu bilinmeyen ve NP-tam olduğu da bilinmeyen az sayıdaki doğal problemden biridir. Babai'nin 2016 tarihli algoritması [@babai2016] yarı polinom zamanda çalışır.

## Buradan nereye

Bölüm 10 yürüyüşleri, yolları ve bağlantılı çizgeleri inceler ve köprüler için Euler teoremini ispatlar. Bölüm 11, ağaçları, yani en az ayrıtla bağlantılı olan çizgeleri inceler ve ucuz ağlar bulmak için @alg:graph-type içindeki çizge tipini kullanır. Bölüm 12, iki parçalı çizgelerdeki eşlemeleri, yani @sec:graphs-as-models içindeki iş problemini inceler. Bölüm 13, sınav problemindeki gibi bir çizgenin köşelerini boyar ve çizgeleri düzlemde çizer. Bölüm 14, 6 köşeli her çizgenin kendisinde ya da tümleyeninde bir üçgen bulunduğunu ve çok daha fazlasını ispatlar. A1, yürüyüşleri saymak için komşuluk matrisini kullanır ve P1, bir gezginin bir çizge üzerinde rastgele hareket etmesini sağlar. D3 Çizge Teorisi bütün bu konuları daha ileri götürür.

## Başka kitaplar

[@west2001, Bölüm 1], bu bölümün konularını daha çok alıştırmayla ele alır ve alıştırmaların birçoğu daha zordur. [@bondy2008, Bölüm 1] ve [@diestel2017, Bölüm 1] lisansüstü ders kitaplarıdır. Diestel'in ilk bölümü kısa ve yoğundur. [@lovasz2003, Bölüm 7], bilmecelerle daha yumuşak bir başlangıç sunar. [@levin2019, Bölüm 4] çevrimiçi ve ücretsizdir; bu cildin yaptığı gibi çizgeleri ayrık matematiğin içinde ele alır.
