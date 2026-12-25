---
title: Normal genişlemeler
source: content/A5-galois-theory/04-separability-normality/04-sepn-normal.md
source_hash: "ef095cc5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Q}(\sqrt[3]{2})$ cismi $\mathbb{R}$ içinde yer alır. $x^3 - 2$ polinomunun bir kökünü içerir, gerçek olmayan öbür iki kökünü içermez. Bir otomorfizma $\sqrt[3]{2}$ elemanını $x^3 - 2$ polinomunun cisimdeki bir köküne göndermelidir. Yalnızca tek seçenek vardır ve $\operatorname{Aut}(\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q})$ aşikârdır (@ex:splf-cbrt2-trivial). Normal genişlemeler, bunun olmadığı genişlemelerdir.

::: definition def:sepn-normal (Normal genişleme)
$K[x]$ içindeki, $L$'de bir kökü bulunan her indirgenemez polinom $L$ üzerinde parçalanıyorsa, cebirsel bir $L/K$ genişlemesine **normal genişleme** (normal extension) denir.
:::

::: lean def:sepn-normal
:::

Başka bir deyişle, her $\alpha \in L$ elemanıyla birlikte $L$ cismi $m_\alpha$ polinomunun bütün köklerini içerir. @fig:sepn-normal içindeki resim, 2'nin küpköklerini iki cisimle karşılaştırır.

::: figure fig:sepn-normal {fig=a5-sepn-normal width=0.95}
$x^3 - 2$ polinomunun $\theta = \sqrt[3]{2}$, $\omega\theta$ ve $\omega^2\theta$ kökleri karmaşık düzlemde. Solda: $\mathbb{Q}(\sqrt[3]{2})$ gerçek eksen üzerindedir ve yalnızca $\theta$ kökünü içerir, bu yüzden $\mathbb{Q}$ üzerinde normal değildir. Sağda: $\mathbb{Q}(\sqrt[3]{2}, \omega)$ üçünü de içerir.
:::

## Normal demek parçalanma cismi demektir

Resmin sağ tarafı bir parçalanma cismidir ve bu bir rastlantı değildir.

::: theorem thm:sepn-normal-splitting (Normal genişlemeler parçalanma cisimleridir)
Sonlu bir $L/K$ genişlemesi, ancak ve ancak $L$ cismi $K$ üzerinde bir $f \in K[x]$ polinomunun parçalanma cismi olduğunda normaldir.
:::

::: proof
$L/K$ normal olsun. Sonlu bir genişleme sonlu sayıda elemanla üretilir: $L = K(\alpha_1, \dots, \alpha_n)$ (@prop:fext-finite-generated). $f = m_{\alpha_1}\cdots m_{\alpha_n}$ olsun. Her $m_{\alpha_i}$ polinomunun $L$ içinde $\alpha_i$ kökü vardır, bu yüzden $L$ üzerinde parçalanır ve $f$ de parçalanır (@prop:splf-split-factors). $L$ cismi $K$ üzerinde $\alpha_i$ elemanlarıyla üretilir, dolayısıyla $f$ polinomunun kökleriyle üretilir. Böylece $L$, $f$ polinomunun bir parçalanma cismidir.

$L$ cismi, $K$ üzerinde $f$ polinomunun bir parçalanma cismi olsun. $g \in K[x]$ indirgenemez olsun ve $L$ içinde bir $\beta$ köküne sahip olsun. $M$, $L$ üzerinde $g$ polinomunun bir parçalanma cismi olsun ve $\beta' \in M$, $g$ polinomunun herhangi bir kökü olsun. $\beta' \in L$ olduğunu göstereceğiz.

@thm:splf-extension gereğince $K$'yi sabit bırakan ve $\beta$ elemanını $\beta'$ elemanına gönderen bir $\tau \colon K(\beta) \to K(\beta')$ izomorfizması vardır. $L$ cismi $\beta$ elemanını içerir ve $f$ polinomunun kökleriyle üretilir, dolayısıyla $K(\beta)$ üzerinde $f$ polinomunun bir parçalanma cismidir. Aynı biçimde $L(\beta')$ cismi de $K(\beta')$ üzerinde $f$ polinomunun bir parçalanma cismidir. $\tau$ dönüşümü $f$ polinomunun katsayılarını sabit bıraktığı için @thm:splf-uniqueness, $\tau$ dönüşümünü bir $L \to L(\beta')$ izomorfizmasına genişletir. Böylece $[L : K(\beta)] = [L(\beta') : K(\beta')]$ olur.

$K(\beta)$ ve $K(\beta')$ cisimlerinin ikisi de $K$ üzerinde $\deg g$ derecesine sahiptir (@thm:fext-degree-minpoly). Kule yasasına göre $[L : K] = [L(\beta') : K]$ olur. $L \subseteq L(\beta')$ olduğundan kule yasası $[L(\beta') : L] = 1$ verir, yani $\beta' \in L$. $g$ polinomunun her kökü $L$ içindedir ve $g$ polinomu $L$ üzerinde parçalanır.
:::

::: lean thm:sepn-normal-splitting
:::

::: example ex:sepn-normal-examples (Normal olanlar ve olmayanlar)
1. $\mathbb{Q}(\sqrt 2, \sqrt 3)$ cismi $(x^2 - 2)(x^2 - 3)$ polinomunun parçalanma cismidir, bu yüzden $\mathbb{Q}$ üzerinde normaldir.
2. $\mathbb{Q}(\sqrt[3]{2}, \omega)$ cismi $x^3 - 2$ polinomunun parçalanma cismidir, bu yüzden $\mathbb{Q}$ üzerinde normaldir.
3. $\mathbb{Q}(\sqrt[3]{2})$ cismi $\mathbb{Q}$ üzerinde normal değildir: indirgenemez $x^3 - 2$ polinomunun bu cisimde $\sqrt[3]{2}$ kökü vardır ama polinom bu cisim üzerinde parçalanmaz.
4. Derecesi 2 olan her $L/K$ genişlemesi normaldir. $K$ içinde olmayan bir $\alpha \in L$ alın. O zaman $L = K(\alpha)$ olur ve $m_\alpha = x^2 + bx + c$ yazılır. Öbür kökü $-b - \alpha$ elemanıdır ve $L$ içindedir. Böylece $L$, $m_\alpha$ polinomunun parçalanma cismidir.
5. Sonlu cisim $\mathbb{F}_{p^n}$, $\mathbb{F}_p$ üzerinde $x^{p^n} - x$ polinomunun parçalanma cismidir (Bölüm 5 bunu gösterir), bu yüzden $\mathbb{F}_p$ üzerinde normaldir.
:::

## Normal genişlemelerin kuleleri

$K \subseteq E \subseteq L$ olsun. $L/K$ normalse $L/E$ de normaldir: $L$ cismi $E$ üzerinde aynı $f$ polinomunun parçalanma cismidir. Ama $E/K$ normal olmak zorunda değildir. $\mathbb{Q} \subset \mathbb{Q}(\sqrt[3]{2}) \subset \mathbb{Q}(\sqrt[3]{2}, \omega)$ kulesinde üstteki cisim $\mathbb{Q}$ üzerinde normaldir, ortadaki normal değildir.

Normallik bir kulede yukarı doğru da geçmez. @fig:sepn-not-transitive içindeki resim, her adımı 2. dereceden olan bir kuleyi gösterir. @ex:sepn-normal-examples örneğinin 4. maddesi gereğince her adım normaldir, ama bütün genişleme normal değildir.

::: example ex:sepn-not-transitive (Normal üzerinde normal, normal olmayabilir)
$\alpha = \sqrt[4]{2}$ gerçek pozitif kök olsun ve $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\alpha)$ kulesini düşünün. $\alpha^2 = \sqrt 2$ olduğundan her adımın derecesi en çok 2'dir. $x^4 - 2$ polinomu 2 için Eisenstein ölçütüyle indirgenemezdir, bu yüzden $[\mathbb{Q}(\alpha) : \mathbb{Q}] = 4$ olur ve her adımın derecesi tam olarak 2'dir. İki adım da normaldir. Ama $x^4 - 2$ polinomunun kökleri $\pm\alpha$ ve $\pm i\alpha$ elemanlarıdır ve $\mathbb{Q}(\alpha) \subset \mathbb{R}$ cismi $i\alpha$ elemanını içermez. Dolayısıyla $\mathbb{Q}(\alpha)/\mathbb{Q}$ normal değildir.
:::

::: figure fig:sepn-not-transitive {fig=a5-sepn-not-transitive width=0.8}
$\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt[4]{2})$ kulesi. Her adım 2. derecedendir ve normaldir, ama 4. dereceden genişleme normal değildir. $i$ eklemek, $x^4 - 2$ polinomunun parçalanma cismi olan, 8. dereceden ve $\mathbb{Q}$ üzerinde normal olan $\mathbb{Q}(\sqrt[4]{2}, i)$ cismini verir.
:::

## Normal kapanış

Normal olmayan sonlu bir genişleme, normal olan bir genişlemenin içinde yer alır ve bunların en küçüğü vardır.

::: definition def:sepn-normal-closure (Normal kapanış)
$L/K$ sonlu bir genişleme ve $M$, $L$ cisminin bir genişlemesi olsun. $M/K$ normalse ve $L \subseteq N \subsetneq M$ koşulunu sağlayan hiçbir $N$ cismi $K$ üzerinde normal değilse $M$ cismine $L/K$ için bir **genişlemenin normal kapanışı** (normal closure of an extension) denir.
:::

::: lean def:sepn-normal-closure
:::

Bir tane kurmak için $L = K(\alpha_1, \dots, \alpha_n)$ yazın ve $M$ cismini, $L$ üzerinde $f = m_{\alpha_1}\cdots m_{\alpha_n}$ polinomunun, yani $K$ üzerindeki minimal polinomların çarpımının, bir parçalanma cismi olarak alın. $\alpha_i$ elemanları $f$ polinomunun kökleri arasındadır, bu yüzden $M$ cismi $K$ üzerinde $f$ polinomunun kökleriyle üretilir. Böylece $M$, $K$ üzerinde $f$ polinomunun bir parçalanma cismidir ve @thm:sepn-normal-splitting gereğince normaldir. $N/K$ normal olacak biçimde $L \subseteq N \subseteq M$ ise her $m_{\alpha_i}$ polinomunun $N$ içinde $\alpha_i$ kökü vardır, bu yüzden $N$ üzerinde parçalanır. O zaman $N$, $f$ polinomunun her kökünü içerir ve $N = M$ olur.

@thm:splf-uniqueness gereğince $L/K$ genişlemesinin iki normal kapanışı, $L$'yi sabit bırakan bir izomorfizmayla izomorftur. $\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$ için normal kapanış 6. dereceden $\mathbb{Q}(\sqrt[3]{2}, \omega)$ cismidir. Mathlib'de normal kapanış, verilen bir normal genişlemenin içinde `IntermediateField.normalClosure` olarak vardır.

::: check chk:sepn-normal
1. $\mathbb{Q}(\sqrt[4]{2}, i)$ cismi $\mathbb{Q}(i)$ üzerinde normal midir? $\mathbb{Q}(i)$ cismi $\mathbb{Q}$ üzerinde normal midir?
2. $\omega = e^{2\pi i/3}$ olmak üzere $\mathbb{Q}(\omega)$ cismi $\mathbb{Q}$ üzerinde normal midir?
3. $\mathbb{Q}(\sqrt 2 + \sqrt 3)/\mathbb{Q}$ genişlemesinin normal kapanışını bulun.
:::
