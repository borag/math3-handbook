---
title: Değerlendirme ve üstel yasa
source: content/G1-topology/12-function-spaces/04-fsp-evaluation.md
source_hash: "838fad39"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dönüşüm uzayı, noktalarıyla hesap yapabildiğimizde işe yarar: bir dönüşümü bir noktaya uygularız ve iki değişkenli dönüşümlerle tek değişkenli dönüşüm aileleri arasında geçiş yaparız.

::: definition def:fsp-evaluation (Değerlendirme dönüşümü)
$X$ ve $Y$ birer uzay olsun. $\operatorname{ev}(f, x) = f(x)$ ile tanımlanan $\operatorname{ev} \colon C(X, Y) \times X \to Y$ dönüşümüne **değerlendirme dönüşümü** (evaluation map) denir.
:::

::: lean def:fsp-evaluation
:::

Sabit her $f$ için $x \mapsto f(x)$ dönüşümü süreklidir. Sabit her $x$ için de $f \mapsto f(x)$ dönüşümü süreklidir, çünkü $V(\{ x \}, U)$ açıktır. İki değişkende birden süreklilik, $X$ üzerinde bir koşul ister.

::: theorem thm:fsp-evaluation (Değerlendirme süreklidir)
$X$ yerel kompakt bir Hausdorff uzayıysa, her $Y$ uzayı için $\operatorname{ev} \colon C(X, Y) \times X \to Y$ süreklidir.
:::

::: proof
$(f, x) \in C(X, Y) \times X$ olsun ve $W$, $Y$ içinde $f(x) \in W$ olan bir açık küme olsun. $f^{-1}(W)$ kümesi açıktır ve $x$ noktasını içerir. @lem:cplt-lch-closures gereğince $x \in V$ olan öyle bir açık $V$ vardır ki $\overline{V}$ kompakttır ve $\overline{V} \subseteq f^{-1}(W)$ olur. O zaman $V(\overline{V}, W) \times V$, $(f, x)$ noktasının açık bir komşuluğudur. Bu komşulukta olan $(g, y)$ için $g(y) \in g(\overline{V}) \subseteq W$ olur. Yani $\operatorname{ev}$ bu komşuluğu $W$ içine gönderir.
:::

::: lean thm:fsp-evaluation
:::

Koşul önemlidir: $X = \mathbb{Q}$ ve $Y = \mathbb{R}$ için değerlendirme sürekli değildir (@exr:fsp-eval-rationals). $f \colon X \times Y \to Z$ iki değişkenli bir dönüşüm olsun. Her $x$ için $\hat{f}(x) \colon Y \to Z$, $y \mapsto f(x, y)$ dönüşümü olsun. Böylece $\hat{f}$, $X$ içindeki bir noktayı bir dönüşüme gönderir ve $\hat{f}(x)(y) = f(x, y)$ olur.

::: theorem thm:fsp-exponential-law (Üstel yasa)
$X$, $Y$ ve $Z$ birer uzay ve $f \colon X \times Y \to Z$ bir dönüşüm olsun.

1. $f$ sürekliyse her $\hat{f}(x)$ süreklidir ve $\hat{f} \colon X \to C(Y, Z)$ süreklidir.
2. $Y$ yerel kompakt bir Hausdorff uzayıysa ve $\hat{f} \colon X \to C(Y, Z)$ sürekliyse $f$ süreklidir.
:::

::: proof
1. $\hat{f}(x)$ dönüşümü, $f$ ile sürekli $y \mapsto (x, y)$ dönüşümünün bileşkesidir. $x \in X$ için $\hat{f}(x) \in V(K, U)$ olsun, yani $f(\{ x \} \times K) \subseteq U$ olsun. $f^{-1}(U)$ kümesi açıktır ve $\{ x \} \times K$ kümesini içerir. Tüp lemması (@thm:tcpt-tube) gereğince $x \in N$ olan öyle bir açık $N$ vardır ki $N \times K \subseteq f^{-1}(U)$ olur. O zaman $\hat{f}(N) \subseteq V(K, U)$ olur. Yani her alt taban kümesinin ters görüntüsü açıktır.
2. $f$ dönüşümü, $\hat{f} \times \mathrm{id}_Y \colon X \times Y \to C(Y, Z) \times Y$ ile $\operatorname{ev}$ dönüşümünün bileşkesidir ve $\operatorname{ev}$, @thm:fsp-evaluation gereğince süreklidir.
:::

::: lean thm:fsp-exponential-law
:::

Böylece yerel kompakt Hausdorff olan bir $Y$ için $f \mapsto \hat{f}$ dönüşümü, $C(X \times Y, Z)$ kümesinden $C(X, C(Y, Z))$ kümesi üzerine birebir örten bir dönüşümdür. Dönüşümler kümesi için $Z^Y$ yazarsak bu, sayıların kuvvetlerinde olduğu gibi $Z^{X \times Y} = (Z^Y)^X$ olur. Adın nedeni budur (@fig:fsp-curry). Bilgisayar bilimi, Haskell Curry'nin adıyla, $\hat{f}$ dönüşümüne $f$'nin *curry'lenmiş* biçimi der.

::: figure fig:fsp-curry {fig=g1-fsp-curry width=0.75}
Üstel yasa. İki değişkenli sürekli bir $f$ dönüşümü, dönüşümler uzayına giden sürekli $\hat{f}$ dönüşümünü verir. $f$ dönüşümü de $\hat{f}$ dönüşümünden değerlendirme yoluyla geri gelir: $f = \operatorname{ev} \circ (\hat{f} \times \mathrm{id}_Y)$. Geri dönüş yolu, yerel kompakt bir Hausdorff uzayı olan $Y$ ister.
:::

## Yol olarak homotopiler

$I = [0, 1]$ yazalım.

::: definition def:fsp-homotopy (Homotopi)
$f, g \colon X \to Y$ sürekli olsun. Her $x$ için $H(x, 0) = f(x)$ ve $H(x, 1) = g(x)$ olan sürekli bir $H \colon X \times I \to Y$ dönüşümüne $f$'den $g$'ye bir **homotopi** (homotopy) denir. $f$ dönüşümünden $g$ dönüşümüne bir homotopi varsa $f$ ve $g$ dönüşümlerine **homotop** (homotopic) denir.
:::

::: lean def:fsp-homotopy
:::

$H_t = H(\cdot, t)$ dönüşümleri, $t$ değeri $0$ ile $1$ arasında ilerledikçe $f$ dönüşümünü $g$ dönüşümüne dönüştürür (@fig:fsp-homotopy). Örneğin herhangi iki $f, g \colon X \to \mathbb{R}^n$ dönüşümü, $H(x, t) = (1 - t) f(x) + t g(x)$ homotopisiyle homotoptur.

::: figure fig:fsp-homotopy {fig=g1-fsp-homotopy width=0.9}
Düzlemdeki iki ilmek arasında, kare kare çizilmiş bir homotopi: $t = 0, 1/4, 1/2, 3/4, 1$ için $H_t \colon S^1 \to \mathbb{R}^2$ dönüşümleri. $f = H_0$ ilmeği bir çemberdir ve $g = H_1$ daha küçük bir elipstir. $t \mapsto H_t$ yolu $C(S^1, \mathbb{R}^2)$ uzayında ilerler.
:::

::: proposition prop:fsp-homotopy-paths (Homotopiler yollardır)
$X$ yerel kompakt bir Hausdorff uzayı ve $Y$ bir uzay olsun. $f, g \in C(X, Y)$ dönüşümleri, ancak ve ancak $C(X, Y)$ içinde $f$ ile $g$ dönüşümlerini birleştiren bir yol varsa homotoptur. Yani homotop dönüşümlerin sınıfları, $C(X, Y)$ uzayının yol bileşenleridir.
:::

::: proof
Çarpanların yerini değiştirin: $H \colon X \times I \to Y$ dönüşümü, $I \times X$ üzerinde $(t, x) \mapsto H(x, t)$ dönüşümüdür. @thm:fsp-exponential-law teoreminin 1. maddesi gereğince bir $H$ homotopisi, $C(X, Y)$ içinde $f$ dönüşümünden $g$ dönüşümüne giden sürekli $t \mapsto H_t$ yolunu verir. Tersine, $\gamma \colon I \to C(X, Y)$, $f$ dönüşümünden $g$ dönüşümüne bir yol olsun. Teoremin 2. maddesi gereğince, yerel kompakt çarpan olarak $X$ alındığında, $(t, x) \mapsto \gamma(t)(x)$ dönüşümü süreklidir ve $f$ dönüşümünden $g$ dönüşümüne bir homotopidir. Son cümle @def:tcon-path-component tanımından çıkar.
:::

::: lean prop:fsp-homotopy-paths
:::

İspatın ilk yarısı $X$ üzerinde hiçbir koşul istemez. Yerel kompakt Hausdorff olan bir $X$ için önerme, homotop olmanın bir denklik bağıntısı olduğunu bir kez daha gösterir, çünkü $\simeq$ bir denklik bağıntısıdır. Doğrudan bir ispat homotopileri yapıştırır ve her $X$ için çalışır. G5, ilmeklerin homotopi sınıflarını ve bunların oluşturduğu grubu inceler.

::: check chk:fsp-evaluation
1. $\mathbb{R} \times \mathbb{R}$ üzerinde $f(x, y) = x y$ için $\hat{f}(2)$ nedir?
2. $\mathbb{R}^2$ uzayının birim dönüşümünden sabit $0$ dönüşümüne bir homotopi verin.
3. $X = \mathbb{R}$ üzerinde $\gamma(t)(x) = t x$ olsun. $\gamma$, $C(\mathbb{R}, \mathbb{R})$ içinde bir yol mudur? Düzgün metrik için bir yol mudur?
:::
