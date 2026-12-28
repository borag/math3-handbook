---
title: İkizkenar üçgenin taban açıları
source: content/S16-euclidean-geometry/02-congruent-triangles/03-cgr-base-angles.md
source_hash: "b5a3a412"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İkizkenar üçgenin iki kenarı eşittir. $ABC$, $AB = AC$ olan bir üçgen olsun. Üçüncü kenar $BC$'ye taban, $A$ noktasına tepe noktası denir. Tabanın uçlarındaki $\angle B$ ve $\angle C$ açılarının her birine **taban açısı** denir. Bir çizim bunların eşit olduğunu düşündürür; S12 bunu üçgeni $A$'dan geçen bir doğru boyunca katlayarak bulmuştu. İşte aksiyomlardan bir ispat.

::: theorem thm:cgr-base-angles (Taban açıları)
$AB = AC$ olan bir $ABC$ üçgeninde taban açıları eşittir: $\angle B = \angle C$.
:::

İspat, üçgeni kendisiyle karşılaştırır. @fig:cgr-base-angles içindeki gibi üçgeni bir kez $ABC$, bir kez de $ACB$ diye okuyun. Eşleme $A \to A$, $B \to C$ ve $C \to B$ olur.

::: figure fig:cgr-base-angles {fig=s16-cgr-base-angles width=0.68}
(a) $AB = AC$ olan bir üçgen. (b) Aynı üçgen, ters çevrilmiş ve $ACB$ diye okunmuş. $A \to A$, $B \to C$, $C \to B$ eşlemesi bir eşliktir, bu yüzden taban açıları eşittir.
:::

::: proof
| İfade | Gerekçe |
| --- | --- |
| 1. $AB = AC$ | verilen |
| 2. $\angle BAC = \angle CAB$ | aynı açı, öbür sırayla okunmuş |
| 3. $AC = AB$ | verilen |
| 4. $\triangle ABC \cong \triangle ACB$ | KAK, @def:cgr-axiom-sas, 1, 2 ve 3 ile |
| 5. $\angle ABC = \angle ACB$ | 4'ün karşılıklı elemanları: $B \to C$ |
:::

İspat bir hile gibi görünebilir. KAK iki üçgenden söz eder, burada ise yalnızca bir üçgen var. Ama eşliğin tanımı (@def:cgr-congruent) köşelerin bir eşlemesiyle ilgilidir ve içinde iki farklı üçgen isteyen hiçbir şey yoktur. Üçgenin kendisiyle $A \to A$, $B \to C$, $C \to B$ eşlemesi geçerli bir eşlemedir ve KAK kuralı ona uygulanır. Bu ispat, 1500 yıldan daha uzun zaman önce yaşamış İskenderiyeli Pappus'a aittir. Öklid'in kendi ispatı daha uzundur; bu bölümün notları onu anlatır.

Bundan hemen iki sonuç çıkar. Eşkenar üçgenin üç kenarı eşittir, bu yüzden üç farklı biçimde ikizkenardır.

::: corollary cor:cgr-equilateral (Eşkenar üçgenler)
Eşkenar üçgenin üç açısı eşittir.
:::

::: proof
$AB = BC = CA$ olsun. $AB = AC$ eşitliğinden @thm:cgr-base-angles gereği $\angle B = \angle C$ bulunur. $BA = BC$ eşitliğinden, aynı teoremi tepe noktası $B$ alarak uygularsak $\angle A = \angle C$ bulunur. Böylece üç açının hepsi eşittir.
:::

Peki ya karşıtı? @thm:cgr-base-angles teoreminin karşıtı şunu söyler: $\angle B = \angle C$ ise $AB = AC$. Bu da doğrudur. İspatı için sonraki kısımdaki AKA kuralı gerekir; bu ispatı Bölüm 4 verir.

Sonraki örnek, teoremi açıölçer aksiyomunun (@def:prf-axiom-protractor) komşu bütünler açılarla ilgili kısmıyla birlikte kullanır: birlikte bir doğru açı oluşturan iki açının toplamı $180^\circ$'dir.

::: example ex:cgr-extended
$ABC$, $AB = AC$ olan bir üçgen olsun. $AB$'yi $B$'nin ötesinde bir $D$ noktasına, $AC$'yi de $C$'nin ötesinde bir $E$ noktasına, $BD = CE$ olacak biçimde uzatın. $\angle DBC = \angle ECB$ ve $DC = EB$ olduğunu ispatlayalım. Devam etmeden önce şekli çizin.

| İfade | Gerekçe |
| --- | --- |
| 1. $\angle ABC = \angle ACB$ | taban açıları, @thm:cgr-base-angles |
| 2. $\angle DBC = 180^\circ - \angle ABC$ | $A$, $B$, $D$ bir doğru üzerinde: komşu bütünler açılar, @def:prf-axiom-protractor |
| 3. $\angle ECB = 180^\circ - \angle ACB$ | $A$, $C$, $E$ bir doğru üzerinde: komşu bütünler açılar |
| 4. $\angle DBC = \angle ECB$ | 1, 2 ve 3 |
| 5. $BD = CE$ | verilen |
| 6. $BC = CB$ | aynı doğru parçası |
| 7. $\triangle DBC \cong \triangle ECB$ | KAK, 5, 4 ve 6 ile |
| 8. $DC = EB$ | 7'nin karşılıklı elemanları |

7\. satırda eşleme $D \to E$, $B \to C$, $C \to B$ olur. $B$ köşesindeki açı $DB$ ile $BC$ arasında, $C$ köşesindeki açı $EC$ ile $CB$ arasındadır. KAK kuralının istediği de budur.
:::

Tabanın altındaki $\angle DBC$ ve $\angle ECB$ açıları eşittir. Öklid bunu, birinci kitabının beşinci önermesinde taban açıları teoremiyle birlikte ispatladı [@heath1908].

::: check chk:cgr-base-angles
1. $PQR$ üçgeninde $PQ = PR$ olduğunu biliyoruz. Hangi iki açı eşittir? Taban hangi kenardır?
2. $AB = AC = 7$ cm, $BC = 4$ cm ve $\angle B = 73^\circ$ olan bir $ABC$ üçgeninde $\angle C$ kaç derecedir?
3. @thm:cgr-base-angles teoreminin ispatında, 4. satıra neden $\triangle ABC \cong \triangle ABC$ yazıp aynı sonucu elde edemeyiz?
:::
