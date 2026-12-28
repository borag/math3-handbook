---
title: Duyarlılık ve fiyatlar
source: content/C4-optimization/04-lagrange-duality/05-ldual-sensitivity.md
source_hash: "5c8dfd31"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N2'de bir çarpan, ekstremum değerin kısıtın düzeyiyle birlikte değiştiği hızdı (@prop:lag-multiplier-rate). Bu, pürüzsüz bir çözüm eğrisi gerektiren yerel bir ifadeydi. Dualite ise hiç türev kullanmayan global bir biçim verir. N2'de çarpan $\nabla f = \lambda \nabla g$ eşitliğini sağlar ve hız $+\lambda$'dır. Burada Lagrange fonksiyonu $f + \lambda g$ olduğu için çarpanın işareti değişir ve @thm:ldual-sensitivity içinde hız $-\lambda^*$'dır.

::: definition def:ldual-value-function (Optimal değer fonksiyonu)
Problemin **optimal değer fonksiyonu** (optimal value function) şudur:
$$ p^*(u, v) = \inf \{ f(x) : x \in D , \ g_i(x) \le u_i \text{ şu değerlerin her biri için: } i , \ h_j(x) = v_j \text{ şu değerlerin her biri için: } j \} , \qquad u \in \mathbb{R}^m , \ v \in \mathbb{R}^p , $$
ve kısıtları sağlayan hiçbir $x$ yoksa $p^*(u, v) = +\infty$ alınır. $p^*(0, 0)$ sayısı, problemin $p^*$ değeridir.
:::

::: lean def:ldual-value-function
:::

Pozitif bir $u_i$, $g_i \le 0$ kısıtını gevşetir, negatif bir $u_i$ ise sıkılaştırır. $p^*$ fonksiyonu her $u_i$ değişkenine göre azalandır, çünkü daha büyük bir $u$ daha çok noktaya izin verir.

::: proposition prop:ldual-value-convex (Optimal değer fonksiyonu dışbükeydir)
$f$ ve $g_i$ dışbükey, $h_j$ afin ise $p^*$, değerleri $\mathbb{R} \cup \{ \pm\infty \}$ kümesinde olan dışbükey bir fonksiyondur: epigrafı dışbükeydir.
:::

::: proof
$p^*(u, v) < s$ ve $p^*(u', v') < s'$ olsun, ayrıca $0 \le \theta \le 1$ olsun. $f(x) < s$ olan ve kısıtları $(u, v)$ ile sağlayan bir $x$, $(u', v')$ için de $f(x') < s'$ olan bir $x'$ seçin. $x_\theta = (1 - \theta) x + \theta x'$ noktası, dışbükeylik gereğince $g_i(x_\theta) \le (1 - \theta) u_i + \theta u'_i$ eşitsizliğini sağlar. $h_j$ afin olduğu için $h_j(x_\theta) = (1 - \theta) v_j + \theta v'_j$ olur. Ayrıca $f(x_\theta) < (1 - \theta) s + \theta s'$ olur. Şimdi $(w, s)$ ve $(w', s')$ epigrafta olsun ve $\varepsilon > 0$ olsun. O zaman $p^*(w) < s + \varepsilon$ ve $p^*(w') < s' + \varepsilon$ olur. Bu yüzden yukarıdaki akıl yürütme, $w_\theta = (1 - \theta) w + \theta w'$ için $p^*(w_\theta) < (1 - \theta) s + \theta s' + \varepsilon$ verir. Bu, her $\varepsilon > 0$ için geçerlidir, dolayısıyla $p^*(w_\theta) \le (1 - \theta) s + \theta s'$ olur.
:::

::: lean prop:ldual-value-convex
:::

::: theorem thm:ldual-sensitivity (Duyarlılık)
$p^* = p^*(0, 0)$ sonlu olsun ve $(\lambda^*, \nu^*)$, $q(\lambda^*, \nu^*) = p^*$ eşitliğini sağlayan bir dual optimal ikili olsun. O zaman her $u$ ve $v$ için şu sağlanır:
$$ p^*(u, v) \ge p^* - \langle \lambda^*, u \rangle - \langle \nu^*, v \rangle . $$ {#eq:ldual-sensitivity}
Ayrıca $p^*$, $(0, 0)$ noktasında türevlenebilirse şu sağlanır:
$$ \lambda^*_i = -\frac{\partial p^*}{\partial u_i}(0, 0) , \qquad \nu^*_j = -\frac{\partial p^*}{\partial v_j}(0, 0) . $$
:::

::: proof
$x$, kısıtları $(u, v)$ ile sağlasın. O zaman
$$ p^* = q(\lambda^*, \nu^*) \le f(x) + \sum_i \lambda^*_i g_i(x) + \sum_j \nu^*_j h_j(x) \le f(x) + \langle \lambda^*, u \rangle + \langle \nu^*, v \rangle , $$
olur; burada $\lambda^* \ge 0$ ve $g_i(x) \le u_i$ kullanılmıştır. Bu tür $x$'ler üzerinden infimum alın. Türevlerle ilgili ifade @exr:ldual-sensitivity-proof alıştırmasıdır.
:::

::: lean thm:ldual-sensitivity
:::

Teorem dışbükeylik istemez, yalnızca bir dual optimal ikiliyle sıfır boşluk ister. @thm:ldual-strong-duality varsayımları altında bu ikili vardır. @eq:ldual-sensitivity eşitsizliği, $-(\lambda^*, \nu^*)$ ikilisinin, problem dışbükeyken dışbükey bir fonksiyon olan $p^*$ fonksiyonunun $(0, 0)$ noktasında @def:cvxf-subgradient anlamında bir alt gradyanı olduğunu söyler. Eşitsizlik, tek bir kısıt hakkında iki global ifade verir.

- Kısıt sıkılaştırıldığında, yani $u_i < 0$ iken, değer en az $\lambda^*_i \lvert u_i \rvert$ kadar artar. Büyük bir çarpan, sıkılaştırması pahalı olan bir kısıtı gösterir.
- Kısıt gevşetildiğinde, yani $u_i > 0$ iken, değer en çok $\lambda^*_i u_i$ kadar düşer. Küçük bir çarpan, gevşetildiğinde az şey kazandıran bir kısıtı gösterir.

Sınır yalnızca tek yönlüdür. @eq:ldual-sensitivity bir alt sınır olduğu için artış $\lambda^*_i \lvert u_i \rvert$'den büyük olabilir, düşüş de $\lambda^*_i u_i$'den küçük olabilir. @fig:ldual-sensitivity içindeki resim, bölüm boyunca izlenen örnek için $p^*(u)$ fonksiyonunu çizer.

::: figure fig:ldual-sensitivity {fig=c4-ldual-sensitivity width=0.75}
“$(x - 2)(x - 4) \le u$ kısıtıyla $x^2 + 1$ fonksiyonunu minimize edin” probleminin optimal değeri. Bu değer $-1 \le u \le 8$ için $(3 - \sqrt{1 + u})^2 + 1$, $u \ge 8$ için $1$'dir ve dışbükey bir fonksiyondur. $u = 0$ noktasındaki kesikli teğet $t = 5 - 2u$ doğrusunun eğimi $-\lambda^* = -2$'dir ve grafiğin altında kalır. Bu grafik, @fig:kkt-slater-separation içindeki $\mathcal{G}$ kümesinin alt kenarıdır.
:::

## Fiyatlar

Bölüm 1'deki diyet problemi, iki besinin $3x + 2y$ maliyetini @eq:cvxs-diet gereksinimleri altında minimize eder:
$$ 2x + y \ge 4 , \qquad x + y \ge 3 , \qquad x + 3y \ge 6 , \qquad x, y \ge 0 . $$
En ucuz diyet, maliyeti $7$ olan $(1, 2)$'dir ve üç gereksinimin $(1, 1, 0)$ çarpanları bunu ispatlamıştı. Eşitsizlikler için yazılan @eq:ldual-lp-dual gereğince dual problem şudur:
$$ \text{maksimize edin: } 4 y_1 + 3 y_2 + 6 y_3 \quad \text{kısıtlar:} \quad 2 y_1 + y_2 + y_3 \le 3 , \quad y_1 + y_2 + 3 y_3 \le 2 , \quad y \ge 0 , $$
ve $y^* = (1, 1, 0)$ noktasının değeri $7$'dir. Dualin kendine ait bir yorumu vardır. Bir satıcı, üç besin öğesini birim başına $y_1, y_2, y_3$ fiyatıyla hap olarak sunar. İki kısıt, her besinin bir kilogramı için gereken hapların besinden pahalı olmadığını söyler. Bu yüzden çiftliğin besin almaya devam etmesi için bir neden kalmaz. Satıcı, bir günlük gereksinimden elde edeceği $4 y_1 + 3 y_2 + 6 y_3$ gelirini maksimize eder. Güçlü dualite, satıcının en iyi gelirinin çiftliğin en küçük maliyetine eşit olduğunu söyler.

@thm:ldual-sensitivity gereğince fiyatlar birer hızdır. $N_1$ gereksinimi $4$'ten $4 + \varepsilon$'a çıkarsa en ucuz diyet $(1 + \varepsilon, 2 - \varepsilon)$ noktasına, maliyet de $y^*_1 = 1$ fiyatıyla $7 + \varepsilon$ değerine gider. $N_3$ gereksiniminin fiyatı $0$'dır: en ucuz diyet $x + 3y = 7$ verir, yani gereken $6$ birimden fazla $N_3$ sağlar ve bu gereksinimdeki küçük bir değişiklik hiçbir maliyet getirmez. Bu, ekonomi diliyle okunan tamamlayıcı gevşekliktir. Fazlası bulunan bir besin öğesi bedavadır. @exr:ldual-diet-range alıştırmasında $\varepsilon$ büyüdükçe $N_1$'in fiyatı izlenir.

@prop:kkt-markowitz içindeki portföy probleminin getiri kısıtı $h_1(w) = \mu^{\mathsf T} w - r = 0$'dır ve $h_1(w) = v_1$ pertürbasyonu $r + v_1$ getirisini ister. Dolayısıyla @thm:ldual-sensitivity gereğince çarpanı $\nu^*_1 = -\frac{d}{dr} \sigma^2(r) = -2(Ar - B)/D$ olur. Buradaki $A, B, C, D$ sabitleri o önermeye aittir ve bu bölümdeki $A$ matrisi ile $D$ tanım kümesiyle karıştırılmamalıdır. Oradaki ispat aynı sayıyı, $\nu_1 = -2\alpha$ değerini bulmuştu. @fig:kkt-markowitz içindeki etkin sınırda $r > B/A$ ve $\nu^*_1 < 0$ olur: getirideki her ek birim $2(Ar - B)/D$ varyansa mal olur.

::: check chk:ldual-sensitivity
“$1 - x \le u$ kısıtıyla $x^2$'yi minimize edin” problemi için $p^*(u)$ fonksiyonunu ve $u = 0$ noktasındaki çarpanı hesaplayın. @eq:ldual-sensitivity eşitsizliğini $u = -1$ ve $u = 2$ için kontrol edin.
:::
