---
title: Çözümler
source: content/S16-euclidean-geometry/11-constructions/solutions.md
source_hash: "6833f4a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cns-rules
1. Burada $|r - s| = 3$ ve $r + s = 11$. $d = 2$ için ortak nokta yoktur, çünkü $2 < 3$: küçük çember büyük çemberin içinde kalır. $d = 12$ için de yoktur, çünkü $12 > 11$. $d = 5$ için @prop:cns-two-circles gereği iki ortak nokta vardır.
2. Aynı tarafta iki ortak nokta $P$ ve $Q$ olsun. KKK eşlik kuralına göre $ABP$ ve $ABQ$ üçgenleri eş olur. O zaman aynı tarafta $\angle BAP = \angle BAQ$ olur, yani $AP$ ve $AQ$ ışınları çakışır ve $AP = AQ$ olduğundan $P = Q$ bulunur.
3. Hayır: $3 + 4 = 7 < 8$. Evet: $5 + 5 = 10 > 9$ ve en uzun kenar 9'dur.
:::

::: answer chk:cns-basic
1. $BPQ$ ve $EXY$ üçgenleri için KKK eşlik kuralı (@thm:cgr-sss).
2. 3 cm ile olmaz: o zaman $d = 6 = r + s$ olur, çemberler yalnızca orta noktada birbirine değer ve bir doğru vermez. 4 cm ile olur: $0 < 6 < 8$.
3. $m$ kesen doğrusu iki doğruyla da dik açı yapar, bu yüzden iç ters açılar eşittir ve @thm:pll-alternate-parallel gereği $n \parallel \ell$ olur. Paralellik aksiyomu $P$ noktasından yalnızca bir paralele izin verir.
:::

::: answer chk:cns-triangles-tangents
1. Açıların toplamı $185^\circ \ge 180^\circ$ olur. İç açılar toplamı gereği iki ışın çizildikleri tarafta kesişmez ve üçgen yoktur.
2. Bir tane. Merkezi $B$ ve yarıçapı 10 olan çember, $AF$ doğrusunu $A$'nın kendisinde ve $AC = 2 \cdot 5\sqrt3 = 10\sqrt3$ olan $C$ noktasında keser. Yalnızca $C$ bir üçgen verir ve bu üçgen ikizkenardır.
3. $\sqrt{13^2 - 5^2} = 12$ cm.
:::

::: answer chk:cns-lengths
1. Birimi @prop:cns-divide ile üç eşit parçaya bölün ve ikisini alın. Ya da @prop:cns-fourth önermesini $a = 3$, $b = 2$ ve $c = 1$ ile kullanın.
2. $HC = \sqrt{9 \cdot 1} = 3$.
3. Evet: $2 = 1 + 1$, sonra $\sqrt2$, sonra $1 + \sqrt2$, sonra onun karekökü, @thm:cns-field gereği. Hayır: $\sqrt\pi$ bu yolla elde edilseydi $\pi = \sqrt\pi \cdot \sqrt\pi$ de elde edilirdi. O zaman $\pi$, tam sayı katsayılı bir polinomun kökü olurdu ve bu @thm:cns-lindemann ile çelişir.
:::

::: answer chk:cns-impossible
1. Ayrıt $3\sqrt[3]{2}$ olur, çünkü $(3\sqrt[3]{2})^3 = 2 \cdot 27$.
2. Evet. Üçte biri $15^\circ$'dir, bu da $30^\circ$'nin yarısıdır ve $30^\circ$ de eşkenar üçgenin açısının yarısıdır.
3. 12 kenarlı ($12 = 4 \cdot 3$), 20 kenarlı ($20 = 4 \cdot 5$) ve 51 kenarlı ($51 = 3 \cdot 17$) çokgenler çizilebilir. 14 kenarlı çokgen çizilemez: $14 = 2 \cdot 7$ ve 7, $2^{2^k} + 1$ biçiminde değildir.
:::

## Alıştırmaların çözümleri

::: solution exr:cns-which-meet
@prop:cns-two-circles ve @exr:cns-touching gereği. (a) $2 < 7 < 8$: iki nokta. (b) $9 > 8$: hiç yok. (c) $1 < 2$: hiç yok, küçük çember büyük çemberin içindedir. (d) $d = 2 = |r - s|$: bir nokta, çemberlerin değdiği nokta. (e) $0 < 0.5 < 8$: iki nokta.
:::

::: solution exr:cns-words
(a) Yanlış. Yarıçapı $r$ olan ve merkezleri $d$ uzaklıkta olan iki çember yalnızca $d \le 2r$ iken kesişir.

(b) Doğru. $r > \frac12 AB$ yarıçapı için Aksiyom 8'in $0 < AB < 2r$ koşulu sağlanır ve @prop:cns-perp-bisector önermesinin ispatı geçerli olur.

(c) Doğru, @prop:cns-angle-bisector gereği.

(d) Yanlış. $90^\circ$ gibi bazı açılar üçe bölünebilir. Her açı için işleyen bir çizim yoktur.

(e) Doğru. $\frac{m}{n}$ kesri iki birim toplamının bölümüdür, bu yüzden @thm:cns-field gereği çizilebilir.

(f) Yanlış. Cetvel ve pergelle $\sqrt[3]{2}$ uzunluğu tam olarak çizilemez. Başka araçlar çizebilir: işaretli bir cetvel ya da Menaikhmos'un eğrileri. Hacmi iki katına yakın bir küp yapmak ise kolaydır.
:::

::: solution exr:cns-steps
(a) Dik kenarları 1 ve 2 olan bir dik üçgenin (uzunluğu 2 olan bir doğru parçasının ucunda dik) hipotenüsü $\sqrt5$'tir. Ya da @prop:cns-root önermesini $a = 5$ ile kullanın.

(b) @prop:cns-root önermesini $a = 6$ ile kullanın.

(c) Birimi dört eşit parçaya bölün (@prop:cns-divide ile ya da iki kez ikiye bölerek) ve üçünü alın.

(d) Birim karenin köşegeni $\sqrt2$'dir. Birimi onun uzantısına taşıyın.

(e) @prop:cns-root önermesi $a = 3$ ile $\sqrt3$'ü verir. @prop:cns-root önermesini bu kez $a = \sqrt3$ ile yeniden kullanmak $\sqrt{\sqrt3} = \sqrt[4]{3}$'ü verir.
:::

::: solution exr:cns-angles
(a) @prop:cns-equilateral önermesindeki eşkenar üçgenin bir açısı. (b) $60^\circ$'yi ikiye bölün (@prop:cns-angle-bisector). (c) $30^\circ$'yi ikiye bölün. (d) Bir dikme çizin (@prop:cns-perpendiculars) ve dik açıyı ikiye bölün. (e) $45^\circ$ ile $30^\circ$'yi @prop:cns-copy-angle ile yan yana koyun ya da bir dikme ile ondan $15^\circ$ uzakta olan bir ışın arasındaki açıyı alın. (f) $45^\circ$'yi ikiye bölün.
:::

::: solution exr:cns-touching
$d = r + s$ olsun ve $X$ bir ortak nokta olsun. $X$, $AB$ doğrusu üzerinde olmasaydı, $ABX$ üçgenindeki üçgen eşitsizliği $d < r + s$ verirdi. Demek ki $X$ doğru üzerindedir. Cetveli bu doğruya, $A$ 0'da ve $B$ de $d$'de olacak biçimde yerleştirin ve $X$'in sayısı $x$ olsun. O zaman $|x| = r$ ve $|x - d| = s$ olur. $x = -r$ olsaydı $s = r + d > d$ olurdu ve bu $d = r + s$ ile çelişirdi. Yani $x = r$ ve gerçekten $|r - d| = d - r = s$ olur. Demek ki tek bir ortak nokta vardır: sayısı $r$ olan nokta. $0 < r < d$ olduğundan bu nokta $A$ ile $B$ arasındadır.

$d = |r - s|$ ise, örneğin $r > s$ iken, aynı akıl yürütme tek bir ortak nokta verir: sayısı $r$ olan nokta. Şimdi $r > d$ olduğundan bu nokta $AB$ ışını üzerinde $B$'nin ötesindedir. Küçük çember büyük çemberin içindedir ve ona orada değer.
:::

::: solution exr:cns-same-side
$D'B = D'C$ ve $AB = AC$ olduğunu biliyoruz. $D' \ne A$ ise @cor:iso-two-points gereği $AD'$ doğrusu $BC$'nin orta dikmesidir. Bu doğru $BC$'nin orta noktası $M$'den geçer ve $AM$ ışını açıyı iki eş açıya ayırır (@cor:cgr-isosceles-half). Yani $AD'$ doğrusu açıortayı içerir. $D' = A$ durumu $AB = BC$ iken, yani $ABC$ eşkenar iken ve açı $60^\circ$ iken olur.
:::

::: solution exr:cns-square
$A$ ve $B$ noktalarında $AB$'ye dikmeler çizin (@prop:cns-perpendiculars (a)). $AB$'nin bir tarafında, birinci dikme üzerinde $D$'yi, ikinci dikme üzerinde $C$'yi $AD = BC = AB$ olacak biçimde işaretleyin. $AD$ ve $BC$ doğrularının ikisi de $AB$'ye diktir, bu yüzden paraleldir (@cor:pll-corresponding-parallel). Demek ki $AD$ ve $BC$ kenarları eşit ve paraleldir, $C$ ve $D$ de $AB$'nin aynı tarafındadır, bu yüzden $ABCD$ bir paralelkenardır (@thm:pgm-tests). Karşılıklı kenarları eşittir, yani dört kenarın hepsi $AB$'ye eşittir. $A$ ve $B$ köşelerindeki açıları dik açıdır ve karşılıklı açılar eşittir (@thm:pgm-properties), yani dördü de dik açıdır. Demek ki $ABCD$ bir karedir.
:::

::: solution exr:cns-hexagon
Merkezi $A_k$ ve yarıçapı $r$ olan çember, birinci çemberi iki noktada keser (Aksiyom 8, $0 < r < 2r$ ile) ve biz $A_{k-1}$ olmayanı alırız. Her $O A_k A_{k+1}$ üçgeninin üç kenarı da $r$'ye eşittir, bu yüzden eşkenardır ve $\angle A_k O A_{k+1} = 60^\circ$ olur. $O$ noktasındaki altı açı $O$ etrafında aynı yönde birbirini izler ve $6 \cdot 60^\circ = 360^\circ$ eder. Demek ki $O A_7$ ışını $O A_1$ ışınıdır ve $A_7 = A_1$ olur. Altı kenarın hepsi $r$'ye eşittir ve altıgenin her açısı $60^\circ + 60^\circ = 120^\circ$'dir, yani iki eşkenar üçgen açısının toplamıdır. Demek ki altıgen düzgündür.
:::

::: solution exr:cns-perp-end
$E$ noktası $DC$ ışını üzerinde $C$'nin ötesindedir ve $CE = CD$ olur. $A$ noktası çapı $DE$ olan çember üzerindedir ve $A \ne D$. Ayrıca $A \ne E$: aksi hâlde $AD$ bir çap olurdu ve orta noktası $C$, $AB$ doğrusu üzerinde yer alırdı. @cor:cir-semicircle (a) gereği $\angle DAE = 90^\circ$ olur, yani $AE$, $AD$ doğrusuna, yani $AB$ doğrusuna diktir.

Çember $AB$ doğrusunu yalnızca $A$'da kesiyorsa, doğru $A$'da bir teğettir. O zaman @thm:cir-tangent-radius (b) gereği $CA \perp AB$ olur ve $AC$ doğrusu zaten aranan dikmedir.
:::

::: solution exr:cns-ssa-count
$F$, $B$'den öbür kola indirilen dikmenin ayağı olsun. $ABF$ üçgeninin açıları $45^\circ$, $45^\circ$, $90^\circ$ ve hipotenüsü 8'dir, bu yüzden $BF = AF = \frac{8}{\sqrt2} = 4\sqrt2 \approx 5.66$ olur (@prop:pyt-special). Merkezi $B$ ve yarıçapı $a$ olan çember, $AF$ doğrusunu $F$'ye $\sqrt{a^2 - 32}$ uzaklıktaki noktalarda keser.

- $a < 4\sqrt2$: üçgen yok.
- $a = 4\sqrt2$: bir üçgen, $C = F$'de dik açılı.
- $4\sqrt2 < a < 8$: iki üçgen, çünkü ancak ve ancak $a^2 - 32 < 32$ ise $AF - \sqrt{a^2 - 32} > 0$ olur.
- $a = 8$: bir üçgen. İkinci nokta $A$'nın kendisidir.
- $a > 8$: bir üçgen. İkinci nokta kolun zıt ışını üzerindedir.
:::

::: solution exr:cns-mean
(a) @prop:cns-root önermesindeki gibi, ama $AH = a$ ve $HB = b$ ile. @thm:pyt-altitude gereği $HC^2 = AH \cdot HB = ab$.

(b) $M$ merkez olsun, yani $MC = \frac{a + b}{2}$. $a \ne b$ ise $H \ne M$ olur ve $MHC$ üçgeni $H$'de dik açılıdır. Hipotenüsü $MC$ en uzun kenarıdır, bu yüzden $\sqrt{ab} = HC < MC = \frac{a + b}{2}$ olur. $a = b$ ise $H = M$ olur ve ikisi eşittir.
:::

::: solution exr:cns-ratio
(a) $AB$'yi @prop:cns-divide ile beş eşit parçaya bölün ve $P = B_2$ alın. O zaman $AP = \frac25 AB$ ve $PB = \frac35 AB$ olur.

(b) Uzunluğu 5 olan bir doğru parçasını yedi eşit parçaya bölün ya da @prop:cns-fourth önermesini $a = 7$, $b = 5$, $c = 1$ ile kullanın.

(c) @prop:cns-fourth önermesini $b$, $a$, $a$ uzunluklarıyla kullanmak $\frac{a \cdot a}{b}$ uzunluğunu verir.
:::

::: solution exr:cns-tangent-numbers
$O T_1 P$ üçgeni $T_1$'de dik açılıdır, bu yüzden $PT_1 = \sqrt{100 - 36} = 8$ cm olur. @thm:cir-equal-tangents (c) gereği $OP$ doğrusu $T_1 T_2$'nin orta dikmesidir. Bu doğru kirişi $H$'de kessin. O zaman $T_1 H$, $O T_1 P$ dik üçgeninin yüksekliğidir ve @thm:pyt-altitude gereği $O T_1^2 = OH \cdot OP$ olur, yani $OH = \frac{36}{10} = 3.6$ cm. Ayrıca $T_1 H^2 = OH \cdot HP = 3.6 \cdot 6.4 = 23.04$, bu yüzden $T_1 H = 4.8$ cm ve kirişin uzunluğu $9.6$ cm'dir.
:::

::: solution exr:cns-no-fraction
(a) $n^3$ ile çarpmak $m^3 - 3mn^2 - n^3 = 0$ verir. Yani $m^3 = n^2(3m + n)$ ve $n$, $m^3$'ü böler. Ayrıca $n^3 = m(m^2 - 3n^2)$ ve $m$, $n^3$'ü böler. $n$'yi bölen bir asal sayı $m^3$'ü böler, yani $m$'yi böler. Kesir sadeleştirilmiş olduğu için bu mümkün değildir. Demek ki $n = 1$ ve aynı biçimde $m$'nin asal çarpanı yoktur, yani $m = \pm 1$. Ama $1 - 3 - 1 = -3$ ve $-1 + 3 - 1 = 1$, bu yüzden ne $1$ ne de $-1$ bir köktür.

(b) $m^3 = 2n^3$ eşitliğinden $n$, $m^3$'ü böler, bu yüzden (a)'daki gibi $n = 1$ olur. O zaman $m^3 = 2$ olur ve küpü 2 olan bir tam sayı yoktur.
:::

::: hint exr:cns-common-tangents
$O_2$ noktası, merkezi $O_1$ ve yarıçapı $r_1 - r_2$ olan çemberin dışındadır, çünkü $O_1 O_2 > r_1 + r_2$. $O_2$'den çizilen bir teğet bu çembere $T'$'de değsin (@thm:cns-tangents). $O_1 T'$ ışını birinci çemberi $T_1$'de keser ve $T' T_1 = r_2$ olur. $T_2$, $O_2 T_2$ doğru parçası $T' T_1$'e eşit ve paralel, aynı yönde olacak biçimde bir nokta olsun. O zaman $T' T_1 T_2 O_2$ bir dikdörtgendir, bu yüzden $T_1 T_2$ doğrusu $O_1 T_1$'e ve $O_2 T_2$'ye diktir ve @thm:cir-tangent-radius (a) gereği iki çembere de değer. $O_2$'den çizilen ikinci teğet bu türden ikinci bir doğru verir.
:::

::: solution exr:cns-wrong-trisection
$ABD$ ve $ACE$ üçgenlerinde $AB = AC$, $\angle B = \angle C$ (@thm:cgr-base-angles) ve $BD = CE$ vardır, bu yüzden KAK eşlik kuralına göre eştirler ve $\angle BAD = \angle EAC$ olur.

$F$, $AD$ ışını üzerinde $D$'nin ötesinde ve $DF = AD$ olan nokta olsun. $ADB$ ve $FDE$ üçgenlerinde $AD = FD$, $DB = DE$ ve $D$'deki ters açılar eşittir. KAK eşlik kuralına göre eştirler, bu yüzden $EF = AB$ ve $\angle DFE = \angle DAB$ olur.

$E$ noktası $B$ ile $C$ arasındadır ve $B$, $C$ merkezi $A$ ve yarıçapı $AB$ olan çember üzerindedir, bu yüzden @lem:cir-inside gereği $AE < AB$ olur. Demek ki $AEF$ üçgeninde $EF = AB$ kenarı $AE$ kenarından uzundur. @thm:iso-larger-side gereği $EF$'nin karşısındaki açı, $AE$'nin karşısındaki açıdan büyüktür: $\angle EAF > \angle AFE$. Burada $\angle EAF = \angle DAE$ ve $\angle AFE = \angle DFE = \angle BAD$. Yani $\angle DAE > \angle BAD$.
:::

::: solution exr:cns-neusis-proof
$x = \angle ODC$ olsun. $DCO$ üçgeninde $CD = CO$ olduğundan taban açıları eşittir: $\angle COD = x$. $C$ noktası $D$ ile $B$ arasında olduğundan $\angle OCB$, $DCO$ üçgeninin bir dış açısıdır. @cor:pll-exterior-angle gereği $\angle OCB = x + x = 2x$ olur. $OCB$ üçgeninde $OC = OB$ olduğundan $\angle OBC = \angle OCB = 2x$ olur. Son olarak, $O$ noktası $D$ ile $A$ arasında olduğundan $\angle AOB$, $DOB$ üçgeninin bir dış açısıdır. Yani $\angle AOB = \angle ODB + \angle OBD = x + 2x = 3x$.
:::

::: hint exr:cns-pentagon
(a) Beşgenin her açısı $108^\circ$'dir (@cor:pll-regular). $ABC$ üçgeni, tepe açısı $108^\circ$ olan bir ikizkenar üçgendir, bu yüzden $\angle BCA = 36^\circ$ ve $\angle ACD = 108^\circ - 36^\circ = 72^\circ$ olur. Aynı biçimde $\angle ADC = 72^\circ$ ve sonra $\angle CAD = 36^\circ$ bulunur.

(b) $CDY$ üçgeninde $C$'de $36^\circ$ ve $D$'de $72^\circ$ vardır, bu yüzden $Y$'de $72^\circ$ olur ve @thm:iso-converse gereği $CY = CD = 1$ olur. $ACY$ üçgeninde $A$'da ve $C$'de $36^\circ$ vardır, bu yüzden $AY = CY = 1$ olur. $ACD$ ve $CDY$ üçgenlerinin açıları aynıdır, bu yüzden AA benzerlik kuralına göre benzerdirler ve $\frac{CD}{AC} = \frac{DY}{CD}$ olur, yani $\frac1d = \frac{d - 1}{1}$.

(c) $d$'yi @ex:cns-golden örneğindeki gibi çizin. Kenarları $d$, $d$, 1 olan $ACD$ üçgenini çizin (@prop:cns-sss-exists). Sonra $B$'yi, $AC$'nin $D$'den uzak tarafında $BA = BC = 1$ olacak biçimde, $E$'yi de $AD$'nin $C$'den uzak tarafında $EA = ED = 1$ olacak biçimde çizin.
:::

::: solution exr:cns-quadrature
(a) Kenarı $\sqrt{ab}$ olan bir karenin alanı $ab$'dir ve $\sqrt{ab}$, @exr:cns-mean alıştırmasında çizilir.

(b) Tabanı $b$ ve yüksekliği $h$ olan bir üçgenin alanı $\frac12 bh$'dir, bu da kenarları $b$ ve $\frac12 h$ olan bir dikdörtgenin alanıdır. Yüksekliği bir dikmeyle çizin, ikiye bölün ve (a)'yı kullanın.

(c) Karenin kenarı, verilen uzunluklardan çarpımlar ve karekökler yoluyla elde edilir. Yarıçapı 1 olan bir daire için kenar $\sqrt\pi$ olurdu ve $\pi$, 1'den bu yolla elde edilmez.
:::

::: solution exr:cns-compass-double
Merkezi $B$ olan ve $A$'dan geçen çemberi çizin. Merkezi $A$ ve yarıçapı $AB$ olan çember onu bir $P_1$ noktasında keser. Merkezi $P_1$ ve yarıçapı $AB$ olan çember onu yine $P_2 \ne A$ noktasında keser ve merkezi $P_2$, yarıçapı $AB$ olan çember onu yine $P_3 \ne P_1$ noktasında keser. @exr:cns-hexagon alıştırmasındaki gibi $B A P_1$, $B P_1 P_2$ ve $B P_2 P_3$ üçgenleri eşkenardır ve $B$'deki $60^\circ$'lik üç açının toplamı $180^\circ$'dir. Demek ki $P_3$, $BA$'nın zıt ışını üzerindedir ve $B P_3 = BA$ olur. Yani $C = P_3$, $AB$ doğrusu üzerinde $B$'nin ötesindedir ve $AC = 2AB$ olur.
:::

::: hint exr:cns-two-lines
Böyle bir çemberin merkezi iki doğrudan da $r$ uzaklıktadır (@prop:cir-line-distance). Bir doğruya uzaklığı $r$ olan noktalar, doğrunun iki tarafında birer tane olmak üzere ona paralel iki doğru oluşturur. Bunları bir dikme ve @prop:cns-parallel ile çizin. Bir doğrunun iki paraleli, öbür doğrunun iki paraleliyle dört noktada kesişir. Bunların her biri, @prop:cir-line-distance (b) gereği iki doğruya da değen, yarıçapı $r$ olan bir çemberin merkezidir. Demek ki dört çember vardır ve merkezleri $O$'daki açıların iki açıortayı üzerindedir.
:::

::: solution exr:cns-prove-axiom
(a) $|x| < r$ eşitsizliği $-2dr < d^2 + r^2 - s^2 < 2dr$ demektir. Sağ yarısı $(d - r)^2 < s^2$, yani $|d - r| < s$ demektir. Sol yarısı $s^2 < (d + r)^2$, yani $s < d + r$ demektir. İkisi de $|r - s| < d < r + s$ koşulundan çıkar: bu $r < s + d$, $d < r + s$ ve $s < r + d$ verir ve ilk ikisi birlikte $|d - r| < s$ eder.

(b) $h$ sayısı (a) gereği pozitiftir. $H \ne A$ ise $AHP$ üçgeni $H$'de dik açılıdır ve $AH = |x|$, $HP = h$ olur, bu yüzden Pisagor bağıntısı gereği $PA^2 = x^2 + h^2 = r^2$ olur. $H = A$ ise $x = 0$ ve $PA = h = r$ olur. Aynı biçimde, $HB = |d - x|$ ile,
$$ PB^2 = (d - x)^2 + h^2 = d^2 - 2dx + r^2 = d^2 - (d^2 + r^2 - s^2) + r^2 = s^2 , $$
olur ve bu $H = B$ iken de geçerlidir. Demek ki $P$ iki çember üzerindedir. $H$'deki dikmenin $AB$'nin her iki tarafında $h$ uzaklıkta birer $P$ noktası vardır, yani her tarafta bir ortak nokta vardır.
:::

::: solution exr:cns-degree
(a) $x = \sqrt2 + \sqrt3$ ise $x^2 = 5 + 2\sqrt6$ olur, bu yüzden $(x^2 - 5)^2 = 24$ ve $x^4 - 10x^2 + 1 = 0$ bulunur.

(b) $x = \sqrt{1 + \sqrt[4]{2}}$ ise $x^2 - 1 = \sqrt[4]{2}$ olur, bu yüzden $(x^2 - 1)^4 = 2$ olur. Açılınca bu, 8. dereceden bir denklemdir.

(c) 4 ve 8 dereceleri, teoremin dediği gibi, 2'nin kuvvetleridir. $\sqrt[3]{2}$ sayısının en küçük dereceli denklemi $x^3 - 2 = 0$'dır ve derecesi 3'tür, bu 2'nin kuvveti değildir, bu yüzden sayı çizilebilir değildir.
:::
