---
title: "Kafes noktalarını saymak"
source: content/T2-algebraic-number-theory/10-dedekind-zeta/03-dzet-counting.md
source_hash: "cca6084d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Büyük bir cisimde bir kafesin kaç noktası bulunur? İlk tahmin, hacmin eş hacme bölünmüş hâlidir. @sec:geon-first-uses kısmında bu, bir noktanın var olduğunu gösterdi. Şimdi noktaların sayısına ve hata için bir sınıra ihtiyacımız vardır.

## Sınırı uysal olan cisimler

Hata sınırdan gelir, dolayısıyla sınır fazla vahşi olmamalıdır. $x \in \mathbb{R}^n$ için $\lVert x \rVert$ Öklid uzunluğu olsun.

::: definition def:dzet-lipschitz-boundary (Lipschitz sınır)
Sınırlı bir $D \subset \mathbb{R}^n$ kümesi için, görüntüleri birlikte $\partial D$ sınırını içeren sonlu sayıda $\varphi_1, \dots, \varphi_J \colon [0,1]^{n-1} \to \mathbb{R}^n$ dönüşümü varsa, $D$'nin sınırına **Lipschitz sınır** (Lipschitz boundary) denir. Dönüşümler Lipschitz dönüşümleri olmalıdır: öyle bir $L$ sabiti vardır ki bütün $j$'ler ve bütün $x, y$ için $\lVert \varphi_j(x) - \varphi_j(y) \rVert \leq L\lVert x - y \rVert$ olur.
:::

::: lean def:dzet-lipschitz-boundary
:::

$n = 1$ için $[0,1]^0$ küpü tek bir noktadır ve koşul, $\partial D$'nin sonlu olduğunu söyler. Bir diskin, $J = 1$ ve $\varphi_1(x) = (\cos 2\pi x, \sin 2\pi x)$ ile, bir Lipschitz sınırı vardır. Her kenar için bir dönüşümle, her çokgenin de vardır.

Böyle bir kümenin @sec:geon-minkowski kısmındaki anlamda bir hacmi vardır. Bunu görmek için $[0,1]^{n-1}$'i kenarı $1/k$ olan $k^{n-1}$ küpe bölün. $n \geq 2$ için küçük bir küpün görüntüsünün çapı en çok $L\sqrt{n-1}/k$'dir, dolayısıyla kenarı $2L\sqrt{n}/k$ olan bir küpün içindedir. Bu küplerin birlikte hacmi $Jk^{n-1}(2L\sqrt n/k)^n$'dir ve bu, $k \to \infty$ için $0$'a yakınsar. Demek ki $\partial D$'nin içeriği sıfırdır ve $D$ Jordan ölçülebilirdir (N2, @def:jordan-measurable). $n = 1$ için sınır sonludur ve aynısı geçerlidir.

## Sayım

$t > 0$ için $tD = \{ tx : x \in D \}$ olsun.

::: theorem thm:dzet-lattice-count (Büyük bir cisimdeki kafes noktaları) {lean="none: Mathlib has the limit, but not the error term"}
$D \subset \mathbb{R}^n$, Lipschitz sınırı olan sınırlı bir küme ve $\Lambda$, $\mathbb{R}^n$'de bir kafes olsun. O zaman bir $C$ sabiti vardır, öyle ki bütün $t \geq 1$ gerçek sayıları için şu geçerlidir:
$$ \left\lvert \#(\Lambda \cap tD) - \frac{v(D)}{\operatorname{covol}(\Lambda)}\,t^n \right\rvert \leq C\,t^{n-1} . $$
:::

::: proof
*Bir indirgeme.* Tersinir bir $B$ matrisiyle $\Lambda = B\mathbb{Z}^n$ olsun. $B^{-1}$ dönüşümü $\Lambda \cap tD$'yi $\mathbb{Z}^n \cap tB^{-1}D$'ye götürür. $B^{-1}D$ kümesinin, $B^{-1}\varphi_j$ dönüşümleriyle, bir Lipschitz sınırı vardır ve hacmi $v(D)/\lvert\det B\rvert = v(D)/\operatorname{covol}(\Lambda)$'dır. Demek ki $\Lambda = \mathbb{Z}^n$ olduğunu varsayabiliriz.

*Hücreler.* $z \in \mathbb{Z}^n$ için $W_z = z + [0,1)^n$ olsun. Bu hücreler ayrıktır ve $\mathbb{R}^n$'yi doldurur. $N_1$, $tD$'nin içindeki hücrelerin sayısı, $N_2$ ise $tD$ ile kesişen hücrelerin sayısı olsun. $tD$'nin içindeki bir hücrenin $z$ köşesi $tD$'dedir ve bir $z \in tD$ noktası, $tD$ ile kesişen bir hücrededir. Demek ki $tD$'deki kafes noktalarının sayısı $N_1$ ile $N_2$ arasındadır. $v(tD) = v(D)t^n$ hacmi de $N_1$ ile $N_2$ arasındadır. Dolayısıyla iki sayının farkı en çok $N_2 - N_1$'dir.

*Sınırdaki hücreler.* $N_2 - N_1$ sayısı, $tD$ ile kesişen ve $tD$'nin içinde kalmayan hücreleri sayar. Böyle bir hücrenin $tD$'de bir noktası ve dışarıda bir noktası vardır. Hücre dışbükey olduğundan bunların arasındaki doğru parçası hücrenin içindedir ve $tD$'nin sınırının bir noktasını içerir. Demek ki hücre $t\,\partial D$ ile ve bir $t\varphi_j$ dönüşümünün görüntüsüyle kesişir.

*Kaç hücre sınırla kesişir.* $k = \lfloor t \rfloor$ olsun, dolayısıyla $k \geq 1$ ve $t/k \leq 2$ olur. $[0,1]^{n-1}$'i kenarı $1/k$ olan $k^{n-1}$ küpe bölün. Küçük bir küpün $t\varphi_j$ altındaki görüntüsünün çapı en çok şudur:
$$ tL\,\frac{\sqrt{n-1}}{k} \leq 2L\sqrt{n-1} = \delta . $$
Çapı en çok $\delta$ olan bir kümede her koordinat, uzunluğu $\delta$ olan bir aralıkta değerler alır. Bu değerlerin tam kısımları en çok $\delta + 2$ farklı tam sayıdır. Demek ki küme en çok $(\delta + 2)^n$ hücreyle kesişir. Dolayısıyla
$$ N_2 - N_1 \leq J \cdot k^{n-1} \cdot (\delta + 2)^n \leq J(\delta + 2)^n\,t^{n-1} , $$
olur ve $C = J(\delta + 2)^n$, $t$'ye bağlı değildir.
:::

@fig:dzet-count ispatı gösterir. Teoremde $0$'ın konumu üzerine bir koşul yoktur ve $D$ dışbükey olmayabilir. Küçük $t$ için sınır geçersiz olabilir: $0 \in D$ ise her $t$ için $0 \in tD$'dir, ama $n \geq 2$ için sağ taraf $0$'a yakınsar.

::: figure fig:dzet-count {fig=t2-dzet-count width=0.6}
Merkezi $0$ olan bir elips ve $\mathbb{Z}^2$'nin onun içindeki noktaları. Boyalı hücreler eğriyle kesişir. Öteki bütün hücreler içeride ya da dışarıdadır ve hata yapmaz. Cisim $t$ katına büyüdüğünde boyalı hücrelerin sayısı $t$ gibi, alan ise $t^2$ gibi büyür.
:::

::: example ex:dzet-discs (Bir diskteki noktalar)
$D$ birim disk ve $\Lambda = \mathbb{Z}^2$ olsun. $x^2 + y^2 \leq t^2$ olan $(x, y)$ noktalarının sayısı ve $\pi t^2$ alanı şunlardır:

| $t$ | $5$ | $10$ | $20$ | $100$ |
| --- | --- | --- | --- | --- |
| nokta | $81$ | $317$ | $1257$ | $31\,417$ |
| $\pi t^2$ | $78.5\ldots$ | $314.1\ldots$ | $1256.6\ldots$ | $31\,415.9\ldots$ |

Farklar $Ct$ sınırından çok daha küçüktür. Ne kadar küçük olduklarının ispatlanabileceği ünlü bir açık sorudur: Gauss'un çember problemi. Bizim için $n - 1 < n$ üssü yeterlidir. @exr:dzet-disc disk için bir sabiti elle bulur.
:::

Sınır üzerine varsayım atılamaz. $[0,1]$'deki rasyonel sayıların $D$ kümesi sınırlıdır ve hacmi yoktur. Bir $t$ tam sayısı için $tD$'de $t + 1$ tam sayı vardır, ama irrasyonel $t$ için yalnızca $0$ tam sayısı vardır.

::: check chk:dzet-counting
1. Gerçek $t \geq 1$ için $[0, t]^2$ karesindeki $\mathbb{Z}^2$ noktalarını sayın ve @thm:dzet-lattice-count için bir $C$ sabiti bulun.
2. Teorem, $\Lambda = \{ (x, y) \in \mathbb{Z}^2 : x \equiv y \pmod 2 \}$ kafesinin yarıçapı $t$ olan diskteki noktaları için hangi ana terimi verir?
3. İspat $t \geq 1$ koşulunu nerede kullanır?
:::
