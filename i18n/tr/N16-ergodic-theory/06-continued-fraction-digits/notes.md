---
title: "Notlar ve tarihçe"
source: content/N16-ergodic-theory/06-continued-fraction-digits/notes.md
source_hash: "74af3799"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Gauss limit yasasını buldu ve Laplace'a 1812 tarihli mektubunda dile getirdi [@knuth1997; @shallit1992]. Kuzmin 1928'de ilk ispatı [@kuzmin1932], Lévy 1929'da bir başkasını [@levy1929] verdi. Wirsing 1974'te kesin hızı buldu [@wirsing1974].

Borel, basamakların büyüklüğünü 1909'da ve yeniden 1912'de ele aldı [@borel1909; @borel1912]. İki makale arasında Bernstein bu soruya gezegenlerin yörüngelerinden geldi [@bernstein1911]. Khinchin'in yaklaşım üzerine teoremi 1924 tarihli bir makaleye dayanır [@khinchin1924b]. 1926'da birkaç sayıyı aynı anda ele aldı [@khinchin1926]. 1935'te basamakların ortalamalarını inceledi [@khinchin1935], Lévy de 1936'da paydaları inceledi [@levy1936]. Ryll-Nardzewski böyle sonuçları 1951'de ergodik teoremden türetti [@ryllnardzewski1951]. Lochs 1964'te ondalık basamakları sürekli kesirlerle karşılaştırdı [@lochs1964].

Artin 1924'te sürekli kesirleri, modüler yüzey üzerinde, yörüngeleri yoğun olan mekanik bir sistem bulmak için kullandı [@artin1924b]. Series, bu yüzey ile sürekli kesirler arasındaki bağlantıyı betimler [@series1985]. Nakada, @exr:gkm-nearest içindeki dönüşümle birlikte bütün bir dönüşüm ailesinin değişmez yoğunluklarını verdi [@nakada1981].

## Buradan nereye

Bölüm 8, $G$'nin $\frac{\pi^2}{6 \log 2}$ olan entropisini hesaplar. @lem:gkm-distortion lemmasını kullanır ve Lochs sayısını iki entropinin oranı olarak açıklar.

## Başka kitaplar

Khinchin'in küçük kitabında aritmetik ve ölçü teorisi vardır [@khinchin1964]. Iosifescu ve Kraaikamp, Gauss'un problemini Bölüm 2'de, ergodik teoriyi Bölüm 4'te işler [@iosifescukraaikamp2002]. Einsiedler ve Ward sürekli kesirleri Bölüm 3'te işler [@einsiedler2011].

Mathlib'de gerçek bir sayının sürekli kesri `GenContFract.of` olarak bulunur. @prop:gkm-convergents içindeki determinant formülü ve yakınsayanların yakınsaması orada vardır, ama orada Gauss ölçüsünü bulamadık [@mathlib2026].
