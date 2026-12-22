---
title: Notlar
source: content/G2-classical-geometry/01-hilbert-axioms/notes.md
source_hash: "0b72e967"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Öklid, Elemanlar'ı İskenderiye'de MÖ 300 civarında yazdı ve alıntı yaptığımız basım Thomas Heath'in İngilizce çevirisidir [@heath1908]. İki bin yıl boyunca okurlar beşinci postulatı öbür dördünden ispatlamaya çalıştı. Girolamo Saccheri 1733'te dörtgenini inceledi [@saccheri1733]. Üst açılarının ikisinin de dik, ikisinin de dar ya da ikisinin de geniş olduğunu ispatladı, geniş açı durumunu eledi, sonra dar açı durumunda var olmayan bir çelişki olduğunu ileri sürdü. Adrien-Marie Legendre 1794'te bir üçgenin açı toplamının en çok iki dik açı olduğunu ispatladı [@legendre1794]; bu, @thm:hax-saccheri-legendre teoremidir. John Playfair, 1795 tarihli Öklid basımında paralellik postulatını @def:hax-playfair tanımındaki biçime koydu [@playfair1795].

Moritz Pasch 1882'de Öklid'in hiçbir postulatın söylemediği sıralama olgularını kullandığını gördü ve ilk sıralama aksiyomlarını yazdı. Bunların arasında bugün onun adını taşıyan aksiyom da vardır [@pasch1882]. Gino Fano 1892'de sonlu sayıda noktası olan bir geometriyi, yani @fig:hax-fano içindeki resimde görülen yedi noktalı düzlemi betimledi [@fano1892]. David Hilbert, Grundlagen der Geometrie'yi 1899'da yayımladı ve eser 1902'de çevrildi [@hilbert1902]. Aksiyomları beş grupta toplanır ve Hilbert, her teoremin hangi aksiyomlara ihtiyaç duyduğunu göstermek için modeller kurdu; biz de @sec:hax-incidence ve @sec:hax-cartesian kısımlarında aynısını yapıyoruz. Eugene Krause 1975'te, @fig:hax-taxicab içindeki resimde görülen taksi düzlemi hakkında öğrencilere yönelik bir kitap yazdı [@krause1975].

## Buradan nereye

Bölüm 2, Kartezyen düzlemin bütün izometrilerini bulur ve her birinin en çok üç yansımanın çarpımı olduğunu gösterir. Bölüm 5, eşlik aksiyomlarını bırakır ve her cisim üzerindeki düzlemin bir model olduğu afin geometriyi inceler. Bölüm 7 küreyi inceler; orada Playfair aksiyomu geçersizdir, çünkü iki büyük çember her zaman kesişir. Bölüm 8, afin düzleme sonsuzdaki noktalar ekler ve orada Fano düzlemi $\mathbb{F}_{2}$ üzerindeki projektif düzlemdir. Bölüm 10 ve Bölüm 11, her üçgenin açı toplamının $180$'den küçük olduğu Hilbert düzlemi modelleri kurar, bu yüzden Playfair aksiyomu orada geçersizdir. Bölüm 12, bu geometrileri hareket gruplarıyla birleştirir.

## Başka kitaplar

[@hartshorne2000, Bölüm 1, 2 ve 7], Öklid'i, Hilbert'in aksiyomlarını ve paralellik postulatını bu bölümün düzeyinde ele alır ve çok daha fazla alıştırma sunar. [@greenberg2010], Hilbert'ten bu yana Öklid ve Öklid dışı düzlem geometrisinin temelleri üzerine elde edilen sonuçları gözden geçirir. Mathlib, Hilbert'in aksiyomlarını ifade etmez; gerçek sayılar üzerindeki bir Öklid afin uzayında çalışır, bu yüzden bu bölümdeki her teorem Kartezyen model hakkında bir ifadedir [@mathlib2026]. Arasında olma `Wbtw`, kesin arasında olma `Sbtw` ile gösterilir. Eşlik teoremleri `EuclideanGeometry.side_angle_side`, `EuclideanGeometry.angle_side_angle`, `EuclideanGeometry.angle_angle_side` ve `EuclideanGeometry.side_side_side` adlarını taşır. İki nokta ailesinin eşliği `Congruent` ile gösterilir. İç açılar toplamı `EuclideanGeometry.angle_add_angle_add_angle_eq_pi`, kosinüs teoremi ise `EuclideanGeometry.law_cos` ile gösterilir.
