---
title: Notlar
source: content/P2-statistics/08-rank-permutation-tests/notes.md
source_hash: "f73051b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Simetriye dayanan savlar, istatistik sözcüğünden daha eskidir. John Arbuthnot 1710'da, Londra kayıtlarının art arda 82 yılın her birinde vaftiz edilen erkek çocukların kız çocuklardan daha çok olduğunu gösterdiğine dikkat çekti. Her yıl hilesiz bir paranın atılışı olsaydı bunun olasılığı $2^{-82}$ olurdu; Arbuthnot bunu bir tasarımın kanıtı saydı [@arbuthnot1710]. Bugünkü terimlerle bir işaret testi yapmıştı.

Spearman 1904'te iki şeyin ilişkisini ranklarının korelasyonuyla ölçmeyi önerdi [@spearman1904]. Kendall uyumlu ve uyumsuz çiftlerden kurulan $\tau$ katsayısını 1938'de verdi ve onun sıfır dağılımını inceledi [@kendall1938].

Fisher 1935'te permütasyon akıl yürütmesini deney tasarımının temeline koydu [@fisher1935]. Kitabının II. bölümü, fincana önce sütün mü çayın mı konduğunu ayırt edebildiğini söyleyen hanımı anlatır. 8 fincandan 4'ünü seçmenin 70 yolundan yalnızca biri tümüyle doğrudur ve fincanların rastgele sırası 70 yolu eşit olasılıklı yapar. Kısım 21, Darwin'in çapraz döllenmiş ve kendi kendine döllenmiş 15 mısır çiftine döner. Fisher her farka iki işareti de verdi ve $2^{15} = 32768$ işaret örüntüsünden toplamı en az gözlenen toplam kadar büyük olan 863 örüntü saydı; bu, tek yönlü $\%2.6$'lık bir p-değeridir [@fisher1935, Kısım 21]. $t$ testi hemen hemen aynı yanıtı verdi ve Fisher bunu $t$ testinin lehine bir destek olarak okudu. Pitman 1937'de bu tür testlerin herhangi bir evrenden alınan örneklemlere nasıl uygulanacağını gösterdi ve permütasyon dağılımının momentlerini hesapladı [@pitman1937].

Kolmogorov 1933'te $\sqrt n \, D_n$'nin limit dağılımını buldu [@kolmogorov1933b]. Smirnov onu iki örnekleme genişletti ve 1948'de limit dağılımın bir tablosunu yayımladı [@smirnov1948].

Frank Wilcoxon 1945'te dört sayfalık bir makalede iki testini birden yayımladı: aynı büyüklükte iki örneklem için ve eşli veri için. Kesin olasılıkları sayarak buldu ve eşit değerler için ortalama ranklar verdi [@wilcoxon1945]. Mann ve Whitney 1947'de eşit olmayan büyüklüklere izin verdi. Testi $U$ sayısıyla yazdılar, sıfır dağılımını bir özyinelemeyle buldular, örneklem başına 8 değere kadar tablolar verdiler ve asimptotik normalliğini ispatladılar [@mann1947]. Kruskal ve Wallis 1952'de rank toplamı testini birkaç örnekleme genişletti; ki-kare yaklaşımını ve rank yöntemlerinin uzun bir tarihçesini de verdiler [@kruskal1952].

Rank testlerine duyulan kuşku onların bedeliydi: değerlerin büyüklüklerindeki bilgiyi boşa harcıyor gibi görünüyorlardı. Hodges ve Lehmann 1956'da Wilcoxon testinin hiçbir zaman $t$ testinin gözlem sayısının $\frac{125}{108}$ katından fazlasına ihtiyaç duymadığını, Kruskal-Wallis testinin de $F$ testine karşı aynı durumda olduğunu ispatladı [@hodges1956]. 1963'te rank testlerini kestiricilere dönüştürdüler; bunlardan biri Walsh ortalamalarının ortancasıdır [@hodges1963].

## Buradan nereye

Bölüm 9, hipotezi sağlayan bir dağılımdan yeniden örnekleyerek test eder ve bootstrap testini bu bölümün permütasyon testiyle karşılaştırır. Bölüm 11, birkaç ortalamanın eşitliğini Kruskal-Wallis testinin normal teorideki karşılığı olan $F$ testiyle test eder. P7, @def:perm-are tanımının arkasındaki asimptotik teoriyi verir: yerel alternatifler, bitişiklik ve rank istatistiklerinin bağımsız terimlerin toplamlarına izdüşümü. Genomikte ve sinirbilimde binlerce hipotez üzerindeki permütasyon testleri bütün ailenin hata oranını denetler. Makine öğrenmesinde bir permütasyon testi bir sınıflandırıcının rastlantıdan daha iyi olup olmadığını sınar ve girdileri birer birer permüte etmek o girdinin önemini ölçer.

## Başka kitaplar

Lehmann'ın kitabı bu bölümün testlerini, kestiricilerini ve etkinliklerini birçok örnekle ele alır [@lehmann2006]. Asimptotik göreli etkinliğin teorisi için van der Vaart'ın (1998) Pitman etkinliği üzerine Bölüm 14'üne ve rank istatistikleri üzerine Bölüm 13'üne bakın [@vandervaart1998].

## Lean

@thm:perm-ranks-uniform, `Equiv.Perm (Fin n)` üzerindeki düzgün dağılımla ilgili bir önermedir. Bu kümenin büyüklüğünü `Fintype.card_perm` verir: $n!$. Plan düzgün dağılımı `PMF.uniformOfFintype` olarak adlandırmıştı, ama Mathlib bu adı 2026-10-04'ten beri, `Finset.univ`'e uygulanan `MeasureTheory.Measure.uniformOfFinset` lehine kullanımdan kaldırılmış olarak işaretliyor. `Math3/P2/Ch08RankTests.lean` modülü @thm:perm-ranks-uniform ve @thm:perm-exact-level teoremlerini bu ölçüyle ifade edecek. @thm:perm-signed-rank-null teoremini, üreten fonksiyonu bir polinom olarak alarak $n$ üzerinde tümevarımla ispatlayacak. Mathlib'de Kolmogorov limit dağılımı yoktur, bu yüzden @eq:perm-kolmogorov biçimsel olmayan bir ifade olarak kalır.
