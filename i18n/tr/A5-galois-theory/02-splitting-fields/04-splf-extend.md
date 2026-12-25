---
title: İzomorfizmaları genişletmek
source: content/A5-galois-theory/02-splitting-fields/04-splf-extend.md
source_hash: "b35f6c40"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:splf-roots içinde, $\theta = \sqrt[3]{2}$ sayısını $\omega\theta$ sayısına götüren bir $\mathbb{Q}(\theta) \to \mathbb{Q}(\omega\theta)$ izomorfizması bulundu. Bu izomorfizma $\mathbb{Q}$'yu sabit bırakır ve $x^3 - 2$ polinomunun bir kökünü başka bir köke götürür. Bu kısım bu kurulumu genelleştirir. Taban cisimlerin bir $\sigma \colon K \to K'$ izomorfizmasıyla başlar. Bu izomorfizmanın birim dönüşüm olması gerekmez.

## Polinomlar ve izomorfizmalar

$\sigma \colon K \to K'$ bir cisim izomorfizması olsun. $f = \sum a_i x^i \in K[x]$ için şunu tanımlayın:
$$ f^\sigma = \sum \sigma(a_i)\, x^i \in K'[x] . $$
$f \mapsto f^\sigma$ dönüşümü, $\sigma$'yı genişleten ve $x$'i $x$'e götüren $K[x] \to K'[x]$ halka homomorfizmasıdır (A4, @prop:pring-universal). Tersi $g \mapsto g^{\sigma^{-1}}$ dönüşümüdür, bu yüzden bir halka izomorfizmasıdır. Dereceleri ve baş katsayıları korur. İndirgenemez polinomları indirgenemez polinomlara götürür, çünkü $f^\sigma$ polinomunun bir çarpanlara ayrılışı $\sigma^{-1}$ ile $f$ polinomunun bir çarpanlara ayrılışına geri taşınır. $\sigma$ birim dönüşüm ise $f^\sigma = f$ olur.

::: theorem thm:splf-extension (Bir izomorfizmayı basit genişlemeye genişletmek)
$\sigma \colon K \to K'$ bir cisim izomorfizması olsun. $\alpha$, $K$ üzerinde cebirsel olsun ve minimal polinomu $m$ olsun. $\alpha'$ da $K'$ cisminin bir genişlemesinde $m^\sigma$ polinomunun bir kökü olsun. O zaman her $c \in K$ için $\tau(c) = \sigma(c)$ ve $\tau(\alpha) = \alpha'$ koşullarını sağlayan tek bir
$$ \tau \colon K(\alpha) \to K'(\alpha') $$
izomorfizması vardır. Ayrıca $M$, $K'$ cisminin bir genişlemesi olsun. $K$ üzerinde $\sigma$ ile uyuşan $K(\alpha) \to M$ homomorfizmaları, $m^\sigma$ polinomunun $M$ içindeki farklı kökleriyle birebir karşılık gelir. Dolayısıyla bunlardan en çok $\deg m = [K(\alpha) : K]$ tane vardır.
:::

::: proof
$m^\sigma$ polinomu moniktir, indirgenemezdir ve $\alpha'$ onun bir köküdür. Bu yüzden $\alpha'$ elemanının $K'$ üzerindeki minimal polinomudur (@prop:fext-minpoly-unique). Şimdi üç izomorfizmayı bileştirin:
$$ K(\alpha) \longrightarrow K[x]/(m) \longrightarrow K'[x]/(m^\sigma) \longrightarrow K'(\alpha') . $$
Birincisi $f + (m) \mapsto f(\alpha)$ dönüşümünün tersidir. Üçüncüsü $g + (m^\sigma) \mapsto g(\alpha')$ dönüşümüdür (@thm:fext-simple-structure). Ortadaki $f + (m) \mapsto f^\sigma + (m^\sigma)$ dönüşümüdür. İyi tanımlıdır ve birebir örtendir, çünkü $f \mapsto f^\sigma$ bir halka izomorfizmasıdır ve $(m)$ idealini $(m^\sigma)$ idealinin üzerine götürür. Bileşke $\tau$, $c \in K$ elemanını $\sigma(c)$ elemanına, $\alpha$ elemanını $\alpha'$ elemanına götürür.

$K(\alpha)$ cisminin her elemanı, $c_i \in K$ olmak üzere $\sum_{i<n} c_i\alpha^i$ biçimindedir. $K$ üzerinde $\sigma$ ile uyuşan bir $\rho$ homomorfizması bu elemanı $\sum \sigma(c_i)\rho(\alpha)^i$ elemanına götürür. Dolayısıyla $\rho(\alpha)$ değeri $\rho$'yu belirler ve bu, $\tau$'nun tek olduğunu ispatlar. Bu değer $m^\sigma$ polinomunun bir köküdür, çünkü $0 = \rho(m(\alpha)) = m^\sigma(\rho(\alpha))$. Tersine, $m^\sigma$ polinomunun $M$ içindeki her $\alpha'$ kökü, teoremin ilk kısmı gereğince böyle bir homomorfizma verir. Böylece homomorfizmalar, $m^\sigma$ polinomunun $M$ içindeki farklı kökleriyle karşılık gelir ve en çok $\deg m^\sigma = \deg m$ kök vardır.
:::

::: lean thm:splf-extension
:::

@fig:splf-extend, teoremi bir kare olarak çiziyor. Dikey çizgiler içerme dönüşümleridir. Yatay oklar altta $\sigma$, üstte onun genişlemesi $\tau$'dur.

::: figure fig:splf-extend {fig=a5-splf-extend width=0.8}
$\sigma \colon K \to K'$ dönüşümünü $\tau \colon K(\alpha) \to K'(\alpha')$ dönüşümüne genişletmek. $\alpha$ elemanının minimal polinomu $m$, $m^\sigma$ polinomuna gider ve $\alpha$, $m^\sigma$ polinomunun herhangi bir $\alpha'$ köküne gidebilir. $\alpha'$ için yapılan her seçim tek bir $\tau$ verir.
:::

::: example ex:splf-cbrt2-embeddings (Q(∛2) cisminden çıkan üç dönüşüm)
$K = K' = \mathbb{Q}$ olsun, $\sigma$ birim dönüşüm olsun, $\alpha = \theta = \sqrt[3]{2}$ olsun ve $M = \mathbb{C}$ olsun. $m^\sigma = x^3 - 2$ polinomunun $\mathbb{C}$ içinde üç farklı kökü vardır, dolayısıyla $\mathbb{Q}(\theta) \to \mathbb{C}$ biçiminde tam üç homomorfizma vardır. Bunlar $\theta$ elemanını $\theta$, $\omega\theta$ ve $\omega^2\theta$ elemanlarına götürür. Yalnızca birincisinin görüntüsü $\mathbb{R}$ içindedir. $M = \mathbb{R}$ alındığında tek bir homomorfizma vardır, çünkü $x^3 - 2$ polinomunun tek bir gerçek kökü vardır.
:::

::: example ex:splf-sqrt2-sqrt3-extend (Bir eşlenik almayı genişletmek)
$K = K' = \mathbb{Q}(\sqrt 2)$ olsun ve $\sigma$, $a + b\sqrt 2 \mapsto a - b\sqrt 2$ eşlenik alma dönüşümü olsun. Bu bir izomorfizmadır, çünkü $\sqrt 2$ ve $-\sqrt 2$ sayılarının ikisi de $x^2 - 2$ polinomunun köküdür (@thm:splf-extension, $\mathbb{Q}$ üzerinde). $\sqrt 3$ sayısının $K$ üzerindeki minimal polinomu $x^2 - 3$ polinomudur, çünkü $\sqrt 3 \notin \mathbb{Q}(\sqrt 2)$ olur. Ayrıca $(x^2 - 3)^\sigma = x^2 - 3$ olur. Kökleri $\pm\sqrt 3$, $\sigma$ dönüşümünün $\mathbb{Q}(\sqrt 2, \sqrt 3)$ cismine iki genişlemesini verir:
$$ \sqrt 2 \mapsto -\sqrt 2, \ \sqrt 3 \mapsto \sqrt 3 \qquad\text{ve}\qquad \sqrt 2 \mapsto -\sqrt 2, \ \sqrt 3 \mapsto -\sqrt 3 . $$
$K$ cisminin birim dönüşümünün iki genişlemesiyle birlikte bu, $\mathbb{Q}$'yu sabit bırakan dört $\mathbb{Q}(\sqrt 2, \sqrt 3) \to \mathbb{Q}(\sqrt 2, \sqrt 3)$ dönüşümü verir. @sec:splf-automorphisms içinde başka dönüşüm olmadığı gösterilir.
:::

::: pitfall pit:splf-root-of-image (Görüntü, görüntü polinomunun bir kökü olmalıdır)
$\alpha'$ kökü $m$ polinomunun değil, $m^\sigma$ polinomunun kökü olmalıdır. $K = \mathbb{Q}(\sqrt 2)$ olsun, $\sigma$ eşlenik alma dönüşümü olsun ve $\alpha$, $m = x^2 - \sqrt 2$ polinomunun bir kökü olsun. O zaman $m^\sigma = x^2 + \sqrt 2$ olur. $\sigma$ dönüşümünün bir genişlemesi $\alpha$ elemanını $-\sqrt 2$ sayısının bir kareköküne götürmelidir, $\pm\alpha$ elemanlarına değil. $\alpha \mapsto \alpha$ göndermesi $\sigma(\sqrt 2) = \sigma(\alpha^2) = \alpha^2 = \sqrt 2$ sonucunu verir ve bu bir çelişkidir.
:::

::: check chk:splf-extend
1. Kaç tane $\mathbb{Q}(\sqrt[4]{2}) \to \mathbb{C}$ homomorfizması vardır? Bunlardan kaçının görüntüsü $\mathbb{R}$ içindedir?
2. $\sigma$, $\mathbb{C}$ üzerinde karmaşık eşlenik alma dönüşümü olsun ve $f = x^2 - ix - 1$ olsun. $f^\sigma$ polinomunu hesaplayın.
3. Kaç tane $\mathbb{F}_4 \to \mathbb{F}_4$ homomorfizması $\mathbb{F}_2$ cismini sabit bırakır?
:::
