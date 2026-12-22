---
title: "Negatif korelasyon"
source: content/D4-probabilistic-method/08-correlation-inequalities/07-corr-limits.md
source_hash: "0d402a13"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün eşitsizlikleri bir çarpım ölçüsü ya da @thm:corr-fkg teoreminin varsayımını sağlayan bir ölçü gerektirir. Kombinatoriğin birçok rastgele nesnesinin böyle bir dağılımı yoktur. Bu kısım bunların ikisini gösterir ve bölümün ele almadıklarını adlandırır.

## Düzgün dağılımlı kapsayan ağaçlar

$G$, ayrıt kümesi $E$ olan bağlantılı bir çizge ve $T$, $G$'nin bütün kapsayan ağaçları arasından düzgün dağılımla seçilen bir [[spanning-tree|kapsayan ağacı]] olsun. $T$'nin dağılımı $E$'nin alt kümeleri üzerinde bir ölçüdür ve $e \in T$ olayı artandır. @thm:corr-harris teoreminin sonucu bu dağılım için geçerli olsaydı iki ayrıt pozitif korelasyonlu olurdu. Doğru olan bunun tersidir.

::: proposition prop:corr-spanning-tree (Düzgün dağılımlı bir kapsayan ağacın ayrıtları) {lean="none: needs uniform spanning trees and electrical networks; the proof is long"}
$G$ bağlantılı bir çizge, $T$, $G$'nin düzgün dağılımlı rastgele bir kapsayan ağacı ve $e \ne f$, $G$'nin ayrıtları olsun. O zaman
$$ \mathbb{P}(e \in T, \, f \in T) \le \mathbb{P}(e \in T) \, \mathbb{P}(f \in T) . $$ {#eq:corr-spanning-tree}
:::

Önermeyi ispatlamıyoruz. Önerme, kapsayan ağaçların elektrik ağlarıyla betimlenmesinden gelir; bu da G. Kirchhoff'a kadar gider [@kirchhoff1847]. R. Burton ve R. Pemantle 1993'te, verilen $k$ ayrıtın hepsinin $T$'de olması olasılığının simetrik bir $k \times k$ matrisin determinantı olduğunu ispatladı [@burtonpemantle1993]. Matrisin köşegeninde $\mathbb{P}(e \in T)$ sayıları bulunur. $k = 2$ için determinant $\mathbb{P}(e \in T) \, \mathbb{P}(f \in T) - y^2$'dir; burada $y$ köşegen dışındaki elemandır ve @eq:corr-spanning-tree bundan çıkar.

::: example ex:corr-kite (Bir uçurtma)
$G$, $ac$ kirişiyle birlikte $a, b, c, d$ $4$-döngüsü, $e = ab$ ve $f = cd$ olsun. $3$ ayrıtlı $10$ kümenin ikisi bir üçgen içerir, dolayısıyla $G$'nin $8$ kapsayan ağacı vardır (@fig:corr-spanning-tree). $e$ ayrıtı bunların $5$'inde, $f$ de $5$'inde, ikisi birden $3$'ünde bulunur. Demek ki $\mathbb{P}(e \in T, \, f \in T) = 3/8 = 24/64$'tür ve bu, $\mathbb{P}(e \in T) \, \mathbb{P}(f \in T) = 25/64$'ten küçüktür. @thm:corr-fkg gereğince, $T$'nin $E$'nin alt kümeleri üzerindeki dağılımı log-süpermodüler değildir.
:::

::: figure fig:corr-spanning-tree {fig=d4-corr-spanning-tree width=1}
(a) $ac$ kirişiyle birlikte $a, b, c, d$ $4$-döngüsü; $e = ab$ ve $f = cd$ ayrıtları vurgu rengindedir. (b) Onun $8$ kapsayan ağacı: $5$'i $e$'yi, $5$'i $f$'yi, $3$'ü ikisini de içerir, dolayısıyla $3/8 < (5/8)^2$'dir.
:::

## Rastgele mükemmel eşlemeler

@sec:corr-opening kısmı, $G(n, m)$'nin iki ayrıtının negatif korelasyonlu olduğunu gösterdi. Bazı rastgele nesnelerde ise korelasyonun sabit bir işareti yoktur.

::: example ex:corr-matchings ($K_4$'ün mükemmel eşlemeleri)
$[4]$ üzerindeki tam çizgenin üç [[perfect-matching|mükemmel eşlemesi]] vardır: $\{12, 34\}$, $\{13, 24\}$ ve $\{14, 23\}$. $M$, bunların arasından düzgün dağılımla seçilen biri olsun. Her ayrıt $1/3$ olasılıkla $M$'dedir. $12$ ve $13$ ayrıtları bir köşede buluşur, dolayısıyla hiçbir zaman birlikte $M$'de olmazlar ve $0 < 1/9$'dur. $12$ ve $34$ ayrıtları $1/3 > 1/9$ olasılıkla birlikte $M$'dedir.
:::

Demek ki $M$'nin dağılımı için, iki yönün hiçbirinde, bütün artan olay çiftlerinde geçerli olan bir eşitsizlik yoktur.

## Bölümün ele almadıkları

Bölüm 9, @thm:corr-harris teoremini Janson eşitsizliğinin ispatında kullanır. Bölüm 12, eşikleri tanımlamak için yukarı kümeleri ve $\mu_p$ ölçülerini kullanır. İkiden çok olay için negatif bağımlılık ve sürekli dağılımlar için korelasyon eşitsizlikleri kitabın dışındadır.

::: check chk:corr-limits
1. @ex:corr-kite örneğinde $\mathbb{P}(ab \in T, \, ac \in T)$'yi bulun ve $\mathbb{P}(ab \in T) \, \mathbb{P}(ac \in T)$ ile karşılaştırın.
2. @ex:corr-matchings örneğinde birbirinden farklı ayrıtların hangi ikilileri pozitif korelasyonludur?
3. @ex:corr-kite örneğindeki $8$ kapsayan ağaç üzerindeki düzgün ölçünün log-süpermodüler olmadığını doğrudan gösterin. İpucu: birbirinden farklı iki ağaç alın.
:::
