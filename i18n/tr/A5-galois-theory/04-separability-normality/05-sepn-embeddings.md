---
title: Gömmeleri saymak
source: content/A5-galois-theory/04-separability-normality/05-sepn-embeddings.md
source_hash: "00ad8ad0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$L$'nin $K$ üzerindeki bir otomorfizması, $L$'den kendisine giden bir dönüşümdür. $L$'den, bütün eşlenikleri içeren büyük bir cisme giden dönüşümleri saymak ve sonra bunlardan hangilerinin $L$'ye düştüğünü sormak daha kolaydır. Bu kısım bu sayımı yapar ve ayrılabilirliği ile normalliği bu sayımdan okur.

$L/K$ bir genişleme ve $M$, $K$'yi içeren bir cisim olsun. $L$'nin $M$ içine bir K-gömmesi, her $c \in K$ için $\sigma(c) = c$ olan bir cisim homomorfizması $\sigma \colon L \to M$'dir. Her cisim homomorfizması gibi bu da birebirdir (@prop:fext-hom-injective). Bu kısım boyunca $L/K$ sonludur ve $M$, $L$'nin her $\alpha$ elemanının $K$ üzerindeki minimal polinomu $m_\alpha$'nın parçalandığı bir $K$ genişlemesidir. $L/K$'nin bir normal kapanışı işe yarar, $K = \mathbb{Q}$ için $\mathbb{C}$ de yarar.

@ex:splf-cbrt2-embeddings örneğinde $\mathbb{Q}(\sqrt[3]{2})$'nin $\mathbb{C}$ içine üç gömmesi bulunmuştu, $x^3 - 2$'nin her kökü için bir tane. @fig:sepn-embeddings içindeki resim bunları gösterir.

::: figure fig:sepn-embeddings {fig=a5-sepn-embeddings width=0.85}
$\mathbb{Q}(\sqrt[3]{2})$'nin $\mathbb{C}$ içine üç gömmesi $\sigma_1, \sigma_2, \sigma_3$. Her biri $\theta = \sqrt[3]{2}$'nin görüntüsüyle belirlenir. Bu görüntü $x^3 - 2$'nin bir kökü olmalıdır: $\theta$, $\omega\theta$ ya da $\omega^2\theta$. Cismi yalnızca $\sigma_1$ kendi içine gönderir.
:::

## Sayım

::: theorem thm:sepn-embeddings (Gömmeleri saymak)
$L/K$ sonlu olsun ve $M$ yukarıdaki gibi olsun.

1. $L$'nin $M$ içine K-gömmelerinin sayısı en çok $[L : K]$'dir ve $M$'nin seçimine bağlı değildir.
2. Bu sayı, ancak ve ancak $L/K$ ayrılabilirse $[L : K]$'ye eşittir.
:::

::: proof
$L = K(\alpha_1, \dots, \alpha_n)$ ve $E_i = K(\alpha_1, \dots, \alpha_i)$ yazalım. Böylece $E_0 = K$ ve $E_n = L$ olur. $d_i = [E_i : E_{i-1}]$ olsun ve $p_i$, $\alpha_i$'nin $E_{i-1}$ üzerindeki, derecesi $d_i$ olan minimal polinomu olsun. $r_i$, $p_i$'nin bir parçalanma cismindeki farklı köklerinin sayısı olsun.

Bir K-gömmesi $\sigma \colon E_{i-1} \to M$ seçelim. $p_i$, $E_{i-1}[x]$ içinde $m_{\alpha_i}$'yi böler. Dolayısıyla $p_i^\sigma$, $M$ üzerinde parçalanan $m_{\alpha_i}^\sigma = m_{\alpha_i}$'yi böler. Yani $p_i^\sigma$, $M$ üzerinde parçalanır. $\sigma$ görüntüsü üzerine bir izomorfizma olduğundan $p_i^\sigma$'nın farklı köklerinin sayısı $p_i$'ninkiyle aynıdır, yani $r_i$'dir. @thm:splf-extension gereğince $\sigma$, tam olarak $r_i$ farklı biçimde bir $E_i \to M$ gömmesine genişler.

$i$ üzerinden tümevarımla, $E_i$'nin $M$ içine K-gömmelerinin sayısı $r_1r_2\cdots r_i$'dir. $i = n$ için sayı, kule yasası gereğince $r_1\cdots r_n \leq d_1\cdots d_n = [L : K]$'dir. $r_i$ sayıları $M$'ye bağlı değildir. Bu, madde 1'i ispatlar.

$L/K$ ayrılabilirse her $\alpha_i$, $K$ üzerinde ayrılabilirdir. @prop:sepn-tower gereğince $E_{i-1}$ üzerinde de ayrılabilirdir. O zaman her $i$ için $r_i = d_i$ olur ve sayı $[L : K]$'dir. Tersine, sayının $[L : K]$ olduğunu varsayalım ve $\alpha \in L$ alalım. Sayı üreteçlere bağlı değildir, bu yüzden $\alpha_1 = \alpha$ alabiliriz. Her $i$ için $r_i \leq d_i$ olduğundan ve çarpımlar eşit olduğundan $r_1 = d_1$ olur. Böylece $m_\alpha$'nın kökleri farklıdır ve $\alpha$ ayrılabilirdir.
:::

::: lean thm:sepn-embeddings
:::

::: definition def:sepn-separable-degree (Ayrılabilir derece)
$L/K$ sonlu olsun. $L$'nin yukarıdaki gibi bir $M$ cismi içine K-gömmelerinin sayısına **ayrılabilir derece** (separable degree) denir ve bu sayı $[L : K]_s$ ile gösterilir.
:::

::: lean def:sepn-separable-degree
:::

Dolayısıyla $[L : K]_s \leq [L : K]$ olur ve eşitlik ancak ve ancak $L/K$ ayrılabilirse sağlanır. $\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$ için ikisi de 3'tür. @ex:sepn-xp-t örneğindeki $K(\beta)/K$ genişlemesinde, $K = \mathbb{F}_p(t)$ ve $\beta^p = t$ iken, $x^p - t$'nin tek kökü $\beta$'dır. Yani $[K(\beta) : K]_s = 1$ iken $[K(\beta) : K] = p$'dir. Mathlib gömmeleri `Field.finSepDegree` ile sayar.

## Kuleler

İspat genişlemeleri adım adım saydı ve aynı sayım her ara cisim için işe yarar.

::: corollary cor:sepn-separable-tower (Ayrılabilir dereceler çarpılır)
$K \subseteq E \subseteq L$ olsun ve $L/K$ sonlu olsun.

1. $[L : K]_s = [L : E]_s\,[E : K]_s$.
2. $L/K$ ancak ve ancak $L/E$ ve $E/K$ ayrılabilirse ayrılabilirdir.
3. $L = K(\alpha_1, \dots, \alpha_n)$ ise ve her $\alpha_i$, $K$ üzerinde ayrılabilirse $L/K$ ayrılabilirdir.
:::

::: proof
1. Önce $E$'nin $K$ üzerindeki üreteçlerini, sonra $L$'nin $E$ üzerindeki üreteçlerini seçin. @thm:sepn-embeddings teoreminin ispatında ilk $r_i$'lerin çarpımı $[E : K]_s$, geri kalanların çarpımı $[L : E]_s$'dir. $m_{\alpha, E}$, $m_{\alpha, K}$'yi böldüğünden $M$ cismi $L/E$ için de işe yarar.

2. Bir yön @prop:sepn-tower önermesidir. $L/E$ ve $E/K$ ayrılabilirse madde 1 ve @thm:sepn-embeddings gereğince $[L : K]_s = [L : E][E : K] = [L : K]$ olur. Yani $L/K$ ayrılabilirdir.

3. Bu üreteçlerle @thm:sepn-embeddings teoreminin ispatında, @prop:sepn-tower gereğince her $\alpha_i$, $E_{i-1}$ üzerinde ayrılabilirdir, dolayısıyla $r_i = d_i$ olur. Sayı $[L : K]$'dir ve $L/K$ ayrılabilirdir.
:::

::: lean cor:sepn-separable-tower
:::

Madde 3, yalnızca üreteçleri kontrol ettiğimiz anlamına gelir. $\mathbb{Q}(\sqrt[3]{2}, \omega)$, $\mathbb{Q}$ üzerinde ayrılabilirdir, çünkü $\sqrt[3]{2}$ ve $\omega$ ayrılabilirdir. Karakteristik 0'da bu zaten açıktı. Ayrılabilir bir polinomun parçalanma cismi, bu polinomun köklerinden üretildiği için ayrılabilir bir genişlemedir.

## Otomorfizmalar

$L$'nin $K$ üzerindeki bir otomorfizması, görüntüsü $L$ olan bir $L \to M$ K-gömmesidir. Dolayısıyla gömmelerin sayısı grubu sınırlar.

::: proposition prop:sepn-aut-equality (Otomorfizma sınırına ne zaman ulaşılır)
$L/K$ sonlu olsun. O zaman şu eşitsizlikler sağlanır:
$$ \lvert\operatorname{Aut}(L/K)\rvert \leq [L : K]_s \leq [L : K] , $$
ayrıca $\lvert\operatorname{Aut}(L/K)\rvert = [L : K]$ eşitliği ancak ve ancak $L/K$ normal ve ayrılabilirse sağlanır.
:::

::: proof
$L \subseteq M$ olacak biçimde yukarıdaki gibi bir $M$ alın, örneğin $L/K$'nin bir normal kapanışı. $\operatorname{Aut}(L/K)$'nin her elemanı, ardından $L \subseteq M$ kapsaması uygulanınca $M$ içine bir K-gömmesi olur. Bu, eşitsizlikleri verir.

$L/K$ normal ve ayrılabilir olsun ve $\sigma \colon L \to M$ bir K-gömmesi olsun. $\alpha \in L$ için $\sigma(\alpha)$, $m_\alpha$'nın bir köküdür ve $L/K$ normal olduğundan bu köklerin hepsi $L$ içindedir. Yani $\sigma(L) \subseteq L$. İkisinin de $K$ üzerindeki derecesi $[L : K]$'dir, dolayısıyla $\sigma(L) = L$ olur ve $\sigma$ bir otomorfizmadır. Böylece $\lvert\operatorname{Aut}(L/K)\rvert = [L : K]_s = [L : K]$ olur.

$\lvert\operatorname{Aut}(L/K)\rvert = [L : K]$ olsun. O zaman $[L : K]_s = [L : K]$ olur, yani $L/K$ ayrılabilirdir. Ayrıca $M$ içine her K-gömmesi bir otomorfizmadan gelir, yani $L$'yi $L$'nin üzerine gönderir. $\alpha \in L$ alın ve $\beta \in M$, $m_\alpha$'nın bir kökü olsun. @thm:splf-extension gereğince $\alpha \mapsto \beta$ olan bir $K(\alpha) \to M$ K-gömmesi vardır. Bu gömme $L$'ye genişler, çünkü @thm:sepn-embeddings teoreminin ispatında her adımda $r_i \geq 1$ genişleme vardır. Görüntüsü $L$'dir, dolayısıyla $\beta \in L$ olur. Böylece $m_\alpha$, $L$ üzerinde parçalanır ve $L/K$ normaldir.
:::

::: lean prop:sepn-aut-equality
:::

Bir parçalanma cismi için bu önerme @thm:splf-aut-bound teoremini keskinleştirir: eşitlik, her ayrılabilir polinomun parçalanma cismi için sağlanır ve normal olmayan hiçbir genişleme için sağlanmaz. Bu iki durum, kısmın başındaki iki aksaklıktır. $\mathbb{Q}(\sqrt[3]{2})$ ayrılabilir ama normal değildir, bu yüzden üç gömmesi ve bir otomorfizması vardır. $\mathbb{F}_p(t)$ üzerinde $K(\beta)$, $x^p - t$'nin parçalanma cismi olarak normaldir. Ayrılabilir olmadığı için bir gömmesi ve bir otomorfizması vardır. Bölüm 6, normal ve ayrılabilir bir genişlemeye Galois genişlemesi der.

::: check chk:sepn-embeddings
1. $\mathbb{Q}(\sqrt[4]{2})$'nin $\mathbb{C}$ içine kaç gömmesi vardır? $\mathbb{Q}(\sqrt[4]{2})$'nin kaç otomorfizması vardır?
2. $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ ve $K = \mathbb{Q}$ için $[L : K]_s$ kaçtır?
3. $K = \mathbb{F}_p(t)$ ve $L = K(\beta)$ olsun, $\beta^p = t$. $\operatorname{Aut}(L/K)$ aşikâr mıdır?
:::
