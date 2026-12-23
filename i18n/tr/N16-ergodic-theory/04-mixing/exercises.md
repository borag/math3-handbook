---
title: "Alıştırmalar"
source: content/N16-ergodic-theory/04-mixing/exercises.md
source_hash: "8c73f662"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:wmx-doubling {level=1}
$T$ ikiye katlama dönüşümü, $A = [0, \frac12)$ ve her $n \ge 0$ için $m(A \cap T^{-n}A)$'yı hesaplayın.
:::

::: exercise exr:wmx-rotation-sets {level=1}
$\alpha$ irrasyonel olsun. $R_\alpha$'nın karıştırıcı olmadığını doğrudan gösteren iki $A, B$ kümesi söyleyin.
:::

::: exercise exr:wmx-order-four {level=1}
Satırları $(0, -1)$ ve $(1, 0)$ olan matrisin simit dönüşümü ergodik midir? Değilse değişmez bir fonksiyon bulun.
:::

::: exercise exr:wmx-three-states {level=1}
Ergodik olan ve karıştırıcı olmayan, üç durumlu bir Markov kaydırması bulun.
:::

::: exercise exr:wmx-factor {level=2}
Karıştırıcı bir sistemin bir çarpanının karıştırıcı olduğunu ispatlayın.
:::

::: exercise exr:wmx-power-mixing {level=2}
$T$ karıştırıcı olsun. Her $k \ge 1$ için $T^k$'nin karıştırıcı olduğunu ispatlayın.
:::

::: exercise exr:wmx-power-weak {level=2}
$k \ge 1$ olsun. $T$'nin ancak ve ancak $T^k$ zayıf karıştırıcı ise zayıf karıştırıcı olduğunu ispatlayın. Aynısı “ergodik” için de doğru mudur?
:::

::: exercise exr:wmx-dense-family {level=2}
@prop:wmx-dense-family önermesini ispatlayın.
:::

::: exercise exr:wmx-simple {level=2}
$T$ ergodik olsun. @prop:wmx-eigenvalue-group önermesinin 1. ve 2. maddelerini ispatlayın.
:::

::: exercise exr:wmx-rotation-test {level=3}
$T$ ergodik olsun. $T$'nin ancak ve ancak, çemberin her ergodik $S$ dönmesi için ve $q \ge 1$ olmak üzere $\{0, \dots, q - 1\}$ üzerindeki her $S : y \mapsto y + 1$ devirli sistemi için $T \times S$ ergodik ise zayıf karıştırıcı olduğunu ispatlayın.
:::

::: exercise exr:wmx-doubling-orders {level=3}
İkiye katlama dönüşümünün ve her Bernoulli kaydırmasının her $k \ge 2$ için $k$. mertebeden karıştırıcı olduğunu ispatlayın.
:::

::: exercise exr:wmx-blum-hanson {level=3 source=blumhanson1960}
$T$ karıştırıcı olsun, $n_1 < n_2 < \cdots$ negatif olmayan tam sayılar ve $f \in L^2$ olsun. $L^2$ içinde $\frac1N \sum_{i=1}^{N} f \circ T^{n_i} \to \int f \, d\mu$ olduğunu ispatlayın.
:::

::: exercise exr:wmx-isometry {level=3}
$T$, kompakt bir $X$ metrik uzayının bir izometrisi olsun. $\mu$ Borel olasılığı $T$ için ergodik olsun ve boş olmayan her açık kümede pozitif olsun. $X$ tek noktalı olmadıkça $T$'nin zayıf karıştırıcı olmadığını ispatlayın.
:::

::: exercise exr:wmx-chacon-measure {level=3}
1. @eq:wmx-heights içindeki $h_n$ formülünü ispatlayın ve Chacon dönüşümünün bütün ara katlarının birlikte ölçüsünün birinci kulenin ölçüsünün yarısı olduğunu ispatlayın.
2. Uzunluğu $1$ olan bir aralıkla başlayın, her adımda üç sütuna kesin ve $n = 0, 1, 2, \dots$ adımında ortadaki sütunun üstüne $s_n \ge 0$ ara kat koyun. Hangi diziler için bütün uzayın ölçüsü sonludur? Ara katların sayısı kulenin yüksekliği ise ne olur?
:::

::: exercise exr:wmx-halmos {level=4 source=halmos1944}
$G$, @sec:wmx-generic kısmındaki zayıf topolojiyle, $[0, 1)$'in $m$'yi koruyan tersinir dönüşümlerinin uzayı olsun.

1. Zayıf karıştırıcı dönüşümlerin, açık kümelerin sayılabilir bir kesişimi olduğunu ispatlayın.
2. Yoğun olduklarını ispatlayın. İpucu: bir dönüşüme dyadik aralıkların bir permütasyonuyla yaklaşın, permütasyonu tek bir döngü yapın ve sonra Chacon dönüşümünün bir Rokhlin kulesini kullanın.
:::

::: exercise exr:wmx-chacon-centralizer {level=4 source=deljunco1978}
$T$ Chacon dönüşümü olsun ve $S$, $[0, 1)$'in $m$'yi koruyan ve hemen her yerde $ST = TS$ olan bir dönüşümü olsun. Bir $k \in \mathbb{Z}$ için hemen her yerde $S = T^k$ olduğunu ispatlayın. İpucu: $x$, $n$ kulesinden üç kez geçsin; $Sx$'in bu zamanlarda okuduğu, $0$ ve $1$'lerden oluşan üç kelimeyi karşılaştırın.
:::

::: exercise exr:wmx-chacon-compute {level=2 compute=true}
Chacon dönüşümü ve $B = [0, \frac23)$ için $m(B \cap T^{-n}B)$'yi bütün $n \le 2000$ için kesin tam sayılarla hesaplayın. Yüksekliklerdeki değerleri @eq:wmx-peaks ile karşılaştırın. Kaç $n$ için $\frac49$'a uzaklık $\frac{1}{20}$'den büyüktür ve bu $n$'ler nerededir?
:::

::: exercise exr:wmx-lean {level=2 lean=true}
Şunu Mathlib ile Lean'de ispatlayın: $T$, $\mu$ olasılığını koruyorsa ve $T \times T$, $\mu \times \mu$ için ergodik ise $T$ ergodiktir.
:::

## Konuşalım

Bir film, bir makineyle karıştırılan bir fincandaki sütü gösteriyor. Bir saat sonra her yerde ince beyaz iplikler vardır ve mikroskop altında süt hâlâ kahveden ayrıdır. Bu, bu bölümün anlamında karıştırma mıdır? Kaşığın büyüklüğünün bununla ne ilgisi vardır?
