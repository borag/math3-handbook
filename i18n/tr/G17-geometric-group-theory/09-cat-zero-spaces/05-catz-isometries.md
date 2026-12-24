---
title: İzometriler
source: content/G17-geometric-group-theory/09-cat-zero-spaces/05-catz-isometries.md
source_hash: "512967b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemin bir ötelemesi bütün noktaları eşit uzaklık kadar hareket ettirir. Bir dönmenin bir sabit noktası vardır ve öbür noktalar bu noktadan ne kadar uzaktaysa o kadar çok hareket eder. $x \mapsto d(x, gx)$ fonksiyonu bu durumları birbirinden ayırır.

::: definition def:catz-translation-length (Öteleme uzunluğu)
$g$, bir $X$ metrik uzayının bir izometrisi olsun. $g$'nin **öteleme uzunluğu** (translation length) $\ell(g) = \inf_{x \in X} d(x, gx)$ sayısıdır ve $\operatorname{Min}(g)$, $d(x, gx) = \ell(g)$ koşulunu sağlayan bütün $x$ noktalarının kümesidir.
:::

$h$ başka bir izometri ise $d(hx, hgh^{-1}hx) = d(x, gx)$ olur. O hâlde şunlar geçerlidir:
$$ \ell(hgh^{-1}) = \ell(g) , \qquad \operatorname{Min}(hgh^{-1}) = h \operatorname{Min}(g) . $$ {#eq:catz-conjugate}
$h$, $g$ ile değişmeli ise $h$, $\operatorname{Min}(g)$ kümesini kendisine götürür. Bir CAT(0) uzayında $g$ jeodezikleri jeodeziklere götürür, bu yüzden @eq:catz-convex gereğince $x \mapsto d(x, gx)$ her jeodezik üzerinde dışbükeydir. Dolayısıyla $\operatorname{Min}(g)$ kapalı ve dışbükeydir.

::: definition def:catz-semisimple (Yarı basit izometri)
$\operatorname{Min}(g) \neq \emptyset$ ise $g$ izometrisine **yarı basit izometri** (semisimple isometry) denir. Bir sabit noktası varsa $g$ eliptiktir; yarı basitse ve $\ell(g) > 0$ ise hiperboliktir.
:::

::: example ex:catz-isometries (Üç izometri)
1. Düzlemin $g(x, y) = (x + 1, -y)$ kayan yansıması için, $d(p, gp) = \sqrt{1 + 4y^2}$ olur; burada $p = (x, y)$. O hâlde $\ell(g) = 1$ olur ve $\operatorname{Min}(g)$, $y = 0$ doğrusudur (@fig:catz-axis).
2. $g(z) = 2z$ dönüşümünü $\mathbb{H}^2$ üzerinde alalım. @eq:qiso-half-plane gereğince $\cosh d(z, 2z) = 1 + \frac{|z|^2}{4 (\operatorname{Im} z)^2}$ olur. Bu ifade en küçük değerini sanal eksen üzerinde alır ve bu değer $\frac54 = \cosh \log 2$ sayısıdır. O hâlde $\ell(g) = \log 2 = 0.693$ olur.
3. $g(z) = z + 1$ dönüşümü için $\mathbb{H}^2$ üzerinde $\cosh d(z, z + 1) = 1 + \frac{1}{2(\operatorname{Im} z)^2}$ olur. O hâlde $\ell(g) = 0$ olur, ama $g$'nin sabit noktası yoktur ve $g$ yarı basit değildir.
:::

::: figure fig:catz-axis {fig=g17-catz-axis width=1.0}
(a) $\ell(g) = 1$ olan bir kayan yansıma. $x$ noktası $1.887$ kadar hareket eder. $[x, gx]$ parçasının $m$ orta noktasından $gx$ üzerinden $gm$ noktasına giden yolun bir köşesi vardır, bu yüzden $m$ daha az hareket eder. (b) $z \mapsto 2z$ dönüşümü, $\mathbb{H}^2$ uzayında $i$ noktasını eksen boyunca $0.693$ kadar, $1 + i$ noktasını ise $0.962$ kadar hareket ettirir.
:::

$g$ bir doğruyu kendi boyunca pozitif bir uzaklık kadar hareket ettiriyorsa, yani $g c(t) = c(t + a)$ ise, bu doğru $g$'nin bir eksenidir.

::: proposition prop:catz-axis (Eksenler)
$g$, bir $X$ CAT(0) uzayının bir izometrisi olsun.

1. $g$ hiperbolik ise $\operatorname{Min}(g)$ kümesinin her noktası, bütün $t$ için $g c(t) = c(t + \ell(g))$ olan bir $c$ jeodezik doğrusu üzerindedir.
2. Bir $c$ jeodezik doğrusu bütün $t$ için $g c(t) = c(t + a)$ eşitliğini $a > 0$ ile sağlıyorsa, $g$ hiperboliktir, $\ell(g) = a$ olur ve $c$, $\operatorname{Min}(g)$ içindedir.
3. $g$ yarı basit ise, her $n \in \mathbb{Z}$ için $g^n$ yarı basittir ve $\ell(g^n) = |n|\,\ell(g)$ olur.
:::

::: proof
1. $x \in \operatorname{Min}(g)$ ve $\ell = \ell(g)$ olsun. $g^n[x, gx]$ jeodezikleri, $n \in \mathbb{Z}$ için, birbirine eklenerek $c(0) = x$ ve $gc(t) = c(t + \ell)$ olan bir $c \colon \mathbb{R} \to X$ yolu oluşturur. $m = c(\frac{\ell}{2})$, $[x, gx]$ parçasının orta noktası olsun. $c$'nin $m$'den $gx$ üzerinden $gm$'ye giden parçası, uzunluğu $\frac{\ell}{2}$ olan iki jeodezikten oluşur. $d(m, gm) \geq \ell$ olduğundan, üçgen eşitsizliği burada bir eşitliktir ve $c$'nin bu parçası bir jeodeziktir. O hâlde $c$, $\ell$ parametresinin yakınında uzaklıkları korur; $g$'nin kuvvetleriyle de $\ell$'nin bütün katlarının yakınında korur. Bunların arasında $c$, tanımı gereği bir jeodeziktir. O hâlde $c$ bir yerel jeodeziktir ve @prop:catz-geodesics gereğince bir jeodezik doğrudur.
2. $y \in X$ ve $n \geq 1$ olsun. O zaman şu geçerlidir:
$$ n\, d(y, gy) \geq d(y, g^n y) \geq d(c(0), g^n c(0)) - 2d(y, c(0)) = na - 2d(y, c(0)) . $$
$n$'ye bölelim ve $n \to \infty$ alalım. O hâlde $d(y, gy) \geq a$ olur ve $c$ üzerinde eşitlik vardır.
3. $g$'nin bir sabit noktası varsa, aynı nokta $g^n$'nin de sabit noktasıdır. $g$ hiperbolik olsun ve $c$, madde 1'deki doğru olsun. $n > 0$ için $g^n c(t) = c(t + n\ell)$ olur ve madde 2, $g^n$'ye uygulanır. $n < 0$ için $t \mapsto c(-t)$ doğrusunu kullanın. $n = 0$ durumu aşikârdır.
:::

::: lemma lem:catz-invariant (Değişmez alt kümeler)
$g$, bir $X$ CAT(0) uzayının bir izometrisi olsun ve $C \subseteq X$, $gC = C$ koşulunu sağlayan, dışbükey, tam ve boş olmayan bir küme olsun. $g$'nin $C$'ye kısıtlamasının öteleme uzunluğu $\ell(g)$'dir. $g$ yarı basit ise bu kısıtlama da yarı basittir.
:::

::: proof
$\pi$, $C$ üzerine izdüşüm olsun. $gC = C$ kümesinin $gx$'e en yakın noktası $g\pi(x)$'tir, bu yüzden $\pi(gx) = g\pi(x)$ olur. @prop:catz-projection gereğince $d(\pi(x), g\pi(x)) \leq d(x, gx)$ olur. O hâlde $C$ üzerindeki en büyük alt sınır $\ell(g)$'den büyük değildir ve $\pi$, $\operatorname{Min}(g)$ kümesini $\operatorname{Min}(g) \cap C$ kümesine götürür.
:::

::: proposition prop:catz-geometric (Geometrik bir etkide elemanlar)
Bir $G$ grubu bir $X$ CAT(0) uzayı üzerinde geometrik olarak etki etsin. O zaman her $g \in G$ yarı basittir. $g$'nin bir sabit noktası ancak ve ancak mertebesi sonlu ise vardır. O hâlde sonsuz mertebeli her $g$ elemanı için $\ell(g) > 0$ olur.
:::

::: proof
$X = \bigcup_{h \in G} hK$ olsun; burada $K$ kompakt bir kümedir. $d(x_n, gx_n) \to \ell(g)$ olacak şekilde $x_n$ noktalarını ve $y_n = h_n^{-1}x_n \in K$ olacak şekilde $h_n \in G$ elemanlarını seçelim. $g_n = h_n^{-1}gh_n$ için $d(y_n, g_n y_n) = d(x_n, gx_n)$ olur. O hâlde bütün $y_n$ ve bütün $g_n y_n$ noktalarını içeren bir $B$ yuvarı vardır ve $G$'nin yalnızca sonlu sayıda elemanı $g_n$'ler arasında yer alır. $g_n = g'$ sabit olacak ve $y_n$ bir $y \in K$ noktasına yakınsayacak şekilde bir alt diziye geçelim. O zaman @eq:catz-conjugate gereğince $d(y, g'y) = \ell(g) = \ell(g')$ olur, bu yüzden $g'$ yarı basittir. $g$, $g'$ ile eşlenik olduğundan o da yarı basittir.

$g$'nin mertebesi sonlu ise, $X$ tam olduğundan (@lem:catz-proper), @thm:catz-fixed-point gereğince $g$'nin bir sabit noktası vardır. Tersine $gx = x$ olsun. Bütün $g^n$ kuvvetleri $x$'i sabit tutar. Etki geometrik olduğundan bunlar sonlu sayıda elemandır. O hâlde $g$'nin mertebesi sonludur.
:::

::: check chk:catz-isometries
1. Düzlemin $0$ etrafında $90$ derecelik dönmesi için ve $E^3$ uzayının $g(x, y, z) = (-y, x, z + 1)$ vida hareketi için $\ell(g)$ ve $\operatorname{Min}(g)$'yi bulun.
2. $g(z, t) = (z + 1, t + 1)$ dönüşümünü $\mathbb{H}^2 \times \mathbb{R}$ üzerinde alalım. $g$ yarı basit midir?
:::
