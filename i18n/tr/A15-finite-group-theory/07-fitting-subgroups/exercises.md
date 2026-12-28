---
title: "Alıştırmalar"
source: content/A15-finite-group-theory/07-fitting-subgroups/exercises.md
source_hash: "98e789e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gfit-dihedral {level=1}
$n \ge 3$ olsun. $n$, 2'nin bir kuvveti ise $F(D_n) = D_n$ olduğunu, öteki bütün $n$'ler için $F(D_n)$'nin dönmeler grubu olduğunu gösterin.
:::

::: exercise exr:gfit-direct-product {level=1}
Sonlu $G$ ve $H$ grupları için $F(G \times H) = F(G) \times F(H)$ olduğunu gösterin.
:::

::: exercise exr:gfit-two-core {level=1}
$O_2(S_4 \times S_3)$ ile $O_3(S_4 \times S_3)$'ü ve $F(S_4 \times S_3)$'ün mertebesini bulun.
:::

::: exercise exr:gfit-not-quasisimple {level=1}
$G = A_5 \times \mathbb{Z}/2$ olsun. $G/Z(G)$'nin basit olduğunu, ama $G$'nin kuazi basit olmadığını gösterin. Bileşenini bulun.
:::

::: exercise exr:gfit-subnormal-nilpotent {level=2}
$F(G)$'nin, sonlu bir $G$ grubunun her nilpotent altnormal alt grubunu içerdiğini gösterin.
:::

::: exercise exr:gfit-star-quotients {level=2}
1. Sonlu bir $G$ grubunun, ancak ve ancak $G$'nin her $H$ bölüm grubu için $F^*(H) = F(H)$ ise çözülebilir olduğunu gösterin.
2. $G$, $\mathbb{F}_5^2$'nin, $A \in \mathrm{SL}_2(5)$ olan bütün $v \mapsto Av + b$ dönüşümlerinin grubu olsun. $G$ çözülebilir olmadığı hâlde $F^*(G) = F(G)$ olduğunu gösterin.
:::

::: exercise exr:gfit-cyclic {level=2}
$G$, Fitting alt grubu devirli olan sonlu bir çözülebilir grup olsun. $G'$'nün devirli olduğunu gösterin.
:::

::: exercise exr:gfit-perfect-center {level=2}
$G$ mükemmel bir grup olsun. $G/Z(G)$'nin merkezinin $1$ olduğunu gösterin.
:::

::: exercise exr:gfit-wreath {level=2}
$T$, değişmeli olmayan sonlu bir basit grup ve $k \ge 1$ olsun. $T \wr S_k$'nin bileşenlerinin, taban grubunun $k$ çarpanı olduğunu gösterin. $F^*(T \wr S_k)$'yi bulun.
:::

::: exercise exr:gfit-solvable-core {level=2}
$G$ sonlu bir çözülebilir grup ve $p$ bir asal olsun. Ancak ve ancak $O_{p'}(G) = 1$ ise $C_G(O_p(G)) \le O_p(G)$ olduğunu gösterin. İki yönden hangisi her sonlu grup için doğrudur?
:::

::: exercise exr:gfit-aut-a5 {level=2}
Eşlemenin $S_5$'ten $\operatorname{Aut}(A_5)$'e bir izomorfizma verdiğini gösterin.
:::

::: exercise exr:gfit-normal-fitting {level=2}
$N$, sonlu bir $G$ grubunun bir normal alt grubu olsun. $F(N) = N \cap F(G)$ olduğunu gösterin. Normal olmayan ve $F(H) \ne H \cap F(G)$ olan bir $H$ alt grubu örneği verin.
:::

::: exercise exr:gfit-s6-classes {level=2}
$\varphi$, $S_6$'nın @thm:gfit-s6 teoremindeki otomorfizması olsun.

1. $S_6$'nın 11 eşlenik sınıfını, elemanlarının mertebeleri ve büyüklükleriyle listeleyin. $\varphi$'nin en çok üç sınıf çiftinde sınıfların yerlerini değiştirebildiğini gösterin.
2. Üç çiftin hepsinde sınıfların yerlerini değiştirdiğini gösterin.
:::

::: exercise exr:gfit-all-subnormal {level=2}
$G$, her alt grubu altnormal olan sonlu bir grup olsun. $G$'nin nilpotent olduğunu gösterin.
:::

::: exercise exr:gfit-involutions {level=3}
$G$, mertebesi 2 olan elemanların bir $K$ eşlenik sınıfının ürettiği sonlu bir grup olsun.

1. Bütün $x, y \in K$ için $\langle x, y \rangle$'nin bir 2-grubu olduğunu varsayın. $G$'nin bir 2-grubu olduğunu gösterin.
2. Bütün $x, y \in K$ için $xy$'nin mertebesinin 2'nin bir kuvveti olduğunu varsaymanın yettiğini gösterin.
:::

::: exercise exr:gfit-complete {level=3}
$T$, değişmeli olmayan sonlu bir basit grup ve $A = \operatorname{Aut}(T)$ olsun. $Z(A) = 1$ olduğunu ve $A$'nın her otomorfizmasının iç olduğunu gösterin.
:::

::: exercise exr:gfit-transitive-six {level=4 compute=true}
$S_6$'da eşleme farkıyla $S_6$'nın 16 geçişli alt grubu vardır. Bunları bulan bir program yazın ve her biri için $|F(G)|$ ile $|F^*(G)|$'yi hesaplayın. Bu gruplardan hangileri hemen hemen basittir?
:::

::: exercise exr:gfit-lean {level=2 lean=true}
$G$, mertebesi 4 olan bir $M$ normal alt grubu ve mertebesi 9 olan bir $N$ normal alt grubu bulunan, mertebesi 36 olan bir grup olsun.

1. $G$'nin nilpotent olduğunu gösterin.
2. Bunu Lean'de Mathlib ile ispatlayın. $M$ ve $N$ grupları $p$-grubu olarak nilpotenttir ve $M \times N \to G$, $(m, n) \mapsto mn$, örten bir homomorfizmadır.
:::
