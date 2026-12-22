---
title: "Kostant bölüntü fonksiyonu"
source: content/A9-lie-algebras/12-weyl-character-formula/08-wchf-kostant.md
source_hash: "18326e81"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Freudenthal formülü, daha yüksek bütün ağırlıkların katlılıklarını gerektirir. Kostant formülü tek bir katlılığı, @def:hwm-partition-function tanımındaki $p$ bölüntü fonksiyonunun değerlerinin alterne bir toplamı olarak, doğrudan verir.

## Formül

::: proposition prop:wchf-kostant (Kostant katlılık formülü) {lean="none: needs the Weyl character formula and the partition function; Mathlib does not have the formula"}
$\lambda \in \Lambda^+$ ve $\mu \in \Lambda$ olsun. O zaman
$$ m_\lambda(\mu) = \sum_{w \in W} \varepsilon(w)\, p\bigl(w(\lambda + \rho) - (\mu + \rho)\bigr) . $$ {#eq:wchf-kostant}
:::

::: proof
@sec:wchf-character-formula kısmındaki $\mathcal{E}$ halkasında çalışın. @thm:wchf-character-formula ve @lem:wchf-verma-character gereğince $D$'ye bölebiliriz ve @eq:wchf-partition şunu verir:
$$ \operatorname{ch} L(\lambda) = D^{-1}A_{\lambda + \rho} = \sum_{w \in W}\sum_{\gamma \in Q^+} \varepsilon(w)p(\gamma)\, e^{w(\lambda + \rho) - \rho - \gamma} . $$
Üs, ancak ve ancak $\gamma = w(\lambda + \rho) - (\mu + \rho)$ ise $\mu$'dür. Bu, $Q^+$'da değilse $p$ altındaki değeri $0$'dır. Demek ki $e^\mu$'nün katsayısı @eq:wchf-kostant eşitliğinin sağ tarafıdır.
:::

$w = 1$ için terim, $\mu$'nün $M(\lambda)$'daki katlılığı olan $p(\lambda - \mu)$'dür. Öteki terimler onu düzeltir. Modüller dilinde bunlar, @eq:wchf-verma-sum içindeki öteki Verma modüllerine aittir.

## $A_2$ durumu

@eq:hwm-partition-a2 gereğince, $a, b \geq 0$ tam sayıları için $p(a\alpha_1 + b\alpha_2) = \min(a, b) + 1$'dir. Demek ki $p(\alpha_1 + \alpha_2) = 2$ ve $p(2\alpha_1 + 2\alpha_2) = 3$'tür (@fig:wchf-kostant).

::: figure fig:wchf-kostant {fig=a9-wchf-kostant width=0.95}
$A_2$'nin pozitif köklerinin, $p$'nin saydığı toplamları. Solda $\alpha_1 + \alpha_2$'yi yazmanın iki yolu. Sağda $2\alpha_1 + 2\alpha_2$'yi yazmanın üç yolu. Her yol $0$'dan toplama gider. Okların sırası önemli değildir, dolayısıyla her aile tek bir sırayla çizilmiştir.
:::

::: example ex:wchf-kostant-adjoint (Adjoint modülün iki ağırlığı)
$\mathfrak{g} = \mathfrak{sl}_3$ ve $\lambda = (1, 1)$ olsun, dolayısıyla $\rho = \alpha_1 + \alpha_2$ olmak üzere $\lambda + \rho = 2\rho$'dur. Altı $w(2\rho)$ noktası köklerin iki katlarıdır.

$\mu = 0$ için $p(w(2\rho) - \rho)$ gerekir. $w = 1$ için bu $p(\rho) = 2$'dir. Sıradaki noktalar, $Q^+$'da olmayan $2\alpha_1 - \rho = \alpha_1 - \alpha_2$ ve $2\alpha_2 - \rho$'dur. Demek ki yalnız bir terim $0$'dan farklıdır ve $m_\lambda(0) = 2$'dir.

$\mu = -\rho$ için $p(w(2\rho))$ gerekir. $w = 1$ için bu $p(2\alpha_1 + 2\alpha_2) = 3$'tür. $s_1$, $s_2$ yansımaları, $p = 1$ ve $-$ işaretiyle, $2\alpha_2$ ve $2\alpha_1$'i verir. Öteki üç nokta negatiftir. Demek ki, $W$ altındaki simetriden dolayı olması gerektiği gibi, $m_\lambda(-\rho) = 3 - 1 - 1 = 1$'dir.
:::

Örnek, formülün nasıl iyi kullanılacağını gösterir. Cevap yalnızca $\mu$'nün yörüngesine bağlıdır ve baskın bir $\mu$ için az sayıda terim $0$'dan farklıdır.

## Bölüntü fonksiyonu için bir indirgeme bağıntısı

@eq:wchf-kostant formülünde, $\mu = -\gamma$ ile, $\lambda = 0$ alın. $L(0)$ modülünün yalnızca $0$ ağırlığı vardır. Demek ki $\gamma \neq 0$ olan $\gamma \in Q^+$ için
$$ p(\gamma) = -\sum_{w \neq 1} \varepsilon(w)\, p\bigl(\gamma - (\rho - w\rho)\bigr) . $$ {#eq:wchf-partition-recursion}
$A_2$ için, $w \neq 1$ olan beş $\rho - w\rho$ vektörü $\alpha_1$, $\alpha_2$, $2\alpha_1 + \alpha_2$, $\alpha_1 + 2\alpha_2$ ve $2\alpha_1 + 2\alpha_2$'dir. @eq:wchf-partition-recursion içindeki beş terimin işaretleri $+, +, -, -, +$'dır. $\gamma = \alpha_1 + \alpha_2$ için bu, $p(\gamma) = p(\alpha_2) + p(\alpha_1) = 2$ verir.

Kostant formülündeki terimlerin sayısı $\lvert W\rvert$'dir. $E_8$ için bu $696729600$'dür, dolayısıyla orada Freudenthal formülü daha iyi araçtır. Kostant formülünün gücü açık olmasıdır. @exr:wchf-kostant-source, onu $\mathfrak{sl}_3$ için bütün katlılıkları bulmakta kullanır.

::: check chk:wchf-kostant
1. $\mathfrak{sl}_2$ için Kostant formülünü yazın ve $m_\lambda(\mu)$'nün $1$ ya da $0$ olduğunu kontrol edin.
2. $\mathfrak{sl}_3$ ve bir $k \geq 0$ tam sayısıyla $\lambda = k\rho$ için $m_\lambda(0)$'ı bulun.
:::
