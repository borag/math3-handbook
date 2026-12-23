---
title: "Simetri"
source: content/G8-riemannian-geometry/01-riemannian-metrics/07-rmet-symmetry.md
source_hash: "8f7bd6df"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir küre, noktalarının her birinden ve her yönde aynı görünür. Bir silindir her noktadan aynı görünür, ama çevresi boyunca olan yön ile ekseni boyunca olan yön farklıdır.

::: definition def:rmet-homogeneous (Homojen ve izotrop manifoldlar)
Bir $M$ Riemann manifolduna, bütün $p, q \in M$ için $M$'nin $\varphi(p) = q$ olan bir $\varphi$ izometrisi varsa **homojen Riemann manifoldu** (homogeneous Riemannian manifold) denir. Her $p \in M$ ve bütün $u, v \in T_pM$ birim vektörleri için $\varphi(p) = p$ ve $d\varphi_p u = v$ olan bir $\varphi$ izometrisi varsa ona **izotrop Riemann manifoldu** (isotropic Riemannian manifold) denir.
:::

Homojen bir manifold üzerinde tek bir noktada hesap yapmak yeter.

::: proposition prop:rmet-models-symmetric (Modeller homojen ve izotroptur)
$M$; $\mathbb{R}^n$, $S^n$ ya da $\mathbb{H}^n$ olsun. Herhangi iki $p, q \in M$ noktası ve $T_pM$'nin herhangi bir $(u_i)$ ortonormal tabanı ile $T_qM$'nin herhangi bir $(v_i)$ ortonormal tabanı için, $\varphi(p) = q$ ve her $i$ için $d\varphi_p u_i = v_i$ olan bir $\varphi$ izometrisi vardır.
:::

::: proof
Sabit tutulan tek bir $p$ noktasını ve sabit tutulan tek bir $(u_i)$ tabanını almak yeter, çünkü bir tersle bileşke alabiliriz. $\mathbb{R}^n$ için $p = 0$'ı ve standart tabanı alın. $A$, sütunları $v_i$ olan matris olmak üzere $x \mapsto Ax + q$ dönüşümü bir izometridir.

$S^n$ için $p = e_{n+1}$ ve $u_i = e_i$ alın. Sütunları $v_1, \dots, v_n, q$ olan $A$ matrisi ortogonaldir, çünkü $T_qS^n = q^\perp$'dir. Demek ki $x \mapsto Ax$, $S^n$'nin bir izometrisidir.

$\mathbb{H}^n$ için aynı $p$, $u_i$ ve $A$'yı alın. Sütunlar $\langle v_i, v_j \rangle_{\mathrm{L}} = \delta_{ij}$, $\langle v_i, q \rangle_{\mathrm{L}} = 0$ ve $\langle q, q \rangle_{\mathrm{L}} = -1$'i sağlar. Demek ki $A$, $\langle \cdot, \cdot \rangle_{\mathrm{L}}$'yi korur ve hiperboloidi kendisine gönderir. Bağlantılı olan üst kanadı, $Ae_{n+1} = q$'nun kanadının, yani üst kanadın içine gönderir. Aynısı $A^{-1}$ için de geçerlidir. Demek ki $A$, $\mathbb{H}^n$'nin bir izometrisini verir.
:::

::: example ex:rmet-hyperbolic-distance (Hiperbolik uzayda uzaklık)
$x, y \in \mathbb{H}^n$ için $\cosh d(x, y) = -\langle x, y \rangle_{\mathrm{L}}$'dir. Son ispatın $A$ izometrileri iki tarafı da korur, dolayısıyla $x = e_{n+1}$ alabiliriz. O zaman @eq:rmet-hyperbolic-polar gereğince $r = d(x, y)$ ile $y = (\sinh r \, \omega, \cosh r)$'dir ve $-\langle x, y \rangle_{\mathrm{L}} = \cosh r$'dir.

$x$ ve $y$, yuvarın $a, b$ noktalarına karşılık gelsin. @eq:rmet-sigma-inverse gereğince
$$ -\langle x, y \rangle_{\mathrm{L}} = \frac{(1 + |a|^2)(1 + |b|^2) - 4 a \cdot b}{(1 - |a|^2)(1 - |b|^2)} = 1 + \frac{2 |a - b|^2}{(1 - |a|^2)(1 - |b|^2)} . $$
$p = \kappa(a)$ ve $q = \kappa(b)$ olsun. Kare alarak $|\iota(z) - \iota(w)| = \frac{2|z - w|}{|z| |w|}$ olduğunu görürüz, dolayısıyla $|p - q| = \frac{2|a - b|}{|a + e| |b + e|}$'dir. @eq:rmet-kappa-height yükseklikleriyle yarı uzayda şunu elde ederiz:
$$ d(p, q) = \operatorname{arcosh} \Big( 1 + \frac{|p - q|^2}{2 p_n q_n} \Big) . $$ {#eq:rmet-half-space-distance}
$p = (-1, 1)$ ve $q = (1, 1)$ için bu, $\operatorname{arcosh} 3 = 1.76275$'tir.
:::

$n \ge 2$ olan bir $\mathbb{R}^n/\Lambda$ düz simidi, ötelemeler sayesinde homojendir, ama izotrop değildir. $q(0)$'ı sabit bırakan bir izometrinin oradaki diferansiyeli, @prop:rmet-flat-tori ispatı gereğince, $A\Lambda = \Lambda$ olan bir $A \in O(n)$'dir. Böyle $A$'lardan yalnızca sonlu çoklukta vardır, çünkü $\Lambda$'nın, uzunluğu $v_i$'lerinkine eşit olan yalnızca sonlu çoklukta vektörü vardır.

## Lie grupları üzerinde metrikler

$G$, birim elemanı $e$ olan bir Lie grubu olsun. $G$ üzerindeki bir metriğe, bütün $L_g$ sol ötelemeleri izometriyse sol değişmez denir. $T_eG$ üzerindeki her iç çarpım, her $d(L_g)_e$'yi $T_eG$'den $T_gG$'ye bir izometri yapan tek bir sol değişmez metriğe genişler. Bu metrik pürüzsüzdür, çünkü sol değişmez alanlardan oluşan bir çatıdaki (@prop:lgp-orientable) bileşenleri sabittir. Böyle bir metrikle $G$ homojendir.

::: definition def:rmet-biinvariant (İki yanlı değişmez metrik)
Bir Lie grubu üzerinde **iki yanlı değişmez metrik** (bi-invariant metric), bütün sol ötelemeleri ve bütün sağ ötelemeleri izometri yapan bir Riemann metriğidir.
:::

$h \in G$ için $\operatorname{Ad}(h)$, $x \mapsto hxh^{-1}$ dönüşümünün $e$'deki diferansiyeli olsun. Bu, $T_eG$'nin, $h$'ye göre pürüzsüz olan doğrusal bir dönüşümüdür ve $\operatorname{Ad}(gh) = \operatorname{Ad}(g)\operatorname{Ad}(h)$'dir. $R_h(x) = xh = h(h^{-1}xh)$ olduğundan $d(R_h)_e = d(L_h)_e \circ \operatorname{Ad}(h^{-1})$'dir. Sağ ötelemeler sol ötelemelerle değişmelidir. Demek ki sol değişmez bir metrik için bütün $R_h$'ler, ancak ve ancak $e$ noktasında izometri iseler, yani aşağıdaki koşul sağlanıyorsa izometridir:
$$ \langle \operatorname{Ad}(h)X, \operatorname{Ad}(h)Y \rangle_e = \langle X, Y \rangle_e \qquad \text{şu elemanların her biri için: } h \in G, \ X, Y \in T_eG . $$ {#eq:rmet-ad-invariant}

::: proposition prop:rmet-biinvariant (Kompakt grupların iki yanlı değişmez bir metriği vardır)
Bağlantılı olsun ya da olmasın, her kompakt $G$ Lie grubunun iki yanlı değişmez bir metriği vardır.
:::

::: proof
Önce sağ ötelemelerin koruduğu bir integrale ihtiyacımız var. $v_1, \dots, v_n$, $T_eG$'nin bir tabanı ve $F_k(g) = d(R_g)_e v_k$ olsun. @prop:lgp-orientable önermesindeki gibi, bu alanlar pürüzsüz bir çatıdır ve $d(R_h) F_k(g) = F_k(gh)$'dir. $\mu$, $\mu(F_1, \dots, F_n) = 1$ olan $n$-form olsun. O zaman $R_h^*\mu = \mu$'dür. $G$'yi $\mu$ ile yönlendirin; böylece $R_h$ yönlendirmeyi korur. Pürüzsüz bir $u$ fonksiyonu için, @def:stk-integral ile tanımlanan $\int_G u \, \mu$ integrali, $G$ kompakt olduğundan vardır ve @thm:stk-integral-well-defined gereğince
$$ \int_G (u \circ R_h) \, \mu = \int_G R_h^*(u\mu) = \int_G u \, \mu . $$ {#eq:rmet-group-integral}

Şimdi $T_eG$ üzerindeki herhangi bir $\langle \cdot, \cdot \rangle_0$ iç çarpımının grup üzerinden ortalamasını alın:
$$ \langle X, Y \rangle_e = \int_G u_{X, Y} \, \mu , \qquad u_{X, Y}(g) = \langle \operatorname{Ad}(g)X, \operatorname{Ad}(g)Y \rangle_0 . $$
Bu, çift doğrusal ve simetriktir. $X \ne 0$ için $u_{X, X}$ fonksiyonu pozitiftir, çünkü $\operatorname{Ad}(g)$ tersinirdir; dolayısıyla $\langle X, X \rangle_e > 0$'dır. $h \in G$ için $u_{\operatorname{Ad}(h)X, \operatorname{Ad}(h)Y}(g) = u_{X, Y}(gh)$'dir, çünkü $\operatorname{Ad}(g)\operatorname{Ad}(h) = \operatorname{Ad}(gh)$'dir. @eq:rmet-group-integral gereğince bu, @eq:rmet-ad-invariant eşitliğini verir. Demek ki $e$'deki değeri $\langle \cdot, \cdot \rangle_e$ olan sol değişmez metrik iki yanlı değişmezdir.
:::

Kompakt olmayan bir grubun böyle bir metriği olmayabilir (@exr:rmet-sl2).

::: example ex:rmet-su2 (SU(2) birim küredir)
Karmaşık $2 \times 2$ matrislerin uzayı üzerinde $\frac12 \operatorname{Re} \operatorname{tr}(X^*Y)$ iç çarpımını alın. Üniter bir matrisle iki yandan herhangi birinden çarpma onu korur. Demek ki $SU(2)$'ye kısıtlaması iki yanlı değişmez bir metriktir. @eq:lgp-su2 gereğince $SU(2)$'nin bir $A$ matrisinin birinci sütunu, $|\alpha|^2 + |\beta|^2 = 1$ olan $(\alpha, \beta)$'dır ve $\frac12 \operatorname{Re} \operatorname{tr}(A^*A') = \operatorname{Re}(\bar{\alpha}\alpha' + \bar{\beta}\beta')$, $\mathbb{R}^4$'ün standart iç çarpımıdır. Demek ki $A \mapsto (\alpha, \beta)$, $SU(2)$'den $S^3$ birim küresi üzerine bir izometridir. @thm:lgp-su2-so3 gereğince $SO(3)$, $\{ 1, -1 \}$'e göre bölüm uzayıdır. @prop:rmet-covering-metric metriğiyle $\mathbb{R}P^3$'e izometriktir ve bu metrik de iki yanlı değişmezdir.
:::

::: check chk:rmet-symmetry
1. $S^2 \times \mathbb{R}$ çarpımı homojen midir?
2. Değişmeli bir Lie grubu üzerindeki her sol değişmez metrik neden iki yanlı değişmezdir?
3. $x \in \mathbb{H}^2$ için $x_3 = 2$ olsun. $x$, $(0, 0, 1)$'den ne kadar uzaktadır?
:::
