---
title: Notlar
source: content/A3-groups/06-symmetric-alternating/notes.md
source_hash: "9a403259"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Alterne grubun basitliği, grup teorisinin başlangıcına kadar uzanır. [Évariste Galois]{.idx}, son mektubunu Mayıs 1832'de Auguste Chevalier'ye yazdı. Bu mektupta, kendi anlamında ayrışmayan bir grubun, eleman sayısı asal olmadığı zaman, en az $5 \cdot 4 \cdot 3 = 60$ permütasyonu olduğunu belirtti. [Camille Jordan]{.idx}, 1870 tarihli *Traité des substitutions* adlı kitabında $n \geq 5$ harfli alterne grubun basit olduğunu ispatladı [@jordan1870].

New York eyaletinde bir postane müdürü olan Noyes Chapman, on beş bulmacasını 1874 civarında yaptı. 1880'de bulmaca Amerika Birleşik Devletleri'nde ve Avrupa'da büyük bir tutku hâline geldi. Ondan bir yıl önce William Woolsey Johnson ve William Edward Story, American Journal of Mathematics dergisinde iki not yayımlamıştı [@johnson1879]. Johnson, @prop:alt-fifteen-puzzle içindeki argümanla dizilişlerin yarısına ulaşılamayacağını ispatladı. Story ise diğer yarısına ulaşılabileceğini ispatladı. Sam Loyd, 1891'den başlayarak bulmacayı kendisinin icat ettiğini ve 14 ile 15'in yer değiştirdiği konum için ödül koyduğunu ileri sürdü. Kayıtlar, icat konusundaki iddiasını desteklemiyor.

Ernő Rubik küpünü 1974'te yaptı. @sec:alt-puzzles kısmındaki mertebe, değişmezlerden ve başka hiçbir şeyin sabit kalmadığını gösteren bir ispattan çıkar. GAP sistemi, bizim paketimiz gibi, mertebeyi altı üreteçten bir sabitleyen zinciri ile hesaplar [@gap-rubik]. Temmuz 2010'da Tomas Rokicki, Herbert Kociemba, Morley Davidson ve John Dethridge, büyük bir hesaplamayla her konumun 20 yüz çevirmesiyle çözülebileceğini ve bazı konumlar için 20 çevirmenin gerektiğini ispatladı [@rokicki2013].

Otto Schreier, @lem:alt-schreier içindeki lemmayı 1927'de, serbest grupların alt grupları üzerine yazdığı bir makalede ispatladı [@schreier1927]. Charles Sims bu lemmayı, permütasyon gruplarıyla makinede hesap yapmak için sabitleyen zincirleriyle birlikte kullandı [@sims1970]. Bugün bu yöntem Schreier-Sims algoritması adını taşır. Rastgele elemanlar ve iş sınırları kullanan daha hızlı biçimleri Seress'in kitabındadır [@seress2003].

## Buradan nereye

Bölüm 7, küp grubunu parçalarından kurar: bir bükülmeler grubunun ve bir permütasyonlar grubunun çarpımı olarak, bir tür yarı direkt çarpım olan çelenk çarpımlarla. Bölüm 9, her sonlu grubun basit gruplardan kurulduğunu gösterir ve bu bölümdeki $A_n$ basit grupları $S_n$'nin bileşim serisinde görünür. Bölüm 10, $A_n$ basit ve değişmeli olmadığı için $n \geq 5$ olduğunda $S_n$'nin çözülebilir olmadığını gösterir. Galois teorisi cildi bunu, 5. dereceden genel denklemin köklerle çözülemeyeceği teoremine dönüştürür.

## Başka kitaplar

[@dummitfoote2004, Kısım 3.5, 4.3 ve 4.6] işareti, $S_n$'nin sınıflarını ve $A_n$'nin basitliğini ele alır. [@rotman1995, Bölüm 3] simetrik grupları etkilerle birlikte ele alır. [@seress2003], permütasyon grupları için algoritmaların modern bir anlatımıdır.
