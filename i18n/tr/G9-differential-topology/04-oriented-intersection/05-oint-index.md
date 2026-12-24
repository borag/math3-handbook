---
title: Bir vektör alanının sıfırları
source: content/G9-differential-topology/04-oriented-intersection/05-oint-index.md
source_hash: "b78ac7ef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir manifold üzerindeki bir vektör alanı, noktadan noktaya değişen bir uzaya giden bir dönüşümdür. Bir sıfırın yakınında bir harita kullanırız ve alan $\mathbb{R}^m$'ye giden bir dönüşüm olur. Alanın küçük bir küre üzerindeki yönünün bir derecesi vardır.

## İndis

::: definition def:oint-index (Bir sıfırın indisi) {lean="none: Mathlib has no degree of maps between spheres of higher dimension"}
$V$, boyutu $m \geq 1$ olan bir $M$ manifoldu üzerinde sürekli bir vektör alanı olsun. $p \in M \setminus \partial M$, $V$'nin yalıtılmış bir sıfırı olsun. $p$'deki bir haritada alan, $\mathbb{R}^m$'nin açık bir alt kümesinden $\mathbb{R}^m$'ye giden bir $v$ dönüşümüdür. $B$, $p$'nin görüntüsü etrafında, içinde $v$'nin başka sıfırı olmayan kapalı bir yuvar olsun. Burada $p$ için yazılan **yalıtık sıfırın indisi** (index of an isolated zero) şudur:
$$ \operatorname{ind}_p(V) = \deg \Bigl( \frac{v}{|v|} \colon \partial B \to S^{m-1} \Bigr) . $$ {#eq:oint-index}
$V$, $p$'nin yakınında pürüzsüzse ve noktadaki $dv$ türevi tersinirse sıfıra *yozlaşmamış* denir. Boyutu $0$ olan bir manifoldda her nokta bir sıfırdır ve indisi $1$'dir.
:::

@lem:oint-direction, madde 1 gereğince yarıçapın önemi yoktur. $m = 1$ için $S^0$ küresi iki noktadan oluşur. İndis, $v$ negatiften pozitife geçiyorsa $1$, pozitiften negatife geçiyorsa $-1$, işaretini değiştirmiyorsa $0$'dır. $M$'nin bir yönlendirmesi gerekmez. Haritayı yansıtırsak hem $\partial B$ küresi hem de hedef $S^{m-1}$ yansır ve derece aynı kalır. Ama bir harita değişiminin doğrusal olması gerekmez, bu yüzden bunun bir ispatı gerekir.

::: lemma lem:oint-index-diffeo (İndis haritaya bağlı değildir) {lean="none: Mathlib has no degree of maps between spheres of higher dimension"}
$p$, açık bir $U \subseteq \mathbb{R}^m$, $m \geq 1$, kümesi üzerindeki sürekli bir $V$ alanının yalıtılmış bir sıfırı olsun.

1. $p$ yozlaşmamışsa $\operatorname{ind}_p(V)$, $\det dV_p$'nin işaretidir.
2. $\phi \colon U \to U'$, $\mathbb{R}^m$'nin açık bir kümesine giden bir difeomorfizma olsun ve $\phi_*V$, $(\phi_*V)(\phi(x)) = d\phi_x(V(x))$ eşitliğini sağlayan alan olsun. O zaman $\operatorname{ind}_{\phi(p)}(\phi_*V) = \operatorname{ind}_p(V)$ olur; $\phi$ yönlendirmeyi ters çevirdiğinde de bu geçerlidir.
:::

::: proof
Madde 1, @lem:oint-direction içindeki madde 2'dir. Madde 2 için önce $p$'nin yozlaşmamış olduğunu varsayalım. $(\phi_*V) \circ \phi = d\phi(V)$ eşitliğinin $p$'de türevini alalım. $\phi$'nin ikinci türevlerini içeren terimde $V(p) = \mathbf{0}$ çarpanı bulunur. Böylece şunu elde ederiz:
$$ d(\phi_*V)_{\phi(p)} = d\phi_p \circ dV_p \circ d\phi_p^{-1} . $$ {#eq:oint-conjugate}
İki türevin determinantı aynıdır ve madde 1 iddiayı verir.

Genel durumda $B \subset U$, $p$ etrafında başka sıfır içermeyen kapalı bir yuvar olsun ve $\delta > 0$, $|V|$'nin $\partial B$ üzerindeki minimumu olsun. $B$'nin yakınında, $B$ üzerinde $|G - V| < \delta$ olan ve $\mathbf{0}$ bir regüler değeri olan pürüzsüz bir $G$ seçelim: $V$'ye yaklaşalım ve küçük bir regüler değeri çıkaralım (@thm:pou-sard). $p_1, \dots, p_r$, $G$'nin $B$ içindeki sıfırları olsun. Bunlar iç kısımdadır ve yozlaşmamıştır. $(1 - t)V + tG$ alanlarının $\partial B$ üzerinde sıfırı yoktur. O hâlde @lem:oint-direction gereğince şu geçerlidir:
$$ \operatorname{ind}_p(V) = \sum_i \operatorname{sign} \det dG_{p_i} . $$ {#eq:oint-split}
Şimdi her şeyi $U'$'ye taşıyalım. $\phi(B)$ kümesi, $\mathbb{R}^m$ içinde sınırı olan kompakt bir manifolddur. $\phi_*((1 - t)V + tG)$ alanlarının $\partial \phi(B)$ üzerinde sıfırı yoktur. @lem:oint-direction, madde 1 gereğince $\phi_*V$'nin $\partial \phi(B)$ üzerindeki yönünün derecesi $\operatorname{ind}_{\phi(p)}(\phi_*V)$'dir. Homotopi ve o lemmanın madde 2'si gereğince bu derece, $\det d(\phi_*G)$'nin $\phi(p_i)$ noktalarındaki işaretlerinin toplamıdır. @eq:oint-conjugate gereğince bu, @eq:oint-split içindeki toplamdır.
:::

::: example ex:oint-powers (Düzlemde alanlar)
$\mathbb{C} = \mathbb{R}^2$ üzerinde $k \geq 1$ olsun. $z^k$ alanı, birim çemberin $e^{is}$ noktasında $e^{iks}$'dir, bu yüzden $0$'daki indisi $k$'dir. Eşlenik $\bar{z}^k$ alanının indisi $-k$'dir. $(x^2, y)$ alanının $\mathbf{0}$'da yalıtılmış bir sıfırı vardır. Bu alanın yönü hiçbir zaman $(-1, 0)$ olmaz, bu yüzden indisi $0$'dır. @fig:oint-indices bu alanlardan altısını gösterir. İndisi bir resimden okumak için, nokta çemberin etrafında bir kez dolanırken oku izleyin.
:::

::: figure fig:oint-indices {fig=g9-oint-indices width=0.95}
Merkezde yalıtılmış bir sıfırı olan ve indisleri $-2$ ile $3$ arasında değişen altı alan. Okun ayağı çemberin etrafında saat yönünün tersine bir kez dolanırken, ok saat yönünün tersine indisin söylediği kadar döner.
:::

::: example ex:oint-height (Yükseklik alanları)
$f$, bir Riemann manifoldu üzerinde pürüzsüz bir fonksiyon ve $p$, Hesse matrisi $H$ tersinir olan bir kritik nokta olsun. Gradyan, metriğin pozitif tanımlı $g$ matrisi ile koordinatlarda $v = g^{-1} \nabla f$ olur. Böylece $dv_p = g^{-1}H$ olur ve indis, $\det H$'nin işaretidir. Negatif özdeğerlerin sayısı $\lambda$ olmak üzere indis $(-1)^\lambda$'dır.

*Küre.* $S^2$ üzerindeki yüksekliğin $\lambda = 2$ olan bir maksimumu ve $\lambda = 0$ olan bir minimumu vardır. İndisler $1$ ve $1$, toplamları $2$'dir.

*Simit.* Yan yüzü üzerinde duran simidin yüksekliği $f(s, t) = (2 + \cos t) \cos s$'dir. Kritik noktalar $s, t \in \{0, \pi\}$ ile verilir. Orada Hesse matrisi köşegendir ve elemanları $-(2 + \cos t)\cos s$ ile $-\cos t \cos s$'dir. Determinantı $(2 + \cos t) \cos t$'dir; bu, $t = 0$ için $3$, $t = \pi$ için $-1$'dir. Böylece en üst ve en alt noktanın indisi $1$, iki eyer noktasının indisi $-1$'dir. Toplam $0$'dır.
:::

## İndislerin toplamı

Yozlaşmış bir sıfır parçalanabilir. $(x^2 - \varepsilon, y)$ alanının $\varepsilon > 0$ için indisleri $1$ ve $-1$ olan iki sıfırı vardır, $\varepsilon < 0$ için ise hiç sıfırı yoktur. Toplam her zaman $(x^2, y)$'nin indisi olan $0$'dır. Sıradaki teorem bunun genel biçimidir. Bu teorem, yönlendirilebilir olmayan manifoldlara da izin verir.

::: theorem thm:oint-index-sum (İndislerin toplamı) {lean="none: Mathlib has no index of a zero of a vector field"}
$M$, sınırı olan ya da olmayan kompakt bir manifold olsun. $V_0$ ve $V_1$, $M$ üzerinde, $\partial M$ üzerinde $V_0 = V_1$ olan sürekli vektör alanları olsun. Bunların $\partial M$ üzerinde sıfırı olmadığını ve $M$'de sonlu sayıda sıfırı olduğunu varsayalım. O zaman şu geçerlidir:
$$ \sum_{p} \operatorname{ind}_p(V_0) = \sum_{p} \operatorname{ind}_p(V_1) . $$ {#eq:oint-index-sum}
:::

$m = 0$ için her iki toplam da noktaların sayısıdır. $m \geq 1$ olsun ve $T_xM$ uzayları üzerinde bir Riemann metriğinden gelen bir normu sabit tutalım.

::: proof (Adım 1. Sıfırları yozlaşmamış olan pürüzsüz alanlar)
$V_t = (1 - t)V_0 + tV_1$ olsun. Bütün $t \in [0, 1]$ için $V_t$'nin sıfırlarının kümesi $M \times [0, 1]$ içinde kompakttır ve $\partial M \times [0, 1]$ ile kesişmez. O hâlde öyle bir kompakt $K \subset M \setminus \partial M$ kümesi vardır ki içi, bütün bu sıfırları, ayrıca $V_0$'ın sıfırları etrafındaki küçük ayrık kapalı $B_i$ yuvarlarını ve $V_1$ için de aynısını içerir. $\delta > 0$; $K$'nin içinin dışında $|V_t|$'den, kendi yuvarlarının içlerinin dışında $|V_0|$'dan ve kendi yuvarlarının içlerinin dışında $|V_1|$'den küçük olsun.

$V_0$'a haritalarda yaklaşalım ve parçaları bir birimin ayrışımı ile birleştirelim. Bu, $|W - V_0| < \delta/2$ olan pürüzsüz bir $W$ alanı verir. $B_i$ etrafındaki bir haritada $c$, $W$'nin küçük bir regüler değeri olsun ve $\beta$, $B_i$'nin yakınında $1$, biraz daha büyük bir yuvarın dışında $0$ olan bir tümsek fonksiyonu olsun. Her $i$ için orada $W$ yerine $W - \beta c$ alalım. $c$ değerleri küçükse yeni $W_0$ alanı $|W_0 - V_0| < \delta$ eşitsizliğini sağlar. Sıfırları $B_i$ yuvarlarının içindedir ve yozlaşmamıştır. $\partial B_i$ üzerindeki $(1 - t)V_0 + tW_0$ homotopisi ve @lem:oint-direction gereğince, $W_0$'ın $B_i$ içindeki indislerinin toplamı merkezdeki $\operatorname{ind}(V_0)$'dır. Aynı yolla $V_1$'den $W_1$'i elde ederiz. $K$'nin içinin dışında $W_t = (1 - t)W_0 + tW_1$ alanının $V_t$'den farkı $\delta$'dan küçüktür, bu yüzden orada sıfırı yoktur.
:::

::: proof (Adım 2. Bir homotopinin sıfırları bir eğri oluşturur)
$U = M \setminus \partial M$ ve $X = U \times [0, 1]$ olsun. $K$'nin haritalarla sonlu bir örtüsü sayesinde, $U$'da kompakt destekli olan ve her $x \in K$ noktasında $T_xM$'yi geren pürüzsüz $w_1, \dots, w_r$ alanları vardır. $\mathbf{0}$ etrafındaki küçük bir $S \subset \mathbb{R}^r$ yuvarındaki $s$ için şunu tanımlayalım:
$$ F(x, t, s) = W_t(x) + t(1 - t) \sum_i s_i w_i(x) \in T_xM . $$ {#eq:oint-field-family}
Küçük $S$ için $F$'nin sıfırları $x \in K$ koşulunu sağlar. Bir alanın sıfırı, $TU$'ya giden bir dönüşüm olarak alanın sıfır kesitiyle buluştuğu bir noktadır. Sıfır, ancak ve ancak alan orada sıfır kesitine transversal ise yozlaşmamıştır. O hâlde $F$, $t = 0$ ve $t = 1$ için sıfır kesitine transversaldir. $0 < t < 1$ için de transversaldir, çünkü $s_i$ yönlerindeki türevler $T_xM$'yi gerer. @thm:trnv-parametric gereğince öyle bir $s$ vardır ki $F_s = F(\cdot, \cdot, s) \colon X \to TU$, hem $X$ üzerinde hem $\partial X$ üzerinde sıfır kesitine transversaldir. @thm:trnv-preimage-boundary gereğince sıfır kümesi $L$, boyutu $1$ olan ve $\partial L = L \cap \partial X$ eşitliğini sağlayan bir manifolddur. $L$, $K \times [0, 1]$'in kapalı bir alt kümesidir, bu yüzden kompakttır.
:::

::: proof (Adım 3. $M$'nin bir yönlendirmesi olmadan işaretler)
$q = (x, t) \in L$ olsun. Bir haritada $F_s$'nin $q$'daki türevi, $T_xM \oplus \mathbb{R} \partial_t$'den $T_xM$ üzerine örten, çekirdeği $T_qL$ olan bir $D$ dönüşümüdür. $F_s(q) = \mathbf{0}$ olduğu için bu dönüşüm haritaya bağlı değildir. $T_xM$'nin bir yönlendirmesini seçelim. @def:oint-preimage-orientation içindeki gibi, $D$, $T_qL$'nin her $H$ tümleyenini yönlendirir ve $T_qL$'yi $H \oplus T_qL = T_xM \oplus \mathbb{R}\partial_t$ ile yönlendiririz. $T_xM$'nin öbür yönlendirmesi $H$'nin yönlendirmesini ve toplamın yönlendirmesini değiştirir, bu yüzden $T_qL$'ninki aynı kalır. $M$'nin yönlendirilebilir olmasının gerekmemesinin nedeni budur. O hâlde $L$, boyutu $1$ olan yönlendirilmiş kompakt bir manifolddur.

$L$'nin bir $q$ uç noktasında $A$, $W_1$'in ya da $W_0$'ın $x$'teki türevi olsun ve $e$, $T_qL$'nin pozitif bir vektörü olsun. $D|_H = A$ olmak üzere $H = T_xM$ alabiliriz. O hâlde $H$, $T_xM$'nin yönlendirmesini ancak ve ancak $\det A > 0$ ise taşır ve $dt(e)$'nin işareti $\det A$'nın işaretidir, yani $x$'in indisidir. $t = 1$'de $\partial_t$ vektörü $X$'in dışına, $t = 0$'da ise $X$'in içine doğrudur. O hâlde $q$'nun $\partial L$'nin bir noktası olarak işareti $\operatorname{ind}_x(W_1)$ ya da $-\operatorname{ind}_x(W_0)$'dır. @eq:oint-sum-zero gereğince iki indis toplamı eşittir ve Adım 1, $V_0$ ve $V_1$ için iddiayı verir.
:::

$M$'nin sınırı yoksa toplam, sonlu sayıda sıfırı olan bütün alanlar için aynıdır. Bu, $M$'ye ait bir sayıdır. Örnekler bunun hangi sayı olduğunu düşündürür: küre için $2$, simit için $0$. $M$, $\mathbb{R}^m$ içinde kompakt bir bölge ise @lem:oint-direction gereğince toplam, $V/|V|$'nin $\partial M$ üzerindeki derecesidir.

::: check chk:oint-index
1. Boyutu $m$ olan bir manifoldda $V$'nin indisi $i$ ise $-V$'nin sıfırının indisi nedir?
2. Kapalı disk üzerindeki bir alan birim çember üzerinde $z^3$'e eşittir ve yalnızca yozlaşmamış sıfırları vardır. Sıfırların sayısı en az kaç olabilir? Bir örnek verin.
3. $\mathbb{C}$ üzerindeki $z^2$ alanı, $z = \infty$ yakınında $w = 1/z$ koordinatıyla yazılıyor. Hangi alanı elde ederiz ve bu alanın $w = 0$'da bir sıfırı var mıdır? Burada bir $a(z)\partial_z$ alanı $-w^2 a(1/w) \partial_w$ olur.
:::
