---
title: "Evrensel özellik"
source: content/A9-lie-algebras/10-enveloping-pbw/02-pbw-universal.md
source_hash: "1386bb9c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım

::: definition def:pbw-enveloping (Evrensel zarf cebiri)
$L$, $k$ üzerinde bir Lie cebiri ve $J$, $T(L)$'nin, $x, y \in L$ olmak üzere $x \otimes y - y \otimes x - [x, y]$ elemanlarının ürettiği iki yanlı ideali olsun. Şu cebire $L$'nin **evrensel zarf cebiri** (universal enveloping algebra) denir:
$$ U(L) = T(L)/J . $$
$\iota \colon L \to U(L)$ dönüşümü $x$'i $x$'in sınıfına gönderir.
:::

::: lean def:pbw-enveloping
:::

$\iota$ dönüşümü doğrusaldır ve $J$'nin seçimi gereğince
$$ \iota([x, y]) = \iota(x)\iota(y) - \iota(y)\iota(x) . $$ {#eq:pbw-iota}
Demek ki $\iota$, $L$'den, parantezi komütatör olan $U(L)$ Lie cebirine bir homomorfizmadır. $L$, $T(L)$'yi ürettiğinden $\iota(x)$ elemanları $U(L)$'yi bir cebir olarak üretir. $\iota$'nın birebir olduğunu henüz bilmiyoruz.

::: theorem thm:pbw-universal ($U(L)$'nin evrensel özelliği)
$A$ bir cebir ve $f \colon L \to A$, bütün $x, y \in L$ için $f([x, y]) = f(x)f(y) - f(y)f(x)$ olan bir doğrusal dönüşüm olsun. $F \circ \iota = f$ olan tek bir $F \colon U(L) \to A$ cebir homomorfizması vardır.
:::

::: proof
@thm:talg-universal gereğince $L$ üzerinde $f$ ile uyuşan bir $\tilde f \colon T(L) \to A$ cebir homomorfizması vardır. Bu, $x \otimes y - y \otimes x - [x, y]$'yi $f(x)f(y) - f(y)f(x) - f([x, y]) = 0$'a gönderir. $\tilde f$'nin çekirdeği iki yanlı bir idealdir, dolayısıyla $J$'yi içerir. Demek ki $\tilde f$, $F(\iota(x)) = f(x)$ olan bir $F \colon U(L) \to A$ homomorfizması verir. $\iota(x)$ elemanları $U(L)$'yi ürettiğinden böyle başka bir homomorfizma yoktur.
:::

::: lean thm:pbw-universal
:::

@fig:pbw-universal içindeki resim teoremin üçgenini gösterir. Her evrensel özellikte olduğu gibi, $(U(L), \iota)$ ikilisi tek bir izomorfizma farkıyla belirlenir.

::: figure fig:pbw-universal {fig=a9-pbw-universal width=0.8}
Evrensel özellik. Düz çizilen $f$ oku, Lie cebirlerinin, birleşmeli bir $A$ cebirine giden bir homomorfizmasıdır. Kesikli çizilen $F$ oku, üçgeni değişmeli yapan biricik cebir homomorfizmasıdır.
:::

Bir $\varphi \colon L \to M$ Lie cebiri homomorfizması bir $U(\varphi) \colon U(L) \to U(M)$ cebir homomorfizması verir: teoremi $\iota_M \circ \varphi$'ye uygulayın. Biriciklik gereğince $U(\psi \circ \varphi) = U(\psi) \circ U(\varphi)$'dir.

::: example ex:pbw-counit (Skalerler $U(L)$'nin içindedir)
$A = k$ ve $f = 0$ alın. Teorem, $\varepsilon(1) = 1$ ve $\varepsilon(\iota(x)) = 0$ olan bir $\varepsilon \colon U(L) \to k$ homomorfizması verir. Demek ki $U(L)$'de $1 \neq 0$'dır ve $k$, $1$'in katları olarak $U(L)$'nin içindedir. $U(L)$'nin her elemanı, bir skaler ile en az bir $\iota(x)$'in çarpımlarının bir bileşiminin toplamıdır. Demek ki $\varepsilon$'nun çekirdeği, $\iota(L)$'nin ürettiği idealdir.
:::

## Modüller

::: proposition prop:pbw-modules ($L$ üzerindeki ve $U(L)$ üzerindeki modüller)
$V$ bir vektör uzayı olsun.

1. $V$ üzerindeki her $L$-modül yapısı için $V$ üzerinde öyle tek bir sol $U(L)$-modül yapısı vardır ki bütün $x \in L$, $v \in V$ için $\iota(x)v = xv$ olur. $V$ üzerinde, $k$'nin skalerlerinin $V$ üzerinde etki ettikleri gibi etki ettiği her sol $U(L)$-modül yapısı bu yolla elde edilir.
2. $V$'nin $L$ üzerindeki ve $U(L)$ üzerindeki alt modülleri aynı alt uzaylardır. İki modül arasındaki bir doğrusal dönüşüm, ancak ve ancak $U(L)$ üzerinde bir homomorfizma ise $L$ üzerinde bir homomorfizmadır.
:::

::: proof
1. $V$ vektör uzayı üzerinde bir sol $U(L)$-modül yapısı (@def:lmod-left-module) bir $U(L) \to \operatorname{End}(V)$ cebir homomorfizmasıdır. Bir $L$-modül yapısı, @eq:pbw-rule kuralını sağlayan bir $\rho \colon L \to \operatorname{End}(V)$ doğrusal dönüşümüdür. $A = \operatorname{End}(V)$ ile @thm:pbw-universal gereğince, $\iota$ ile bileşke almak birincilerden ikincilere birebir örten bir dönüşümdür.
2. $\iota(x)$ elemanları $U(L)$'yi üretir. Demek ki bütün $x \in L$ için $xW \subseteq W$ olan bir $W$ alt uzayı, bütün $u \in U(L)$ için $uW \subseteq W$'yi sağlar. Aynı biçimde, bütün $x \in L$ için $T(xv) = xT(v)$ olan bir $T$ doğrusal dönüşümü, bütün $u \in U(L)$ için $T(uv) = uT(v)$'yi sağlar. Karşıtları $u = \iota(x)$ ile çıkar.
:::

::: lean prop:pbw-modules
:::

Demek ki $L$ üzerindeki modüllerin teorisi, halkalar üzerindeki modüllerin teorisinin bir parçasıdır. Özel olarak $U(L)$'nin kendisi, $x$'in $\iota(x)$ ile soldan çarpmayla etki ettiği bir $L$ modülüdür. Bir $V$ modülündeki $v$ için $u \mapsto uv$ dönüşümü bir $U(L) \to V$ homomorfizmasıdır. $V$ indirgenemezse ve $v \neq 0$ ise bu dönüşüm örtendir. Demek ki $L$'nin her indirgenemez modülü, bir $I$ sol idealine göre $U(L)/I$ bölüm modülüdür. Bölüm 11 bu gözlemden başlar.

## Çarpımlar ve işaret değişikliği

İki Lie cebirinin $L \times M$ çarpımının parantezi $[(x, y), (x', y')] = ([x, x'], [y, y'])$'dür. İki cebirin $A \otimes B$ tensör çarpımının çarpımı $(a \otimes b)(a' \otimes b') = aa' \otimes bb'$'dür (@thm:tnsm-algebra).

::: proposition prop:pbw-products (Çarpımlar ve ters otomorfizma) {lean="none: needs the antiautomorphism of the enveloping algebra, which Mathlib does not have"}
1. $\iota(x, y) \mapsto \iota(x) \otimes 1 + 1 \otimes \iota(y)$ olan bir $U(L \times M) \cong U(L) \otimes U(M)$ cebir izomorfizması vardır.
2. $S(1) = 1$, $S(\iota(x)) = -\iota(x)$ ve $S(uv) = S(v)S(u)$ olan, doğrusal ve birebir örten tek bir $S \colon U(L) \to U(L)$ dönüşümü vardır. Bu dönüşüm $S \circ S = \mathrm{id}$'yi sağlar.
:::

::: proof
1. $f(x, y) = \iota(x) \otimes 1 + 1 \otimes \iota(y)$ koyalım. $a \otimes 1$ ve $1 \otimes b$ elemanları birbiriyle değişmelidir, dolayısıyla
$$ [f(x, y), f(x', y')] = [\iota(x), \iota(x')] \otimes 1 + 1 \otimes [\iota(y), \iota(y')] = f([x, x'], [y, y']) . $$
Demek ki $f$ bir $F \colon U(L \times M) \to U(L) \otimes U(M)$ homomorfizması verir. Öteki yönde, $L$ ve $M$'nin $L \times M$'ye içermeleri $\alpha \colon U(L) \to U(L \times M)$ ve $\beta \colon U(M) \to U(L \times M)$ homomorfizmalarını verir. $[(x, 0), (0, y)] = 0$ olduğundan $\alpha(\iota(x))$ ve $\beta(\iota(y))$ elemanları birbiriyle değişmelidir. Demek ki $\alpha$ ve $\beta$'nın görüntüleri birbiriyle değişmelidir ve $G(u \otimes v) = \alpha(u)\beta(v)$ bir cebir homomorfizmasıdır. $G \circ F$ ve $F \circ G$ bileşkeleri $\iota(x, y)$, $\iota(x) \otimes 1$ ve $1 \otimes \iota(y)$ üreteçlerini sabit bırakır. Demek ki birim dönüşümdürler.
2. $U(L)^{\mathrm{op}}$, çarpımı $u * v = vu$ olan aynı vektör uzayı olsun. $s(x) = -\iota(x)$ dönüşümü şunu sağlar:
$$ s(x) * s(y) - s(y) * s(x) = \iota(y)\iota(x) - \iota(x)\iota(y) = -\iota([x, y]) = s([x, y]) . $$
@thm:pbw-universal gereğince bu, tek bir $S \colon U(L) \to U(L)^{\mathrm{op}}$ homomorfizmasına genişler. Bu, $S(uv) = S(v)S(u)$ demektir. $S \circ S$ dönüşümü, her $\iota(x)$'i sabit bırakan bir $U(L) \to U(L)$ homomorfizmasıdır, dolayısıyla birim dönüşümdür.
:::

$S$ gibi çarpımları ters çeviren, doğrusal ve birebir örten bir dönüşüm bir ters otomorfizmadır. Örneğin $S(\iota(x)\iota(y)\iota(z)) = -\iota(z)\iota(y)\iota(x)$'tir. İki madde de @prop:lalg-new-modules önermesindeki yapıları açıklar. Bir modülün $V^*$ duali üzerinde $u \in U(L)$, $(u\varphi)(v) = \varphi(S(u)v)$ ile etki eder. $V \otimes W$ tensör çarpımı $U(L) \otimes U(L)$ üzerinde bir modüldür ve $L \to L \times L$, $x \mapsto (x, x)$ homomorfizması onu $L$ üzerinde bir modül yapar (@exr:pbw-products).

::: check chk:pbw-universal
1. $L$ bir Lie cebiri ve $F \colon U(L) \to k$ bir cebir homomorfizması olsun. $F \circ \iota$'nın $[L, L]$ üzerinde $0$ olduğunu gösterin.
2. $e, h, f$, $\mathfrak{sl}_2$'nin tabanı olsun. $\mathbb{C}$ üzerinde $U(\mathfrak{sl}_2)$'de $S(ef)$'yi ve $S(ef + fe + \tfrac12 h^2)$'yi hesaplayın; burada $e$, $\iota(e)$ yerine yazılmıştır.
3. $V$, üzerinde $L$'nin $0$ ile etki ettiği bir modül olsun. $u \in U(L)$ nasıl etki eder?
:::
