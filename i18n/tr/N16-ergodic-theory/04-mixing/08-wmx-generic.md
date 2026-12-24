---
title: "Tipik olan nedir?"
source: content/N16-ergodic-theory/04-mixing/08-wmx-generic.md
source_hash: "efec9cfa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir dönüşümü plansız seçerseniz bu özelliklerden hangilerini taşır? Bu kısım bilinenleri ispatsız ifade eder.

$G$, $[0, 1)$'in $m$'yi koruyan tersinir dönüşümlerinin kümesi olsun; hemen her yerde çakışan dönüşümler aynı sayılır. Her $A$ Borel kümesi için $m(T_jA \mathbin{\triangle} TA) \to 0$ ise $G$'nin zayıf topolojisinde $T_j \to T$ olduğunu söyleriz. Bu, $G$ üzerindeki tam bir metriğin yakınsamasıdır, dolayısıyla Baire teoremi gereğince yoğun açık kümelerin sayılabilir bir kesişimi yoğundur (@thm:baire-category). Böyle bir kesişim bir [[g-delta-set|$G_\delta$ kümesidir]]. Tümleyeni böyle bir kesişim içeren bir küme [[meagre-set|birinci kategoridendir]].

::: theorem thm:wmx-generic (Halmos, Rokhlin)
Zayıf topolojiyle $G$ içinde zayıf karıştırıcı dönüşümler yoğun bir $G_\delta$ kümesidir [@halmos1944] ve karıştırıcı dönüşümler birinci kategoriden bir kümedir [@rokhlin1948].
:::

Demek ki bu anlamda dönüşümlerin çoğu Chacon dönüşümü gibidir: zayıf karıştırıcıdır ve karıştırıcı değildir. @exr:wmx-halmos birinci yarıyı ispatlar. Alışılmış örneklerin birçoğu karıştırıcıdır, dolayısıyla tipik değildir.

İki bilardo böyle örneklerdir. Birincisinde bir top, yuvarlak engelleri olan düz bir simit üzerinde hareket eder. Sinai, kenarı her noktada topa doğru bükülen böyle masaları inceledi. Bunların ergodik olduğunu ve karıştırmayı gerektiren bir özelliği taşıdığını ispatladı [@sinai1970]. İkincisi, @fig:apm-stadium içindeki stadyumdur: iki doğru parçasıyla birleştirilmiş iki yarım çember. Kenarı öbür yöne bükülür. Bunimovich, onun da ergodik ve karıştırıcı olduğunu ispatladı [@bunimovich1979].

Her karıştırıcı sistem $3$. mertebeden karıştırıcı mıdır? Aralık 2026 itibarıyla hakem değerlendirmesinden geçmiş bir yanıt bilinmemektedir (@sec:wmx-orders). Bu bölümün örnekleri için yanıt evettir.

::: check chk:wmx-generic
1. $R_\alpha$, $[0, 1)$'in bir dönmesi olsun ve $\alpha_j \to \alpha$ olsun. Zayıf topolojide $R_{\alpha_j} \to R_\alpha$ olur mu?
2. $G$ içinde bir küme ile tümleyeninin ikisi de yoğun $G_\delta$ kümeleri olabilir mi?
:::
