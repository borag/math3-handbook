---
title: "Modüllerin yerelleştirilmesi"
source: content/A7-commutative-algebra/02-localization/04-lclz-modules.md
source_hash: "79a6f62f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A6, modülleri herhangi bir değişmeli halka üzerinde yerelleştirdi. Bir $A$-modül $M$ için $S^{-1}M$ modülünün elemanları $m/s$ sınıflarıdır ve bir $u \in S$ için $u(s'm - sm') = 0$ olduğunda $m/s = m'/s'$'dür (A6, @def:injf-localized-module). Bu, $S^{-1}A$ halkası üzerinde bir modüldür. A6, bu bölümün baştan sona kullandığı üç olguyu ispatladı.

1. $(a/s) \otimes m \mapsto am/s$ ile $S^{-1}A \otimes_A M \cong S^{-1}M$'dir (A6, @thm:injf-localization-tensor). Yani $S^{-1}M$, $M$'nin $\iota$ boyunca baz değişimidir (A6, @def:tnsm-extension-of-scalars).
2. Yerelleştirme tam dizileri tam tutar (A6, @prop:injf-localization-exact).
3. Dolayısıyla $S^{-1}A$ düz bir $A$-modüldür.

1\. olgunun halkalar için bir biçimi vardır. $\varphi : A \to B$ bir halka homomorfizması ve $T = \varphi(S)$ olsun. O zaman $B$'nin bir $A$-modül olarak yerelleştirmesi olan $S^{-1}B$, $T^{-1}B$ halkasıdır. $S^{-1}A \otimes_A B \to T^{-1}B$, $(a/s) \otimes b \mapsto \varphi(a)b/\varphi(s)$ izomorfizması çarpımları korur, dolayısıyla bir halka izomorfizmasıdır. $B = A/I$ için şunu verir:
$$ S^{-1}(A/I) \cong S^{-1}A / S^{-1}I , \qquad (A/I)_{\mathfrak{p}} \cong A_{\mathfrak{p}} / IA_{\mathfrak{p}} . $$ {#eq:lclz-quotient}
Yani yerelleştirmek ve bir bölüme geçmek hangi sırayla olursa olsun yapılabilir.

$\mathbb{Z} \to \mathbb{Z}[i]$ ve $S = \mathbb{Z} \setminus (5)$ için $\mathbb{Z}_{(5)} \otimes_{\mathbb{Z}} \mathbb{Z}[i]$ halkası, $5$ ile aralarında asal olan her tam sayının tersinir yapıldığı $\mathbb{Z}[i]$'dir. @thm:lclz-prime-correspondence gereğince asalları, $\mathbb{Z}[i]$'nin, $\mathbb{Z}$ ile kesişimi $(0)$ ya da $(5)$ olan asallarıdır. Sıfırdan farklı bir asal, sıfırdan farklı her $\alpha$ elemanının $\alpha\bar\alpha \neq 0$ normunu içerir, dolayısıyla $(0)$'ın üstünde yalnızca $(0)$ bulunur. @sec:prsp-opening kısmı gereğince $(5)$'in üstünde $(2 + i)$ ve $(2 - i)$ bulunur. Demek ki bu halkanın iki maksimal ideali vardır ve halka yerel değildir. @sec:lclz-fibres böyle halkalara geri döner.

Tamlığın korunması, birçok kurulumu yerelleştirmeyle değişmeli olan kurulumlara dönüştürür.

::: proposition prop:lclz-operations (Yerelleştirme ve alt modüller üzerindeki işlemler)
$N$ ve $P$, $M$'nin alt modülleri, $I$ da $A$'nın bir ideali olsun. O zaman $S^{-1}M$ ve $S^{-1}A$ içinde şunlar geçerlidir:

1. $S^{-1}(N + P) = S^{-1}N + S^{-1}P$;
2. $S^{-1}(N \cap P) = S^{-1}N \cap S^{-1}P$;
3. $S^{-1}(M/N) \cong S^{-1}M / S^{-1}N$;
4. $S^{-1}\operatorname{rad}(I) = \operatorname{rad}(S^{-1}I)$.
:::

::: proof
Tamlık korunduğundan $S^{-1}N \to S^{-1}M$ birebirdir, dolayısıyla $S^{-1}N$, $S^{-1}M$'nin bir alt modülüdür. 1. madde, $(n + p)/s = n/s + p/s$ olduğundan ve bir $n/s + p/t$ toplamı $(tn + sp)/st$'ye eşit olduğundan sağlanır. 3. madde için $0 \to N \to M \to M/N \to 0$ tam dizisini yerelleştirin. 2. madde için, $0 \to N \cap P \to M \to M/N \oplus M/P$ dizisi tamdır. Yerelleştirme onu tam tutar ve 1. olgu gereğince sonlu direkt toplamlarla değişmelidir. 3. maddeyle birlikte bu, $S^{-1}(N \cap P)$'nin $S^{-1}M \to S^{-1}M/S^{-1}N \oplus S^{-1}M/S^{-1}P$'nin çekirdeği olduğunu söyler; bu çekirdek $S^{-1}N \cap S^{-1}P$'dir. 4. madde @exr:lclz-radical alıştırmasındadır.
:::

::: lean prop:lclz-operations
:::

Örneğin $I = 0$ ile 4. madde gereğince $\operatorname{nil}(S^{-1}A) = S^{-1}\operatorname{nil}(A)$'dır. Yerelleştirme sonsuz kesişimlerle değişmeli değildir. $\mathbb{Z}$ içinde bütün $p$ asalları için $(p)$ ideallerinin kesişimi $0$'dır, ama $S = \mathbb{Z} \setminus \{0\}$ olmak üzere $\mathbb{Q} = S^{-1}\mathbb{Z}$ içinde her $S^{-1}(p)$, $\mathbb{Q}$'dur.

::: example ex:lclz-axes (İki eksenin yerel halkaları)
$A = k[x, y]/(xy)$, yani iki eksenin halkası olsun. $y$-ekseni üzerinde orijinden uzak bir nokta olan $\mathfrak{p} = (x, y - 1)$'de $y \notin \mathfrak{p}$, $A_{\mathfrak{p}}$'nin tersinir bir elemanıdır. Dolayısıyla orada $x = xy/y = 0$'dır ve @eq:lclz-quotient gereğince
$$ A_{\mathfrak{p}} \cong k[x, y]_{(x, y - 1)}/(x) \cong k[y]_{(y - 1)} , $$
olur; bu, doğrunun $1$ noktasındaki yerel halkasıdır. Bir tamlık bölgesidir. $\mathfrak{m} = (x, y)$ orijininde $x$ de $y$ de sıfırdan farklı kalır, çünkü $A$'nın $x$'i sıfırlayan sıfırdan farklı her elemanı $(y) \subseteq \mathfrak{m}$'nin içindedir. $xy = 0$ olduğundan $A_{\mathfrak{m}}$ halkası bir tamlık bölgesi değildir. Yerelleştirme, iki dalın yalnızca orijinde buluştuğunu görür.
:::

Sonluluk koşulları da bir yerelleştirmeye geçer. $m_1, \dots, m_n$, $M$'yi üretiyorsa $m/s = (1/s)(m/1)$ olduğundan $m_1/1, \dots, m_n/1$, $S^{-1}M$'yi üretir.

::: proposition prop:lclz-noetherian (Noether halkalarının yerelleştirmeleri)
$A$ bir Noether halkası ise $S^{-1}A$ da bir Noether halkasıdır.
:::

::: proof
$J$, $S^{-1}A$'nın bir ideali olsun. $A$'nın $\iota^{-1}(J)$ idealinin $a_1, \dots, a_n$ üreteçleri vardır. @lem:lclz-ideals gereğince $J = S^{-1}(\iota^{-1}(J))$'dir, dolayısıyla $a_1/1, \dots, a_n/1$, $J$'yi üretir.
:::

::: lean prop:lclz-noetherian
:::

Dolayısıyla $k[x, y]_{(x, y)}$, $\mathbb{Z}_{(p)}$ ve bir $A$ Noether halkası için her $A_f$ birer Noether halkasıdır. Karşıtı doğru değildir: @exr:lclz-product-fields, asallardaki yerelleştirmelerinin her biri bir cisim olduğu hâlde Noether halkası olmayan bir halka verir.

::: check chk:lclz-modules
1. $(\mathbb{Z}/12)_{(2)}$'yi bir $\mathbb{Z}$-modül olarak ve $\mathbb{Q} \otimes_{\mathbb{Z}} \mathbb{Z}/12$'yi bulun.
2. $(k[x]/(x^2 - x))_{(x)}$'i @eq:lclz-quotient ile bulun.
3. $M = \mathbb{Z}$ içinde $N = (4)$ ve $P = (6)$ olsun. @prop:lclz-operations önermesinin 2. maddesini $(2)$ asalında kontrol edin.
:::
