---
title: "Düzenli yerel halkalar tamlık bölgesidir"
label: sec:rlr-domain
source: content/A7-commutative-algebra/11-regular-local-rings/04-rlr-domain.md
source_hash: "8993129a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$xy = 0$ eksenlerinin orijindeki yerel halkası bir tamlık bölgesi değildir; boyutu $1$, gömme boyutu $2$'dir. Bir noktadan geçen iki bileşen fazladan bir teğet yönü zorunlu kılar. Bunun genel olarak geçerli olduğunu ispatlarız: düzenli bir yerel halka bir tamlık bölgesidir, dolayısıyla düzenli bir noktadan yalnızca bir bileşen geçer. @prop:rlr-completion, aynı bileşenin iki kolunun geçmesini de dışlayacaktır.

## Bölünecek bir eleman

İspat, $\mathfrak{m}$'nin bir $x$ elemanına böler ve boyut üzerinden tümevarım kullanır. $x \notin \mathfrak{m}^2$ ise $A/(x)$ bölüm halkasının gömme boyutu bir eksiktir. $x$ minimal asallardan kaçınıyorsa boyutu bir eksiktir. İkisine aynı anda ihtiyacımız vardır. Asaldan kaçınma (@prop:kpit-avoidance) bunu doğrudan kapsamaz, çünkü $\mathfrak{m}^2$ bir asal değildir.

::: lemma lem:rlr-avoid (Asallardan ve kareden kaçınma)
$(A, \mathfrak{m}, k)$, $\mathfrak{m} \ne \mathfrak{m}^2$ olan bir yerel halka ve $\mathfrak{p}_1, \dots, \mathfrak{p}_r$, $\mathfrak{m}$'den farklı asallar olsun. O zaman bir $x \in \mathfrak{m}$, $\mathfrak{m}^2$'nin dışında ve bütün $\mathfrak{p}_i$'lerin dışındadır.
:::

::: proof
Bir başkasının içinde yer alan her $\mathfrak{p}_i$'yi atabiliriz, dolayısıyla aralarında kapsama olmadığını varsayalım. $y \notin \mathfrak{m}^2$ olan bir $y \in \mathfrak{m}$ seçin. Asalları, $i \le s$ için $y \in \mathfrak{p}_i$ ve $i > s$ için $y \notin \mathfrak{p}_i$ olacak biçimde numaralayın. Şunu koyun:
$$ J = \mathfrak{m}^2 \cap \mathfrak{p}_{s+1} \cap \dots \cap \mathfrak{p}_r . $$
$i \le s$ olsun. $J$ kesişimini içeren bir asal, $\mathfrak{m}^2$'yi ya da $j > s$ olan bir $\mathfrak{p}_j$'yi içerir. Birincisi $\mathfrak{m} \subseteq \mathfrak{p}_i$ verirdi, ikincisi ise dışlanmıştır. Demek ki $J \not\subseteq \mathfrak{p}_i$ olur. @prop:kpit-avoidance gereğince $\mathfrak{p}_1, \dots, \mathfrak{p}_s$'nin dışında bir $z \in J$ vardır. $s = 0$ için $z = 0$ alın.

$x = y + z$ koyun. $z \in \mathfrak{m}^2$ olduğundan $x \notin \mathfrak{m}^2$ olur. $i \le s$ için $y \in \mathfrak{p}_i$ ve $z \notin \mathfrak{p}_i$'dir. $i > s$ için $z \in \mathfrak{p}_i$ ve $y \notin \mathfrak{p}_i$'dir. İki durumda da $x \notin \mathfrak{p}_i$ olur.
:::

::: lean lem:rlr-avoid
:::

## Teorem

::: theorem thm:rlr-domain (Düzenli yerel halkalar tamlık bölgesidir)
Her düzenli yerel halka bir tamlık bölgesidir.
:::

::: proof
$d = \dim A$ üzerinden tümevarım kullanırız: uygun bir $x$'e böler, sonra bir minimal asalın $0$ olduğunu Nakayama lemmasıyla gösteririz.

$d = 0$ olsun. O zaman $\operatorname{edim} A = 0$'dır, dolayısıyla $\mathfrak{m} = 0$ olur ve $A$ bir cisimdir.

$d \ge 1$ olsun. O zaman $\operatorname{edim} A = d \ne 0$'dır, dolayısıyla $\mathfrak{m} \ne \mathfrak{m}^2$ olur. $A$ halkasının sonlu sayıda minimal asalı vardır (@thm:prsp-components). Bunların hiçbiri $\mathfrak{m}$ değildir, çünkü aksi hâlde $\mathfrak{m}$ biricik asal olurdu ve $d = 0$ olurdu. Demek ki @lem:rlr-avoid, $\mathfrak{m}^2$'nin dışında ve bütün minimal asalların dışında bir $x \in \mathfrak{m}$ verir.

$B = A/(x)$ koyun. $\dim A/\mathfrak{p} = d$ olan bir $\mathfrak{p}$ asalı minimaldir, dolayısıyla $x$'i içermez ve @prop:hsam-hypersurface gereğince $\dim B = d - 1$ olur. @lem:rlr-cut gereğince $\operatorname{edim} B = d - 1$ de olur. Demek ki $B$ düzenlidir ve tümevarımla bir tamlık bölgesidir. O hâlde $(x)$, $A$'nın bir asal idealidir.

$(x)$ asalı, $A$'nın bir $\mathfrak{p}$ minimal asalını içerir ve $x \notin \mathfrak{p}$'dir. $a \in \mathfrak{p}$ olsun. O zaman bir $b \in A$ için $a = xb$ olur. $\mathfrak{p}$ asal ve $x \notin \mathfrak{p}$ olduğundan $b \in \mathfrak{p}$'dir. Demek ki $\mathfrak{p} = x\mathfrak{p} \subseteq \mathfrak{m}\mathfrak{p}$ ve Nakayama lemması (A6, @thm:jrad-nakayama) gereğince $\mathfrak{p} = 0$ olur. $0$ bir asal ideal olduğundan $A$ bir tamlık bölgesidir.
:::

::: lean thm:rlr-domain
:::

Karşıtı yanlıştır: sivri noktanın orijindeki yerel halkası bir tamlık bölgesidir ve düzenli değildir. Teoremin geometri için bir anlamı vardır. Bir varyetenin iki bileşeni bir noktadan geçiyorsa bu noktadaki yerel halkanın iki minimal asalı vardır, dolayısıyla halka düzenli değildir.

::: example ex:rlr-two-branches (Düğüm ve eksenler)
Orijinde $xy = 0$ eksenlerinin iki minimal asalı, $(x)$ ve $(y)$ vardır, dolayısıyla yerel halka düzenli değildir. $y^2 = x^2 + x^3$ düğümü daha inceliklidir. Yerel halkası bir tamlık bölgesidir, çünkü $x^2(1 + x)$, $k(x)$ içinde bir kare değildir. $\operatorname{char} k \ne 2$ iken tamlamada $1 + x$'in bir $g$ karekökü vardır (@prop:acmp-hensel). Orada $(y - xg)(y + xg) = 0$ olur ve çarpanların hiçbiri $0$ değildir, çünkü denklemin doğrusal kısmı yoktur. Böylece iki kol ortaya çıkar.
:::

::: check chk:rlr-domain
1. İspatta $x \notin \mathfrak{m}^2$ nerede, $x \notin \mathfrak{p}$ nerede kullanılır?
2. $A$, $k[x, y]/(x^2, xy)$'nin orijindeki yerel halkası olsun. $\dim A$ ve $\operatorname{edim} A$'yı hesaplayın. $A$'nın bir tamlık bölgesi olmadığını hangi eleman gösterir?
3. $k[x, y, z]/(xz, yz)$'nin orijindeki yerel halkası düzenli olabilir mi?
:::
