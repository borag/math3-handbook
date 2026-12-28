---
title: "Alıştırmalar"
source: content/A7-commutative-algebra/12-flatness/exercises.md
source_hash: "5d98686a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:flt-rationals {level=1}
@thm:flt-ideal-criterion ile $\mathbb{Q}$'nun düz bir $\mathbb{Z}$-modülü olduğunu ve $\mathbb{Z}/2$'nin olmadığını gösterin. $\mathbb{Z}/2$ ile tensörlendikten sonra birebir olmayan birebir bir $\mathbb{Z}$-modülü dönüşümü verin.
:::

::: exercise exr:flt-summand {level=1}
Düz bir modülün bir direkt toplam teriminin düz olduğunu tanımdan gösterin. Düz bir modülün bir alt modülü düz müdür?
:::

::: exercise exr:flt-not-faithful {level=1}
$\mathbb{Z} \to \mathbb{Q}$'nun düz olduğunu ve sadık düz olmadığını gösterin. $\mathbb{Z}$-modüllerinin, tam olmayan ama $\mathbb{Q}$ ile tensörlendikten sonra tam olan bir dizisini bulun. $0 \notin S$ olan hangi $S \subseteq \mathbb{Z}$ çarpımsal kümeleri için $\mathbb{Z} \to S^{-1}\mathbb{Z}$ sadık düzdür?
:::

::: exercise exr:flt-dedekind {level=2}
@prop:flt-dedekind önermesini ispatlayın.

1. Herhangi bir tamlık bölgesi üzerinde düz bir modülün burulmasız olduğunu gösterin.
2. $M$, $A$ Dedekind bölgesi üzerinde burulmasız olsun. $M_{\mathfrak{m}}$'nin $A_{\mathfrak{m}}$ üzerinde burulmasız ve düz olduğunu gösterin.
3. Sonucu çıkarın. $\mathbb{Z}[\sqrt{-5}]/(3)$, $\mathbb{Z}[\sqrt{-5}]$ üzerinde düz müdür?
:::

::: exercise exr:flt-xy-family {level=2}
$B = k[x, y, t]/(xy - t)$ olsun.

1. $B$'nin $k[t]$ üzerinde düz olduğunu, burulmayla ve @eq:flt-xy-basis ile gösterin. @eq:flt-xy-basis içindeki elemanların $k[t]$ üzerinde doğrusal bağımsız olduğunu ispatlayın.
2. $k[t] \to B$ sadık düz müdür?
3. $x^i \cdot y^j$ çarpmasını bu tabanda ifade edin. $t = 0$ üzerindeki lifte ne olur?
:::

::: exercise exr:flt-axes {level=2}
$B = k[x, y]/(xy)$, $A = k[x]$ üzerinde bir cebir olarak alınsın.

1. $B$'nin $A$ üzerinde düz olmadığını, aşikâr olmayan bir bağıntıyla gösterin.
2. $I = (x)$ için $\mu_I : I \otimes_A B \to B$'nin çekirdeğini bulun.
3. $A$'nın hangi $\mathfrak{p}$ asalları için $B_{\mathfrak{p}}$, $A_{\mathfrak{p}}$ üzerinde düzdür?
:::

::: exercise exr:flt-local {level=2}
@prop:flt-local önermesini ispatlayın.

1. $N$ bir $A_{\mathfrak{p}}$-modülü olsun. $N \otimes_A M \cong N \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{p}}$ olduğunu gösterin ve 1. maddenin 2. maddeyi gerektirdiğini çıkarın.
2. Bir $N$ $A$-modülü için $(N \otimes_A M)_{\mathfrak{m}} \cong N_{\mathfrak{m}} \otimes_{A_{\mathfrak{m}}} M_{\mathfrak{m}}$ olduğunu gösterin ve 3. maddenin 1. maddeyi gerektirdiğini çıkarın.
:::

::: exercise exr:flt-local-faithful {level=2}
$\varphi : A \to B$, yerel halkalar arasında bir halka homomorfizması olsun.

1. @cor:flt-local-faithful sonucunun karşıtını gösterin: $\varphi$ sadık düz ise bir yerel homomorfizmadır. Yerel halkalar arasında, sadık düz olmayan düz bir homomorfizma verin.
2. $\varphi$ düz bir yerel homomorfizma olsun. $B$ bir tamlık bölgesi ise $A$'nın da bir tamlık bölgesi, $B$ bir Noether halkası ise $A$'nın da bir Noether halkası olduğunu gösterin. @eq:flt-contract eşitliğini kullanın.
:::

::: exercise exr:flt-not-projective {level=2}
$A = \prod_{n \ge 1} \mathbb{F}_2$ ve $I$, yalnızca sonlu sayıda terimi $1$ olan dizilerin ideali olsun.

1. $A$'nın her sonlu üreteçli idealinin, $e^2 = e$ olan tek bir $e$ elemanıyla üretildiğini gösterin. Her $A$-modülünün düz olduğunu çıkarın.
2. $A/I$'nın projektif olmadığını gösterin.
:::

::: exercise exr:flt-cusp {level=2}
$A = k[x^2, x^3] \subseteq B = k[x]$, $\mathfrak{q} = xB$ ve $\mathfrak{p} = \mathfrak{q} \cap A$ olsun.

1. $A \subseteq B$'nin aşağı inme özelliği olduğunu gösterin.
2. $B/\mathfrak{p}B$'nin $k$ üzerindeki boyutunun $2$ olduğunu ve $B$'nin $A$ üzerinde düz olmadığını gösterin. @thm:flt-local-free teoremini kullanın.
:::

::: exercise exr:flt-ideal-criterion {level=3}
@thm:flt-ideal-criterion teoreminin 2. maddesinin 1. maddeyi gerektirdiğini karakter modülleri olmadan ispatlayın. Her $I$ ideali için $\mu_I$ birebir olsun.

1. $K \subseteq A^n$ bir alt modül olsun. $K \otimes_A M \to M^n$'nin birebir olduğunu $n$ üzerinden tümevarımla gösterin. $K \cap A^{n - 1}$'i ve $K$'nin son koordinatlarının idealini kullanın.
2. $N$ sonlu üreteçli ve $N' \subseteq N$ olsun. $N = A^n/K$ ve $N' = L/K$ yazın ve $N' \otimes_A M \to N \otimes_A M$'nin birebir olduğunu gösterin.
3. $N$ üzerindeki koşulu kaldırın.
:::

::: exercise exr:flt-equational {level=3}
1. @thm:flt-equational teoreminin 3. maddesini 2. maddeden, $P$'nin satırlarının $m$ sayısı üzerinden tümevarımla, tensör çarpımları olmadan çıkarın.
2. $M$ düz ve $N$ sonlu sunumlu olsun. Her $N \to M$ doğrusal dönüşümünün, bir $q$ için bir $N \to A^q \to M$ bileşkesi olduğunu gösterin.
3. Bütün sonlu sunumlu $N$'ler için 2. maddedeki özelliği taşıyan bir $M$ modülünün düz olduğunu gösterin.
:::

::: exercise exr:flt-going-down {level=3}
Bu, @thm:flt-going-down teoreminin ikinci bir ispatıdır. $A \to B$ düz, $\mathfrak{p}' \subseteq \mathfrak{p}$, $A$'nın asalları ve $\mathfrak{q}$, $B$'nin $\mathfrak{p}$'nin üstünde bulunan bir asalı olsun.

1. $A_{\mathfrak{p}}/\mathfrak{p}'A_{\mathfrak{p}}$'nin $k(\mathfrak{p}')$'nün bir alt halkası olduğunu gösterin. $B_{\mathfrak{q}} \otimes_A k(\mathfrak{p}') \neq 0$ olduğunu çıkarın ve $\mathfrak{q}'$'yü bulun.
2. Şimdi $\mathfrak{p}$, $A$'nın herhangi bir asalı olmak üzere, $\mathfrak{q}$, $B$'nin $\mathfrak{p}B$ üzerinde minimal olan bir asalı olsun. $\mathfrak{q}$'nun $\mathfrak{p}$'nin üstünde bulunduğunu gösterin. Homomorfizma düz olmadığında bunun geçersiz olabileceğini @eq:flt-blow-up ve $\mathfrak{p} = (y)$ ile gösterin.
:::

::: exercise exr:flt-blow-up {level=3}
$\varphi : A = k[x, y] \to B = k[x, u]$, $y \mapsto xu$ ile verilsin.

1. $\varphi$'nin düz olmadığını @prop:flt-dimension-formula ile gösterin.
2. $\mathfrak{q}$, $B$'nin bir asalı ve $\mathfrak{p} = \varphi^{-1}(\mathfrak{q})$ olsun. $A_{\mathfrak{p}} \to B_{\mathfrak{q}}$'nun ancak ve ancak $x \notin \mathfrak{q}$ ise düz olduğunu gösterin.
:::

::: exercise exr:flt-serre {level=4 source=serre1956}
$A = \mathbb{C}[x_1, \dots, x_n]_{(x_1, \dots, x_n)}$ ve $H$, $x_1, \dots, x_n$'nin $0$ yakınında yakınsayan kuvvet serilerinin halkası olsun. Serre, $H$'nin $A$ üzerinde düz olduğunu gösterdi. $H$'nin, maksimal ideali $\mathfrak{n} = (x_1, \dots, x_n)H$ olan bir yerel Noether halkası olduğunu kullanabilirsiniz.

1. $\mathfrak{m} = (x_1, \dots, x_n)A$ ve $\mathfrak{n}$ için $A$ ve $H$'nin tamlamasının aynı $C = \mathbb{C}[[x_1, \dots, x_n]]$ olduğunu gösterin.
2. $A \to H \to C$, $C$, $A$ üzerinde düz ve $H$ üzerinde sadık düz olacak biçimde halka homomorfizmaları olsun. $H$'nin $A$ üzerinde düz olduğunu gösterin.
3. $A \to H$'nin sadık düz olduğunu gösterin. $f, f_1, \dots, f_m$, bütün $h_i \in H$ olmak üzere $f = \sum_i h_i f_i$ olan polinomlar olsun. $g(0) \ne 0$ olan ve $\mathbb{C}[x_1, \dots, x_n]$ içinde $gf \in (f_1, \dots, f_m)$ olan bir $g$ polinomu bulunduğunu gösterin.
:::

::: exercise exr:flt-local-criterion {level=4 source=grothendieck1961}
$(A, \mathfrak{m}) \to (B, \mathfrak{n})$, yerel Noether halkalarının bir yerel homomorfizması ve $M$ sonlu üreteçli bir $B$-modülü olsun. Grothendieck'in yerel ölçütü, $\mu_{\mathfrak{m}} : \mathfrak{m} \otimes_A M \to M$ birebir olur olmaz $M$'nin $A$ üzerinde düz olmasını gerektirir. Bunu ispatlayın. Her $0 \to X \to Y \to N \to 0$ tam dizisi için $X \otimes_A M \to Y \otimes_A M$ birebir ise $N$ $A$-modülüne iyi diyelim.

1. $F$ serbest ve $X \otimes_A M \to F \otimes_A M$ birebir olmak üzere $0 \to X \to F \to N \to 0$ tam olsun. $N$'nin iyi olduğunu gösterin. Başka bir $0 \to X' \to Y' \to N \to 0$ dizisi için, $Y' \times F$ içindeki, $N$'deki görüntüleri aynı olan çiftlerin $P$ modülünü kullanın. $A/\mathfrak{m}$'nin iyi olduğunu çıkarın.
2. $N_1 \subseteq N$ olsun ve $N_1$ ile $N/N_1$ iyi olsun. $N$'nin iyi olduğunu gösterin. Demek ki sonlu uzunluklu her $A$-modülü iyidir.
3. $I$, $A$'nın bir ideali ve $z \in I \otimes_A M$, $\mu_I(z) = 0$ olan bir eleman olsun. Her $n$ için $z$'nin $(I \cap \mathfrak{m}^n) \otimes_A M$'nin görüntüsünde olduğunu gösterin. Artin-Rees lemması ve $I \otimes_A M$ $B$-modülü için @thm:acmp-krull-intersection ile sonucu çıkarın.
:::

::: exercise exr:flt-compute {level=2 compute=true}
@alg:flt-fibres algoritmasını $k[x, y] \to k[x, u]$, $y \mapsto xu$ üzerinde $(0, 0)$, $(1, 0)$ ve $(1, 2)$ noktaları için çalıştırın. Lifleri ve boyutlarını yazın. Aynısını $(x, u) \mapsto (x^2, u^2)$ için yapın ve farkı düzlükle açıklayın.
:::

::: exercise exr:flt-lean {level=2 lean=true}
Mathlib'de düz bir modül `Module.Flat`'tir. Bir yerel halka üzerinde sonlu sunumlu düz bir modülün serbest olduğunu ispatlayın.

```lean
import Mathlib

example (A M : Type*) [CommRing A] [IsLocalRing A] [AddCommGroup M] [Module A M]
    [Module.FinitePresentation A M] [Module.Flat A M] : Module.Free A M := by
  sorry
```
:::

::: lean exr:flt-lean
:::
