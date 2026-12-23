---
title: "Tamlık"
source: content/G7-algebraic-varieties/12-spaces-with-functions/05-vspc-complete.md
source_hash: "00a151d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tam varyeteler

Bölüm 3'ün tanımı yalnızca çarpımları gerektirir, dolayısıyla her varyete için geçerlidir. Her $Y$ varyetesi için $X \times Y \to Y$ izdüşümü kapalı kümeleri kapalı kümelere gönderiyorsa $X$ varyetesi *tamdır*. $Y$ afin varyetelerini test etmek yeter: $Y$'nin bir alt kümesinin, bir afin açık örtünün her kümesiyle kesişimi o kümede kapalı ise alt küme kapalıdır. Demek ki kuazi projektif $X$ için bu eski tanımdır ve projektif varyeteler tamdır (@thm:mrat-complete).

::: proposition prop:vspc-complete (Tam varyetelerin görüntüleri) {lean="none: Mathlib has no complete varieties as spaces with functions, so their closed subsets and images have no statement there"}
$X$ bir tam varyete olsun.

1. $X$'in her kapalı alt kümesi tamdır.
2. $\varphi : X \to Y$, bir $Y$ varyetesine bir morfizma ise $\varphi(X)$, $Y$ içinde kapalıdır ve $\varphi(X)$ tamdır.
3. $X$ indirgenemez ise $X$ üzerindeki her regüler fonksiyon sabittir.
:::

::: proof
1. $Z$, $X$ içinde kapalı ise $Z \times Y$'nin kapalı bir alt kümesi $X \times Y$ içinde kapalıdır.
2. $\varphi(X)$ kümesi, $\varphi$'nin grafiğinin $X \times Y \to Y$ izdüşümü altındaki görüntüsüdür. Grafik @prop:vspc-separated gereğince kapalıdır, dolayısıyla görüntüsü kapalıdır. $T$ bir varyete ve $C \subseteq \varphi(X) \times T$ kapalı olsun. $C$'nin $X \times T$ içindeki ters görüntüsü kapalıdır ve $T$ içindeki görüntüsü $C$'ninkiyle aynıdır. Demek ki bu görüntü kapalıdır.
3. Bir regüler fonksiyon bir $X \to \mathbb{A}^1 \subseteq \mathbb{P}^1$ morfizmasıdır. 2. madde gereğince görüntüsü $\mathbb{P}^1$ içinde kapalıdır. İndirgenemezdir ve $\infty$'u içermez, dolayısıyla bir noktadır.
:::

## Varyeteler projektif olanlardan ne kadar uzaktır?

Heisuke Hironaka, boyutu $3$ olan, tam ve pürüzsüz, projektif olmayan varyeteler buldu ve @exr:vspc-hironaka bunlardan birini yapıştırmayla kurar. Ama ispatlamadığımız iki teorem farkın büyük olmadığını söyler.

*Chow lemması* [@hartshorne1977, Alıştırma II.4.10]. $X$ indirgenemez bir tam varyete olsun. İndirgenemez bir $X'$ projektif varyetesi ve $X$'in boş olmayan açık bir alt kümesi üzerinde bir izomorfizma olan örten bir $X' \to X$ morfizması vardır.

*Nagata teoremi* [@nagata1962b]. Her varyete, bir tam varyetenin açık bir alt kümesine izomorftur.

Pürüzsüz eğriler için hiçbir fark yoktur.

::: proposition prop:vspc-curves (Tam ve pürüzsüz eğriler projektiftir) {lean="none: Mathlib has no complete varieties as spaces with functions and no smooth projective curves as such varieties, so this statement is not there"}
$C$, boyutu $1$ olan, indirgenemez, pürüzsüz bir tam varyete olsun. O zaman $C$ pürüzsüz bir projektif eğriye izomorftur.
:::

::: proof
$K = k(C)$ olsun. $k$ üzerinde aşkınlık derecesi $1$ olan sonlu üreteçli bir cisimdir. @thm:cdiv-model gereğince $k(C') \cong K$ olan pürüzsüz bir $C'$ projektif eğrisi vardır. Bu izomorfizmayı bir eşitlik olarak görelim.

*Bir $\varphi : C \to C'$ morfizması.* $U_1, \dots, U_r$, $C$'yi örten, boş olmayan afin açık kümeler olsun. Her $U_i$ indirgenemezdir, pürüzsüzdür ve boyutu $1$'dir ve $k(U_i) = K = k(C')$'dür. @thm:mrat-function-fields gereğince cisimlerin eşitliği bir $U_i \dashrightarrow C'$ birasyonel dönüşümüne aittir ve @prop:cdiv-extend gereğince bu dönüşüm bir $\varphi_i : U_i \to C'$ morfizmasıdır. $U_i \cap U_j$ üzerinde $\varphi_i$ ve $\varphi_j$ morfizmaları cisimlerin aynı homomorfizmasına aittir, dolayısıyla boş olmayan bir açık küme üzerinde çakışırlar. $C'$ ayrılmış olduğundan $U_i \cap U_j$ üzerinde çakışırlar. Birlikte bir $\varphi : C \to C'$ morfizması verirler. Görüntüsü yoğundur ve @prop:vspc-complete gereğince kapalıdır, dolayısıyla $\varphi$ örtendir.

*Yerel halkalar.* $p \in C$ ve $q = \varphi(p)$ olsun. O zaman $\mathcal{O}_{C',q} \subseteq \mathcal{O}_{C,p} \subsetneq K$'dir. $\mathcal{O}_{C',q}$ halkası $K$'nin bir ayrık değerleme halkasıdır. @prop:cdiv-points önermesinin ispatındaki son adım, bir ayrık değerleme halkası ile cismi arasında kesin olarak hiçbir halka bulunmadığını gösterir. Demek ki $\mathcal{O}_{C,p} = \mathcal{O}_{C',q}$'dur.

*Bir yerel ters.* $U$, $p$'nin bir afin açık komşuluğu olsun ve $a_1, \dots, a_n$, $k[U]$ halkasını üretsin. Bu fonksiyonlar $\mathcal{O}_{C,p} = \mathcal{O}_{C',q}$ içindedir, dolayısıyla $q$'nun bir $W$ açık komşuluğu üzerinde regülerdirler. $U$'nun denklemlerini sağlarlar, çünkü bu $K$ içinde test edilebilir. Demek ki bir $\beta : W \to U \subseteq C$ morfizması tanımlarlar. $k[U]$'nun bir elemanı ancak ve ancak $\mathcal{O}_{C',q} = \mathcal{O}_{C,p}$'nin maksimal ideali içinde ise $\beta(q)$'da sıfır olur ve bu, $p$'de sıfır olduğu anlamına gelir. Bu nedenle $\beta(q) = p$'dir. $\varphi \circ \beta$ ve $\mathrm{id}_W$ morfizmaları $K$'nin birim dönüşümüne aittir, dolayısıyla boş olmayan bir açık küme üzerinde, o zaman da $W$ üzerinde çakışırlar.

*Son.* $\varphi(p) = \varphi(p') = q$ olduğunu varsayalım ve $\beta$ ve $\beta'$, $\beta(q) = p$ ve $\beta'(q) = p'$ olan yerel tersler olsun. $q$'nun yakınında ikisi de $K$'nin birim dönüşümüne aittir, dolayısıyla boş olmayan bir açık küme üzerinde çakışırlar. $C$ ayrılmış olduğundan $q$'nun yakınında çakışırlar ve $p = \beta(q) = \beta'(q) = p'$ olur. Demek ki $\varphi$ birebir ve örtendir. Tersi her $q$ noktasının yakınında $\beta$'dır ve $\beta$ bir morfizmadır.
:::

$C$ üzerindeki iki koşul da kullanıldı. Tam olmayan $\mathbb{A}^1$ doğrusu için $\varphi$, $\mathbb{P}^1$ içine kapsama dönüşümüdür. $\mathbb{P}^1$'in iki kopyasını tek bir nokta dışında yapıştırırsak $\mathbb{P}^1$ üzerine giden pürüzsüz bir ön varyete elde ederiz ve iki nokta aynı noktaya gider.

::: check chk:vspc-complete
1. $X$, aynı zamanda afin ve indirgenemez olan bir tam varyete olsun. $X$'in bir nokta olduğunu gösterin.
2. $X$ ve $Y$ tam varyeteler olsun. $X \times Y$'nin tam olduğunu gösterin.
3. $C$, tam, indirgenemez, pürüzsüz bir eğri ve $p \in C$ olsun. $C \setminus \{ p \}$ üzerinde regüler olan, sabit olmayan bir $f \in k(C)$ neden vardır?
:::
