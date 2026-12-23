---
title: "Alt uzaylar, bölüm uzayları ve dualler"
source: content/N7-functional-analysis/06-lp-duals-reflexivity/06-refl-properties.md
source_hash: "528b0d6e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yeni refleksif uzaylar eskilerinden elde edilir. Bu kısım, refleksifliğin kapalı alt uzaylara, izomorf uzaylara, duallere ve bölüm uzaylarına geçtiğini gösterir. Öteki yönde, $c_0$'ın ya da $\ell^1$'in bir kopyasını içeren bir uzay refleksif değildir.

::: theorem thm:refl-subspace (Kapalı alt uzaylar)
$X$ refleksif bir uzay ve $M$, $X$'in kapalı bir alt uzayı olsun. O zaman $M$ refleksiftir.
:::

::: lean thm:refl-subspace
:::

@exr:refl-subspace teoremi @thm:hahn-norming ile ispatlar.

## İzomorf uzaylar

::: proposition prop:refl-isomorphic (İzomorf uzaylar)
$X$ refleksif bir uzay ve $T \colon X \to Y$ normlu uzayların bir izomorfizması olsun (@def:bsp-isomorphism). O zaman $Y$ refleksiftir.
:::

::: proof
$J_X$ ve $J_Y$ kanonik gömmeler ve $\Psi \in Y^{**}$ olsun. $f \in X^*$ için $f \circ T^{-1}$ fonksiyoneli $Y$ üzerinde sınırlıdır. Demek ki $\Phi(f) = \Psi(f \circ T^{-1})$ bir $\Phi \in X^{**}$ tanımlar ve bir $x \in X$ için $\Phi = J_X x$ olur. $g \in Y^*$ için şunu elde ederiz:
$$ \Psi(g) = \Psi \big( (g \circ T) \circ T^{-1} \big) = \Phi(g \circ T) = g(T x) . $$
Demek ki $\Psi = J_Y (T x)$ olur.
:::

::: lean prop:refl-isomorphic
:::

Demek ki refleksiflik, denk bir norm seçimine bağlı değildir. $c_0$ ve $\ell^1$ uzayları hiçbir refleksif uzaya izomorf değildir ve hiçbir denk norm onları refleksif yapmaz. @exr:refl-strict-not-enough, $c_0$'a kesin dışbükey olan denk bir norm verir. Uzay yine refleksif değildir, dolayısıyla Milman-Pettis teoremi düzgün dışbükeyliği gerektirir.

@thm:refl-subspace ile birlikte, $c_0$'a ya da $\ell^1$'e izomorf kapalı bir alt uzayı olan bir Banach uzayı refleksif değildir. Örneğin $v_k$, $[0, 1]$ üzerinde $[\frac1{k+1}, \frac1k]$ aralığının orta noktasında $1$, bu aralığın dışında $0$ olan ve aralığın iki yarısında doğrusal olan sürekli fonksiyon olsun. $v_k$'lerin destekleri yalnızca, her $v_k$'nin $0$ olduğu uç noktalarda kesiştiğinden, $x \mapsto \sum_k x_k v_k$ dönüşümü $c_0$'dan $C[0, 1]$'e normu korur. Demek ki $C[0, 1]$, $c_0$'ın izometrik bir kopyasını içerir ve bu, $C[0, 1]$'in refleksif olmadığını yeniden ispatlar.

## Türevi $L^p$ içinde olan fonksiyonlar

Bu iki sonuç, $L^p$ uzayı olmayan refleksif uzaylar verir. Sıradaki örnekte @eq:refl-sobolev-iso, bir fonksiyonun ve türevinin normunu birlikte denetler.

::: example ex:refl-sobolev (Türevi $L^p$ içinde olan fonksiyonlar)
$1 \le p < \infty$ olsun ve $W^{1,p}$, $[0, 1]$ üzerinde $f' \in L^p[0, 1]$ olan mutlak sürekli $f$ fonksiyonlarının, $\lVert f \rVert_p + \lVert f' \rVert_p$ normuyla birlikte, uzayı olsun. $W^{1,p}$'nin $1 < p < \infty$ için refleksif olduğunu, $p = 1$ için ise olmadığını gösteriyoruz.

$T f$, $[0, 2]$ üzerinde, $[0, 1]$'de $f$ ve $(1, 2]$'de $f'(t - 1)$ olan fonksiyon olsun. O zaman $\lVert T f \rVert_p^p = \lVert f \rVert_p^p + \lVert f' \rVert_p^p$ olur. $a, b \ge 0$ için $a + b \le 2^{1 - 1/p} (a^p + b^p)^{1/p}$ olduğundan şu geçerlidir:
$$ 2^{1/p - 1} \big( \lVert f \rVert_p + \lVert f' \rVert_p \big) \le \lVert T f \rVert_p \le \lVert f \rVert_p + \lVert f' \rVert_p . $$ {#eq:refl-sobolev-iso}
Demek ki $T$, $W^{1,p}$'den $L^p[0, 2]$ içindeki görüntüsü üzerine bir izomorfizmadır.

Görüntü kapalıdır. $L^p[0, 2]$ içinde $T f_n \to h$ olsun ve $t \in [0, 1]$ için $g(t) = h(t + 1)$ olsun. O zaman $L^p[0, 1]$ içinde, dolayısıyla Hölder eşitsizliği gereğince $L^1[0, 1]$ içinde, $f_n \to h$ ve $f_n' \to g$ olur. @thm:ldiff-ftc gereğince $f_n(x) = f_n(0) + \int_0^x f_n'$'dür. $x \in [0, 1]$ üzerinden integral alırız ve $f_n(0)$ sayılarının bir $c$'ye yakınsadığını buluruz. Demek ki $f_n$, mutlak sürekli olan ve $f' = g$ eşitliğini sağlayan $f(x) = c + \int_0^x g$ fonksiyonuna düzgün yakınsar. Buradan hemen her yerde $h = T f$ çıkar.

$1 < p < \infty$ için $L^p[0, 2]$ uzayı refleksiftir (@prop:refl-ellp). @thm:refl-subspace gereğince $T$'nin görüntüsü refleksiftir ve @prop:refl-isomorphic gereğince $W^{1,p}$ de refleksiftir.

$p = 1$ için $(V g)(x) = \int_0^x g$ olsun. O zaman $V$, $L^1[0, 1]$'i $W^{1,1}$ içine gönderir; $(V g)' = g$ ve $\lVert V g \rVert_1 \le \lVert g \rVert_1$ olur. Demek ki $\lVert g \rVert_1 \le \lVert V g \rVert \le 2 \lVert g \rVert_1$'dir ve $V$'nin görüntüsü tamdır, dolayısıyla kapalıdır. $W^{1,1}$ refleksif olsaydı bu görüntü refleksif olurdu, $L^1[0, 1]$ de öyle olurdu; bu, @thm:refl-not-reflexive ile çelişir.
:::

## Dualler

::: theorem thm:refl-dual-reflexive (Bir uzay ve duali)
$X$ bir Banach uzayı olsun. O zaman $X$, ancak ve ancak $X^*$ refleksif ise refleksiftir.
:::

::: proof
$X$ refleksif ve $\xi \in X^{***}$ olsun. O zaman $f = \xi \circ J$, $X$ üzerinde sınırlı bir fonksiyoneldir. Her $\Phi \in X^{**}$ bir $x$ için $J x$'tir, dolayısıyla şu geçerlidir:
$$ \xi(\Phi) = \xi(J x) = f(x) = (J x)(f) = \Phi(f) . $$
Buradan $\xi$'nin, $X^*$'ın kanonik gömmesi altında $f$'nin görüntüsü olduğu çıkar ve $X^*$ refleksiftir.

Tersine, $X^*$ refleksif olsun ve $J(X) \ne X^{**}$ olduğunu varsayın. $X$ tam olduğundan $J(X)$ alt uzayı kapalıdır. @prop:hahn-distance gereğince, $J(X)$ üzerinde $\xi = 0$ ve $\xi \ne 0$ olan bir $\xi \in X^{***}$ vardır. $X^*$ refleksif olduğundan, bir $f \in X^*$ ve bütün $\Phi \in X^{**}$ için $\xi(\Phi) = \Phi(f)$ olur. Her $x \in X$ için $0 = \xi(J x) = f(x)$'tir. Demek ki $f = 0$ ve $\xi = 0$ olur; bu bir çelişkidir.
:::

::: lean thm:refl-dual-reflexive
:::

$\ell^1$'in duali $\ell^\infty$'dur ve $\ell^1$ refleksif değildir. Teorem ve @prop:refl-isomorphic gereğince $\ell^\infty$ refleksif değildir. Aynı biçimde, @thm:refl-l1-dual gereğince $L^1[0, 1]^*$'a izometrik olan $L^\infty[0, 1]$ refleksif değildir. Bu, girişteki uzayların listesini tamamlar. $\ell^\infty$ için ikinci bir ispat vardır: $c_0$'ı kapalı bir alt uzay olarak içerir.

## Bölüm uzayları

::: corollary cor:refl-quotient (Bölüm uzayları)
$X$ refleksif bir uzay ve $M$ kapalı bir alt uzay olsun. O zaman $X/M$ refleksiftir.
:::

::: proof
$\pi \colon X \to X/M$ bölüm dönüşümü olsun. $g \in (X/M)^*$ için $g \circ \pi$ fonksiyoneli $M^0$ sıfırlayanı içindedir ve $\lVert \pi x \rVert \le \lVert x \rVert$ olduğundan $\lVert g \circ \pi \rVert \le \lVert g \rVert$ olur. $\lVert \pi x \rVert < 1$ ise bir $m \in M$ için $\lVert x - m \rVert < 1$ ve $|g(\pi x)| = |(g \circ \pi)(x - m)| \le \lVert g \circ \pi \rVert$ olur. Demek ki $\lVert g \rVert = \lVert g \circ \pi \rVert$'dir. Her $f \in M^0$, $g(\pi x) = f(x)$ için $g \circ \pi$'dir ve $g$, aynı kestirim gereğince sınırlıdır. Demek ki $g \mapsto g \circ \pi$, $(X/M)^*$'dan $M^0$ üzerine bir izometrik izomorfizmadır.

$M^0$ sıfırlayanı, $X^*$'ın kapalı bir alt uzayıdır. $X^*$ duali @thm:refl-dual-reflexive gereğince refleksiftir, dolayısıyla $M^0$, @thm:refl-subspace gereğince refleksiftir. @prop:refl-isomorphic gereğince $(X/M)^*$ refleksiftir. $X/M$ uzayı tamdır (@thm:bsp-quotient-banach), dolayısıyla @thm:refl-dual-reflexive gereğince $X/M$ refleksiftir.
:::

::: lean cor:refl-quotient
:::

::: check chk:refl-properties
1. Yakınsak dizilerin $c$ uzayı refleksif midir? Kapalı bir alt uzay kullanın.
2. $X = \ell^2 \times \ell^1$, $\lVert x \rVert_2 + \lVert y \rVert_1$ normuyla verilsin. $X$ refleksif midir?
3. $X$ refleksif olsun ve $T \colon X \to Y$, bir $Y$ Banach uzayı üzerine sınırlı bir doğrusal dönüşüm olsun. $Y$'nin refleksif olduğunu gösterin. Sınırlı ters teoremini (@thm:omap-bounded-inverse) kullanın.
:::
