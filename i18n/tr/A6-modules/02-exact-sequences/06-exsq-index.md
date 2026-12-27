---
title: Bir dönüşümün indeksi
source: content/A6-modules/02-exact-sequences/06-exsq-index.md
source_hash: "002b6c44"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Çekirdekleri ve koçekirdeklerini saymak

Sonlu boyutlu uzayların $f: V \to W$ doğrusal dönüşümü için $\dim \ker f - \dim \operatorname{coker} f = \dim V - \dim W$ olur (A2, @cor:quo-alternating-sum). Değişmeli grupların bir homomorfizması için boyutların anlamı yoktur. Ama çekirdeğin ve koçekirdeğin mertebeleri, sonlu olduklarında anlamlıdır ve bunların oranı sol tarafın yerini alır.

::: definition def:exsq-index (Dönüşümün indeksi)
$f: M \to N$, çekirdeği ve koçekirdeği sonlu olan bir modül homomorfizması olsun. $f$ için şu rasyonel sayıya **dönüşümün indeksi** (index of a map) denir:
$$ i(f) = \frac{|\operatorname{coker} f|}{|\ker f|}. $$ {#eq:exsq-index}
:::

::: lean def:exsq-index
:::

::: example ex:exsq-index-n (n ile çarpma)
$n \neq 0$ olsun ve $f: \mathbb{Z} \to \mathbb{Z}$, $f(x) = nx$ olsun. O zaman $\ker f = 0$ ve $\operatorname{coker} f = \mathbb{Z}/n$ olur, bu yüzden $i(f) = |n|$ bulunur. $\mathbb{Z}/6$ üzerinde 2 ile çarpmanın çekirdeği $\{0, 3\}$, görüntüsü $\{0, 2, 4\}$'tür. Bu yüzden koçekirdeği $\mathbb{Z}/2$ olur ve indeksi $2/2 = 1$ bulunur. @fig:exsq-index iki dönüşümü çiziyor.
:::

::: figure fig:exsq-index {fig=a6-exsq-index width=0.9}
Solda: $\mathbb{Z}$ üzerinde $3$ ile çarpma. Çekirdeği $0$, koçekirdeği $\mathbb{Z}/3$ olduğu için indeksi $3$'tür. Sağda: $\mathbb{Z}/6$ üzerinde $2$ ile çarpma. Çekirdeği $\{0, 3\}$, görüntüsü $\{0, 2, 4\}$ olduğu için koçekirdeği $\mathbb{Z}/2$ ve indeksi $1$'dir.
:::

## Bir tam dizi boyunca mertebeler

::: lemma lem:exsq-alternating-product (Mertebelerin dönüşümlü çarpımı) {lean="none: this library has only the case of a short exact sequence"}
$0 \to A_1 \to A_2 \to \cdots \to A_k \to 0$, sonlu modüllerin bir tam dizisi olsun. O zaman şu eşitlik geçerlidir:
$$ |A_1| \, |A_2|^{-1} \, |A_3| \cdots |A_k|^{(-1)^{k+1}} = 1. $$ {#eq:exsq-alternating-product}
:::

::: proof
$0 \to A \to B \to C \to 0$ kısa tam dizisinde $C$ modülü $B / A$ ile izomorftur. Bu yüzden Lagrange teoremi gereğince $|B| = |A| \, |C|$ olur ve iddia doğrudur. Daha uzun bir dizi için $K_j$, $A_{j-1} \to A_j$ dönüşümünün görüntüsü olsun. Bu, $A_j \to A_{j+1}$ dönüşümünün çekirdeğidir. Ayrıca $K_1 = 0$ ve $K_{k+1} = 0$ olsun. $0 \to K_j \to A_j \to K_{j+1} \to 0$ dizileri tamdır, bu yüzden $|A_j| = |K_j| \, |K_{j+1}|$ olur. Dönüşümlü çarpımda $2 \le j \le k$ için her $|K_j|$ bir kez $1$ üssüyle, bir kez $-1$ üssüyle görünür. Bu yüzden çarpım $|K_1|^{\pm 1} |K_{k+1}|^{\pm 1} = 1$ olur.
:::

Aynı ispat, mertebelerin çarpımları yerine boyutların toplamlarıyla, A2'deki @cor:quo-alternating-sum sonucunu verir.

## Bir bileşkenin indeksi

::: theorem thm:exsq-index-product (İndeks çarpımsaldır) {lean="none: the proof needs the six-term sequence of kernels and cokernels of a composite, a long argument that is not in Lean yet"}
$f: L \to M$ ve $g: M \to N$, çekirdekleri ve koçekirdekleri sonlu olan modül homomorfizmaları olsun. O zaman $gf$ dönüşümünün çekirdeği ve koçekirdeği sonludur ve $i(gf) = i(g) \, i(f)$ olur.
:::

::: proof
Yılan lemmasıyla şu tam diziyi kurarız:
$$ 0 \to \ker f \to \ker gf \to \ker g \to \operatorname{coker} f \to \operatorname{coker} gf \to \operatorname{coker} g \to 0 $$ {#eq:exsq-six-term}
$0 \to L \to L \oplus M \to M \to 0$ ve $0 \to M \to M \oplus N \to N \to 0$ satırlarını alın. İlk dönüşümler $x \mapsto (x, 0)$, ikinci dönüşümler $(x, y) \mapsto y$ olsun. Düşey dönüşümler solda $f$, sağda $g$, ortada ise şu dönüşümdür:
$$ \beta: L \oplus M \to M \oplus N, \qquad \beta(x, y) = (f(x) + y, \; g(y)). $$
İki kare de değişmelidir: $\beta(x, 0) = (f(x), 0)$ ve $\beta(x, y)$ değerinin ikinci koordinatı $g(y)$'dir. Satırlar tamdır, bu yüzden @thm:exsq-snake şu tam diziyi verir:
$$ 0 \to \ker f \to \ker \beta \to \ker g \to \operatorname{coker} f \to \operatorname{coker} \beta \to \operatorname{coker} g \to 0. $$
Soldaki $0$, $L \to L \oplus M$ birebir olduğu için, sağdaki $0$ ise $M \oplus N \to N$ örten olduğu için vardır.

Şimdi ortadaki terimleri belirleyelim. $\beta(x, y) = 0$ ise $y = -f(x)$ ve $g(f(x)) = 0$ olur. Bu yüzden $x \mapsto (x, -f(x))$ bir $\ker gf \to \ker \beta$ izomorfizmasıdır. Koçekirdek için $\psi: M \oplus N \to N$, $\psi(y, z) = z - g(y)$ olsun. Bu dönüşüm örtendir ve $\psi(\beta(x, y)) = g(y) - gf(x) - g(y) = -gf(x)$ olur. Bu yüzden $\psi$, $\operatorname{im} \beta$ modülünü $\operatorname{im} gf$ içine gönderir ve örten bir $\operatorname{coker} \beta \to \operatorname{coker} gf$ dönüşümü doğurur. Bu dönüşüm birebirdir: $z - g(y) = gf(x)$ ise $(y, z) = \beta(-x, y + f(x))$ olur. Böylece $\operatorname{coker} \beta \cong \operatorname{coker} gf$ olur ve @eq:exsq-six-term tamdır.

@eq:exsq-six-term içinde $\ker gf$ modülü, sonlu $\ker f$ ve $\ker g$ modüllerinin arasında yer alır, bu yüzden sonludur. $\operatorname{coker} gf$ de sonludur. @lem:exsq-alternating-product gereğince şu eşitlik geçerlidir:
$$ |\ker f| \, |\ker g| \, |\operatorname{coker} gf| = |\ker gf| \, |\operatorname{coker} f| \, |\operatorname{coker} g|. $$
İki tarafı $|\ker f| \, |\ker g| \, |\ker gf|$ ile bölün; $i(gf) = i(f) \, i(g)$ elde edilir.
:::

`examples/A6/exact` içindeki `TestIndex` testi teoremi bir bileşkede kontrol eder. İndeksi $2$ olan $h: \mathbb{Z}/2 \to \mathbb{Z}/4$, $h(x) = 2x$ dönüşümünü ve indeksi $1/2$ olan $g: \mathbb{Z}/4 \to \mathbb{Z}/2$ indirgemesini alın. O zaman $\mathbb{Z}/2$ üzerinde $gh = 0$ olur. Çekirdeğinin ve koçekirdeğinin mertebesi $2$'dir ve $i(gh) = 1 = 2 \cdot \tfrac12$ bulunur.

## Sonlu modüllerin dönüşümleri

::: proposition prop:exsq-index-endomorphism (Sonlu modüllerde indeks)
$f: M \to N$, sonlu modüllerin bir homomorfizması olsun. O zaman $i(f) = |N| / |M|$ olur. Özellikle sonlu bir modülün her endomorfizmasının indeksi $1$'dir.
:::

::: proof
$0 \to \ker f \to M \xrightarrow{f} N \to \operatorname{coker} f \to 0$ dizisi tamdır. @lem:exsq-alternating-product gereğince $|\ker f| \, |N| = |M| \, |\operatorname{coker} f|$ olur.
:::

::: lean prop:exsq-index-endomorphism
:::

Bu, $\dim \ker f - \dim \operatorname{coker} f = \dim V - \dim W$ eşitliğinin karşılığıdır. İndeks dönüşümü değil, yalnızca kaynağını ve hedefini görür. Sonsuz modüllerin dönüşümleri herhangi bir indekse sahip olabilir: $\mathbb{Z}$ üzerinde $n$ ile çarpmanın indeksi $|n|$'dir. $\det A \neq 0$ olan bir $A$ kare tam sayı matrisi için @exr:exsq-index-det, $\mathbb{Z}^n$ üzerinde $i(A) = |\det A|$ olduğunu gösterir. O zaman @thm:exsq-index-product bir kez daha $|\det AB| = |\det A| \, |\det B|$ eşitliğini verir.

::: check chk:exsq-index
1. $\mathbb{Z}/6$ üzerinde $4$ ile çarpmanın indeksini ve $\mathbb{Z}/3 \to \mathbb{Z}/6$, $x \mapsto 2x$ dönüşümünün indeksini bulun.
2. $f: \mathbb{Z}^2 \to \mathbb{Z}$, $f(x, y) = 2x + 4y$ dönüşümünün indeksini bulun. Tanımlı mıdır?
3. $f: \mathbb{Z} \to \mathbb{Z} \oplus \mathbb{Z}/2$, $f(x) = (3x, x \bmod 2)$ olsun. $\ker f$, $\operatorname{coker} f$ ve $i(f)$ değerlerini bulun.
:::
