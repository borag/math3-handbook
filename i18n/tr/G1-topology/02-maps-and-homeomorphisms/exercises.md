---
title: Alıştırmalar
source: content/G1-topology/02-maps-and-homeomorphisms/exercises.md
source_hash: "40a8e6c9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tmap-finite-maps {level=1}
$X = \{ a, b, c \}$ kümesinin açık kümeleri $\varnothing$, $\{ a \}$, $\{ a, b \}$ ve $X$ olsun.

1. Şu $X \to X$ dönüşümlerinden hangilerinin sürekli olduğunu belirleyin: $f$, $a$ ile $b$'nin yerini değiştirir ve $c$'yi sabit tutar; $g$, $a, b, c$'yi sırasıyla $a, a, b$'ye gönderir; $h$, $a, b, c$'yi sırasıyla $a, c, c$'ye gönderir.
2. Tek $X \to X$ homeomorfizmasının birim dönüşüm olduğunu gösterin.
:::

::: exercise exr:tmap-intervals {level=1}
1. $a < b$ için $t \mapsto a + (b - a) t$ dönüşümünün $[0, 1]$ aralığından $[a, b]$ aralığı üzerine bir homeomorfizma olduğunu gösterin.
2. $t \mapsto t/(1 - t)$ dönüşümünün $[0, 1)$ aralığından $[0, \infty)$ aralığı üzerine bir homeomorfizma olduğunu gösterin.
:::

::: exercise exr:tmap-identity {level=1}
$\mathbb{R}$ üzerinde sonlu tümleyenler, sayılabilir tümleyenler, olağan ve ayrık topolojileri alın. Bunların hangi sıralı ikilileri için birim dönüşüm süreklidir? @ex:tmap-sierpinski örneğinden sonraki gözlemi kullanın.
:::

::: exercise exr:tmap-sierpinski {level=1}
$S$, @ex:tmap-sierpinski içindeki Sierpiński uzayı olsun. Bir $f \colon X \to S$ dönüşümünün, ancak ve ancak $f^{-1}(1)$ açık ise sürekli olduğunu gösterin. Buradan, $U \mapsto$ ($U$ üzerinde $1$, $U$ dışında $0$ olan dönüşüm) eşlemesinin $X$'in açık kümelerinden $X \to S$ sürekli dönüşümleri üzerine bir birebir örten dönüşüm olduğunu çıkarın.
:::

::: exercise exr:tmap-pasting-proof {level=2}
1. @thm:tmap-pasting sonucunu, $X$'in $A_1, \dots, A_k$ kapalı kümelerinden oluşan sonlu bir örtüsü için ispatlayın.
2. Sonucu, $X$'in $U_i$ açık kümelerinden oluşan herhangi bir örtüsü için ispatlayın. Açık kümeleri kullanın.
:::

::: exercise exr:tmap-graph-closed {level=2}
$Y$'nin herhangi iki farklı noktası ayrık açık kümeler içinde yer alıyorsa $Y$'ye Hausdorff deyin; Bölüm 5 bu uzayları inceler. $X \times Y$ üzerine, $U$ kümesi $X$'te açık ve $V$ kümesi $Y$'de açık olmak üzere $U \times V$ kümelerinin oluşturduğu tabanla topoloji verin.

1. $Y$ Hausdorff ve $f \colon X \to Y$ sürekli olsun. $\{ (x, f(x)) : x \in X \}$ grafiğinin $X \times Y$ içinde kapalı olduğunu gösterin.
2. $S$ Sierpiński uzayı olsun. $S$'nin birim dönüşümünün grafiğinin $S \times S$ içinde kapalı olmadığını gösterin.
:::

::: exercise exr:tmap-closure-image {level=2}
Bir $f \colon X \to Y$ dönüşümü için şunların denk olduğunu gösterin: $f$ süreklidir; her $A \subseteq X$ için $f(\overline{A}) \subseteq \overline{f(A)}$ olur; her $B \subseteq Y$ için $\overline{f^{-1}(B)} \subseteq f^{-1}(\overline{B})$ olur.
:::

::: exercise exr:tmap-open-closed-examples {level=2}
Her dönüşümün açık olup olmadığını ve kapalı olup olmadığını belirleyin.

1. $\mathbb{R}$'den $\mathbb{R}$'ye $x \mapsto x^2$ dönüşümü.
2. $\mathbb{R}$'den $S^1$ üzerine $x \mapsto (\cos x, \sin x)$ dönüşümü.
3. $\mathbb{R}^2$'den $\mathbb{R}$'ye $(x, y) \mapsto x + y$ dönüşümü.
:::

::: exercise exr:tmap-subbasis-order {level=2}
1. $f, g \colon X \to \mathbb{R}$ sürekli olsun. @prop:tmap-subbasis-test yardımıyla $\max(f, g)$ ve $\min(f, g)$ fonksiyonlarının sürekli olduğunu gösterin.
2. Her $\{ f > a \}$ kümesi açık ise $f \colon X \to \mathbb{R}$ fonksiyonuna alttan yarı sürekli deyin. Sürekli fonksiyonların herhangi bir ailesinin supremumunun, her noktada sonlu ise, alttan yarı sürekli olduğunu ve sürekli olmak zorunda olmadığını gösterin.
:::

::: exercise exr:tmap-lean {level=2 lean=true}
Mathlib'de `Continuous f`, topolojik uzaylar arasındaki bir `f : X → Y` dönüşümünün sürekli olduğunu söyler ve `IsClosed s`, `s` kümesinin kapalı olduğunu söyler. $f$'nin, ancak ve ancak her kapalı kümenin ters görüntüsü kapalı ise sürekli olduğunu ve iki sürekli dönüşümün bileşkesinin sürekli olduğunu Lean'de ispatlayın.
:::

::: lean exr:tmap-lean
:::

::: exercise exr:tmap-initial-proof {level=3}
1. @thm:tmap-initial-universal sonucunu ispatlayın.
2. $\mathcal{T}'$, $X$ üzerinde şu özelliği taşıyan bir topoloji olsun: her $Z$ uzayı için bir $g \colon Z \to (X, \mathcal{T}')$ dönüşümü ancak ve ancak her $f_i \circ g$ sürekli ise süreklidir. $\mathcal{T}'$ topolojisinin başlangıç topolojisi olduğunu gösterin. $X$'in birim dönüşümlerini kullanın.
:::

::: exercise exr:tmap-cofinite {level=3}
$\mathbb{R}_f$, sonlu tümleyenler topolojisiyle birlikte $\mathbb{R}$ olsun.

1. Bir $\mathbb{R}_f \to \mathbb{R}_f$ dönüşümünün, ancak ve ancak sabit ise ya da her $f^{-1}(y)$ lifi sonlu ise sürekli olduğunu gösterin. Buradan her polinom dönüşümünün sürekli olduğunu çıkarın.
2. $\mathbb{R}_f$'den olağan topolojisiyle $\mathbb{R}$'ye her sürekli dönüşümün sabit olduğunu gösterin.
:::

::: exercise exr:tmap-interval-not-homeomorphic {level=3}
$\mathbb{R}$'nin bir alt kümesinin, ancak ve ancak bir aralık ise bağlantılı olduğunu (@thm:mcon-intervals) ve bir homeomorfizmanın bağlantılı kümeleri koruduğunu kullanın.

1. $(0, 1)$ ile $[0, 1)$'in homeomorf olmadığını gösterin. Her birinden bir nokta çıkarın.
2. $[0, 1)$ ile $[0, 1]$'in homeomorf olmadığını gösterin.
3. $\mathbb{R}$ ile $\mathbb{R}^2$'nin homeomorf olmadığını gösterin.
:::

::: exercise exr:tmap-embedding-criterion {level=3}
$f \colon X \to Y$ birebir ve sürekli olsun.

1. $f$ açık ya da kapalı ise bir gömme olduğunu gösterin.
2. $r \colon Y \to X$, $r \circ f = \mathrm{id}_X$ koşulunu sağlayan sürekli bir dönüşüm olsun. $f$'nin bir gömme olduğunu ve genel olarak açık olmadığını gösterin.
:::

::: exercise exr:tmap-frechet {level=4 source=frechet1906}
Fréchet, tezinde bazı dizilerin limiti bulunan kümeleri inceledi. İki kural aldı: $x, x, \dots$ sabit dizisinin limiti $x$'tir ve limiti $x$ olan bir dizinin her alt dizisinin limiti $x$'tir. Bunlara (L) sınıfları dedi. Böyle bir sınıfın bir $A$ kümesine, kendi noktalarından oluşan bütün dizilerin limitlerini içeriyorsa kapalı deyin.

1. Kapalı kümelerin tümleyenlerinin bir topoloji oluşturduğunu gösterin.
2. Limitleri koruyan, iki (L) sınıfı arasındaki bir dönüşümün bu topolojiler için sürekli olduğunu gösterin.
3. $\mathbb{R}$ üzerinde sayılabilir tümleyenler topolojisinin limitlerini alın. Madde 1'deki topolojinin sayılabilir tümleyenler topolojisi değil, ayrık topoloji olduğunu gösterin.
:::
