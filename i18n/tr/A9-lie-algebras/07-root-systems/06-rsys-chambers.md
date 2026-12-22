---
title: "Weyl odaları"
source: content/A9-lie-algebras/07-root-systems/06-rsys-chambers.md
source_hash: "88a8e293"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Farklı düzenli vektörler aynı tabanı verebilir. Şimdi bunun tam olarak ne zaman olduğunu görürüz.

## Aynalar arasındaki bölgeler

$\alpha \in \Phi$ için $P_\alpha = \{v \in E : (v, \alpha) = 0\}$, $s_\alpha$'nın aynası olsun. Bu, $E$'nin bir hiperdüzlemidir ve $P_{-\alpha} = P_\alpha$'dır. Bir vektör ancak ve ancak $P_\alpha$'ların hiçbirinin üzerinde değilse düzenlidir.

::: definition def:rsys-chamber (Weyl odası) {lean="none: Mathlib has no Weyl chambers for root systems"}
Her $\alpha \in \Phi$ için $(\gamma, \alpha)$ ile $(\gamma', \alpha)$'nın işareti aynı ise iki $\gamma, \gamma' \in E$ düzenli vektörü bütün aynaların aynı tarafındadır. Bu, düzenli vektörler üzerinde bir denklik bağıntısıdır ve sınıflarının her birine $\Phi$'nin bir **Weyl odası** (Weyl chamber) denir.
:::

Odalar, $E$'den $P_\alpha$ hiperdüzlemleri çıkarılınca kalan kümenin bağlantılı parçalarıdır. Gerçekten, $\gamma$ ve $\gamma'$ aynı odadaysa $0 \leq t \leq 1$ için $((1 - t)\gamma + t\gamma', \alpha)$ sayısının işareti $(\gamma, \alpha)$'nınkiyle aynıdır. Demek ki $\gamma$'dan $\gamma'$'ye giden doğru parçası odanın içinde kalır. Farklı odalardaysalar bir $\alpha$ için $(\gamma, \alpha)$ ve $(\gamma', \alpha)$ sayılarının işaretleri farklıdır. $\gamma$'dan $\gamma'$'ye giden sürekli bir yol üzerinde $\alpha$ ile iç çarpım süreklidir, dolayısıyla bir yerde $0$'dır. Yol $P_\alpha$ ile kesişir.

## Odalar ve tabanlar

Bir $\Delta$ tabanı için şöyle koyun:
$$ C(\Delta) = \{v \in E : (v, \alpha) > 0 \text{ şunların her biri için: } \alpha \in \Delta\} . $$ {#eq:rsys-fundamental}

::: proposition prop:rsys-chambers-bases (Odalar ve tabanlar) {lean="none: needs Weyl chambers, which Mathlib does not have"}
$\Phi$, $E$'de bir kök sistemi olsun.

1. $\gamma$ ve $\gamma'$ aynı Weyl odasındaysa $\Delta(\gamma) = \Delta(\gamma')$'dür.
2. Her $\Delta$ tabanı için $C(\Delta)$ kümesi bir Weyl odasıdır.
3. $\gamma \in C$ olmak üzere $C \mapsto \Delta(\gamma)$ ile $\Delta \mapsto C(\Delta)$ dönüşümleri birbirinin tersidir. Demek ki bunlar, $\Phi$'nin Weyl odaları ile tabanları arasında birebir bir eşleme verir.
:::

::: proof
1. Tanım gereği $(\gamma, \alpha)$ ve $(\gamma', \alpha)$ sayılarının işaretleri aynıdır. Demek ki $\Phi^+(\gamma) = \Phi^+(\gamma')$'dür ve ayrışmaz elemanlar aynıdır.

2. @thm:rsys-base-exists gereğince $\Delta = \Delta(\gamma)$ ve $\Phi^+ = \Phi^+(\gamma)$ olan düzenli bir $\gamma$ vardır. $C(\Delta)$'nın, $\gamma$'nın odası olduğunu gösteririz. $v \in C(\Delta)$ olsun. Her pozitif kök, $\Delta$'nın, $\geq 0$ olan ve hepsi birden $0$ olmayan katsayılarla bir bileşimidir, dolayısıyla her $\beta \in \Phi^+$ için $(v, \beta) > 0$ ve her $\beta \in \Phi^-$ için $(v, \beta) < 0$'dır. Demek ki $v$ düzenlidir ve $\gamma$'nın odasındadır. Tersine, $v$, $\gamma$'nın odasında olsun. $\alpha \in \Delta$ için $(\gamma, \alpha) > 0$'dır, dolayısıyla $(v, \alpha) > 0$'dır. Demek ki $v \in C(\Delta)$'dır.

3. Birinci dönüşüm, 1. maddeye göre, $\gamma \in C$'nin seçimine bağlı değildir. $C$ bir oda, $\gamma \in C$ ve $\Delta = \Delta(\gamma)$ olsun. 2. maddenin ispatına göre $C(\Delta)$, $\gamma$'nın odasıdır, o da $C$'dir. Şimdi $\Delta$ bir taban olsun. 2. maddenin ispatında $\Delta(\gamma) = \Delta$ olan bir $\gamma \in C(\Delta)$ bulduk. Demek ki birinci dönüşüm $C(\Delta)$'yı yeniden $\Delta$'ya gönderir.
:::

Bir $\Delta$ tabanını sabitlersek $C(\Delta)$, $\Delta$'nın temel odasıdır (@fig:rsys-chambers-a2). Bu oda, her basit kök için yalnız bir tane olmak üzere, $\ell$ kesin eşitsizliğin çözüm kümesidir. Öteki pozitif kökler yeni bir koşul vermez. Bunların her biri, basit köklerin $\geq 0$ katsayılı bir toplamıdır, dolayısıyla basit köklerin $v$ ile iç çarpımları pozitif olduğunda onunki de pozitiftir.

::: figure fig:rsys-chambers-a2 {fig=a9-rsys-chambers-a2 width=0.58}
$A_2$'nin altı Weyl odası. $\alpha_1, \alpha_2$ tabanının temel odası gölgelidir. Sınırı $\alpha_1$ ve $\alpha_2$'nin aynaları üzerindedir ve $\alpha_1 + \alpha_2$ kökü odanın orta doğrusu boyunca uzanır.
:::

::: example ex:rsys-a2-sectors (Altı dilim ve altı taban)
@fig:rsys-chambers-a2 içindeki resimde $\alpha_1$ kökünün yönü $0^\circ$, $\alpha_2$'ninki $120^\circ$'dir. Aynaların yönleri $30^\circ$, $90^\circ$ ve $150^\circ$'dir. Demek ki her dilimin orta doğrusu bir kök boyunca uzanır ve $\gamma$ olarak bu kökü alırız. Pozitif kökler $\gamma$ ile iki komşusudur ve $\gamma$ komşularının toplamıdır. Demek ki taban, komşulardır.

| Orta doğru | $\gamma$ | $\Delta(\gamma)$ tabanı |
| --- | --- | --- |
| $60^\circ$ | $\alpha_1 + \alpha_2$ | $\alpha_1$, $\alpha_2$ |
| $120^\circ$ | $\alpha_2$ | $\alpha_1 + \alpha_2$, $-\alpha_1$ |
| $180^\circ$ | $-\alpha_1$ | $\alpha_2$, $-\alpha_1 - \alpha_2$ |
| $240^\circ$ | $-\alpha_1 - \alpha_2$ | $-\alpha_1$, $-\alpha_2$ |
| $300^\circ$ | $-\alpha_2$ | $-\alpha_1 - \alpha_2$, $\alpha_1$ |
| $0^\circ$ | $\alpha_1$ | $-\alpha_2$, $\alpha_1 + \alpha_2$ |

Bir satırdan sonrakine geçerken tek bir aynadan geçeriz. Bu aynanın basit kökü işaret değiştirir.
:::

::: example ex:rsys-chambers-rank-two (Düzlemde odalar)
$R_m$'nin $2m$ kökünün $m$ aynası vardır ve $0$'dan geçen $m$ doğru düzlemi $2m$ dilime ayırır. Demek ki $A_1 \times A_1$'in $4$, $A_2$'nin $6$, $B_2$'nin $8$ ve $G_2$'nin $12$ odası vardır (@fig:rsys-chambers-g2). Aynaların yönleri, ortak bir dönme farkıyla, $180^\circ/m$'nin katlarıdır, dolayısıyla her dilimin açısı $180^\circ/m$'dir. @prop:rsys-chambers-bases gereğince bunlar aynı zamanda tabanların sayılarıdır.
:::

::: figure fig:rsys-chambers-g2 {fig=a9-rsys-chambers-g2 width=0.62}
$G_2$'nin altı aynası arasındaki on iki Weyl odası; her birinin açısı $30^\circ$'dir. $\alpha_1, \alpha_2$'nin temel odası gölgelidir.
:::

Rank $2$ olduğunda kök sayısı kadar oda vardır. Bu, düzleme özgü bir rastlantıdır. $\mathfrak{sl}_4$'ün kök sistemi olan $A_3$'ü alın. $12$ kökü, $\mathbb{R}^4$'ün koordinatlarının toplamı $0$ olan vektörlerinin uzayındaki $\varepsilon_i - \varepsilon_j$'lerdir (Kısım 7.9). $24$ odası vardır. $\varepsilon_i - \varepsilon_j$'nin aynasını $v_i = v_j$ verir. Demek ki bir oda, koordinatlarının $v_2 > v_4 > v_1 > v_3$ gibi sabit bir sırası olan vektörlerin kümesidir ve $4! = 24$ sıra vardır. Ortalamayı çıkarabildiğimizden koordinatların her sırası bu uzayda ortaya çıkar.

## Aynalar odaları taşır

$\alpha \in \Phi$ olmak üzere bir $s_\alpha$ yansıması iç çarpımı korur ve $\Phi$'yi $\Phi$'ye götürür. Demek ki düzenli vektörleri düzenli vektörlere götürür. Odaları da bir arada tutar: $\gamma$ ve $\gamma'$'nün bütün köklere karşı işaretleri aynı ise her $\beta$ kökü için $(s_\alpha\gamma, \beta) = (\gamma, s_\alpha\beta)$ ile $(s_\alpha\gamma', \beta) = (\gamma', s_\alpha\beta)$'nın işareti aynıdır. Demek ki $s_\alpha$ her odayı bir odanın içine götürür. $s_\alpha^2 = 1$ olduğundan onu o odanın üzerine götürür. Aynı biçimde $\Delta$ bir taban olduğunda $s_\alpha(\Delta)$ bir tabandır.

@fig:rsys-chambers-a2 içindeki resimde aynalar temel odayı birbiri ardına altı odanın hepsine taşır. Bu her kök sisteminde doğru mudur ve odaları bu yolla sayabilir miyiz? Bölüm 8 her iki soruyu, yansımaların ürettiği grupla yanıtlar ve $6$, $8$, $12$ ve $24$ sayılarını açıklar.

::: check chk:rsys-chambers
1. $\varepsilon_1 - \varepsilon_2$, $\varepsilon_2$ tabanıyla $B_2$ için temel odayı eşitsizliklerle betimleyin ve çizin.
2. $A_2$'nin hangi tabanı, temel odanın karşısındaki odaya aittir?
3. Rankı $1$ olan bir kök sisteminin kaç odası vardır?
:::
