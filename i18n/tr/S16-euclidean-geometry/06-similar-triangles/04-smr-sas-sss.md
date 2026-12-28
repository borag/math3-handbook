---
title: KAK ve KKK kuralları
source: content/S16-euclidean-geometry/06-similar-triangles/04-smr-sas-sss.md
source_hash: "60e8cc7c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eş üçgenler için KAK, AKA, KKK ve AAK kurallarımız vardı. Benzer üçgenlerde AKA ve AAK, AA kuralına dönüşür. Çünkü kenarlar için yalnızca bir oran yeterlidir ve AA her oranı verir. Öbür iki kuralın, eşit kenarlar yerine oranlar içeren sürümleri vardır.

::: theorem thm:smr-sas (KAK benzerlik kuralı)
$\angle A = \angle D$ ve
$$ \frac{DE}{AB} = \frac{DF}{AC} , $$
ise $\triangle ABC \sim \triangle DEF$ olur.
:::

::: proof
$k = DE / AB = DF / AC$ olsun. $k = 1$ ise üçgenler KAK eşlik kuralıyla eştir (@def:cgr-axiom-sas). Değilse, @thm:smr-aa ispatındaki gibi üçgenleri $k < 1$ olacak biçimde adlandırabiliriz. $B'$, $AB$ kenarı üzerinde $AB' = DE$ olan nokta, $C'$ de $AC$ kenarı üzerinde $AC' = DF$ olan nokta olsun. $DE < AB$ ve $DF < AC$ olduğundan ikisi de cetvel aksiyomuyla vardır. O zaman
$$ \frac{AB'}{AB} = \frac{DE}{AB} = k = \frac{DF}{AC} = \frac{AC'}{AC} , $$
olur. Bu yüzden $B'C'$, temel orantı teoreminin karşıtına (@thm:smr-intercept-converse) göre $BC$ doğrusuna paraleldir. @lem:smr-parallel-similar gereği $\triangle AB'C' \sim \triangle ABC$ olur.

$AB'C'$ ve $DEF$ üçgenlerinde $AB' = DE$, $AC' = DF$ olur ve bu kenarların arasındaki $A$ ve $D$ açıları eşittir. Bu yüzden KAK eşlik kuralıyla $\triangle AB'C' \cong \triangle DEF$ olur. $DEF$ üçgeninin açıları ve kenarları $AB'C'$ ile aynıdır ve $AB'C'$ üçgeni $ABC$ ile benzerdir. Dolayısıyla $\triangle ABC \sim \triangle DEF$ olur.
:::

Son adımda küçük bir bilgi kullanılır: bir üçgen ikinci bir üçgenle eşse ve ikinci üçgen üçüncüyle benzerse, birinci üçgen üçüncüyle benzerdir. Eş üçgenlerin açıları ve kenarları eşittir, bu yüzden tanımdaki açılar ve oranlar hemen aktarılır. @exr:smr-equivalence bu tür bilgilerin tam listesini ister.

::: theorem thm:smr-sss (KKK benzerlik kuralı)
$ABC$ ve $DEF$ üçgenlerinde
$$ \frac{DE}{AB} = \frac{EF}{BC} = \frac{FD}{CA} , $$
ise $\triangle ABC \sim \triangle DEF$ olur.
:::

::: proof
Ortak oran $k$ olsun. $k = 1$ ise üçgenler KKK eşlik kuralıyla eştir (@thm:cgr-sss). Değilse üçgenleri $k < 1$ olacak biçimde adlandırabiliriz. @thm:smr-sas ispatındaki gibi $AB$ üzerinde $B'$ noktasını ve $AC$ üzerinde $C'$ noktasını $AB' = DE$ ve $AC' = DF$ olacak biçimde alırız. Yine $AB'/AB = k = AC'/AC$ olur, bu yüzden $B'C'$, $BC$ doğrusuna paraleldir ve $\triangle AB'C' \sim \triangle ABC$ olur, oran $k$'dir. Özellikle $B'C' = k \cdot BC = EF$ olur. Şimdi $AB'C'$ ve $DEF$ üçgenlerinin üç kenar çifti eşittir, bu yüzden KKK eşlik kuralıyla eştirler ve önceki gibi $\triangle ABC \sim \triangle DEF$ olur.
:::

Her iki ispatta da $AB'C'$ kopyasının önce kenara paralel doğruyla $ABC$ ile benzer olduğu, sonra Bölüm 2'deki bir kuralla $DEF$ ile eş olduğu gösterilir. Bu bölümün bütün yöntemi budur.

::: example ex:smr-sss-test
Kenarları 4, 6, 8 ve 6, 9, 12 olan üçgenler benzer mi? Kenarları artan sırada yazarsak oranlar $6/4 = 9/6 = 12/8 = 1.5$ olur. Bu yüzden @thm:smr-sss gereği, en kısa kenarlar eşleşecek biçimde benzerdirler. Kenarları 4, 6, 8 ve 6, 9, 13 olan üçgenler benzer değildir. Benzer olsalardı eşleme en uzun kenarı en uzun kenara götürürdü, çünkü en uzun kenar en büyük açının karşısındadır (@thm:iso-larger-side). Ama $13/8 \ne 1.5$.
:::

::: example ex:smr-sas-crossed
$ABC$ üçgeninde $AB = 12$ ve $AC = 9$ olsun. $D$ noktası $AC$ üzerinde ve $AD = 4$, $E$ noktası $AB$ üzerinde ve $AE = 3$ olsun. $ADE$ ve $ABC$ üçgenlerinin $A$ açısı ortaktır. $D \to C$, $E \to B$ eşlemesinde $A$ köşesindeki kenarların oranları $AD / AC = 4/9$ ve $AE / AB = 3/12$ olur ve bunlar farklıdır. $D \to B$, $E \to C$ eşlemesinde ise $AD / AB = 4/12 = 1/3$ ve $AE / AC = 3/9 = 1/3$ olur. $A$ açısı ortaktır, bu yüzden @thm:smr-sas gereği $\triangle ADE \sim \triangle ABC$ olur, oran $\tfrac{1}{3}$'tür. Buradan $DE = \tfrac{1}{3} BC$ bulunur, ama $DE$, $BC$ doğrusuna paralel değildir.
:::

## İşe yaramayan kurallar

Her koşul kümesi bir kural değildir. Eş üçgenlerde iki kenar ve bunların arasında olmayan bir açı üçgeni belirlemez (@pit:cgr-ssa). Aynı örnek, oranlı biçimi de çürütür.

::: pitfall pit:smr-ssa (KKA, benzer üçgenler için bir kural değildir)
@fig:smr-converse-fail içinde $D$, $AB$ üzerinde bir nokta olsun. $ADE$ ve $ADE'$ üçgenlerinde $AD$ kenarı ortaktır, $A$ açısı ortaktır ve $DE = DE'$ olur. Yani $AD$, $DE$ kenarları ve aralarında olmayan $A$ açısı aynıdır ve bu kenarların oranları 1'dir. Ama $AE \ne AE'$ olduğundan üçgenler eş değildir. $A \to A$, $D \to D$, $E \to E'$ eşlemesiyle benzer de değildirler, çünkü bu eşlemenin oranı $AD / AD = 1$'dir ve oranı 1 olan benzer üçgenler eştir.
:::

Üçgenlerde açılar kenarların oranlarını belirler (@thm:smr-aa) ve oranlar da açıları belirler (@thm:smr-sss). Daha çok kenarlı çokgenlerde bunların hiçbiri doğru değildir.

::: pitfall pit:smr-polygons (Eşit açılar çokgenleri benzer yapmaz)
İki çokgenin köşeleri, karşılıklı açılar eşit ve karşılıklı kenarlar tek bir oranda olacak biçimde eşleşiyorsa çokgenler benzerdir. @fig:smr-not-similar (a) içindeki kare ile dikdörtgenin açıları eşittir ama karenin kenarları $1, 1, 1, 1$, dikdörtgenin kenarları $2, 1, 2, 1$ olduğundan oranlar eşit değildir. (b) içindeki kare ile eşkenar dörtgenin kenarları eşittir ama eşkenar dörtgenin açıları $60^\circ$ ve $120^\circ$'dir. Üçgen esnemez: uçlarından birleştirilmiş üç çubuk, biçimi değişmeyen bir çerçeve oluşturur. Dört çubuktan yapılmış bir kare ise itilerek eşkenar dörtgene dönüştürülebilir. Bahçe kapılarında ve çatılarda çapraz çubuklar bu yüzden vardır.
:::

::: figure fig:smr-not-similar {fig=s16-smr-not-similar width=0.75}
(a) Bir kare ile kare olmayan bir dikdörtgenin açıları aynıdır, hepsi dik açıdır. (b) Bir kare ile bir eşkenar dörtgenin dört kenarı tek bir orandadır ama açıları farklıdır.
:::

::: check chk:smr-sas-sss
1. Bir üçgenin kenarları 5, 7, 10'dur. Kenarları 15, 21, 30 olan üçgene benzer mi? Kenarları 10, 14, 21 olan üçgene benzer mi?
2. $ABC$ ve $DEF$ üçgenlerinde $\angle B = \angle E$, $AB = 4$, $BC = 6$, $DE = 6$ ve $EF = 9$'dur. Benzer midirler? Hangi kural uygulanır?
3. Kenarları 3 ve 5 olan dikdörtgen ile kenarları 6 ve 10 olan dikdörtgen benzer midir? Kenarları 3 ve 5 olan ile 5 ve 7 olan için ne dersiniz?
4. @thm:smr-sss ispatı Bölüm 2'nin hangi kuralını kullanır?
:::
