---
title: Öklid'in karelerle ispatı
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/02-pyt-euclid.md
source_hash: "8c7f728e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Öklid uzunlukları çarpmazdı. Onun için Pisagor bağıntısı karelerle ilgili bir ifadeydi: hipotenüs üzerine çizilen karenin alanı, dik kenarlar üzerine çizilen iki karenin alanları toplamına eşittir. Bu, *Elemanlar*'ın I. Kitabı'nın 47. Önermesi'dir [@heath1908] ve şekli matematiğin en bilinen resimlerinden biridir. Bu kısımdaki ispat Öklid'i izler. S7, Bölüm 7'den alan ile ilgili şu bilgileri kullanır:

1. eş üçgenlerin alanları eşittir;
2. bir şekil iki parçaya ayrılırsa alanı, parçaların alanları toplamıdır;
3. kenarları $x$ ve $y$ olan bir dikdörtgenin alanı $xy$'dir;
4. bir üçgenin alanı $\tfrac12 \cdot \text{taban} \cdot \text{yükseklik}$'tir. Burada taban herhangi bir kenardır, yükseklik de karşı köşenin o kenarın doğrusuna olan uzaklığıdır.

Bölüm 10 bu bilgilerden bazılarını alanın aksiyomları olarak alır, ötekileri onlardan ispatlar. Bu ispatlar Pisagor bağıntısını kullanmaz, bu yüzden bilgileri burada kullanabiliriz.

## Şekil

$ABC$ dik üçgeninin üç kenarı üzerine, her biri doğrunun üçgenden uzak tarafında kalacak biçimde kareler çizin. @fig:pyt-euclid içindeki gibi $AB$ üzerindeki kare $ABDE$, $AC$ üzerindeki kare $ACFG$, $BC$ üzerindeki kare $BCMN$ olsun. $H$, $C$'den $AB$'ye inen dikmenin ayağı olsun ve $CH$ doğrusu $ED$'yi $L$ noktasında kessin. @lem:pyt-foot-between gereğince $H$, $A$ ile $B$ arasındadır. $AE$, $HL$ ve $BD$ doğrularının hepsi $AB$'ye diktir, bu yüzden paraleldirler (@thm:pll-alternate-parallel) ve $HL$, $ABDE$ karesini $AHLE$ ve $HBDL$ dikdörtgenlerine ayırır.

::: figure fig:pyt-euclid {fig=s16-pyt-euclid width=0.95}
(a) Üç kenar üzerindeki kareler. $GAB$ ve $CAE$ üçgenleri eştir: birini $A$ etrafında çeyrek tur döndürürseniz öbürünün üzerine oturur. (b) $ACFG$ karesi ile $AHLE$ dikdörtgeninin alanı eşittir, $BCMN$ karesi ile $HBDL$ dikdörtgeninin alanı da eşittir.
:::

::: theorem thm:pyt-euclid (Öklid I.47)
Yukarıdaki şekilde $ACFG$ karesinin alanı $AHLE$ dikdörtgeninin alanına, $BCMN$ karesinin alanı da $HBDL$ dikdörtgeninin alanına eşittir. Yani hipotenüs üzerindeki karenin alanı, dik kenarlar üzerindeki iki karenin alanları toplamına eşittir.
:::

::: proof
İlk ifadeyi dört adımda ispatlarız. İkincisinin ispatı, $A$ yerine $B$ alınarak aynıdır.

*1. adım: $B$, $C$ ve $F$ noktaları doğrusaldır.* $\angle ACB$ ve $\angle ACF$ açıları diktir ve $B$ ile $F$, $AC$ doğrusunun farklı taraflarındadır. Bu yüzden iki açı birlikte bir doğru açı oluşturur ve $F$, $CB$ ışınının zıt ışını üzerindedir. Aynı biçimde $A$, $C$ ve $M$ de doğrusaldır.

*2. adım: $GAB$ ve $CAE$ üçgenleri eştir.* $GA = CA$ ve $AB = AE$'dir, çünkü bunlar aynı karelerin kenarlarıdır. $\angle GAB$ açısı, $\angle GAC$ dik açısı ile $\angle CAB$ açısından oluşur. $\angle CAE$ açısı ise $\angle CAB$ açısı ile $\angle BAE$ dik açısından oluşur. Böylece $\angle GAB = 90^\circ + \angle A = \angle CAE$ olur ve KAK eşlik kuralı (@def:cgr-axiom-sas) $\triangle GAB \cong \triangle CAE$ sonucunu verir. Özellikle iki üçgenin alanı eşittir.

*3. adım: $GAB$ üçgeni, $ACFG$ karesinin yarısıdır.* Taban olarak $AG$'yi alın. 1. adıma göre $BF$ doğrusu $AC$'ye diktir, bu yüzden $AG$'ye paraleldir. Dolayısıyla $B$'nin $AG$ doğrusuna uzaklığı, $AG$ ve $CF$ paralel doğruları arasındaki uzaklıktır ve bu uzaklık $AC$'dir (@cor:pgm-parallel-segments). Üçgenin alanı $\tfrac12 \cdot AG \cdot AC = \tfrac12 b^2$ olur, yani karenin alanının yarısıdır.

*4. adım: $CAE$ üçgeni, $AHLE$ dikdörtgeninin yarısıdır.* Taban olarak $AE$'yi alın. $C$ noktası, $AE$'ye paralel olan $HL$ doğrusu üzerindedir. Dolayısıyla $C$'nin $AE$ doğrusuna uzaklığı, bu paralel doğrular arasındaki $AH$ uzaklığıdır. Üçgenin alanı $\tfrac12 \cdot AE \cdot AH$ olur, yani $AHLE$ dikdörtgeninin alanının yarısıdır.

2., 3. ve 4. adımlara göre $ACFG$ karesinin alanı da $AHLE$ dikdörtgeninin alanı da aynı üçgen alanının iki katıdır, bu yüzden bu iki alan eşittir. İkinci ifadeyle birlikte, iki dikdörtgenden oluşan $ABDE$ karesinin alanı, $ACFG$ ve $BCMN$ karelerinin alanları toplamına eşittir.
:::

Sayılarla ifade edersek $AHLE$ dikdörtgeninin kenarları $AE = c$ ve $AH = q$'dur, bu yüzden ispat $b^2 = qc$ sonucunu verir, aynı biçimde $a^2 = pc$ olur. Bunlar @thm:pyt-altitude içindeki iki denklemdir. İki ispat aynı denklemlere farklı yollardan ulaşır: biri benzer üçgenlerin oranlarıyla, öbürü alanlarla. Denklemleri toplamak $a^2 + b^2 = (p + q)c = c^2$ sonucunu verir, bu da @eq:pyt-main ile verilen bağıntıdır.

::: example ex:pyt-euclid-numbers (Dikdörtgenler sayılarla)
Santimetre cinsinden $a = 6$ ve $b = 8$ olsun, yani $c = 10$. $AC$ üzerindeki karenin alanı $64$'tür ve $AHLE$ dikdörtgeninin bir kenarı $AE = 10$ olduğu için $AH = 6.4$'tür. Aynı biçimde $BH = 36 / 10 = 3.6$ olur. $CL$ doğrusu, alanı 100 olan kareyi alanları 64 ve 36 olan dikdörtgenlere ayırır.
:::

::: remark rem:pyt-euclid-steps (İspat neden bir üçgeni döndürür)
İspatın en önemli adımı 2. adımdır. $AC$ üzerindeki kare ile $AHLE$ dikdörtgeninin biçimleri farklıdır ve düzlemin tek bir hareketi birini ötekinin üzerine götürmez. İspat iki üçgenden geçer. Her üçgen, bu biçimlerden birinin yarısıdır, çünkü tabanı ve yüksekliği o biçiminkiyle aynıdır. İki üçgen de eştir: $A$ etrafında $C$'yi $G$'ye götüren çeyrek tur, $E$'yi $B$'ye götürür. Bölüm 10 bu fikri genelleştirir: aynı paralel doğrular arasında tabanları aynı olan üçgenlerin alanları eşittir.
:::

::: check chk:pyt-euclid
1. @fig:pyt-euclid içinde $\triangle CBD$ üçgenine eş olan üçgeni ve birini ötekinin üzerine götüren dönüşü söyleyin.
2. Bir dik üçgenin dik kenarları $BC = 5$ cm ve $CA = 12$ cm'dir. $AHLE$ ve $HBDL$ dikdörtgenlerinin alanlarını ve $AH$ uzunluğunu bulun.
3. İspatın 3. adımı alan ile ilgili dört bilgiden hangisini kullanır?
:::
