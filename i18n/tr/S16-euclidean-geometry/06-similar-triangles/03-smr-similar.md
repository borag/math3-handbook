---
title: Benzer üçgenler ve AA benzerlik kuralı
source: content/S16-euclidean-geometry/06-similar-triangles/03-smr-similar.md
source_hash: "4c480fb4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S12, Bölüm 6'da bir noktadan büyütme, aynı biçimde ve farklı büyüklükte bir şekil oluşturdu ve böyle iki şekle benzer denildi. Bu kitabın Bölüm 2'si eş üçgenleri, düzlemin hareketlerini kullanmadan, köşelerin eşlenmesiyle tanımladı. Benzer üçgenler için de aynısını yapıyoruz.

::: definition def:smr-similar (Benzer üçgenler)
$ABC$ ve $DEF$ üçgenlerinin $A \to D$, $B \to E$, $C \to F$ eşlemesinde karşılıklı açıları eşitse
$$ \angle A = \angle D, \quad \angle B = \angle E, \quad \angle C = \angle F , $$
ve karşılıklı kenarları aşağıdaki gibi aynı orandaysa bu iki üçgene bu eşlemeye göre benzer üçgenler denir:
$$ \frac{DE}{AB} = \frac{EF}{BC} = \frac{FD}{CA} = k . $$
$k$ sayısına $DEF$ üçgeninin $ABC$ üçgenine **benzerlik oranı** denir. Bunu, harfleri eşleme sırasıyla yazarak $\triangle ABC \sim \triangle DEF$ biçiminde gösteririz.
:::

@fig:smr-similar içinde $DEF$ üçgeninin $ABC$ üçgenine benzerlik oranı $\tfrac{2}{3}$, $ABC$ üçgeninin $DEF$ üçgenine benzerlik oranı ise $\tfrac{3}{2}$'dir. $k = 1$ benzerlik oranı, karşılıklı kenarların eşit olduğu anlamına gelir. Bu yüzden $k = 1$ olan benzer üçgenler eştir. Oranlar tek bir zincir olarak da yazılabilir, $AB : BC : CA = DE : EF : FD$: iki üçgenin kenarları orantılıdır.

::: figure fig:smr-similar {fig=s16-smr-similar width=0.75}
$ABC$ ve $DEF$ üçgenleri, $A \to D$, $B \to E$, $C \to F$ eşlemesiyle benzerdir. Aynı işaretler karşılıklı açıları gösterir ve $DEF$ üçgeninin her kenarı, $ABC$ üçgeninde karşılığı olan kenarın $\tfrac{2}{3}$ katıdır.
:::

Eş üçgenlerde olduğu gibi, harflerin sırası eşlemeyi taşır. $\triangle ABC \sim \triangle DEF$ ile $\triangle ABC \sim \triangle EDF$ farklı şeyler söyler.

::: pitfall pit:smr-matching (Önce eşleme gelir)
İki üçgenin kenarları 4, 6, 8 ve 9, 12, 6'dır. Oranlar, listelerdeki sıraya göre $9/4$, $12/6$ ve $6/8$ değildir. Her listeyi sıralayın: 4, 6, 8 ve 6, 9, 12. $6/4$, $9/6$ ve $12/8$ oranlarının hepsi $1.5$'tir. Yani en kısa kenar en kısa kenarla eşleşir, öbürleri de sırayla. Bir şekilde önce eşit açılara göre köşeleri eşleyin, oranları ancak sonra yazın. Bir açının karşısındaki kenar, eşit açının karşısındaki kenarla eşleşir.
:::

## Bir kenara paralel doğru

Kısım 1 bize zaten bir benzer üçgen çifti verdi.

::: lemma lem:smr-parallel-similar (Bir kenara paralel doğru benzer bir üçgen oluşturur)
$ABC$ bir üçgen, $D$ noktası $AB$ kenarı üzerinde, $E$ noktası $AC$ kenarı üzerinde olsun. $DE$, $BC$'ye paralelse $\triangle ADE \sim \triangle ABC$ olur ve $ADE$ üçgeninin $ABC$ üçgenine benzerlik oranı $AD / AB$'dir.
:::

::: proof
$A$ köşesindeki açı iki üçgende ortaktır. $\angle ADE$ ve $\angle ABC$ açıları, $AB$ doğrusunun kestiği $DE$ ve $BC$ paralelleri üzerinde yöndeş açılardır. Bu yüzden @thm:pll-parallel-alternate ve ters açılar (@thm:prf-vertical-angles) gereği eşittirler. Aynı biçimde $\angle AED = \angle ACB$ olur. Kenarlar tek bir orandadır: @thm:smr-intercept gereği $AE / AC = AD / AB$ ve @cor:smr-intercept-third gereği $DE / BC = AD / AB$.
:::

## AA benzerlik kuralı

İki üçgenin benzer olduğunu tanımdan göstermek için üç açıyı ve üç oranı kontrol etmemiz gerekir. Eş üçgenlerde olduğu gibi, daha az koşul yeterlidir. İlk kural iki açı ister, hiç kenar istemez.

::: theorem thm:smr-aa (AA benzerlik kuralı)
Bir üçgenin iki açısı başka bir üçgenin iki açısına eşitse, yani $\angle A = \angle D$ ve $\angle B = \angle E$ ise, $\triangle ABC \sim \triangle DEF$ olur.
:::

::: proof
Üçüncü açılar da eşittir: @cor:pll-angle-facts (c) gereği $\angle C = \angle F$. Geriye yalnızca kenar oranları kalır.

$DE = AB$ ise üçgenler AKA eşlik kuralıyla (@thm:cgr-asa) eştir ve $k = 1$ ile benzerdir. Değilse $DE$ ile $AB$'den biri daha kısadır ve üçgenleri $DE < AB$ olacak şekilde adlandırabiliriz. Buna izin vardır, çünkü tanım bir yönde $k$ oranıyla ancak ve ancak öbür yönde $1/k$ oranıyla sağlanır.

Cetvel aksiyomu gereği $AB$ kenarı üzerinde $AB' = DE$ olan bir $B'$ noktası vardır (@fig:smr-aa). @thm:smr-intercept-converse ispatında olduğu gibi, $B'$ noktasından $BC$'ye çizilen paralel, $AC$ kenarını bir $C'$ noktasında keser. $\angle AB'C'$ ve $\angle ABC$ açıları bu paraleller üzerinde yöndeş açılardır, bu yüzden $\angle AB'C' = \angle B = \angle E$ olur. Şimdi $AB'C'$ ve $DEF$ üçgenlerinde $AB' = DE$, $A$ köşesindeki açı $D$ köşesindeki açıya ve $B'$ köşesindeki açı $E$ köşesindeki açıya eşittir. AKA eşlik kuralı gereği $\triangle AB'C' \cong \triangle DEF$ olur, yani $AC' = DF$ ve $B'C' = EF$.

@lem:smr-parallel-similar gereği $\triangle AB'C' \sim \triangle ABC$ ve oran $k = AB'/AB$'dir, yani
$$ \frac{AB'}{AB} = \frac{B'C'}{BC} = \frac{AC'}{AC} . $$
$AB'$, $B'C'$ ve $AC'$ yerine eşit uzunluklar olan $DE$, $EF$ ve $DF$ yazın. Bu, $DE / AB = EF / BC = DF / AC$ verir ve eşit açılarla birlikte $\triangle ABC \sim \triangle DEF$ olur.
:::

::: figure fig:smr-aa {fig=s16-smr-aa width=0.75}
AA kuralının ispatı. $AB$ üzerindeki $B'$ noktası için $AB' = DE$ olur ve $B'C'$, $BC$'ye paraleldir. $AB'C'$ üçgeni, $ABC$ içindeki bir $DEF$ kopyasıdır.
:::

İspatın fikri, küçük üçgenin bir kopyasını büyük üçgenin içine, ortak köşede ve bir kenarı karşılıklı kenar boyunca olacak şekilde yerleştirmektir. Gerisini kenara paralel doğru yapar. Kısım 4, KAK ve KKK benzerlik kurallarını aynı fikirle ispatlar.

::: example ex:smr-aa-lengths
$ABC$ ve $DEF$ üçgenlerinde $A$ ve $D$ köşelerindeki açılar eşittir, $B$ ve $E$ köşelerindeki açılar da eşittir. Kenarlar santimetre cinsinden $AB = 6$, $BC = 5$, $DE = 9$ ve $DF = 10.5$'tir. @thm:smr-aa gereği $\triangle ABC \sim \triangle DEF$ olur ve $DEF$ üçgeninin $ABC$ üçgenine oranı $k = DE / AB = 9/6 = 1.5$'tir. Yani $EF = 1.5 \cdot 5 = 7.5$ cm ve $AC = DF / 1.5 = 7$ cm olur. Açıların büyüklüklerine hiç ihtiyaç duymadık, yalnızca eşit olmalarına ihtiyaç duyduk.
:::

::: example ex:smr-altitude
$ABC$, $C$ köşesinde dik açısı olan bir üçgen olsun ve $CH$, $C$ noktasından $AB$'ye inen yükseklik olsun. $ACH$ ve $ABC$ üçgenlerinin ikisinde de bir dik açı vardır, biri $H$'de, biri $C$'de, ve $A$ köşesindeki açı ikisinde ortaktır. @thm:smr-aa gereği $A \to A$, $C \to B$, $H \to C$ eşlemesiyle $\triangle ACH \sim \triangle ABC$ olur. Böylece $AC / AB = AH / AC$, yani
$$ AC^2 = AH \cdot AB . $$
Aynı biçimde $\triangle BCH \sim \triangle BAC$ ve $BC^2 = BH \cdot AB$ olur. $AB = 10$ ve $AH = 3.6$ ise $AC^2 = 36$ ve $AC = 6$ olur. Bu eşitliklere Öklid bağıntıları denir. Bölüm 7 iki eşitliği toplar ve Pisagor bağıntısını elde eder.
:::

::: check chk:smr-similar
1. $\triangle PQR \sim \triangle XYZ$ ve $XYZ$ üçgeninin $PQR$ üçgenine oranı 3'tür. Hangi açı $\angle Q$'ya eşittir? $QR = 5$ ise $YZ$ kaçtır?
2. Bir üçgenin açıları $40^\circ$ ve $75^\circ$'dir. Başka bir üçgenin açıları $75^\circ$ ve $65^\circ$'dir. Benzer midirler? Benzerlerse köşeleri eşleyin.
3. İki eşkenar üçgen her zaman benzer midir? İki ikizkenar üçgen her zaman benzer midir?
4. @thm:smr-aa ispatında eş üçgenler için hangi kuralı, hangi üçgenlere uyguluyoruz?
:::
