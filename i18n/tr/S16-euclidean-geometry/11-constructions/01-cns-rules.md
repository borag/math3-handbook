---
title: Kurallar ve çember aksiyomu
source: content/S16-euclidean-geometry/11-constructions/01-cns-rules.md
source_hash: "fea88fa6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Araçlar neler yapabilir

S12, Bölüm 3'te cetvel ve pergelle çizim tanımlanmıştı. Bu bölümde kurallara tam olarak uyacağımız için onları burada yineliyoruz. Başlangıçta bazı noktalar verilmiştir. Sonra her adım şunlardan birini yapar:

1. elimizde olan iki noktadan geçen doğruyu çizmek (cetvelin işareti yoktur, bu yüzden yalnızca doğru çizer);
2. merkezi elimizde olan bir nokta, yarıçapı da elimizde olan iki nokta arasındaki uzaklığa eşit olan çemberi çizmek;
3. şimdiye kadar çizilen doğrulardan ve çemberlerden ikisinin kesiştiği bir noktayı işaretlemek.

Daha sonra kullanabileceğimiz yeni noktalar yalnızca 3. adımdaki noktalardır. Sonuç seçime bağlı değilse bir doğru ya da çember üzerinde ya da düzlemde “gelişigüzel” bir nokta da seçebiliriz. Bir çizim sonlu sayıda adımdan sonra biter. Bir şekli çizmek, böyle adımları vermek ve sonra sonucun istenen özelliğe sahip olduğunu ispatlamak demektir.

İkinci kural, pergelin bir uzunluğu bir yerden başka bir yere taşımasına izin verir. Öklid'in üçüncü postülatı yalnızca merkezi verilmiş ve verilmiş bir noktadan geçen bir çember çizer. *Elemanlar*'ı inceleyenler, Öklid'in pergelinin kâğıttan kalkınca “kapandığını” sık sık söyler [@joyce1996i2]. Öklid'in ikinci önermesi, böyle kapanan bir pergelin de bir uzunluğu taşıyabildiğini gösterir. Bu yüzden iki kural takımı aynı noktaları çizer. Biz modern kuralı kullanıyoruz.

3\. adım bir soruyu gizler: iki çember ne zaman kesişir? Bir doğru ve bir çember için Bölüm 8 cevabı Pisagor bağıntısıyla verdi. Yarıçapı $r$ olan bir çemberin merkezine $d$ uzaklıktaki bir doğru, $d < r$ olduğunda çemberle iki noktada kesişir (@prop:cir-line-distance). Özellikle bir çemberin içindeki bir noktadan geçen doğru çemberle iki noktada kesişir. İki çember için cevabı aksiyom olarak kabul ederiz.

## Çember aksiyomu

::: definition def:cns-axiom-circles (Aksiyom 8: iki çember)
İki çemberin merkezleri $A$ ve $B$, yarıçapları $r$ ve $s$ olsun ve $d = AB$ olsun. Eğer
$$ |r - s| < d < r + s , $$
ise iki çemberin $AB$ doğrusunun her iki tarafında birer ortak noktası vardır.
:::

Koşul, $d$, $r$ ve $s$ sayılarının üçgen eşitsizliğini sağladığını söyler: her biri diğer ikisinin toplamından küçüktür. Gerçekten, $|r - s| < d$ demek $r < s + d$ ve $s < r + d$ demektir. @fig:cns-two-circles aksiyomu ve onun sağlanmayabileceği iki durumu gösterir.

::: figure fig:cns-two-circles {fig=s16-cns-two-circles width=0.95}
Merkezleri $A$ ve $B$, yarıçapları $r$ ve $s$ olan, $d = AB$ olan iki çember. (a) Çemberler birbirinden çok uzaktır: $d > r + s$. (b) Burada $|r - s| < d < r + s$ olur ve aksiyom, $AB$'nin her iki tarafında birer tane olan $P$ ve $Q$ ortak noktalarını verir. (c) Bir çember ötekinin içinde kalır: $d < |r - s|$.
:::

::: proposition prop:cns-two-circles (İki çember ne zaman kesişir)
İki çemberin merkezleri $A \ne B$, yarıçapları $r$ ve $s$ olsun ve $d = AB$ olsun.

(a) $|r - s| < d < r + s$ ise çemberlerin tam iki ortak noktası vardır ve bunlar $AB$ doğrusunun iki tarafında birer tanedir.

(b) $d > r + s$ ya da $d < |r - s|$ ise çemberlerin ortak noktası yoktur.
:::

::: proof
(a) Aksiyoma göre $AB$'nin her iki tarafında en az bir ortak nokta vardır. $P$ ve $Q$'nun aynı taraftaki ortak noktalar olduğunu varsayalım. $ABP$ ve $ABQ$ üçgenlerinde $AP = AQ = r$, $BP = BQ = s$ ve ortak kenar $AB$ vardır, bu yüzden KKK eşlik kuralına göre (@thm:cgr-sss) $\angle BAP = \angle BAQ$ olur. $AP$ ve $AQ$ ışınları $AB$ doğrusunun aynı tarafında kalır, bu yüzden açıölçer aksiyomuna göre aynı ışındır. Cetvel aksiyomuna göre bu ışın üzerinde $A$'ya uzaklığı $r$ olan yalnızca bir nokta vardır. Yani $P = Q$. $AB$ doğrusu üzerinde bir ortak $X$ noktası da olamaz. Cetveli bu doğruya, $A$ 0'da ve $B$ $d$'de olacak biçimde koyun. O zaman $X$ noktasının $x$ sayısı için $|x| = r$ ve $|x - d| = s$ olur, dolayısıyla $d = r + s$ ya da $d = |r - s|$ olur.

(b) $X$ bir ortak nokta olsun, yani $XA = r$ ve $XB = s$ olsun. $X$, $AB$ doğrusu üzerinde değilse, $ABX$ üçgeninde üçgen eşitsizliği ve @cor:iso-difference ile $|r - s| < d < r + s$ elde edilir. $X$, $AB$ doğrusu üzerindeyse cetvel, (a)'daki gibi $d = r + s$ ya da $d = |r - s|$ verir. Her iki durumda $|r - s| \le d \le r + s$ olur ve bu, (b)'nin varsayımına aykırıdır. Demek ki ortak nokta yoktur.
:::

Önermenin dışarıda bıraktığı $d = r + s$ ve $d = |r - s|$ durumlarında çemberler $AB$ doğrusunun bir noktasında teğet olur (@exr:cns-touching).

::: remark rem:cns-axiom-provable (Neden bir aksiyom?)
Öklid, çemberlerin kesişmesini tek söz etmeden kullandı. Hilbert'in 1899 tarihli aksiyomları [@hilbert1902], ek bir süreklilik aksiyomu olmadan bunu vermez [@greenberg2010]. Bizim sistemimiz daha güçlüdür, çünkü cetvel aksiyomu bütün gerçek sayıları işin içine katar. Aslında cetvel aksiyomu, dikmeler ve Pisagor bağıntısıyla Aksiyom 8 ispatlanabilir. Bu, @prop:cir-line-distance önermesinin bir doğru için ispatlandığı yolla yapılır: @exr:cns-prove-axiom nasıl yapılacağını gösterir. Yine de onu bir aksiyom olarak listeliyoruz. Böylece bu bölüm Öklid'in çizimleriyle aynı kurallardan başlar ve çizimlerin ispatları o uzun hesaba bağlı kalmaz.
:::

## Öklid'in birinci önermesi

Öklid'in *Elemanlar* adlı kitabının birinci önermesi, verilen bir doğru parçası üzerine bir eşkenar üçgen çizer (@fig:cns-triangles (a)).

::: proposition prop:cns-equilateral (Bir doğru parçası üzerine eşkenar üçgen)
$AB$ bir doğru parçası olsun. Merkezi $A$ olan ve $B$'den geçen çemberi, merkezi $B$ olan ve $A$'dan geçen çemberi çizin ve $C$ bu iki çemberin bir ortak noktası olsun. O zaman $ABC$ bir eşkenar üçgendir.
:::

::: figure fig:cns-triangles {fig=s16-cns-triangles width=0.85}
(a) Öklid'in ilk çizimi: yarıçapı $AB$ olan iki çember $C$'de kesişir. (b) Üç uzunluktan bir üçgen. Merkezi $B$ ve yarıçapı $c$ olan çember, merkezi $C$ ve yarıçapı $b$ olan çemberle $A$'da ve $BC$'nin öbür tarafındaki ikinci bir $A'$ noktasında kesişir.
:::

::: proof
$d = AB$ olsun. İki çemberin de yarıçapı $d$'dir ve $|d - d| = 0 < d < 2d$ olur. Bu yüzden Aksiyom 8'e göre $AB$'nin iki tarafından birinde bir $C$ ortak noktası vardır ve $C$, $AB$ doğrusu üzerinde değildir (@fig:cns-triangles (a)). $C$ birinci çemberin üzerinde olduğu için $AC = AB$ olur. İkinci çemberin üzerinde olduğu için $BC = BA$ olur. Böylece $AB = BC = CA$ olur.
:::

::: pitfall pit:cns-euclid-gap (Öklid'in ilk boşluğu)
Öklid'in ispatı, yukarıdakinin ikinci cümlesi olmadan yazılmış hâlidir. $C$ noktasını şekilden alır. Bir şekil, iki çemberin kesiştiğini ispatlayamaz. İşte çemberlerin kesişmediği bir “düzlem”: yalnızca iki koordinatı da rasyonel olan $(x, y)$ noktalarını, bildiğimiz uzaklıkla birlikte alın. $(0, 0)$ ve $(1, 0)$ merkezli, yarıçapı 1 olan çemberler $(\frac12, \frac{\sqrt3}{2})$ noktasında kesişirdi, ama bu nokta düzlemde değildir, çünkü $\frac{\sqrt3}{2}$ rasyonel bir sayı değildir. Doğrularla ilgili birçok teorem bu “rasyonel düzlemde” de geçerlidir. Demek ki iki çemberin kesiştiğini gösteren bir ispat daha fazla bir şey kullanmalıdır ve bizim için bu Aksiyom 8'dir. Kesişme noktasını şekilden okumayın: onu hangi aksiyomun ya da teoremin verdiğini söyleyin.
:::

Aynı fikir, verilen üç uzunluktan bir üçgen çizer. Bölüm 4 bir üçgenin kenarlarının üçgen eşitsizliğini sağladığını ispatlamış ve karşıtının çember aksiyomunu gerektirdiğini söylemişti. İşte o karşıt.

::: proposition prop:cns-sss-exists (Üç kenardan bir üçgen)
$a$, $b$ ve $c$, her biri diğer ikisinin toplamından küçük olan pozitif sayılar olsun. $BC$, uzunluğu $a$ olan bir doğru parçası olsun. Merkezi $B$ ve yarıçapı $c$ olan çemberi, merkezi $C$ ve yarıçapı $b$ olan çemberi çizin. Bunlar bir $A$ noktasında kesişir ve $ABC$, $BC = a$, $CA = b$ ve $AB = c$ olan bir üçgendir. Kenarları bunlar olan her üçgen $ABC$'ye eştir.
:::

::: proof
$b < a + c$ ve $c < a + b$ koşulu $|b - c| < a$ verir ve $a < b + c$ zaten verilmiştir. Bu yüzden $d = BC = a$ ve yarıçaplar $c$ ile $b$ alınınca Aksiyom 8, $BC$ doğrusu üzerinde olmayan bir ortak $A$ noktası verir (@fig:cns-triangles (b)). O zaman $AB = c$ ve $AC = b$ olur ve $A$, $B$, $C$ doğrusal değildir. Yani $ABC$, kenarları istenen uzunlukta olan bir üçgendir. Kenarları $a$, $b$ ve $c$ olan her başka üçgen, KKK eşlik kuralına göre ona eştir.
:::

Üç sayıdan biri diğer ikisinin toplamına eşit ya da ondan büyükse, üçgen eşitsizliğine göre kenarları bunlar olan bir üçgen yoktur. Böylece Bölüm 4'teki koşul şimdi tamamlanmıştır: üç uzunluk, ancak ve ancak en uzunu diğer ikisinin toplamından küçükse bir üçgen oluşturur. Çizim, $BC$'nin iki tarafında birer nokta verir: $A$ ve $A'$. $ABC$ ve $A'BC$ üçgenleri eştir, yani iki nokta iki ayrı konumda “aynı” üçgeni verir.

::: check chk:cns-rules
1. İki çemberin yarıçapları 7 ve 4'tür. Merkezlerinin uzaklığı 2, 12, 5 olduğunda kaç ortak noktaları vardır?
2. @prop:cns-two-circles önermesinde iki farklı ortak nokta neden $AB$'nin aynı tarafında olamaz?
3. 3, 4 ve 8 uzunlukları bir üçgen oluşturur mu? 5, 5 ve 9 uzunlukları oluşturur mu?
:::
