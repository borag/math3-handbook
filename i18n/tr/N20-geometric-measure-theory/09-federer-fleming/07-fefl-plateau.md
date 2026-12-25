---
title: Plateau problemi
source: content/N20-geometric-measure-theory/09-federer-fleming/07-fefl-plateau.md
source_hash: "ee0179bd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Plateau, tel çerçevelerdeki sabun zarlarını inceledi [@plateau1873]. Sorusunun matematiksel bir biçimi, verilen bir sınıra sahip en küçük alanlı bir yüzey ister. Akımlar için cevap artık kısadır.

::: definition def:fefl-minimizing (Kütleyi en küçükleyen akım)
$T$, boyutu $m \ge 1$ olan kompakt destekli bir integral akım olsun. Kompakt destekli ve $\partial T' = \partial T$ koşulunu sağlayan her $T'$ integral akımı için $\mathbf{M}(T) \le \mathbf{M}(T')$ ise $T$'ye **kütleyi en küçükleyen akım** (mass-minimizing current) denir.
:::

::: theorem thm:fefl-plateau (En küçük kütleli integral akımlar) {lean="none: Mathlib has no currents"}
$1 \le m \le n$ olsun ve $S$, $\mathbb{R}^n$ üzerinde boyutu $m - 1$ olan, kompakt destekli ve $\partial S = 0$ koşulunu sağlayan bir integral akım olsun. $m = 1$ için bunun yerine $S(1) = 0$ olduğunu varsayalım. O zaman $\partial T = S$ olacak şekilde kütleyi en küçükleyen bir $T$ akımı vardır. Bu akımın desteği $\operatorname{supp} S$'nin dışbükey örtüsü içindedir.
:::

::: proof
$S = 0$ için $T = 0$ alın. $S \ne 0$ olsun, $C$, $\operatorname{supp} S$'nin dışbükey örtüsü olsun (bu küme kompakttır) ve $a \in C$ olsun. Dolguların kümesi boş değildir: $m \ge 2$ için bu küme, @cor:curr-integral-cone gereğince $C_a(S)$ konisini içerir. $m = 1$ ve $S = \sum_i z_i [\![p_i]\!]$ için $\sum_i z_i [\![a, p_i]\!]$ akımını içerir, çünkü $\sum_i z_i = S(1) = 0$ olur.

$\mu$, kompakt destekli integral dolguların kütlelerinin en büyük alt sınırı olsun ve $T_j$, $\mathbf{M}(T_j) \to \mu$ koşulunu sağlayan dolgular olsun. $p \colon \mathbb{R}^n \to C$ en yakın nokta dönüşümü olsun. Bu dönüşümün Lipschitz sabiti $1$'dir ve dönüşüm $\operatorname{supp} S$'yi noktası noktasına sabit bırakır. @prop:curr-rectifiable-image ve @prop:curr-lipschitz-image gereğince $p_\# T_j$ görüntüsü integraldir, sınırı $S$'dir, desteği $C$ içindedir ve kütlesi en çok $T_j$'nin kütlesi kadardır. Bu yüzden $\operatorname{supp} T_j \subset C$ olduğunu varsayabiliriz.

Şimdi $T_j$ akımları aynı yuvarın içindedir ve $\mathbf{M}(T_j) + \mathbf{M}(\partial T_j)$ sınırlıdır, çünkü $\partial T_j = S$ olur. @thm:fefl-compactness gereğince bir alt dizi, $\mathbf{M}(T) \le \mu$ koşulunu sağlayan bir $T$ integral akımına yakınsar. $T$'nin desteği $C$ içindedir ve $\partial T = \lim \partial T_j = S$ olur. Demek ki $\mathbf{M}(T) = \mu$.
:::

$m = n$ durumunda dolgu @cor:curr-constancy gereğince biriciktir ve en küçüklenecek bir şey yoktur. Gerçekte kütleyi en küçükleyen *her* akımın desteği dışbükey örtünün içindedir (@exr:fefl-hull). Düz uzaklık, limitlerin bu özelliği koruduğunu da gösterir.

::: corollary cor:fefl-limits (Kütleyi en küçükleyen akımların limitleri) {lean="none: Mathlib has no currents"}
$m \ge 1$ olmak üzere $T_j \in \mathcal{I}_m(B, K)$ akımları kütleyi en küçüklesin ve zayıf anlamda $T_j \to T$ olsun. O zaman $T$ kütleyi en küçükler ve $\mathbf{M}(T_j) \to \mathbf{M}(T)$ olur.
:::

::: proof
@thm:fefl-closure ve @cor:fefl-weak-flat gereğince $T$ integraldir ve integral akımlarla $T_j - T = A_j + \partial B_j$ yazılır, burada $\mathbf{M}(A_j) \to 0$ olur. $X$, kompakt destekli ve $\partial X = \partial T$ koşulunu sağlayan bir integral akım olsun. O zaman $\partial (X + A_j) = \partial T_j$ olur. Bu yüzden $\mathbf{M}(T_j) \le \mathbf{M}(X) + \mathbf{M}(A_j)$ olur ve @eq:curr-lsc şunu verir:
$$ \mathbf{M}(T) \le \liminf_j \mathbf{M}(T_j) \le \limsup_j \mathbf{M}(T_j) \le \mathbf{M}(X) . $$
Demek ki $T$ kütleyi en küçükler. $X = T$ için dört sayının hepsi eşittir.
:::

## İki örnek

::: example ex:fefl-circles (İki çember)
$x_3 = 0$ ve $x_3 = h$ düzlemlerindeki birim çemberleri zıt yönlendirmelerle alın. @fig:fefl-annulus içindeki gibi üç dolgu yarışır. Çemberlerin arasındaki silindirin alanı $2\pi h$'dir. İki düz diskin alanı $2\pi \approx 6.2832$'dir. Üçüncüsü bir katenoittir ve orta düzlemin üzerindeki $z$ yüksekliğinde yarıçapı $r(z) = c \cosh \frac zc$ olur. Bunun için $c \cosh \frac{h}{2c} = 1$ koşulunu sağlayan bir $c$ sayısı gerekir ve katenoidin alanı şudur:
$$ 2\pi \int_{-h/2}^{h/2} r \, \sqrt{1 + r'^2} \, dz = 2\pi c \int_{-h/2}^{h/2} \cosh^2 \frac zc \, dz = \pi \Big( c^2 \sinh \frac hc + c h \Big) . $$ {#eq:fefl-catenoid}
$h = 1$ için büyük olan çözüm $c = 0.8483$'tür ve alan $5.992$'dir. Bu, disklerin alanından küçüktür. $h = 1.2$ için $c = 0.7451$ olur ve $7.000$ olan alan daha büyüktür. Demek ki üçünün en iyisi, bu iki uzaklık arasında biçim değiştirir. @exr:fefl-catenoid bunun yerini bulur.

Şimdi iki çembere de *aynı* yönlendirmeyi verin, öyle ki $S(x_1 \, dx^2) = 2\pi$ olsun. O zaman her dolgu için $T(dx^1 \wedge dx^2) = 2\pi$, dolayısıyla $\mathbf{M}(T) \ge 2\pi$ olur ve iki disk her $h > 0$ için kütleyi en küçükler. Silindir bir dolgu değildir. $h \to 0$ iken diskler, katlılığı $2$ olan tek bir diske yaklaşır.
:::

::: figure fig:fefl-annulus {fig=n20-fefl-annulus width=0.95}
(a) Yandan görülen iki çember, aralarındaki katenoit ve iki düz disk. (b) Üç dolgunun alanları, $h$ uzaklığına karşı. Katenoidin eğrisi, artık hiçbir katenoidin sığmadığı yerde biter.
:::

::: example ex:fefl-square (İki doğru parçası çifti)
$S = [\![(1, 0)]\!] + [\![(0, 1)]\!] - [\![(0, 0)]\!] - [\![(1, 1)]\!]$, birim karenin almaşık işaretli dört köşesi olsun. İki yatay kenar $S$'yi doldurur, iki düşey kenar da doldurur (@fig:fefl-square). Her ikisinin de kütlesi $2$'dir. Hiçbir dolgunun kütlesi daha küçük değildir. Bunu görmek için $u(x)$, $x$'in $\{(0, 0), (1, 1)\}$ kümesine uzaklığı olsun. Bu fonksiyonun Lipschitz sabiti $1$'dir ve $S(u) = 1 + 1 - 0 - 0 = 2$ olur. Yumuşatılmış $u_\varepsilon$ fonksiyonları için $|du_\varepsilon| \le 1$ olur, bu yüzden her dolgu için $\mathbf{M}(T) \ge T(du_\varepsilon) = S(u_\varepsilon) \to 2$ olur. Demek ki @thm:fefl-plateau ile verilen çözüm her durumda biricik olmak zorunda değildir.
:::

::: figure fig:fefl-square {fig=n20-fefl-square width=0.95}
Almaşık işaretli dört nokta ve en küçük kütleli iki dolgu. (a) Yatay çift. (b) Düşey çift.
:::

Son akıl yürütme, bir fonksiyonla bütün rakipler için bir alt sınır ispatlar. Sonraki kısım bunu bütün boyutlara genişletir.

## Teoremin söylemedikleri

::: pitfall pit:fefl-plateau (En küçük kütle bir sabun zarı değildir)
@thm:fefl-plateau bir integral akım verir. Bu akımın desteğinin pürüzsüz bir yüzey olduğunu söylemez ve @ex:fefl-cusp tekil bir destek gösterir. Teorem topolojik tip hakkında hiçbir şey söylemez. Douglas [@douglas1931] ve Radó [@rado1930] farklı bir problemi çözdü: alanı, bir diskin görüntüleri arasında en küçüklerler. Bir akım kulplar ya da birkaç parça kullanabilir, bu yüzden alanı daha küçük olabilir. Sabun zarları da kapsanmaz. Üç zar bir ayrıt boyunca eşit açılarla buluşabilir ve katlılık $1$ iken hiçbir yönlendirme seçimi bu ayrıtı sınırdan yok etmez. Reifenberg [@reifenberg1960] akımlar yerine kümeleri ele aldı. Bölüm 10'da yönlendirme gerektirmeyen bir tür zayıf yüzey vardır.
:::

Kütle, katlılıkları sayar. Gerçek katlılıklar için benzer teoremin daha kısa bir ispatı vardır: zayıf kompaktlık ve @eq:curr-lsc yeterlidir. Ama çözüm yayılmış olabilir. @ex:fefl-square içindeki iki çiftin ortalamasının kütlesi de $2$'dir ve katlılığı dört kenarın hepsinde $\frac12$'dir.

::: check chk:fefl-plateau
1. $S = 2 [\![q]\!] - 2 [\![p]\!]$ olsun. Boyutu $1$ ve sınırı $S$ olan hangi akımlar kütleyi en küçükler?
2. @thm:fefl-plateau için verilen ispat, en yakın nokta dönüşümünün $\operatorname{supp} S$'yi noktası noktasına sabit bıraktığını nerede kullanır?
3. Aralarındaki uzaklık $h = 0.5$ olan zıt yönlendirmeli iki çember için katenoidin alanı $3.108$'dir. Bunu silindirle ve disklerle karşılaştırın.
:::
