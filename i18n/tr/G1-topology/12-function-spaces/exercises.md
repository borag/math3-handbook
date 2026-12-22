---
title: Alıştırmalar
source: content/G1-topology/12-function-spaces/exercises.md
source_hash: "f2204014"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:fsp-neighbourhoods {level=1}
$C(\mathbb{R}, \mathbb{R})$ içinde $f = 0$ olsun. $f$'nin noktasal topolojide, kompakt yakınsama topolojisinde ve düzgün topolojide birer temel komşuluğunu yazın. Bu üçünden hangisi $g(x) = x^2/100$ dönüşümünü içerir?
:::

::: exercise exr:fsp-powers {level=1}
$[0, 1)$ üzerinde $f_n(x) = x^n$ olsun. $(f_n)$ dizisi, noktasal topolojiyle $C([0, 1), \mathbb{R})$ içinde yakınsar mı? Kompakt-açık topolojiyle? Düzgün metrikle?
:::

::: exercise exr:fsp-homotopy-plane {level=1}
$f, g \colon S^1 \to \mathbb{R}^2$ için $f(\cos s, \sin s) = (\cos s, \sin s)$ ve $g(\cos s, \sin s) = (2 + \cos s, \sin s)$ olsun. $f$'den $g$'ye bir homotopi yazın. Her $H_t$ dönüşümü birebir midir?
:::

::: exercise exr:fsp-pointwise-product {level=2}
@prop:fsp-pointwise-product önermesini ispatlayın.
:::

::: exercise exr:fsp-discrete {level=2}
$X$ ayrık bir uzay ve $Y$ bir uzay olsun. Her $X \to Y$ dönüşümünün sürekli olduğunu ve $C(X, Y) = Y^X$ üzerindeki kompakt-açık topolojinin çarpım topolojisi olduğunu gösterin.
:::

::: exercise exr:fsp-convex {level=2}
$C \subseteq \mathbb{R}^n$ dışbükey ve $X$ bir uzay olsun. $X \to C$ biçimindeki herhangi iki sürekli dönüşümün homotop olduğunu ve $X$ yerel kompakt Hausdorff uzayı olduğunda $C(X, C)$ uzayının yol bağlantılı olduğunu gösterin.
:::

::: exercise exr:fsp-lean {level=2 lean=true}
Lean'de Mathlib ile şunları ispatlayın: yerel kompakt bir $X$ uzayı için $C(X, Y) \times X \to Y$ değerlendirme dönüşümü süreklidir; sürekli bir $X \times Y \to Z$ dönüşümü sürekli bir $X \to C(Y, Z)$ dönüşümü verir; yerel kompakt bir $Y$ için bunun karşıtı da geçerlidir. İspatların kullandığı aksiyomları yazdırın.
:::

::: lean exr:fsp-lean
:::

::: exercise exr:fsp-closure-dense {level=3}
$C([0, 1], \mathbb{R})$ uzayının, noktasal topolojiyle $\mathbb{R}^{[0, 1]}$ içinde yoğun olduğunu gösterin.
:::

::: exercise exr:fsp-eval-rationals {level=3}
$C(\mathbb{Q}, \mathbb{R}) \times \mathbb{Q} \to \mathbb{R}$ değerlendirme dönüşümünün, kompakt-açık topoloji için $(0, 0)$ noktasında sürekli olmadığını gösterin. İpucu: $\mathbb{Q}$'nun kompakt bir alt kümesinin içi boştur.
:::

::: exercise exr:fsp-metric-r {level=3}
$f, g \in C(\mathbb{R}, \mathbb{R})$ için şu fonksiyonu tanımlayın:
$$ D(f, g) = \sum_{n \ge 1} 2^{-n} \min \Bigl( \sup_{|x| \le n} |f(x) - g(x)|, 1 \Bigr) . $$
$D$'nin, topolojisi kompakt-açık topoloji olan tam bir metrik olduğunu gösterin.
:::

::: exercise exr:fsp-regular {level=3}
$Y$ regüler bir uzay olsun. $C(X, Y)$ uzayının regüler bir uzay olduğunu gösterin. İpucu: önce $K$ kompakt ve $F$ kapalı iken $\{ f : f(K) \subseteq F \}$ kümesinin kapalı olduğunu gösterin.
:::

::: exercise exr:fsp-ascoli-sin {level=3}
$t \in \mathbb{R}$ için $f_t(x) = \sin(t x)$ olsun. $C(\mathbb{R}, \mathbb{R})$ içindeki $\{ f_t : t \in \mathbb{R} \}$ ailesinin kapanışının kompakt olmadığını ve $\{ f_t : |t| \le 1 \}$ ailesinin kompakt olduğunu gösterin.
:::

::: exercise exr:fsp-fox-paper {level=4 source=fox1945}
Fox'un 1945 tarihli makalesini okuyun. Dönüşümler uzayındaki bir topolojiden hangi özelliği istiyor ve bunu homotopiler için nasıl kullanıyor? Sonucunu @thm:fsp-exponential-law ile karşılaştırın.
:::

::: exercise exr:fsp-arens-paper {level=4 source=arens1946}
Arens'in 1946 tarihli makalesini okuyun. Yerel kompakt bir $X$ Hausdorff uzayı için kompakt-açık topolojinin, değerlendirmeyi sürekli kılan $C(X, Y)$ üzerindeki en kaba topoloji olduğunu, Arens'in ispatladığı gibi gösterin.
:::

::: exercise exr:fsp-ascoli-paper {level=4 source=ascoli1884}
Ascoli 1884'te, Arzelà ise 1895'te [@arzela1895] eğri aileleri hakkında yazdı. Ascoli'nin makalesinde sonradan eş süreklilik adını alan koşulu bulun ve onu bu bölümün sözleriyle ifade edin.
:::
