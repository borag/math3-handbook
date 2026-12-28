---
title: "Kesişen iki küme"
source: content/S21-counting-and-probability/06-complements-inclusion-exclusion/02-inx-two.md
source_hash: "6941dc60"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sınıfta 30 öğrenci var. Bunlardan 18'i futbol, 15'i satranç oynuyor ve 7 öğrenci iki oyunu da oynuyor. İki oyundan en az birini kaç öğrenci oynuyor? $18 + 15 = 33$ toplamı sınıf mevcudundan fazladır. Bunun nedeni, iki oyunu da oynayan 7 öğrencinin hem 18'in içinde hem 15'in içinde olmasıdır, bu yüzden toplam her birini iki kez sayar. Her öğrenciyi bir kez saymak için bu öğrencileri bir kez çıkarırız: $18 + 15 - 7 = 26$ öğrenci en az bir oyun oynuyor ve $30 - 26 = 4$ öğrenci hiçbirini oynamıyor.

## Birleşim ve kesişim

::: definition def:inx-union (Birleşim ve kesişim)
$A$ ve $B$, bir $U$ kümesinin alt kümeleri olsun. $A \cup B$ **birleşim**i, $A$'da ya da $B$'de ya da her ikisinde birden bulunan elemanların kümesidir. $A \cap B$ **kesişim**i, hem $A$'da hem $B$'de bulunan elemanların kümesidir.
:::

Matematikte “$A$ veya $B$” her zaman “ikisi birden” durumunu da kapsar. Sınıf için $F$ futbol oynayanların, $S$ satranç oynayanların kümesi olsun. O zaman $F \cup S$, en az bir oyun oynayan 26 öğrencinin kümesidir ve $F \cap S$, iki oyunu da oynayan 7 öğrencinin kümesidir. $A \cap B$ kümesinin hiç elemanı yoksa $A$ ile $B$ kesişmez deriz. O zaman [[addition-principle]] bize $|A \cup B| = |A| + |B|$ eşitliğini verir.

::: definition def:inx-venn (Venn şeması)
$U$'nun $A$ ve $B$ alt kümelerinin **Venn şeması**, $U$'yu bir dikdörtgen, $A$ ile $B$'yi de onun içinde kesişen iki daire olarak çizer. Daireler dikdörtgeni dört bölgeye ayırır: yalnızca $A$'da olan elemanlar, her ikisinde olan elemanlar, yalnızca $B$'de olan elemanlar ve hiçbirinde olmayan elemanlar.
:::

@fig:inx-two sınıfın Venn şemasını ve her bölgedeki öğrenci sayısını gösteriyor. Ortadan başlayın. Kesişimde 7 öğrenci var. O zaman $18 - 7 = 11$ öğrenci yalnızca futbol, $15 - 7 = 8$ öğrenci yalnızca satranç oynuyor ve $30 - 11 - 7 - 8 = 4$ öğrenci hiçbirini oynamıyor.

::: figure fig:inx-two {fig=s21-inx-two width=0.75}
30 öğrencilik bir sınıfın Venn şeması. $F$ dairesinde futbol oynayan 18 öğrenci, $C$ dairesinde satranç oynayan 15 öğrenci vardır. Sayılar her bölgedeki öğrencileri verir: yalnızca $F$'de 11, her ikisinde 7, yalnızca $C$'de 8 ve iki dairenin de dışında 4.
:::

## İki küme için kural

::: theorem thm:inx-two (İki küme için içerme-dışlama)
$A$ ve $B$ sonlu kümeler olsun. O zaman şu eşitlik geçerlidir:
$$ |A \cup B| = |A| + |B| - |A \cap B|. $$
:::

::: proof
$a$, $A$'da olup $B$'de olmayan elemanların sayısı olsun, $b = |A \cap B|$ olsun ve $c$, $B$'de olup $A$'da olmayan elemanların sayısı olsun. Bu üç küme kesişmez ve birlikte $A \cup B$'yi oluşturur. Bu yüzden [[addition-principle]] ile $|A \cup B| = a + b + c$ olur. Aynı şekilde $|A| = a + b$ ve $|B| = b + c$ olur. O zaman şunu buluruz:
$$ |A| + |B| - |A \cap B| = (a + b) + (b + c) - b = a + b + c = |A \cup B|. $$
:::

Sözle söylersek: iki kümeyi toplayın, böylece kesişimin her elemanı iki kez sayılır, sonra kesişimi bir kez çıkarın. Kuralın adı da aynı şeyi söyler. Kümeleri içeririz, sonra iki kez saydığımızı dışlarız. @prop:inx-complement önermesiyle, iki kümenin de dışında kalan elemanların sayısı şudur:
$$ |U| - |A \cup B| = |U| - |A| - |B| + |A \cap B|. $$

::: example ex:inx-two-three (2'nin veya 3'ün katları)
1'den 100'e kadar olan sayılardan kaçı 2'ye veya 3'e bölünür?

1'den $N$'ye kadar $d$'nin katları, $N$'yi aşmayan en büyük kata kadar $d, 2d, 3d, \dots$ sayılarıdır. Bu yüzden sayıları, $\frac{N}{d}$'nin tam kısmı kadardır. $A$, 1'den 100'e kadar 2'nin katlarının kümesi, $B$ de 3'ün katlarının kümesi olsun. O zaman $|A| = 50$ ve $|B| = 33$ olur, çünkü $\frac{100}{3} = 33.3\ldots$ olur. Bir sayı ancak ve ancak 6'ya bölünüyorsa hem 2'ye hem 3'e bölünür, bu yüzden $|A \cap B| = 16$ olur. @thm:inx-two teoremine göre $|A \cup B| = 50 + 33 - 16 = 67$ olur. Geri kalan $100 - 67 = 33$ sayı ne 2'ye ne de 3'e bölünür.
:::

::: example ex:inx-survey (Ortayı bulun)
40 öğrencilik bir grupta 25 öğrenci çay, 20 öğrenci kahve içiyor. Sekiz öğrenci hiçbirini içmiyor. Kaç öğrenci ikisini de içiyor?

Çay veya kahve içen öğrencilerin sayısı $40 - 8 = 32$'dir. @thm:inx-two teoremine göre $32 = 25 + 20 - |T \cap K|$ olur. Burada $T$ çay içenlerin, $K$ kahve içenlerin kümesidir. Buna göre $|T \cap K| = 45 - 32 = 13$ olur.
:::

Bu bölümün iki aracı birlikte iyi çalışır. Sonraki örnek, tümleyen için @thm:inx-two teoremini kullanıyor.

::: example ex:inx-seven-eight (Bir 7 ve bir 8)
0000'dan 9999'a kadar 4 rakamlı kodlardan kaçı en az bir 7 ve en az bir 8 içerir?

İstemediğimiz kodlarda 7 yoktur veya 8 yoktur. $A$, 7 içermeyen kodların, $B$ de 8 içermeyen kodların kümesi olsun. O zaman $|A| = |B| = 9^4 = 6561$ olur. $A \cap B$ içindeki bir kodda ne 7 ne 8 vardır, bu yüzden $|A \cap B| = 8^4 = 4096$ olur. @thm:inx-two teoremine göre şunu buluruz:
$$ |A \cup B| = 6561 + 6561 - 4096 = 9026. $$
İstediğimiz kodlar $A \cup B$ kümesinin tümleyenidir, bu yüzden sayıları $10\,000 - 9026 = 974$ olur.
:::

::: pitfall pit:inx-add (Kesişen kümeleri toplamak)
Mai, 1'den 100'e kadar 2'ye veya 3'e bölünen sayıları $50 + 33 = 83$ diye sayıyor. Kesişen iki kümeyi topluyor, bu yüzden 6, 12, 18 ve 6'nın diğer katlarını iki kez sayıyor. İki sayımı toplamadan önce, bir nesnenin ikisinde birden olup olamayacağını sorun. Olabiliyorsa kesişimi çıkarın.
:::

::: check chk:inx-two
1. Bir ankete 50 kişi katılıyor. Bunlardan 32'sinin kedisi, 21'inin köpeği var ve 10'unun ikisi de var. Kaç kişinin ne kedisi ne köpeği var? Venn şemasını çizin.
2. 1'den 200'e kadar olan sayılardan kaçı 4'e veya 6'ya bölünür?
3. $A$ ve $B$ kümeleri için $|A| = 12$, $|B| = 9$ ve $|A \cup B| = 17$ olsun. $|A \cap B|$ değerini bulun.
4. Alfabemizin 29 harfinden 3 harfle oluşturulan dizgilerden kaçı ünlü bir harfle başlar veya ünlü bir harfle biter?
:::
