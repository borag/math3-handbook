---
title: Üç gölge
source: content/P5-information-theory/03-entropy-inequalities/01-shea-opening.md
source_hash: "ec0ba0bd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}^3$'teki noktalardan oluşan sonlu bir $A$ kümesi bir odada duruyor. Yukarıdan gelen ışık onun gölgesini zemine düşürür, iki yandan gelen ışık da iki duvarın her birine bir gölge düşürür. Gölgelerin 4, 6 ve 9 noktası vardır. $A$'nın kaç noktası olabilir?

Formüllerle, gölgeler şu üç kümedir:
$$ A_{12} = \{(x, y) : (x, y, z) \in A\} , \quad A_{13} = \{(x, z) : (x, y, z) \in A\} , \quad A_{23} = \{(y, z) : (x, y, z) \in A\} . $$
Zemindeki bir noktanın üstünde $A$'nın birçok noktası bulunabilir. Bu yüzden bir gölge $A$'nın büyüklüğü için bir üst sınır vermez, ama iki gölge verir. $(x, y)$ ve $(x, z)$'yi bildiğimizde $(x, y, z)$ noktası bilinir, bu yüzden $|A| \le 4 \cdot 6 = 24$. Üçüncü gölge de yardımcı olmalıdır, ama nasıl?

::: example ex:shea-twelve (On iki nokta)
Zemindeki $(0, 0)$, $(0, 1)$, $(0, 2)$, $(1, 0)$ noktalarını alın ve her birinin üstüne 0, 1 ve 2 yüksekliklerinde noktalar koyun. Bunlar 12 noktadır. $x$ ile $z$'nin düzlemindeki gölgenin $2 \cdot 3 = 6$ noktası, $y$ ile $z$'nin düzlemindeki gölgenin $3 \cdot 3 = 9$ noktası vardır. @fig:shea-shadows bu kümeyi gösteriyor.
:::

::: figure fig:shea-shadows {fig=p5-shea-shadows width=0.72}
@ex:shea-twelve içindeki 12 nokta, birim hücreler olarak çizilmiş ve üç gölgesiyle birlikte. Zemindeki gölgenin 4 hücresi, iki duvardaki gölgelerin 6 ve 9 hücresi vardır.
:::

## Rastgele bir nokta

Bu bölümün yolu şöyledir. $A$'dan rastgele bir $(X, Y, Z)$ noktası seçin; her noktanın olasılığı aynı olsun. O zaman $H(X, Y, Z) = \log |A|$ olur. $(X, Y)$ çifti, zemindeki gölgenin rastgele bir noktasıdır. Orada düzgün dağılması gerekmez, ama en çok 4 değeri vardır, bu yüzden $H(X, Y) \le \log 4$. Aynı biçimde $H(X, Z) \le \log 6$ ve $H(Y, Z) \le \log 9$ olur.

Şimdi, rastgele değişkenlerin bütün üçlüleri için şu eşitsizliği bildiğimizi varsayalım:
$$ 2 H(X, Y, Z) \le H(X, Y) + H(X, Z) + H(Y, Z) $$ {#eq:shea-three}
Bu eşitsizlik, her değişkeni iki kez içeren üç çiftin entropisinin, üçlünün entropisinin en az iki katı olduğunu söyler. O zaman
$$ 2 \log |A| \le \log 4 + \log 6 + \log 9 = \log 216 , $$
ve $|A| \le \sqrt{216} = 14.70$ olur. Demek ki $A$'nın en çok 14 noktası vardır.

@eq:shea-three eşitsizliği doğrudur. @sec:shea-han onu zincir kuralı ve entropinin bir özelliğiyle birkaç satırda ispatlar. İspatta geometriden hiçbir şey kalmaz. Bu yüzden aynı satırlar bir çizgedeki üçgenler için de işler; orada “noktalar” köşe üçlüleri, “gölgeler” ise ayrıtlardır.

::: example ex:shea-box (Bir kutu)
$A$, $2 \cdot 3 \cdot 4 = 24$ noktalı kutu olsun; $x$, $\{1, 2\}$ içinde, $y$, $\{1, 2, 3\}$ içinde ve $z$, $\{1, 2, 3, 4\}$ içinde olsun. Gölgelerinin $6$, $8$ ve $12$ noktası vardır ve $\sqrt{6 \cdot 8 \cdot 12} = \sqrt{576} = 24$ olur. Bir kutu için sınır kesindir. Bir kutunun rastgele bir noktasının koordinatları bağımsızdır ve o zaman @eq:shea-three bir eşitliktir: iki taraf da $2(\log 2 + \log 3 + \log 4)$ olur.
:::

Bölümün kalıbı hep aynıdır. Bir kümeyi saymak için onun düzgün dağılımlı bir elemanını seçin. Entropisi, büyüklüğün logaritmasıdır. Elemanı parçalara ayırın, bütünün entropisini parçaların entropileriyle sınırlayın ve her parçayı, alabileceği değerlerin sayısının logaritmasıyla sınırlayın. Asıl iş parçaların seçimindedir.

::: check chk:shea-opening
1. $\mathbb{Z}^3$'teki bir kümenin üç gölgesinin her birinin 5 noktası vardır. @eq:shea-three hangi sınırı verir?
2. Üç gölgesinin her birinin 5 noktası olan 7 noktalı bir küme bulun.
3. Bir kümenin zemindeki gölgesinin bir noktası vardır. Öteki iki gölgenin büyüklüklerinin aynı olduğunu gösterin ve @eq:shea-three ile elde edilen sınırı kümenin büyüklüğüyle karşılaştırın.
:::
