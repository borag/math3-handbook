---
title: Hiperbolik periyodik yörüngeler
source: content/N10-dynamical-systems/02-hartman-grobman/06-hgr-periodic-orbits.md
source_hash: "833c73d5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:orb-flows-maps kısmı bir akışın periyodik yörüngesini onun Poincaré dönüşümünün sabit noktasına çevirdi. Bu kısım, böyle bir yörüngenin ne zaman hiperbolik olduğunu tanımlar, tanımı N4'teki Floquet çarpanlarıyla ilişkilendirir ve Hartman-Grobman teoremini Poincaré dönüşümüne uygular.

## Dönüşümlerin periyodik noktaları

$p$, bir $f$ dönüşümünün asal periyodu $k$ olan bir periyodik noktası olsun. @sec:hgr-hyperbolic kısmında, çevrimin $p_j = f^j(p)$ noktalarındaki $Df^k(p_j)$ türevlerinin aynı $Df(p_i)$ çarpanlarının farklı dairesel sıralarla çarpımı olduğu belirtilmişti. İki kare matrisin $XY$ ve $YX$ çarpımları aynı karakteristik polinoma sahiptir, bu yüzden bu türevlerin hepsi aynı özdeğerlere sahiptir ve hiperboliklik bütün çevrimin bir özelliğidir. Çarpanların kendilerinin aynı biçimde hiperbolik olması gerekmez. Bu kısmın sonundaki ilk soru bunu gösterir.

## Akışların periyodik yörüngeleri

$\Gamma$, $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ denkleminin $\mathbf{p}$ noktasından geçen, periyodu $T > 0$ olan bir periyodik yörüngesi olsun ve $\mathbf{f}$, $C^1$ sınıfından olsun. @thm:dep-differentiable gereğince $Y(t) = D\varphi_t(\mathbf{p})$, katsayıları $T$ periyotlu doğrusal bir sistem olan şu varyasyonel denklemi sağlar:
$$ Y' = D\mathbf{f}(\varphi_t(\mathbf{p})) \, Y , \qquad Y(0) = I , $$
ve bu sistemin monodromi matrisi (@def:lvar-monodromy) $D\varphi_T(\mathbf{p})$'dir. $\Gamma$'nın Floquet çarpanları bu matrisin özdeğerleridir.

::: proposition prop:hgr-cycle-multipliers (Periyodik bir yörüngenin çarpanları)
Bu koşullarda $P$, @thm:orb-poincare-map içindeki gibi $\mathbf{p}$'den geçen bir $\Sigma$ kesitinde bir Poincaré dönüşümü olsun. O zaman $D\varphi_T(\mathbf{p}) \, \mathbf{f}(\mathbf{p}) = \mathbf{f}(\mathbf{p})$ olur ve şu eşitlik geçerlidir:
$$ \det \big( \mu I - D\varphi_T(\mathbf{p}) \big) = (\mu - 1) \det \big( \mu I - DP(\mathbf{p}) \big) . $$ {#eq:hgr-cycle-char}
Yani $\Gamma$'nın Floquet çarpanları, $1$ ile $DP(\mathbf{p})$'nin özdeğerleridir.
:::

::: proof
$\varphi_T(\varphi_t(\mathbf{p})) = \varphi_t(\mathbf{p})$ eşitliğinin $t$'ye göre türevini $t = 0$ noktasında alın. Zincir kuralı $D\varphi_T(\mathbf{p}) \mathbf{f}(\mathbf{p}) = \mathbf{f}(\mathbf{p})$ verir. $W$, $\Sigma$'ya paralel $\{ \mathbf{w} : \mathbf{n} \cdot \mathbf{w} = 0 \}$ hiperdüzlemi olsun, böylece $\mathbb{R}^n = \mathbb{R} \mathbf{f}(\mathbf{p}) \oplus W$ olur. $\mathbf{w} \in W$ için $P(\mathbf{x}) = \varphi_{\tau(\mathbf{x})}(\mathbf{x})$ ifadesinin $\mathbf{p}$ noktasında türevini almak şunu verir:
$$ DP(\mathbf{p}) \mathbf{w} = D\varphi_T(\mathbf{p}) \mathbf{w} + \big( D\tau(\mathbf{p}) \mathbf{w} \big) \, \mathbf{f}(\mathbf{p}) . $$
Böylece $D\varphi_T(\mathbf{p}) \mathbf{w} = DP(\mathbf{p}) \mathbf{w} - (D\tau(\mathbf{p}) \mathbf{w}) \mathbf{f}(\mathbf{p})$ olur ve burada $DP(\mathbf{p}) \mathbf{w} \in W$'dir. $\mathbf{f}(\mathbf{p})$ ile $W$'nin bir tabanından oluşan bir tabanda $D\varphi_T(\mathbf{p})$ matrisi blok üst üçgendir ve köşegen blokları $1$ ile $DP(\mathbf{p})$'dir. Karakteristik polinomu, iki bloğun karakteristik polinomlarının çarpımıdır.
:::

::: definition def:hgr-hyperbolic-cycle (Hiperbolik periyodik yörünge)
Bir $C^1$ akışının $\Gamma$ periyodik yörüngesinin aşikâr çarpan dışındaki Floquet çarpanlarından hiçbiri birim çember üzerinde değilse $\Gamma$'ya **hiperbolik periyodik yörünge** (hyperbolic periodic orbit) denir. Eşdeğer olarak, $\Gamma$'nın bir $\mathbf{p}$ noktası, $\mathbf{p}$ noktasındaki bir Poincaré dönüşümünün hiperbolik sabit noktasıdır.
:::

Aşikâr $1$ çarpanı yörünge boyunca olan yöne aittir: $\Gamma$ boyunca kaydırılan bir nokta aynı miktarda kaydırılmış kalır. Bu çarpan asla ortadan kaldırılamaz, tanım onu bu yüzden yok sayar. @eq:hgr-cycle-char gereğince koşul kesite bağlı değildir, çünkü sol taraf bağlı değildir. $\Gamma$'nın $\mathbf{p}$ noktasına da bağlı değildir, çünkü $\Gamma$'nın iki noktasındaki $D\varphi_T$ matrisleri benzerdir.

Düzlemde aşikâr olmayan tek bir çarpan vardır ve @eq:hgr-cycle-char ile @eq:lvar-det-m birlikte @eq:pbt-multiplier eşitliğini yeniden verir: iki çarpanın çarpımı $\exp \int_0^T \operatorname{div} \mathbf{f}(\gamma(t)) \, dt$'dir ve çarpanlardan biri $1$'dir. Bu integral $0$ değilse düzlemsel bir çevrim hiperboliktir.

::: example ex:hgr-saddle-cycle (Uzayda bir eyer çevrimi)
$(r, \theta, z)$ silindirik koordinatlarında şu sistemi ele alın:
$$ r' = 0.1 \, r (1 - r^2), \qquad \theta' = 1, \qquad z' = 0.1 \, z . $$ {#eq:hgr-saddle-cycle}
$r = 1$, $z = 0$ çemberi, periyodu $T = 2\pi$ olan bir periyodik yörüngedir. $\theta = 0$ kesitinde Poincaré dönüşümü $P(r, z) = (R(r), \, e^{0.2\pi} z)$'dir, burada $R$, $r' = 0.1 r (1 - r^2)$ denkleminin zaman-$2\pi$ dönüşümüdür. $0.1 r(1 - r^2)$ ifadesinin $r = 1$ noktasındaki türevi $-0.2$'dir, dolayısıyla $R'(1) = e^{-0.4\pi} = 0.2846$ olur. Çarpanlar $1$, $0.2846$ ve $e^{0.2\pi} = 1.8745$'tir ve çevrim eyer tipinde hiperboliktir. $z = 0$ düzlemindeki çözümler çevrime yakınsar, $r = 1$ silindirindeki çözümler ise $t \to -\infty$ iken ona yakınsar (@fig:hgr-cycle).
:::

::: figure fig:hgr-cycle {fig=n10-hgr-cycle panels=2 width=1.0}
@eq:hgr-saddle-cycle sisteminin eyer çevrimi. (a) Uzayda: çevrim (vurgulu), $z = 0$ düzleminde ona doğru sarmallanan iki çözüm ve $r = 1$ silindirinde ondan uzaklaşan iki çözüm. (b) $\theta = 0$ kesitindeki Poincaré dönüşümü, $(r, z)$ koordinatlarında ve $P$'nin $(1, 0)$ noktasındaki eyerine yakın yörüngeleriyle. Çarpanlar $0.2846$ ve $1.8745$'tir.
:::

@thm:hgr-hartman-grobman bir Poincaré dönüşümüne uygulandığında hiperbolik bir periyodik yörüngenin yakınındaki çözümleri betimler. $P$ dönüşümü $\mathbf{p}$ yakınında $DP(\mathbf{p})$ ile eşleniktir, bu yüzden yakındaki çözümlerin kesitten geçişleri doğrusal bir dönüşümün örüntüsünü izler. Aşikâr olmayan bütün çarpanlar birim çemberin içindeyse yakındaki her çözüm $\Gamma$'ya yakınsar. Bazıları içeride, bazıları dışarıdaysa, @ex:hgr-saddle-cycle örneğindeki gibi, $\Gamma$'ya yakınsayan çözümler daha küçük boyutlu bir küme oluşturur.

::: check chk:hgr-periodic-orbits
1. Düzlemin bir dönüşümünün $\{p_0, p_1\}$ biçiminde bir $2$-çevrimi vardır ve $Df(p_0) = \operatorname{diag}(2, \frac14)$, $Df(p_1) = \operatorname{diag}(\frac13, 3)$. Çevrim hiperbolik midir?
2. @eq:hgr-saddle-cycle sistemini $z' = -0.1 z$ olacak şekilde değiştirin. Çarpanlar nelerdir ve çevrim ne tür bir çevrimdir?
3. Bir akışın periyodik yörüngesi neden her zaman $1$ çarpanına sahiptir, ama bir dönüşümün periyodik noktasının buna sahip olması gerekmez?
:::
