---
title: Sabit noktalar ve sıfırlar
source: content/G9-differential-topology/04-oriented-intersection/07-oint-poincare-hopf.md
source_hash: "37d73830"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f \colon M \to M$ dönüşümünün bir sabit noktası, $f$'nin grafiğinin köşegenle buluştuğu bir noktadır. Bir vektör alanının bir sıfırı, alanın akışının bir sabit noktasıdır. Böylece bir kesişim sayısı her ikisini de sayar ve kohomoloji bu sayıyı hesaplar.

## Köşegenin sınıfı

$M$, boyutu $m \geq 1$ olan, sınırı olmayan, kompakt, bağlantılı ve yönlendirilmiş bir manifold olsun. $M \times M$ manifoldu çarpım yönlendirmesini, $\Delta$ köşegeni de $M$'nin yönlendirmesini taşır. de Rham kohomolojisi için $H^q(M)$ yazarız. $a_1, a_2, \dots$, $H^*(M)$'nin bir tabanı olsun; burada $a_i$'nin derecesi $q_i$'dir. Poincaré dualitesi (@prop:drc-poincare-duality) gereğince bir $b_1, b_2, \dots$ dual tabanı vardır; burada $b_j$'nin derecesi $m - q_j$'dir ve şu sağlanır:
$$ \int_M a_i \wedge b_j = \delta_{ij} . $$ {#eq:oint-dual-basis}
Farklı $q_i \neq q_j$ dereceleri için $a_i \wedge b_j$ formunun derecesi $m$ değildir ve integral tanım gereği $0$'dır. $\pi_1, \pi_2 \colon M \times M \to M$ izdüşümler olsun. $M$ manifoldu, @thm:pou-triangulation gereğince sonlu bir CW kompleksidir. Bölüm 6, böyle bir kompleksin homotopi tipini üçgenleme kullanmadan verir. Künneth formülü (@thm:cup-kunneth) ve de Rham teoremi (@thm:drc-de-rham) gereğince $\pi_1^*a_k \wedge \pi_2^*b_l$ çarpımları $H^*(M \times M)$'nin bir tabanıdır. Bu tabanda şu geçerlidir:
$$ [\eta_\Delta] = \sum_i (-1)^{q_i m} \, \pi_1^* b_i \wedge \pi_2^* a_i . $$ {#eq:oint-diagonal-class}

Bu formülü kontrol edelim. @prop:oint-dual-form gereğince, @eq:oint-dual-rule kuralını derecesi $m$ olan $\omega = \pi_1^*a_k \wedge \pi_2^*b_l$ formları için, yani $q_k = q_l = q$ için kontrol etmek yeterlidir. Köşegen üzerinde her iki izdüşüm de $M$'nin özdeşliğidir. Buna göre $\int_\Delta \omega = \int_M a_k \wedge b_l = \delta_{kl}$ olur. Öbür tarafta şu vardır:
$$ \pi_1^* b_i \wedge \pi_2^* a_i \wedge \pi_1^*a_k \wedge \pi_2^*b_l = (-1)^{q_i q} \, \pi_1^*(b_i \wedge a_k) \wedge \pi_2^*(a_i \wedge b_l) . $$
$M \times M$ üzerindeki integral $(-1)^{q_i q} \int_M b_i \wedge a_k \int_M a_i \wedge b_l$ olur. Bu, $i \neq l$ için $0$'dır. $i = l$ için $q_i = q$ ve $b_i \wedge a_k = (-1)^{(m - q)q} a_k \wedge b_i$ olur, bu yüzden integral $(-1)^{q^2 + (m - q)q} \delta_{kl} = (-1)^{qm} \delta_{kl}$'dir. @eq:oint-diagonal-class içindeki $(-1)^{q_i m}$ çarpanı bunu, kuralın istediği gibi $\delta_{kl}$ yapar.

## Sabit noktaları saymak

Pürüzsüz bir $f$ dönüşümünün bir $x$ sabit noktası, $\det(1 - df_x) \neq 0$ ise, yani $1$ sayısı $df_x \colon T_xM \to T_xM$ dönüşümünün bir özdeğeri değilse yozlaşmamıştır. $L(f)$ Lefschetz sayısı, $f$'nin homoloji grupları üzerindeki izlerinin alterne toplamıdır (@def:lef-number). $L(f)$'nin, $f$'nin sabit noktalarını işaretleriyle saydığını söyleyen sonuca **Lefschetz sabit nokta formülü** (Lefschetz fixed point formula) denir.

::: theorem thm:oint-lefschetz-count (Lefschetz sabit nokta formülü) {lean="none: Mathlib has no Lefschetz number and no intersection theory"}
$M$, boyutu $m \geq 1$ olan, sınırı olmayan, kompakt, bağlantılı ve yönlendirilmiş bir manifold olsun. $f \colon M \to M$ sürekli olsun ve grafik dönüşümü $\gamma_f(x) = (x, f(x))$ olsun.

1. $I(\gamma_f, \Delta) = L(f)$.
2. $f$ pürüzsüzse ve bütün sabit noktaları yozlaşmamışsa, bu noktalar sonlu sayıdadır ve şu geçerlidir:
$$ \sum_{f(x) = x} \operatorname{sign} \det(1 - df_x) = L(f) . $$ {#eq:oint-lefschetz}
:::

::: proof
1. Her iki taraf da yalnızca $f$'nin homotopi sınıfına bağlıdır, bu yüzden $f$ pürüzsüz olsun. @thm:oint-intersection-form ve @eq:oint-diagonal-class gereğince şu geçerlidir:
$$ I(\gamma_f, \Delta) = \int_M \gamma_f^* \eta_\Delta = \sum_i (-1)^{q_i m} \int_M b_i \wedge f^* a_i . $$
$f^*a_i = \sum_j c_{ji} a_j$ olsun; burada yalnızca $q_j = q_i$ olan $j$'ler bulunur. O zaman $\int_M b_i \wedge f^*a_i = c_{ii} (-1)^{(m - q_i) q_i}$ olur. $(-1)^{q_i m + (m - q_i) q_i}$ işareti $(-1)^{q_i}$'dir. Buna göre toplam $\sum_q (-1)^q \operatorname{tr}(f^* | H^q(M))$ olur. $H^q(M)$ uzayı $H_q(M; \mathbb{R})$'nin dualidir ve $f^*$, $f_*$'ın devriğidir (@thm:drc-de-rham, @thm:coh-uct). Bu yüzden izler $f_*$'ın izleridir, $\mathbb{Q}$ üzerinde de böyledir, ve toplam $L(f)$'dir.

2. $A = df_x$, $T_xM$'nin pozitif bir tabanında yazılmış olsun. @eq:oint-sign gereğince $\gamma_f$ ile $\Delta$'nın $x$'teki kesişmesinin işareti şunun işaretidir:
$$ \det \begin{pmatrix} I & I \\ A & I \end{pmatrix} = \det \begin{pmatrix} I & I \\ 0 & I - A \end{pmatrix} = \det (I - A) . $$ {#eq:oint-graph-det}
Buna göre $\gamma_f \pitchfork \Delta$, ancak ve ancak bütün sabit noktalar yozlaşmamışsa geçerlidir. @eq:oint-lefschetz eşitliğinin sol tarafı $I(\gamma_f, \Delta)$'dır.
:::

@thm:lef-lefschetz sonucu, $L(f) \neq 0$ ise $f$'nin bir sabit noktası olduğunu söyler. Sabit noktaları yozlaşmamış olan pürüzsüz bir dönüşüm için artık bu noktaların işaretleriyle kaç tane olduğunu biliyoruz.

::: example ex:oint-fixed-points (Üç dönüşüm)
*$S^2$'nin bir dönmesi*, $2\pi$'nin katı olmayan bir $s$ açısıyla yapılırsa iki kutbu sabit bırakır. Bir kutupta $df$, $\pm s$ kadar dönmedir ve $\det(1 - df) = 2 - 2\cos s > 0$ olur. Toplam $2$'dir ve $L = 1 + 1 = 2$'dir.

*$T^2$'nin, matrisi $A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ olan dönüşümü.* Burada $\det(1 - A) = (-1) \cdot 0 - 1 = -1$ olur. @thm:lef-torus gereğince tek bir sabit nokta vardır: işareti $-1$ olan $\mathbf{0}$ noktası. $H_0$, $H_1$, $H_2$ üzerindeki izler $1$, $3$, $1$'dir, bu yüzden $L = 1 - 3 + 1 = -1$ olur.

*$S^1$'in $z \mapsto z^d$ dönüşümü.* İzler $1$ ve $d$'dir, bu yüzden $L = 1 - d$ olur. $d \neq 1$ için $|d - 1|$ sabit nokta vardır ve bunlarda $df = d$'dir. Her birinin işareti $1 - d$'nin işaretidir.
:::

## Bir alanın akışı

$V$, sınırı olmayan kompakt bir manifold üzerinde pürüzsüz bir alan, $\theta_t$ de onun bütün $t$'ler için tanımlı olan akışı olsun (@thm:vff-compact-complete). $V$'nin bir sıfırı, her $\theta_t$'nin bir sabit noktasıdır. Periyodu $t$ olan kapalı bir yörünge de $\theta_t$'nin sabit noktalarından oluşur, ama küçük $t \neq 0$ için böyle yörüngeler yoktur. @fig:oint-flow en küçük örneği gösterir.

::: figure fig:oint-flow {fig=g9-oint-flow width=0.95}
(a) $\mathbb{R}/\mathbb{Z}$ çemberi üzerinde $v(x) = \frac{1}{2\pi}\sin(2\pi x)$ alanı. Alan $0$'dan ayrılır ve $\frac{1}{2}$'ye gider. (b) $\theta_{-t}$'nin $t = 0.8$ için $\Gamma$ grafiği, $\Delta$ köşegeniyle yalnızca iki sıfırda buluşur. $0$'da $\Gamma$'nın eğimi $1$'den küçüktür, bu yüzden $1 - \theta_{-t}' > 0$ olur. $\frac{1}{2}$'de eğim $1$'den büyüktür. İşaretler indislerdir.
:::

::: lemma lem:oint-short-time (Kısa bir süre için akışın sabit noktaları) {lean="none: Mathlib has no index of a zero of a vector field"}
$M$, boyutu $m \geq 1$ olan, sınırı olmayan kompakt bir manifold, $V$ de bütün sıfırları yozlaşmamış olan, akışı $\theta_t$ olan pürüzsüz bir alan olsun. Öyle bir $\varepsilon > 0$ vardır ki

1. $0 < |t| < \varepsilon$ için $\theta_t$'nin sabit noktaları tam olarak $V$'nin sıfırlarıdır;
2. $0 < t < \varepsilon$ ve her $p$ sıfırı için $\det \bigl( 1 - d(\theta_{-t})_p \bigr)$'nin işareti $\operatorname{ind}_p(V)$'dir.
:::

::: proof
$x_0 \in M$ olsun ve $x_0$'daki bir haritada çalışalım. Küçük $|t|$ ve $x_0$'a yakın $x$ için şu geçerlidir:
$$ \theta_t(x) - x = \int_0^1 \frac{\partial}{\partial s} \theta_{st}(x) \, ds = t \, G(t, x) , \qquad G(t, x) = \int_0^1 V(\theta_{st}(x)) \, ds . $$ {#eq:oint-quotient}
$G$ fonksiyonu pürüzsüzdür ve $G(0, x) = V(x)$'tir. $t \neq 0$ için $x$ noktası, ancak ve ancak $G(t, x) = \mathbf{0}$ ise $\theta_t$ altında sabittir.

*Bir $p$ sıfırının yakınında.* $(t, x) \mapsto (t, G(t, x))$ dönüşümünün $(0, p)$'deki türevi tersinirdir, çünkü $dV_p$ tersinirdir. Bu yüzden dönüşüm $|t| < \varepsilon_p$ ve bir $O_p$ komşuluğundaki $x$ için birebirdir (@thm:tgt-inverse-function). Bütün bu $t$'ler için $G(t, p) = \mathbf{0}$'dır, bu yüzden başka hiçbir $x \in O_p$ için $G(t, x) = \mathbf{0}$ olmaz.

*Sıfırlardan uzakta.* $V(x_0) \neq \mathbf{0}$ ise $(0, x_0)$'a yakın bütün $(t, x)$ için $G(t, x) \neq \mathbf{0}$ olur. $M \setminus \bigcup_p O_p$ kümesi kompakttır, bu yüzden böyle komşulukların sonlu sayıda olanı onu örter. Sıfırlar da sonlu sayıdadır, bu yüzden madde 1 için ortak bir $\varepsilon$ vardır.

*İşaret.* @eq:oint-quotient eşitliğinin, $t$ yerine $-t$ yazılmış hâlinin $p$ noktasında türevini alalım. Bu, $1 - d(\theta_{-t})_p = t \, D_xG(-t, p)$ verir. Determinant $t^m \det D_xG(-t, p)$'dir. Küçük $t > 0$ için bunun işareti $\det D_xG(0, p) = \det dV_p$'nin işaretidir, bu da @lem:oint-index-diffeo gereğince indistir.
:::

Doğru zaman $-t$'dir. $t > 0$ zamanı için $\det(1 - d\theta_t)$'nin işareti $(-1)^m \operatorname{ind}_p(V)$'dir.

## Poincaré ve Hopf'un teoremi

Şimdi formülü bir vektör alanının akışına uygulayalım. Elde edilen sonuca **manifoldlar için Poincaré-Hopf teoremi** (Poincaré-Hopf theorem for manifolds) denir.

::: theorem thm:oint-poincare-hopf (Manifoldlar için Poincaré-Hopf teoremi) {lean="none: Mathlib has no index of a zero of a vector field"}
$M$ sınırı olmayan kompakt bir manifold, $V$ de $M$ üzerinde sonlu sayıda sıfırı olan sürekli bir vektör alanı olsun. O zaman şu geçerlidir:
$$ \sum_{V(p) = 0} \operatorname{ind}_p(V) = \chi(M) . $$ {#eq:oint-poincare-hopf}
:::

::: proof
$m = 0$ için her iki taraf da nokta sayısıdır. $m \geq 1$ olsun. Her iki taraf da bileşenler üzerinde toplamsaldır, bu yüzden $M$ bağlantılı olsun. @thm:pou-triangulation gereğince $\chi(M)$ tanımlıdır ve @prop:lef-homotopy-invariance gereğince $L(\mathrm{id}_M)$'ye eşittir.

*$M$ yönlendirilebilir.* @thm:oint-index-sum ispatının Adım 1'i, sıfırları yozlaşmamış olan ve indisleri aynı toplamı veren pürüzsüz bir alan verir. Bu yüzden $V$ böyle bir alan olsun ve @lem:oint-short-time içindeki gibi $0 < t < \varepsilon$ olan bir $t$ seçelim. $\theta_{-t}$ dönüşümü, $\theta_{-st}$, $s \in [0, 1]$ aracılığıyla özdeşliğe homotoptur. Buna göre şu geçerlidir:
$$ \chi(M) = L(\theta_{-t}) = \sum_{\theta_{-t}(p) = p} \operatorname{sign} \det \bigl( 1 - d(\theta_{-t})_p \bigr) = \sum_{V(p) = 0} \operatorname{ind}_p(V) . $$

*$M$ yönlendirilebilir değil.* $\pi \colon \widetilde{M} \to M$ yönlendirme çift örtüsü olsun (@prop:stk-double-cover). Bu, kompakt ve yönlendirilmiş bir manifolddur ve $\pi$ bir yerel difeomorfizmadır. $\widetilde{V}(q) = d\pi_q^{-1}(V(\pi(q)))$ alanının, $V$'nin her $p$ sıfırının üzerinde iki sıfırı vardır ve @lem:oint-index-diffeo gereğince her ikisinin indisi de $\operatorname{ind}_p(V)$'dir. Bu yüzden $V$ için toplamın iki katı $\widetilde{V}$ için toplamdır, bu da $\chi(\widetilde{M})$'dir. @prop:cell-covering-euler gereğince $\chi(\widetilde{M}) = 2\chi(M)$ olur.
:::

Yönlendirilmiş yüzeyler için bu, G3'ün bir teoremidir. G5 bir sonucu genel olarak ispatlar: $\chi(M) \neq 0$ olan kapalı bir manifoldun sıfırsız bir alanı yoktur (@thm:lef-euler). Artık sonlu sayıda sıfırı olan her alan $\chi(M)$'yi hesaplar.

## Sıfırsız alanlar

$\chi(M) = 0$ ise bir alanın sıfırları yine de bulunabilir, ama indisleri birbirini götürür. Derece teoremi bu sıfırları kaldırmamızı sağlar.

::: theorem thm:oint-hopf-field (Sıfırsız alanlar) {lean="none: Mathlib has no index of a zero of a vector field"}
$M$, boyutu $m \geq 1$ olan, sınırı olmayan, kompakt ve bağlantılı bir manifold olsun. O zaman $M$'nin sıfırsız, pürüzsüz bir vektör alanı ancak ve ancak $\chi(M) = 0$ ise vardır.
:::

::: proof
Sıfırsız bir alan varsa @thm:oint-poincare-hopf gereğince $\chi(M) = 0$ olur. Şimdi $\chi(M) = 0$ olsun. $m = 1$ için manifold bir çemberdir ve $\partial_\theta$ alanını taşır. $m \geq 2$ olsun. @thm:oint-index-sum ispatının Adım 2'sindeki gibi, her $x$'te $T_xM$'yi geren pürüzsüz $w_i$ alanları seçelim. @thm:trnv-parametric gereğince bir $V = \sum_i s_i w_i$ alanı sıfır kesitine transversaldir, bu yüzden sıfırları yozlaşmamıştır. @lem:oint-move-points gereğince $M$'nin, bütün sıfırları bir haritadaki kapalı bir $B$ yuvarının içine getiren bir $\phi$ difeomorfizması vardır. $V$'nin yerine, indisleri aynı olan $\phi_*V$ alanını koyalım. Bu alan $B$ üzerinde bir $v \colon B \to \mathbb{R}^m$ dönüşümüdür. @lem:oint-direction gereğince $v/|v|$'nin $\partial B$ üzerindeki derecesi indislerin toplamıdır, bu da $\chi(M) = 0$'dır. Bu yüzden, @thm:oint-hopf-degree ispatının Adım 1'indeki gibi, sıfırı olmayan ve $\partial B$ üzerinde $g = v$ olan sürekli bir $g \colon B \to \mathbb{R}^m$ dönüşümü vardır. $B$ üzerinde $g$, $B$ dışında $V$ olan alan süreklidir ve sıfırı yoktur. Uzunluğunun $M$ üzerinde pozitif bir minimumu vardır. Bu yüzden ona yeterince yakın olan pürüzsüz bir alanın da sıfırı yoktur.
:::

Boyut $0$ iken yalnızca sıfır alanı vardır ve $\chi(M) > 0$'dır. Buna göre bütün kapalı bağlantılı yüzeyler içinde yalnızca simidin ve Klein şişesinin sıfırsız bir alanı vardır. Boyutu tek sayı olan her kapalı manifoldun, @prop:pdual-odd-euler gereğince böyle bir alanı vardır. $S^1$ ve $S^3$ için bu alanı açıkça yazabiliriz; genel bir $3$-manifold için teorem onu formülsüz verir.

::: check chk:oint-poincare-hopf
1. Kapalı bir yüzey üzerindeki bir alanın, indisleri $2$, $-1$ ve $-3$ olan üç sıfırı var. Hangi yüzeyler mümkündür?
2. @fig:oint-flow içindeki çember üzerindeki alanın toplamı neden $0$'dır ve @eq:oint-lefschetz bu alanın akışı için ne söyler?
3. Derecesi $1$ olan, sabit noktası olmayan bir $f \colon S^2 \to S^2$ dönüşümü var mıdır? Peki derecesi $-1$ olan?
:::
