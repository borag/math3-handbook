---
title: Alıştırmalar
source: content/A15-finite-group-theory/10-onan-scott/exercises.md
source_hash: "7d83bee3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:onan-natural-types {level=1}

1. Her $n \ge 2$ için, $n$ nokta üzerindeki $S_n$'nin tipi nedir?
2. $\mathrm{PGL}_2(7)$'nin projektif doğrunun 8 noktası üzerinde hemen hemen basit tipli olduğunu gösterin. $x \mapsto -x$'in yalnızca iki noktayı sabit bıraktığını kullanın.
:::

::: exercise exr:onan-two-minimal-sixty {level=1}
İki minimal normal alt grubu olan ilkel bir grubun en az 60 noktası olduğunu gösterin. 60 derecesi için, permütasyon izomorfizması farkıyla, böyle kaç grup vardır?
:::

::: exercise exr:onan-cube-degree {level=1}
$H$, derecesi $m$ ve mertebesi $h$ olan, düzenli olmayan ilkel bir grup olsun. $H \wr S_3$'ün çarpım etkisindeki derecesini, mertebesini ve bir nokta sabitleyeninin mertebesini bulun. Bu yolla ortaya çıkan en küçük derece nedir?
:::

::: exercise exr:onan-solvable {level=1}
Çözülebilir ilkel bir grubun afin tipli olduğunu @thm:onan-scott teoreminden elde edin. Sonra derecesi 4 ve derecesi 7 olan çözülebilir ilkel bir grubun en büyük mertebesini bulun.
:::

::: exercise exr:onan-goursat-count {level=2}
$S_3 \times S_3$'ün alt gruplarını saymak için @lem:onan-goursat lemmasını kullanın. Bunların kaçı $S_3$ ile $S_3$'ün alt direkt çarpımıdır?
:::

::: exercise exr:onan-normal-products {level=2}
$N = T_1 \times \dots \times T_k$ olsun; burada $T_i$'ler, izomorf olmaları gerekmeyen, değişmeli olmayan basit gruplardır. $N$'nin her normal alt grubunun bazı $T_i$'lerin çarpımı olduğunu gösterin. İspat $(\mathbb{Z}/p)^2$ için nerede geçerli değildir?
:::

::: exercise exr:onan-lattice-graph {level=2}
$m \ge 2$ olsun. $S_m \wr S_2$'nin, çarpım etkisinin $m^2$ noktası üzerindeki rankının 3 olduğunu gösterin. Köşegen dışındaki iki orbital çizgeyi betimleyin. Sonra @thm:prim-higman ile grubun hangi $m$'ler için ilkel olduğunu bulun.
:::

::: exercise exr:onan-cube-corners {level=2}
$S_2 \wr S_3$, bir küpün 8 köşesi üzerinde çarpım etkisiyle etki etsin. Bütün blok sistemlerini bulun.
:::

::: exercise exr:onan-two-transitive {level=2}
2 kat geçişli bir grubun afin ya da hemen hemen basit tipli olduğunu gösterin.
:::

::: exercise exr:onan-squarefree {level=2}
$n > 1$ karesiz olsun. Derecesi $n$ olan ilkel bir grubun ya hemen hemen basit tipli olduğunu ya da $n$'nin asal ve grubun afin tipli olduğunu gösterin.
:::

::: exercise exr:onan-degree-two-p {level=2}
$p$, tek sayı olan bir asal olsun. Derecesi $2p$ olan ilkel bir grubun çözülebilir olmadığını ve kaidesinin değişmeli olmayan bir basit grup olduğunu gösterin. Bu, $p = 2$ için doğru mudur?
:::

::: exercise exr:onan-diagonal-stabilizer {level=2}
$W = W(T, k)$ ve $x = [1, \dots, 1]$ olsun. @prop:onan-normalizer gereğince $W_x \cong \operatorname{Aut}(T) \times S_k$'dir.

1. $k = 2$ olsun ve $X$'i $T$ ile özdeşleştirin. $u, v \in T$'nin ancak ve ancak bir $a \in \operatorname{Aut}(T)$ için $v = a(u)$ ya da $v = a(u^{-1})$ ise $W_x$'in aynı yörüngesinde olduğunu gösterin.
2. $W(A_5, 2)$ ve $W(A_6, 2)$'nin rankını bulun.
3. $|W(A_5, 3)|$'ü ve bir nokta sabitleyeninin mertebesini bulun.
:::

::: exercise exr:onan-socle-five {level=3}
Permütasyon izomorfizması farkıyla, kaidesi $A_5 \times A_5$ olan bütün ilkel grupları bulun. Her derece için kaç tane vardır?
:::

::: exercise exr:onan-cyclic-regular {level=3}

1. $|Y| = m \ge 3$ ve $l \ge 2$ olsun. $\operatorname{Sym}(Y) \wr S_l$'nin çarpım etkisindeki hiçbir elemanının uzunluğu $m^l$ olan tek bir devir olmadığını gösterin.
2. Düzenli devirli bir alt grubu olan ilkel bir grubun ne çarpım tipli ne de burulmuş çelenk tipli olduğunu gösterin.
3. Burnside ve Schur teoremini varsayın: düzenli devirli bir alt grubu olan ilkel bir grup ya 2 kat geçişlidir ya da derecesi bir asaldır [@evdokimov2005]. Düzenli devirli bir alt grubu olan ilkel bir grubun afin ya da hemen hemen basit tipli olduğunu gösterin.
:::

::: exercise exr:onan-trivial-twist {level=3}
$T$, değişmeli olmayan bir basit grup, $L \le K$ ve $k = |K : L|$ olsun. $\varphi \colon L \to \operatorname{Aut}(T)$ aşikâr homomorfizma olsun.

1. Taban grubunun $T^k$ olduğunu ve $K$'nin onun üzerinde, koordinatları $L$'nin yan kümelerini permüte ettiği gibi permüte ederek etki ettiğini gösterin.
2. $T \wr_\varphi K$'nin $K$'nin yan kümeleri üzerinde ilkel olmadığını gösterin.
:::

::: exercise exr:onan-agl-maximal {level=3}
$\mathbb{F}_2^3$'ün 8 vektörünün bir permütasyon grubu olarak $\mathrm{AGL}_3(2)$'nin $A_8$'in içinde olduğunu gösterin. Sonra $A_8$'in maksimal bir alt grubu olduğunu gösterin. $S_8$'de maksimal midir?
:::

::: exercise exr:onan-random-pairs {level=4 compute=true}
Şu görevi yapan bir program yazın. Girdi, $5 \le n \le 12$ olmak üzere $n$ noktanın bir permütasyon ikilisidir. Çıktı, derecesi $n$ olan ve iki permütasyonu da içeren bir eşleniği bulunan ilkel grupların, eşlenik olma farkıyla, bir listesidir. Program her grup için tipi verir. Derecesi 8 olan, $A_8$ ve $S_8$ dışındaki her ilkel grup rastgele ikililer için ne sıklıkta ortaya çıkar?
:::

::: exercise exr:onan-lean-goursat {level=2 lean=true}
$A$ ve $B$ basit gruplar olsun ve $D$, $A \times B$'nin, $A$ üzerine ve $B$ üzerine örten bir alt grubu olsun.

1. Ya $D = A \times B$ olduğunu ya da $D$'nin bir $A \to B$ izomorfizmasının grafiği olduğunu gösterin.
2. Bunu Lean'de Mathlib ile ispatlayın. @lem:onan-goursat lemmasındaki $A_0$ ve $B_0$ grupları `Subgroup.goursatFst` ve `Subgroup.goursatSnd`'dir.
:::
