---
title: Kompaktlık
source: content/F2-logic/08-compactness-lowenheim-skolem/01-lsk-compactness.md
source_hash: "e6651345"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4, önerme formülleri için kompaktlık teoremini ispatladı (@thm:psc-compactness). Bu kısım teoremi birinci mertebeden cümleler için ispatlar. İspat aynıdır: bir türetim sonludur ve tamlık teoremi modelleri türetimlere dönüştürür. Bu bölümde $\mathcal{L}$, bir önerme onun sayılabilir olduğunu söylemedikçe, herhangi büyüklükte bir dildir.

## Teorem

$\mathcal{L}$ dilinin bir $T$ cümle kümesinin bir modeli varsa bu kümeye *sağlanabilir* denir. $T$'nin her sonlu alt kümesinin bir modeli varsa, @def:psc-finitely-satisfiable tanımındaki gibi, kümeye *sonlu sağlanabilir* denir. Sağlanabilir bir küme sonlu sağlanabilirdir, çünkü $T$'nin bir modeli, $T$'nin her alt kümesinin de modelidir.

::: theorem thm:lsk-compactness (Kompaktlık)
$T$, $\mathcal{L}$ dilinin cümlelerinden oluşan bir küme olsun. O zaman $T$'nin ancak ve ancak her sonlu alt kümesinin bir modeli varsa bir modeli vardır.
:::

::: proof
Bir yön yukarıda gösterildi. Öbür yön için $T$'nin her sonlu alt kümesinin bir modeli olsun ve $T$'nin modeli olmadığını varsayalım. Model varlığı teoremi (@thm:henk-model-existence; $\mathcal{L}$ sayılamaz ise @prop:henk-any-language) gereğince $T$ tutarsızdır. Yani açık varsayımları $T$ içinde olan, $\bot$ sonucunu veren bir türetim vardır. Türetim sonlu bir ağaçtır, bu yüzden sonlu sayıda açık varsayımı vardır. Bunların kümesine $T_0$ diyelim. O zaman $T_0$, $T$'nin sonlu bir alt kümesidir ve $T_0 \vdash \bot$ olur. Ama $T_0$'ın bir modeli vardır, bu yüzden @cor:fnd-consistent-if-model gereğince tutarlıdır. Bu bir çelişkidir.
:::

::: lean thm:lsk-compactness
:::

@thm:lsk-compactness teoremine **birinci mertebeden mantık için kompaktlık teoremi** (compactness theorem for first-order logic) denir. Teorem türetimler hakkında bir şey söylemez ama ispatı onları kullanır. @sec:lsk-ultraproducts kısmı, modeli doğrudan kuran bir ispat verir. Teoremin sonuçlar hakkında ikinci bir biçimi vardır.

::: corollary cor:lsk-compactness-consequence (Sonuçlar için kompaktlık)
$T$ bir cümle kümesi ve $\sigma$ bir cümle olsun. $T \models \sigma$ ise $T$'nin bir sonlu $T_0$ alt kümesi için $T_0 \models \sigma$ olur.
:::

::: proof
$T \models \sigma$ ise $T \cup \{\neg \sigma\}$'nın modeli yoktur. @thm:lsk-compactness gereğince $T \cup \{\neg \sigma\}$'nın modeli olmayan bir sonlu alt kümesi vardır. Bu alt küme, sonlu bir $T_0 \subseteq T$ için $T_0 \cup \{\neg \sigma\}$ içinde yer alır, bu yüzden $T_0 \cup \{\neg \sigma\}$'nın da modeli yoktur. Yani $T_0 \models \sigma$.
:::

::: lean cor:lsk-compactness-consequence
:::

## Kompaktlık nasıl kullanılır

Kompaktlığın çoğu kullanımı aynı örüntüyü izler. Sonlu hiçbir cümle listesinin zorlayamayacağı bir özelliğe sahip bir yapı isteriz: sonsuz bir evren ya da bütün sayılardan büyük bir eleman gibi. Modelleri istediğimiz yapılar olan bir $T$ cümle kümesi yazarız, çoğu kez yeni sabit sembolleriyle. Sonra $T$'nin her sonlu alt kümesinin bir modeli olduğunu kontrol ederiz. Böyle bir alt küme genellikle yeni sabitlerin yalnızca sonlu sayıda tanesini anar ve onları eski bir yapı yorumlar. O zaman kompaktlık, $T$'nin tamamının bir modelini verir.

::: example ex:lsk-infinite (İstenildiği kadar büyük modelleri olan bir teori)
$\mathcal{L} = \{E\}$ olsun; $E$ ikili bir bağıntı sembolüdür. $T$ de $E$'nin, her sınıfı iki elemanlı bir denklik bağıntısı olduğunu söylesin:
$$ \forall x \, E(x, x), \quad \forall x \, \forall y \, (E(x, y) \to E(y, x)), \quad \forall x \, \forall y \, \forall z \, ((E(x, y) \wedge E(y, z)) \to E(x, z)), $$
$$ \forall x \, \exists y \, (E(x, y) \wedge \neg (x = y) \wedge \forall z \, (E(x, z) \to (z = x \vee z = y))) . $$
$T$'nin sonlu modelleri $2, 4, 6, \dots$ elemanlıdır. “En az $n$ eleman var” diyen, @prop:fol-at-least-n önermesindeki $\lambda_n$ cümlelerini ekleyin. $T \cup \{\lambda_n : n \geq 1\}$ kümesinin sonlu bir alt kümesi, sonlu sayıda $n$ için $\lambda_n$ içerir. Bu $n$'lerin hepsinden büyük bir $2m$ için $2m$ elemanlı bir $T$ modeli, bu alt kümenin de modelidir. Demek ki $T$'nin sonsuz bir modeli vardır. Burada bir tanesini biliyoruz: $n = m$ olduğunda $(n, i) \mathrel{E} (m, j)$ olmak üzere $\mathbb{N} \times \{0, 1\}$. Ama argümanın buna ihtiyacı olmadı.
:::

Örnek, örüntünün en yalın hâlidir. @sec:lsk-uses kısmı genel önermeyi ispatlar ve aynı örüntüyü üç yerde daha kullanır.

::: check chk:lsk-compactness
1. $T = \{\lambda_1, \lambda_2, \lambda_3, \dots\} \cup \{\neg \lambda_{100}\}$ olsun. $T$ sonlu sağlanabilir mi? Modeli var mı? @thm:lsk-compactness teoreminin ispatının hangi adımı modeli olmayan bir sonlu alt küme bulurdu?
2. $\mathcal{L} = \{c_0, c_1, c_2, \dots\}$ sayılabilir sonsuz sayıda sabit sembolü olan bir dil ve $T = \{\neg (c_i = c_j) : i < j\}$ olsun. Kompaktlıkla $T$'nin bir modeli olduğunu gösterin, sonra bir model verin.
3. @cor:lsk-compactness-consequence sonucunun karşıtının doğru olduğunu gösterin: sonlu bir $T_0 \subseteq T$ için $T_0 \models \sigma$ ise $T \models \sigma$.
:::
