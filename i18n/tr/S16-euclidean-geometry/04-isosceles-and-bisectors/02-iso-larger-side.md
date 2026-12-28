---
title: Büyük kenar ve büyük açı
source: content/S16-euclidean-geometry/04-isosceles-and-bisectors/02-iso-larger-side.md
source_hash: "607731e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eşit kenarlar eşit açıların karşısındadır. İki kenar eşit değilse ne olur? Uzun ve ince bir üçgen çizin: en büyük açı en uzun kenarın karşısındadır. Bu kısım bunu ve karşıtını ispatlar. İspat Öklid'e aittir (I. Kitap, 18. ve 19. önermeler [@heath1908]) ve ana adımı Bölüm 3'teki dış açı eşitsizliğidir.

::: theorem thm:iso-larger-side (Büyük kenar büyük açının karşısındadır)
$ABC$ bir üçgen olsun.

(a) $AC > AB$ ise $\angle B > \angle C$ olur.

(b) $\angle B > \angle C$ ise $AC > AB$ olur.
:::

Sözle: bir üçgenin iki kenarından uzun olanı büyük açının karşısındadır, iki açısından büyük olanı da uzun kenarın karşısındadır. (a) maddesinin ispat fikri @fig:iso-larger-side içindeki resimdedir.

::: figure fig:iso-larger-side {fig=s16-iso-larger-side width=0.5}
$AC > AB$ olduğu için $AC$ üzerinde $AD = AB$ olan $D$ noktası $A$ ile $C$ arasındadır. $ABD$ üçgeni ikizkenardır ve $\angle ADB$, $\triangle BDC$ üçgeninin bir dış açısıdır.
:::

::: proof
(a) $AC > AB$ verilsin. $AC$ ışını üzerinde $AD = AB$ olan bir $D$ noktası vardır (Aksiyom 2). $AD = AB < AC$ olduğundan $D$ noktası, @fig:iso-larger-side içindeki gibi, $A$ ile $C$ arasındadır. Üç açıyı karşılaştırırız.

| İfade | Gerekçe |
| --- | --- |
| 1. $\angle ABD = \angle ADB$ | $AB = AD$ ve $\triangle ABD$ içinde @thm:cgr-base-angles |
| 2. $\angle ADB > \angle C$ | $\angle ADB$, $\triangle BDC$ üçgeninin bir dış açısıdır ve $C$ komşu olmayan bir iç açıdır: @thm:pll-exterior-inequality |
| 3. $D$, $\angle ABC$ açısının iç bölgesindedir | $D$, $A$ ile $C$ arasındadır |
| 4. $\angle ABC = \angle ABD + \angle DBC > \angle ABD$ | 3 ve Aksiyom 4 (c) |
| 5. $\angle ABC > \angle ADB > \angle C$ | 4, 1 ve 2 |

Böylece $\angle B > \angle C$ olur.

(b) $\angle B > \angle C$ verilsin. $AC > AB$ olduğunu olmayana ergi yoluyla ispatlarız, bu yüzden $AC \le AB$ olduğunu varsayalım. İki durum vardır. $AC = AB$ ise @thm:cgr-base-angles gereği $\angle B = \angle C$ olur. $AC < AB$ ise (a) maddesine göre, $B$ ile $C$'nin rolleri değiştirilerek, $\angle C > \angle B$ olur. İki durum da $\angle B > \angle C$ ile çelişir. Böylece $AC > AB$ olur.
:::

3. satır küçük bir gerekçe ister. $A$ ile $C$ arasındaki bir nokta, @lem:prf-ray-one-side gereği, $BA$ doğrusunun $C$ ile aynı tarafındadır ve $BC$ doğrusunun $A$ ile aynı tarafındadır. Üçgenin iç bölgesiyle ilgili bu tür özellikleri bundan sonra açıklama yapmadan kullanırız.

\(b) maddesi, bir karşıtı ispatlamanın yaygın bir yolunu gösterir. İki uzunluk için üç olasılık vardır: küçük, eşit ya da büyük. İkisi çelişkiye götürürse üçüncüsü doğrudur. Aynı yöntem sonraki bölümlerde de karşıtları ispatlar.

::: corollary cor:iso-longest-side (En uzun kenar)
Bir dik üçgende hipotenüs her dik kenardan uzundur. Geniş açısı olan bir üçgende geniş açının karşısındaki kenar en uzun kenardır.
:::

::: proof
@thm:pll-angle-sum gereği üç açının toplamı $180^\circ$'dir. Bir açı $90^\circ$ ya da daha büyükse diğer ikisinin toplamı $90^\circ$ ya da daha küçüktür, bu yüzden her biri $90^\circ$'den küçüktür ve birinci açıdan küçüktür. @thm:iso-larger-side (b) gereği birinci açının karşısındaki kenar, öbür kenarların her birinden uzundur.
:::

::: example ex:iso-order (Kenarları ve açıları sıralamak)
(a) $PQR$ üçgeninde $\angle P = 35^\circ$ ve $\angle Q = 65^\circ$ olsun. O zaman $\angle R = 80^\circ$ olur. Açılar küçükten büyüğe $P$, $Q$, $R$ sırasındadır, bu yüzden kenarlar da küçükten büyüğe bu açıların karşısındaki kenarlar sırasıyla dizilir: $QR < PR < PQ$.

(b) Bir üçgenin kenarları $AB = 5$, $BC = 7$ ve $CA = 9$ olsun. En uzun kenar $CA$, $B$'nin karşısındadır ve en kısa kenar $AB$, $C$'nin karşısındadır. Böylece $\angle C < \angle A < \angle B$ olur.
:::

::: example ex:iso-inside-base (Tepeden tabana bir doğru parçası)
$\triangle ABC$ üçgeninde $AB = AC$ olsun ve $D$, $B$ ile $C$ arasında bir nokta olsun. $AD < AB$ olduğunu ispatlarız.

| İfade | Gerekçe |
| --- | --- |
| 1. $\angle ADB > \angle C$ | $\angle ADB$, $\triangle ADC$ üçgeninin bir dış açısıdır: @thm:pll-exterior-inequality |
| 2. $\angle C = \angle B$ | $AB = AC$ ve @thm:cgr-base-angles |
| 3. $\angle ADB > \angle B$ | 1 ve 2 |
| 4. $AB > AD$ | 3 ve $\triangle ABD$ içinde @thm:iso-larger-side (b) |

Böylece tepeden tabanın içindeki bir noktaya çizilen her doğru parçası eşit kenarlardan kısadır. @exr:iso-cevian-shorter aynı sonucu herhangi bir üçgen için ister.
:::

::: pitfall pit:iso-proportional (Daha büyük, ama orantılı değil)
@thm:iso-larger-side büyüklükleri karşılaştırır. Kenarların açılarla orantılı olduğunu söylemez. Bir eşkenar üçgeni, bir köşeden karşı kenarın orta noktasına çizilen doğru boyunca ikiye bölün. Her yarının açıları $30^\circ$, $60^\circ$ ve $90^\circ$'dir (@cor:iso-equilateral ve @prop:iso-apex-line). En uzun kenarı eşkenar üçgenin bir kenarıdır, en kısa kenarı da onun yarısıdır, yani en uzun kenar en kısanın iki katıdır. Ama en büyük açı en küçük açının üç katıdır. Teorem sırayı verir, daha fazlasını vermez.
:::

::: check chk:iso-larger-side
1. $\triangle ABC$ üçgeninde $\angle A = 72^\circ$ ve $\angle B = 54^\circ$. Hangi kenar en uzundur? Hangi iki kenar eşittir?
2. Bir üçgenin kenarları 4, 6 ve 8'dir. En büyük açıyı, karşısındaki kenarla adlandırın.
3. $\triangle KLM$ üçgeninde $KL = 7$, $LM = 7$ ve $KM = 9$. Hangi açılar eşittir? Hangi açı en büyüktür?
:::
