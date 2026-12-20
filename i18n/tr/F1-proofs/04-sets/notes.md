---
title: Notlar
source: content/F1-proofs/04-sets/notes.md
source_hash: "ad868b1c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Georg Cantor küme teorisini 1874 ile 1897 arasında kurdu. Teorisine, trigonometrik serilerin yakınsaklığı üzerine bir sorudan geldi. Bu soru onu doğrunun nokta kümelerini incelemeye ve sonsuz kümeleri karşılaştırmaya götürdü. Teorinin son anlatımı bir kümenin tanımıyla açılır: sezgimizin ya da düşüncemizin belirli ve ayrı nesnelerinin bir bütün olarak toplanmasıdır [@cantor1895]. @def:set bu tanıma yakındır. Bölüm 10, Cantor'un sonsuz kümeleri nasıl karşılaştırdığını anlatır.

@sec:set-algebra kısmındaki yasalar küme teorisinden daha eskidir. George Boole “ve”, “veya” ve “değil” yasalarını 1847 ve 1854'te bir sınıflar cebiri olarak yazdı. Augustus De Morgan da adını taşıyan yasaları aynı yıllarda ortaya koydu. John Venn, böyle bir cebirin sınıflarını 1880'de üst üste binen kapalı eğriler olarak çizdi [@venn1880]. Dört ve daha fazla sınıfı daire olmayan eğrilerle nasıl çizeceğini de gösterdi.

Gottlob Frege, ilk cildi 1893'te çıkan “Aritmetiğin Temel Yasaları” adlı yapıtında aritmetiği mantık üzerine kurdu. Sistemi her özellik için bir kümeye izin veriyordu. 1902 Haziranında, ikinci cilt basılırken, Bertrand Russell ona @thm:russell teoremindeki çelişkiyi yazdı. Frege birkaç gün içinde, mektubun aritmetiği üzerine kurmak istediği zemini sarstığını yanıtladı. İki mektubun çevirisi van Heijenoort'un kaynak kitabındadır [@vanheijenoort1967, s. 124 ile 128]. Ernst Zermelo aynı çelişkiyi, Russell'dan biraz önce kendi başına bulmuştu. 1908'de kümeler için ilk aksiyom listesini verdi. Bu listede @sec:russell-paradox kısmındaki ayırma aksiyomu da vardır [@zermelo1908]. Bugün çoğu matematikçinin kullandığı aksiyomlar, yani Zermelo-Fraenkel aksiyomları, onun listesini genişletir.

Aynı 1908 yılında Russell tip teorisini yayımladı. Bu, @sec:russell-paradox kısmındaki öbür yanıttır. Alonzo Church'ün 1940 tarihli çalışması ve sonraki birçok yazar aracılığıyla bu teori, Lean gibi çağdaş ispat asistanlarının tip teorilerine yol açtı.

## Buradan nereye

Bu cildin sonraki her bölümü kümeleri kullanır. Bölüm 5, $A$'dan $B$'ye bir fonksiyonu, $A$'nın her elemanı için bir ikili içeren $A \times B$ alt kümesi olarak tanımlar. Bölüm 6, bir bağıntıyı $A \times B$'nin herhangi bir alt kümesi olarak tanımlar. Bir denklik bağıntısı da bir kümeyi, birleşimi kümenin tamamı olan ayrık sınıflara böler. Bölüm 7, @prop:sets-power-set-size önermesini tümevarımla ispatlar. Bölüm 10, sonsuz kümelerin büyüklüklerini karşılaştırır ve Cantor teoremini, yani $\mathcal{P}(A)$ kümesinin $A$'dan büyük olduğunu, @fig:russell-table içindeki köşegenle ispatlar. Doğrusal cebir cildinde bir alt uzay, toplam ve katlar altında kapalı bir alt kümedir ve bir doğrusal denklem sisteminin çözüm kümesi hiperdüzlemlerin kesişimidir. Analizde doğrunun açık ve kapalı kümeleri, @sec:indexed-families kısmındaki ailelerin birleşimleri ve kesişimleriyle aralıklardan kurulur. Olasılık, olayları bir sonuçlar kümesinin alt kümeleri olarak ele alır ve bu bölümün yasaları olayların “veya”, “ve” ve “değil” kuralları olur. Zermelo'nun aksiyomları ve tip teorisi, mantık ve temeller cildinde yeniden karşımıza çıkar.

## Başka kitaplar

[@halmos1960], Zermelo'nun aksiyomlarından başlayan kısa ve samimi bir küme teorisi dersidir ve ilk bölümleri bu bölümü daha derinlemesine kapsar. [@velleman2019, Bölüm 1], kümeler üzerindeki işlemleri @sec:set-algebra kısmındaki gibi bağlaçların mantığına bağlar. [@hammack2018, Bölüm 1 ve 8], birçok küme örneği ve eleman izleme yoluyla birçok ispat verir ve okumak için ücretsizdir.
