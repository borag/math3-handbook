---
title: Projektif dönüşümler
source: content/G2-classical-geometry/09-projective-maps/01-pmap-transformations.md
source_hash: "178f5d85"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$F$ bir [[field]] ve $V$, $F$ üzerinde sonlu boyutlu bir [[vector-space]] olsun. $V$'nin tersinir bir [[linear-map|doğrusal dönüşümü]], $1$ boyutlu alt uzayları $1$ boyutlu alt uzaylara götürür. Yani $\mathbf{P}(V)$'nin noktalarını hareket ettirir.

::: definition def:pmap-projective-transformation (Projektif dönüşüm)
$A \colon V \to V$ tersinir bir doğrusal dönüşüm olsun. $f_A \colon \mathbf{P}(V) \to \mathbf{P}(V)$, $[v] \mapsto [Av]$ dönüşümüne $A$'nın **projektif dönüşüm**ü (projective transformation) denir. $\mathbf{P}^n(F)$ üzerinde $A$, tersinir bir $(n + 1) \times (n + 1)$ matristir.
:::

::: lean def:pmap-projective-transformation
:::

Dönüşüm iyi tanımlıdır. $[v] = [w]$ ise $\lambda \ne 0$ için $w = \lambda v$ olur, dolayısıyla $Aw = \lambda Av$ ve $[Aw] = [Av]$ bulunur. Ayrıca $v \ne 0$ için $Av \ne 0$ olduğundan $[Av]$ bir noktadır.

Projektif dönüşüm doğruları doğruların üzerine götürür, çünkü $A$, $2$ boyutlu bir alt uzayı $2$ boyutlu bir alt uzayın üzerine götürür. Geliş ilişkisini korur, çünkü $U \subseteq W$ ise $AU \subseteq AW$ olur. Tersi $f_{A^{-1}}$ olan birebir örten bir dönüşümdür ve $f_A \circ f_B = f_{AB}$ sağlanır. Böylece genel doğrusal grup $\mathrm{GL}(V)$, @def:act-action anlamında, $A \cdot [v] = [Av]$ ile $\mathbf{P}(V)$ üzerinde etki eder.

::: example ex:pmap-chart-map (Bir haritada projektif dönüşüm)
Aşağıdaki matris
$$A = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 1 & 0 & 1 \end{pmatrix}$$
$[x : y : 1]$ noktasını $[x : y : x + 1]$ noktasına götürür. $z \ne 0$ haritasında bu, $(x, y) \mapsto (x / (x + 1), y / (x + 1))$ dönüşümüdür. Dönüşüm $x = -1$ doğrusunu sonsuzdaki doğruya, sonsuzdaki $z = 0$ doğrusunu da $z = x$ doğrusuna götürür; bu doğru haritada $x = 1$ doğrusudur. Dönüşüm $F^2$'nin tamamında tanımlı değildir, ama $\mathbf{P}^2(F)$'nin tamamında tanımlıdır.
:::

Bölüm 5'teki afin dönüşümler (@def:afg-affine-map), sonsuzdaki doğruyu koruyan projektif dönüşümlerdir.

::: proposition prop:pmap-affine-maps (Projektif dönüşüm olarak afin dönüşümler) {lean="none: this library has not stated it yet"}
$\mathbf{P}^2(F)$'nin bir $f_A$ projektif dönüşümü, ancak ve ancak $A$ şu biçimdeki bir matrisin sıfırdan farklı bir katı ise $z = 0$ doğrusunu kendi üzerine götürür:
$$\begin{pmatrix} M & t \\ 0 & 1 \end{pmatrix}$$
Burada $M \in \mathrm{GL}_2(F)$ ve $t \in F^2$'dir. $z \ne 0$ haritasında bu dönüşüm, $x \mapsto Mx + t$ afin dönüşümüdür.
:::

::: proof
$z = 0$ doğrusu, $e_1$ ve $e_2$'nin gerdiği alt uzaydır. $A$ bu alt uzayı ancak ve ancak $Ae_1$ ve $Ae_2$'nin üçüncü koordinatları $0$ ise, yani $A$'nın son satırı $(0, 0, c)$ ise korur. O zaman $A$ tersinir olduğundan $c \ne 0$ olur ve $A$'yı $c$'ye böleriz. Matris $(x, 1)$ noktasını $(Mx + t, 1)$ noktasına götürür.
:::

## Etkinin çekirdeği

Farklı matrisler aynı dönüşümü verebilir. $\lambda \ne 0$ olmak üzere $\lambda I$ matrisi $v$'yi $\lambda v$'ye götürür, dolayısıyla $f_{\lambda I}$ birim dönüşümdür.

::: proposition prop:pmap-pgl-kernel (Aynı dönüşümü veren matrisler) {lean="none: this library has the centre of the general linear group, but not this statement"}
$\dim V \ge 2$ olsun. O zaman ancak ve ancak $F$'de sıfırdan farklı bir $\lambda$ için $B = \lambda A$ ise $f_A = f_B$ olur.
:::

::: proof
$f_A = f_B$ eşitliği ancak ve ancak $f_{A^{-1}B}$ birim dönüşüm ise sağlandığından $A = I$ alabiliriz ve şunu göstermemiz yeter: her $v \ne 0$ için $[Bv] = [v]$ ise $B$, $I$'nın bir katıdır. O zaman her $v \ne 0$, $B$'nin bir [[eigenvector|özvektörüdür]] ve $Bv = c_v v$ olur. $u$ ve $w$ doğrusal bağımsız olsun. O zaman
$$c_{u + w}(u + w) = B(u + w) = c_u u + c_w w,$$
olur ve bağımsızlık $c_u = c_{u + w} = c_w$ sonucunu verir. Yani bütün $c_v$'ler aynı bir $\lambda$ sayısına eşittir ve $B = \lambda I$ bulunur.
:::

::: definition def:pmap-pgl (Projektif doğrusal grup)
**Projektif doğrusal grup** (projective linear group) $\mathrm{PGL}(V)$, $\mathrm{GL}(V)$'nin $\{\lambda I : \lambda \ne 0\}$ normal alt grubuna göre bölüm grubudur. $\mathrm{PGL}(F^{n+1})$ yerine $\mathrm{PGL}_{n+1}(F)$ yazarız.
:::

::: lean def:pmap-pgl
:::

$A \mapsto f_A$ dönüşümü, $\mathrm{GL}(V)$'den $\mathbf{P}(V)$'nin projektif dönüşümlerinin grubuna giden örten bir homomorfizmadır. @prop:pmap-pgl-kernel gereğince çekirdeği skaler matrislerin grubudur. Birinci izomorfizma teoremi (@thm:hom-first-isomorphism) gereğince projektif dönüşümlerin grubu $\mathrm{PGL}(V)$'ye izomorftur. Bu yüzden $\mathrm{PGL}_3(F)$'nin bir elemanını, bir noktanın koordinatları gibi, sıfırdan farklı bir çarpan farkıyla tanımlı bir matris olarak ele alırız.

$\mathbb{F}_q$ sonlu cisminde $\mathrm{GL}_3(\mathbb{F}_q)$ grubunun $(q^3 - 1)(q^3 - q)(q^3 - q^2)$ elemanı vardır: ilk sütun sıfırdan farklı herhangi bir vektördür, ikinci sütun ilkinin bir katı değildir, üçüncü sütun da ilk ikisinin gerdiği alt uzayın dışındadır. Çekirdeğin $q - 1$ elemanı vardır, dolayısıyla
$$|\mathrm{PGL}_3(\mathbb{F}_q)| = q^3(q^3 - 1)(q^2 - 1).$$
$q = 2$ için bu sayı $168$'dir; bu, Fano düzleminin simetri grubunun mertebesidir.

## Kolineasyonlar

Projektif dönüşüm doğruları korur. Bu özelliği taşıyan dönüşümlere bir ad verelim.

::: definition def:pmap-collineation (Kolineasyon)
Bir projektif düzlemin noktaları üzerinde, her doğruyu bir doğrunun üzerine götüren birebir örten dönüşüme o düzlemin bir **kolineasyon**u (collineation) denir.
:::

::: lean def:pmap-collineation
:::

$\mathbf{P}^2(F)$'nin her projektif dönüşümü bir kolineasyondur. Bazı cisimlerde bunun karşıtı geçersizdir. $\mathbf{P}^2(\mathbb{C})$ üzerinde $[x : y : z] \mapsto [\bar{x} : \bar{y} : \bar{z}]$ dönüşümü bir kolineasyondur, çünkü $ax + by + cz = 0$ doğrusunun eşleniği $\bar{a}x + \bar{b}y + \bar{c}z = 0$ doğrusudur. Bu dönüşüm projektif değildir (@exr:pmap-conjugation). @sec:pmap-frames, $\mathbb{R}$ üzerinde karşıtının doğru olduğunu gösterir.

::: check chk:pmap-transformations
1. $[2 : 3 : 1]$ noktasının @ex:pmap-chart-map dönüşümü altındaki görüntüsünü ve bu görüntünün $z \ne 0$ haritasındaki noktasını bulun.
2. $\begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{pmatrix}$ ve $I$ matrisleri aynı projektif dönüşümü verir mi? $\operatorname{diag}(1, 1, -1)$ ve $\operatorname{diag}(-1, -1, 1)$ matrisleri de aynı dönüşümü verir mi?
3. $\mathrm{PGL}_3(\mathbb{F}_3)$ grubunun kaç elemanı vardır?
:::
