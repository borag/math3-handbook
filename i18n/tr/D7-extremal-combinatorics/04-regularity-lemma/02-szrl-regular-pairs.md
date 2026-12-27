---
title: Düzenli ikililer
source: content/D7-extremal-combinatorics/04-regularity-lemma/02-szrl-regular-pairs.md
source_hash: "e5afdd4e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir ikilinin yoğunluğu

::: definition def:szrl-density (Ayrıt yoğunluğu)
$A$ ve $B$, bir $G$ çizgesinin köşelerinden oluşan boş olmayan kümeler olsun. $a \in A$, $b \in B$ olan ve $ab$ bir ayrıt olacak şekildeki $(a, b)$ ikililerinin sayısı için $e(A, B)$ yazarız. $(A, B)$ ikilisinin **ayrıt yoğunluğu** (edge density) şudur:
$$ d(A, B) = \frac{e(A, B)}{\lvert A \rvert \, \lvert B \rvert} . $$
:::

Ayrık kümeler için $e(A, B)$, $A$ ile $B$ arasındaki ayrıtların sayısıdır. Tanım, örtüşen kümelere de izin verir ve o zaman iki ucu da $A \cap B$ içinde olan bir ayrıtı, her sıra için bir kez olmak üzere iki kez sayar. Özel olarak, @thm:handshake gereğince $m$ ayrıtlı bir çizge için $e(V, V) = 2m$ olur. Matriste $e(A, B)$, satırları $A$'nın, sütunları $B$'nin olan bloktaki siyah hücrelerin sayısıdır. Demek ki $0 \le d(A, B) \le 1$ ve $d(A, B) = d(B, A)$ olur.

Basit bir olguyu tekrar tekrar kullanırız. $A$ kümesi $A_1, \dots, A_r$ parçalarına, $B$ kümesi de $B_1, \dots, B_s$ parçalarına ayrılırsa $e(A, B) = \sum_{i, j} e(A_i, B_j)$ olur ve buradan şu çıkar:
$$ d(A, B) = \sum_{i=1}^r \sum_{j=1}^s \frac{\lvert A_i \rvert \, \lvert B_j \rvert}{\lvert A \rvert \, \lvert B \rvert} \, d(A_i, B_j) . $$ {#eq:szrl-density-mean}
Bir bloğun yoğunluğu, parçalarının yoğunluklarının ağırlıklı bir ortalamasıdır.

## Eşit dağılmış gri

::: definition def:szrl-regular-pair (Düzenli ikili)
$\varepsilon > 0$ olsun ve $A$ ile $B$, bir $G$ çizgesinin köşelerinden oluşan boş olmayan kümeler olsun. $\lvert X \rvert \ge \varepsilon \lvert A \rvert$ ve $\lvert Y \rvert \ge \varepsilon \lvert B \rvert$ koşullarını sağlayan bütün $X \subseteq A$ ve $Y \subseteq B$ kümeleri için
$$ \lvert d(X, Y) - d(A, B) \rvert \le \varepsilon $$
ise $(A, B)$ ikilisine **ε-düzenli ikili** (ε-regular pair) denir. İkili $\varepsilon$-düzenli değilse, bu büyüklüklerde olan ve $\lvert d(X, Y) - d(A, B) \rvert > \varepsilon$ eşitsizliğini sağlayan $X$ ve $Y$ kümelerine bir *tanık* denir.
:::

$\varepsilon$ sayısının iki görevi vardır: izin verilen hatadır ve hangi kümelerin hesaba katılacak kadar büyük olduğunu söyler. Bu yüzden $\varepsilon$-düzenli bir ikili, her $\varepsilon' \ge \varepsilon$ için $\varepsilon'$-düzenlidir. Yoğunluklar $[0, 1]$ içinde olduğundan, $\varepsilon \ge 1$ için her ikili $\varepsilon$-düzenlidir. @fig:szrl-regular-pair, yoğunluğu yaklaşık $\frac{1}{2}$ olan iki ikiliyi karşılaştırır.

::: figure fig:szrl-regular-pair {fig=d7-szrl-regular-pair width=0.95}
32 ve 32 köşeli iki $(A, B)$ ikilisi, bir matrisin blokları olarak. Satırlar $A$, sütunlar $B$'dir. (a) Her hücre $\frac{1}{2}$ olasılıkla siyahtır. 1024 hücrenin 517'si siyahtır, bu yüzden yoğunluk 0.505'tir. Çerçeve, her biri 12 köşeli olan ve yoğunluğu 0.528 olan $X$ ve $Y$'yi gösterir. (b) Dörtte birlik iki parça siyahtır, bu yüzden yoğunluk $\frac{1}{2}$'dir. Çerçeve, her biri 12 köşeli olan ve yoğunluğu 1 olan $X$ ve $Y$'yi gösterir.
:::

Aralarında hiç ayrıt olmayan ikililer, bütün ayrıtları içeren ikililer ve iki tekil köşeden oluşan ikililer her $\varepsilon > 0$ için $\varepsilon$-düzenlidir. Şekildeki ikinci ikili hiçbir $\varepsilon < \frac{1}{2}$ için $\varepsilon$-düzenli değildir, çünkü dörtte birlik siyah bir parçanın iki kümesi bir tanıktır. Rastgele bir ikilide bütün büyük kümelerin yoğunluğu yaklaşık olarak aynıdır.

::: example ex:szrl-random (Rastgele bir ikili)
$A$ ve $B$'nin her birinin $k$ köşesi olsun ve her $a \in A$ köşesini her $b \in B$ köşesine, bütün seçimler bağımsız olmak üzere, $\frac{1}{2}$ olasılıkla bağlayalım. $\varepsilon k$ veya daha çok köşesi olan $X$ ve $Y$'yi sabit tutalım. $d(X, Y)$ yoğunluğu, en az $\varepsilon^2 k^2$ bağımsız seçimin ortalamasıdır. @thm:hoeffding gereğince bu yoğunluğun $\frac{1}{2}$ ile farkı, en çok $2 e^{-\varepsilon^4 k^2/2}$ olasılıkla $\frac{\varepsilon}{2}$ sayısından büyüktür. En çok $4^k$ tane $(X, Y)$ ikilisi vardır ve $4^k$, $e^{\varepsilon^4 k^2/2}$ ifadesinden çok daha yavaş büyür. Demek ki sabit $\varepsilon$ ve büyük $k$ için ikili, 1'e yakın bir olasılıkla $\varepsilon$-düzenlidir. Ayrıntılar @exr:szrl-random-pair alıştırmasında istenir.
:::

## Düzenli bir ikilinin büyük parçaları

Düzenli bir ikilinin büyük bir parçası, biraz daha kötü bir parametreyle yine düzenlidir. Buna dilimleme denir.

::: lemma lem:szrl-slicing (Dilimleme)
$0 < \varepsilon \le \alpha \le 1$ olsun ve $(A, B)$, $\varepsilon$-düzenli bir ikili olsun. $A' \subseteq A$ ve $B' \subseteq B$ kümeleri $\lvert A' \rvert \ge \alpha \lvert A \rvert$ ve $\lvert B' \rvert \ge \alpha \lvert B \rvert$ koşullarını sağlasın. O zaman $\lvert d(A', B') - d(A, B) \rvert \le \varepsilon$ olur ve $(A', B')$ ikilisi $\varepsilon' = \max \left( \frac{\varepsilon}{\alpha}, 2 \varepsilon \right)$ için $\varepsilon'$-düzenlidir.
:::

::: proof
$\alpha \ge \varepsilon$ olduğundan birinci iddia tanımın kendisidir. İkincisi için $X \subseteq A'$ ve $Y \subseteq B'$ kümeleri $\lvert X \rvert \ge \varepsilon' \lvert A' \rvert$ ve $\lvert Y \rvert \ge \varepsilon' \lvert B' \rvert$ koşullarını sağlasın. O zaman $\lvert X \rvert \ge \frac{\varepsilon}{\alpha} \cdot \alpha \lvert A \rvert = \varepsilon \lvert A \rvert$ ve aynı şekilde $\lvert Y \rvert \ge \varepsilon \lvert B \rvert$ olur. Demek ki $\lvert d(X, Y) - d(A, B) \rvert \le \varepsilon$. Birinci iddiayla birlikte, $d(X, Y)$ ile $d(A', B')$ arasındaki fark en çok $2 \varepsilon \le \varepsilon'$ olur.
:::

Örneğin $(A, B)$ 0.01-düzenli olsun. $A$ ve $B$'nin yarıları 0.02-düzenli bir ikili oluşturur. Köşelerin onda birini içeren parçalar 0.1-düzenli bir ikili oluşturur ve bu ikilinin yoğunluğunun $d(A, B)$ ile farkı yine en çok 0.01'dir. $\varepsilon \lvert A \rvert$ sayısından küçük parçalar hakkında hiçbir şey bilmeyiz.

## Derecelerin çoğu tipiktir

Yoğunluğu $d$ olan bir ikilide $A$'nın bir köşesinin $B$'de ortalama $d \lvert B \rvert$ komşusu vardır. Düzenli bir ikilide hemen hemen bütün köşeler bu sayıya yakındır; bu, $B$'nin büyük bir alt kümesindeki komşular için bile geçerlidir. Bir $v$ köşesi için $N(v)$, komşularının kümesi olsun.

::: lemma lem:szrl-degrees (Tipik dereceler)
$(A, B)$, yoğunluğu $d$ olan $\varepsilon$-düzenli bir ikili olsun ve $Y \subseteq B$ kümesi $\lvert Y \rvert \ge \varepsilon \lvert B \rvert$ koşulunu sağlasın. O zaman $\varepsilon \lvert A \rvert$ sayısından az sayıda $a \in A$ köşesi $\lvert N(a) \cap Y \rvert < (d - \varepsilon) \lvert Y \rvert$ eşitsizliğini sağlar ve $\varepsilon \lvert A \rvert$ sayısından az sayıda $a \in A$ köşesi $\lvert N(a) \cap Y \rvert > (d + \varepsilon) \lvert Y \rvert$ eşitsizliğini sağlar.
:::

::: proof
$X$, birinci özelliği taşıyan köşelerin kümesi olsun. $X$ boş değilse $e(X, Y) = \sum_{a \in X} \lvert N(a) \cap Y \rvert < (d - \varepsilon) \lvert X \rvert \, \lvert Y \rvert$ olur, bu yüzden $d(X, Y) < d - \varepsilon$. Düzenli ikili tanımı gereğince $\lvert X \rvert < \varepsilon \lvert A \rvert$ olur. İkinci iddianın ispatı aynıdır.
:::

Uygulamaların çoğu bu lemmayla başlar. Bölüm 5 onu sayma lemması için kullanır.

::: pitfall pit:szrl-small-sets (Tekil köşeler kötü olabilir)
Düzenli bir ikili, küçük kümeler hakkında ve tekil bir köşe hakkında hiçbir şey söylemez. 100 ve 100 köşeli bir tam ikili alın ve bir $a$ köşesindeki 100 ayrıtın hepsini silin. Yeni ikilinin yoğunluğu 0.99'dur. Bu ikili 0.1-düzenlidir, çünkü $a$, en az 10 köşeli bir $X$ kümesinin en çok onda biridir ve bu yüzden her $Y$ için $d(X, Y) \ge 0.9$ olur. Ama $a$'nın hiç komşusu yoktur. Düzenli ikililerle yapılan bir akıl yürütme, önce dereceleri kötü olan köşeleri çıkarmalıdır.
:::

::: check chk:szrl-regular-pairs
1. $A$ ve $B$'nin her birinin 4 köşesi olsun ve aralarındaki ayrıtlar bir mükemmel eşleme oluştursun. $d(A, B)$ değerini bulun ve ikilinin $\frac{1}{4}$-düzenli olmadığını gösteren bir tanık bulun.
2. @eq:szrl-density-mean eşitliğini yoğunluğun tanımından ispatlayın.
3. $(A, B)$ ikilisi 0.05-düzenlidir, yoğunluğu 0.6'dır ve $\lvert A \rvert = \lvert B \rvert = 1000$ olur. $Y \subseteq B$ kümesinin 200 köşesi olsun. $A$'da olup $Y$'de 110'dan az komşusu olan köşelerin sayısı hakkında ne söyleyebilirsiniz? $Y$'nin 40 köşesi varsa ne söyleyebilirsiniz?
:::
