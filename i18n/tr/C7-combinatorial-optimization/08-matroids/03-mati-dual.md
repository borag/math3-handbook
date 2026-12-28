---
title: Dual matroidler ve minörler
source: content/C7-combinatorial-optimization/08-matroids/03-mati-dual.md
source_hash: "24eff522"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K_4$ tam çizgesinin altı ayrıtı, bir kapsayan ağacın üç ayrıtı vardır. Demek ki bir kapsayan ağacın tümleyeninin de üç ayrıtı vardır. $12, 23, 34$ yolunu alın. Tümleyeni $13, 14, 24$, $3, 1, 4, 2$ yoludur, dolayısıyla yine bir kapsayan ağaçtır. Şimdi $12, 13, 14$ yıldızını alın. Tümleyeni $23, 24, 34$ bir üçgendir. Üç ayrıtlı 20 küme vardır. Bunların dördü üçgendir, öbür 16'sı kapsayan ağaçtır. Demek ki kapsayan ağaçların tümleyenleri, dört yıldız dışında üç ayrıtlı bütün kümelerdir.

Bu tümleyenler bir matroidin tabanlarıdır. Bu genel bir olgudur ve her matroide bir eş verir.

## Dual matroid

::: theorem thm:mati-dual (Dual matroid) {lean="none: Mathlib has the dual matroid as Matroid.dual, with the operation M✶"}
$M$, $E$ üzerinde, rank fonksiyonu $r$ olan bir matroid olsun. $B$, $M$'nin bir tabanı olmak üzere $E \setminus B$ kümeleri, $E$ üzerindeki bir $M^*$ matroidinin tabanlarıdır. Buna $M$'nin **dual matroid**i (dual matroid) denir. Rank fonksiyonu
$$ r^*(S) = \lvert S \rvert + r(E \setminus S) - r(E) , $$ {#eq:mati-dual-rank}
ile verilir ve $(M^*)^* = M$'dir.
:::

::: proof
$E \setminus I$, $M$'nin bir tabanını içeriyorsa $I \subseteq E$'ye *kobağımsız* deyin. Bu kümeler için üç aksiyomu gösteriyoruz. Boş küme kobağımsızdır, kobağımsız bir kümenin her alt kümesi de öyledir.

Değiştirme aksiyomu için $I$ ve $J$, $\lvert I \rvert < \lvert J \rvert$ olan kobağımsız kümeler olsun. $B'$, $E \setminus J$'de bir taban olsun. $B' \setminus I$ kümesi bağımsızdır. $E \setminus I$ bir taban içerdiğinden $B' \setminus I$'yı $E \setminus I$ içinde bir $B$ tabanına genişletebiliriz. $J \setminus I \subseteq B$ olduğunu varsayın. $J \setminus I$ ve $B' \setminus I$ kümeleri ayrıktır ve $B' \cap I \subseteq I \setminus J$'dir. Demek ki
$$ \lvert B \rvert \ge \lvert J \setminus I \rvert + \lvert B' \setminus I \rvert \ge \lvert J \setminus I \rvert + \lvert B' \rvert - \lvert I \setminus J \rvert > \lvert B' \rvert , $$
olur ve bu, iki taban için olanaksızdır. Demek ki $e \notin B$ olan bir $e \in J \setminus I$ elemanı vardır. O zaman $B \subseteq E \setminus (I + e)$'dir ve $I + e$ kobağımsızdır.

Demek ki kobağımsız kümeler bir $M^*$ matroidi oluşturur. Bir küme ancak ve ancak bir $E \setminus B$'nin içindeyse kobağımsızdır ve bütün bu kümelerin büyüklüğü aynıdır. Demek ki bunlar $M^*$'ın tabanlarıdır. İki kez tümleyen alırsak yine $M$'nin tabanlarını elde ederiz.

Rank için $S \subseteq E$ olsun. $S$'nin en büyük kobağımsız alt kümeleri, $\lvert S \cap B \rvert$'si olabildiğince küçük olan $S \setminus B$ kümeleridir. $\lvert S \cap B \rvert = r(E) - \lvert B \setminus S \rvert$ ve $\lvert B \setminus S \rvert \le r(E \setminus S)$'dir. Eşitlik olabilir: $E \setminus S$'nin maksimal bir bağımsız alt kümesini bir tabana genişletin. Demek ki $\lvert S \cap B \rvert$'nin en küçük değeri $r(E) - r(E \setminus S)$'dir ve @eq:mati-dual-rank çıkar.
:::

::: example ex:mati-k4-dual (Kendi duali olan bir matroid)
$K_4$'ün her ayrıtına karşısındaki ayrıtın adını verin: $12$ ile $34$ yer değiştirir, $13$ ile $24$ ve $14$ ile $23$ de öyle. $12, 13, 14$ yıldızı $34, 24, 23$ olur ve bu bir üçgendir. Dual matroidin tabanları, yıldızlar dışında üç ayrıtlı bütün kümelerdir. Yeni adlarla bunlar, üçgenler dışında üç ayrıtlı bütün kümelerdir. Demek ki $M(K_4)^*$, elemanlarının adları başka olan $M(K_4)$'tür.

Rank formülünü $S = \{12, 13, 14\}$ yıldızı için kontrol edin. Geri kalan, rankı 2 olan bir üçgendir, dolayısıyla $r^*(S) = 3 + 2 - 3 = 2$'dir. Yıldız, dual matroidin bir devresidir.
:::

Hiçbir tabanda olmayan bir eleman bir ilmektir. *Her* tabanda olan bir eleman $M^*$'ın bir ilmeğidir ve ona [koilmek]{.idx} deriz. Bir çizgede koilmekler köprülerdir. $M^*$'ın devreleri, $M$'nin her tabanıyla kesişen ve böyle bir has alt kümesi olmayan kümelerdir. Bağlantılı bir çizgede bunlar, yukarıdaki yıldız gibi, çıkarılması çizgeyi bağlantısız yapan minimal ayrıt kümeleridir.

## Düzlem çizgeleri

Bir düzlem çizgesi için bu eş çizilebilir. Bağlantılı bir $G$ düzlem çizgesinin $G^*$ dual çizgesini anımsayın (@def:kur-dual): $G$'nin her yüzünde bir köşesi ve $G$'nin her $e$ ayrıtı için, $e$'yi kesen bir $e^*$ ayrıtı vardır. @fig:mati-dual bir örnek gösterir.

::: figure fig:mati-dual {fig=c7-mati-dual width=0.75}
Bir düzlem çizgesi (düz çizgiler, yuvarlak köşeler) ve dual çizgesi (kesikli çizgiler, biri dışarıda olan kare köşeler). Kalın düz ayrıtlar bir $T$ kapsayan ağacıdır. Kalın kesikli ayrıtlar $T$'de olmayan ayrıtları keser ve dual çizgenin bir kapsayan ağacını oluşturur.
:::

Çizgenin 5 köşesi, 7 ayrıtı ve 4 yüzü vardır. Kapsayan ağacın 4 ayrıtı vardır ve öbür 3 ayrıtı dual çizgenin bir kapsayan ağacı keser. Hiçbir yüz kopuk kalmaz, çünkü $T$'nin onu çevreleyebilecek bir döngüsü yoktur.

::: proposition prop:mati-planar-dual (Bir düzlem çizgesinin duali) {lean="none: needs the faces of plane drawings, which Mathlib does not have"}
$G$, dual çizgesi $G^*$ olan bağlantılı bir düzlem çizgesi olsun. Bir $T$ ayrıt kümesi, ancak ve ancak $e \notin T$ olan $e^*$ ayrıtları $G^*$'ın bir kapsayan ağacını oluşturuyorsa $G$'nin bir kapsayan ağacıdır. Demek ki $M(G)^*$, $e^*$'a $e$ adını verirsek $M(G^*)$ matroididir.
:::

::: proof
$G$'nin $n$ köşesi, $m$ ayrıtı ve $f$ yüzü olsun; demek ki $n - m + f = 2$'dir (@thm:euler-formula). Bir $T$ ayrıt kümesi için $T' = \{e^* : e \notin T\}$ olsun. İki olgu gerekir.

*$T$ bir kapsayan ağaçsa $T'$'nün döngüsü yoktur.* $T'$'deki bir döngü düzlemde kapalı bir çokgendir. $G$'nin bir $e$ ayrıtını tam olarak bir kez keser, dolayısıyla $e$'nin iki ucu onun farklı yanlarındadır (@thm:col-jordan). $T$ ağacında bu uçlar arasında bir yol vardır. Yol çokgeni kesmek zorundadır, ama $T'$'nün ayrıtları $G$'nin yalnızca $T$'de olmayan ayrıtlarıyla kesişir.

*$T'$, $G^*$'ın bir kapsayan ağacıysa $T$'nin döngüsü yoktur.* Bu, rolleri değiştirilmiş aynı gerekçedir. $T$'deki bir döngü kapalı bir çokgendir ve onu kesen bir $e^*$ ayrıtının uçları farklı yanlardadır. $T'$ ağacı, $T$'nin hiçbir ayrıtını kesmeden onları birleştirir.

Şimdi sayın. $T$ bir kapsayan ağaçsa $T'$'nün $m - (n - 1) = f - 1$ ayrıtı vardır ve döngüsü yoktur. $G^*$ çizgesinin $f$ köşesi vardır, dolayısıyla $T'$ bir kapsayan ağaçtır (@prop:tree-forest-edges). Tersine, $T'$, $G^*$'ın bir kapsayan ağacıysa $T$'nin $m - (f - 1) = n - 1$ ayrıtı vardır ve döngüsü yoktur, dolayısıyla $T$, $G$'nin bir kapsayan ağacıdır. Demek ki $M(G)^*$'ın tabanları $M(G^*)$'ın tabanlarıdır.
:::

$G$'nin bir köprüsünün iki yanında aynı yüz vardır, dolayısıyla olması gerektiği gibi $G^*$'ın bir ilmeğine dönüşür. $K_4$ çizgesinin, dışında bir üçgen ve ortasında bir köşe olan düzlemsel bir çizimi vardır ve dual çizgesi yine $K_4$'tür. Düzlemsel olmayan bir çizge için dual matroid yine vardır, ama bir çizgenin matroidi değildir. Bunu Whitney ispatladı ve buna ihtiyacımız yoktur [@oxley2011].

## Minörler

Elemanlarını çıkardığımızda bir matroide ne olur? İki yol vardır. Bir çizgede bir ayrıtı silebilir ya da iki ucunu bir köşede birleştirebiliriz.

::: definition def:mati-minor (Silme ve daraltma)
$M$, $E$ üzerinde, rank fonksiyonu $r$ olan bir matroid ve $S \subseteq E$ olsun.

1. $M \setminus S$ *silme*si, $E \setminus S$ üzerinde, bağımsız kümeleri $M$'nin $S$ ile kesişmeyen bağımsız kümeleri olan matroiddir.
2. $S$'nin maksimal bir bağımsız $K$ alt kümesini seçin. $M / S$ *daraltma*sı, $E \setminus S$ üzerinde, bir $I$ kümesinin ancak ve ancak $I \cup K$, $M$'de bağımsızsa bağımsız olduğu matroiddir.

Bir matroidden silmelerle ve daraltmalarla elde edilen bir matroide o **matroidin minörü** (minor of a matroid) denir.
:::

Silme için aksiyomlar açıktır ve rank fonksiyonu, $E \setminus S$'nin alt kümeleri üzerinde $r$'dir. Daraltma için $K$'nin seçiminin önemli olmadığını göstermeliyiz.

::: lemma lem:mati-contraction (Daraltma) {lean="none: Mathlib has the contraction as Matroid.contract"}
$M / S$ daraltması bir matroiddir, $K$'nin seçimine bağlı değildir ve rank fonksiyonu şudur:
$$ r_{M / S}(I) = r(I \cup S) - r(S) \qquad (I \subseteq E \setminus S) . $$ {#eq:mati-contraction-rank}
:::

::: proof
$I \subseteq E \setminus S$ olsun. $K$'yi $I \cup S$ içinde $r(I \cup S)$ elemanlı bir $K \cup I'$ bağımsız kümesine genişletin. $K$, $S$'de maksimal olduğundan $I' \subseteq I$ ve $\lvert I' \rvert = r(I \cup S) - r(S)$'dir. $I'$ kümesi $M / S$'de bağımsızdır. $I$'nın daha büyük hiçbir $I''$ alt kümesi bağımsız değildir, yoksa $K \cup I''$, $I \cup S$'nin $r(I \cup S)$'den çok elemanlı bir bağımsız alt kümesi olurdu. Demek ki $I$'nın $M / S$'de bağımsız olan en büyük alt kümesinin $r(I \cup S) - r(S)$ elemanı vardır. Bu sayı $K$'ye bağlı değildir ve $I$ ancak ve ancak bu sayı $\lvert I \rvert$'ya eşitse bağımsızdır.

Değiştirme aksiyomu için $I, J$, $M / S$'de $\lvert I \rvert < \lvert J \rvert$ olan bağımsız kümeler olsun. O zaman $I \cup K$ ve $J \cup K$, $M$'de bağımsızdır ve $J \cup K$'nin $I \cup K$'de olmayan bir $e$ elemanı $I \cup K$'ye eklenebilir. Bu eleman $J \setminus I$'dadır. Öbür aksiyomlar açıktır.
:::

$e$ bir ilmek değilse $K = \{e\}$ ve $r_{M/e}(I) = r(I + e) - 1$'dir. Bu biçim Kısım 8.5'te gerekir. $e$ bir ilmekse $K = \emptyset$ ve $M / e = M \setminus e$'dir. Burada ve sonra bu işaretlerden sonra $\{e\}$ yerine $e$ yazarız.

Dualite iki işlemin yerini değiştirir: $(M \setminus S)^* = M^* / S$. İspat, iki rank formülüyle bir hesaptır (@exr:mati-dual-minors). Bir düzlem çizgesi için bunu görebiliriz: bir ayrıtı sildiğimizde iki yüz bir yüz olur.

::: check chk:mati-dual
1. $U_{k,n}$ düzgün matroidinin duali nedir?
2. Açılış çizgesinin matroidi için $r^*(\{b, h\})$'yi hesaplayın. Cevap 4 köşesi hakkında ne söyler?
3. Ayrıtları $a, b, c$ olan bir üçgenin $M$ matroidi için $M / a$'nın tabanlarını bulun.
4. $r(E) + r^*(E) = \lvert E \rvert$ olduğunu gösterin. Bağlantılı bir düzlem çizgesi için hangi formülü elde edersiniz?
:::
