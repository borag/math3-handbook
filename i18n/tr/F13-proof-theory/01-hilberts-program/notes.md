---
title: Notlar
source: content/F13-proof-theory/01-hilberts-program/notes.md
source_hash: "25d12e57"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hilbert, programın ilk biçimini 1904'te Heidelberg'deki bir konuşmasında verdi [@zach2007]. 1917'den sonra, en yakın çalışma arkadaşı P. Bernays ile ona geri döndü. Sonsuz üzerine 1925 tarihli konuşması, ideal önermeler ile ideal noktaların karşılaştırılmasını içeren en tanınmış anlatımdır [@hilbert1926]. W. Ackermann, J. von Neumann ve başkaları aritmetiğin parçaları için tutarlılık ispatları aradı. Hilbert ve Bernays'ın iki cildi sonuçları toplar [@hilbertbernays1968; @hilbertbernays1939].

K. Gödel teoremlerini 1930'da duyurdu ve 1931'de yayımladı [@godel1931]. İkinci teoremin Hilbert'in görüşüyle çelişmediğini, çünkü sistemde yazılamayan sonlucu ispatların bulunabileceğini yazdı. Hilbert ve Bernays'ın ikinci cildi, ikinci teoremin ispatlanabilirlik formülüne ilişkin koşullardan yapılan ilk tam ispatını içerir. Üç koşulun bizdeki biçimi, onları kendi teoremi için kullanan M. Löb'den gelir [@lob1955].

T. Skolem, $\mathsf{PRA}$'nın bir adı olmadan önce aritmetiği özyinelemeden ve niceleyicisiz kurmuştu [@skolem1923]. Bu teorinin sonlucu akıl yürütmenin kesin biçimi olduğu, W. W. Tait'in tezidir [@tait1981]. J. B. Rosser, birinci teoremi iyileştirmek için ispat kavramını değiştirdi [@rosser1936]. S. Feferman, tutarlılık önermelerinin aksiyomlar için yazılan formüle nasıl bağlı olduğunu inceledi [@feferman1960] ve @exr:hilp-strange-axioms onun fikrini izler. T. Arai, ikinci ya da üçüncü türetilebilirlik koşulunun sağlandığı Rosser türünden formüller buldu [@arai1990].

## Buradan nereye

Bölüm 2, kitabın aracı olan kesme elemesiyle başlar. Bölüm 4, $\mathsf{PA}$'nın tutarlı olduğunu $\mathsf{PRA}$ ve bir ilke daha ile ispatlar ve @sec:hilp-arithmetization kısmındaki kodlamayı kullanır. Bölüm 8, $\mathsf{PA}$'nın içinde $\mathsf{PRA}$'yı bulur ve $\mathsf{PA}$'nın küçük parçalarının onu içerdiğini ispatlar. @def:hilp-contains-pra ile ilgili olgular ispatlarına orada kavuşur. Bölüm 10'da kümeli korunumlu genişlemeler vardır ve bunlar @eq:hilp-remaining-question sorusuna en iyi modern cevaplardır.

Üç türetilebilirlik koşulu, hiç aritmetik olmadan, bir $\Box$ sembolü için yasalar olarak okunabilir. Löb teoremi bir yasa daha olarak eklenince bunlar bir kiplik mantığı, ispatlanabilirlik mantığını oluşturur. Bu mantık, $\mathsf{PA}$'nın kendi ispatlanabilirlik formülü hakkında ne ispatladığını eksiksiz betimler [@boolos1994]. Onu bu kitapta ele almıyoruz.

## Başka kitaplar

Zach'ın derleme makalesi [@zach2007] tarihçeyi ve felsefi tartışmayı birçok kaynakla verir. Lindström'ün kitabı [@lindstrom2017], @sec:hilp-second, @sec:hilp-relative ve @sec:hilp-speedup kısımlarının konularında daha ileri gider: tutarlılık önermeleri, yorumlar, kısmi korunumluluk ve ispatların uzunluğu. Smith'in ders kitabı [@smith2013], türetilebilirlik koşullarıyla birlikte, eksiklik teoremleri boyunca daha yavaş bir yoldur.
