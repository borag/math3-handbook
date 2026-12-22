---
title: Liebmann teoremi
source: content/G3-curves-and-surfaces/12-constant-curvature/04-ccs-liebmann.md
source_hash: "5a0e4605"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Küre sabit eğriliğe sahiptir ve Heinrich Liebmann 1899'da bu özelliğe sahip tek kompakt yüzeyin küre olduğunu ispatlamıştır [@liebmann1899]. Bu sonuca **Liebmann teoremi** (Liebmann's theorem) denir. İki yıl sonra Hilbert, en büyük ve en küçük asli eğrilik üzerine bir lemmadan kısa bir ispat verdi [@hilbert1901]. Bu kısım lemmayı, teoremi ve sabit ortalama eğrilikli yüzeyler üzerine ikinci bir teoremi ispatlar.

## Eğrilik çizgileriyle haritalar

Her noktanın yakınında bir birim normal seçebiliriz ve onunla birlikte @def:gmap-principal-curvatures tanımındaki $k_1 \ge k_2$ asli eğrilikleri elde ederiz. @prop:gcv-principal-from-kh gereğince $k_{1,2} = H \pm \sqrt{H^2 - K}$ olur, dolayısıyla bunlar süreklidir. Göbek noktaları dışında $k_1 > k_2$ olur ve o zaman asli eğrilikler pürüzsüzdür. Bu kısmın ve sonraki kısmın ispatları, yüzeyin biçimine uyan iki harita kullanır. Bunların varlığını belirtiriz ama ispatlamayız.

::: lemma lem:ccs-special-charts (Eğrilik çizgileriyle ve asimptotik eğrilerle haritalar)
1. Göbek noktası olmayan bir noktanın yakınında, koordinat eğrileri eğrilik çizgileri olan bir harita vardır. Bu haritada $F = f = 0$ olur.
2. $K < 0$ olan bir noktanın yakınında, koordinat eğrileri asimptotik eğriler olan bir harita vardır. Bu haritada $e = g = 0$ olur.
:::

İki madde de şu teoremden gelir: iki bağımsız pürüzsüz doğrultu alanı, bir noktanın yakınında bir haritanın koordinat doğrultularıdır [@docarmo2016, Kısım 3-4]. $\mathbf{x}_u$ vektörünün $k_1$ doğrultusunda olduğu birinci türden bir haritada $-d\mathbf{N}$ matrisi köşegendir, dolayısıyla $e = k_1E$ ve $g = k_2G$ olur. $F = f = 0$ iken Codazzi-Mainardi denklemleri (@thm:egr-codazzi) şu hâle gelir:
$$ e_v = \frac{E_v}{2}\Big( \frac{e}{E} + \frac{g}{G} \Big) , \qquad g_u = \frac{G_u}{2}\Big( \frac{e}{E} + \frac{g}{G} \Big) . $$ {#eq:ccs-codazzi-lines}
Birincisinde $e = k_1E$ yazın. O zaman $(k_1)_vE + k_1E_v = \tfrac12 E_v(k_1 + k_2)$ olur, ikincisi de $g = k_2G$ yazılınca aynı biçimdedir. Böylece
$$ E_v = -\frac{2E\,(k_1)_v}{k_1 - k_2} , \qquad G_u = \frac{2G\,(k_2)_u}{k_1 - k_2} . $$ {#eq:ccs-ev-gu}

## Hilbert lemması

::: theorem thm:ccs-hilbert-lemma (Hilbert lemması)
$p$, $S$ yüzeyinin göbek noktası olmayan bir noktası olsun, yani $p$'de $k_1 > k_2$ olsun. $k_1$ fonksiyonunun $p$'de bir yerel maksimumu ve $k_2$ fonksiyonunun $p$'de bir yerel minimumu varsa $K(p) \le 0$ olur.
:::

::: proof
@lem:ccs-special-charts lemmasındaki gibi, $p = \mathbf{x}(u_0, v_0)$ noktası çevresinde eğrilik çizgileriyle bir harita alın. $\mathbf{x}_u$ vektörü $k_1$ doğrultusunda olsun ve harita, üzerinde $k_1 > k_2$ olacak kadar küçük olsun. $p$'de $k_1$ ve $k_2$ fonksiyonlarının birinci türevleri $0$'dır, dolayısıyla @eq:ccs-ev-gu gereğince $p$'de $E_v = G_u = 0$ olur. $v \mapsto k_1(u_0, v)$ fonksiyonunun $v_0$'da bir yerel maksimumu vardır, bu yüzden orada $(k_1)_{vv} \le 0$ olur. Aynı biçimde $p$'de $(k_2)_{uu} \ge 0$ olur. @eq:ccs-ev-gu denklemlerinin türevini alın. $(k_1)_v$ ya da $(k_2)_u$ içeren bütün terimler $p$'de sıfır olur ve
$$ E_{vv} = -\frac{2E\,(k_1)_{vv}}{k_1 - k_2} \ge 0 , \qquad G_{uu} = \frac{2G\,(k_2)_{uu}}{k_1 - k_2} \ge 0 \qquad \text{şu noktada: } p . $$
Ortogonal koordinatlar için formül (@thm:egr-orthogonal) şudur:
$$ K = -\frac{1}{2\sqrt{EG}} \Big[ \Big( \frac{E_v}{\sqrt{EG}} \Big)_v + \Big( \frac{G_u}{\sqrt{EG}} \Big)_u \Big] . $$
$p$'de $E_v$ ve $G_u$ içeren terimler sıfır olur, dolayısıyla $K(p) = -(E_{vv} + G_{uu})/(2EG) \le 0$ olur.
:::

Lemma şunu söyler: $K > 0$ olan bir noktada, nokta göbek noktası değilse, büyük asli eğrilik maksimuma sahipken küçük asli eğrilik minimuma sahip olamaz. @fig:ccs-hilbert-lemma içindeki resim, bir simit üzerinde varsayımların sağlandığı bir noktayı gösteriyor.

::: figure fig:ccs-hilbert-lemma {fig=g3-ccs-hilbert-lemma width=1.0}
Solda: $\big( (2 + \cos v)\cos u, \ (2 + \cos v)\sin u, \ \sin v \big)$ simidi ve iç ekvatoru $v = \pi$. Sağda: $k_1 = 1$ ve $k_2 = \cos v/(2 + \cos v)$ asli eğrilikleri ile $K = k_1k_2$ Gauss eğriliğinin $v$'ye göre grafiği. İç ekvatorda $k_1$ maksimuma, $k_2$ minimuma sahiptir ve $K = -1 \le 0$ olur; Hilbert lemması da bunu söyler.
:::

## Teoremler

::: theorem thm:ccs-liebmann (Liebmann)
Sabit $K$ Gauss eğriliğine sahip kompakt ve bağlantılı bir regüler $S$ yüzeyi, yarıçapı $1/\sqrt{K}$ olan bir küredir.
:::

::: proof
@thm:gcv-compact-elliptic gereğince $S$ yüzeyinin $K > 0$ olan bir noktası vardır, dolayısıyla sabit $K$ pozitiftir. O zaman $H^2 \ge K > 0$ olur, yani $H \ne 0$. Her noktada $H > 0$ olacak şekilde birim normali seçin. Bu seçimle $k_1 = H + \sqrt{H^2 - K}$ ve $k_2 = K/k_1$, $S$ üzerinde $k_1 \ge k_2 > 0$ olan sürekli fonksiyonlardır.

Yüzey kompakt olduğu için $k_1$ fonksiyonunun bir $p$ noktasında maksimumu vardır. $k_2 = K/k_1$ ve $K$ sabit olduğundan $k_2$ fonksiyonunun minimumu $p$'dedir. $p$ göbek noktası olmasaydı Hilbert lemması $K(p) \le 0$ verirdi. Demek ki $p$ bir göbek noktasıdır ve her $q \in S$ için
$$ k_1(p) \ge k_1(q) \ge k_2(q) \ge k_2(p) = k_1(p) . $$
Dolayısıyla $S$'nin her noktası göbek noktasıdır ve @thm:gmap-umbilical gereğince bağlantılı $S$ yüzeyi bir düzlemde ya da bir $\Sigma$ küresinde yer alır. $K > 0$ olduğu için bir kürededir ve yarıçapı $1/\sqrt{K}$'dir. $S$ kümesi kompakttır, bu yüzden $\Sigma$ içinde kapalıdır. $S$'nin $\Sigma$ içine içerme dönüşümü, diferansiyeli $T_pS = T_p\Sigma$ üzerinde birim dönüşüm olduğundan, @thm:rsf-inverse-function gereğince bir yerel difeomorfizmadır. Dolayısıyla $S$, $\Sigma$ içinde açıktır. Küre bağlantılıdır, bu yüzden $S = \Sigma$ olur.
:::

$K$ yerine $H$ sabit olduğunda da aynı ispat işe yarar.

::: theorem thm:ccs-constant-mean (Sabit ortalama eğrilikli kompakt yüzeyler)
$K > 0$ ve sabit $H$ ortalama eğriliğine sahip kompakt ve bağlantılı bir regüler $S$ yüzeyi bir küredir.
:::

::: proof
Daha önceki gibi, her noktada $H > 0$ olacak şekilde normali seçin. O zaman $k_1 = H + \sqrt{H^2 - K}$, $K$'nin en küçük olduğu yerde en büyüktür ve $k_2 = 2H - k_1$ orada en küçüktür. $p$, $K$'nin $S$ üzerinde minimuma sahip olduğu bir nokta olsun. $p$ göbek noktası olmasaydı Hilbert lemması $K(p) \le 0$ verirdi. Demek ki $p$ bir göbek noktasıdır, $H^2 - K(p) = 0$ olur ve her $q \in S$ için $H^2 - K(q) \le H^2 - K(p) = 0$ olur. Dolayısıyla her nokta göbek noktasıdır ve son ispatın sonu uygulanır.
:::

Bir sabun baloncuğunun ortalama eğriliği sabittir, çünkü Young-Laplace yasasına göre iç ve dış basınçların farkı $H$'nin sabit bir katıdır. Alexandrov 1962'de, $K > 0$ koşulu olmadan, sabit $H$ ortalama eğriliğine sahip her kompakt gömülü yüzeyin bir küre olduğunu ispatladı [@alexandrov1962]. Yüzeyin kendisiyle kesişmemesi koşulu bırakılamaz: Wente 1986'da kendisiyle kesişen, sabit ortalama eğrilikli bir simit buldu [@wente1986].

::: check chk:ccs-liebmann
1. Liebmann teoremi neden @sec:ccs-revolution kısmındaki iğ biçimli yüzeye ya da silindire uygulanamaz?
2. @fig:ccs-hilbert-lemma içindeki resimdeki simit üzerinde $k_2$ nerede maksimuma sahiptir ve orada $K$ kaçtır? Hilbert lemması neden o noktada bir şey söylemez?
3. $x^2 + y^2 + z^2/4 = 1$ elipsoidi kompakttır ve $K > 0$ olur. @thm:ccs-constant-mean bunun ortalama eğriliği hakkında ne söyler?
:::
