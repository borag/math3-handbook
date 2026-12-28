---
title: Permütasyon grupları, ilkellik ve çok kat geçişlilik
source: content/A15-finite-group-theory/01-permutation-groups/index.md
source_hash: "a928b308"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

On iki kart ve iki karıştırma alın. Birinci karıştırma bütün desteyi ters çevirir, böylece en üstteki kart en alta gelir. İkincisi için desteyi altışar kartlık iki yarıya kesin, alt yarıyı ters çevirin ve yarıları, eski en üst kart yine en üstte kalacak biçimde iç içe geçirin. @fig:prim-opening ikisini de gösterir. İki karıştırmayı istediğiniz sırayla tekrar tekrar kullanın. Destenin her dizilişine ulaşabilir misiniz?

::: figure fig:prim-opening {fig=a15-prim-opening width=0.95}
On iki kartın iki karıştırması. Yerler, destenin en üstü olan 0'dan 11'e kadar numaralanmıştır. Her ok, bir kartın karıştırmadan önceki yerinden karıştırmadan sonraki yerine gider. Solda: birinci karıştırma desteyi ters çevirir. Sağda: ikinci karıştırma 0 yerindeki kartı yerinde bırakır. Üst yarı, düz oklarla, çift numaralı yerlere gider. Alt yarı, kesikli oklarla ve ters sırada, tek numaralı yerlere gider.
:::

Ulaşamazsınız. On iki kartın $12! = 479\,001\,600$ dizilişi vardır ve iki karıştırma bunların 95 040 tanesine, yani her 5040 dizilişten birine ulaşır. Ama herhangi beş kart ve bunlar için herhangi beş yer seçin. Bu iki karıştırmanın art arda uygulandığı ve beş kartı bu yerlere getiren bir dizi vardır ve bu dizi, öbür yedi kart için hiçbir seçenek bırakmaz.

Bir grup neden $12!$'de değil de 95 040'ta durur? Hangi sayılar olanaklıdır? Bölüm bunu tek bir fikirle cevaplar: noktaları, grubun koruduğu parçalara ayırmanın yollarını arayın. Hiçbir bölünüşü korumayan bir gruba ilkel denir ve ilkel gruplar seyrektir. Kısım 1.1 ve 1.2 dili kurar, geçişli etkileri ve düzenli etkileri anlatır. Kısım 1.3 blokları ve ilkel grupları tanımlar, Kısım 1.4 blokları hızlı bir algoritmayla bulur. Kısım 1.5 aynı şeyi çizgelerde görür. Kısım 1.6 ilkel bir grubun en küçük normal alt gruplarını inceler. Kısım 1.7 herhangi birkaç noktayı herhangi başka noktalara götüren grupları ele alır. Kısım 1.8 Jordan'ın teoremlerini ispatlar: tek bir kısa devir, ilkel bir grubu her çift permütasyonu içermeye zorlamaya yeter. Kısım 1.9 bunu bilgisayar için bir teste dönüştürür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- geçişli bir etki ile bir alt grup arasında gidip gelmek ve geçişli bir grupla değişmeli olan bütün permütasyonları bulmak;
- geçişli bir grubun bloklarını bir noktanın sabitleyenini içeren alt gruplardan listelemek ve üreteçlerden elle bulmak;
- bir grubun ilkel olup olmadığına bloklarla, alt gruplarla ya da orbital çizgelerle karar vermek;
- ilkel bir grubun minimal normal alt gruplarını betimlemek ve çözülebilir bir ilkel grubun derecesinin bir asal kuvveti olduğunu ispatlamak;
- bir transpozisyon içeren ilkel bir grubun $S_n$ olduğunu ve bir 3-devir içeren ilkel bir grubun $A_n$'yi içerdiğini ispatlamak;
- $A_n$'yi ve $S_n$'yi birkaç rastgele elemandan tanımak ve cevabın ne kadar güvenilir olduğunu söylemek.

## Ön koşullar

A3'ten grup etkileri gerekir: yörüngeler, bir noktanın [[stabilizer|sabitleyeni]] ve @thm:act-orbit-stabilizer, yan kümeler üzerindeki etki (@prop:act-coset-action), merkezleyenler ve normalleyenler. Sylow teoremleri, A3, Bölüm 6'daki 3-devirler ve transpozisyonlar üzerine olgular, sabitleyen zinciri (@def:alt-stabilizer-chain), yarı direkt çarpımlar ve çelenk çarpımlar (@def:sdp-semidirect, @def:sdp-wreath) da gerekir. A8'den bir permütasyon etkisinin rankı (@def:indr-rank) ve iki kat geçişli etkiler (@def:indr-doubly-transitive) gerekir. $q$ elemanlı cisim A4, Bölüm 6'dan gelir.
