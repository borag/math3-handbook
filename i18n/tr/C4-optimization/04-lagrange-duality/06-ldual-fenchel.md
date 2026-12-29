---
title: Fenchel dualitesi
source: content/C4-optimization/04-lagrange-duality/06-ldual-fenchel.md
source_hash: "60b04224"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok problem, biri veriye, öteki cevabın yapısına karşılık gelen iki dışbükey fonksiyonun toplamıdır. Cezalı en küçük kareler buna bir örnektir. W. Fenchel 1951 tarihli derslerinde bu tür toplamlar için, Lagrange fonksiyonu yerine eşlenikleri kullanan bir dual verdi [@fenchel1953]. Bu, Lagrange dualitesinin özel bir hâlidir ve ispatı tek bir yerine koymadır.

## Teorem

::: theorem thm:ldual-fenchel (Fenchel dualitesi) {lean="none: the equality of the two values needs a separation argument that Mathlib does not have in this form"}
$f \colon \mathbb{R}^n \to \mathbb{R}$ ve $g \colon \mathbb{R}^m \to \mathbb{R}$ dışbükey olsun ve $A$, $m \times n$ boyutlu bir matris olsun. Şunları tanımlayın:
$$ p^* = \inf_x \big( f(x) + g(Ax) \big) , \qquad d^* = \sup_y \big( -f^*(A^{\mathsf T} y) - g^*(-y) \big) . $$ {#eq:ldual-fenchel}
O zaman $d^* \le p^*$ olur. $p^*$ sonluysa $d^* = p^*$ olur ve supremuma ulaşılır.
:::

::: proof
*Zayıf dualite.* $f$ ve $g$ için @eq:cvxf-fenchel-young Fenchel-Young eşitsizliği gereğince şu sağlanır:
$$ f(x) + f^*(A^{\mathsf T} y) \ge \langle A^{\mathsf T} y, x \rangle = \langle y, Ax \rangle , \qquad g(Ax) + g^*(-y) \ge -\langle y, Ax \rangle . $$
İki eşitsizliği toplayın. O zaman bütün $x$ ve $y$ için $f(x) + g(Ax) \ge -f^*(A^{\mathsf T} y) - g^*(-y)$ olur.

*Güçlü dualite.* İçteki $Ax$ noktasına ayrı bir ad verin: $Ax - z = 0$ kısıtıyla $(x, z)$ üzerinden $f(x) + g(z)$ fonksiyonunu minimize edin. Bu problemin değeri $p^*$'dır. Amaç fonksiyonu dışbükey ve gerçek değerlidir; tek kısıtları, $(A, -I)$ satırları bağımsız olan denklemlerdir. Eşitsizlik yoktur ve $(0, 0)$ noktası olurludur, bu yüzden @thm:ldual-strong-duality uygulanır. Lagrange fonksiyonu $f(x) + g(z) + \langle \nu, Ax - z \rangle$ ifadesidir ve infimum iki parçaya ayrılır:
$$ \inf_x \big( f(x) + \langle A^{\mathsf T} \nu, x \rangle \big) = -f^*(-A^{\mathsf T} \nu) , \qquad \inf_z \big( g(z) - \langle \nu, z \rangle \big) = -g^*(\nu) . $$
Böylece $q(\nu) = -f^*(-A^{\mathsf T} \nu) - g^*(\nu)$ olur. Bu, $y = -\nu$ için @eq:ldual-fenchel içindeki fonksiyondur. Teorem $d^* = p^*$ eşitliğini ve bir dual optimal $\nu^*$ verir.
:::

@eq:ldual-fenchel içindeki iki problemin eşlenmesine **Fenchel dualitesi** (Fenchel duality) denir. $d^* \le p^*$ eşitsizliği her zaman geçerlidir, eşitlik için bir koşul gerekir. $+\infty$ değerleri alan $f$ ve $g$ için koşul şudur: $\operatorname{dom} f$ kümesinin bağıl içinde öyle bir $x$ noktası vardır ki $Ax$, $\operatorname{dom} g$ kümesinin bağıl içindedir [@rockafellar1970, Kısım 31]. Bu yüzden kısıtlar, gösterge fonksiyonları olarak $f$ ve $g$ içine konabilir (@def:cvxf-indicator).

Zayıf dualite ispatındaki iki eşitsizliğin eşitlik durumları optimallik koşullarını verir. Bir $(x^*, y^*)$ çifti için $f(x^*) + g(Ax^*) = -f^*(A^{\mathsf T} y^*) - g^*(-y^*)$ eşitliği ancak ve ancak iki Fenchel-Young eşitsizliği de eşitlikse, yani @prop:cvxf-fenchel-young-equality gereğince şu koşullar sağlanıyorsa geçerlidir:
$$ A^{\mathsf T} y^* \in \partial f(x^*) , \qquad -y^* \in \partial g(A x^*) . $$ {#eq:ldual-fenchel-kkt}
Bunlar, $z$ değişkenli problemin KKT koşullarıdır.

@fig:ldual-fenchel içindeki resim teoremi $n = m = 1$ ve $A = 1$ için gösterir. Primal değer, $-g$ grafiğinden $f$ grafiğine olan en küçük düşey uzaklıktır. Bir $y$ eğimi için $-f^*(y)$ sayısı, $f$'nin altında kalan $y$ eğimli bir doğrunun düşey ekseni kesebileceği en yüksek değer, $g^*(-y)$ ise $-g$'nin üstünde kalan $y$ eğimli bir doğrunun düşey ekseni kesebileceği en düşük değerdir. Böylece $y$ noktasındaki dual değer, iki grafiği ayıran iki paralel doğru arasındaki düşey uzaklıktır. Dual problem, düşey genişliği en büyük olan şeridi arar.

::: figure fig:ldual-fenchel {fig=c4-ldual-fenchel width=0.75}
$f(x) = x^2$ ve $-g(x) = -\frac12 (x - 3)^2$ fonksiyonlarının grafikleri. Aralarındaki en küçük düşey uzaklık $x = 1$ noktasında $3$'tür. $y^* = 2$ eğimli $t = 2x - 1$ ve $t = 2x - 4$ kesikli doğruları, grafiklere $x = 1$ noktasında değer ve grafiklerin arasında kalır. Aralarındaki düşey uzaklık da $3$'tür.
:::

## Üç dual

*Norm yaklaşımı.* Herhangi bir norm için $x$ üzerinden $\lVert Ax - b \rVert$ fonksiyonunu minimize edin. $f = 0$ ve $g(z) = \lVert z - b \rVert$ alın. $f = 0$ fonksiyonunun eşleniği $0$ noktasında $0$, başka yerlerde $+\infty$'dur. $g^*(w)$ ise $\lVert w \rVert_* \le 1$ iken $\langle b, w \rangle$, aksi hâlde $+\infty$'dur. Böylece dual şudur:
$$ \text{maksimize edin: } \langle b, y \rangle \quad \text{kısıtlar:} \quad A^{\mathsf T} y = 0 , \quad \lVert y \rVert_* \le 1 . $$
Öklid normu için @eq:ldual-fenchel-kkt koşulları, artık sıfır değilse $y^* = (b - A x^*) / \lVert b - A x^* \rVert$ verir ve $A^{\mathsf T} y^* = 0$ koşulu en küçük karelerin $A^{\mathsf T} (b - A x^*) = 0$ normal denklemidir.

*Lasso.* $\tau > 0$ için $\frac12 \lVert Ax - b \rVert^2 + \tau \lVert x \rVert_1$ fonksiyonunu minimize edin. 1-normu terimi $x$'in birçok elemanını $0$'a götürür; istatistikte kullanılmasının nedeni budur. $f(x) = \tau \lVert x \rVert_1$ ve $g(z) = \frac12 \lVert z - b \rVert^2$ alın. O zaman $f^*$, $\{ w : \lVert w \rVert_\infty \le \tau \}$ kümesinin gösterge fonksiyonudur ve $g^*(-y) = \frac12 \lVert y \rVert^2 - \langle b, y \rangle$ olur. Dual şudur:
$$ \text{maksimize edin: } \langle b, y \rangle - \tfrac12 \lVert y \rVert^2 \quad \text{kısıtlar:} \quad \lVert A^{\mathsf T} y \rVert_\infty \le \tau . $$ {#eq:ldual-lasso-dual}
Amaç fonksiyonu $\frac12 \lVert b \rVert^2 - \frac12 \lVert y - b \rVert^2$ ifadesidir, bu yüzden $y^*$, $b$'nin bir çokyüzlü üzerine izdüşümüdür. @eq:ldual-fenchel-kkt koşullarının ikincisi $y^* = b - A x^*$ verir, yani artığı. Birincisi, $\lvert (A^{\mathsf T} y^*)_i \rvert \le \tau$ olduğunu ve $x^*_i \ne 0$ olan yerlerde eşitliğin geçerli olduğunu söyler. Özellikle $x^* = 0$, ancak ve ancak $y^* = b$ dual olurlu ise, yani $\lVert A^{\mathsf T} b \rVert_\infty \le \tau$ ise çözümdür. Bu, lassonun sıfır vektörünü döndürdüğü en küçük $\tau$ değerini verir. Bölüm 10'daki proksimal yöntemler primal problemi çözer ve dualite boşluğu onlara ne zaman duracaklarını söyler.

*Pürüzsüz dualler.* $f$, $\mu$-kuvvetli dışbükey ise @sec:cvxf-conjugate kısmında belirtildiği gibi eşleniği türevlenebilir ve $\frac1\mu$-pürüzsüzdür. O zaman $-f^*(A^{\mathsf T} y) - g^*(-y)$ dual fonksiyonunun pürüzsüz bir parçası vardır ve $f(x) - \langle A^{\mathsf T} y, x \rangle$ fonksiyonunun minimum noktası olan $x(y) = \nabla f^*(A^{\mathsf T} y)$ bir formülle verilir. $f(x) = \frac12 \lVert x \rVert^2$ için bu $x(y) = A^{\mathsf T} y$ olur. Bölüm 10'da dual üzerinde çalışan gradyan yöntemleri bunu kullanır.

::: check chk:ldual-fenchel
$A = 1$ alarak “$x \in \mathbb{R}$ üzerinden $\frac12 x^2 + \lvert x - 1 \rvert$ fonksiyonunu minimize edin” probleminin Fenchel dualini yazın. İki problemi de çözün ve değerleri karşılaştırın.
:::
