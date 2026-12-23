---
title: Periyodik yörüngeler ve limit çevrimler
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/01-pbt-cycles.md
source_hash: "745f460b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde $W$, $\mathbb{R}^2$ içinde bir açık küme, $\mathbf{f} \colon W \to \mathbb{R}^2$ ise $C^1$ sınıfından bir fonksiyondur ve şu otonom sistemi inceleriz:
$$ \mathbf{x}' = \mathbf{f}(\mathbf{x}) $$ {#eq:pbt-system}
Sistemin akışı $\varphi$'dir (@def:exu-flow). Bölüm 11, korunumlu sistemlerin ve Lotka-Volterra sisteminin merkezleri çevresinde, ailelere ait kapalı yörüngeler buldu. Bu kısım başka türden kapalı yörüngelerle tanışıyor: yakınındaki yörüngeleri çeken yörüngeler.

## Periyodik yörüngeler

::: definition def:pbt-periodic-orbit (Periyodik yörünge)
@eq:pbt-system sisteminin bir $\mathbf{x}$ çözümü, $\mathbb{R}$ üzerinde tanımlıysa, sabit değilse ve $\mathbf{x}(t + T) = \mathbf{x}(t)$ eşitliğini her $t$ için sağlayan bir $T > 0$ varsa periyodiktir. Böyle $T$ sayılarının en küçüğü onun periyodudur ve yörüngesine **periyodik yörünge** (periodic orbit) ya da kapalı yörünge denir.
:::

::: lean def:pbt-periodic-orbit
:::

@exr:exu-periodic gereğince, sabit olmayan bir çözüm $t_1 < t_2$ olan iki zamanda aynı noktadan geçiyorsa periyodiktir ve bir en küçük periyot vardır. Akış gösteriminde, $\varphi_T(\boldsymbol{\xi}) = \boldsymbol{\xi}$ ve $0 < t < T$ için $\varphi_t(\boldsymbol{\xi}) \ne \boldsymbol{\xi}$ ise $\boldsymbol{\xi}$, periyodu $T$ olan bir periyodik yörünge üzerindedir. Mathlib'de bu, $\varphi_T$ dönüşümü için `Function.IsPeriodicPt` ile ifade edilir. Bir $\Gamma$ periyodik yörüngesi $[0, T]$ aralığının görüntüsüdür; teğeti $\mathbf{f}$ hiçbir yerde sıfır olmayan, $C^1$ sınıfından basit bir kapalı eğridir. @thm:phpl-orbit-encloses gereğince, $\mathbf{f}$ fonksiyonu $C^2$ sınıfındaysa ve iç bölge $W$ içinde kalıyorsa bu iç bölge bir denge noktası içerir.

Bölüm 11'deki kapalı yörüngeler ailelerle gelir. Sarkaç ve Lotka-Volterra sistemi için her kapalı yörünge bir ilk integralin düzey eğrisidir ve yakındaki düzey eğrileri de kapalı yörüngelerdir. Aynısı doğrusal bir merkez için de geçerlidir. Gerçekten de bir $\mathbf{x}' = A\mathbf{x}$ doğrusal sisteminin yalıtılmış bir kapalı yörüngesi hiçbir zaman olamaz: $\mathbf{x}(t)$ periyodikse her $c > 0$ için $c\,\mathbf{x}(t)$ de periyodiktir.

::: definition def:pbt-limit-cycle (Limit çevrim)
Bir $\Gamma$ periyodik yörüngesi, $\Gamma$'nın bir komşuluğu başka hiçbir periyodik yörünge içermiyorsa bir **limit çevrim**dir (limit cycle). Her $\boldsymbol{\xi} \in U$ için $t \to \infty$ iken $\operatorname{dist}(\varphi_t(\boldsymbol{\xi}), \Gamma) \to 0$ olacak şekilde bir $U$ komşuluğu varsa *çekicidir*; aynısı $t \to -\infty$ iken geçerliyse *iticidir*.
:::

::: lean def:pbt-limit-cycle
:::

## Kutupsal biçimde bir limit çevrim

En basit limit çevrimler, $x = r \cos \theta$, $y = r \sin \theta$ kutupsal koordinatlarında kolay yazılan sistemlerden gelir. $r > 0$ olan bir çözüm boyunca $r^2 = x^2 + y^2$ ve $\tan \theta = y / x$ eşitliklerinin türevini almak şu eşitlikleri verir:
$$ r r' = x x' + y y' , \qquad r^2 \theta' = x y' - y x' . $$ {#eq:pbt-polar-rules}

::: example ex:pbt-polar (Çeken bir çember)
Şu sistemi ele alın:
$$ x' = x (1 - x^2 - y^2) - y , \qquad y' = y (1 - x^2 - y^2) + x . $$ {#eq:pbt-polar}
@eq:pbt-polar-rules ile $r r' = r^2 (1 - r^2)$ ve $r^2 \theta' = r^2$ bulunur. Dolayısıyla $r > 0$ için şu eşitlikler geçerlidir:
$$ r' = r (1 - r^2) , \qquad \theta' = 1 . $$
İki denklem birbirinden bağımsızdır. Açı $1$ hızıyla döner ve $r$, $u = r^2$ cinsinden bir lojistik denklemi çözer: $u' = 2u(1 - u)$. Çözüm şudur:
$$ r(t) = \big( 1 + (r_0^{-2} - 1) e^{-2t} \big)^{-1/2} , \qquad r(0) = r_0 > 0 . $$ {#eq:pbt-polar-solution}
$r_0 = 1$ için bu, birim çember $\Gamma$ üzerindeki $(\cos(t + \theta_0), \sin(t + \theta_0))$ periyodik çözümüdür ve periyodu $2\pi$'dir. $0 < r_0 < 1$ için yarıçap $1$'e doğru artar, $r_0 > 1$ için $1$'e doğru azalır. Böylece $\mathbf{0}$ denge noktası dışındaki her yörünge, @fig:pbt-polar içinde görüldüğü gibi $\Gamma$'ya doğru spiral çizer. Tek periyodik yörünge $\Gamma$'dır, çünkü periyodik bir yörüngenin yarıçapı periyodiktir ve yarıçap $\Gamma$ dışındaki her yörüngede monotondur. Demek ki $\Gamma$ çeken bir limit çevrimdir.
:::

::: figure fig:pbt-polar {fig=n4-pbt-polar panels=2 width=1.0}
@eq:pbt-polar sistemi. (a) İki yörünge birim çembere (vurgu renginde) spiral çizer; biri orijin yakınından, biri dışarıdan başlar. (b) Birkaç başlangıç yarıçapı için @eq:pbt-polar-solution içindeki $r(t)$ yarıçapı: $1$'e doğru artar ya da azalır.
:::

Aynı akıl yürütme, $C^1$ sınıfından herhangi bir $h$ fonksiyonu için $r' = r\,h(r)$, $\theta' = 1$ sisteminde de işler. $h$'nin $\rho > 0$ olan her sıfırı bir periyodik yörünge, yani $r = \rho$ çemberini verir. $h$, $\rho$ noktasında $+$'dan $-$'ye işaret değiştiriyorsa çember çeker, $-$'den $+$'ya değiştiriyorsa iter. $h$ işaretini koruyorsa çember bir yandan çeker, öbür yandan iter. Örneğin $r' = r(1 - r)(2 - r)$ sisteminin $r = 1$ üzerinde iten, $r = 2$ üzerinde çeken bir çemberi vardır.

Bölüm 10, $x_1' = x_2$, $x_2' = -x_1 + x_2(1 - x_1^2 - x_2^2)$ sisteminin limit çevrimiyle LaSalle ilkesi aracılığıyla tanıştı (@ex:lyap-lasalle-circle). Bölüm 9 ise bir odak kararlılığını yitirdiğinde doğan küçük limit çevrimleri buldu (@thm:lzn-hopf). Bütün bu örneklerde çevrim bir çemberdir ya da çembere yakındır ve önceden bilinir. van der Pol denkleminde böyle değildir.

## van der Pol osilatörü

$\mu > 0$ olsun. **van der Pol denklemi** (van der Pol equation) $x'' - \mu (1 - x^2) x' + x = 0$ şu sistemdir:
$$ x' = y , \qquad y' = -x + \mu (1 - x^2) y , $$ {#eq:pbt-van-der-pol}
Bölüm 11 bu sistemle @eq:phpl-van-der-pol olarak tanışmıştı. Tek denge noktası $\mathbf{0}$'dır. Orada $\begin{pmatrix} 0 & 1 \\ -1 & \mu \end{pmatrix}$ Jacobi matrisinin izi $\mu > 0$, determinantı $1$'dir. Her iki özdeğerin gerçek kısmı pozitiftir, bu yüzden $\mathbf{0}$ iter (@prop:lzn-repelling): $\mu < 2$ için kararsız bir odak, $\mu \ge 2$ için kararsız bir düğümdür.

Sönümsüz osilatörün $E = \frac12 (x^2 + y^2)$ enerjisi gerisini açıklar. Çözümler boyunca şu eşitlik geçerlidir:
$$ \frac{d E}{dt} = x y + y \big( -x + \mu (1 - x^2) y \big) = \mu (1 - x^2) y^2 . $$
$|x| < 1$ şeridinde sürtünme enerji verir, şeridin dışında enerji alır. Küçük bir yörünge zamanının çoğunu şeritte geçirir ve büyür. Büyük bir yörünge zamanının çoğunu şeridin dışında geçirir ve küçülür. İkisinin arasında, bir turda kazanç ile kaybın dengelendiği bir kapalı yörünge bekleriz. @fig:pbt-opening bunu $\mu = 1$ için gösteriyor. @sec:pbt-trapping bu yörüngenin her $\mu > 0$ için var olduğunu ispatlar (@prop:pbt-van-der-pol). @sec:pbt-poincare-map ise onun tek olduğunu ve $\mathbf{0}$ dışındaki bütün yörüngeleri çektiğini belirtir.

Küçük $\mu$ için çevrim, yarıçapı $2$ olan çembere yakındır ve periyodu $2\pi$'ye yakındır. Basit bir denge bunun nedenini gösterir. $x = R \cos t$, $y = -R \sin t$ çemberinde bir turda kazanılan enerji şudur:
$$ \int_0^{2\pi} \mu (1 - R^2 \cos^2 t) R^2 \sin^2 t \, dt = \mu \pi R^2 \Big( 1 - \frac{R^2}{4} \Big) , $$
Bu ifade $R = 2$ için sıfırdır. Sayılar bunu doğrular: çevrim $\mu = 0.1$ için $|x| = 2.0001$, $\mu = 1$ için $|x| = 2.009$ değerine ulaşır. Büyük $\mu$ için çevrimin biçimi değişir; bunu @sec:pbt-poincare-map gösterir.

::: check chk:pbt-cycles
1. $r' = r (r^2 - 1)(4 - r^2)$, $\theta' = 1$ sisteminin periyodik yörüngelerini bulun ve hangilerinin çektiğini söyleyin.
2. Doğrusal bir $\mathbf{x}' = A\mathbf{x}$ sisteminin neden limit çevrimi olamaz?
3. $\mu = 1$ için van der Pol sistemi boyunca, $(2, 1)$ noktasında $E$ enerjisi artar mı, azalır mı?
:::
