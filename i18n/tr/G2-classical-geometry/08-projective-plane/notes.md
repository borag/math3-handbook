---
title: Notlar
source: content/G2-classical-geometry/08-projective-plane/notes.md
source_hash: "be58f145"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

İtalyan Rönesansı ressamları, bir zeminin paralel kenarları ufukta buluşacak biçimde nasıl çizileceğini öğrendi. Lyon ve Paris'te mimar olan Girard Desargues bu uygulamayı geometriye dönüştürdü. 1639'da paralel doğruları sonsuzdaki bir noktada kesişen doğrular olarak ele aldı ve konikleri bir çemberin merkezî izdüşüm altındaki görüntüleri olarak inceledi. İki üçgen hakkındaki teoremi 1648'de Abraham Bosse'un perspektif üzerine yazdığı bir kitapta yayımlandı. Desargues'ın yazıları neredeyse kayboldu. Field ve Gray onları bir yorumla birlikte İngilizce olarak sunar [@field1987]. İskenderiyeli Pappus, @thm:rpp-pappus ile verilen teoremi, yaklaşık 320 yılında *Collection* adlı eserinde gerçek düzlemde bir lemma olarak ispatladı [@heath1921].

Gino Fano 1892'de projektif geometri için aksiyomlar yazdı ve bunları modellerle test etti. Bu modeller arasında @fig:rpp-fano içindeki yedi noktalı düzlem de vardı [@fano1892]. David Hilbert 1899'da, Desargues teoreminin düzlemden koordinatlar kurmaya izin verdiğini ve bu koordinatların ancak ve ancak Pappus teoremi geçerliyse değişmeli olduğunu gösterdi [@hilbert1902]. Forest Ray Moulton düzlemini 1902'de verdi [@moulton1902]. Gerhard Hessenberg 1905'te Pappus teoreminin Desargues teoremini gerektirdiğini ispatladı [@hessenberg1905]. Aynı yıl Joseph Wedderburn, sonlu her bölme halkasının bir cisim olduğunu ispatladı [@wedderburn1905]. William Rowan Hamilton kuaterniyonları 1844'te bulmuştu [@hamilton1844]. August Ferdinand Möbius şeridini 1865'te tanımladı [@mobius1865].

## Buradan nereye

Bölüm 9, $\mathbf{P}^2(F)$ düzleminin doğruları doğrulara gönderen dönüşümlerini ve bu dönüşümlerin koruduğu çapraz oranı inceler. examples/G2/projective paketini bu dönüşümlerle ve konikler için Pascal teoremiyle genişletir. Bölüm 7, $\mathbb{RP}^2$'yi antipodal noktaları yapıştırılmış küre olarak yeniden ele alır ve ona bir uzaklık verir; sonuç eliptik düzlemdir. Bölüm 12, hiperbolik düzlemin Klein modelini $\mathbb{RP}^2$ içindeki bir koniğin içinde kurar. Doğrular kirişlerdir ve uzaklık, Bölüm 9'daki çapraz orandan elde edilir. Sonlu düzlemler tasarımlara ve kodlara götürür. @exr:rpp-incidence-matrix ile verilen geliş matrisi bu teorinin başlangıcıdır.

## Başka kitaplar

Hartshorne, Öklid'i Hilbert'in aksiyomlarıyla okur ve bir Hilbert düzleminin doğru parçalarından bir koordinat cismi kurar [@hartshorne2000]. Bu, @rem:rpp-coordinatization ile verilen koordinatların bir akrabasıdır. Stillwell projektif düzlemi perspektiften kurar ve Bölüm 5 ve 6'da Pappus ve Desargues teoremlerini koordinatlarla ve uzay yardımıyla ispatlar [@stillwell2005]. Coxeter ve Greitzer, Bölüm 3'te gerçek düzlemin klasik teoremlerini çok sayıda şekille verir [@coxeter1967].

Mathlib'de projektif uzaylar `Projectivization` olarak bulunur. Noktalar `Projectivization.mk` ile kurulur ve iki vektörün aynı noktayı verip vermediği `Projectivization.mk_eq_mk_iff` ile test edilir. Alt uzayları `Projectivization.Subspace` ile gösterilir. $3$ boyutunda vektörel çarpım, `Projectivization.cross` olarak birleştirme doğrusunu verir ve @thm:rpp-join-meet teoremindeki test `Projectivization.mk_eq_mk_iff_crossProduct_eq_zero` ile yapılır. Sonlu bir cisim üzerindeki noktaların sayısı `Projectivization.card` ile verilir. Mathlib'de Desargues ve Pappus teoremlerinin ifadesi yoktur [@mathlib2026].
