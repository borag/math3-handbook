---
title: Kesimler
source: content/D12-algorithms/09-network-flows/02-flw-cuts.md
source_hash: "fca8fc81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kesim, köşeleri kaynağı içeren bir tarafa ve kuyuyu içeren bir tarafa ayırır. $t$'ye ulaşan bütün mallar birinci taraftan ikinci tarafa geçer. Bu yüzden bu geçişi yapan yaylar akışı sınırlar.

::: definition def:flw-cut (Kesim ve kapasitesi)
$s \in S$ ve $t \in T$ olacak şekilde $V$'nin bir $(S, T)$ bölüntüsüne $N$'nin bir **s-t kesimi** (s-t cut) denir. Kesimin kapasitesi şudur:
$$c(S, T) = \sum_{u \in S} \sum_{v \in T} c(u, v),$$
yani $S$'den $T$'ye giden yayların kapasitelerinin toplamı. Bu yaylar kesimin ileri yaylarıdır, $T$'den $S$'ye giden yaylar ise geri yaylarıdır. En küçük kesim, kapasitesi en küçük olan kesimdir.
:::

::: lean def:flw-cut
:::

Bir $s$-$t$ kesimi için çoğu zaman yalnızca “kesim” deriz. Kesimi $S$ tarafı belirler, çünkü $T = V \setminus S$. $V \setminus \{s, t\}$'nin her alt kümesi için bir tane olmak üzere $2^{n-2}$ kesim vardır, bu yüzden bir en küçük kesim vardır. Geri yaylar akışı $s$'ye doğru geri taşır ve bir sonraki lemma onu çıkarır.

::: lemma lem:flw-cut-flow (Bir kesimden geçen net akış)
Her $f$ akışı ve her $(S, T)$ kesimi için
$$|f| = f(S, T) - f(T, S).$$
:::

::: proof
Bir $u$ köşesi için $f(u, V) - f(V, u)$ farkı, korunumdan dolayı $u = s$ olduğunda $|f|$'dir ve $u \in S \setminus \{s\}$ olduğunda 0'dır, çünkü $t \notin S$. $u \in S$ üzerinden toplayalım:
$$|f| = \sum_{u \in S} \sum_{v \in V} \bigl( f(u, v) - f(v, u) \bigr).$$
İç toplamı $v \in S$ ve $v \in T$ olarak ayıralım. $v \in S$ olan kısım $f(S, S) - f(S, S) = 0$'dır, çünkü $S$'nin her ikilisi her işaretle bir kez görünür. $v \in T$ olan kısım $f(S, T) - f(T, S)$'dir.
:::

::: lean lem:flw-cut-flow
:::

@fig:flw-cut içindeki resim, @fig:flw-opening içindeki akışı ve $S = \{s, a, c\}$ olan kesimi gösteriyor. Üç ileri yay $S$'den dışarı $7 + 3 + 7 = 17$ birim taşır ve iki geri yay $1 + 3 = 4$ birimi geri getirir. Net akış $17 - 4 = 13$'tür. Bu, lemmanın dediği gibi akışın değeridir. Bu kesimin kapasitesi $8 + 6 + 9 = 23$'tür ve 13'ün çok üstündedir.

::: figure fig:flw-cut {fig=d12-flw-cut width=0.95}
@fig:flw-opening içindeki akış için $S = \{s, a, c\}$ olan, gölgelenmiş kesim. Birinci renkle gösterilen $sb$, $ad$ ve $ce$ ileri yayları $S$'den $T$'ye 17 birim taşır. İkinci renkle gösterilen $ba$ ve $dc$ geri yayları 4 birimi geri taşır. $17 - 4$ net akışı 13 değerine eşittir ve kesimin kapasitesi 23'tür.
:::

$S = \{s\}$ olan kesim için lemma, $|f|$'nin tanımıdır. $T = \{t\}$ olan kesim için lemma $|f| = f(V, t) - f(t, V)$ der. Bu, @sec:flw-networks kısmındaki olgudur. Bu iki kesimin arasında her kesim aynı net akışı görür.

::: proposition prop:flw-weak-duality (Her akış en çok her kesim kadardır)
Her $f$ akışı ve her $(S, T)$ kesimi için $|f| \le c(S, T)$. $|f| = c(S, T)$ ise $f$ bir en büyük akıştır ve $(S, T)$ bir en küçük kesimdir. Bu durumda kesimin her ileri yayı doludur, yani $f(u, v) = c(u, v)$, ve her geri yayı boştur, yani $f(v, u) = 0$.
:::

::: proof
@lem:flw-cut-flow ve kapasite koşulundan
$$|f| = f(S, T) - f(T, S) \le f(S, T) \le c(S, T).$$
$|f| = c(S, T)$ ise her $f'$ akışı için $|f'| \le c(S, T) = |f|$ olur ve her $(S', T')$ kesimi için $c(S', T') \ge |f| = c(S, T)$ olur. Zincirin iki adımında da eşitlik geçerlidir. İkinci adım, ileri yaylar üzerindeki $c(u, v) - f(u, v) \ge 0$ terimlerinin toplamıdır, bu yüzden her terim 0'dır. Birinci adım, geri yaylardaki akışların $f(T, S) \ge 0$ toplamıdır, bu yüzden bu akışların her biri 0'dır.
:::

::: lean prop:flw-weak-duality
:::

Önerme bir dualite biçimidir. Her akış, en büyük değer için bir alt sınır verir ve her kesim bir üst sınır verir. @fig:flw-opening içinde iki sınır 13'te buluşur. Bu yüzden gölgelenmiş kesim akışın bir en büyük akış olduğunu ispatlar, akış da kesimin bir en küçük kesim olduğunu ispatlar. $ac$, $dc$ ve $df$ yayları doludur ve gölgelenmiş tarafa hiçbir yay girmez.

Bir akış ve bir kesim her zaman buluşur mu ve onları nasıl buluruz? Sonraki iki kısım iki soruyu da yanıtlar. Go paketinin testleri, en çok 10 köşeli ağların $2^{n-2}$ kesiminin hepsini tarar.

::: check chk:flw-cuts
1. @fig:flw-opening içinde $S = \{s\}$, $S = \{s, a, b\}$ ve $S = V \setminus \{t\}$ olan kesimlerin kapasitesini hesaplayın.
2. @fig:flw-opening içinde $S = \{s, b, d\}$ olan kesim için ileri ve geri yayları sıralayın ve @lem:flw-cut-flow içindeki eşitliği kontrol edin.
3. Bir en küçük kesimin bir geri yayı, bir en büyük akışta akış taşıyabilir mi?
:::
