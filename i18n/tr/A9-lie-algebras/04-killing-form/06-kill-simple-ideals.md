---
title: "Basit idealler"
source: content/A9-lie-algebras/04-killing-form/06-kill-simple-ideals.md
source_hash: "297f05d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Lie cebiri, değişmeli değilse ve $0$ ile kendisinden başka ideali yoksa basittir (@def:lalg-simple). Her basit cebir yarı basittir (@ex:nsol-semisimple-examples). $k \subseteq \mathbb{C}$ varsayımını koruruz.

## Bir ideali ayırma

::: lemma lem:kill-split (Bir ideal ve ortogonal uzayı)
$L$ yarı basit bir Lie cebiri ve $I$, $L$'nin bir ideali olsun. Killing formu için $L = I \oplus I^{\perp}$ ve $[I, I^{\perp}] = 0$'dır. $I$'nın her ideali $L$'nin bir idealidir ve $I$ ile $I^{\perp}$'nin her biri ya $0$'dır ya da yarı basittir.
:::

::: proof
@prop:kill-perp-ideal gereğince $I^{\perp}$ bir idealdir, $J = I \cap I^{\perp}$ de öyledir. $x, y \in J$ için $x \in I^{\perp}$ ve $y \in I$ olduğundan $\kappa(x, y) = 0$'dır. @prop:kill-ideal-restriction gereğince $\kappa_J = 0$'dır, dolayısıyla @cor:kill-solvable-killing gereğince $J$ çözülebilirdir. $\operatorname{Rad} L = 0$ olduğundan $J = 0$'dır. @thm:kill-cartan-semisimple gereğince $\kappa$ formu dejenere değildir, dolayısıyla $\dim I + \dim I^{\perp} = \dim L$'dir (@exr:form-perp-dim). Böylece $L = I \oplus I^{\perp}$ olur. Ayrıca $[I, I^{\perp}] \subseteq I \cap I^{\perp} = 0$'dır.

$U$, $I$'nın bir ideali olsun. O zaman $[I^{\perp}, U] \subseteq [I^{\perp}, I] = 0$ olduğundan $[L, U] \subseteq [I, U] + [I^{\perp}, U] \subseteq U$'dur. Demek ki $U$, $L$'nin bir idealidir. Özel olarak $I$'nın değişmeli bir ideali $L$'nin değişmeli bir idealidir, dolayısıyla $0$'dır. @prop:nsol-no-abelian gereğince $I$ ya $0$'dır ya da yarı basittir. $(I^{\perp})^{\perp} = I$ olduğundan (@exr:form-perp-dim) aynısı $I^{\perp}$ için de geçerlidir.
:::

::: lean lem:kill-split
:::

::: theorem thm:kill-simple-ideals (Yarı basit bir cebirin basit idealleri)
$L$, $k \subseteq \mathbb{C}$ üzerinde yarı basit bir Lie cebiri olsun. O zaman $L$'nin öyle $L_1, \dots, L_m$ idealleri vardır ki her biri basit bir Lie cebiridir ve
$$ L = L_1 \oplus \dots \oplus L_m . $$
$L$'nin her basit ideali $L_i$'lerden biridir. $i \neq j$ için $[L_i, L_j] = 0$ ve $\kappa(L_i, L_j) = 0$'dır.
:::

::: proof
*Varlık.* $\dim L$ üzerinden tümevarım yaparız. $L_1$, $L$'nin sıfırdan farklı, boyutu en küçük olan bir ideali olsun. @lem:kill-split gereğince $L_1$'in her ideali $L$'nin bir idealidir, dolayısıyla $L_1$'in $0$ ve $L_1$'den başka ideali yoktur. $L$'nin sıfırdan farklı değişmeli ideali olmadığından $L_1$ değişmeli değildir. Demek ki $L_1$ basittir. $L_1 = L$ ise işimiz biter. Değilse $L_1^{\perp}$ yarı basit ve daha küçük boyutlu olmak üzere $L = L_1 \oplus L_1^{\perp}$'dir. Tümevarımla, $L_1^{\perp}$'nin $L_i$ basit idealleriyle $L_1^{\perp} = L_2 \oplus \dots \oplus L_m$'dir. $L_1^{\perp}$ ideali için @lem:kill-split gereğince bunlar $L$'nin idealleridir.

*Teklik.* $S$, $L$'nin basit bir ideali olsun. O zaman $[S, L]$, $L$'nin $S$'nin içinde olan bir idealidir ve $[S, S] \neq 0$'ı içerir. Demek ki $[S, L] = S$'dir. Şimdi $[S, L] = [S, L_1] + \dots + [S, L_m]$'dir, dolayısıyla bir $i$ için $[S, L_i] \neq 0$'dır. $S \cap L_i$ ideali $[S, L_i]$'yi içerir, dolayısıyla $0$ değildir. Bu ideal hem $S$'nin hem $L_i$'nin bir idealidir ve ikisi de basittir. Demek ki $S = S \cap L_i = L_i$'dir.

*Son iddia.* $i \neq j$ için $[L_i, L_j] \subseteq L_i \cap L_j = 0$'dır. Demek ki $x \in L_i$ ve $y \in L_j$ için $\operatorname{ad} y$ dönüşümü $L$'yi $L_j$'nin içine gönderir ve $\operatorname{ad} x$, $L_j$'yi $0$'a gönderir. Böylece $\operatorname{ad} x \operatorname{ad} y = 0$ ve $\kappa(x, y) = 0$'dır.
:::

::: lean thm:kill-simple-ideals
:::

Tersine, $m \ge 1$ ve $L_i$ idealleri basit olmak üzere $L = L_1 \oplus \dots \oplus L_m$ olsun. İspatın son kısmındaki gibi, $i \neq j$ için $\kappa(L_i, L_j) = 0$'dır. $L_i$ üzerinde $\kappa$, $L_i$'nin dejenere olmayan Killing formudur. Demek ki $\kappa$ dejenere değildir ve $L$ yarı basittir.

## Bütün idealler ve bütün bölüm cebirleri

::: corollary cor:kill-ideals (İdealler, türetilmiş cebir ve bölüm cebirleri) {lean="none: needs Cartan's criterion for ideals and quotients, which Mathlib does not have"}
$L = L_1 \oplus \dots \oplus L_m$ yarı basit olsun ve $L_i$'ler basit idealleri olsun.

1. $L$'nin her ideali, içerdiği $L_i$'lerin toplamıdır. Demek ki $L$'nin tam olarak $2^m$ ideali vardır.
2. $L = [L, L]$'dir.
3. Her $I \neq L$ ideali için $L/I$ bölüm cebiri yarı basittir ve $I^{\perp}$'ye izomorftur.
:::

::: proof
Madde 1 için, bir $I$ ideali @lem:kill-split gereğince ya $0$'dır ya da yarı basittir. Yarı basitse @thm:kill-simple-ideals gereğince kendi basit ideallerinin direkt toplamıdır. Bunlar @lem:kill-split gereğince $L$'nin idealleridir, dolayısıyla her biri $L_i$'lerden biridir. Demek ki $I$, içerdiği $L_i$'lerin toplamıdır. Böyle her toplam bir idealdir. $L_i$'lerin toplamı direkt olduğundan $\{1, \dots, m\}$'nin farklı alt kümeleri farklı toplamlar verir.

Madde 2 için, $[L_i, L_i]$, $L_i$ basit cebirinin sıfırdan farklı bir idealidir, dolayısıyla $[L_i, L_i] = L_i$'dir. Demek ki $[L, L]$ her $L_i$'yi içerir.

Madde 3 için, @lem:kill-split gereğince $L = I \oplus I^{\perp}$'dir, dolayısıyla $L \to L/I$ bölüm dönüşümünün kısıtlaması, birebir ve örten bir $I^{\perp} \to L/I$ homomorfizmasıdır. $I \neq L$ olduğundan $I^{\perp} \neq 0$'dır ve yarı basittir.
:::

2\. maddenin karşıtı doğru değildir: @exr:kill-affine alıştırmasındaki $L$ cebiri için $[L, L] = L$'dir ve $L$ yarı basit değildir.

::: example ex:kill-so4 ($\mathfrak{so}_4$'ün iki ideali)
$k = \mathbb{C}$ olsun. $\mathfrak{so}_4$'te $a \neq b$ için $M_{ab} = E_{ba} - E_{ab}$ koyun ve şunları tanımlayın:
$$ P_1 = M_{23}, \quad P_2 = M_{31}, \quad P_3 = M_{12}, \qquad Q_1 = M_{14}, \quad Q_2 = M_{24}, \quad Q_3 = M_{34} . $$
$(i, j, l)$; $(1, 2, 3)$, $(2, 3, 1)$ ya da $(3, 1, 2)$'ye eşitken matrislerin çarpımı şunu verir:
$$ [P_i, P_j] = P_l, \qquad [P_i, Q_j] = [Q_i, P_j] = Q_l, \qquad [Q_i, Q_j] = P_l, \qquad [P_i, Q_i] = 0 . $$
$X_i = \tfrac12(P_i + Q_i)$ koyun. O zaman $[P_i, X_j] = \tfrac12(P_l + Q_l) = X_l$ ve $[Q_i, X_j] = \tfrac12(Q_l + P_l) = X_l$ olur. Aynı biçimde $[P_j, X_i] = [Q_j, X_i] = -X_l$'dir. Ayrıca $[P_i, X_i] = [Q_i, X_i] = 0$'dır. Demek ki $X_1, X_2, X_3$'ün gerdiği $I$ uzayı bir idealdir ve $[X_1, X_2] = X_3$, $[X_2, X_3] = X_1$ ve $[X_3, X_1] = X_2$'dir. Bu, $\mathfrak{so}_3$'ün tablosudur ve $\mathbb{C}$ üzerinde $\mathfrak{sl}_2$'dir (@prop:lalg-so4, bir kez daha @ex:kill-same-complexification).

Ortogonal uzay öteki ideali tahmin yapmadan verir. @prop:kill-classical gereğince $\kappa = 2\operatorname{tr}(xy)$'dir ve altı $P_i$, $Q_i$ matrisi birbirine ortogonaldir, her birinin üzerinde $\kappa = -4$'tür. $x = \sum_i (p_iP_i + q_iQ_i)$ için $\kappa(x, X_i) = -2(p_i + q_i)$ elde ederiz. Demek ki $x$, ancak ve ancak bütün $i$'ler için $q_i = -p_i$ ise $I^{\perp}$'nin içindedir ve $I^{\perp}$, $Y_i = \tfrac12(P_i - Q_i)$'lerin gerdiği uzaydır (@fig:kill-simple-ideals). Yukarıdaki parantezler $[Y_1, Y_2] = \tfrac14(P_3 - Q_3 - Q_3 + P_3) = Y_3$'ü ve aynı biçimde devirli kuralları verir. Demek ki $I^{\perp}$, $\mathfrak{sl}_2$'nin ikinci bir kopyasıdır ve
$$ \mathfrak{so}_4 = I \oplus I^{\perp} \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2 . $$
@cor:kill-ideals gereğince $\mathfrak{so}_4$'ün idealleri $0$, $I$, $I^{\perp}$ ve $\mathfrak{so}_4$'tür.
:::

::: figure fig:kill-simple-ideals {fig=a9-kill-simple-ideals width=0.9}
$\kappa$'nın $\mathfrak{so}_4$ üzerinde $X_1, X_2, X_3, Y_1, Y_2, Y_3$ tabanındaki matrisi. Altı elemanı $-2$ olan bir köşegen matristir. Gölgeli iki $3 \times 3$ blok, $\mathfrak{sl}_2$'nin iki kopyası olan $I$ ve $I^{\perp}$ idealleridir. Sağda $2X_1$ ve $2Y_1$'in matrisleri vardır.
:::

$\mathfrak{gl}_n$ cebiri yarı basit değildir, ama o da ayrılır. Karakteristik $0$'da $\mathfrak{gl}_n = \mathfrak{sl}_n \oplus kI$, iki idealin toplamıdır. İkincisi merkezdir ve $\kappa$'nın radikalidir.

::: check chk:kill-simple-ideals
1. Yarı basit bir $L$ cebirinin boyutu $6$'dır ve $3$ boyutlu bir ideali vardır. Kaç basit ideali ve kaç ideali vardır? Boyutu $1$ ya da $2$ olan hiçbir yarı basit cebir olmadığını kullanın.
2. Yarı basit bir $L$ cebirinin, sıfırdan farklı ideallerinin her biri $L$ olduğunda, basit olduğunu gösterin.
3. $\varphi \colon L \to K$, bir $L$ basit Lie cebirinden bir $K$ çözülebilir Lie cebirine bir homomorfizma olsun. $\varphi = 0$ olduğunu gösterin.
:::
