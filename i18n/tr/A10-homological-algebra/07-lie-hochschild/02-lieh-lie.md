---
title: "Lie cebirleri ve zarf cebirleri"
source: content/A10-homological-algebra/07-lie-hochschild/02-lieh-lie.md
source_hash: "a16088b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Lie cebirleri ve modüller

$k$ üzerinde bir *Lie cebiri*, *parantez* denilen çift doğrusal bir $[\ ,\ ]\colon \mathfrak{g} \times \mathfrak{g} \to \mathfrak{g}$ dönüşümüyle birlikte bir $\mathfrak{g}$ vektör uzayıdır; burada $[x, x] = 0$'dır ve şu sağlanır:
$$ [[x, y], z] + [[y, z], x] + [[z, x], y] = 0 \qquad \text{şunların her biri için: } x, y, z \in \mathfrak{g} . $$ {#eq:lieh-jacobi}
Bu, *Jacobi özdeşliği*dir. $[x + y, x + y] = 0$'dan $[y, x] = -[x, y]$ elde ederiz. Her birleşmeli $A$ cebiri, $[a, b] = ab - ba$ ile bir Lie cebiridir. Homomorfizmalar parantezi korur. Bir *ideal*, $[\mathfrak{g}, \mathfrak{a}] \subseteq \mathfrak{a}$ olan bir $\mathfrak{a}$ alt uzayıdır ve o zaman $\mathfrak{g}/\mathfrak{a}$ bir Lie cebiridir. Parantezi $0$ olan bir Lie cebiri *değişmeli*dir.

Bir *$\mathfrak{g}$-modülü*, şu eşitliği sağlayan çift doğrusal bir $\mathfrak{g} \times M \to M$ dönüşümüyle birlikte bir $M$ vektör uzayıdır:
$$ [x, y]m = x(ym) - y(xm) . $$ {#eq:lieh-module}
Her $x$ ve $m$ için $xm = 0$ ise modül *aşikâr*dır. Boyutu $1$ olan aşikâr modülü $k$ ile gösteririz. *Adjoint modül*, $x \cdot y = [x, y]$ ile $\mathfrak{g}$'dir ve o zaman @eq:lieh-module Jacobi özdeşliğidir. $M$ ve $N$ modül ise $\operatorname{Hom}_k(M, N)$ de şu etkiyle bir modüldür:
$$ (xf)(m) = x f(m) - f(xm) . $$ {#eq:lieh-hom-module}

::: example ex:lieh-examples (Üç Lie cebiri)
1. $\mathfrak{b}$ cebirinin tabanı, $[x, y] = y$ olmak üzere $x, y$'dir. $E_{11}$ ve $E_{12}$ matrislerinin parantezi budur.
2. *Heisenberg cebiri* $\mathfrak{h}$'nin tabanı, $[x, y] = z$ ve $[x, z] = [y, z] = 0$ olmak üzere $x, y, z$'dir. Bu, $x = E_{12}$, $y = E_{23}$ ve $z = E_{13}$ ile, kesin üst üçgen $3 \times 3$ matrislerin cebiridir.
3. İzi $0$ olan $2 \times 2$ matrislerin $\mathfrak{sl}_2$ cebirinin tabanı $e = E_{12}$, $h = E_{11} - E_{22}$, $f = E_{21}$'dir ve parantezler şunlardır:
$$ [h, e] = 2e, \qquad [h, f] = -2f, \qquad [e, f] = h . $$ {#eq:lieh-sl2}
$V(m)$, $u$ ve $v$'nin derecesi $m$ olan homojen polinomlarının uzayı olsun. Bu, $e = u\,\partial_v$, $f = v\,\partial_u$ ve $h = u\,\partial_u - v\,\partial_v$ ile, boyutu $m + 1$ olan bir modüldür.
:::

## Modüller için bir halka

$\mathfrak{g}$-modülleri bir halka üzerindeki modüllerdir. $\mathfrak{g}$'nin *zarf cebiri* şudur:
$$ U(\mathfrak{g}) = T(\mathfrak{g})/J , $$ {#eq:lieh-enveloping}
burada $T(\mathfrak{g})$ tensör cebiridir (@def:talg-tensor-algebra) ve $J$, bütün $x \otimes y - y \otimes x - [x, y]$ elemanlarının ürettiği iki yanlı idealdir.

::: proposition prop:lieh-enveloping (Evrensel özellik)
1. $A$ bir cebir ve $f\colon \mathfrak{g} \to A$, $f([x, y]) = f(x)f(y) - f(y)f(x)$ olan doğrusal bir dönüşüm olsun. O zaman $x$'in sınıfını $f(x)$'e gönderen tek bir $U(\mathfrak{g}) \to A$ cebir homomorfizması vardır.
2. Bir $\mathfrak{g}$-modülü, bir sol $U(\mathfrak{g})$-modülü ile aynı şeydir ve homomorfizmalar da aynıdır.
:::

::: proof
1. @thm:talg-universal gereğince $f$, tek bir $T(\mathfrak{g}) \to A$ homomorfizmasına genişler. Bu, $J$'nin üreteçleri üzerinde $0$'dır, dolayısıyla $J$ üzerinde $0$'dır.
2. @eq:lieh-module gereğince $M$ vektör uzayı üzerindeki bir modül yapısı, 1. maddedeki gibi, $A = \operatorname{End}_k(M)$ olan bir $f$ dönüşümüdür. $U(\mathfrak{g})$'yi $\mathfrak{g}$ ürettiğinden, doğrusal bir dönüşüm ancak ve ancak $U(\mathfrak{g})$ ile değişmeli ise $\mathfrak{g}$ ile değişmelidir.
:::

::: lean prop:lieh-enveloping
:::

$k$ aşikâr modülü, $x \in \mathfrak{g}$ için $\varepsilon(x) = 0$ olan $\varepsilon\colon U(\mathfrak{g}) \to k$ *genişletme dönüşümünü* verir. Bunun çekirdeği $U(\mathfrak{g})\mathfrak{g}$ sol idealidir, çünkü $\mathfrak{g}$'nin elemanlarının çarpımları ve $1$ sayısı $U(\mathfrak{g})$'yi gerer.

$yx = xy - [x, y]$ bağıntısı, daha kısa bir çarpım pahasına, her çarpımı sıraya koyar. Demek ki sıralı çarpımlar gerer. Sıradaki teorem başka bağıntı olmadığını söyler.

::: theorem thm:lieh-pbw (Poincaré, Birkhoff ve Witt) {lean="none: the proof needs the Poincaré Birkhoff Witt theorem, which Mathlib does not have"}
$x_1, \dots, x_n$, $\mathfrak{g}$'nin bir tabanı olsun. O zaman $a_i \geq 0$ olan $x_1^{a_1}x_2^{a_2} \cdots x_n^{a_n}$ çarpımları $U(\mathfrak{g})$'nin bir tabanıdır.
:::

Bu teoremi ispatsız kullanırız. İspatın nerede olduğunu @sec:lieh-semisimple söyler. Özel olarak $\mathfrak{g}$, $U(\mathfrak{g})$'nin bir alt uzayıdır. $p \geq 0$ için $F_p$, $\mathfrak{g}$'nin en çok $p$ elemanının bütün çarpımlarının gerdiği uzay olsun ve $F_{-1} = 0$ koyun. $\sum a_i \leq p$ olan sıralı çarpımlar $F_p$'nin bir tabanıdır. $F_p/F_{p-1}$'de çarpanların sırası önemli değildir, çünkü $xy - yx \in F_1$'dir. Demek ki dereceli halkalar olarak
$$ \bigoplus_{p \geq 0} F_p/F_{p-1} \cong k[x_1, \dots, x_n] $$ {#eq:lieh-graded}
izomorfizması vardır.

::: example ex:lieh-casimir (Değişmeli olan bir eleman)
$k$'nin karakteristiği $2$'den farklı olsun. $U(\mathfrak{sl}_2)$'de şunu koyun:
$$ c = ef + fe + \tfrac12 h^2 = 2fe + h + \tfrac12 h^2 . $$ {#eq:lieh-casimir}
Bu, $\mathfrak{sl}_2$'nin *Casimir elemanı*dır. $u \mapsto [e, u]$ dönüşümü $U(\mathfrak{sl}_2)$'nin bir türetmesidir, dolayısıyla $[e, c] = eh + he + \tfrac12(-2eh - 2he) = 0$'dır. Aynı biçimde $[f, c] = -hf - fh + \tfrac12(2fh + 2hf) = 0$'dır. Ayrıca $[h, ef] = 2ef - 2ef = 0$ ve $[h, fe] = 0$'dır. Demek ki $c$, $U(\mathfrak{sl}_2)$'nin bütün elemanlarıyla değişmelidir.
:::

::: check chk:lieh-lie
1. Birleşmeli bir cebirde $[a, b] = ab - ba$ için Jacobi özdeşliğini ispatlayın.
2. $yx^2 \in U(\mathfrak{b})$'yi $x^iy^j$ tabanında yazın.
3. Boyutu $1$ olan bir modülün, bütün parantezler üzerinde $0$ olan bir $\lambda\colon \mathfrak{g} \to k$ doğrusal dönüşümü olduğunu gösterin. $\mathfrak{b}$'nin ve $k$'de $2 \neq 0$ ise $\mathfrak{sl}_2$'nin boyutu $1$ olan modülleri hangileridir?
:::
