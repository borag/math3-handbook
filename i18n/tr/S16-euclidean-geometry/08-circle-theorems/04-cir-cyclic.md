---
title: Kirişler dörtgenleri
source: content/S16-euclidean-geometry/08-circle-theorems/04-cir-cyclic.md
source_hash: "573df91b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:cir-three-points gereğince her üçgenin üç köşesi bir çember üzerindedir. Dört nokta için bu her zaman doğru değildir: üçünden geçen çember dördüncü noktadan geçmeyebilir. Dört köşesi de aynı çember üzerinde olan bir dörtgenin özel bir özelliği vardır.

::: definition def:cir-cyclic (Kirişler dörtgeni)
Dört köşesi bir çember üzerinde bulunan dışbükey dörtgene **kirişler dörtgeni** denir.
:::

::: theorem thm:cir-cyclic (Kirişler dörtgeninin karşılıklı açıları)
$ABCD$ kirişler dörtgeninde karşılıklı açıların toplamı $180^\circ$'dir:
$$\angle A + \angle C = 180^\circ \quad \text{ve} \quad \angle B + \angle D = 180^\circ.$$
:::

@fig:cir-cyclic (a) içinde $A$ ve $C$ köşelerindeki açılarıyla bir kirişler dörtgeni görülüyor.

::: figure fig:cir-cyclic {fig=s16-cir-cyclic width=0.85}
(a) $ABCD$ kirişler dörtgeni: $\angle A + \angle C = 180^\circ$. (b) Karşıtının ispatı. $A$, $B$ ve $D$'den geçen çember $AC$ doğrusunu $C'$ noktasında yeniden keser ve $C$ çemberin dışındadır. O zaman $\angle BC'D > \angle BCD$ olur.
:::

::: proof
Dörtgen dışbükeydir, bu yüzden @lem:pgm-diagonals gereğince $A$ ve $C$ köşeleri $BD$ doğrusunun farklı taraflarındadır. $O$ merkezi $BD$ doğrusu üzerindeyse $BD$ bir çaptır ve @cor:cir-semicircle gereğince $\angle A = \angle C = 90^\circ$ olur. Değilse $O$, iki köşeden birinin tarafındadır. Köşeleri, bu taraf $C$'nin tarafı olacak biçimde adlandırın. @thm:cir-inscribed gereğince $\angle C = \angle BCD = \tfrac{1}{2}\angle BOD$ ve $\angle A = \angle BAD = 180^\circ - \tfrac{1}{2}\angle BOD$ olur. Böylece $\angle A + \angle C = 180^\circ$ bulunur. Dışbükey bir dörtgenin dört açısının toplamı $360^\circ$'dir (@thm:pll-polygon-sum), bu yüzden $\angle B + \angle D = 180^\circ$ da doğrudur.
:::

İspat, $A$ ve $C$ hakkında yalnızca şunu kullandı: bunlar çemberin, $BD$ doğrusunun farklı taraflarında kalan iki noktasıdır. Bu yüzden çemberin, $BD$ doğrusunun farklı taraflarında kalan herhangi iki $A$ ve $C$ noktası için $\angle BAD + \angle BCD = 180^\circ$ olur. Teoremin başka bir biçimi şudur: kirişler dörtgeninin bir dış açısı, karşı köşedeki iç açıya eşittir. Gerçekten, $A$ köşesindeki dış açı $180^\circ - \angle A$'dır ve bu $\angle C$'ye eşittir.

Karşıtı, dört noktanın bir çember üzerinde olduğunu denetleyen bir koşuldur.

::: theorem thm:cir-cyclic-converse (Kirişler dörtgeni koşulu)
$ABCD$ dışbükey dörtgeninde $\angle A + \angle C = 180^\circ$ ise dörtgen bir kirişler dörtgenidir.
:::

::: proof
$A$, $B$ ve $D$'den geçen çemberin (@prop:cir-three-points) merkezi $O$ olsun. $C$'nin bu çember üzerinde olduğunu göstereceğiz. @lem:pgm-diagonals gereğince köşegenler, $A$ ile $C$ arasında ve $B$ ile $D$ arasında kalan bir $M$ noktasında kesişir. @lem:cir-inside gereğince $M$ çemberin içindedir. Bu yüzden $AC$ doğrusu bir kesendir (@prop:cir-line-distance) ve çemberi $A$'da ve ikinci bir $C'$ noktasında keser. $M$, $A$ ile $C'$ arasındadır. $C$ ve $C'$ noktalarının ikisi de $M$'den çıkan ve $MA$ ışınının zıttı olan ışın üzerindedir, bu yüzden @lem:prf-ray-one-side gereğince ikisi de $BD$ doğrusunun $A$'ya zıt tarafındadır.

$A$ ve $C'$ noktaları çember üzerindedir ve $BD$ doğrusunun farklı taraflarındadır. Bu yüzden @thm:cir-cyclic ispatındaki gibi $\angle BC'D = 180^\circ - \angle A = \angle BCD$ olur.

$C \ne C'$ olduğunu varsayalım. İki nokta da $M$'den çıkan aynı ışın üzerindedir, bu yüzden biri $M$ ile öbürünün arasındadır. @fig:cir-cyclic (b) içindeki gibi $C'$, $M$ ile $C$ arasında olsun. $\angle BC'M$ açısı $BC'C$ üçgeninin bir dış açısıdır. Bu yüzden @thm:pll-exterior-inequality gereğince komşu olmayan $\angle BCC'$ iç açısından büyüktür. Aynı biçimde $\angle DC'M > \angle DCC'$ olur. $M$ noktası $B$ ile $D$ arasındadır, bu yüzden hem $\angle BC'D$ hem de $\angle BCD$ açısının içindedir. Toplarsak şunu buluruz:
$$\angle BC'D = \angle BC'M + \angle MC'D > \angle BCM + \angle MCD = \angle BCD.$$
Bu, $\angle BC'D = \angle BCD$ ile çelişir. $C$, $M$ ile $C'$ arasındaysa $C$ ile $C'$ yer değiştirildiğinde aynı gerekçe $\angle BCD > \angle BC'D$ verir ve bu da bir çelişkidir. Demek ki $C = C'$ olur ve $C$ çember üzerindedir.
:::

::: example ex:cir-rectangle-cyclic (Hangi dörtgenler kirişler dörtgenidir)
Bir dikdörtgende $\angle A + \angle C = 90^\circ + 90^\circ = 180^\circ$ olur, bu yüzden @thm:cir-cyclic-converse gereğince kirişler dörtgenidir. Çemberinin merkezi köşegenlerin kesişme noktasıdır. Kare olmayan bir eşkenar dörtgende $\angle A = \angle C \ne 90^\circ$ olduğundan $\angle A + \angle C \ne 180^\circ$ olur ve @thm:cir-cyclic gereğince kirişler dörtgeni değildir. Bir paralelkenar yalnızca dikdörtgense kirişler dörtgenidir (@exr:cir-parallelogram).
:::

## Teğet-kiriş açı

Çemberin bir $B$ noktası sabit bir $A$ noktasına doğru hareket etsin. $AB$ doğrusu döner ve $A$ noktasındaki teğete gitgide yaklaşır. Bu yüzden, $A$ noktasındaki teğet ile $AB$ kirişi arasındaki açının, $AB$ üzerindeki bir çevre açı gibi davrandığını tahmin edebiliriz. Tahmin doğrudur.

::: theorem thm:cir-tangent-chord (Teğet ile kiriş arasındaki açı)
$AB$ bir çemberin kirişi olsun, $T$ de $A$ noktasındaki teğetin $A$'dan farklı bir noktası olsun. $C$ de çemberin, $AB$ doğrusunun $T$'ye zıt tarafında kalan bir noktası olsun. O zaman $\angle TAB = \angle ACB$ olur.
:::

@fig:cir-tangent-chord eşit olan iki açıyı gösteriyor.

::: figure fig:cir-tangent-chord {fig=s16-cir-tangent-chord width=0.5}
$A$ noktasındaki teğet ve $AB$ kirişi $\angle TAB$ açısını yapar. Bu açı, $AB$'nin öbür tarafındaki $\angle ACB$ çevre açısına eşittir. İkisi de $90^\circ - z$'dir. Burada $z$, $OAB$ ikizkenar üçgeninin bir taban açısıdır.
:::

::: proof
@thm:cir-tangent-radius gereğince $\angle TAO = 90^\circ$ olur. @rem:cir-one-side gereğince $B$ ve $O$ teğetin aynı tarafındadır.

$AB$ bir çapsa $\angle TAB = 90^\circ$ olur ve @cor:cir-semicircle gereğince $\angle ACB = 90^\circ$ olur.

Değilse $OAB$ üçgeni ikizkenardır. Taban açısı $z$ olsun, yani $\angle OAB = z$ ve $\angle AOB = 180^\circ - 2z$ olur.

@fig:cir-tangent-chord içindeki gibi $O$ noktasının, $AB$ doğrusunun $C$'nin bulunduğu tarafında olduğunu varsayalım. $AB$ ve $AO$ ışınları teğetin aynı tarafındadır, bu yüzden biri, öbürünün $AT$ ile yaptığı açının içindedir. $AO$ ışını $\angle TAB$ içinde olsaydı $O$, $AB$ doğrusunun $T$'nin bulunduğu tarafında olurdu. Bu yüzden $AB$ ışını $\angle TAO$ içindedir ve $\angle TAB = 90^\circ - z$ olur. @thm:cir-inscribed (a) gereğince $\angle ACB = \tfrac{1}{2}(180^\circ - 2z) = 90^\circ - z$ bulunur.

$O$ noktasının, $AB$ doğrusunun $T$'nin bulunduğu tarafında olduğunu varsayalım. O zaman $O$, $\angle TAB$ açısının içindedir: $AB$ doğrusunun $T$ tarafındadır ve teğetin $B$ tarafındadır. Bu yüzden $\angle TAB = 90^\circ + z$ olur. @thm:cir-inscribed (b) gereğince $\angle ACB = 180^\circ - \tfrac{1}{2}(180^\circ - 2z) = 90^\circ + z$ bulunur.

Her durumda $\angle TAB = \angle ACB$ olur.
:::

Öklid bu teoremi *Elemanlar*'ın III. Kitabında 32. önerme olarak ispatlar. Yaylar diliyle söylersek: teğet ile kiriş arasındaki açı, bu açının kestiği yayın yarısıdır.

::: check chk:cir-cyclic
1. $ABCD$ kirişler dörtgeninde $\angle A = 75^\circ$ ve $\angle B = 110^\circ$ olsun. $\angle C$ ve $\angle D$ açılarını bulun.
2. $ABCD$ deltoidinde $AB = AD$, $CB = CD$ olsun ve $B$ ile $D$'deki açılar dik olsun. Bu deltoit bir kirişler dörtgeni midir?
3. $A$ noktasındaki teğet, $AB$ kirişi ile $40^\circ$'lik bir açı yapıyor. $AB$ kirişini gören iki çevre açıyı bulun: birinin köşesi kirişin öbür tarafında, ötekinin köşesi bu $40^\circ$'lik açıyla aynı tarafta olsun.
:::
