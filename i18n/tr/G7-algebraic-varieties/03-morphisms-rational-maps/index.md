---
title: "Morfizmalar ve rasyonel dönüşümler"
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/index.md
source_hash: "380e1630"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yuvarlak bir kasnağın sol ucuna küçük bir lamba takın ve düz duvar, merkezden geçen düşey doğru olsun (@fig:mrat-opening). Kasnağın öteki her noktasının duvarda bir gölgesi vardır ve duvarın her noktası tek bir noktanın gölgesidir. Demek ki çemberin ve doğrunun noktaları hemen hemen aynıdır. İki yöndeki formüller yalnızca toplama, çarpma ve bölme kullanır. Çember, kılık değiştirmiş bir doğru mudur? Peki lambanın gölgesi nedir?

::: figure fig:mrat-opening {fig=g7-mrat-opening width=0.62}
$x^2 + y^2 = 1$ çemberi ve $P = (-1, 0)$'dan geçen beş doğru. Eğimi $t$ olan doğru, $x = 0$ duvarını $t$ yüksekliğinde keser ve çemberle bir noktada daha kesişir. $t = \tfrac12$ için bu nokta $(\tfrac35, \tfrac45)$'tir. $P$'deki düşey doğru çemberle yalnızca $P$'de buluşur.
:::

Bu tür soruları yanıtlamak için varyeteler arasında dönüşümler gerekir. Bölüm 1'de afin varyeteler arasındaki polinom dönüşümleri vardır. Gölge bir kesirle verildiğinden bunlar burada yetmez. Bir kesrin paydasında sıfırlar bulunur ve bir projektif varyete üzerinde sabit olmayan bir polinom zaten bir fonksiyon değildir.

Bu bölüm iki tür dönüşüm tanımlar. Bir morfizmanın her noktada bir değeri vardır, ama formülü yerden yere değişebilir. Bir rasyonel dönüşüm yoğun bir açık küme üzerinde bir formülle verilir ve bazı noktalarda değeri olmayabilir. Projektif varyeteler iki durumda da öne çıkar. Bir projektif varyetenin bir morfizma altındaki görüntüsü her zaman kapalıdır ve indirgenemez bir projektif varyete üzerinde kutbu olmayan bir fonksiyon sabittir. Rasyonel dönüşümler cebire geri götürür: rasyonel bir tersi olan rasyonel dönüşümler farkıyla, bir varyete, rasyonel fonksiyonlarının cismiyle aynıdır. Böylece “bu eğri kılık değiştirmiş bir doğru mudur?” sorusu cisimler hakkında bir soruya dönüşür ve bazı kübik eğriler için yanıt hayırdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- polinomların bir oranının nerede regüler olduğuna karar vermek ve aynı fonksiyon için başka formüller bulmak;
- kuazi projektif varyeteler arasındaki bir dönüşümün morfizma olduğunu göstermek ve tersini hesaplamak;
- projektif varyetelerin çarpımları için Segre gömmesini, hiperyüzeyleri hiperdüzlem kesitlerine dönüştürmek için Veronese gömmesini kullanmak;
- bir projektif varyetenin görüntüsünün kapalı olduğunu ispatlamak ve bunu fonksiyonlar ve denklem sistemleri için kullanmak;
- bir rasyonel dönüşümün tanım bölgesini bulmak ve baskın rasyonel dönüşümleri fonksiyon cisimlerinin genişlemelerine çevirmek;
- bir kuadriğin rasyonel olduğunu, $y^2 = x^3 - x$ eğrisinin ise olmadığını göstermek.

## Ön koşullar

Bu ciltten Bölüm 1 (koordinat halkaları, polinom dönüşümleri ve geri çekmeleri, çarpımlar, esas açık kümeler) ve Bölüm 2 (homojen koordinatlar, standart afin parçalar, projektif Nullstellensatz, kuadrikler) gerekir. A4'ten bir [[multivariate-polynomial-ring|polinom halkasında]] tek türlü çarpanlama (Bölüm 5) ve bir tamlık bölgesinin [[field-of-fractions|kesirler cismi]] (Bölüm 3) gerekir. A5'ten [[transcendence-degree|aşkınlık derecesi]] ve Lüroth teoremiyle birlikte [[purely-transcendental-extension|saf aşkın genişlemeler]] (Bölüm 11) ile [[resultant|resültant]] (Bölüm 2) gerekir. A7'den bir halkanın yerelleştirmesi (Bölüm 2) gerekir. A1'den bir matrisin rankı gerekir.
