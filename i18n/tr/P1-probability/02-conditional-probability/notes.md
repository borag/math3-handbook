---
title: Notlar
source: content/P1-probability/02-conditional-probability/notes.md
source_hash: "ffe0d6ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Adını taşıyan kural, Thomas Bayes'in bir denemesinde yer alır. Deneme, Bayes'in ölümünden sonra, 1763'te arkadaşı Richard Price tarafından yayımlandı [@bayes1763]. Bayes, bir olayın bilinmeyen şansını olayın kaç kez gerçekleştiğinden nasıl öğrenebileceğimizi sordu. Bu, bir nedenin, sonuçları verildiğinde olasılığıyla ilgili bir sorudur. Pierre-Simon Laplace kuralı 1774 tarihli bir makalesinde yeniden buldu ve onu geniş ölçüde kullandı [@laplace1986]. Bölüntü içeren modern biçim, onun çalışmasından kısa bir adım uzaktadır.

Koşullu olasılığın bir oran olarak, bağımsızlığın da bir çarpım kuralı olarak tanımı, Kolmogorov'un 1933'te yazdığı aksiyomların parçasıdır [@kolmogorov1933]. Ondan önce bağımsızlık, deneylerin bir özelliğiydi: iki atış, paranın belleği olmadığı için bağımsızdı. Kolmogorov bağımsızlığı olasılık ölçüsünün bir özelliği, yani kontrol edebileceğimiz bir denklem yaptı.

Émile Borel, 1909'da bağımsız denemelerin sonsuz dizilerini inceledi [@borel1909]. Rastgele bir sayının ondalık açılımında her rakamın ne sıklıkla göründüğünü bilmek istedi ve bu yolda birinci lemmanın bir biçimini ispatladı. Francesco Paolo Cantelli 1917'de birinci lemmanın bağımsızlığa ihtiyaç duymadığını ispatladı [@cantelli1917]. Bağımsızlık gerektiren ikinci lemma, Borel'in makalesine dayanır.

Üç kapı bilmecesini Steve Selvin 1975 tarihli bir mektupta ortaya attı [@selvin1975]. İki çocuk bilmecesi daha eskidir ve 1950'lerde matematik üzerine popüler köşe yazılarında yer aldı. William Thompson ve Edward Schumann, insanların bu hatayı ne sıklıkla yaptığını gösteren deneylerin ardından 1987'de savcının yanılgısını adlandırdı [@thompson1987]. Dennis Lindley, @exr:cp-secretary ile verilen sekreter problemini 1961'de çözdü [@lindley1961]. Thomas Ferguson onun dolambaçlı tarihini 1989'da anlattı [@ferguson1989].

## Buradan nereye

Bölüm 3, rastgele değişkenler için bağımsızlığı onların tanımladığı olaylar üzerinden tanımlar. Bölüm 7 bunu ortak dağılımlar için kullanır. Bölüm 8, bir olay yerine bir rastgele değişkene göre koşullar. @ex:cp-zero-condition içindeki gibi olasılığı $0$ olan olaylar da buna dahildir. Bölüm 10, madenî para atışı için güçlü büyük sayılar yasasını birinci lemmayla ispatlar. Bölüm 12, bir sonraki adımın geçmişe değil şimdiki duruma bağlı olduğu Markov zincirlerini kurar. İkinci lemma, P3'teki sıfır-bir yasalarının ilk durumudur: bağımsız olaylar için uzak geleceğe ilişkin bazı olayların olasılığı $0$ ya da $1$'dir.

## Başka kitaplar

[@grimmett2020, Bölüm 1] bu bölümü aynı düzeyde ele alır ve ölçü kuramsal çerçeveyi erkenden belirtir. [@feller1968, Bölüm V] koşullu olasılığa dair pek çok örnek ve Bayes kuralının klasik bir işlenişini içerir. [@blitzstein2019, Bölüm 2], üç kapı bilmecesi ve bütün çeşitlemeleri dahil birçok bilmeceyle dolu, okuru yormayan bir anlatımdır. [@grinstead1997, Bölüm 4] simülasyonlar ve tarih ekler.
