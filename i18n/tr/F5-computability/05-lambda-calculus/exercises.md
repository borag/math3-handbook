---
title: Alıştırmalar
source: content/F5-computability/05-lambda-calculus/exercises.md
source_hash: "761ae281"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lcalc-free {level=1}
$(\lambda x.\, x y)(\lambda y.\, y z)\, x$ teriminin serbest değişkenlerini verin. Ayrıca hiçbir değişkenin hem bağlı hem serbest olmadığı α-denk bir terim yazın.
:::

::: exercise exr:lcalc-first {level=1}
$(\lambda x y.\, x) a b$ ve $(\lambda x y.\, x)(\lambda z.\, z)\, a b$ terimlerini normal biçime indirgeyin ve adımları sayın.
:::

::: exercise exr:lcalc-add {level=2}
$\mathsf{add}\, c_2 c_3$ terimini normal sırayla $c_5$'e indirgeyin ve $6$ adımın her birini yazın.
:::

::: exercise exr:lcalc-and {level=2}
$\mathsf{true}$ ve $\mathsf{false}$ üzerinde $\mathsf{and}$, $\mathsf{or}$ ve $\mathsf{not}$ terimlerini verin ve doğruluk tablolarını kontrol edin.
:::

::: exercise exr:lcalc-strategies {level=2}
$D = \lambda x.\, x x x$ olsun. $(\lambda x.\, z)(D D)$ terimini normal sırayla ve uygulamalı sırayla indirgeyin. Terimin boyutuna ne olur?
:::

::: exercise exr:lcalc-exp-zero {level=2}
1. $\mathsf{exp}\, c_m c_0 \twoheadrightarrow_\beta \lambda x.\, x$ olduğunu ve bunun $c_1$'e β-eşit olmadığını gösterin.
2. $\lambda m n.\, n\, (\mathsf{mult}\, m)\, c_1$ teriminin her $n$ için $m^n$ değerini hesapladığını gösterin.
:::

::: exercise exr:lcalc-ackermann {level=3}
$T = \lambda f n.\, n f (f c_1)$ olsun, böylece $\mathsf{ack} = \lambda m.\, m T\, \mathsf{succ}$ olur.

1. @def:prec-ackermann içindeki $A$ fonksiyonu için $\mathsf{ack}\, c_m c_n =_\beta c_{A(m, n)}$ olduğunu gösterin.
2. Bölüm 3, $A$'nın ilkel özyinelemeli olmadığını ispatlar. Yineleme ile kurulan $\mathsf{ack}$ bununla neden çelişmez?
:::

::: exercise exr:lcalc-weak-cr {level=3}
1. $M \to_\beta N_1$ ve $M \to_\beta N_2$ ise $N_1$ ve $N_2$'nin ortak bir indirgenmişi olduğunu gösterin.
2. Madde 1'deki özelliğe sahip $a, b, c, d$ nesnelerini ve aralarındaki adımları öyle bulun ki $b$'nin iki farklı normal biçimi olsun. Bu, @thm:lcalc-church-rosser ile neden çelişmez?
:::

::: exercise exr:lcalc-eater {level=3}
$M N =_\beta M$ eşitliğini her $N$ terimi için sağlayan bir $M$ terimi bulun ve $M$'nin β-normal biçimi olmadığını ispatlayın.
:::

::: exercise exr:lcalc-bracket-beta {level=3}
Bir $M$ λ-teriminin kombinatörlere çevirisinin, @eq:lcalc-ski ile bir λ-terimi olarak okunduğunda $M$'ye β-eşit olduğunu gösterin.
:::

::: exercise exr:lcalc-undecidable {level=3}
Bölüm 6, bir $e$ yazmaç programı ve bir $x$ girdisi için $e$'nin $x$ üzerinde durup durmadığına karar veren hiçbir program olmadığını ispatlar. Buradan, kapalı bir λ-teriminin β-normal biçimi olup olmadığına karar veren hiçbir program olmadığı sonucunu çıkarın.
:::

::: exercise exr:lcalc-church1941 {level=4 source=church1941}
Church'ün 1941 tarihli kitabı λI-hesabında çalışır. Bu hesapta $\lambda x.\, M$ yalnızca $x$, $M$'de serbest olduğunda bir terimdir.

1. $M$ bir λI-terimi ve $M \to_\beta N$ ise $N$'nin $\operatorname{FV}(N) = \operatorname{FV}(M)$ olan bir λI-terimi olduğunu gösterin.
2. $c_0$, $c_1$, $\mathsf{succ}$, $\mathsf{add}$, $\mathsf{mult}$ ve $\mathsf{K}$ terimlerinden hangileri λI-terimidir? Church, sayıları neden $1$'den başlattı?
:::

::: exercise exr:lcalc-schonfinkel1924 {level=4 source=schonfinkel1924}
Schönfinkel'in makalesinde $\mathsf{S}$ ve $\mathsf{K}$ yanında, $\mathsf{B}\, f g x = f (g x)$ ve $\mathsf{C}\, f x y = f y x$ olan $\mathsf{B}$ ve $\mathsf{C}$ kombinatörleri de vardır. $\mathsf{B}$ ve $\mathsf{C}$'yi $\mathsf{S}$ ve $\mathsf{K}$ cinsinden yazın ve zayıf adımlarla kontrol edin.
:::

::: exercise exr:lcalc-compute {level=2 compute=true}
`examples` dizininde `go test ./F5/lambda` komutuyla çalışan `examples/F5/lambda` Go paketini ya da kendi programınızı kullanın.

1. $n \le 5$ için $\mathsf{fact}\, c_n$ terimini normal sırayla indirgeyin ve @fig:lcalc-factorial içindeki adımları kontrol edin.
2. $m, n \le 3$ için $\mathsf{ack}\, c_m c_n$ terimini indirgeyin ve $\mathsf{ack}\, c_3 c_3$ teriminin $c_{61}$'e $3\,795$ adımda ulaştığını kontrol edin.
3. $c_2$ terimini kombinatörlere çevirin, $f$ ve $x$'e uygulayın ve $f (f x)$'e kadar zayıf adımları sayın.
:::

::: exercise exr:lcalc-lean {level=2 lean=true}
Lean'de `Church α := (α → α) → α → α` ile iki Church sayısının çarpımını tanımlayın ve $2 \cdot 3 = 6$ eşitliğini `rfl` ile kontrol edin. `ℕ`'den `Church α`'ya giden `ofNat` dönüşümünü tanımlayın ve `Church.add (ofNat m) (ofNat n) = ofNat (m + n)` eşitliğini ispatlayın.
:::

::: lean exr:lcalc-lean
:::
