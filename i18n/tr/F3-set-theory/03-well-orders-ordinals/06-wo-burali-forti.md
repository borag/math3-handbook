---
title: Ardıllar, limitler ve Burali-Forti paradoksu
source: content/F3-set-theory/03-well-orders-ordinals/06-wo-burali-forti.md
source_hash: "0af95dd5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her doğal sayının bir sonraki sayısı vardır. Her ordinalin de vardır, bu yüzden ordinallerin doğrusu hiç bitmez. Ama bu doğruda $\omega$ gibi noktalar da vardır ve hiçbir ordinal bu noktaların hemen öncesinde gelmez. Bu kısım ordinalleri üç türe ayırır, sonra ordinallerin bir küme oluşturamayacak kadar çok olduğunu gösterir.

## Ardıllar

::: definition def:wo-successor (Ardıl ordinal)
Bir $\alpha$ ordinalinin *ardılı* $\alpha + 1 = \alpha \cup \{\alpha\}$ kümesidir. Bir $\beta$ ordinali, bir $\alpha$ ordinali için $\beta = \alpha + 1$ ise bu ordinale **ardıl ordinal** (successor ordinal) denir.
:::

::: lean def:wo-successor
:::

::: proposition prop:wo-successor-least (Ardıl, bir sonraki ordinaldir)
Her $\alpha$ ordinali için $\alpha + 1$ kümesi bir ordinaldir, $\alpha < \alpha + 1$ olur ve $\alpha < \beta < \alpha + 1$ koşulunu sağlayan bir $\beta$ ordinali yoktur.
:::

::: proof
$\alpha \cup \{\alpha\}$ kümesi ordinallerden oluşan bir kümedir. Geçişkendir: $\alpha$'nın bir elemanının elemanları $\alpha$ içindedir ve $\alpha$'nın elemanları $\alpha \cup \{\alpha\}$ içindedir. Dolayısıyla @prop:wo-sup gereğince bir ordinaldir. $\alpha$'yı içerir, bu yüzden $\alpha < \alpha + 1$ olur. $\beta \in \alpha + 1$ ise $\beta \in \alpha$ ya da $\beta = \alpha$ olur, yani $\beta \le \alpha$. Dolayısıyla bu ikisinin arasında kalan bir $\beta$ yoktur.
:::

::: lean prop:wo-successor-least
:::

Bir $n$ doğal sayısı için ardıl $n \cup \{n\}$, Bölüm 2'deki gibi $n + 1$'dir. $\omega$'nın ardılı, @ex:wo-order-types içindeki ordinal olan $\omega + 1$'dir. $\alpha \mapsto \alpha + 1$ dönüşümü bire birdir: $\alpha$, $\alpha + 1$'in en büyük elemanıdır, bu yüzden $\alpha + 1$'den geri okunabilir.

## Limitler

::: definition def:wo-limit (Limit ordinal)
Ne $0$ ne de bir ardıl ordinal olan bir ordinale **limit ordinal** (limit ordinal) denir.
:::

::: lean def:wo-limit
:::

::: proposition prop:wo-three-kinds (Sıfır, ardıl ya da limit)
Her $\alpha$ ordinali şunlardan tek biridir: $0$, bir ardıl ordinal, bir limit ordinal. Ayrıca:

1. $\alpha$ ancak ve ancak bir en büyük $\beta$ elemanı varsa ardıl ordinaldir ve bu durumda $\alpha = \beta + 1$ olur;
2. $\alpha$ ancak ve ancak $\alpha \ne 0$ ve $\alpha = \sup \alpha$ ise, yani her $\beta < \alpha$ için $\beta + 1 < \alpha$ ise limit ordinaldir.
:::

::: proof
Üç tür birbiriyle kesişmez: $0$ bir ardıl değildir, çünkü $\alpha + 1$ kümesi $\alpha$'yı içerir ve limitler geri kalanlar olarak tanımlanmıştır.

1. $\beta + 1$'in en büyük elemanı $\beta$'dır. Tersine, $\beta$, $\alpha$'nın en büyük elemanı olsun. O zaman $\alpha$'nın her elemanı $\le \beta$ olur, yani $\alpha \subseteq \beta + 1$. Ayrıca $\beta \in \alpha$ ve $\beta \subseteq \alpha$ olduğundan $\beta + 1 \subseteq \alpha$ olur. Böylece $\alpha = \beta + 1$.
2. $\alpha \ne 0$ olsun. $\sup \alpha = \bigcup \alpha$ birleşimi, @prop:wo-sup gereğince $\alpha$'nın elemanlarının en küçük üst sınırıdır. $\alpha$'nın bir en büyük elemanı $\beta$ varsa $\sup \alpha = \beta \ne \alpha$ olur. Yoksa her $\beta < \alpha$ için $\beta < \gamma < \alpha$ koşulunu sağlayan bir $\gamma$ vardır, dolayısıyla $\beta + 1 \le \gamma < \alpha$ olur. $\alpha$'nın elemanlarının $\alpha$'nın altında bir üst sınırı yoktur ve $\sup \alpha = \alpha$ olur.
:::

::: lean prop:wo-three-kinds
:::

::: example ex:wo-limits (Limit ordinaller)
1. En küçük limit ordinal $\omega$'dır. Her doğal sayı $0$ ya da bir ardıldır ve $\omega$'nın en büyük elemanı yoktur. Sonsuzluk aksiyomunun gerekli olmasının nedeni budur: o olmadan hiçbir limit ordinalin var olması gerekmez.
2. @ex:wo-order-types içindeki $\omega \cdot 2$ ordinali bir limittir ve $\omega$'dan sonraki ilk limittir. İkisinin arasında $\omega + 1, \omega + 2, \dots$ ardılları yer alır.
3. $\omega^2$ ordinali bir limittir; altındaki $m \ge 1$ için $\omega \cdot m$ ordinalleri de öyledir. Bunlar @fig:wo-lex-plane içindeki $(m, 0)$ noktalarıdır.
:::

@fig:wo-successor-limit içindeki resim üç türü çizer. Üç durum Bölüm 4'te geri gelir: ordinaller üzerinde bir tümevarım ya da özyineleme, $0$'ı, ardılları ve limitleri ayrı durumlar olarak ele alır. Bir $\lambda$ limitinde değer, $\lambda$'nın altındaki bütün değerlerden, çoğu zaman bir supremum olarak kurulur.

::: figure fig:wo-successor-limit {fig=f3-wo-successor-limit width=0.95}
$\omega \cdot 2 + 3$'e kadar olan ordinaller. Küçük noktalar $0$ ve ardıl ordinallerdir. Halkalar $\omega$ ve $\omega \cdot 2$ limit ordinalleridir: $\omega$'nın her kopyası bir halkaya doğru yığılır ve hiçbir nokta halkanın hemen öncesinde gelmez.
:::

## Burali-Forti paradoksu

Ordinallerden oluşan her $S$ kümesinin @prop:wo-sup gereğince bir $\sup S$ supremumu vardır ve bu durumda $\sup S + 1$, $S$'nin her elemanının üstünde bir ordinaldir. Dolayısıyla hiçbir ordinal kümesi bütün ordinalleri eleman olarak içermez.

::: theorem thm:wo-burali-forti (Burali-Forti)
Elemanları bütün ordinaller olan ve yalnızca onlar olan bir küme yoktur. Daha güçlü olarak, bütün ordinalleri içeren bir küme yoktur.
:::

::: proof
$\Omega$, bütün ordinalleri içeren bir küme olsun. Ayırma ile $\mathrm{On} = \{x \in \Omega : x \text{ bir ordinaldir}\}$ kümesi vardır ve bu, bütün ordinallerin kümesidir. Bir ordinalin her elemanı bir ordinal olduğundan (@prop:wo-ordinal-elements) bu küme geçişkendir. @prop:wo-sup gereğince kendisi de bir ordinaldir. Böylece $\mathrm{On} \in \mathrm{On}$ olur, oysa hiçbir ordinal kendisinin elemanı değildir.
:::

::: lean thm:wo-burali-forti
:::

Bu çelişkiye götüren akıl yürütmeye **Burali-Forti paradoksu** (Burali-Forti paradox) denir: ordinaller iyi sıralıdır, bu yüzden bir sıra tipleri vardır ve bu bir ordinaldir. Bu ordinal en büyüğüdür, ama bir ardılı vardır. Her özelliğin bir küme tanımladığı naif küme teorisinde bu akıl yürütme bir çelişkidir. ZFC'de ise bir teoremdir: “$x$ bir ordinaldir” özelliği bir küme tanımlamaz. Bir sınıf tanımlar (@def:zfc-class), yani bütün ordinallerin sınıfını. Bunu $\mathbf{Ord}$ diye yazarız ve @fig:wo-burali-forti içindeki resim onu çizer.

::: figure fig:wo-burali-forti {fig=f3-wo-burali-forti width=0.95}
Sağ ucu olmayan bir doğru olarak, bütün ordinallerin $\mathbf{Ord}$ sınıfı. Renkli gösterilen ordinal kümesi $S$'nin bir $\sup S$ supremumu vardır ve $\sup S + 1$ ordinali $S$'nin her elemanının üstündedir. Doğru her kümenin ötesine geçerek sürer.
:::

Paradoks, 1897 tarihli makalesinde bu türden bir akıl yürütme bulunan Cesare Burali-Forti'nin adını taşır. Bölüm sonundaki notlar, o makalenin neyi ispatladığını ve akıl yürütmenin bugünkü biçimini nasıl aldığını anlatır.

::: proposition prop:wo-bounded (Ordinal kümeleri sınırlıdır)
Ordinallerden oluşan bir sınıf ancak ve ancak ordinaller arasında bir üst sınırı varsa bir kümedir.
:::

::: proof
Ordinallerden oluşan bir $C$ sınıfı bir küme ise @prop:wo-sup gereğince $\sup C$ bir üst sınırdır. $C$'nin bir $\beta$ üst sınırı varsa $C$'nin her elemanı $\beta + 1$ içindedir ve $C = \{x \in \beta + 1 : x \in C\}$ ayırma ile bir kümedir.
:::

::: lean prop:wo-bounded
:::

@sec:wo-countable içinde bu önermeyi, sayılabilir ordinallerin bir küme oluşturduğunu göstermek için kullanırız. Bölüm 6, onlardan sayılabilir olmayan ilk ordinali kurar.

::: check chk:wo-burali-forti
1. $\omega + 3$ bir ardıl mıdır, bir limit midir? $\omega \cdot 2$ ve $0$ için ne dersiniz?
2. $S = \{\omega + n : n \in \omega\}$ kümesinin her elemanının üstünde olan bir ordinal verin. $\sup S$, $S$ içinde midir?
3. @thm:wo-burali-forti ispatı ayırmayı nerede kullanır?
:::
