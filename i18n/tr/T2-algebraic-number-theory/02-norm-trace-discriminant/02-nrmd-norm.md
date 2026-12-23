---
title: "Gömmelerle norm ve iz"
source: content/T2-algebraic-number-theory/02-norm-trace-discriminant/02-nrmd-norm.md
source_hash: "2638703e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A5, $\alpha$'nın normunu ve izini $x \mapsto \alpha x$ doğrusal dönüşümüyle tanımlar (A5, @def:fext-norm-trace). Bir sayı cismi için, $\mathbb{C}$'nin içine gömmelerle verilen ikinci bir betimleme vardır. Bu, normun ve izin bir cisimler kulesinde nasıl davrandığını hemen gösterir ve cildin geri kalanında kullandığımız biçimdir.

Bir $L/K$ genişlemesi için $\operatorname{N}_{L/K}$ ve $\operatorname{Tr}_{L/K}$, alttaki cisim $\mathbb{Q}$ olduğunda ise $\operatorname{N}$ ve $\operatorname{Tr}$ yazarız.

## Formül

::: proposition prop:nrmd-embeddings (Gömmelerle norm ve iz)
$K \subseteq L$ sayı cisimleri ve $r = [L : K]$ olsun, $\tau \colon K \to \mathbb{C}$ de bir gömme olsun.

1. $L$'nin $\mathbb{C}$'nin içine, $\tau$'yu genişleten tam $r$ tane $\sigma_1, \dots, \sigma_r$ gömmesi vardır. $\alpha \in L$ için şunlar geçerlidir:
$$ \tau\bigl(\operatorname{N}_{L/K}(\alpha)\bigr) = \sigma_1(\alpha) \cdots \sigma_r(\alpha) , \qquad \tau\bigl(\operatorname{Tr}_{L/K}(\alpha)\bigr) = \sigma_1(\alpha) + \dots + \sigma_r(\alpha) . $$ {#eq:nrmd-embeddings}
2. $F \subseteq K$ üçüncü bir sayı cismi ise $\operatorname{N}_{L/F}(\alpha) = \operatorname{N}_{K/F}\bigl(\operatorname{N}_{L/K}(\alpha)\bigr)$ ve $\operatorname{Tr}_{L/F}(\alpha) = \operatorname{Tr}_{K/F}\bigl(\operatorname{Tr}_{L/K}(\alpha)\bigr)$ olur.
3. $\alpha \in \mathcal{O}_L$ ise $\operatorname{N}_{L/K}(\alpha)$ ve $\operatorname{Tr}_{L/K}(\alpha)$, $\mathcal{O}_K$'nin içindedir.
:::

::: proof
*Madde 1.* $L = K(\beta)$ yazın (A5, @thm:sepn-primitive-element) ve $g(x)$, $\beta$'nın $K$ üzerindeki, derecesi $r$ olan minimal polinomu olsun. $L$'nin $\tau$'yu genişleten gömmeleri, $\tau g$ polinomunun $\mathbb{C}$ içindeki köklerine karşılık gelir; bu polinomun katsayıları, $g$'nin $c$ katsayıları için $\tau(c)$'lerdir (A5, @thm:splf-extension). Bu polinom $\tau(K)$ üzerinde indirgenemezdir ve karakteristik $0$'dır. Demek ki $r$ farklı kökü vardır.

$m(x)$, $\alpha$'nın $K$ üzerindeki, derecesi $d$ olan minimal polinomu olsun ve $s = r/d$, $L$'nin $K(\alpha)$ üzerindeki derecesi olsun. $\alpha$ ile çarpmayla birlikte bir vektör uzayı olarak $L$, $K(\alpha)$'nın $s$ kopyasının toplamıdır. Demek ki A5, @prop:fext-operator-minpoly gereğince bu çarpmanın karakteristik polinomu $m(x)^s$'dir. Bu yüzden $\tau(\operatorname{N}_{L/K}(\alpha))$, $\tau m$'nin, her biri $s$ kez alınan köklerinin çarpımıdır, iz ise toplamıdır. $\tau m$'nin her kökü, $K(\alpha)$'nın $\tau$'yu genişleten tek bir gömmesi altında $\alpha$'nın görüntüsüdür. Yukarıdaki sayım gereğince bu gömme $L$'nin $s$ gömmesine genişler. Demek ki $\sigma_1(\alpha), \dots, \sigma_r(\alpha)$ listesi her kökü tam $s$ kez içerir.

*Madde 2.* $\rho$, $F$'nin bir gömmesi olsun. 1. maddeyi önce $K/F$'ye, sonra $L/K$'ye uygularız. $\operatorname{N}_{K/F}(\operatorname{N}_{L/K}(\alpha))$'nın $\rho$ altındaki görüntüsü $\sigma(\alpha)$ sayılarının bir çarpımıdır. Çarpım, $\rho$'yu genişleten bütün $\tau$'lar üzerinden ve her $\tau$ için $\tau$'yu genişleten bütün $\sigma$'lar üzerinden alınır. Bu $\sigma$'lar, $L$'nin $\rho$'yu genişleten bütün gömmeleridir ve her biri bir kez ortaya çıkar. Demek ki çarpım $\rho(\operatorname{N}_{L/F}(\alpha))$'dır ve $\rho$ birebirdir. İz için aynısı toplamlarla geçerlidir.

*Madde 3.* Her $\sigma_i(\alpha)$, $\alpha$ ile aynı tam sayı katsayılı monik polinomun bir köküdür. Böyle sayıların toplamları ve çarpımları $\mathbb{Z}$ üzerinde tamdır (A7, @prop:intx-tower). Demek ki $\tau(\operatorname{N}_{L/K}(\alpha))$, $\mathbb{Z}$ üzerinde tamdır ve $\tau$ birebir olduğundan $K$'nin bir elemanı olan $\operatorname{N}_{L/K}(\alpha)$ da öyledir. Aynısı iz için de geçerlidir.
:::

::: lean prop:nrmd-embeddings
:::

$\mathbb{Q}$ üzerindeki derecesi $n$ ve gömmeleri $\sigma_1, \dots, \sigma_n$ olan $K$ için bu şunu söyler:
$$ \operatorname{N}(\alpha) = \prod_{i=1}^n \sigma_i(\alpha) , \qquad \operatorname{Tr}(\alpha) = \sum_{i=1}^n \sigma_i(\alpha) , $$ {#eq:nrmd-absolute}
ve $\mathcal{O}_K \cap \mathbb{Q} = \mathbb{Z}$ olduğundan *$K$'nin tam sayılarının normu ve izi $\mathbb{Z}$'nin içindedir*.

::: example ex:nrmd-tower (İki adımda bir norm)
$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$, $K = \mathbb{Q}(\sqrt 2)$ ve $\alpha = 1 + \sqrt 2 + \sqrt 3$ olsun. $L$'nin $\sqrt 2$'yi sabit bırakan gömmeleri $\sqrt 3$'ü $\sqrt 3$'e ya da $-\sqrt 3$'e gönderir. Demek ki şunlar geçerlidir:
$$ \operatorname{N}_{L/K}(\alpha) = (1 + \sqrt 2)^2 - 3 = 2\sqrt 2 , \qquad \operatorname{N}(\alpha) = \operatorname{N}_{K/\mathbb{Q}}(2\sqrt 2) = -8 , $$
bu, A5, @ex:fext-norms ile uyuşur. İz için $\operatorname{Tr}_{L/K}(\alpha) = 2 + 2\sqrt 2$ ve $\operatorname{Tr}(\alpha) = 4$ olur.

Norm cisme bağlıdır. $\sqrt 2$ için $K$'de $-2$, $L$'de ise $4$'tür.
:::

## Normu verilen tam sayılar

$K = \mathbb{Q}(\sqrt 2)$ ve $\mathcal{O}_K = \mathbb{Z}[\sqrt 2]$ içindeki $\alpha = x + y\sqrt 2$ için norm $x^2 - 2y^2$'dir. Demek ki $\lvert\operatorname{N}(\alpha)\rvert = m$ olan tam sayılar iki hiperbolün, $x^2 - 2y^2 = m$ ve $x^2 - 2y^2 = -m$'nin üzerindeki kafes noktalarıdır. @fig:nrmd-norm-form içinde $m = 1$, $2$ ve $7$ eğrileri noktalar taşır ve bunların arasında noktasız eğriler vardır. Örneğin $x$ ve $y$ tam sayıları için $x^2 - 2y^2$ hiçbir zaman $3$ ya da $-3$ değildir. 3 modülünde $x^2 + y^2 = 0$ eşitliği $x = y = 0$ verirdi ve o zaman 9, normu bölerdi.

::: figure fig:nrmd-norm-form {fig=t2-nrmd-norm-form width=0.8}
$\lvert x^2 - 2y^2\rvert = 1$, $2$ ve $7$ eğrileri, $(x, y)$ kafes noktalarıyla birlikte. $(x, y)$ noktası $\mathbb{Q}(\sqrt 2)$'nin $x + y\sqrt 2$ tam sayısını gösterir. $m = 1$ eğrilerinin üzerindeki noktalar birimlerdir.
:::

$m = 1$ için noktalar $1$, $1 + \sqrt 2$, $3 + 2\sqrt 2$ ve başkalarıdır; hepsi birimdir. Bu genel bir olgudur ve normun birimleri bulmasının nedenidir.

::: proposition prop:nrmd-units (Birimlerin normu 1 ya da -1'dir)
$\alpha$, $\mathcal{O}_K$'nin sıfırdan farklı bir elemanı olsun.

1. $\operatorname{N}(\alpha)/\alpha$ sayısı $\mathcal{O}_K$'nin içindedir. Demek ki $\alpha$, $\mathcal{O}_K$ içinde $\operatorname{N}(\alpha)$'yı böler.
2. $\alpha$ ancak ve ancak $\operatorname{N}(\alpha)$, $1$ ya da $-1$ ise $\mathcal{O}_K$'nin bir birimidir.
:::

::: lean prop:nrmd-units
:::

İspat @exr:nrmd-units alıştırmasıdır. $\alpha = 1 + \sqrt 2$ için norm $-1$, ters ise $-(1 - \sqrt 2) = \sqrt 2 - 1$'dir. $\theta = \sqrt[3]{2}$ olmak üzere $\mathbb{Q}(\sqrt[3]{2})$ içinde normu A5, @exr:fext-norm-cubic verir:
$$ \operatorname{N}(a + b\theta + c\theta^2) = a^3 + 2b^3 + 4c^3 - 6abc . $$ {#eq:nrmd-cubic-form}
Demek ki $\theta - 1$ bir birimdir, çünkü normu $-1 + 2 = 1$'dir. $(\theta - 1)(1 + \theta + \theta^2) = \theta^3 - 1 = 1$ gereğince tersi $1 + \theta + \theta^2$'dir.

::: pitfall pit:nrmd-norm-one (Normun 1 olması bir birim vermez)
Önerme $\mathcal{O}_K$'nin elemanları içindir. $\mathbb{Q}(i)$'nin $(3 + 4i)/5$ sayısının normu $1$'dir, ama izi $\tfrac65$'tir, dolayısıyla bir tam sayı değildir.

3\. derecede, normun ve izin birer tam sayı olması bile yetmez. $\beta$, $x^3 + \tfrac12 x - 1$'in bir kökü olsun. $2x^3 + x - 2$'nin rasyonel kökü olmadığından bu polinom indirgenemezdir. $\beta$'nın normu $1$, izi $0$'dır, ama $\tfrac12$ katsayısı $\beta$'nın bir tam sayı olmadığını gösterir. Karakteristik polinomun bütün katsayıları $\mathbb{Z}$'nin içinde olmalıdır.
:::

::: check chk:nrmd-norm
1. $\operatorname{N}(2 - \sqrt 7)$ ve $\operatorname{Tr}(2 - \sqrt 7)$'yi $\mathbb{Q}(\sqrt 7)$ içinde ve ayrıca $\mathbb{Q}(\sqrt 7, i)$ içinde bulun.
2. $5 + 2\sqrt 6$, $\mathbb{Z}[\sqrt 6]$'nın bir birimi midir? Birimse tersini verin.
3. Derecesi $3$ olan bir cisimde $\alpha \in \mathcal{O}_K$'nin normu $6$ olsun. $6/\alpha$'nın normu hangi tam sayıdır?
4. $\theta = \sqrt[3]{2}$ olmak üzere $1 + \theta$, $1 + \theta + \theta^2$ ve $1 - \theta^2$ sayılarından hangileri birimdir?
:::
