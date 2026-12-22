---
title: "Esas ideal teoremi"
source: content/A7-commutative-algebra/07-principal-ideal-theorem/03-kpit-principal.md
source_hash: "87bc5044"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek bir denklem boyutu en çok bir düşürür. Bunun asalların diliyle söylenişine **Krull esas ideal teoremi** (Krull's principal ideal theorem) denir.

::: theorem thm:kpit-principal (Krull esas ideal teoremi)
$A$ bir Noether halkası, $x \in A$ ve $\mathfrak{p}$, $(x)$ üzerinde minimal olan bir asal ideal olsun. O zaman $\operatorname{ht}(\mathfrak{p}) \le 1$ olur.
:::

::: lean thm:kpit-principal
:::

İspat, Bölüm 4'teki sembolik kuvvetleri ve Bölüm 3'teki, bir yerel Artin halkasının uzunluğunu kullanır.

::: proof
*Yerel bir halkaya indirgeme.* $A_{\mathfrak{p}}$ halkası @prop:lclz-noetherian gereğince Noether halkasıdır, @prop:lclz-local gereğince de maksimal ideali $\mathfrak{p} A_{\mathfrak{p}}$ olan bir yerel halkadır. @thm:lclz-prime-correspondence gereğince asalları $A$'nın $\mathfrak{p}$'nin içindeki asallarıyla eşleşir. Demek ki $\mathfrak{p} A_{\mathfrak{p}}$, $(x/1)$ üzerinde minimaldir ve @prop:lclz-height gereğince yüksekliği $\mathfrak{p}$'ninkidir. $A$'nın yerine $A_{\mathfrak{p}}$ koyarak, $A$'nın maksimal ideali $\mathfrak{m} = \mathfrak{p}$ olan bir yerel halka olduğunu varsayabiliriz.

*Plan.* İndirgemeden sonra $\mathfrak{q} \subsetneq \mathfrak{m}$ bir asal olsun. $\operatorname{ht}(\mathfrak{q}) = 0$ olduğunu dört adımda gösteririz. (1) $A/(x)$'in uzunluğu sonludur. (2) Demek ki $\mathfrak{q}^{(n)} + (x)$ idealleri durur. (3) $A$'da Nakayama lemması $x$'i kaldırır: $\mathfrak{q}^{(n)}$ sembolik kuvvetlerinin kendileri durur. (4) $A_{\mathfrak{q}}$'da Nakayama lemması, $\mathfrak{q}A_{\mathfrak{q}}$'nun bir kuvvetinin $0$ olduğunu gösterir. O zaman bir $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_r = \mathfrak{m}$ zinciri için $r \le 1$ olur, çünkü aksi hâlde $\mathfrak{p}_{r - 1}$'in yüksekliği en az $1$ olurdu. $\mathfrak{m}$, $(x)$ üzerinde minimal olduğundan $x \notin \mathfrak{q}$ olduğuna dikkat edin.

*Bir Artin halkası.* $A$'nın her asalı $\mathfrak{m}$'nin içindedir. Demek ki $x$'i içeren biricik asal $\mathfrak{m}$'dir ve $A/(x)$, boyutu $0$ olan bir Noether halkasıdır. @thm:nart-akizuki gereğince Artin halkasıdır ve yerel bir halka olarak, @prop:nart-local-length gereğince, bir $A$-modülü olarak $\ell(A/(x))$ uzunluğu sonludur.

*Sembolik kuvvetler.* $\mathfrak{q}^{(n)}$, @def:pdec-symbolic-power tanımındaki sembolik kuvvetler olsun. Bunlar azalır ve @prop:pdec-symbolic gereğince her biri $\mathfrak{q}$-primerdir. $J_n = \mathfrak{q}^{(n)} + (x)$ idealleri de azalır. Her $A/J_n$, $A/(x)$'in bir bölüm modülüdür, dolayısıyla @thm:flen-length-additive gereğince $\ell(A/J_n)$ uzunlukları artar ve $\ell(A/(x))$ ile sınırlıdır. O hâlde büyük $n$ için $\ell(J_n/J_{n + 1}) = 0$ olur. Böyle bir $n$'yi sabit tutun; böylece $J_n = J_{n + 1}$ olur.

$a \in \mathfrak{q}^{(n)}$ olsun. O zaman $b \in \mathfrak{q}^{(n + 1)}$ ve $c \in A$ olmak üzere $a = b + cx$ olur. Demek ki $cx = a - b$, $\mathfrak{q}^{(n)}$ içindedir. Bu ideal $\mathfrak{q}$-primerdir ve $x \notin \mathfrak{q}$'dur, dolayısıyla $c \in \mathfrak{q}^{(n)}$ olur. O hâlde
$$ \mathfrak{q}^{(n)} = \mathfrak{q}^{(n + 1)} + x \mathfrak{q}^{(n)} . $$
Sonlu üreteçli $M = \mathfrak{q}^{(n)}/\mathfrak{q}^{(n + 1)}$ modülü $M = xM \subseteq \mathfrak{m} M$ koşulunu sağlar. Nakayama lemması gereğince (A6, @thm:jrad-nakayama) $M = 0$ ve $\mathfrak{q}^{(n)} = \mathfrak{q}^{(n + 1)}$ olur.

*Yeniden bir yerel halkaya.* $\iota : A \to A_{\mathfrak{q}}$ olsun. O zaman $\mathfrak{q}^{(n)} = \iota^{-1}(\mathfrak{q}^n A_{\mathfrak{q}})$ olur ve @lem:lclz-ideals gereğince $\mathfrak{q}^n A_{\mathfrak{q}}$ ideali, $\mathfrak{q}^{(n)}$'nin genişletilmişidir. Aynısı $n + 1$ için de geçerlidir. Demek ki $\mathfrak{n} = \mathfrak{q} A_{\mathfrak{q}}$ ile
$$ \mathfrak{n}^n = \mathfrak{q}^{(n)} A_{\mathfrak{q}} = \mathfrak{q}^{(n + 1)} A_{\mathfrak{q}} = \mathfrak{n}^{n + 1} = \mathfrak{n} \cdot \mathfrak{n}^n . $$
$A_{\mathfrak{q}}$ yerel halkasında Nakayama lemması $\mathfrak{n}^n = 0$ verir. Nilpotent bir ideal her asalın içindedir, dolayısıyla $\mathfrak{n}$, $A_{\mathfrak{q}}$'nun biricik asalıdır. O hâlde $\operatorname{ht}(\mathfrak{q}) = \dim A_{\mathfrak{q}} = 0$ olur.
:::

::: example ex:kpit-symbolic-stop (İspat bir örnek üzerinde)
$A = k[u, v]_{(u, v)}/(u^2 v)$ olsun; $u + v$ elemanı $x$'in rolünü oynasın ve asal $\mathfrak{q} = (u)$ olsun. Burada $A/(u + v) \cong k[u]_{(u)}/(u^3)$'ün uzunluğu $3$'tür, dolayısıyla $\mathfrak{m} = (u, v)$, $(u + v)$ üzerinde minimaldir. $A_{\mathfrak{q}}$ içinde $v$ elemanı tersinirdir, dolayısıyla orada $u^2 = 0$ olur. O hâlde $\mathfrak{q}^{(1)} = (u)$ olur ve $n \ge 2$ için $\mathfrak{q}^{(n)}$ ideali, $A \to A_{\mathfrak{q}}$'nun çekirdeği olan $(u^2)$'dir. $\mathfrak{q}^{(n)} + (u + v)$ idealleri $n = 1$ için $(u, v)$, $n \ge 2$ için $(u^2, u + v)$'dir; bölüm halkalarının uzunlukları $1, 2, 2, \dots$'dir. Son adım $(\mathfrak{q}A_{\mathfrak{q}})^2 = 0$ verir, dolayısıyla $\operatorname{ht}(\mathfrak{q}) = 0$ olur.

Bunu, $v$ elemanı ve $\mathfrak{q} = (u)$ ile $k[u, v]_{(u, v)}$ halkasıyla karşılaştırın. Orada $\mathfrak{q}^{(n)} + (v) = (u^n, v)$ sonsuza kadar azalır. $\mathfrak{m}$, $(v)$ üzerinde minimal olmadığından $(v)$'ye göre bölüm halkasının uzunluğu sonsuzdur.
:::

Bir tamlık bölgesinde sınıra ulaşılır.

::: proposition prop:kpit-principal-prime (Esas asalların yüksekliği birdir)
$A$ bir Noether bölgesi ve $x \neq 0$ tersinir olmayan bir eleman olsun. $(x)$ üzerinde minimal olan her asalın yüksekliği $1$'dir. Özel olarak $A$'nın sıfırdan farklı bir esas asalının yüksekliği $1$'dir.
:::

::: lean prop:kpit-principal-prime
:::

İspat @exr:kpit-principal-prime alıştırmasıdır. Bir cisim üzerinde $A = k[x_1, \dots, x_n]$ içinde sabit olmayan bir $f$ için $(f)$'nin minimal asalları, $f$'nin $g$ indirgenemez çarpanları için $(g)$ idealleridir. Demek ki @cor:nlst-polynomial-dimension orada sonucu zaten verir ve $f$'nin sıfır kümesi hiperyüzeylerin bir birleşimidir (@fig:kpit-hypersurface). Teorem, tek türlü çarpanlamanın geçerli olmadığı halkalara da ulaşır.

::: figure fig:kpit-hypersurface {fig=a7-kpit-hypersurface width=0.6}
$f = z(x^2 + y^2 - 1)$'in $\mathbb{R}^3$ içindeki sıfır kümesi. İki bileşeni vardır: $z = 0$ düzlemi ve $x^2 + y^2 = 1$ silindiri; bunlar bir çemberde kesişir. İkisi de yüzeydir ve $(f)$'nin $(z)$ ve $(x^2 + y^2 - 1)$ minimal asallarının yüksekliği $1$'dir.
:::

::: example ex:kpit-quadric-cone (Dört değişkenli bir koni)
$A = k[x, y, z, w]/(xw - yz)$ olsun; $xw - yz$ indirgenemez olduğundan bu, boyutu $3$ olan bir tamlık bölgesidir. $A$'nın $x$'i içeren asalları, $k[x, y, z, w]$'nin $(x, yz)$'yi içeren asallarından gelir. Demek ki $(x)$'in $A$ içindeki minimal asalları $(x, y)$ ve $(x, z)$'dir ve @prop:kpit-principal-prime gereğince ikisinin de yüksekliği $1$'dir. $k[x, y, z, w]$ içinde yükseklikleri $2$'dir. @sec:kpit-consequences, bunların $A$ içinde esas ideal olmadığını gösterir.
:::

::: check chk:kpit-principal
1. $\mathbb{Z}$ içinde $(12)$ üzerinde minimal olan asalları ve yüksekliklerini bulun.
2. $A$ bir Noether halkası ve $x \in A$ nilpotent olsun. $(x)$ üzerinde minimal olan asallar hangileridir ve yükseklikleri nedir?
:::
