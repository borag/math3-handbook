---
title: Eşlik bir eşlemedir
source: content/S16-euclidean-geometry/02-congruent-triangles/01-cgr-matching.md
source_hash: "c228bc70"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S12'de iki şekil, düzlemin bir hareketi (bir öteleme, bir yansıma ya da bir dönme) birini öbürünün üzerine getirdiğinde eşti. Aksiyomlarımız hareketler hakkında bir şey söylemez. Yalnızca noktalardan, doğrulardan, uzunluklardan ve açılardan söz eder. Bu yüzden eş üçgenlerin yalnızca uzunlukları ve açıları kullanan bir tanımına ihtiyacımız var.

Bir hareket $ABC$ üçgenini $DEF$ üçgeninin üzerine getirdiğinde, her köşeyi bir köşeye götürür. Hareket $A$'yı $D$'ye, $B$'yi $E$'ye ve $C$'yi $F$'ye götürürse, $AB$ kenarını $DE$ kenarının üzerine, $A$ köşesindeki açıyı da $D$ köşesindeki açının üzerine getirir. Yani hareket, bir üçgenin altı elemanını öbürünün altı elemanıyla eşler ve her elemanın ölçüsü, karşılığının ölçüsüne eşittir. Bunu tanım olarak alırız.

Bu bölümde $AB = DE$ yazısı $AB$ ve $DE$ doğru parçalarının uzunluklarının aynı olduğunu, $\angle ABC = \angle DEF$ yazısı da iki açının ölçülerinin aynı olduğunu söyler. Köşesi aynı olan başka bir açı yoksa, bir üçgenin $A$ köşesindeki açısını $\angle A$ diye yazarız.

::: definition def:cgr-congruent (Eş üçgenler)
$ABC$ ve $DEF$ birer üçgen olsun. $A \to D$, $B \to E$, $C \to F$ eşlemesi, eşlenen altı eleman çiftinin hepsini eşit yapıyorsa $\triangle ABC \cong \triangle DEF$ yazarız:
$$ AB = DE, \quad BC = EF, \quad CA = FD, \qquad \angle A = \angle D, \quad \angle B = \angle E, \quad \angle C = \angle F. $$
O zaman üçgenler eştir ve eşlenen iki elemana karşılıklı elemanlar denir.
:::

$\cong$ sembolü “eştir” diye okunur. $\triangle ABC \cong \triangle DEF$ ifadesi, “iki üçgen eştir” demekten fazlasını söyler. Harflerin sırası eşlemeyi verir: birinci harf birinci harfe, ikinci harf ikinci harfe, üçüncü harf üçüncü harfe gider.

::: example ex:cgr-read-parts
$\triangle PQR \cong \triangle KLM$ olsun. Eşleme $P \to K$, $Q \to L$, $R \to M$'dir. Kenarları, aynı yerlerdeki harf çiftlerinden okuyun: $PQ = KL$, $QR = LM$ ve $PR = KM$. Açıları tek harflerden okuyun: $\angle P = \angle K$, $\angle Q = \angle L$ ve $\angle R = \angle M$. Bunun için bir şekle ihtiyacınız yoktur. Adlar altı bilginin hepsini taşır.
:::

Bir şekilde eşit kenarlar üzerinde aynı sayıda küçük çentik, eşit açılarda aynı sayıda yay bulunur. @fig:cgr-matching bu biçimde işaretlenmiş iki üçgeni gösteriyor. İkinci üçgen ters çevrilmiştir, bu yüzden eşleme kolay görülmez.

::: figure fig:cgr-matching {fig=s16-cgr-matching width=0.83}
İki eş üçgen. Aynı sayıda çentik taşıyan kenarlar eşittir, aynı sayıda yay taşıyan açılar da eşittir. $C$ ve $P$ köşelerindeki açılar işaret taşımaz; onlar da eşittir.
:::

::: example ex:cgr-find-order
@fig:cgr-matching içindeki eşlemeyi bulun. $A$ köşesindeki açının bir yayı vardır, $Q$ köşesindeki açının da bir yayı vardır, bu yüzden $A \to Q$. $B$ köşesindeki açının iki yayı vardır, $R$ köşesindeki açı gibi, bu yüzden $B \to R$. Son köşeler eşleşir: $C \to P$. Böylece $\triangle ABC \cong \triangle QRP$ yazarız. Bir kenarı kontrol edin: $AB$ kenarının bir çentiği vardır, $QR$ kenarının da bir çentiği vardır. $\triangle ABC \cong \triangle PQR$ ifadesi $AB = PQ$ olduğunu ileri sürerdi ve bu, şekilde yanlıştır.
:::

::: pitfall pit:cgr-letter-order (Yanlış sırayla yazılmış harfler)
$\triangle ABC \cong \triangle QRP$ ve $\triangle ABC \cong \triangle PQR$ ifadeleri farklı şeyler söyler. @fig:cgr-matching için bunlardan yalnızca biri doğrudur. Harfleri yanlış sırayla yazılmış bir eşlik, sonraki her adımda yanlış eşit elemanlar verir. Önce eşlemeyi işaretlerden ya da gerekçelerden bulun, sonra harfleri bu sırayla yazın.
:::

İki üçgenin köşelerini, çiftleri bir arada tuttuğunuz sürece, başka bir sırayla da sıralayabilirsiniz. $A \to Q$, $B \to R$, $C \to P$ eşlemesi $\triangle BCA \cong \triangle RPQ$ ya da $\triangle QRP \cong \triangle ABC$ diye de yazılabilir. Sonraki not bu bilgileri bir araya getirir.

::: remark rem:cgr-rules
Üç kural tanımdan çıkar, çünkü eşit sayılar bu kurallara uyar.

1. Her üçgen kendisine eştir: $\triangle ABC \cong \triangle ABC$.
2. $\triangle ABC \cong \triangle DEF$ ise $\triangle DEF \cong \triangle ABC$ olur.
3. $\triangle ABC \cong \triangle DEF$ ve $\triangle DEF \cong \triangle GHI$ ise $\triangle ABC \cong \triangle GHI$ olur.

Kural 3 için: $AB = DE$ ve $DE = GH$ eşitlikleri $AB = GH$ verir; öbür beş eleman için de aynısı geçerlidir.
:::

İki üçgenin eş olduğunu tanımdan göstermek için altı eşitliği kontrol etmemiz gerekir. Bu çok iş ister. Bölümün geri kalanı, doğru üç eşitlik seçilirse üç eşitliğin yettiğini gösterir. Bunlar KAK, AKA ve KKK kurallarıdır.

::: check chk:cgr-matching
1. $\triangle XYZ \cong \triangle UVW$ olsun. $YZ$'ye eşit olan kenar hangisidir? $\angle W$'ye eşit olan açı hangisidir?
2. $\triangle ABC \cong \triangle QRP$ ile $\triangle BAC \cong \triangle RQP$ aynı şeyi mi söyler?
3. $\triangle ABC \cong \triangle QRP$ ile $\triangle CAB \cong \triangle QRP$ aynı şeyi mi söyler?
:::
