---
title: Notlar
source: content/G17-geometric-group-theory/06-bass-serre-theory/notes.md
source_hash: "365f9554"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Schreier serbest grupların alt gruplarının serbest olduğunu ispatladı [@schreier1927], Kurosh ise serbest çarpımların alt gruplarını buldu [@kurosh1934]. Higman, Neumann ve Neumann, grupları önceden belirlenmiş bir özelliği olan gruplara gömmek için, adlarının baş harflerini taşıyan genişlemeleri tanıttı [@higmanneumann1949]. Britton lemması, Britton'ın kelime problemi üzerine çalışmasından gelir [@britton1963]. Stallings uçlar üzerine teoremini önce burulmasız gruplar için [@stallings1968], sonra genel durumda [@stallings1971] ispatladı.

Serre 1968/69'da Collège de France'ta ağaçlar ve birleştirilmiş serbest çarpımlar üzerine bir ders verdi ve *Trees* kitabı bu dersten doğdu [@serre1980]. Kısım 6.4 ve 6.5 genel durumu ele alır. Serre, 1977 tarihli Fransızca baskının girişinde, genel durumun tanımlarının ve teoremlerinin son biçimleriyle, ispatların da Bass'a ait olduğunu yazar. Kitap FA özelliğini de inceler. Bass'ın daha sonraki bir makalesi, teoriyi gruplar çizgelerinin örtüleriyle birlikte verir [@bass1993].

## Buradan nereye

Bölüm 7, rankı $2$ olan hiçbir serbest grup içermeyen amenabl grupları inceler. Bölüm 8'de üniter temsiller için, FA özelliğini gerektiren bir özellik vardır. G25 binaları ele alır; ağaçlar bunların boyutu $1$ olan durumudur. N5'te $SL(2, \mathbb{Z})$ grubunun üst yarı düzlem üzerindeki etkisi vardır ve Kısım 6.6'daki ağaç bu yarı düzlemin içinde yer alır. G18, $3$-manifoldları yüzeyler boyunca keser ve gruplarının parçalanışlarını elde eder.

## Başka kitaplar

Serre'in kitabı bu bölümün büyük kısmını ele alır. Bridson ve Haefliger birleştirilmiş serbest çarpımları ve ağaçları [@bridsonhaefliger1999, Bölüm II.12 ve III.Γ] içinde ele alır, Druţu ve Kapovich ise Stallings teoremini [@drutukapovich2018, Bölüm 20 ve 21] içinde ispatlar.

Mathlib'de birleştirilmiş serbest çarpımlar için normal biçimler `Monoid.PushoutI.NormalWord` adıyla, HNN genişlemeleri için normal biçimler `HNNExtension.NormalWord` adıyla vardır [@mathlib2026]. Britton lemması `HNNExtension.ReducedWord.toList_eq_nil_of_mem_of_range` adını taşır. Orada grupların ağaçlar üzerindeki etkilerini bulamadık.
