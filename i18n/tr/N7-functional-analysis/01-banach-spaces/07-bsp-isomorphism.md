---
title: İzomorfizmalar
source: content/N7-functional-analysis/01-banach-spaces/07-bsp-isomorphism.md
source_hash: "431b55c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki normlu uzay ne zaman aynıdır? İki doğal cevap vardır. Adlar doğrusal bir biçimde değiştirildikten sonra uzayların açık kümeleri ve yakınsak dizileri aynı olabilir ya da uzaklıkları da aynı olabilir.

::: definition def:bsp-isomorphism (Normlu uzayların izomorfizması)
Şu koşulu sağlayan $0 < a \le b$ sabitleri bulunan doğrusal ve bire bir örten bir $T \colon X \to Y$ dönüşümüne **normlu uzayların izomorfizması** (isomorphism of normed spaces) denir:
$$ a \lVert x \rVert \le \lVert T x \rVert \le b \lVert x \rVert \quad \text{şu elemanların her biri için: } x \in X . $$
Böyle bir $T$ varsa $X$ ve $Y$ izomorftur. $T$ normu koruyorsa, yani $\lVert T x \rVert = \lVert x \rVert$ ise, $T$ bir izometrik izomorfizmadır ve uzaylar izometriktir.
:::

@thm:nsp-bounded-continuous gereğince sağdaki eşitsizlik $T$'nin sürekli olduğunu, soldaki eşitsizlik ise $T^{-1}$'in $\lVert T^{-1} \rVert \le 1/a$ ile sürekli olduğunu söyler. Yani izomorfizma, iki yönde de sürekli olan doğrusal ve bire bir örten bir dönüşümdür. Sonlu boyutlu bir uzayda herhangi iki norm denktir (@prop:nsp-norms-equivalent), bu yüzden $n$ boyutlu iki normlu uzay arasındaki doğrusal ve bire bir örten her dönüşüm bir izomorfizmadır (@cor:nsp-finite-dim). İzomorfizma tamlığı, ayrılabilirliği ve bir Schauder tabanına sahip olma özelliğini korur. İzometrik izomorfizma birim yuvarın biçimini de korur, örneğin kesin dışbükeyliği.

## $c$ ve $c_0$ uzayları

::: proposition prop:bsp-c-c0 (Yakınsak diziler ve sıfır limitli diziler)
Yakınsak diziler uzayı $c$, $\lVert T \rVert \le 2$ ve $\lVert T^{-1} \rVert \le 2$ olan bir $T$ izomorfizması ile $c_0$'a izomorftur. İki uzay izometrik değildir.
:::

::: proof
Limiti $L$ olan $x \in c$ için $T x = (L, x_1 - L, x_2 - L, \ldots)$ olsun. Bu doğrusaldır ve $T x \in c_0$ olur. $|L| \le \lVert x \rVert_\infty$ olduğundan her terimin mutlak değeri en fazla $2 \lVert x \rVert_\infty$'dur. $y \in c_0$ için, terimleri $(S y)_n = y_{n+1} + y_1$ olan $S y$ dizisi $y_1$'e yakınsar ve $T S y = y$, $S T x = x$ olur. Ayrıca $\lVert S y \rVert_\infty \le 2 \lVert y \rVert_\infty$'dur. Böylece $T$, $T^{-1} = S$ olan bir izomorfizmadır.

Dışbükey bir $K$ kümesinin bir $u$ noktası, $K$'nin iki farklı noktasının orta noktası değilse $K$'nin bir uç noktasıdır. Bu noktaları Kısım 7.7 inceler. İzometrik bir izomorfizma birim yuvarı birim yuvara taşır ve orta noktaları korur, bu yüzden uç noktaları uç noktalara taşır. $\mathbf{1} = (1, 1, \ldots)$ noktası $c$'nin birim yuvarının bir uç noktasıdır. Gerçekten, $|y_n|, |z_n| \le 1$ olmak üzere $\mathbf{1} = \frac12 (y + z)$ ise her $n$ için $y_n = z_n = 1$ olur. $c_0$'ın birim yuvarının hiç uç noktası yoktur. Yuvardaki bir $x$ için $x_n \to 0$ olduğundan $|x_N| < \frac12$ olan bir $N$ vardır. O zaman $x \pm \frac12 e_N$, orta noktası $x$ olan yuvarın iki farklı noktasıdır.
:::

$T$'nin arkasındaki ayrışım $x = (x - L \mathbf{1}) + L \mathbf{1}$ yazılışıdır. Bu yazılış, @sec:bsp-quotient kısmındaki gibi, $c$'yi $c_0$ ile $\mathbf{1}$'den geçen doğrunun toplamı olarak yazar. Sonra $T$, $\mathbf{1}$ boyunca olan koordinatı sıfır limitli dizinin önüne koyar. @exr:bsp-c-c0-norms alıştırması $\lVert T \rVert = \lVert T^{-1} \rVert = 2$ olduğunu gösterir.

## Banach'ın sorusu

Banach kitabında, sonsuz boyutlu ayrılabilir Banach uzaylarından hangilerinin birbirine izomorf olduğunu sordu [@banach1932]. Şu sayı, izomorf iki uzayın izometrik olmaya ne kadar uzak olduğunu ölçer:
$$ d(X, Y) = \inf \{ \lVert T \rVert \, \lVert T^{-1} \rVert : T \colon X \to Y \text{ bir izomorfizma} \} $$
Bu sayıya bugün Banach-Mazur uzaklığı denir. @prop:bsp-c-c0 gereğince $d(c, c_0) \le 4$ olur ve @exr:bsp-c-c0-norms alıştırması, $c$'yi $c_0$'a taşıyan her $T$ izomorfizması için $\lVert T \rVert \, \lVert T^{-1} \rVert > 1$ olduğunu gösterir. Burada bu uzaklığın yalnızca adını veriyoruz.

::: check chk:bsp-isomorphism
1. @prop:bsp-c-c0 ispatındaki $T$ ile, $x_n = 1 + \frac1n$ olan $x$ dizisi için $T x$'i hesaplayın.
2. $(1, 0, 0, \ldots)$ noktasının $c$'nin birim yuvarının bir uç noktası olmadığını gösterin.
3. Tam olmayan bir normlu uzay neden hiçbir zaman bir Banach uzayına izomorf olamaz?
:::
