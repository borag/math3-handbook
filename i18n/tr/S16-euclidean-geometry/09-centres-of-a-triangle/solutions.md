---
title: Çözümler
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/solutions.md
source_hash: "cfd9837c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ctr-concurrent
1. Doğrular noktadaşsa bir nokta, değilse her doğru çifti için bir tane olmak üzere üç nokta.
2. Bir çizim, noktayı yalnızca bir kurşun kalem çizgisinin kalınlığı kadar bir duyarlıkla ve yalnızca çizilen üçgen için gösterir. Doğrular bir noktayı 1 mm'den az bir farkla ıskalayabilir (@pit:ctr-drawing).
3. $D$, $A$ ile $C$ arasındadır ve $E$, $A$ ile $B$ arasındadır, bu yüzden @lem:ctr-cevians-cross uygulanır.
4. Aksiyom 3'ten, bir doğrunun iki tarafı (@def:prf-axiom-plane).
:::

::: answer chk:ctr-circumcentre
1. Hipotenüs $\sqrt{25 + 144} = 13$ cm'dir ve @prop:ctr-right-triangle gereği çevrel çemberin yarıçapı 6.5 cm'dir.
2. @prop:cir-three-points, $AB$'nin $m$ orta dikmesi ile $BC$'nin $n$ orta dikmesinin kesiştiği adım için.
3. $m$ ile $n$'nin kesişme noktası $O$'nun üçüncü orta dikme üzerinde olduğunu gösteririz. O zaman üçüncü orta dikme $O$'dan geçer ve bu yüzden $m$ ile $n$'yi orada keser.
4. $PA = PC$, çünkü ikisi de yarıçaptır. @thm:iso-perp-bisector gereği $P$, $AC$'nin orta dikmesi üzerindedir.
:::

::: answer chk:ctr-incentre
1. $s = 15$ cm, bu yüzden $r = 30 / 15 = 2$ cm.
2. @thm:iso-angle-bisector (b) maddesini $A$'da kullanmak için $AB$ ve $AC$ doğruları üzerindeki dikme ayakları kolların üzerinde olmalıdır. $90^\circ$'den küçük bir açı için bu, @exr:iso-feet-on-arms ile sağlanır. Geniş bir açı için sağlanmayabilir (@rem:iso-feet).
3. $\angle BIC = 90^\circ + 40^\circ = 130^\circ$.
4. Çevrel çember köşelerden geçer. İç teğet çember kenarlara teğettir.
:::

::: answer chk:ctr-centroid
1. $CG = 6$ cm ve $GF = 3$ cm.
2. $ABC$ üçgeninde orta taban teoremi (@thm:pgm-midpoint).
3. $E$, $A$ ile $C$ arasındadır ve $F$, $A$ ile $B$ arasındadır, bu yüzden @lem:ctr-cevians-cross uygulanır.
4. $\left(\tfrac{1 + 5 + 3}{3}, \tfrac{2 + 2 + 8}{3}\right) = (3, 4)$.
:::

::: answer chk:ctr-orthocentre
1. $B$'de: $BA$ ve $BC$ dik kenarları yüksekliklerden ikisidir ve $B$'de kesişirler.
2. $ABA'C$ paralelkenarının karşılıklı kenarları eşittir (@thm:pgm-properties).
3. Eşit uzaklıklar gibi hiçbir özellik bir yüksekliğin noktalarını tanımlamaz, bu yüzden bir noktanın üçüncü yükseklik üzerinde olduğunu bu yolla kontrol edemeyiz.
4. $D$, $BC$'nin orta noktası olsun. O zaman $AD \perp BC$ ve $AD = \sqrt{25 - 9} = 4$ cm'dir. Ağırlık merkezi $AD$ üzerindedir ve $GD = \tfrac{1}{3} AD = \tfrac{4}{3}$ cm'dir; bu, onun $BC$'ye uzaklığıdır.
:::

::: answer chk:ctr-euler-line
1. $GH = 6$ cm ve $OH = 9$ cm.
2. Benzer üçgenler için KAK kuralı (@thm:smr-sas). $GA$ ve $GH'$ kenarları, $GD$ ve $GO$ kenarlarının iki katıdır.
3. $O$, $AD$ doğrusu üzerindeyse $GAH'$ ve $GDO$ üçgenleri yoktur: köşeleri doğrusaldır.
4. Bunlar tek bir noktadır (@ex:ctr-isosceles-centres).
:::

## Alıştırmalar

::: solution exr:ctr-match
(a) Çevrel çemberin merkezi, kenarların orta dikmelerinin kesiştiği nokta. (b) İç teğet çemberin merkezi, açıortayların kesiştiği nokta. (c) Ağırlık merkezi, kenarortayların kesiştiği nokta. (d) Diklik merkezi, yüksekliklerin kesiştiği nokta.
:::

::: solution exr:ctr-right-numbers
(a) $AB = \sqrt{81 + 144} = 15$ cm ve @prop:ctr-right-triangle gereği $R = 7.5$ cm.

(b) $C$ köşesinde, @sec:ctr-orthocentre kısmındaki gibi.

(c) $C$'den inen kenarortay, $AB$'nin $M$ orta noktasına gider ve $CM = MA = 7.5$ cm'dir. Bu yüzden $CG = \tfrac{2}{3} \cdot 7.5 = 5$ cm.

(d) Alan $\tfrac{1}{2} \cdot 9 \cdot 12 = 54\ \text{cm}^2$ ve $s = 18$ cm'dir, bu yüzden $r = 3$ cm.
:::

::: solution exr:ctr-median-lengths
(a) $GD = 5$ cm ve $AD = 15$ cm. (b) $BG = 5$ cm, bu yüzden $BE = 7.5$ cm. (c) $CG = \tfrac{2}{3} \cdot 13.5 = 9$ cm.
:::

::: solution exr:ctr-inradius-numbers
(a) $25 + 144 = 169$ olduğundan üçgenin bir dik açısı vardır. Alanı $\tfrac{1}{2} \cdot 5 \cdot 12 = 30\ \text{cm}^2$ ve $s = 15$ cm'dir, bu yüzden $r = 2$ cm.

(b) $s = 21$ cm, bu yüzden $r = 84 / 21 = 4$ cm.

(c) $s = 9$ cm, bu yüzden $r = 9\sqrt{3} / 9 = \sqrt{3} \approx 1.73$ cm.
:::

::: solution exr:ctr-draw
Dikkatli bir çizim $OG \approx 0.7$ cm ve $GH \approx 1.4$ cm verir, bu yüzden $GH : OG \approx 2$. Tam değerler $OG \approx 0.715$ cm ve $GH \approx 1.430$ cm'dir. $8^2 < 6^2 + 7^2$ olduğundan üçgen dar açılıdır, bu yüzden üç nokta da onun içindedir.
:::

::: solution exr:ctr-folds
(a) Kat izi $AB$'nin orta dikmesidir: katlama $A$'yı $B$'nin üzerine getirir, bu yüzden kat izinin her noktası $A$'ya ve $B$'ye eşit uzaklıktadır. Üç kat izi çevrel çemberin merkezinde kesişir.

(b) Kat izi $\angle A$'nın açıortayıdır, çünkü katlama bir kolu öbürünün üzerine getirir. Üç kat izi iç teğet çemberin merkezinde kesişir.

(c) Önce her kenarın orta noktasını, bir ucunu öbür ucunun üzerine katlayarak bulun. Sonra her köşeden ve karşısındaki kenarın orta noktasından geçen bir doğru boyunca katlayın. Üç kat izi ağırlık merkezinde kesişir.
:::

::: solution exr:ctr-euler-coordinates
(a) $G = \left(\tfrac{0 + 8 + 2}{3}, \tfrac{0 + 0 + 6}{3}\right) = \left(\tfrac{10}{3}, 2\right)$.

(b) $AB$'nin orta dikmesi $x = 4$ doğrusudur. $AC$'nin orta noktası $(1, 3)$'tür ve $AC$'nin eğimi 3'tür, bu yüzden orta dikmesi $y - 3 = -\tfrac{1}{3}(x - 1)$ doğrusudur. $x = 4$ için bu $y = 2$ verir, bu yüzden $O = (4, 2)$.

(c) $C$'den inen yükseklik $x = 2$ doğrusudur. $BC$ kenarının eğimi $\tfrac{6 - 0}{2 - 8} = -1$'dir, bu yüzden $A$'dan inen yüksekliğin eğimi 1'dir ve $y = x$ doğrusudur. Böylece $H = (2, 2)$.

(d) Üç nokta $y = 2$ doğrusu üzerindedir. $GH = \tfrac{10}{3} - 2 = \tfrac{4}{3}$ ve $OG = 4 - \tfrac{10}{3} = \tfrac{2}{3}$, bu yüzden $GH = 2\,OG$ ve $G$, $H$ ile $O$ arasındadır.
:::

::: solution exr:ctr-collinear
$A \ne C$ olduğundan $AB$ ve $BC$'nin orta noktaları farklı noktalardır. $AB$ ve $BC$'nin orta dikmelerinin ikisi de $\ell$'ye diktir ve $\ell$'nin farklı noktalarından geçerler, bu yüzden farklı doğrulardır. @cor:pll-corresponding-parallel gereği paraleldirler, bu yüzden ortak noktaları yoktur. $A$, $B$, $C$'den geçen bir çemberin merkezi üç noktaya eşit uzaklıkta olurdu, bu yüzden @thm:iso-perp-bisector gereği iki orta dikmenin ikisi üzerinde de bulunurdu. Dolayısıyla böyle bir çember yoktur.
:::

::: solution exr:ctr-right-converse
$OA = OC$, bu yüzden taban açıları teoremi (@thm:cgr-base-angles) gereği $\angle OCA = \angle OAC = \angle A$. Aynı şekilde $\angle OCB = \angle B$. $O$ noktası $A$ ile $B$ arasındadır, bu yüzden $\angle ACB$'nin iç bölgesindedir ve Aksiyom 4 ile $\angle C = \angle OCA + \angle OCB = \angle A + \angle B$. İç açılar toplamıyla $180^\circ = \angle A + \angle B + \angle C = 2 \angle C$, bu yüzden $\angle C = 90^\circ$.
:::

::: solution exr:ctr-six-triangles
$GBD$ ve $GDC$ üçgenlerinin $BC$ doğrusu üzerinde eşit tabanları $BD = DC$ ve aynı yükseklikleri vardır; yükseklik, $G$'nin $BC$'ye uzaklığıdır. Bu yüzden alanları eşittir; her birine $x$ diyelim. Aynı gerekçe $E$'de alanı $y$ olan iki üçgen ve $F$'de alanı $z$ olan iki üçgen verir. $ABD$ ve $ADC$ üçgenlerinin de eşit tabanları ve aynı yüksekliği vardır, bu yüzden $\operatorname{A}(ABD) = \operatorname{A}(ADC)$, yani $2z + x = 2y + x$ ve $y = z$. Aynı şekilde $BE$ ve $CF$ kenarortayları $x = z$ ve $x = y$ verir. Böylece altı alanın hepsi eşittir ve her biri $ABC$'nin alanının altıda biridir.
:::

::: solution exr:ctr-median-strips
$ABD$ üçgeninde $PR$ doğru parçası $BD$'ye paraleldir. @cor:smr-intercept-third gereği $PR / BD = AR / AD$. $ADC$ üçgeninde $RQ$ doğru parçası $DC$'ye paraleldir, bu yüzden $RQ / DC = AR / AD$. $BD = DC$ olduğundan $PR = RQ$ bulunur.
:::

::: solution exr:ctr-centroid-mean
$BC$'nin orta noktası $D = \left(\tfrac{1}{2}(x_2 + x_3), \tfrac{1}{2}(y_2 + y_3)\right)$'dir. $A$'dan $D$'ye giden yolun üçte ikisindeki noktanın birinci koordinatı
$$ x_1 + \tfrac{2}{3} \left(\tfrac{1}{2}(x_2 + x_3) - x_1\right) = \tfrac{1}{3} x_1 + \tfrac{1}{3}(x_2 + x_3) , $$
olur; ikinci koordinat da aynı biçimde bulunur.
:::

::: solution exr:ctr-obtuse-h
$P$ noktası $C$ değildir: aksi hâlde $\angle ACB = 90^\circ$ olurdu. $P$'nin $CB$ ışını üzerinde olduğunu varsayalım. O zaman $\angle ACP = \angle ACB$ geniş açıdır ve $ACP$ üçgeninin $P$'de bir dik açısı, $C$'de bir geniş açısı vardır. Bu, @cor:pll-one-obtuse gereği imkânsızdır. Bu yüzden $P$, $CB$'nin zıt ışını üzerindedir.
:::

::: solution exr:ctr-incentre-euler
@ex:ctr-isosceles-centres ile dört merkez de $AD$ doğrusu üzerindedir; burada $D$, $BC$'nin orta noktasıdır. Üçgen eşkenar değildir, bu yüzden @thm:ctr-euler-line gereği $O \ne G$ ve Euler doğrusu $OG$ doğrusudur, yani $AD$'dir. Böylece $I$ onun üzerindedir.
:::

::: solution exr:ctr-student-gap
\(b) maddesi, $I$'nın $AB$ ve $AC$ doğruları üzerindeki dikme ayaklarının $AB$ ve $AC$ ışınları üzerinde olmasını ve $A$'dan farklı olmasını ister. Geniş bir açı için bu sağlanmayabilir. @rem:iso-feet, iç bölgede bir kola yakın olan ve diğer doğru üzerindeki dikme ayağı zıt ışına düşen bir noktayı anlatır; böyle bir nokta iki doğruya eşit uzaklıkta değildir; yalnızca (b) maddesinin ispatı bu durumu kapsamaz. Metin köşeleri $\angle A$ dar açı olacak biçimde adlandırır ve (b) maddesini yalnızca o köşede kullanır. Öbür iki köşede böyle bir koşulu olmayan (a) maddesini kullanır.
:::

::: solution exr:ctr-circumcentre-position
$\angle AOB$, $OAB$ üçgeninin bir açısıdır, bu yüzden $\angle AOB < 180^\circ$. $C$ ve $O$ noktaları $AB$ doğrusu üzerinde değildir, bu yüzden ya aynı tarafta ya da farklı taraflardadır. Aynı taraftaysalar @thm:cir-inscribed (a) gereği $\angle C = \tfrac{1}{2} \angle AOB < 90^\circ$. Zıt taraflardaysalar @thm:cir-inscribed (b) gereği $\angle C = 180^\circ - \tfrac{1}{2} \angle AOB > 90^\circ$. Bu yüzden $\angle C < 90^\circ$ ikinci durumu, $\angle C > 90^\circ$ birinci durumu dışlar.

Şimdi üçgen dar açılı olsun. $O$, $AB$ doğrusu üzerinde olsaydı hem $AB$ üzerinde hem $AB$'nin orta dikmesi üzerinde olurdu, yani $AB$'nin orta noktası olurdu. O zaman $AB$ çevrel çemberin çapı olurdu ve @cor:cir-semicircle (a) gereği $\angle C = 90^\circ$ olurdu; bu yanlıştır. Bu yüzden $O$, $AB$ doğrusu üzerinde değildir ve ilk paragraftan $O$, $AB$'ye göre $C$ ile aynı taraftadır. Aynı şekilde $O$, $BC$'ye göre $A$ ile ve $CA$'ya göre $B$ ile aynı taraftadır. Böylece $O$ üçgenin içindedir.
:::

::: solution exr:ctr-centroid-parallelogram
$ABC$ üçgeninde orta taban teoremiyle $FE \parallel BC$ ve $FE = \tfrac{1}{2} BC$. $GBC$ üçgeninde $PQ \parallel BC$ ve $PQ = \tfrac{1}{2} BC$. Bu yüzden $FE = PQ$ ve @cor:pll-transitive gereği $FE \parallel PQ$. @thm:pgm-tests (d) gereği $FPQE$ bir paralelkenardır. Köşegenleri $PE$ ve $FQ$, $BE$ ve $CF$ doğruları üzerindedir, bu yüzden $G$'de kesişirler ve birbirini ortalar (@thm:pgm-properties). Böylece $GE = GP = PB$ ve $BG = 2\,GE$. Aynı şekilde $CG = 2\,GF$.
:::

::: solution exr:ctr-orthocentre-swap
Üçgen dar açılıdır, bu yüzden $H$ onun içindedir ve bir kenar üzerinde değildir. $HBC$ üçgeninde $H$'den inen yükseklik, $H$'den geçen ve $BC$'ye dik olan doğrudur; bu $AH$ doğrusudur ve $A$'dan geçer. $B$'den inen yükseklik $HC$'ye diktir. $HC$ doğrusu $ABC$'nin $C$'den inen yüksekliğidir, bu yüzden $AB$'ye diktir ve $B$'den geçip $HC$'ye dik olan doğru $BA$ doğrusudur. O da $A$'dan geçer. Aynı şekilde $C$'den inen yükseklik $CA$ doğrusudur. Böylece $A$, $HBC$'nin diklik merkezidir. Aynı şekilde $B$, $HCA$'nın ve $C$, $HAB$'nin diklik merkezidir.
:::

::: solution exr:ctr-equal-centres
$D$, $BC$'nin orta noktası olsun. Her durumda $AB = AC$ olduğunu gösteririz. Aynı gerekçe öbür köşelerde $BA = BC$ verir, bu yüzden üçgen eşkenardır.

(a) $AG$ doğrusu $AD$ kenarortay doğrusudur ve $AH$ doğrusu $A$'dan inen yüksekliktir. $G = H$ ise bunlar aynı doğrudur, bu yüzden $AD \perp BC$. $ADB$ ve $ADC$ üçgenleri KAK eşlik kuralıyla eştir ve $AB = AC$.

(b) $O = H$ ve $O \ne D$ ise $OD$ doğrusu hem $BC$'nin orta dikmesidir hem de $O$'dan geçip $BC$'ye dik olan doğrudur, yani $A$'dan inen yüksekliktir. Böylece $A$, $BC$'nin orta dikmesi üzerindedir ve $AB = AC$. $O = D$ ise $A$'daki açı dik açıdır (@exr:ctr-right-converse), bu yüzden $H = A \ne D = O$, bu da yanlıştır.

(c) $I = G$ ise $\angle A$'nın açıortayı $G$'den geçer, bu yüzden $BC$'yi $D$'de keser. Bölüm 6'daki açıortay teoremiyle (@thm:smr-angle-bisector) $AB / AC = BD / DC = 1$.
:::

::: solution exr:ctr-tangent-lengths
(a) $AYI$ ve $AZI$ üçgenlerinin $Y$ ve $Z$'de dik açıları, ortak hipotenüsleri $AI$ ve $IY = IZ$ vardır. @thm:iso-rhs gereğince eştirler, bu yüzden $AY = AZ$. Öbür iki eşitlik aynı biçimde gelir.

(b) $x = AY = AZ$, $y = BZ = BX$ ve $z = CX = CY$ olsun. $X$, $Y$, $Z$ noktaları kenarlar üzerindedir, bu yüzden $x + y = c$, $y + z = a$ ve $z + x = b$. Toplayınca $x + y + z = s$ bulunur, bu yüzden $x = s - a$, $y = s - b$ ve $z = s - c$. Böylece $BX = s - b$ ve $CX = s - c$.

(c) $a = 5$, $b = 12$, $c = 13$ ve $s = 15$ ile: $AY = AZ = 10$, $BZ = BX = 3$ ve $CX = CY = 2$. Her kenar kendi iki parçasının toplamıdır: $5 = 3 + 2$, $12 = 10 + 2$, $13 = 10 + 3$.
:::

::: solution exr:ctr-largest-circle
$P$ noktası üçgeni $PBC$, $PCA$ ve $PAB$ üçgenlerine ayırır; bunların $a$, $b$, $c$ tabanlarına ait yükseklikleri $d_a$, $d_b$, $d_c$'dir. Alanları toplamak $\operatorname{A}(ABC) = \tfrac{1}{2}(a\, d_a + b\, d_b + c\, d_c)$ verir. Çember üçgenin içindeyse $d_a \ge \rho$'dur. Aksi hâlde $P$'nin $BC$ üzerindeki dikme ayağı çemberin içinde kalır. O zaman çemberin, $P$'den bu dikme ayağından geçen ışın üzerindeki noktası $BC$ doğrusunun ötesinde, üçgenin dışında olur. Aynı şekilde $d_b \ge \rho$ ve $d_c \ge \rho$. Böylece $2 \operatorname{A}(ABC) \ge \rho\,(a + b + c) = 2 \rho s$. $\operatorname{A}(ABC) = r s$ olduğundan $\rho \le r$ bulunur.
:::

::: hint exr:ctr-nine-point
\(a) maddesinde $FL$, $AH$'ye paraleldir ve $AH$, $BC$'ye diktir. (e) maddesinde $AK = \tfrac{1}{2} AH = OD$.
:::

::: solution exr:ctr-nine-point
(a) $ABC$ ve $HBC$ üçgenlerinde orta taban teoremiyle $FE$ ve $LM$ doğruları $BC$'ye paraleldir, bu yüzden $FE \parallel LM$. $ABH$ ve $CAH$ üçgenlerinde $FL$ ve $EM$ doğruları $AH$'ye paraleldir, bu yüzden $FL \parallel EM$. Böylece $FEML$ bir paralelkenardır. $AH$ doğrusu $BC$'ye diktir, bu yüzden @cor:pll-perp-to-parallel gereği $FL$ ve $EM$'nin her biri $FE$ ve $LM$'nin her birine diktir. Dört açı da dik açıdır ve $FEML$ bir dikdörtgendir.

(b) $ABC$ ve $AHC$ üçgenlerinde $FD$ ve $KM$ doğruları $AC$'ye paraleldir. $ABH$ ve $CBH$ üçgenlerinde $FK$ ve $DM$ doğruları, $AC$'ye dik olan $BH$'ye paraleldir. (a)'daki gibi $DFKM$ bir dikdörtgendir.

(c) Bir dikdörtgenin köşegenleri eşittir ve birbirini ortalar, bu yüzden dört köşe de $FM$'nin $N$ orta noktasına $\tfrac{1}{2} FM$ uzaklıktadır. İki dikdörtgenin de köşegeni $FM$'dir, bu yüzden altı nokta da merkezi $N$ ve yarıçapı $\tfrac{1}{2} FM$ olan çember üzerindedir. İkinci dikdörtgenin öbür köşegeni $DK$'nin de orta noktası $N$'dir, bu yüzden $DK$ bir çaptır.

(d) $P$, $D$ ya da $K$ ise (c) ile çember üzerindedir. Aksi hâlde $P$, $BC$'ye dik olan $AH$ doğrusu üzerindedir, bu yüzden $KPD$ üçgeninin $P$'de bir dik açısı vardır. @prop:ctr-right-triangle gereği hipotenüsü $DK$'nin orta noktası $N$ için $NP = ND$'dir. Böylece $P$ çember üzerindedir.

(e) $AK = \tfrac{1}{2} AH = OD$ ve $AK \parallel OD$. @thm:ctr-euler-line ispatında $H$ ve $O$, $AD$ doğrusunun farklı taraflarındadır ve $K$, $H$'nin tarafındadır. Böylece $AKDO$, bir çift karşılıklı kenarı eşit ve paralel olan dışbükey bir dörtgendir ve @thm:pgm-tests (d) gereği paralelkenardır. Bu yüzden $KD = AO = R$ ve yarıçap $\tfrac{1}{2} KD = \tfrac{1}{2} R$'dir. Aynı şekilde $KH = OD$ ve $KH \parallel OD$, bu yüzden $KHDO$ bir paralelkenardır. Köşegenleri $KD$ ve $HO$ birbirini ortalar, bu yüzden $KD$'nin orta noktası $N$, $OH$'nin de orta noktasıdır.
:::
