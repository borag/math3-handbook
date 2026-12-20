---
title: Noether tamlık bölgelerinde çarpanlara ayırma
source: content/A4-rings/11-noetherian-rings/06-noeth-factorization.md
source_hash: "9baef84a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Çarpanlara ayırmalar vardır

Bölüm 4, her PID'nin bir UFD olduğunu iki adımda ispatladı. İlk adım, @lem:ufd-ascending-principal içindeki zincir koşulundan, indirgenemez elemanlara çarpanlara ayırmaların var olduğunu gösterdi. Zincir koşulunu yalnızca bu adım kullanır, bu yüzden her Noether tamlık bölgesinde işe yarar.

::: proposition prop:noeth-factorization-exists (Çarpanlara ayırmalar vardır)
$R$ bir Noether tamlık bölgesi olsun. $R$'nin sıfırdan farklı ve tersinir olmayan her elemanı, indirgenemez elemanların bir çarpımıdır.
:::

::: proof
$\mathcal{S}$, $a$ sıfırdan farklı, tersinir olmayan ve indirgenemez elemanların çarpımı olmayan bir eleman olmak üzere $(a)$ biçimindeki esas ideallerin kümesi olsun. $\mathcal{S}$'nin boş olmadığını varsayalım. @thm:noeth-equivalent gereğince $\mathcal{S}$'nin bir maksimal elemanı $(a)$ vardır. O zaman $a$ indirgenemez değildir, bu yüzden $a = bc$ yazılır ve $b$ ile $c$ tersinir değildir. İkisi de sıfırdan farklıdır ve $(a) \subseteq (b)$ olur. Bu kapsama kesindir: $(a) = (b)$ olsaydı @prop:ufd-associates-ideal gereğince $a$ ile $b$ ilişkili elemanlar olurdu ve $c$ tersinir olurdu. Aynı şekilde $(a) \subsetneq (c)$ olur. $(a)$'nın maksimalliğinden dolayı $(b)$ ve $(c)$ ideallerinin ikisi de $\mathcal{S}$ içinde değildir. Yani $b$ ve $c$ indirgenemez elemanların çarpımıdır, dolayısıyla $a = bc$ de öyledir. Bu, $(a) \in \mathcal{S}$ olmasıyla çelişir.
:::

::: lean prop:noeth-factorization-exists
:::

Bu ispat, Bölüm 4'teki ispatın maksimal eleman diliyle yazılmış hâlidir. Yalnızca esas idealleri kullanır, bu yüzden esas ideallerin artan zincirlerinin durduğu her tamlık bölgesinde işe yarar.

## Noether olmak ile UFD olmak farklı koşullardır

Önerme yalnızca varlığı verir, daha fazlasını vermez. $\mathbb{Z}[\sqrt{-5}] \cong \mathbb{Z}[x]/(x^2 + 5)$ halkası @ex:noeth-algebras gereğince bir Noether halkasıdır. Bu yüzden, Bölüm 4'teki norm argümanına gerek kalmadan, bu halkanın sıfırdan farklı ve tersinir olmayan her elemanı indirgenemez elemanların bir çarpımıdır. Ama $6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$ eşitliği, @prop:ufd-sqrt-minus-five gereğince iki farklı çarpanlara ayırma verir, bu yüzden $\mathbb{Z}[\sqrt{-5}]$ bir UFD değildir.

Ters yönde, $F$ bir cisim olmak üzere sonsuz sayıda değişkenli $R = F[x_1, x_2, \dots]$ halkasını alın. @ex:noeth-infinitely-many gereğince bu halka Noether halkası değildir. Ama bir UFD'dir. Her $f$ polinomu sonlu sayıda değişken içerir, bu yüzden bir $F[x_1, \dots, x_n]$ halkasında yer alır ve bu halka @cor:pring-z-ufd gereğince bir UFD'dir. $R$ içinde $f = gh$ ise ve $k > n$ olmak üzere $x_k$, $g$ ya da $h$ içinde görünüyorsa, $g$ ile $h$'yi diğer değişkenlerdeki polinomların tamlık bölgesi üzerinde $x_k$ cinsinden polinomlar olarak düşünün. @prop:pring-degree gereğince bunların $x_k$ cinsinden dereceleri toplanır, bu yüzden $f$ de $x_k$ içerirdi. Yani $f$'nin $R$ içindeki her çarpanlara ayırması $F[x_1, \dots, x_n]$ içinde gerçekleşir. İki halkanın tersinir elemanları sıfırdan farklı sabitlerdir. Böylece $f$'nin $R$ içindeki çarpanlara ayırmaları, onun $F[x_1, \dots, x_n]$ UFD'sindeki çarpanlara ayırmalarıdır ve tek türlüdür.

Bir UFD'de esas ideallerin artan zincirleri durur: $(a) \subsetneq (b)$ kesin adımı indirgenemez çarpanların sayısını azaltır. Ama diğer idealler, $R$ içindeki $(x_1) \subsetneq (x_1, x_2) \subsetneq \cdots$ gibi, durmayan zincirler oluşturabilir. Aşağıdaki tablo bazı halkaları karşılaştırır.

| halka | Noether | UFD | PID |
|---|---|---|---|
| $\mathbb{Z}$, $F[x]$, $\mathbb{Z}[i]$ | evet | evet | evet |
| $\mathbb{Z}[x]$, $F[x, y]$ | evet | evet | hayır |
| $\mathbb{Z}[\sqrt{-5}]$ | evet | hayır | hayır |
| $F[x_1, x_2, \dots]$ | hayır | evet | hayır |

## Zorn lemması olmadan maksimal idealler

@prop:rquo-maximal-exists, Zorn lemması ile her has idealin bir maksimal ideal içinde yer aldığını gösterdi. Bir Noether halkasında bu işi zincir koşulu yapar.

::: proposition prop:noeth-maximal-ideal (Bir Noether halkasında maksimal idealler)
$R$ bir Noether halkası ve $I \neq R$ bir ideal olsun. O zaman $I$, $R$'nin bir maksimal ideali içinde yer alır.
:::

::: proof
$I$'yı içeren has ideallerin kümesi boş değildir, çünkü $I$ bu kümededir. @thm:noeth-equivalent gereğince bu kümenin bir maksimal elemanı $M$ vardır. $M \subsetneq J \subsetneq R$ olan bir $J$ ideali, kümenin daha büyük bir üyesi olurdu. Yani $M$ bir maksimal idealdir.
:::

::: lean prop:noeth-maximal-ideal
:::

@thm:noeth-equivalent ispatı, bağımlı seçim ile bir seçimler dizisi yaptı. Bu, Zorn lemmasının gerektirdiği seçim aksiyomundan daha zayıftır.

::: check chk:noeth-factorization
1. $\mathbb{Z}[x]/(x^2)$ halkası bir Noether halkasıdır. @prop:noeth-factorization-exists bu halka için geçerli midir?
2. $F[x_1, x_2, \dots]$ içinde $(x_1) \subsetneq (x_1, x_2) \subsetneq \cdots$ zinciri hiç durmaz. Bu, çarpanlara ayırmaların varlığıyla neden çelişmez?
3. $\mathbb{Z}[x]$ içinde $(6, x)$ idealini içeren bir maksimal ideal bulun.
:::
