---
title: Kompakt gruplar
source: content/F14-monoidal-categories/10-tannaka-finite-groups/07-tnfg-link-compact.md
source_hash: "412ce669"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kompakt gruplar için Tannaka teoremi {#sec:tnfg-g12-link link=G12}

Bu kısım G12'ye bir bağlantıdır. Sonsuz bir grup için $\operatorname{Aut}^{\otimes}(\omega)$ fazla büyük olabilir. Grubu hangi koşul geri getirir?

$G$ kompakt bir grup, $\operatorname{Rep}(G)$ de onun sonlu boyutlu karmaşık uzaylar üzerindeki sürekli temsillerinin kategorisi olsun. $\overline{V}$ *eşlenik temsili*nin vektörleri ve $G$'nin etkisi aynıdır; bir $z$ sayısı onda, $\overline{z}$'nin $V$'de çarptığı gibi çarpar. Bir $\theta_V \colon V \to V$ doğrusal dönüşümü aynı zamanda bir $\overline{\theta_V} \colon \overline{V} \to \overline{V}$ doğrusal dönüşümüdür. Demek ki $G$'nin bir elemanının ailesi bir eşitliği daha sağlar:
$$ \theta_{\overline{V}} = \overline{\theta_V} . $$ {#eq:tnfg-conjugation}

::: example ex:tnfg-circle (Çember)
$G = U(1)$, mutlak değeri 1 olan karmaşık sayıların grubu olsun. İndirgenemez temsilleri, $n \in \mathbb{Z}$ için, üzerinde $z$'nin $z^n$ ile etki ettiği $L_n$ doğrularıdır ve $L_m \otimes L_n \cong L_{m + n}$ olur. Unutkan funktörün bir $\theta$ tensör otomorfizması, $t_{m + n} = t_m t_n$ ve $t_0 = 1$ olmak üzere, her $L_n$ üzerinde bir $t_n \neq 0$ sayısıdır. Demek ki $t = t_1$ için $t_n = t^n$'dir ve her $t \in \mathbb{C}^\times$ ortaya çıkar. Buna göre $\operatorname{Aut}^{\otimes}(\omega) = \mathbb{C}^\times$'dır ve bu $U(1)$'den daha büyüktür. $L_n$'nin eşleniği $L_{-n}$'dir. Demek ki $L_1$ için @eq:tnfg-conjugation, $t^{-1} = \overline{t}$ olduğunu söyler, dolayısıyla $\lvert t \rvert = 1$ ve $t \in U(1)$ olur.
:::

Tannaka teoremi her $G$ kompakt grubu için aynısını söyler: $\operatorname{Rep}(G)$'nin unutkan funktörünün, @eq:tnfg-conjugation eşitliğini sağlayan bir tensör otomorfizması, tam olarak bir $g \in G$'nin etkisidir. Bu, G12'nin, ispatı çözümünde verilen @exr:pewe-tannaka alıştırması ve [@joyalstreet1991b] içindeki Teorem 20'dir. Eleman tektir, çünkü @thm:pewe-peter-weyl içindeki madde 3 gereğince temsiller $G$'nin noktalarını ayırır.

::: check chk:tnfg-link-compact
1. $\theta$, $U(1)$ için, $L_2$ üzerinde $1$ olan bir tensör otomorfizması olsun. $L_3$ üzerindeki olası değerler nelerdir?
2. $U(1)$'in $\mathbb{Z}/n$ alt grubu için $\operatorname{Aut}^{\otimes}(\omega)$, $\mathbb{C}^\times$'ın hangi alt grubudur?
:::
