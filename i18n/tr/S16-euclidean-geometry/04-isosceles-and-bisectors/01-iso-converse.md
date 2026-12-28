---
title: Eşit açılar eşit kenarlar verir
source: content/S16-euclidean-geometry/04-isosceles-and-bisectors/01-iso-converse.md
source_hash: "1186f605"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2'de ikizkenar bir üçgenin taban açılarının eşit olduğunu ispatladık (@thm:cgr-base-angles). Bunun karşıtı, iki açısı eşit olan bir üçgenin iki kenarının eşit olduğunu söyler. Bölüm 1'de bir karşıtın yanlış olabileceğini gördük, bu yüzden karşıtın kendi ispatına ihtiyacı vardır. Burada karşıt doğrudur ve ispat, Pappus'un taban açıları teoremi için yaptığı ispattaki fikri kullanır: üçgeni kendisiyle eşleriz.

::: theorem thm:iso-converse (Eşit açılar eşit kenarlar verir)
Bir üçgenin iki açısı eşitse, bu açıların karşısındaki kenarlar eşittir. Sembollerle: $\triangle ABC$ içinde $\angle B = \angle C$ ise $AC = AB$.
:::

İspat, @fig:iso-converse içindeki gibi, üçgeni başka bir sırayla okunan kendisiyle karşılaştırır.

::: figure fig:iso-converse {fig=s16-iso-converse width=0.7}
(a) $\angle B = \angle C$ olan bir üçgen. (b) Aynı üçgen, adlar $A$, $C$, $B$ sırasıyla yazılmış. $A \leftrightarrow A$, $B \leftrightarrow C$, $C \leftrightarrow B$ eşlemesi açı-kenar-açı verisine uyar, bu yüzden birincinin $AB$ kenarı ikincinin $AC$ kenarıyla eşleşir.
:::

::: proof
Verilen: @fig:iso-converse içindeki gibi $\angle B = \angle C$ olan $\triangle ABC$. İspatlanacak: $AB = AC$.

$\triangle ABC$ üçgenini, aynı üçgenin başka bir sırayla okunuşu olan $\triangle ACB$ ile karşılaştırırız.

| İfade | Gerekçe |
| --- | --- |
| 1. $\angle ABC = \angle ACB$ | Verilen |
| 2. $BC = CB$ | aynı doğru parçası |
| 3. $\angle ACB = \angle ABC$ | 1, sağdan sola okunmuş |
| 4. $\triangle ABC \cong \triangle ACB$ | 1, 2, 3 ve AKA (@thm:cgr-asa), $A \leftrightarrow A$, $B \leftrightarrow C$, $C \leftrightarrow B$ ile |
| 5. $AB = AC$ | 4: eş üçgenlerde karşılıklı kenarlar eşittir |

4. satırda birinci üçgenin $B$ köşesindeki açı, ikinci üçgenin $C$ köşesindeki açıyla eşleşir ve ikisi de $BC$ kenarının yanındadır. Bu, AKA verisidir.
:::

4. satırdaki eşleme size garip geliyorsa, üçgenin ikinci bir kopyasını aydınger kâğıdına çizin, ters çevirin ve birincinin üstüne koyun. Kopyanın $B$ köşesi $C$'ye, $C$ köşesi $B$'ye oturur. İspat aynı şeyi kâğıt olmadan söyler.

Taban açıları teoremi ve karşıtı birlikte “ancak ve ancak” içeren tek bir önerme verir.

::: corollary cor:iso-iff (İkizkenarlık ancak ve ancak iki açı eşitse)
Bir üçgenin ancak ve ancak iki açısı eşitse iki kenarı eşittir. Eşit açılar, eşit kenarların karşısındadır.
:::

::: corollary cor:iso-equilateral (Eşkenar ve eşit açılı)
Bir üçgen ancak ve ancak üç açısı eşitse eşkenardır. O zaman her açı $60^\circ$ olur.
:::

::: proof
$AB = BC = CA$ ise @thm:cgr-base-angles gereğince $AB = BC$ olduğu için $\angle C = \angle A$ ve $BC = CA$ olduğu için $\angle A = \angle B$ olur. $\angle A = \angle B = \angle C$ ise @thm:iso-converse gereğince $BC = CA$ ve $CA = AB$ olur. Her iki durumda da üç açı eşittir ve @thm:pll-angle-sum gereğince toplamları $180^\circ$ eder, bu yüzden her biri $60^\circ$ olur.
:::

## Tepeden inen doğru

$AB = AC$ olan bir $ABC$ ikizkenar üçgeninde, eşit kenarların arasındaki $A$ köşesi tepedir ve $BC$ tabandır. Bu üçgende dört doğrunun adı vardır. $\angle A$'nın açıortayı açıyı iki eş açıya ayırır. $A$'dan çizilen kenarortay, $BC$'nin orta noktası $M$'ye gider. $A$'dan çizilen yükseklik, $A$'dan geçen ve $BC$'ye dik olan doğrudur. $BC$'nin orta dikmesi $M$'den geçer ve $BC$'ye diktir. Genel bir üçgende bu dört doğru farklıdır. İkizkenar bir üçgende ise tek bir doğrudur.

::: proposition prop:iso-apex-line (Tepeden inen tek doğru)
$AB = AC$ olsun ve $M$, $BC$'nin orta noktası olsun. O zaman $AM$ doğrusu $\angle BAC$ açısını iki eş açıya ayırır ve $BC$'ye diktir. Yani tepe açısının açıortayı, tepeden çizilen kenarortay, tepeden çizilen yükseklik ve tabanın orta dikmesi aynı doğrudur.
:::

::: proof
İlk cümle, Bölüm 2'de KKK ile ispatlanan @cor:cgr-isosceles-half sonucudur. Yani $AM$, $\angle BAC$ açısını iki eş açıya ayırır ve $BC$'ye orta noktasında diktir. Dört doğrunun her biri tektir: açıortay @exr:prf-bisector-unique ile, kenarortay Aksiyom 1 ile, yükseklik @thm:pll-perpendicular-exists ile ve orta dikme @thm:prf-perpendicular-unique ile. $AM$ doğrusu dört özelliğin hepsine sahiptir, bu yüzden dört doğrunun dördü de odur.
:::

::: example ex:iso-angles (İkizkenar üçgenlerin açıları)
(a) Tepe açısı $40^\circ$ olan bir ikizkenar üçgen var. Taban açıları eşittir ve üç açının toplamı $180^\circ$ eder, bu yüzden her taban açısı $\frac{180^\circ - 40^\circ}{2} = 70^\circ$ olur.

(b) $\triangle PQR$ içinde $\angle P = 50^\circ$ ve $\angle Q = 80^\circ$. O zaman $\angle R = 180^\circ - 50^\circ - 80^\circ = 50^\circ = \angle P$ olur. @thm:iso-converse gereğince $P$ ve $R$'nin karşısındaki kenarlar eşittir: $QR = PQ$. Hiçbir uzunluk verilmediği hâlde üçgen ikizkenardır.
:::

::: example ex:iso-two-column (Karşıtla bir ispat)
Verilen: $\triangle ABC$ içinde $AB = AC$ ve $AB$ üzerinde $D$, $AC$ üzerinde $E$ noktaları öyle ki $\angle ADE = \angle ABC$ ve $\angle AED = \angle ACB$. İspatlanacak: $AD = AE$.

| İfade | Gerekçe |
| --- | --- |
| 1. $\angle ABC = \angle ACB$ | Verilen $AB = AC$ ve @thm:cgr-base-angles |
| 2. $\angle ADE = \angle AED$ | Verilen ve 1 |
| 3. $AD = AE$ | 2 ve $\triangle ADE$ içinde @thm:iso-converse |

İspat, taban açıları teoremini bir üçgende, karşıtını başka bir üçgende kullanır. Bu örüntü sık görülür.
:::

::: pitfall pit:iso-wrong-sides (Eşit kenarlar eşit açıların karşısındadır)
Bir öğrenci $\triangle ABC$ içinde $\angle B = \angle C$ olduğundan “demek ki $AB = BC$” yazıyor. Eşit olan kenarlar, eşit açıların karşısındaki kenarlardır: $AC$, $B$'nin karşısındadır ve $AB$, $C$'nin karşısındadır. Yani $AC = AB$. Bir açının karşısındaki kenarı bulmak için, açının köşesi olmayan iki harfi alın.
:::

::: check chk:iso-converse
1. $\triangle XYZ$ içinde $\angle X = \angle Z = 72^\circ$. Hangi iki kenar eşittir? $\angle Y$'yi bulun.
2. Bir ikizkenar üçgenin bir taban açısı $35^\circ$. Tepe açısını bulun.
3. Bir üçgenin açıları $(2x)^\circ$, $(x + 35)^\circ$ ve $(x + 5)^\circ$. $x$'i bulun ve üçgenin ikizkenar olup olmadığını söyleyin.
4. $AB = AC$ olan $\triangle ABC$ içinde $\angle A$'nın açıortayı $BC$'yi $D$'de kesiyor ve $BC = 10$ cm. $BD$'yi ve $\angle ADB$'yi bulun.
:::
