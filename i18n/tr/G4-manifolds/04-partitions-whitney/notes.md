---
title: Notlar
source: content/G4-manifolds/04-partitions-whitney/notes.md
source_hash: "74e8a670"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Whitney'nin 1930'lardaki makaleleri soyut manifoldu başlı başına bir konu yaptı. 1936'da türevlenebilir bir manifoldu haritalarla tanımladı ve her birinin bir $\mathbb{R}^N$ içine gömüldüğünü, önce $N = 2n + 1$ için ispatladı [@whitney1936]. İspat, kompakt durumda manifoldu sonlu sayıda haritayla örter ve bir kümede $1$, başka bir kümenin dışında $0$ olan pürüzsüz fonksiyonlar kurar. Bunlar @sec:pou-bumps içindeki tümsek fonksiyonlarıdır. 1944'te bir daldırmanın çift noktalarını tek tek yok ederek boyutu $2n$'ye indirdi. Bu yönteme Whitney hilesi denir [@whitney1944]. 1936 tarihli makaleden bir yıl önce, düzlemde $C^1$ sınıfından bir fonksiyon kurmuştu. Bu fonksiyon, kritik noktalarının bağlantılı bir yayı üzerinde sabit değildir [@whitney1935b]. Bu örnek, Sard teoreminde bir miktar pürüzsüzlüğün gerektiğini gösterir.

Kritik değerlerin ölçüsünü fonksiyonlar için A. P. Morse inceledi. 1935'te Brown, pürüzsüz bir dönüşümün regüler değerlerinin yoğun olduğunu ispatladı [@brown1935]. Sard 1942'de, @sec:pou-sard içindeki pürüzsüzlük koşulu altında kritik değerlerin sıfır ölçülü olduğunu ispatladı. Bu koşul keskindir [@sard1942]. @thm:pou-sard için verilen ispat, Milnor'un 1965 tarihli kitabındaki ispattır [@milnor1965]. Bu kitap ayrıca mod $2$ dereceyi ve @sec:pou-degree-mod-2 içindeki Brouwer teoreminin ispatını da verir.

Brouwer sabit nokta teoremini 1911'de ispatladı. Bunun için, bir dönüşümün aynı makalede simpleksel yaklaştırmayla tanımladığı derecesini kullandı [@brouwer1911]. Cairns pürüzsüz manifoldları 1935'te üçgenledi [@cairns1935]. Whitehead 1940'ta, her pürüzsüz manifoldun altbölüntü farkıyla tek olan pürüzsüz bir üçgenlemesi olduğunu ispatladı [@whitehead1940]. Boy, projektif düzlemin $\mathbb{R}^3$ içindeki daldırmasını 1901 tarihli, 1903'te yayımlanan tezinde buldu. Hilbert'in öğrencisiydi ve Hilbert ondan böyle bir daldırmanın olmadığını ispatlamasını istemişti [@boy1903].

## Buradan nereye

Birimin ayrışımı, yerel nesnelerden global bir nesne kurmayı gerektiren sonraki her bölümde yeniden karşımıza çıkar. Bölüm 5, vektör alanlarını kapalı bir kümeden genişletir ve akışların ne zaman tam olduğuna karar vermek için bir tüketme fonksiyonu kullanır. Bölüm 6 her vektör demetine pürüzsüz bir iç çarpım koyar. Bölüm 7 aynı yolla her manifold üzerinde bir Riemann metriği kurar. Bölüm 9, yönlendirilmiş bir atlasa bağlı bir birimin ayrışımı ile bir diferansiyel formun integralini tanımlar ve bunu Stokes teoremini ispatlamak için kullanır. @sec:pou-transversality içindeki pürüzsüz dönüşümlerle ve pürüzsüz homotopilerle yaklaştırma, Bölüm 10'un de Rham kohomolojisini bir homotopi değişmezi olarak ve bir dönüşümün tam sayı derecesini tanımlamasını sağlar. Sard teoremi, hemen hemen her değer için regüler değerleri, dolayısıyla Bölüm 3'ün regüler seviye kümelerini verir. Morse teorisinde, hemen hemen her fonksiyonun yalnızca dejenere olmayan kritik noktalarının olduğunu gösterir.

## Başka kitaplar

[@lee2013, Bölüm 2] tümsek fonksiyonlarını, birimin ayrışımlarını ve tüketme fonksiyonlarını burada olduğu gibi işler. [@lee2013, Bölüm 6] ise Sard teoremini, Whitney gömme ve yaklaştırma teoremlerini ve transversallik konusunu işler. [@tu2011, Bölüm 13] birimin ayrışımlarını daha çok hesapla verir. [@milnor1965], az önkoşulla Sard teoreminden mod $2$ dereceye, tam sayı derecesine ve Hopf teoremine giden kısa bir kitaptır. [@guillemin1974] transversalliği ana araç yapar. @exr:pou-intersection-mod-2 içindeki mod $2$ kesişim sayılarını ve çok sayıda alıştırmayı içerir.

Mathlib, @sec:pou-bumps içindeki tümsek fonksiyonlarını `SmoothBumpFunction` olarak, pürüzsüz birimin ayrışımlarını ise `SmoothPartitionOfUnity` olarak içerir. Sonlu boyutlu bir uzay üzerinde modellenen bir manifoldda varlık için `SmoothPartitionOfUnity.exists_isSubordinate` kullanılır [@mathlib2026]. @prop:pou-cutoff içindeki pürüzsüz Urysohn lemması `exists_contMDiffMap_zero_one_of_isClosed` adını taşır ve @exr:pou-lean bunu konu alır. Kompakt bir manifoldun bir $\mathbb{R}^N$ içine gömülmesi, @prop:pou-compact-embedding içindeki gibi, `exists_embedding_euclidean_of_compact` ile verilir. Sard teoremi için Mathlib, bir $C^1$ dönüşümün sıfır ölçülü bir kümeyi sıfır ölçülü bir kümeye götürdüğü adımı içerir: `MeasureTheory.addHaar_image_eq_zero_of_differentiableOn_of_addHaar_eq_zero`. Ayrıca Jacobi determinantı bir küme üzerinde sıfır olan dönüşümlerin durumunu da içerir: `MeasureTheory.addHaar_image_eq_zero_of_det_fderivWithin_eq_zero`. Bu, boyutlar eşit olduğunda Sard teoremini verir.
