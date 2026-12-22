---
title: Doğrular ve bölgeler
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/02-cgeo-lines.md
source_hash: "a008389d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemdeki doğrular, hiçbir ikisi paralel olmadığında ve hiçbir üçü aynı noktadan geçmediğinde genel konumdadır. D1, bu tür doğruların bölgelerini saymıştı: genel konumdaki $n$ doğru düzlemi $1 + \frac{n(n+1)}{2}$ bölgeye ayırır (@prop:lines-regions). Bazı bölgeler sınırlıdır, diğerleri sonsuza uzanır. Her bölge, bütün doğruların belirli taraflarında kalan noktaların kümesidir. Bu yüzden açık yarı düzlemlerin kesişimidir ve dışbükeydir.

## Sınırlı bölgeler

::: proposition prop:cgeo-bounded (Sınırlı bölgeler)
$n \ge 2$ olsun. O zaman genel konumdaki $n$ doğru düzlemi tam olarak $2n$ sınırsız bölgeye ve $\binom{n-1}{2}$ sınırlı bölgeye ayırır.
:::

::: proof
@fig:cgeo-regions içindeki gibi, doğruların $\binom{n}{2}$ kesişim noktasının hepsi içinde kalacak kadar büyük bir çember çizin. Her doğru çemberi iki noktada keser. İki doğru yalnızca çemberin içinde kesiştiği için bu $2n$ nokta birbirinden farklıdır. Bu noktalar çemberi $2n$ yaya böler.

İki doğru çemberin içinde kesişir, bu yüzden bir doğrunun iki ucu, çember üzerinde öbür doğrunun iki ucunu ayırır. Dolayısıyla çember uçlarla $e_1, e_2, \dots, e_n, e_1', e_2', \dots, e_n'$ sırasıyla karşılaşır. Burada $e_i$ ve $e_i'$ aynı doğrunun uçlarıdır.

Çemberin dışında doğrular, birbirini kesmeyen $2n$ ışın olur. Bu ışınlar dışarıyı, her yayın ötesinde bir tane olmak üzere $2n$ parçaya böler ve her parça tek bir bölgenin içinde kalır. Sınırlı bir bölge, köşeleri kesişim noktaları olan dışbükey bir çokgendir. Bu yüzden çemberin içinde kalır ve hiçbir parçayı içermez. Sınırsız bir bölge çemberin içine sığmaz, bu yüzden en az bir parça içerir.

Birbirinden farklı iki parça $A$ ve $B$, farklı bölgelerde yer alır. Doğruların uçları, $A$'dan $B$'ye giden yay üzerindekiler ve $B$'den $A$'ya giden yay üzerindekiler olarak ayrılır ve iki küme de boş değildir. Her doğrunun iki ucunun da bu iki yaydan birinin üzerinde olduğunu varsayın. O zaman iki ucu birinci yay üzerinde olan bir doğru ile iki ucu ikinci yay üzerinde olan bir doğru çemberin içinde kesişmezdi. Demek ki bir doğrunun her yayda birer ucu vardır. Bu doğru $A$'yı $B$'den ayırır.

Böylece her parça için bir tane olmak üzere tam olarak $2n$ sınırsız bölge vardır ve sınırlı bölgelerin sayısı
$$1 + \frac{n(n+1)}{2} - 2n = \frac{n^2 - 3n + 2}{2} = \binom{n-1}{2}.$$
:::

::: figure fig:cgeo-regions {fig=d11-cgeo-regions}
Genel konumdaki dört doğru. 11 bölge oluşturur ve üç sınırlı bölge boyalıdır. Altı kesişim noktasını saran büyük bir çember doğruları 8 noktada keser ve 8 sınırsız bölgenin her biri, çemberin bu noktalardan ikisi arasındaki bir yayını içerir.
:::

## Kırmızı ve mavi noktalar

Sıradaki problem, iki rengi ayıran doğruları sorar. Bir doğru kümesi, hiçbir doğru bir noktadan geçmiyorsa ve doğruların hiçbir bölgesi iki renkten de nokta içermiyorsa, renkli bir nokta kümesi için iyidir.

::: example ex:cgeo-imo2013 (IMO 2013, Problem 2)
Düzlemde 4027 noktadan oluşan bir konfigürasyon, 2013 kırmızı ve 2014 mavi noktadan oluşuyorsa ve konfigürasyonun hiçbir üç noktası aynı doğru üzerinde değilse Kolombiyalı olarak adlandırılır. Bazı doğrular çizilerek düzlem birkaç bölgeye ayrılır. Bir doğru düzenlemesi, şu iki koşul sağlanıyorsa bir Kolombiyalı konfigürasyon için iyidir: hiçbir doğru konfigürasyonun hiçbir noktasından geçmez ve hiçbir bölge iki renkten de nokta içermez. 4027 noktalı her Kolombiyalı konfigürasyon için $k$ doğrudan oluşan iyi bir düzenleme bulunmasını sağlayan en küçük $k$ değerini bulun.

Bu, Kolombiya'nın Santa Marta kentinde düzenlenen olimpiyatın 2. problemidir [@imo2013]. Cevap $k = 2013$'tür. Önermeyi $n$ kırmızı ve $n + 1$ mavi nokta için ispatlayacağız. Problem $n = 2013$ durumudur.
:::

Üst sınır küçük bir lemma kullanır: iki doğru, aynı renkten iki noktayı geri kalandan ayırabilir.

::: lemma lem:cgeo-strip (İki nokta için bir şerit)
$A$ ve $B$, genel konumdaki sonlu bir kümenin iki noktası olsun. $AB$'ye paralel, her biri onun bir yanında olan ve şu özelliği taşıyan iki doğru vardır: $A$ ve $B$ bu doğruların arasında kalır ve kümenin diğer bütün noktaları aralarındaki şeridin dışında kalır.
:::

::: proof
Başka hiçbir nokta $AB$ doğrusu üzerinde olmadığı için her diğer noktanın bu doğruya uzaklığı pozitiftir. $\varepsilon$, bu uzaklıkların hepsinden küçük olsun ve $AB$'ye paralel olan, ona $\varepsilon$ uzaklıktaki iki doğruyu alın.
:::

::: proposition prop:cgeo-colombian (İki rengi ayırmak)
$n \ge 1$ olsun. Genel konumdaki $n$ kırmızı ve $n + 1$ mavi noktadan oluşan her küme için $n$ doğrudan oluşan iyi bir küme vardır. Bu tür bazı kümeler için $n - 1$ doğrudan oluşan iyi bir küme yoktur.
:::

::: proof
Önce $n$ doğru bulalım. Her kırmızı noktanın her mavi noktadan en az bir doğruyla ayrıldığından emin olmak yeterlidir. İki kırmızı nokta $A$ ve $B$, @lem:cgeo-strip içindeki iki doğruyu alırsa $A$ ve $B$ şeridin içinde kalır ve her mavi nokta onun dışında kalır. Bu durumda iki doğrudan biri, $A$ ve $B$'nin her birini her mavi noktadan ayırır. Renkler değiştirilince de aynısı geçerlidir.

$n$ çiftse kırmızı noktaları $\frac{n}{2}$ ikiliye ayırın ve her ikiliye kendi şeridini verin. Bu, $n$ doğru kullanır. $n$ tek sayıysa örtünün köşelerine bakın. $2n + 1 \ge 3$ nokta bir doğru üzerinde olmadığı için en az üç köşe vardır.

- Bir $C$ köşesi kırmızıdır. $C$'den geçen ve diğer bütün noktaları bir yanında bırakan bir doğru vardır. Onu diğer noktalara doğru biraz kaydırın. Artık $C$'yi diğer bütün noktalardan ayırır. Diğer $n - 1$ kırmızı noktayı ikililere ayırın ve her ikiliye kendi şeridini verin. Bu, $1 + (n - 1) = n$ doğru kullanır.
- Bütün köşeler mavidir. Örtünün komşu iki köşesi $B_1$ ve $B_2$'yi alın. Diğer bütün noktalar $B_1 B_2$ doğrusunun bir yanında kalır. Doğruyu onlara doğru biraz kaydırın, böylece $B_1$ ve $B_2$'yi geri kalandan ayırır. Diğer $n - 1$ mavi noktayı ikililere ayırın ve her ikiliye kendi şeridini verin. Yine $n$ doğru kullanılır.

Her durumda her kırmızı nokta her mavi noktadan ayrılır, bu yüzden bu $n$ doğru iyidir.

Şimdi $2n + 1$ noktayı bir çember üzerine, renkler tek bir yer dışında dönüşümlü olacak biçimde koyun. Bu yerde iki mavi nokta komşudur. @fig:cgeo-colombian, $n = 3$ durumunu gösteriyor. Çemberin çevresinde dolaşırken renk $2n$ kez değişir. $x$ ve $y$, çember üzerinde farklı renkte komşu noktalar olsun. İyi bir kümenin bir doğrusu bu ikisini ayırır, yani $xy$ doğru parçasını keser. Doğru parçası ve $x$'ten $y$'ye giden yay, başka nokta içermeyen bir bölgeyi sınırlar. Doğru bu bölgeye doğru parçasından girer ve yaydan çıkmak zorundadır. Demek ki farklı renkteki komşular arasındaki $2n$ yayın her biri bir doğruyla kesişir. Bir doğru çemberi en çok iki noktada kestiği için en az $n$ doğru gerekir.
:::

::: figure fig:cgeo-colombian {fig=d11-cgeo-colombian}
Kırmızı noktalar dolu, mavi noktalar boş noktalarla gösterilmiştir. Solda: bir çember üzerinde üç kırmızı ve dört mavi nokta. Çemberin çevresinde renk altı kez değişir ve her doğru altı yaydan en çok ikisini keser, bu yüzden üç doğru gerekir. Her biri bir kırmızı noktayı ayıran üç doğru yeterlidir. Sağda: iki kırmızı nokta $A$ ve $B$ için @lem:cgeo-strip içindeki şerit.
:::

İspatın iki yarısı farklı biçimdedir. Alt sınır bir sayımdır: çember üzerindeki konfigürasyonda doğru gerektiren $2n$ yer vardır ve her doğru bunlardan en çok ikisine hizmet eder. Üst sınır bir yapıdır ve $n$ tek sayı olduğunda örtü, tek bir doğrunun ayırabileceği bir nokta ya da bir nokta ikilisi sağlar.

::: check chk:cgeo-lines
1. Genel konumdaki 5 doğru düzlemi kaç bölgeye ayırır? Bunlardan kaçı sınırlıdır?
2. Üç doğru aynı noktadan geçiyor ve hiçbir ikisi paralel değil. Kaç bölge vardır ve kaçı sınırlıdır?
3. Bir çember üzerinde iki kırmızı ve üç mavi nokta var ve renkler tek bir yer dışında dönüşümlü. İyi bir küme kaç doğru gerektirir?
4. @lem:cgeo-strip içindeki ispatta, $\varepsilon$ başka bir noktanın $AB$ doğrusuna uzaklığından büyükse ne ters gider?
:::
