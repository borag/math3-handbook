---
title: Koşullu önermeler ve karşıtları
source: content/S16-euclidean-geometry/01-what-is-a-proof/06-prf-converse.md
source_hash: "435509f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çoğu teorem “eğer $P$ ise $Q$” biçimindedir. $P$ kısmı hipotezdir: teoremin varsaydığı şey. $Q$ kısmı hükümdür: teoremin ileri sürdüğü şey. @thm:prf-vertical-angles için hipotez “iki açı ters açılardır”, hüküm “bu açılar eşittir” önermesidir. Başka biçimdeki bir teorem çoğu zaman bu biçime sokulabilir. “Birbirinden farklı iki doğrunun en çok bir ortak noktası vardır” cümlesi şunu söyler: farklı iki doğrunun $P$ ve $Q$ noktaları ortaksa $P = Q$ olur.

## Karşıt

Hipotezle hükmün yerini değiştirirseniz karşıtı elde edersiniz: “eğer $Q$ ise $P$”. Karşıt yeni bir önermedir. Doğru da olabilir, yanlış da olabilir. Bir önermenin ispatı, karşıtını ispatlamaz.

::: example ex:prf-vertical-converse (Yanlış bir karşıt)
@thm:prf-vertical-angles teoreminin karşıtı şudur: “iki açı eşitse bu açılar ters açılardır”. Bu yanlıştır. $80^\circ$'lik bir $\angle AOC$ açısı alın ve iç bölgesinde $\angle AOB = 40^\circ$ olan $OB$ ışınını çizin. O zaman Aksiyom 4 (c) gereği $\angle BOC = 40^\circ$ olur. İki açı eşittir ama ters açı değildir, çünkü $OB$ kolu ikisinin de koludur. İki farklı üçgendeki eşit iki açı ise aynı noktada bile değildir. Bir karşı örnek yeter.
:::

::: example ex:prf-square-converse (Bir önerme ve karşıtı, kümeler olarak)
“Bir dörtgen kare ise dikdörtgendir” önermesi doğrudur: karenin dört dik açısı vardır. Karşıtı olan “bir dörtgen dikdörtgense karedir” önermesi yanlıştır: 2 cm'ye 3 cm'lik bir dikdörtgen kare değildir. @fig:prf-converse önermeyi iki küme olarak gösteriyor. Önerme, karelerin kümesinin dikdörtgenlerin kümesinin içinde olduğunu söyler. Karşıtı ise tersini söylemiş olurdu.
:::

::: figure fig:prf-converse {fig=s16-prf-converse width=0.53}
Her kare bir dikdörtgendir, bu yüzden “bir şekil kare ise dikdörtgendir” önermesi doğrudur. Karşıtı yanlıştır: $R$ dikdörtgeni kare değildir.
:::

Bir önerme ve karşıtı birlikte doğruysa ikisini “ancak ve ancak” ile bağlarız: ancak ve ancak $Q$ ise $P$. Böyle bir önerme iki ispat ister, her yön için bir tane. Her tanım bu türdendir. Orta noktanın tanımı şunu söyler: $M$, ancak ve ancak $A$ ile $B$ arasındaysa ve $AM = MB$ ise $AB$ doğru parçasının orta noktasıdır. Bu yüzden @sec:prf-terms kısmında söylendiği gibi, bir tanımı ispatsız olarak iki yönde de kullanabiliriz.

::: example ex:prf-statements-table (Bu bölümdeki önermeler ve karşıtları)
| Önerme | Karşıtı | Karşıtı doğru mu? |
| --- | --- | --- |
| İki açı ters açılarsa eşittir. | İki açı eşitse ters açılardır. | Hayır |
| İki açı komşu bütünler açılarsa toplamları $180^\circ$'dir. | İki açının toplamı $180^\circ$ ise komşu bütünler açılardır. | Hayır |
| $M$, $AB$ doğru parçasının orta noktasıysa $AM = \frac{1}{2}AB$ olur. | $AM = \frac{1}{2}AB$ ise $M$, $AB$ doğru parçasının orta noktasıdır. | Hayır |
| $B$, $A$ ile $C$ arasındaysa $AB < AC$ olur. | $AB < AC$ ise $B$, $A$ ile $C$ arasındadır. | Hayır |

İkinci satır için bir üçgende $100^\circ$'lik, başka bir üçgende $80^\circ$'lik bir açı alın. Üçüncü satır için, merkezi $A$ ve yarıçapı $\frac{1}{2}AB$ olan bir çember üzerinde, ama $AB$ doğrusu üzerinde olmayan bir $M$ noktası için $AM = \frac{1}{2}AB$ olur. Son satırda $B$ noktasının $AC$ doğrusu üzerinde olması bile gerekmez.
:::

Tablo, bir karşıtın çoğu zaman yanlış olduğunu gösteriyor. Ama geometride birçok önemli karşıt doğrudur ve her biri ayrı bir teoremdir. Bölüm 2, bir üçgenin iki kenarı eşitse bu kenarların karşısındaki açıların eşit olduğunu ispatlar. Bölüm 4 bunun karşıtını ispatlar: bir üçgenin iki açısı eşitse bu açıların karşısındaki kenarlar eşittir. Her birinin kendi ispatı gerekir. Bundan sonra her ana teoremin ardından karşıtını sorun.

## Karşıt ters

“Eğer $P$ ise $Q$” önermesinden iki önerme daha elde edebiliriz. Karşıt ters “eğer $Q$ değilse $P$ değildir” önermesidir. Önerme doğruysa karşıt tersi de her zaman doğrudur: $Q$ sağlanmıyorsa ve $P$ sağlansaydı, önerme gereği $Q$ de sağlanırdı. Olmayana ergi yoluyla yapılan bir ispat çoğu zaman karşıt tersi ispatlar. @thm:prf-lines-meet-once teoreminde şunu gösterdik: iki doğrunun iki farklı ortak noktası varsa bu doğrular aynı doğrudur. Bu, teoremin karşıt tersidir.

::: pitfall pit:prf-converse-used (Karşıtı yanlışlıkla kullanmak)
“Ters açılar eşittir. Şekilde $\angle 1 = \angle 3$. O hâlde $\angle 1$ ve $\angle 3$ ters açılardır ve $AB$ ile $CD$ doğruları $O$ noktasında kesişir.” “O hâlde ters açılardır” adımı, @thm:prf-vertical-angles teoreminin karşıtını kullanır ve bu karşıt yanlıştır. Bir teoremi kullanmadan önce hipotezinin şeklinizde sağlandığını ve teoremi doğru yönde kullandığınızı kontrol edin.
:::

::: check chk:prf-converse
1. $P$, bir $\ell$ doğrusu üzerindeki $AB$ doğru parçasının orta noktasıdır. “Bir nokta $\ell$ doğrusuna $P$ noktasında çizilen dikme üzerindeyse $A$ ve $B$'ye eşit uzaklıktadır” önermesinin hipotezini ve hükmünü yazın.
2. “İki doğru birbirine dikse kesişir” önermesinin karşıtını yazın. Doğru mu?
3. “$n^2$ çiftse $n$ çifttir” önermesinin karşıt tersini yazın.
:::
