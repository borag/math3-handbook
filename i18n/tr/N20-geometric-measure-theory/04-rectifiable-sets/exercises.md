---
title: Alıştırmalar
source: content/N20-geometric-measure-theory/04-rectifiable-sets/exercises.md
source_hash: "7323ce51"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Burada $1 \le m \le n$ ve $F$ dört köşeli Cantor kümesidir.

::: exercise exr:rcfb-union {level=1}
$m$-doğrultulabilir kümelerin sayılabilir bir birleşiminin $m$-doğrultulabilir olduğunu ve $m$-doğrultulabilir bir kümenin her ölçülebilir alt kümesinin $m$-doğrultulabilir olduğunu gösterin.
:::

::: exercise exr:rcfb-koch-length {level=1}
Koch eğrisinin $[0, 1]$ üzerindeki $k$'inci aşamasında, uzunluğu $3^{-k}$ olan $4^k$ doğru parçası vardır. Aşamanın uzunluğunun $100$'den büyük olduğu ilk $k$ kaçtır?
:::

::: exercise exr:rcfb-circle-tangent {level=1}
$E$ düzlemdeki birim çember olsun. Her $x \in E$ için $T_xE$'yi bulun. $x \notin E$ noktalarında ne olur?
:::

::: exercise exr:rcfb-countable {level=1}
$D \subset \mathbb{R}^n$ sayılabilir olsun. $D$'nin $1$-doğrultulabilir ve tamamen $1$-doğrultulamaz olduğunu gösterin. $D$'nin hangi noktalarda yaklaşık teğet doğrusu vardır?
:::

::: exercise exr:rcfb-product {level=2}
$E \subset \mathbb{R}^n$ kümesi $m$-doğrultulabilir olsun. $E \times [0, 1] \subset \mathbb{R}^{n+1}$ kümesinin $(m+1)$-doğrultulabilir olduğunu gösterin. Önce $\mathcal{H}^m(Z) = 0$ ise $\mathcal{H}^{m+1}(Z \times [0, 1]) = 0$ olduğunu gösterin.
:::

::: exercise exr:rcfb-image {level=2}
$E \subset \mathbb{R}^n$ kümesi $m$-doğrultulabilir ve $f \colon \mathbb{R}^n \to \mathbb{R}^N$ Lipschitz olsun; burada $N \ge m$. $f(E)$'nin $m$-doğrultulabilir olduğunu gösterin. Tamamen $m$-doğrultulamaz bir kümenin görüntüsü her zaman tamamen $m$-doğrultulamaz mıdır?
:::

::: exercise exr:rcfb-infinite {level=2}
$E = \mathbb{R} \times \mathbb{Q}$ olsun. $E$'nin $1$-doğrultulabilir olduğunu ve her yuvarda sonsuz uzunluğa sahip olduğunu gösterin. Her $x \in \mathbb{R}^2$ ve her $r > 0$ için @eq:rcfb-tangent içindeki integralin en az bir $\varphi \ge 0$ için sonsuz olduğunu gösterin.
:::

::: exercise exr:rcfb-bv {level=2}
$u \colon [a, b] \to \mathbb{R}$ fonksiyonunun toplam değişimi sonlu olsun ve $V$'ye eşit olsun (@def:bv-bounded-variation). Grafiği $G$'nin $1$-doğrultulabilir olduğunu ve $\mathcal{H}^1(G) \le b - a + V$ olduğunu gösterin. $s(x) = x + v(x)$ parametresini kullanın; burada $v(x)$, $u$'nun $[a, x]$ üzerindeki değişimidir.
:::

::: exercise exr:rcfb-touching {level=2}
$E$, $y = x^2$ ve $y = -x^2$ parabollerinin birleşimi olsun. @eq:rcfb-tangent içindeki limiti $0$ noktasında bulun. $E$'nin orada yaklaşık teğet doğrusu var mıdır? @cor:rcfb-locality ile karşılaştırın.
:::

::: exercise exr:rcfb-diagonal {level=2}
Birim karenin iki köşegeninden her birinin $F$ ile kesişiminin, boyutu $\frac12$ olan bir küme olduğunu gösterin.
:::

::: exercise exr:rcfb-arctan2 {level=2}
$h(x, y) = x + 2y$ olsun.

1. Her $F_k$ aşaması için $h(F_k) = [0, 3]$ olduğunu gösterin.
2. Öyle bir sayılabilir $N \subset [0, 3]$ kümesi olduğunu gösterin ki her $t \in [0, 3] \setminus N$, tek bir $z \in F$ için $h(z)$'ye eşit olsun.
3. $\mathcal{H}^1(A) > 0$ olan ve üzerinde $h$'nin tersi Lipschitz olan bir $A \subset F$ kümesi var mıdır?
:::

::: exercise exr:rcfb-circles {level=2}
$E \subset \mathbb{R}^2$, merkezi rasyonel ve yarıçapı rasyonel olan bütün çemberlerin birleşimi olsun. $E$'nin $1$-doğrultulabilir olduğunu ve her yuvarda sonsuz uzunluğa sahip olduğunu gösterin. Buna rağmen $y = x^2$ parabolünün $E$ ile kesişiminin sıfır ölçülü bir küme olduğunu gösterin.
:::

::: exercise exr:rcfb-projection-length {level=2 compute=true}
$F_6$'nın $(1, q)$ yönlerindeki izdüşümünün uzunluğunu $q = 1, \dots, 8$ için hesaplayın. $q = 2$ dışında, uzunluğun $1$'den $6$'ya kadar olan bütün aşamalarda aynı olduğu tek bir $q$ vardır. Onu bulun ve $F$'nin bu yöndeki izdüşümünün uzunluğunu bulun.
:::

::: exercise exr:rcfb-half {level=2}
@eq:rcfb-golab eşitsizliğini, sağ tarafında $2$ çarpanıyla, @thm:rcfb-continua ile Arzelà ve Ascoli teoreminden yola çıkarak ispatlayın. Yoğunlukları kullanmayın.
:::

::: exercise exr:rcfb-normal-cone {level=3}
1. Uzunluğu sonlu ve pozitif olan, aşağıdaki özelliğe sahip kompakt bir $1$-doğrultulabilir $E \subset \mathbb{R}^2$ kümesi bulun. Hemen her $x \in E$, bütün $\varepsilon > 0$ ve bütün $r > 0$ için öyle bir $y \in E \cap B(x, r)$, $y \ne x$ noktası vardır ki $T = T_xE$ alındığında $|P_T(y - x)| \le \varepsilon |P_{T^\perp}(y - x)|$ olur.
2. Uzunluğu sonlu ve pozitif olan bir kontinuumun bu özelliğe hiçbir zaman sahip olmadığını gösterin.
:::

::: exercise exr:rcfb-density-set {level=3}
$E$, düzlemde sonlu uzunluklu, $1$-doğrultulabilir kompakt bir küme olsun. $D(E)$ de $\Theta^1(\mathcal{H}^1 \llcorner E, x)$ yoğunluğunun var olmadığı ya da $1$ olmadığı bütün $x \in E$ noktalarının kümesi olsun. $D(E)$'nin sıfır ölçülü bir küme olduğunu gösterin. $D(E)$'nin sayılabilir olmadığı bir $E$ bulun. Bunun için $x \mapsto d(x, C)$ fonksiyonunun $[0, 1]$ üzerindeki grafiğini ele alın.
:::

::: exercise exr:rcfb-lean {level=3 lean=true}
Mathlib ile Lean'de, `f : X → Y` iki metrik uzay arasında `K` sabitiyle Lipschitz olsun ve `s`, `X`'in bir alt kümesi olsun. `f '' s` kümesinin Hausdorff ölçüsünün, `dimH s` değerinin üstündeki her `d` boyutunda `0` olduğunu ispatlayın. Sonra `dimH (f '' s) ≤ dimH s` eşitsizliğini, kütüphanenin bunu söyleyen teoremini kullanmadan ispatlayın.
:::

::: exercise exr:rcfb-inner {level=4 source=eilenbergharrold1943}
$E$ sonlu uzunluklu bir kontinuum olsun. $E$'deki $x \ne y$ için $d_E(x, y)$, @lem:rcfb-arcs içindeki en küçük $\ell$ sabiti olsun ve $d_E(x, x) = 0$ olsun.

1. $d_E$'nin $E$ üzerinde bir metrik olduğunu ve $|x - y| \le d_E(x, y)$ olduğunu gösterin.
2. $d_E(x_j, x) \to 0$ olmasının ancak ve ancak $|x_j - x| \to 0$ ise gerçekleştiğini gösterin; burada $x_j, x \in E$.
3. Herhangi iki $x \ne y$ noktasının, bütün $s, t$ için $d_E(\gamma(s), \gamma(t)) = |s - t| \, d_E(x, y)$ koşulunu sağlayan bir $\gamma \colon [0, 1] \to E$ eğrisiyle birleştirildiğini gösterin.
:::

## Konuşalım

1. Bir arkadaşınız şöyle diyor: “Sonlu uzunluklu bir küme, bazı noktaları eksik olan bir eğridir.” Bu bölümün hangi iki örneği buna cevap verir?
2. Düzlemdeki bir kümenin, sonlu sayıda pikselden oluşan bir fotoğrafını görüyorsunuz. Kümenin doğrultulabilir olup olmadığını söyleyebilir misiniz? Beta sayıları ne söyleyebilir?
3. Ölçeklerin noktaya bağlı olmasına neden izin verilmesi gerektiğini bu bölümün hangi ispatı en iyi gösterir?

Proje: bir kıyının ya da bir yaprağın dış çizgisini bir görüntüden nokta kümesi olarak alın. @sec:rcfb-computing kısmındaki düzey toplamlarını birkaç $k$ için hesaplayın ve bunları bir çemberin ve $F$'nin düzey toplamlarıyla karşılaştırın.
