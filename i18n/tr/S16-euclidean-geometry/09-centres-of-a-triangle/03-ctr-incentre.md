---
title: İç teğet çemberin merkezi
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/03-ctr-incentre.md
source_hash: "6440b117"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çiftçinin üçgen biçiminde bir tarlası var ve içine sığacak en büyük yuvarlak havuzu yapmak istiyor. Böyle bir havuzun merkezi üç kenara eşit uzaklıkta olmalıdır. Bölüm 4'teki açıortay teoremine (@thm:iso-angle-bisector) göre, iki kenara eşit uzaklıktaki bir nokta, bu kenarlar arasındaki açının açıortayı üzerindedir. Bu yüzden bir üçgenin üç açıortayının kesişip kesişmediğini soruyoruz (@fig:ctr-incentre). Bölüm 4 bu ispata @ex:iso-incentre-preview ile başladı ve bir adımı açık bıraktı: teoremin (b) kısmındaki, dikme ayaklarına ilişkin koşul.

::: theorem thm:ctr-incentre (Açıortaylar noktadaştır)
$ABC$ üçgeninin üç açısının açıortayları, üçgenin iç bölgesindeki tek bir $I$ noktasında kesişir. $I$ noktasından $BC$, $CA$, $AB$ doğrularına indirilen dikmelerin $X$, $Y$, $Z$ ayakları sırasıyla $BC$, $CA$, $AB$ kenarları üzerindedir ve $IX = IY = IZ$ olur.
:::

::: figure fig:ctr-incentre {fig=s16-ctr-incentre width=0.57}
Açıların kesik çizgiyle gösterilen açıortayları $I$ noktasında kesişir. $I$ noktasından inen dikmelerin $X$, $Y$, $Z$ ayakları kenarlar üzerindedir. Merkezi $I$ olan ve bu ayaklardan geçen çember her kenara tek bir noktada değer.
:::

::: proof
Bir üçgenin dar olmayan en çok bir açısı vardır (@cor:pll-one-obtuse). Köşeleri $\angle A < 90^\circ$ olacak biçimde adlandırırız. Bu bir şey kaybettirmez, çünkü ifade her adlandırma için aynıdır.

$\angle B$ açısının açıortayı, $\angle ABC$ açısının iç bölgesinde bir ışındır, bu yüzden $AC$ kenarını $A$ ile $C$ arasındaki bir $D$ noktasında keser (@lem:ctr-crossbar). Aynı biçimde $\angle C$ açısının açıortayı $AB$ kenarını $A$ ile $B$ arasındaki bir $E$ noktasında keser. @lem:ctr-cevians-cross uyarınca $BD$ ve $CE$ doğru parçaları, $\angle BAC$ açısının iç bölgesinde, $B$ ile $D$ arasında ve $C$ ile $E$ arasında kalan bir $I$ noktasında kesişir.

$I$ noktası $\angle B$ açısının açıortayı üzerindedir ve $I \ne B$. @thm:iso-angle-bisector (a) uyarınca $Z$ ayağı $BA$ ışını üzerindedir, $X$ ayağı $BC$ ışını üzerindedir ve $IZ = IX$. Aynı biçimde $C$ köşesinde $X$ ayağı $CB$ ışını üzerindedir, $Y$ ayağı $CA$ ışını üzerindedir ve $IX = IY$. Demek ki $IY = IZ$.

Şimdi $A$ köşesine bakalım. $I$ noktası $\angle BAC$ açısının iç bölgesindedir ve $\angle BAC < 90^\circ$. @exr:iso-feet-on-arms uyarınca $Z$ ve $Y$ ayakları $AB$ ve $AC$ ışınları üzerindedir ve $A$'dan farklıdır. Bunlar @thm:iso-angle-bisector (b) kısmının koşullarıdır ve $IY = IZ$ olduğundan $I$, $\angle A$ açısının açıortayı üzerindedir.

Son olarak $X$, hem $BC$ ışını hem $CB$ ışını üzerinde olduğu için $BC$ doğru parçası üzerindedir. Aynı biçimde $Y$, $CA$ kenarı üzerinde, $Z$ da $AB$ kenarı üzerindedir. $I$ noktası $B$ ile $D$ arasında olduğundan $BC$ doğrusunun $A$'yı içeren tarafındadır (@lem:prf-ray-one-side). Diğer iki kenar için de aynısı geçerlidir: $I$, üçgenin iç bölgesindedir.
:::

İspattaki adlandırma adımı, Bölüm 4'teki notu (@rem:iso-feet) kullandığımız yerdir. Geniş bir açının iç bölgesindeki bir noktanın dikme ayakları, açının kollarının dışına düşebilir. Bir üçgende üç açıdan ikisi dardır ve ispat (b) kısmını yalnızca dar bir açıda uygular.

::: definition def:ctr-incentre (İç teğet çemberin merkezi ve iç teğet çember)
@thm:ctr-incentre içindeki $I$ noktasına $ABC$ üçgeninde **iç teğet çemberin merkezi** denir. Merkezi $I$ ve yarıçapı $r = IX$ olan çembere üçgenin **iç teğet çember**i denir, $r$ de iç teğet çemberin yarıçapıdır.
:::

İç teğet çember her kenara tek bir noktada değer ve kenarın geri kalanı çemberin dışında kalır. $BC$ kenarını alalım. Onun $X$ noktası çember üzerindedir. $BC$ doğrusunun diğer her $P$ noktası için @thm:iso-shortest uyarınca $IP > IX$ olur, yani $P$ çemberin dışındadır. Demek ki $BC$ doğrusu iç teğet çemberle tek bir noktada kesişir: çembere bir teğettir (@def:cir-tangent). İç teğet çember çiftçinin sorusunu cevaplar: üçgenin içine bundan büyük bir çember sığmaz (@exr:ctr-largest-circle).

## İç teğet çemberin yarıçapı ve alan

İç teğet çemberin merkezi üçgeni $IBC$, $ICA$ ve $IAB$ üçgenlerine ayırır. $X$, $Y$, $Z$ ayakları kenarlar üzerinde olduğundan bu üçgenlerin her birinin, $ABC$ üçgeninin bir kenarına ait yüksekliği $r$'dir. $a = BC$, $b = CA$ ve $c = AB$ yazalım. $ABC$ üçgeninin alanı üç alanın toplamıdır (S7; Bölüm 10 bunu alan aksiyomlarından ispatlar), dolayısıyla
$$ \operatorname{area}(ABC) = \tfrac{1}{2} a r + \tfrac{1}{2} b r + \tfrac{1}{2} c r = \tfrac{1}{2} (a + b + c)\, r . $$
Yarı çevre $s = \tfrac{1}{2}(a + b + c)$ ile bu, $\operatorname{area}(ABC) = r s$ olarak yazılır.

::: example ex:ctr-inradius (Bir dik üçgenin iç teğet çemberinin yarıçapı)
Kenarları 3, 4 ve 5 cm olan üçgenin dik açısı 3 ve 4 kenarları arasındadır, bu yüzden alanı $\tfrac{1}{2} \cdot 3 \cdot 4 = 6\ \text{cm}^2$'dir. Yarı çevresi $s = 6$ cm'dir, dolayısıyla $r = 6 / 6 = 1$ cm olur. İç teğet çemberin çapı 2 cm'dir.
:::

::: example ex:ctr-angle-bic (İç teğet çemberin merkezindeki açı)
$ABC$ üçgeninde $\angle A = 50^\circ$ olsun. $IBC$ üçgeninde $B$ ve $C$ köşelerindeki açılar $\tfrac{1}{2} \angle B$ ve $\tfrac{1}{2} \angle C$'dir, bu yüzden
$$ \angle BIC = 180^\circ - \tfrac{1}{2} (\angle B + \angle C) = 180^\circ - \tfrac{1}{2} (180^\circ - 50^\circ) = 115^\circ . $$
Her üçgen için aynı adımlar $\angle BIC = 90^\circ + \tfrac{1}{2} \angle A$ sonucunu verir.
:::

::: check chk:ctr-incentre
1. Bir üçgenin alanı $30\ \text{cm}^2$ ve çevresi 30 cm. İç teğet çemberinin yarıçapını bulun.
2. @thm:ctr-incentre ispatında $A$ köşesini neden $\angle A < 90^\circ$ olacak biçimde seçiyoruz?
3. $\angle A = 80^\circ$ ise $\angle BIC$ açısını bulun.
4. Bir üçgenin iç teğet çemberi ve çevrel çemberi: hangisi köşelerden geçer, hangisi kenarlara değer?
:::
