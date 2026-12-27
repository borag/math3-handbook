---
title: Mükemmel cisimler
source: content/A5-galois-theory/04-separability-normality/03-sepn-perfect.md
source_hash: "24860c66"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{F}_p(t)$ üzerinde indirgenemez bir polinomun katlı kökü olabilir. Bunun hiç olmadığı cisimler, Galois teorisinin ayrılabilirlik koşulları olmadan işlediği cisimlerdir.

::: definition def:sepn-perfect (Mükemmel cisim)
$K[x]$ içindeki her indirgenemez polinom ayrılabilir ise $K$ cismine **mükemmel cisim** (perfect field) denir.
:::

::: lean def:sepn-perfect
:::

@thm:sepn-char-zero gereğince karakteristiği 0 olan her cisim mükemmeldir. Karakteristik $p$'de @ex:sepn-xp-t örneği, $p$. kökü olmayan bir $t$ elemanından ayrılamaz bir polinom kurdu. Mükemmelliğin bozulmasının tek yolu budur.

::: theorem thm:sepn-perfect-fields (Hangi cisimler mükemmeldir)
1. Karakteristiği 0 olan her cisim mükemmeldir.
2. Karakteristiği $p > 0$ olan bir $K$ cismi, ancak ve ancak $K$'nin $\operatorname{Fr}(a) = a^p$ Frobenius dönüşümü örten olduğunda, yani $K$'nin her elemanı bir $p$. kuvvet olduğunda mükemmeldir.
3. Her sonlu cisim mükemmeldir.
:::

::: proof
1. Bu, @thm:sepn-char-zero teoreminin 2. maddesidir.

2. $\operatorname{Fr}$ örten olsun ve $f \in K[x]$ indirgenemez ve ayrılamaz olsun. @prop:sepn-inseparable-form gereğince $f = \sum_k b_kx^{kp}$ olur. $c_k^p = b_k$ olacak şekilde $c_k \in K$ seçin. $K[x]$ üzerindeki $p$. kuvvet dönüşümü bir halka homomorfizmasıdır (@prop:idom-frobenius-hom), bu yüzden
$$ f = \sum_k c_k^p(x^k)^p = \Bigl(\sum_k c_kx^k\Bigr)^p . $$
O zaman $f$, $p \geq 2$ olmak üzere bir $p$. kuvvettir ve indirgenemez değildir. Bu bir çelişkidir. Demek ki $K$ mükemmeldir.

Şimdi bir $a \in K$ elemanı bir $p$. kuvvet olmasın. @ex:sepn-xp-t örneğindeki argüman, $t$ yerine $a$ konarak, $x^p - a$ polinomunun indirgenemez olduğunu gösterir. $1 \leq k \leq p - 1$ olmak üzere derecesi $k$ olan bir monik çarpan, $x^p - a$ polinomunun bir $\beta$ kökünü $K$ içine koyardı ve o zaman $a = \beta^p$ olurdu. $x^p - a$ polinomunun türevi 0 olduğundan ayrılamazdır ve $K$ mükemmel değildir.

3. Sonlu bir cismin karakteristiği bir $p$ asalıdır. @prop:idom-frobenius-hom önermesinin 3. maddesi gereğince bu cismin Frobenius dönüşümü örtendir ve madde 2 uygulanır.
:::

::: lean thm:sepn-perfect-fields
:::

Demek ki $\mathbb{F}_p$, $\mathbb{F}_4$, $\mathbb{F}_9$ ve diğer her sonlu cisim mükemmeldir. $\mathbb{F}_p(t)$ ise mükemmel değildir, çünkü $t$'nin $p$. kökü yoktur. A4 aynı olguyla öbür taraftan @pit:idom-frobenius-not-onto uyarısında karşılaştı: $\mathbb{F}_p(t)$'nin Frobenius dönüşümü $t$'yi kaçırır.

::: example ex:sepn-f3-cubic (Sonlu bir cisim üzerinde bir kübik)
$\mathbb{F}_3$ üzerinde $f = x^3 - x + 1$ polinomunun türevi $3x^2 - 1 = -1$'dir. Bu yüzden $f$, indirgenemez olsun ya da olmasın ayrılabilirdir. Aslında $f(0) = f(1) = f(2) = 1$ olduğundan $\mathbb{F}_3$ içinde kökü yoktur, dolayısıyla indirgenemezdir. @thm:sepn-perfect-fields gereğince, $f'$ hesaplamadan da köklerinin farklı olduğunu bilebilirdik.
:::

## Bir kulede ayrılabilirlik

$L/K$ cebirsel olmak üzere $K \subseteq E \subseteq L$ olsun. $K$'den $E$'ye geçmek, bir elemanın ayrılabilir olmasına yalnızca yardım edebilir.

::: proposition prop:sepn-tower (Bir kulede ayrılabilirlik)
$L/K$ cebirsel olmak üzere $K \subseteq E \subseteq L$ cisimler olsun.

1. $\alpha \in L$ elemanı $K$ üzerinde ayrılabilir ise $\alpha$, $E$ üzerinde de ayrılabilirdir.
2. $L/K$ ayrılabilir ise $L/E$ ve $E/K$ ayrılabilirdir.
:::

::: proof
1. $m_{\alpha, K}$ minimal polinomu $E[x]$ içinde yer alır ve kökü $\alpha$'dır, bu yüzden $m_{\alpha, E}$ onu böler. $m_{\alpha, E}$ polinomunun, $m_{\alpha, K}$ polinomunun bir parçalanma cismindeki kökleri, $m_{\alpha, K}$ polinomunun kökleri arasındadır. Kökleri farklı olan bir polinomun böleninin kökleri de farklıdır.

2. $L$'nin her elemanı $K$ üzerinde ayrılabilirdir, madde 1 gereğince $E$ üzerinde de ayrılabilirdir. $E$'nin her elemanı $L$ içinde yer alır, bu yüzden $K$ üzerinde ayrılabilirdir.
:::

::: lean prop:sepn-tower
:::

Karşıtı da doğrudur: $L/E$ ve $E/K$ ayrılabilir ise $L/K$ da ayrılabilirdir. Madde 1 bunu vermez, çünkü $L$'nin bir elemanının $K$ üzerindeki minimal polinomu, $E$ üzerindeki minimal polinomundan daha büyüktür. @cor:sepn-separable-tower bunu, @sec:sepn-embeddings kısmında gömmeleri sayarak ispatlar.

::: pitfall pit:sepn-perfect-not-all (Mükemmellik, taban cismin bir özelliğidir)
$\mathbb{F}_p(t)$ cisminin mükemmel olmaması, onun bütün genişlemelerinin ayrılamaz olduğu anlamına gelmez. $p$ tek sayı olduğunda $\mathbb{F}_p(t)(\sqrt{t})$ genişlemesi ayrılabilirdir, çünkü $x^2 - t$ polinomunun türevi $2x$'tir ve polinom bu türevle aralarında asaldır. Ayrılabilirlik her elemanın bir özelliğidir ve yalnızca mükemmel cisimler bunu bütün cebirsel genişlemeler için garanti eder.
:::

::: check chk:sepn-perfect
1. $\mathbb{F}_2(t^2)$ mükemmel mi? Üzerinde ayrılamaz bir indirgenemez polinom bulun.
2. $\mathbb{F}_p$ üzerinde $x^{p^n} - x$ ve $\mathbb{F}_2$ üzerinde $x^4 + x + 1$ polinomlarının ayrılabilir olduğunu gösterin.
3. $\alpha = \sqrt[3]{2}$ ve $E = \mathbb{Q}(\sqrt[3]{2})$ olsun. $m_{\alpha, \mathbb{Q}}$ ile $m_{\alpha, E}$ polinomlarını karşılaştırın.
:::
