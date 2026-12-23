---
title: "Aşağı inme ve boyut"
source: content/A7-commutative-algebra/12-flatness/06-flt-going-down.md
source_hash: "e1faeb67"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 5, aşağı inmeyi bir $A \subseteq B$ genişlemesi için tanımladı (@def:intx-lying-over). Herhangi bir $\varphi : A \to B$ halka homomorfizması için de aynı biçimde, $B$'nin bir $\mathfrak{q}$ asalı $\mathfrak{p} = \varphi^{-1}(\mathfrak{q})$'nun üstünde bulunur deriz. Aşağıdaki geçerli olduğunda $\varphi$'nin aşağı inme özelliği vardır. $A$'nın $\mathfrak{p}' \subseteq \mathfrak{p}$ asalları ve $B$'nin $\mathfrak{p}$'nin üstünde bulunan bir $\mathfrak{q}$ asalı için, $B$'nin $\mathfrak{p}'$'nün üstünde bulunan bir $\mathfrak{q}' \subseteq \mathfrak{q}$ asalı vardır. @thm:intx-going-down teoreminde bu, tam kapalı bir tabandan geliyordu. Düzlük bunu, halkalar üzerinde hiçbir koşul olmadan verir.

::: theorem thm:flt-going-down (Düz homomorfizmaların aşağı inme özelliği vardır)
Her düz $\varphi : A \to B$ halka homomorfizmasının aşağı inme özelliği vardır. Daha genel olarak, $\mathfrak{p}_0 \subseteq \mathfrak{p}_1 \subseteq \dots \subseteq \mathfrak{p}_n$, $A$'nın asalları ve $\mathfrak{q}_n$, $B$'nin $\mathfrak{p}_n$'nin üstünde bulunan bir asalı olsun. O zaman $B$'nin, her $i$ için $\mathfrak{q}_i$, $\mathfrak{p}_i$'nin üstünde bulunacak biçimde $\mathfrak{q}_0 \subseteq \mathfrak{q}_1 \subseteq \dots \subseteq \mathfrak{q}_n$ asalları vardır.
:::

::: proof
$\mathfrak{p}' \subseteq \mathfrak{p}$ olsun ve $\mathfrak{q}$, $\mathfrak{p}$'nin üstünde bulunsun. @prop:flt-base-change önermesinin 3. maddesi gereğince $A_{\mathfrak{p}} \to B_{\mathfrak{q}}$ yerel homomorfizması düzdür. @cor:flt-local-faithful gereğince spektrumlar üzerinde örtendir. Demek ki $B_{\mathfrak{q}}$'nun bir asalı $\mathfrak{p}'A_{\mathfrak{p}}$'nin üstünde bulunur. @thm:lclz-prime-correspondence gereğince bu, $B$'nin bir $\mathfrak{q}' \subseteq \mathfrak{q}$ asalı için $\mathfrak{q}'B_{\mathfrak{q}}$'dur. $A \to A_{\mathfrak{p}} \to B_{\mathfrak{q}}$ ve $A \to B \to B_{\mathfrak{q}}$ bileşkeleri çakışır. İkisi boyunca daraltmak $\varphi^{-1}(\mathfrak{q}') = \mathfrak{p}'$ verir. Bir zincir için bu adımı önce $\mathfrak{p}_{n - 1} \subseteq \mathfrak{p}_n$ ve $\mathfrak{q}_n$'ye, sonra $\mathfrak{p}_{n - 2} \subseteq \mathfrak{p}_{n - 1}$ ve yeni asala uygulayın ve böyle sürdürün (@fig:flt-going-down).
:::

::: lean thm:flt-going-down
:::

::: figure fig:flt-going-down {fig=a7-flt-going-down width=0.8}
$t \mapsto xy$ olan düz $k[t] \to k[x, y]$ homomorfizması için aşağı inme. Aşağıdaki $(0) \subset (t)$ zinciri ve $(t)$'nin üstünde bulunan $\mathfrak{q}_1 = (x, y)$ asalı verilmiştir. İçi boş nokta, aşağı inmenin sağladığı bir asaldır, $\mathfrak{q}_0 = (0)$; kesikli doğru ise yeni içermedir.
:::

Aşağı inme düzlüğü gerektirmez, tamlık bölgelerinin sonlu homomorfizmaları için bile (@exr:flt-cusp).

## Boyut formülü

::: proposition prop:flt-dimension-formula (Düz bir yerel homomorfizmanın boyutu)
$\varphi : (A, \mathfrak{m}) \to (B, \mathfrak{n})$, yerel Noether halkalarının bir yerel homomorfizması olsun. $\varphi$'nin aşağı inme özelliği varsa, özel olarak $\varphi$ düz ise, şu geçerlidir:
$$ \dim B = \dim A + \dim B/\mathfrak{m}B . $$ {#eq:flt-dimension}
:::

::: proof
$\le$ eşitsizliği, @prop:kpit-fibre-dimension gereğince, yerel Noether halkalarının her yerel homomorfizması için geçerlidir. $\ge$ için $d = \dim A$ ve $e = \dim B/\mathfrak{m}B$ koyun. İkisi de sonludur (@cor:kpit-local-finite) ve $\mathfrak{m}B \subseteq \mathfrak{n}$ olduğundan $B/\mathfrak{m}B \neq 0$'dır. Demek ki $B$'nin $\mathfrak{m}B$'yi içeren asallarının bir $\mathfrak{q}_0 \subsetneq \dots \subsetneq \mathfrak{q}_e$ zinciri vardır. $\varphi^{-1}(\mathfrak{q}_0)$ asalı $\mathfrak{m}$'yi içerir, dolayısıyla $\mathfrak{m}$'dir. $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_d$, $A$'nın asallarının, uzunluğu $d$ olan bir zinciri olsun. $\mathfrak{p}_d = \mathfrak{m}$'de biter. Aşağı inme gereğince, $\mathfrak{p}_d$'nin üstünde bulunan $\mathfrak{q}_0$'dan başlayarak, $\mathfrak{q}'_i$, $\mathfrak{p}_i$'nin üstünde bulunacak biçimde $\mathfrak{q}'_0 \subseteq \dots \subseteq \mathfrak{q}'_{d - 1} \subseteq \mathfrak{q}_0$ asalları vardır. Daraltmalar farklı olduğundan bütün içermeler kesindir. O zaman
$$ \mathfrak{q}'_0 \subsetneq \dots \subsetneq \mathfrak{q}'_{d - 1} \subsetneq \mathfrak{q}_0 \subsetneq \mathfrak{q}_1 \subsetneq \dots \subsetneq \mathfrak{q}_e $$
zincirinin uzunluğu $d + e$'dir, dolayısıyla $\dim B \ge d + e$ olur.
:::

::: lean prop:flt-dimension-formula
:::

@fig:flt-dimension formülü $xy = t$ ailesi için gösterir.

::: figure fig:flt-dimension {fig=a7-flt-dimension width=0.85}
$xy = t$ ailesinin orijininde boyut formülü. Toplam uzay: boyutu $2$ olan düzlem ve $t = 0$ üzerindeki lif olarak iki eksen. Taban: boyutu $1$ olan $t$-doğrusu. Orijindeki lifin boyutu $1$'dir ve $2 = 1 + 1$'dir.
:::

Bu, Bölüm 7'nin açık bıraktığı eşitlik durumudur. Noether halkalarının düz bir $A \to B$ homomorfizmasının her asalında geçerlidir. $\mathfrak{q}$, $\mathfrak{p}$'nin üstünde bulunuyorsa @prop:flt-base-change ve @prop:lclz-height gereğince şu geçerlidir:
$$ \operatorname{ht}(\mathfrak{q}) = \operatorname{ht}(\mathfrak{p}) + \dim B_{\mathfrak{q}}/\mathfrak{p}B_{\mathfrak{q}} . $$ {#eq:flt-height}

::: example ex:flt-dimension (Kapalı bir noktada üç homomorfizma)
1. $k[t]_{(t)} \to k[x, y]_{(x, y)}$, $t \mapsto xy$ için lif halkası, boyutu $1$ olan $k[x, y]_{(x, y)}/(xy)$'dir ve $2 = 1 + 1$'dir. Homomorfizma @eq:flt-xy-basis gereğince düzdür.
2. Orijinlerde @eq:flt-blow-up patlatması için lif halkası, boyutu $1$ olan $k[u]_{(u)}$'dur ve $2 < 2 + 1$'dir. Demek ki $k[x, y] \to k[x, u]$ düz değildir. Homomorfizmanın aşağı inme özelliği bile yoktur. $k[x, y]$'nin $(x)$ asalı $(x, y)$'nin içindedir ve $(x, u)$, $(x, y)$'nin üstünde bulunur. Ama $k[x, u]$'nun $x$'i içeren bir asalı, $y$'nin görüntüsü olan $xu$'yu da içerir. Demek ki $k[x, u]$'nun hiçbir asalı $(x)$'in üstünde bulunmaz.
3. Orijinlerde $k[x^2, x^3] \to k[x]$ için lif halkası, boyutu $0$ olan $k[x]/(x^2)$'dir ve $1 = 1 + 0$'dır. Formül geçerlidir, ama homomorfizma düz değildir (@exr:flt-cusp).
:::

Üçüncü homomorfizma, formülün düzlük için gerekli olduğunu ve yeterli olmadığını gösterir.

::: check chk:flt-going-down
1. $\mathbb{Z}_{(p)} \to \mathbb{Z}_{(p)}[x]_{(p, x)}$ için @eq:flt-dimension formülünü kontrol edin.
2. $A \to B$, yerel Noether halkalarının $\mathfrak{m}B = \mathfrak{n}$ olan düz bir yerel homomorfizması olsun. Boyutları karşılaştırın.
3. $\mathbb{Z} \to \mathbb{Z}/2$'nin aşağı inme özelliği var mıdır?
:::
