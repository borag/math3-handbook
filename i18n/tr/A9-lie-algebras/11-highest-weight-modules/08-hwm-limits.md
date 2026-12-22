---
title: "Sonlu boyutun ötesinde"
source: content/A9-lie-algebras/11-highest-weight-modules/08-hwm-limits.md
source_hash: "a9e9049d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{sl}_2$'nin bir Verma modülünün alt modülleri yine Verma modülleridir. Daha büyük cebirler için de Verma modülleri arasındaki dönüşümler bilinmektedir. Bu kısım ilk olguları ispatlar ve iki ana teoremi ifade eder.

## Verma modülleri arasındaki dönüşümler

::: proposition prop:hwm-verma-injective (Dönüşümler birebirdir) {lean="none: Mathlib has no Verma modules and no PBW theorem"}
$\lambda, \mu \in H^*$ olsun. Sıfırdan farklı her $M(\mu) \to M(\lambda)$ homomorfizması birebirdir. Böyle bir homomorfizma varsa $\mu \leq \lambda$'dır.
:::

::: proof
$\varphi$ böyle bir homomorfizma olsun. @prop:hwm-verma-free gereğince $u \in U(\mathfrak{n}^-)$ olmak üzere $\varphi(v_\mu) = uv_\lambda$'dır. $v_\mu$, $M(\mu)$'yü ürettiğinden $u \neq 0$'dır. $M(\mu)$'nün her elemanı, $u' \in U(\mathfrak{n}^-)$ olmak üzere $u'v_\mu$'dür ve görüntüsü $u'uv_\lambda$'dır. $u' \neq 0$ ise @cor:pbw-domain gereğince $u'u \neq 0$'dır ve görüntü $0$ değildir. İkinci iddia, $\mu$, $M(\lambda)$'nın bir ağırlığı olduğu için geçerlidir.
:::

@lem:hwm-simple-step gereğince, bir $\alpha$ basit kökü için $\lambda(h_\alpha)$, $\geq 0$ olan bir tam sayı olduğunda böyle dönüşümler vardır: $m = \lambda(h_\alpha)$ olmak üzere $M(\lambda - (m + 1)\alpha) \subseteq M(\lambda)$ elde ederiz. Örüntüyü görmek için şunu koyalım:
$$ \rho = \tfrac12\sum_{\beta \in \Phi^+} \beta . $$ {#eq:hwm-rho}
$\mathfrak{sl}_2$ için bu $\rho = \tfrac12\alpha$'dır, dolayısıyla $\rho(h) = 1$'dir. $\mathfrak{sl}_3$ için $\rho = \alpha_1 + \alpha_2$ ve $\rho(h_{\alpha_1}) = \rho(h_{\alpha_2}) = 2 - 1 = 1$'dir.

Genel olarak her $\alpha$ basit kökü için $\rho(h_\alpha) = 1$'dir. Çünkü $s_\alpha$, $\alpha$ dışındaki pozitif kökleri permüte eder (@lem:wgrp-simple-permutes) ve $\alpha$'yı $-\alpha$'ya götürür. Bu, $s_\alpha(\rho) = \rho - \alpha$ ve $\rho(h_\alpha) = 1$ verir. Demek ki yukarıdaki alt modülün en yüksek ağırlığı şudur:
$$ \lambda - (\lambda + \rho)(h_\alpha)\,\alpha = s_\alpha(\lambda + \rho) - \rho . $$ {#eq:hwm-dot}
Sağ taraf her $\alpha$ pozitif kökü için anlamlıdır. $\mathfrak{sl}_2$ için bu, $\lambda \mapsto -\lambda - 2$ yansımasıdır.

## İki teorem

$\lambda, \mu \in H^*$ ve $\alpha \in \Phi^+$ için, $(\lambda + \rho)(h_\alpha)$, $\geq 1$ olan bir tam sayı ve $\mu = s_\alpha(\lambda + \rho) - \rho$ ise $\mu$, $\lambda$'nın bir adım altındadır deriz. Çeşitli $\alpha$'lar için $\lambda$'dan $\mu$'ye böyle adımlardan oluşan bir zincir varsa $\mu \preceq \lambda$ yazarız. Zincir boş olabilir.

İki teoremi ispatsız ifade ediyoruz.

Verma teoremi [@verma1968] şunu söyler: $\mu \preceq \lambda$ ise sıfırdan farklı bir $M(\mu) \to M(\lambda)$ homomorfizması vardır ve bir çarpan farkıyla biriciktir. @prop:hwm-verma-injective gereğince birebirdir. Demek ki $M(\lambda)$, $M(\mu)$'ye izomorf tam olarak bir alt modül içerir.

Bernstein, Gelfand ve Gelfand'ın bir teoremi [@bernstein1971] karşıtını verir. Sıfırdan farklı bir $M(\mu) \to M(\lambda)$ homomorfizması varsa $\mu \preceq \lambda$'dır. Daha fazlasını ispatlarlar. Her Verma modülünün, bölüm modülleri indirgenemez olan sonlu bir alt modüller zinciri vardır. Her bölüm modülü bir $L(\mu)$'dür ve $L(\mu)$, $M(\lambda)$ için ancak ve ancak $\mu \preceq \lambda$ ise ortaya çıkar.

İki teorem de $\mathbb{C}$ üzerindeki her yarı basit $\mathfrak{g}$ ve bütün $\lambda, \mu \in H^*$ için geçerlidir. İspatları şuradadır: [@etingof2024, Lemma 15.9 ile Teorem 15.11 ve 20.13]. @exr:hwm-verma-maps, Verma teoreminin varlık iddiasını $\mathfrak{sl}_3$ için ispatlar.

::: example ex:hwm-six ($\mathfrak{sl}_3$ için $M(0)$ içinde altı Verma modülü)
$\mathfrak{g} = \mathfrak{sl}_3$ ve $\lambda = 0$ olsun, dolayısıyla $\lambda + \rho = \rho = \alpha_1 + \alpha_2$'dir. Üç yansımayla yapılan adımlar, olabildiğince yinelendiğinde, şu ağırlıklara ulaşır:
$$ 0, \quad -\alpha_1, \quad -\alpha_2, \quad -2\alpha_1 - \alpha_2, \quad -\alpha_1 - 2\alpha_2, \quad -2\alpha_1 - 2\alpha_2 . $$
$\rho$ kadar kaydırıldıktan sonra bunlar altı köktür, dolayısıyla altı farklı ağırlıktır. İki teoreme göre $M(0)$, tam olarak en yüksek ağırlıkları bunlar olan altı Verma modülünü içerir. $-2\alpha_1 - 2\alpha_2$'de hiçbir $(\mu + \rho)(h_\alpha)$ pozitif değildir, dolayısıyla $M(-2\alpha_1 - 2\alpha_2)$ indirgenemezdir.
:::

## Bu modüllerin kategorisi

Verma modülleri ve bölüm modülleri, Bernstein, Gelfand ve Gelfand'ın ortaya koyduğu bir modül kategorisinde yaşar. Buna $\mathcal{O}$ kategorisi denir. Nesneleri, $\mathfrak{g}$'nin şu üç özelliği olan $V$ modülleridir [@etingof2024, Tanım 15.1].

- $V$'yi sonlu sayıda vektör üretir.
- $V$, ağırlık uzaylarının direkt toplamıdır.
- Sonlu sayıda $\lambda_1, \dots, \lambda_r \in H^*$ vardır, öyle ki $V$'nin her $\mu$ ağırlığı, bir $i$ için $\mu \leq \lambda_i$'yi sağlar.

@thm:hwm-structure gereğince her en yüksek ağırlık modülü, $r = 1$ ile, bir nesnedir.

İndirgenemez her $V$ nesnesi $L(\lambda)$'lardan biridir. Çünkü üçüncü özellik, verilen bir ağırlığın üstünde yalnızca sonlu sayıda ağırlık bırakır, dolayısıyla $V$'nin maksimal bir $\lambda$ ağırlığı vardır. $V_\lambda$'nın sıfırdan farklı bir vektörü, $V$'yi üreten bir en yüksek ağırlık vektörüdür.

## Sonsuz boyutlu cebirler

Kuruluş, @eq:hwm-triangular gibi bir ayrışım, bir PBW teoremi ve ağırlıklar üzerinde bir sıralama gerektirir. $\dim \mathfrak{g}$'nin sonlu olmasını gerektirmez. Kac-Moody cebirlerinin böyle bir ayrışımı vardır ve sonsuz sayıda pozitif kökleri olabilir. Aynı türden Verma modülleri ve indirgenemez $L(\lambda)$ bölüm modülleri vardır [@kac1990, Bölüm 9]. Bu cebirleri A20 cildi ele alır.

::: check chk:hwm-limits
1. $\mathfrak{g} = \mathfrak{sl}_2$ olsun. Hangi $\lambda$'lar için $\mu \preceq \lambda$ olan bir $\mu \neq \lambda$ vardır? @prop:hwm-sl2-verma ile karşılaştırın.
2. $\mathfrak{sl}_3$ için $\lambda(h_{\alpha_1}) = \lambda(h_{\alpha_2}) = -\tfrac12$ olsun. Hangi pozitif kök için $\lambda$'nın altına bir adım atabilirsiniz ve hangi ağırlığa ulaşırsınız?
:::
