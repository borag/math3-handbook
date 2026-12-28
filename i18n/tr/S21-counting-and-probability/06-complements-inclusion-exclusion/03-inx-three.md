---
title: "Üç küme ve daha fazlası"
source: content/S21-counting-and-probability/06-complements-inclusion-exclusion/03-inx-three.md
source_hash: "34081453"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1'den 300'e kadar olan sayılardan kaçı 2'ye, 3'e veya 5'e bölünür? $A$, $B$ ve $C$, 2'nin, 3'ün ve 5'in katlarının kümeleri olsun. O zaman $|A| = 150$, $|B| = 100$ ve $|C| = 60$ olur. $150 + 100 + 60 = 310$ toplamı 300'den büyüktür, yani bazı sayıları birden fazla kez sayar. İki kümede birden bulunan sayıları, yani 6'nın, 10'un ve 15'in katlarını çıkaralım. Bunların sayıları 50, 30 ve 20'dir. Bu, $310 - 100 = 210$ verir. Ama şimdi üç kümede de bulunan 30'un katları kayboldu. Bunların her biri üç kez eklendi ve üç kez çıkarıldı. Bu yüzden onları bir kez geri ekleriz. Bunlardan 10 tane var ve cevap $210 + 10 = 220$ olur.

## Üç küme için kural

::: theorem thm:inx-three (Üç küme için içerme-dışlama)
$A$, $B$ ve $C$ sonlu kümeler olsun. O zaman şu eşitlik geçerlidir:
$$ |A \cup B \cup C| = |A| + |B| + |C| - |A \cap B| - |A \cap C| - |B \cap C| + |A \cap B \cap C|. $$
:::

::: proof
$A \cup B \cup C$ kümesinden bir $x$ elemanı alalım ve sağ tarafın onu kaç kez saydığına bakalım. $x$ kümelerin birinde, ikisinde ya da üçünde bulunur.

$x$ tam olarak bir kümedeyse $|A| + |B| + |C|$ toplamında bir kez sayılır ve hiçbir kesişimde yoktur. Yani bir kez sayılır.

$x$ tam olarak iki kümedeyse, örneğin $A$ ve $B$ kümelerindeyse, $|A| + |B| + |C|$ toplamında iki kez sayılır. İki kümenin üç kesişiminden birinde, yani $A \cap B$ içindedir, bu yüzden bir kez çıkarılır. $A \cap B \cap C$ içinde değildir. Yani $2 - 1 = 1$ kez sayılır.

$x$ üç kümede de varsa, $|A| + |B| + |C|$ toplamında 3 kez sayılır, iki kümenin üç kesişimi için 3 kez çıkarılır ve $A \cap B \cap C$ için bir kez eklenir. Yani $3 - 3 + 1 = 1$ kez sayılır.

Kümelerin hiçbirinde olmayan bir eleman 0 kez sayılır. Böylece sağ taraf $A \cup B \cup C$ kümesinin her elemanını tam olarak bir kez sayar ve $|A \cup B \cup C|$ değerine eşittir.
:::

@fig:inx-three bu sayımları üç kümelik bir Venn şemasının yedi bölgesine yazıyor.

::: figure fig:inx-three {fig=s21-inx-three width=0.75}
Üç kümelik bir Venn şeması. Her bölgede toplam, @thm:inx-three içindeki sağ tarafın o bölgenin bir elemanını kaç kez saydığını gösterir. Bir kümelik bölgelerde $1$, iki kümelik bölgelerde $2 - 1$, ortada $3 - 3 + 1$ olur. Her toplam 1'dir.
:::

::: example ex:inx-onto (Her harf en az bir kez)
A, B ve C harfleriyle yazılan 5 harflik dizgilerden kaçı üç harfin her birini en az bir kez kullanır?

Toplam $3^5 = 243$ dizgi vardır. Bir harfi eksik bırakan dizgileri sayalım. $A$, A harfi olmayan dizgilerin kümesi olsun; aynı şekilde $B$ ve $C$ de B ve C harfleri için olsun. $A$ içindeki bir dizgi yalnızca B ve C kullanır, yani $|A| = 2^5 = 32$ olur, ayrıca $|B| = |C| = 32$ olur. $A \cap B$ içindeki bir dizgi yalnızca C kullanır, yani $|A \cap B| = 1$ olur ve diğer iki kesişim için de aynısı geçerlidir. Hiçbir dizgi üç harfi birden eksik bırakmaz, yani $|A \cap B \cap C| = 0$ olur. @thm:inx-three teoremine göre şunu buluruz:
$$ |A \cup B \cup C| = 3 \cdot 32 - 3 \cdot 1 + 0 = 93. $$
Böylece $243 - 93 = 150$ dizgi üç harfin hepsini kullanır.
:::

## Herhangi sayıda küme

Aynı fikir herhangi sayıda küme için işler. $A_1, A_2, \dots, A_n$ kümeleri için $S_k$, kümelerden $k$ tanesinin bütün kesişimlerinin eleman sayılarının toplamı olsun. Yani $S_1 = |A_1| + |A_2| + \dots + |A_n|$ olur ve $S_2$, bütün $i < j$ çiftleri üzerinden $|A_i \cap A_j|$ değerlerinin toplamıdır. $S_k$ toplamında $\binom{n}{k}$ terim vardır, $k$ küme seçiminin her biri için bir terim. $S_1, S_2, S_3, \dots$ önündeki işaretler $+, -, +, \dots$ biçimindedir.

::: theorem thm:inx-principle ($n$ küme için içerme-dışlama)
$A_1, A_2, \dots, A_n$ sonlu kümeler olsun. O zaman şu eşitlik geçerlidir:
$$ |A_1 \cup A_2 \cup \dots \cup A_n| = S_1 - S_2 + S_3 - \dots + (-1)^{n-1} S_n. $$
:::

Bu kurala **içerme-dışlama ilkesi** denir. $n = 2$ ve $n = 3$ için bu kural, @thm:inx-two ve @thm:inx-three teoremlerini verir.

::: proof
Kümelerden tam olarak $m$ tanesinde bulunan bir $x$ elemanı alalım, $m \ge 1$ olsun. $S_k$ içinde $x$, onu içeren $k$ kümelik her kesişim için bir kez sayılır. Böyle bir kesişim, ancak ve ancak $k$ kümesinin hepsi $x$'i içeren $m$ kümenin arasındaysa $x$'i içerir. Yani $x$, $S_k$ içinde $\binom{m}{k}$ kez sayılır, $k > m$ ise 0 kez sayılır. Sağ taraf $x$'i şu kadar kez sayar:
$$ \binom{m}{1} - \binom{m}{2} + \binom{m}{3} - \dots + (-1)^{m-1}\binom{m}{m} $$
Şimdi binom teoremini, yani @thm:bnt-binomial teoremini, $a = 1$ ve $b = -1$ ile kullanalım:
$$ 0 = (1 - 1)^m = \binom{m}{0} - \binom{m}{1} + \binom{m}{2} - \dots + (-1)^m \binom{m}{m}. $$
$\binom{m}{0} = 1$ olduğundan yukarıdaki toplam 1'e eşittir. Böylece birleşimin her elemanı tam olarak bir kez sayılır ve sağ taraf birleşimin eleman sayısına eşittir.
:::

Çoğu zaman $k$ kümenin bütün kesişimlerinin eleman sayısı aynıdır. Bu sayıyı $N_k$ ile gösterelim. O zaman $S_k = \binom{n}{k} N_k$ olur ve kural şu biçimi alır:
$$ |A_1 \cup \dots \cup A_n| = \binom{n}{1} N_1 - \binom{n}{2} N_2 + \binom{n}{3} N_3 - \dots + (-1)^{n-1}\binom{n}{n} N_n. $$

::: example ex:inx-four-letters (Altı yerde dört harf)
A, B, C ve D harfleriyle yazılan 6 harflik dizgilerden kaçı dört harfin hepsini kullanır?

$A_i$, $i$ numaralı harfi eksik bırakan dizgilerin kümesi olsun. Verilen $k$ harfi eksik bırakan dizgiler diğer $4 - k$ harfi kullanır, yani $N_k = (4 - k)^6$ olur. En az bir harfi eksik bırakan dizgilerin sayısı şudur:
$$ 4 \cdot 3^6 - 6 \cdot 2^6 + 4 \cdot 1^6 - 1 \cdot 0^6 = 2916 - 384 + 4 - 0 = 2536. $$
Toplam $4^6 = 4096$ dizgi vardır, yani $4096 - 2536 = 1560$ dizgi dört harfin hepsini kullanır.
:::

::: pitfall pit:inx-stop (Çok erken durmak)
Kim, 1'den 300'e kadar olan ve 2'ye, 3'e veya 5'e bölünen sayıları $150 + 100 + 60 - 50 - 30 - 20 = 210$ diye sayar. Son terimi unutur. 30'un katları üç kez eklendi ve üç kez çıkarıldı, bu yüzden onun sayımında bunlar eksiktir. Kuralda kesişimin her büyüklüğü için, 1 kümeden bütün kümelere kadar, bir terim vardır ve işaretler sona kadar dönüşümlü gider.
:::

::: check chk:inx-three
1. 1'den 120'ye kadar olan sayılardan kaçı 2, 3 ve 5 sayılarının hiçbirine bölünmez?
2. 60 kişilik bir grupta 30 kişi İngilizce, 25 kişi Fransızca, 20 kişi Almanca konuşuyor. Bunlardan 10 kişi İngilizce ve Fransızca, 8 kişi İngilizce ve Almanca, 6 kişi Fransızca ve Almanca, 3 kişi de üçünü birden konuşuyor. Kaç kişi üç dilin hiçbirini konuşmuyor?
3. A, B ve C harfleriyle yazılan 4 harflik dizgilerden kaçı üç harfin her birini en az bir kez kullanır?
4. Dört küme için içerme-dışlama ilkesini tam olarak yazın. Kaç terimi var?
:::
