---
title: "Simetrik uzaylar"
source: content/G8-riemannian-geometry/11-symmetric-spaces/02-rsym-definition.md
source_hash: "4a2f0721"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:rsym-symmetric-space (Simetrik uzay)
$M$ bağlantılı bir Riemann manifoldu ve $p \in M$ olsun. $s_p(p) = p$ ve $d(s_p)_p = -1$ olan bir $s_p \colon M \to M$ izometrisine *$p$'deki simetri* denir. Noktalarının her birinde bir simetrisi olan bağlantılı bir Riemann manifolduna **simetrik uzay** (symmetric space) denir.
:::

Bir izometri, tek bir noktadaki değerinden ve türevinden bilinir (@thm:rgeo-isometry-rigidity). Demek ki $p$'de en çok bir simetri vardır ve $s_p \circ s_p = \mathrm{id}$'dir. $M$'nin her $\varphi$ izometrisi için
$$ \varphi \circ s_p \circ \varphi^{-1} = s_{\varphi(p)} , $$ {#eq:rsym-conjugate}
çünkü sol tarafın sabit noktası $\varphi(p)$'dir ve oradaki türevi $-1$'dir. Bir izometri jeodezikleri jeodeziklere götürür, dolayısıyla
$$ s_p(\exp_p v) = \exp_p(-v) $$ {#eq:rsym-exp}
eşitliği, $\exp_p$'nin $v$'de tanımlı olduğu her durumda geçerlidir.

::: theorem thm:rsym-homogeneous (Simetrik uzaylar homojendir)
Bir $M$ simetrik uzayı tamdır ve bütün $x, y \in M$ için $\varphi(x) = y$ olan bir $\varphi$ izometrisi vardır.
:::

::: proof
$\gamma \colon [0, b) \to M$, $b < \infty$ ile bir jeodezik olsun. $\frac{b}{2} < t_0 < b$ olan bir $t_0$ seçin ve $s$, $\gamma(t_0)$'daki simetri olsun. $c(t) = s(\gamma(2t_0 - t))$ eğrisi $(2t_0 - b, 2t_0]$ üzerinde bir jeodeziktir. $c(t_0) = \gamma(t_0)$ ve $c'(t_0) = ds(-\gamma'(t_0)) = \gamma'(t_0)$'dır. Demek ki $c$, $\gamma$'yı $2t_0 > b$ anına kadar sürdürür. Dolayısıyla her jeodezik bütün zamanlar için tanımlıdır ve @thm:hori-hopf-rinow gereğince $M$ tamdır.

$x \ne y$ olsun. Aynı teorem gereğince $x$'ten $y$'ye bir en kısa jeodezik vardır. $m$ onun orta noktası olsun. @eq:rsym-exp gereğince $m$'deki simetri $x$'i $y$'ye götürür.
:::

Demek ki bir simetrik uzay [[homogeneous-riemannian-manifold|homojen]] bir manifolddur. Karşıtı yanlıştır: @ex:rsym-lens simetrik olmayan homojen bir uzay verir.

## Bir jeodezik boyunca hareket etmek

$\mathbb{R}^n$'de noktalara göre iki yansıma bir öteleme verir: $2q - (2p - x) = x + 2(q - p)$. Aynısını bir jeodezik boyunca yapıyoruz.

::: definition def:rsym-transvection (Transveksiyon)
$M$ bir simetrik uzay ve $\gamma \colon \mathbb{R} \to M$ sabit olmayan bir jeodezik olsun. $t \in \mathbb{R}$ için $\tau_t = s_{\gamma(t/2)} \circ s_{\gamma(0)}$ izometrisine $\gamma$ boyunca bir **simetrik uzayın transveksiyonu** (transvection of a symmetric space) denir.
:::

@fig:rsym-transvection iki adımı ve hareketi gösterir.

::: figure fig:rsym-transvection {fig=g8-rsym-transvection width=1.0}
Hiperbolik düzlemin $\gamma$ jeodeziği boyunca bir transveksiyonu. (a) $t = 1.6$ için, $\gamma(0)$'daki bayrak, onun $s_{\gamma(0)}$ altındaki görüntüsü (açık renkli) ve sonra $s_{\gamma(t/2)}$ altındaki görüntü. (b) Bayrağın $t = -1.6, 0, 1.6$ için $\tau_t$ altındaki görüntüleri ve üç noktanın yörüngeleri. Yalnızca $\gamma$ yörüngesi bir jeodeziktir.
:::

::: proposition prop:rsym-transvection (Transveksiyonlar)
$\tau_t$'ler $\gamma$ boyunca transveksiyonlar olsun.

1. $\tau_t(\gamma(s)) = \gamma(s + t)$'dir ve $\tau_t$'nin $\gamma(s)$'deki türevi, $\gamma$ boyunca $\gamma(s)$'den $\gamma(s + t)$'ye paralel taşımadır.
2. $\tau_s \circ \tau_t = \tau_{s + t}$'dir ve $(t, x) \mapsto \tau_t(x)$ pürüzsüzdür. Bu akışın $X$ hızı, $\gamma$ boyunca $X = \gamma'$ ve $\nabla X = 0$ olan bir Killing alanıdır.
:::

::: proof
*Madde 1.* @eq:rsym-exp gereğince $s_{\gamma(a)}(\gamma(s)) = \gamma(2a - s)$'dir. Demek ki $\tau_t(\gamma(s)) = s_{\gamma(t/2)}(\gamma(-s)) = \gamma(s + t)$'dir. $E$, $\gamma$ boyunca paralel bir alan olsun. Bir izometri paralel alanları paralel alanlara götürür. Demek ki $s \mapsto d(s_{\gamma(a)}) E(s)$, $s \mapsto \gamma(2a - s)$ boyunca paraleldir ve $s = a$'da $-E(a)$'dır. Dolayısıyla $d(s_{\gamma(a)}) E(s) = -E(2a - s)$'dir. Böyle iki adım $d\tau_t E(s) = E(s + t)$ verir.

*Madde 2, grup kuralı.* Madde 1 gereğince $\tau_s \circ \tau_t$ ve $\tau_{s + t}$ izometrilerinin $\gamma(0)$'daki değerleri ve türevleri aynıdır. Demek ki eşittirler.

*Pürüzsüzlük.* $\tau_t(x)$ ve $d(\tau_t)_x$, $t$'ye pürüzsüz olarak bağlıysa $x \in M$'ye iyi diyelim. Madde 1 gereğince $\gamma(0)$ noktası iyidir. $x$ iyi ise ve $B$, $x$ çevresinde bir normal yuvar ise $\tau_t(\exp_x w) = \exp_{\tau_t(x)}(d(\tau_t)_x w)$, $(t, w)$'ye göre pürüzsüzdür; dolayısıyla $\tau$, $\mathbb{R} \times B$ üzerinde pürüzsüzdür ve $B$'nin bütün noktaları iyidir. Homojenlik gereğince bütün noktaların çevresinde yarıçapı aynı olan normal yuvarlar vardır. Demek ki iyi noktaların kümesi hem açık hem kapalıdır ve $M$'dir.

*Alan.* $\tau$ akışı izometrilerden oluşur, dolayısıyla $X$ bir Killing alanıdır ve madde 1 gereğince $X_{\gamma(s)} = \gamma'(s)$'dir. $v \in T_{\gamma(s)}M$ olsun ve $c$, $c'(0) = v$ olan bir eğri olsun. @eq:lcc-symmetry gereğince $t = u = 0$'da $\nabla_v X = D_u \partial_t \tau_t(c(u)) = D_t \partial_u \tau_t(c(u)) = D_t \, d\tau_t(v)$'dir. $t \mapsto d\tau_t(v)$ paralel olduğundan bu $0$'dır.
:::

Demek ki bir jeodezik boyunca paralel taşıma, uzayın tamamının bir hareketinin türevidir.

## İki örnek ailesi

::: example ex:rsym-group (Kompakt gruplar)
$G$, iki yanlı değişmez bir metriği olan bağlantılı bir Lie grubu olsun. Her kompakt bağlantılı Lie grubunun böyle bir metriği vardır (@prop:rmet-biinvariant). $s_e(x) = x^{-1}$ ters alma dönüşümünün $e$'deki türevi $-1$'dir. $h \in G$ için $x^{-1} = h^{-1} (x h^{-1})^{-1}$'dir. Demek ki $s_e$'nin $h$'deki türevi sırasıyla bir sağ ötelemenin türevi, sonra $T_eG$ üzerinde $-1$, sonra bir sol ötelemenin türevidir. Dolayısıyla $s_e$ bir izometridir. $g$'deki simetri $s_g(x) = g \, x^{-1} g$'dir. $\nabla_X X = \frac{1}{2}[X, X] = 0$ olduğundan $\gamma(t) = \exp(tX)$ eğrisi bir jeodeziktir (@prop:lcc-biinvariant). Onun boyunca transveksiyonlar $\tau_t(x) = \exp(\frac{t}{2}X) \, x \exp(\frac{t}{2}X)$'tir.
:::

::: example ex:rsym-cpn (Karmaşık projektif uzay)
$\mathrm{U}(n + 1)$ grubu $\mathbb{C}P^n$ üzerinde izometrilerle etki eder ve her noktayı başka her noktaya götürür. $p = [1 : 0 : \dots : 0]$ olsun. $\operatorname{diag}(1, -1, \dots, -1)$ köşegen matrisi, $z \in \mathbb{C}^n$ ile $[1 : z] \mapsto [1 : -z]$ dönüşümünü verir. Demek ki bu, $p$'deki simetridir ve $\mathbb{C}P^n$ bir simetrik uzaydır. Sabit noktaları $p$ ile bütün $[0 : z]$ noktalarıdır; bu ikinciler bir $\mathbb{C}P^{n-1}$ oluşturur.
:::

Bir simetrinin $p$'den başka sabit noktaları olabilir, ama @eq:rsym-exp gereğince $p$ bunların arasında her zaman yalıtılmıştır.

::: check chk:rsym-definition
1. @thm:rsym-homogeneous teoreminin ispatı $t_0 > \frac{b}{2}$'yi nerede kullanır?
2. $\mathbb{R}^2$'nin açık bir yuvarı bir simetrik uzay mıdır?
3. $\gamma$ ekvator ise $S^2$ üzerinde $\tau_t$ nedir? Hangi $t$'ler için $\tau_t = \mathrm{id}$'dir?
:::
