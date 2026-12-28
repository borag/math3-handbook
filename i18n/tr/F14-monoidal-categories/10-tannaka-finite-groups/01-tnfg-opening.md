---
title: Hangi veriler grubu geri verir
source: content/F14-monoidal-categories/10-tannaka-finite-groups/01-tnfg-opening.md
source_hash: "fb1cef90"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$, üreteci $g$ olan $\mathbb{Z}/2$ grubu, $K$ da karakteristiği 2'den farklı bir cisim olsun. $G$'nin ne kadarını temsillerinden görebiliriz?

Bir $V$ temsili, $g^2 = 1$ olan bir $g$ dönüşümüyle birlikte bir uzaydır. Demek ki $V$, üzerinde $g$'nin $1$ olduğu $V_+$ alt uzayı ile üzerinde $g$'nin $-1$ olduğu $V_-$ alt uzayının toplamıdır. $K$, boyutu 1 olan aşikâr temsil, $L$ de $g = -1$ olan temsil olsun. Bir $V \to W$ doğrusal dönüşümü, ancak ve ancak $V_+$'yı $W_+$'ya ve $V_-$'yi $W_-$'ye gönderiyorsa $g$ ile değişmelidir.

Şimdi $g$'yi unutun, uzayları ve dönüşümleri tutun. Her temsil için bir tane olmak üzere, aşağıdakini sağlayan $\theta_V \colon V \to V$ doğrusal dönüşümlerinin ailelerini arıyoruz:
$$ \theta_W \circ f = f \circ \theta_V \qquad \text{her temsil dönüşümü için: } f \colon V \to W . $$ {#eq:tnfg-natural}
$K$ ve $L$ üzerinde dönüşümler sayılardır: $\theta_K = a$ ve $\theta_L = b$. Bir $v \in V_+$ vektörü, bir $K \to V$ temsil dönüşümü altında $1$'in görüntüsüdür, dolayısıyla $\theta_V v = a v$ olur. Aynı biçimde $v \in V_-$ için $\theta_V v = b v$ olur. Demek ki bir aile bir $(a, b)$ ikilisidir ve her ikili bir aile verir. $(1, 1)$ ikilisi birim elemandır, $(1, -1)$ ikilisi $g$'dir, $(5, 7)$ ise grubun bir elemanı değildir.

*Tensör çarpımı.* Bir grubun bir elemanı $V \otimes W$ üzerinde $g \otimes g$ ile, aşikâr temsil üzerinde $1$ ile etki eder. Aynısını ailelerimizden de isteriz:
$$ \theta_{V \otimes W} = \theta_V \otimes \theta_W , \qquad \theta_K = 1 . $$ {#eq:tnfg-tensor}
İkinci eşitlik $a = 1$ olduğunu söyler. $1 \otimes 1 \mapsto 1$ olan $L \otimes L \to K$ dönüşümü bir temsil dönüşümüdür, çünkü $(-1)(-1) = 1$'dir. Aile $L \otimes L$ üzerinde @eq:tnfg-natural gereğince $a = 1$ ile, @eq:tnfg-tensor gereğince ise $b^2$ ile etki eder. Demek ki $b^2 = 1$'dir ve geriye yalnızca $(1, 1)$ ve $(1, -1)$ kalır. Bunlar $G$'nin iki elemanıdır.

::: example ex:tnfg-not-monoidal (2 çarpanı olan bir aile)
$G \neq 1$ sonlu bir grup ve $K = \mathbb{C}$ olsun. Her $V$, değişmez vektörlerin $V^G$ uzayı ile aşikâr olmayan indirgenemez alt temsillerin toplamıdır. $\theta_V$, $V^G$ üzerinde $1$, öbür parça üzerinde $2$ olsun. O zaman $\theta_K = 1$'dir ve @eq:tnfg-natural, Schur lemması gereğince geçerlidir.

$V$ indirgenemez olsun ve aşikâr olmasın. O zaman $\theta_V \otimes \theta_{V^*} = 2 \cdot 2 = 4$ olur. Ama $V \otimes V^* \cong \operatorname{End}(V)$, değişmez olan birim dönüşümü içerir ve orada $\theta_{V \otimes V^*}$, $1$'dir. Demek ki @eq:tnfg-tensor sağlanmaz ve $\theta$, $G$'nin bir elemanı değildir. Grup cebirinin bir elemanıdır: $e_0 = \frac{1}{\lvert G \rvert} \sum_{g \in G} g$, $V^G$ üzerine izdüşüm olarak etki eder, dolayısıyla $\theta$, $2 - e_0$'ın etkisidir.
:::

Genel olarak birinci koşul grup cebirini verir, ikincisi ise grubu onun içinden ayırır.

::: check chk:tnfg-opening
1. $\mathbb{Z}/2$ için hangi aile, $K[G]$'nin $3 + 5g$ elemanının etkisidir?
2. @ex:tnfg-not-monoidal örneğinde 2 çarpanının yerine $-1$ koyun. Bu aile hangi sonlu gruplar için @eq:tnfg-tensor eşitliklerini sağlar?
:::
