---
title: Notlar
source: content/D12-algorithms/09-network-flows/notes.md
source_hash: "52af1f6f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

T. E. Harris ve F. S. Ross 1955'te Sovyetler Birliği'nden Doğu Avrupa'ya uzanan demiryolu ağının kapasitesini inceledi ve hem en büyük akışı hem de en ucuz kesimi sordu. A. Schrijver bu hikâyeyi, taşıma probleminin daha eski tarihiyle birlikte anlatır [@schrijver2002]. L. R. Ford ve D. R. Fulkerson, en büyük akış en küçük kesim teoremini 1954 tarihli bir raporda ispatladı. Rapor 1956'da yayımlandı [@ford1956]. P. Elias, A. Feinstein ve C. E. Shannon aynı teoremi 1956'da, haberleşme kanallarından oluşan ağlar için bağımsız olarak ispatladı [@elias1956]. Ford ve Fulkerson 1962'de akışlar üzerine ilk kitabı yazdı. Kitapta etiketleme yöntemi, yöntemin eşlemeler ve yollar için kullanımları ve yöntemin başarısız olduğu, irrasyonel kapasiteli bir örnek vardır [@ford1962]. U. Zwick bu türden en küçük ağları buldu [@zwick1995].

J. Edmonds ve R. M. Karp 1972'de en kısa artırıcı yolların, ağın büyüklüğüne göre polinom olan bir sınır verdiğini ispatladı [@edmonds1972]. Y. Dinitz 1970'te katmanlı ağlar ve engelleyici akışlar yöntemini buldu. Daha sonra özgün sürümü ve S. Even'in Batı'da tanıttığı sürümü anlattı [@dinitz2006]. A. V. Goldberg ve R. E. Tarjan 1988'de artırıcı yolların yerine ön akışları koydu [@goldberg1988]. L. Chen, R. Kyng, Y. P. Liu, R. Peng, M. Probst Gutenberg ve S. Sachdeva 2022'de neredeyse doğrusal zamanda çalışan bir algoritma buldu [@chen2022].

Akışların birleştirdiği teoremler daha eskidir. K. Menger ayrık yollar üzerine teoremini 1927'de ispatladı [@menger1927]. D. Kőnig eşlemeler ve örtüler üzerine teoremi 1931'de ispatladı [@konig1931]. P. Hall evlilik teoremini 1935'te ispatladı [@hall1935]. J. E. Hopcroft ve R. M. Karp iki parçalı eşleme için hızlı algoritmayı 1973'te buldu [@hopcroft1973]. B. L. Schwartz takımların elenmesine 1966'da bir akışla karar verdi [@schwartz1966]. J.-C. Picard seçim problemlerini 1976'da bir en küçük kesime indirgedi [@picard1976].

## Buradan nereye

Bölüm 11, en büyük akış gibi polinom zamanda algoritması olan problemleri NP-zor problemlerle karşılaştırır. C7 Kombinatoryal Optimizasyon, yaylara maliyetler ekler, en az maliyetli akışları ele alır ve en büyük akış en küçük kesim teoreminin doğrusal programların dualitesinin bir özel durumu olduğunu gösterir. Orada tam değerlilik teoremi, bir ağın matrisinin tam unimodülerliği olarak geri döner. D3, Menger teoremini ve çizgelerin bağlantılılığını inceler.

## Başka kitaplar

J. Kleinberg ve É. Tardos [@kleinberg2006, Bölüm 7] akışları, eşlemeleri, dolaşımları, proje seçimini ve takımların elenmesini bu bölümdekiyle aynı ispatlarla ele alır. T. H. Cormen, C. E. Leiserson, R. L. Rivest ve C. Stein [@cormen2022, Bölüm 24] Ford-Fulkerson yöntemini, Edmonds-Karp algoritmasını ve iki parçalı eşlemeyi verir. Ford ve Fulkerson'ın kitabı [@ford1962] teorinin hâlâ açık bir anlatımıdır. A. Schrijver [@schrijver2005] akışları, kesimleri, ayrık yolları ve eşlemeleri tarihleriyle birlikte derinlemesine ele alır.
