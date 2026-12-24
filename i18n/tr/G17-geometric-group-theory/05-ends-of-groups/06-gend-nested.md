---
title: "İç içe kesimler"
source: content/G17-geometric-group-theory/05-ends-of-groups/06-gend-nested.md
source_hash: "c023f13a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki dar kesim, bir kâğıt üzerindeki iki doğru gibi, birbiriyle çaprazlaşabilir. Biz çaprazlaşmayan kesimlerden oluşan bir aile istiyoruz.

::: definition def:gend-nested (İç içe kesimler)
$A$ ve $B$ kesim olsun. $A \cap B$, $A \cap B^*$, $A^* \cap B$ ve $A^* \cap B^*$ kümelerine $A$ ile $B$'nin *köşe bölgeleri* denir. $A \cap B$ ve $A^* \cap B^*$ köşe bölgeleri *karşılıklıdır*, öteki ikisi de öyledir. En az bir köşe bölgesi boşsa $A$ ile $B$'ye **iç içe kesimler** (nested cuts) denir. Aksi hâlde bunlar *çaprazlaşır*.
:::

Demek ki $A$ ile $B$ ancak ve ancak $A \subseteq B$, $A \subseteq B^*$, $A^* \subseteq B$ ve $A^* \subseteq B^*$ kapsamalarından biri sağlanıyorsa iç içedir. Sonlu bir köşe bölgesi yetmez. Tümleyenlerin köşe bölgeleri de aynı dört kümedir. @fig:gend-corners köşe bölgeleri arasındaki ayrıtları gösteriyor.

::: figure fig:gend-corners {fig=g17-gend-corners width=0.95}
Solda: iki kesim $A$ ve $B$ ile bunların dört köşe bölgesi arasındaki ayrıtlar. $1$-$4$ ayrıtları komşu köşe bölgelerini birleştirir ve @eq:gend-corners eşitsizliğinin her iki yanında birer kez sayılır. $A \cap B$ ve $A^* \cap B^*$ köşe bölgeleri arasındaki $5$ ayrıtı her iki yanda ikişer kez sayılır. Öteki iki köşe bölgesi arasındaki $6$ ayrıtı yalnızca sağda sayılır. Sağda: karşılıklı iki köşe bölgesi $A \cap B$ ve $A^* \cap B^*$ çaprazlaşmaz.
:::

::: lemma lem:gend-corners (Köşe bölgeleri)
1. $A$ ve $B$, sınırları sonlu olan köşe kümeleri ise şu sağlanır:
$$ |\partial(A \cap B)| + |\partial(A \cup B)| \leq |\partial A| + |\partial B| , $$ {#eq:gend-corners}
ve aradaki fark, $A \cap B^*$ ile $A^* \cap B$ arasındaki ayrıtların sayısının iki katıdır.
2. $A$ ve $B$ dar kesim ise, her ikisi de sonsuz olan bir karşılıklı köşe bölgesi çifti vardır. Böyle her çiftin iki köşe bölgesi de dar kesimdir.
:::

::: proof
*Madde 1.* $A \cup B$ kümesi, $A^* \cap B^*$ kümesinin tümleyenidir. Bu yüzden sol yan, $A \cap B$ köşe bölgesinden çıkan ayrıtları ve $A^* \cap B^*$ köşe bölgesinden çıkan ayrıtları sayar. Bir köşe bölgesinin içindeki bir ayrıt iki yanda da sayılmaz. Komşu iki köşe bölgesi, örneğin $A \cap B$ ve $A \cap B^*$ arasındaki bir ayrıt, $\partial A$ ve $\partial B$ kümelerinin yalnız birinde bulunur ve $A \cap B$ ile $A^* \cap B^*$ köşe bölgelerinin yalnız birinden çıkar. Demek ki her iki yanda birer kez sayılır. $A \cap B$ ile $A^* \cap B^*$ arasındaki bir ayrıt solda iki kez, sağda iki kez sayılır. $A \cap B^*$ ile $A^* \cap B$ arasındaki bir ayrıt solda sayılmaz, sağda iki kez sayılır.

*Madde 2.* Dört köşe bölgesinin hepsi sonsuzsa böyle iki çift vardır. Bir köşe bölgesinin sonlu olduğunu varsayalım. $A$'nın ya da $B$'nin yerine tümleyenini koyabiliriz, bu yüzden $A \cap B$ sonlu olsun. O zaman $A$ sonsuz olduğundan $A \cap B^*$ sonsuzdur, $B$ sonsuz olduğundan $A^* \cap B$ sonsuzdur. Bu ikisi karşılıklıdır.

Şimdi $C$ ve $D$, sonsuz olan karşılıklı iki köşe bölgesi olsun. Gerekirse $B$ yerine $B^*$ koyduktan sonra $C = A \cap B$ ve $D = A^* \cap B^*$ olur. $C$'nin tümleyeni $D$'yi içerir, bu yüzden $C$ bir kesimdir. Aynı biçimde $D$ de bir kesimdir. Demek ki $|\partial C| \geq k$ ve $|\partial D| \geq k$ olur. Madde 1 gereğince $|\partial C| + |\partial D| \leq 2k$ sağlanır. Öyleyse her ikisi de $k$'ye eşittir.
:::

İki dar kesim çaprazlaşırsa, onların yerine ayrık olan karşılıklı iki köşe bölgesini koyabiliriz. Bunun bir ilerleme sağladığını görmek için çaprazlaşmaları sayarız. Bir $A$ dar kesimi için $m(A)$, $A$ ile çaprazlaşan dar kesimlerin sayısı olsun.

::: theorem thm:gend-nested (Çaprazlaşma sayısı en küçük olan dar kesimler)
$X$, en az iki ucu olan yerel sonlu bir çizge olsun.

1. Her $A$ dar kesimi için $m(A)$ sayısı sonludur.
2. $\mathcal{M}$, $m(A)$ sayısının olabildiğince küçük olduğu $A$ dar kesimlerinin kümesi olsun. $\mathcal{M}$ içindeki herhangi iki kesim iç içedir.
3. $A \in \mathcal{M}$ ise $A^* \in \mathcal{M}$ olur ve $X$'in her $g$ otomorfizması için $gA \in \mathcal{M}$ olur.
:::

::: proof
*Madde 1.* Bağlantılı olan ve $\partial A$ kümesinin bütün ayrıtlarının uç noktalarını içeren sonlu bir $K$ köşe kümesi seçelim. $B$, $A$ ile çaprazlaşan bir dar kesim olsun. İddiamız, $\partial B$ kümesinin $K$'nin iki köşesi arasındaki bir ayrıtı içerdiğidir. İçermiyorsa, $K$ bağlantılı olduğundan $K$ ya $B$'nin ya da $B^*$'ın içindedir. $K \subseteq B$ olsun. Öteki durum, $B$ ile $B^*$ yer değiştirince aynıdır. @prop:gend-connected-sides gereğince $B^*$ kümesi bağlantılıdır ve $\partial A$ kümesinin hiçbir ayrıtının hiçbir uç noktasını içermez. Bu yüzden $B^*$ ya $A$'nın ya da $A^*$'ın içindedir. O zaman bir köşe bölgesi boştur ve $A$ ile $B$ çaprazlaşmaz. Bu, iddiayı ispatlar. $K$'nin köşeleri arasında yalnızca sonlu sayıda ayrıt vardır ve @lem:gend-finitely-many gereğince bunların her biri yalnızca sonlu sayıda $B$ dar kesimi için $\partial B$ içindedir.

*Madde 2.* $A, B \in \mathcal{M}$ kesimlerinin çaprazlaştığını varsayalım. @lem:gend-corners gereğince dar kesim olan karşılıklı iki köşe bölgesi vardır. Gerekirse $B$ yerine $B^*$ koyduktan sonra bunlar $C = A \cap B$ ve $D = A^* \cap B^*$ olur. Her $E$ dar kesimi için çaprazlaşmaları karşılaştıralım.

- *$E$, $C$ ya da $D$ ile çaprazlaşıyorsa $A$ ya da $B$ ile çaprazlaşır.* $E$ hem $A$ ile hem de $B$ ile iç içe olsun. $E$ ya da $E^*$, $A^*$'ın ya da $B^*$'ın içindeyse $C$'den ayrıktır ve $E$ ile $C$ iç içedir. Aksi hâlde $E, E^*$ kümelerinden biri $A$'nın içindedir ve bunlardan biri $B$'nin içindedir. İkisi aynı küme ise bu küme $C$'nin içindedir. Farklı iseler, diyelim ki $E \subseteq A$ ve $E^* \subseteq B$ ise, $A^* \subseteq E^* \subseteq B$ olur. O zaman $D = \emptyset$ olur ki bu yanlıştır. Demek ki $E$ ile $C$ iç içedir. $A, B$ yerine $A^*, B^*$ konarak yapılan aynı akıl yürütme, $E$ ile $D$'nin iç içe olduğunu gösterir.
- *$E$, hem $C$ hem de $D$ ile çaprazlaşıyorsa hem $A$ hem de $B$ ile çaprazlaşır.* $E$, $A$ ile iç içe olsun. $E$ ya da $E^*$, $A$'nın içindeyse $D$'den ayrıktır. $E$ ya da $E^*$, $A^*$'ın içindeyse $C$'den ayrıktır. Demek ki $E$ her ikisiyle birden çaprazlaşmaz. Aynısı $B$ için de geçerlidir.

Demek ki her $E$ için, $C, D$ kesimlerinden $E$ ile çaprazlaşanların sayısı, $A, B$ kesimlerinden $E$ ile çaprazlaşanların sayısını aşmaz. $E = A$ kesimi $B$ ile çaprazlaşır, $C \subseteq A$ ile ve $D \subseteq A^*$ ile ise iç içedir. Bu yüzden $E = A$ için bu sayı kesin olarak daha küçüktür. Madde 1 gereğince bütün bu sayılar sonludur, dolayısıyla şu elde edilir:
$$ m(C) + m(D) < m(A) + m(B) . $$ {#eq:gend-crossings}
$m(C), m(D)$ sayılarından biri, en küçük değer olan $m(A) = m(B)$ sayısından küçüktür. Bu bir çelişkidir.

*Madde 3.* $A$ ve $A^*$ kesimlerinin her $B$ ile köşe bölgeleri aynıdır, bu yüzden $m(A^*) = m(A)$ olur. Bir otomorfizma dar kesimleri dar kesimlere, çaprazlaşmaları çaprazlaşmalara götürür.
:::

@ex:gend-narrow içindeki çizgelerde çaprazlaşan iki dar kesim yoktur, bu yüzden $\mathcal{M}$ bütün dar kesimlerden oluşur. Sıradaki örnekte çaprazlaşmalar vardır.

::: example ex:gend-crossing (Çaprazlaşan dar kesimler)
$\mathbb{Z}$ doğrusunun her ayrıtının yerine bir kare koyalım: köşeler, $n \in \mathbb{Z}$ için $v_n$, $a_n$ ve $b_n$ olsun; $v_n$ ile $v_{n+1}$, $a_n$ üzerinden ve $b_n$ üzerinden geçen iki yolla birleştirilsin. Bir kesim, bir karenin her iki yolunu da kesintiye uğratmak zorundadır, bu yüzden $k = 2$ olur. Her karede, her yoldan bir ayrıt dört farklı biçimde seçilebilir. Demek ki çizgede her kare için dört $A, A^*$ dar kesim çifti vardır. Böyle bir kesimi iki ayrıtının yeriyle adlandıralım, örneğin $a_n$ üzerinden geçen yoldaki birinci ayrıt ve $b_n$ üzerinden geçen yoldaki ikinci ayrıt için $(1, 2)$ diyelim. O zaman $(1, 2)$ ile $(2, 1)$ çaprazlaşır. Bunların köşe bölgeleri, bütün ötekilerle iç içe olan $(1, 1)$ ve $(2, 2)$ kesimlerini verir. Demek ki $(1, 2)$ ve $(2, 1)$ için $m = 2$ olur, çünkü kesim de tümleyeni de sayılır; $(1, 1)$ ve $(2, 2)$ için ise $m = 0$ olur. $\mathcal{M}$ kümesi, iki ayrıtı bir $v_n$ köşesinde buluşan kesimlerden oluşur.
:::

::: check chk:gend-nested
1. $\{ x \geq 0 \} \cup \{ -3 \}$ ve $\{ x \geq -1 \}$ kümelerinin $\mathbb{Z}$'nin çaprazlaşan kesimleri olduğunu gösterin. Hangi köşe bölgeleri sonludur?
2. $A \subseteq B$ kesim olsun. Hangi köşe bölgesi boştur? @eq:gend-corners bir eşitlik midir?
3. Madde 1'in ispatı, $B$'nin yalnızca bir kesim değil, dar bir kesim olduğunu nerede kullanır?
:::
