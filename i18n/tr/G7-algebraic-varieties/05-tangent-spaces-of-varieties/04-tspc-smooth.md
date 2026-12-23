---
title: "Pürüzsüz noktalar"
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/04-tspc-smooth.md
source_hash: "a38e8292"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım

@eq:tspc-dim-bound gereğince $p$'deki teğet uzayın boyutu en az $X$'in $p$'deki boyutudur. İyi noktalar eşitliğin geçerli olduğu noktalardır.

::: definition def:tspc-smooth (Pürüzsüz nokta)
$X$ kuazi projektif bir varyete olsun. $\dim T_pX = \dim_p X$ ise bir $p \in X$ noktasına $X$ **varyetenin pürüzsüz noktası** (smooth point of a variety) denir. Aksi hâlde $p$ *tekildir*. Tekil noktaların kümesine **tekil noktalar kümesi** (singular locus) denir ve $\operatorname{Sing} X$ ile gösterilir. Bu küme boşsa $X$'e **pürüzsüz varyete** (smooth variety) denir.
:::

::: lean def:tspc-smooth
:::

Burada $\dim_p X$, $p$'den geçen bileşenlerin boyutlarının en büyüğüdür. Bir düzlem ile onunla kesişmeyen bir doğrunun birleşiminde doğrunun noktaları pürüzsüzdür, çünkü orada $\dim_p X = 1$'dir.

@thm:tspc-cotangent gereğince $p$, ancak ve ancak $\operatorname{edim} \mathcal{O}_{X,p} = \dim \mathcal{O}_{X,p}$ ise pürüzsüzdür. Bu, $\mathcal{O}_{X,p}$'nin bir [[regular-local-ring|düzenli yerel halka]] olduğunu söyler (A7, @def:rlr-regular-local). $X \subseteq \mathbb{A}^n$ ve $I(X)$'in $f_1, \dots, f_m$ üreteçleri için @eq:tspc-kernel yine Jacobi ölçütünü verir:
$$ p \text{ pürüzsüzdür} \iff \operatorname{rank} J(p) = n - \dim_p X . $$ {#eq:tspc-smooth-rank}

Rank hiçbir zaman $n - \dim_p X$'ten büyük değildir. Demek ki pürüzsüzlük için $I(X)$ içinde, $p$'deki doğrusal kısımları bağımsız olan $n - \dim_p X$ polinom bulmak yeter. Bunların $I(X)$'i üretmesi gerekmez.

::: example ex:tspc-threefold (Tek bir tekil nokta)
$f = xy - z^2 - w^3$ olmak üzere $X = V(f) \subseteq \mathbb{A}^4$ olsun. $f$'nin $x$'e göre derecesi $1$'dir ve $y$ ile $-z^2 - w^3$ katsayılarının ortak çarpanı yoktur. Demek ki $f$ indirgenemezdir, $I(X) = (f)$ ve $\dim X = 3$'tür. Kısmi türevler şunlardır:
$$ \frac{\partial f}{\partial x} = y , \quad \frac{\partial f}{\partial y} = x , \quad \frac{\partial f}{\partial z} = -2z , \quad \frac{\partial f}{\partial w} = -3w^2 . $$
Tekil bir noktada $x = y = 0$'dır. $\operatorname{char} k \ne 2, 3$ ise $z = w = 0$ da elde ederiz. Karakteristik $2$'de üçüncü türev $0$'dır. $w = 0$ elde ederiz ve $f = 0$ denklemi o zaman $z^2 = 0$ verir. Karakteristik $3$'te dördüncü türev $0$'dır. $z = 0$ elde ederiz ve $f = 0$, $w^3 = 0$ verir. Demek ki her karakteristikte tek tekil nokta orijindir.
:::

Son iki durum bir kural gösterir: tekil bir nokta yalnızca türevleri değil, denklemi de sağlamalıdır.

Yüzeylerin tekil noktalardan oluşan eğrileri olabilir (@fig:tspc-singular).

::: figure fig:tspc-singular {fig=g7-tspc-singular width=0.95}
Üç yüzey ve tekil noktalar kümeleri: $xz = y^2$ konisinin tepe noktası, $xy = 0$ düzlemlerinin ortak doğrusu ve $x^2 = y^2z$ şemsiyesinin $x = y = 0$ doğrusu. Gerçek bir resimde son doğrunun $z < 0$ kısmı, yaprakların dışında ince bir saptır.
:::

İki bileşenin kesiştiği bir noktada gereğinden çok yön vardır. Bu bir teoremdir (@fig:tspc-singular, ortada).

::: proposition prop:tspc-one-component (Tek bir bileşen) {lean="none: Mathlib has no regular local rings of varieties at points and no components through a point, so this statement is not there"}
$X$'in pürüzsüz bir noktası $X$'in yalnızca bir bileşeni üzerindedir.
:::

::: proof
$p$ pürüzsüz ise $\mathcal{O}_{X,p}$ bir düzenli yerel halkadır, dolayısıyla bir tamlık bölgesidir (A7, @thm:rlr-domain). O zaman yalnızca bir minimal asal ideali vardır, o da $0$'dır. $\mathcal{O}_{X,p}$'nin minimal asal idealleri $X$'in $p$'den geçen bileşenlerine aittir.
:::

Karşıtı yanlıştır. $y^2 = x^3$ sivri noktalı eğrisi indirgenemezdir ve orijini tekildir.

## Noktaların çoğu pürüzsüzdür

::: theorem thm:tspc-smooth-dense (Pürüzsüz noktalar yoğundur) {lean="none: Mathlib has no Jacobian criterion over a variety, so the openness and density of the smooth points have no statement there"}
$X$ boş olmayan bir kuazi projektif varyete olsun. $X$'in pürüzsüz noktalarının kümesi $X$ içinde açık ve yoğundur. Özel olarak $\operatorname{Sing} X$ kapalı bir kümedir.
:::

::: proof
*İndirgenemez $X$: kapalı.* $r = \dim X$ olsun. O zaman her $p$ için $\dim_p X = r$'dir. $X$'i sonlu sayıda afin açık kümeyle örtün. Bunların her birinde, bir $\mathbb{A}^n$'ye gömülü olarak, bir nokta ancak ve ancak $\operatorname{rank} J(p) \le n - r - 1$ ise tekildir. Bu, $J$'nin $n - r$ boyundaki minörleriyle verilir, dolayısıyla kapalı bir koşuldur.

*İndirgenemez $X$: bütün noktalar değil.* @thm:vdim-hypersurface-model gereğince $X$, indirgenemez bir $Y = V(G) \subseteq \mathbb{A}^{r + 1}$ hiperyüzeyiyle birasyoneldir. Demek ki boş olmayan $U \subseteq X$ ve $U' \subseteq Y$ açık kümeleri izomorftur (@cor:mrat-birational). Pürüzsüzlük yalnızca yerel halkaya bağlıdır ve $Y$'nin boş olmayan açık alt kümeleri birbiriyle kesişir. $Y$'nin pürüzsüz noktaları bir açık küme oluşturduğundan $Y$ üzerinde tek bir pürüzsüz nokta bulmak yeter.

$Y$'nin bütün noktalarının tekil olduğunu varsayın. O zaman her $\partial G/\partial x_i$, $Y$ üzerinde sıfırdır, dolayısıyla $G$'nin bir katıdır. Derecesi $G$'ninkinden küçüktür, dolayısıyla bütün $i$'ler için $\partial G/\partial x_i = 0$ olur. Karakteristik $0$'da bu, $G$'yi sabit yapar. Karakteristik $p$'de, $G$'de değişkenlerin yalnızca $p$'inci kuvvetlerinin geçtiği anlamına gelir. $k$ cebirsel kapalı olduğundan katsayılar da $p$'inci kuvvettir. Demek ki $G$ bir polinomun $p$'inci kuvvetidir. İkisi de $G$'nin indirgenemez olmasıyla çelişir.

*Genel $X$.* $X_1, \dots, X_l$ bileşenler olsun. $p$ bunlardan yalnızca birinin, diyelim ki $X_i$'nin üzerindeyse $X$ ve $X_i$, $p$'nin yakınında çakışır, dolayısıyla $p$, ancak ve ancak $X_i$ üzerinde pürüzsüz ise $X$ üzerinde pürüzsüzdür. $p$ iki bileşenin üzerindeyse @prop:tspc-one-component gereğince tekildir. Bu nedenle şu geçerlidir:
$$ \operatorname{Sing} X = \bigcup_i \operatorname{Sing} X_i \ \cup \ \bigcup_{i < j} (X_i \cap X_j) . $$ {#eq:tspc-sing-union}
Bu, kapalı kümelerin sonlu bir birleşimidir ve hiçbir $X_i$'yi içermez: kapalı $\operatorname{Sing} X_i$ kümesi ve $j \ne i$ olan kapalı $X_i \cap X_j$ kümeleri, indirgenemez $X_i$ kümesinin has alt kümeleridir. Demek ki $X$'in pürüzsüz noktaları her $X_i$ ile, $X_i$'nin boş olmayan bir açık kümesinde kesişir ve bu küme $X_i$ içinde yoğundur.
:::

Bazen bütün noktalar için tek bir pürüzsüz nokta yeter. Polinomlarla verilen bir grupta çarpma her noktayı her başka noktaya taşır, dolayısıyla bütün noktalar pürüzsüzdür (@exr:tspc-group). Demek ki $\mathrm{SL}_n(k)$, boyutu $n^2 - 1$ olan pürüzsüz bir varyetedir.

::: pitfall pit:tspc-real-picture (Pürüzsüz bir resim ispat değildir)
$\mathbb{R}$ üzerinde $y^3 = x^4$ eğrisi, sürekli türevi olan bir fonksiyonun, $y = x^{4/3}$'ün grafiğidir. Resim orijinde bir köşe göstermez. Ama $y^3 - x^4$'ün kısmi türevleri orada sıfırdır, dolayısıyla orijin tekildir. $\mathbb{C}$ üzerinde her küçük $x \ne 0$'a $y$'nin üç küçük değeri aittir. Gerçek resim bunlardan birini gösterir.
:::

::: check chk:tspc-smooth
1. $\mathbb{A}^2$ içindeki $y^2 = x^3 + x$'in tekil noktalarını her karakteristikte bulun.
2. $X \subseteq \mathbb{A}^4$, $x = y = 0$ ve $z = w = 0$ düzlemlerinin birleşimi olsun. $\operatorname{Sing} X$'i ve oradaki teğet uzayın boyutunu bulun.
3. $X$ ve $Y$ boş olmayan varyeteler olsun. $(p, q)$'nun, ancak ve ancak $p$ ve $q$ pürüzsüz noktalar ise $X \times Y$'nin bir pürüzsüz noktası olduğunu gösterin.
:::
