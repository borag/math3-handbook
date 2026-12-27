---
title: Grafikler
source: content/N20-geometric-measure-theory/11-minimizing-hypersurfaces/03-mnsr-graphs.md
source_hash: "0f1fb68b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$'nin noktalarını $(z, t)$ biçiminde yazarız; burada $z \in \mathbb{R}^{n-1}$ ve $t \in \mathbb{R}$'dir. $D \subset \mathbb{R}^{n-1}$ açık ve $u \colon D \to \mathbb{R}$ Lipschitz olsun. $\{ (z, t) : z \in D, \, t < u(z) \}$ kümesi grafiğin altındaki bölgedir. @prop:fper-lipschitz ve @prop:arco-surfaces gereğince bu bölgenin $A \times \mathbb{R}$ içindeki çevresi şudur:
$$ \int_A \sqrt{1 + |\nabla u|^2} \, dz \qquad \text{şu açık kümeler için: } A \Subset D , $$ {#eq:mnsr-graph-area}
ve $(z, u(z))$ noktasındaki dış normali şudur:
$$ \nu = \frac{(-\nabla u, 1)}{\sqrt{1 + |\nabla u|^2}} \qquad \text{hemen her nokta için: } z \in D . $$ {#eq:mnsr-graph-normal}
Sınır değerleri için en küçük alana sahip olan bir $u \in C^2(D)$ fonksiyonu, @def:eql-minimal-surface tanımındaki minimal yüzey denklemini çözer:
$$ \operatorname{div} \frac{\nabla u}{\sqrt{1 + |\nabla u|^2}} = 0 . $$ {#eq:mnsr-equation}
En küçükleyen bir kümeden denkleme gideriz, sonra da geri döneriz.

## Lipschitz bir sınır pürüzsüzdür

::: theorem thm:mnsr-lipschitz-smooth (Lipschitz olmak pürüzsüzlüğü gerektirir) {lean="none: Mathlib has no sets of finite perimeter"}
$E$, $U$ içinde en küçükleyen bir küme olsun. $D \subset \mathbb{R}^{n-1}$ bir açık yuvar, $J \subset \mathbb{R}$ sınırlı bir açık aralık ve $Z = D \times J \Subset U$ olsun. $\partial E \cap Z$ kümesinin Lipschitz bir $u \colon D \to J$ fonksiyonunun grafiği olduğunu varsayalım. O zaman $u \in C^\infty(D)$'dir ve $u$, @eq:mnsr-equation denklemini çözer. $E \cap Z$ kümesi, bir sıfır kümesi farkıyla, grafiğin $Z$ içindeki iki tarafından biridir.
:::

::: proof
*Taraf.* $Z$'nin grafiğin üstünde ve altında kalan parçaları bağlantılıdır ve $\partial E$'nin hiçbir noktasını içermez. Bu yüzden her biri, bir sıfır kümesi farkıyla, ya $E$'nin içinde ya da $E$'nin dışındadır. Her iki parça da $E$'nin içinde ya da her ikisi de dışında olsaydı, $Z$ içinde $D1_E = 0$ olurdu ve $\partial E \cap Z$ boş olurdu. Demek ki $E$ bir taraftır. Bir $t \mapsto -t$ yansıması ve tümleyen almak iddiayı değiştirmez, bu yüzden $E$ alttaki parça olsun.

*Zayıf denklem.* $\varphi \in C_c^\infty(D)$ olsun. $u$ fonksiyonu süreklidir ve değerleri $J$'dedir, bu yüzden küçük $|s|$ için $u + s\varphi$ fonksiyonunun $\varphi$'nin desteği üzerindeki grafiği $Z$'nin kompakt bir alt kümesinde kalır. Bu grafiğin altında, $Z$ içinde kalan bölge, $E \setminus Z$ ile birlikte bir rakiptir. Bu yüzden
$$ s \mapsto \int_D \sqrt{1 + |\nabla u + s \nabla\varphi|^2} \, dz $$
fonksiyonunun $s = 0$'da bir minimumu vardır. İntegral işareti altında türev alabiliriz, çünkü integrali alınan fonksiyonun $s$'ye göre türevi sınırlıdır. Bu şunu verir:
$$ \int_D \frac{\nabla u \cdot \nabla\varphi}{\sqrt{1 + |\nabla u|^2}} \, dz = 0 \qquad \text{her fonksiyon için: } \varphi \in C_c^\infty(D) . $$ {#eq:mnsr-weak-equation}

*Pürüzsüzlük.* $G(p) = \sqrt{1 + |p|^2}$ fonksiyonu dışbükeydir, ama $D^2G(p)$'nin özdeğerleri $|p| \to \infty$ için $0$'a yakınsar. Bu yüzden @thm:edg-smooth $G$'ye uygulanamaz. $M$, $|\nabla u|$ için bir sınır olsun. @ex:edg-area örneğinde, $|p| \le M$ için $\tilde G(p) = G(p)$ olan bir $\tilde G \in C^\infty(\mathbb{R}^{n-1})$ fonksiyonu vardır ve $D^2\tilde G$'nin özdeğerleri iki pozitif sabit arasındadır. O zaman hemen her yerde $\nabla\tilde G(\nabla u) = \nabla G(\nabla u)$ olur ve $u \in H^1(D)$, $\operatorname{div} \nabla\tilde G(\nabla u) = 0$ denkleminin bir zayıf çözümüdür. @thm:edg-smooth gereğince $u \in C^\infty(D)$'dir. Şimdi @eq:mnsr-weak-equation eşitliğinde kısmi integrasyon yapar ve her noktada @eq:mnsr-equation denklemini elde ederiz.
:::

@thm:edg-smooth teoreminin ispatı De Giorgi, Nash ve Moser'in teoremini (@thm:edg-holder) ve Schauder kestirimlerini (@thm:esc-higher) içerir. N11'in dışarıda bıraktığı $n = 2$ durumunda @eq:mnsr-weak-equation, $u'/\sqrt{1 + u'^2}$ ifadesinin sabit olduğunu söyler. Demek ki $u$ afindir.

## Bir çözüm en küçükleyen bir küme verir

::: theorem thm:mnsr-graph-minimizes (Minimal grafiklerin çevresi en küçüktür) {lean="none: Mathlib has no sets of finite perimeter"}
$D \subset \mathbb{R}^{n-1}$ açık olsun ve $u \in C^2(D)$ minimal yüzey denklemini çözsün. O zaman $E = \{ (z, t) : z \in D, \, t < u(z) \}$, $D \times \mathbb{R}$ içinde en küçükleyen bir kümedir.
:::

::: proof
@eq:mnsr-graph-normal içindeki normal $t$'yi içermez. Bu yüzden $D \times \mathbb{R}$'nin tamamında bir vektör alanı tanımlar:
$$ X(z, t) = \frac{(-\nabla u(z), 1)}{\sqrt{1 + |\nabla u(z)|^2}} , \qquad |X| = 1 , \qquad \operatorname{div} X = -\operatorname{div} \frac{\nabla u}{\sqrt{1 + |\nabla u|^2}} = 0 . $$ {#eq:mnsr-calibration}
Bu vektör alanı $C^1$ sınıfındandır ve grafik üzerinde $X = \nu_E$'dir (@fig:mnsr-calibration). $F$, $W$ içinde $P(F; W) < \infty$ olan bir rakip olsun ve $A$, $E \Delta F$'nin kapanışı olsun. $0 \le \zeta \le 1$ olan ve $A$'nın bir komşuluğunda $\zeta = 1$ olan bir $\zeta \in C_c^\infty(W)$ alalım. $A$ üzerinde $\operatorname{div}(\zeta X) = \operatorname{div} X = 0$'dır. Bu yüzden $E$ ve $F$, $\operatorname{div}(\zeta X)$'in aynı integralini verir ve @eq:fper-normal şunu verir:
$$ \int \zeta \, d|D1_E| = \int \zeta X \cdot \nu_E \, d|D1_E| = \int \zeta X \cdot \nu_F \, d|D1_F| \le \int \zeta \, d|D1_F| . $$ {#eq:mnsr-calibrated}
$A$'nın dışında $E$ ve $F$'nin ölçüleri aynıdır ve $A$ üzerinde $\zeta = 1$'dir. Demek ki $P(E; A) \le P(F; A)$.
:::

$D$ kümesinin dışbükey olması gerekmez ve $u$'nun $\partial D$'deki değerleri hakkında hiçbir şey istemeyiz. Rakibin bir grafik olması gerekmez. Şu üç özelliği taşıyan bir vektör alanına yüzeyin bir *kalibrasyon*u denir: uzunluğu $1$'dir, diverjansı $0$'dır ve yüzey üzerinde normale eşittir. Bu yöntemi @ex:fper-two-arcs örneğinde kullandık; Bölüm 9'da yöntemin genel bir biçimi vardır.

::: figure fig:mnsr-calibration {fig=n20-mnsr-calibration width=0.9}
Bir grafiğin yukarı ve aşağı kaydırılmış normal alanı. Oklar yüksekliğe bağlı değildir. Minimal yüzey denkleminin bir çözümü için bu vektör alanının diverjansı $0$'dır. Kesikli çizgi bir rakibin sınırıdır ve bu sınırın alanı en az vektör alanının ondan geçen akısı kadardır.
:::

::: example ex:mnsr-scherk (Scherk yüzeyi)
$Q = (-\frac\pi2, \frac\pi2)^2$ olsun ve $u$ fonksiyonu şu olsun:
$$ u(x, y) = \log \frac{\cos x}{\cos y} . $$ {#eq:mnsr-scherk}
O zaman $u_x = -\tan x$, $u_y = \tan y$, $u_{xy} = 0$, $u_{xx} = -(1 + \tan^2 x)$ ve $u_{yy} = 1 + \tan^2 y$'dir. İki değişkende denklem @eq:eql-lagrange biçimindedir ve şu geçerlidir:
$$ (1 + u_y^2) \, u_{xx} - 2 u_x u_y u_{xy} + (1 + u_x^2) \, u_{yy} = -(1 + \tan^2 y)(1 + \tan^2 x) + (1 + \tan^2 x)(1 + \tan^2 y) = 0 . $$
Demek ki grafiğin altındaki bölge $Q \times \mathbb{R}$ içinde en küçükleyen bir kümedir. Formül, $\cos x \cos y > 0$ olan her yerde anlamlıdır. Bu, karelerinin kenarı $\pi$ olan bir satranç tahtasının siyah karelerinden oluşan kümedir. $Q$ içinde $u$ fonksiyonu $x = \pm\frac\pi2$ kenarlarında $-\infty$'a, $y = \pm\frac\pi2$ kenarlarında $+\infty$'a gider (@fig:mnsr-scherk). Karenin bir köşesinde $u$'nun limiti yoktur. Normal, kenarlarda yatay hâle gelir, çünkü $|\nabla u| \to \infty$ olur. Denklemin hiçbir çözümü $u$'yu bir kenarın ötesine devam ettirmez.
:::

::: figure fig:mnsr-scherk {fig=n20-mnsr-scherk width=0.95}
(a) $Q$ karesinin bir parçası üzerinde, $\pm 2.2$ yüksekliklerinde kesilmiş Scherk yüzeyi. (b) İçinde $\cos x \cos y > 0$ olan kareler ve $u$'nun ortadaki karedeki seviye çizgileri. Bu karenin iki köşegeni üzerinde $u = 0$'dır.
:::

$\mathbb{R}^{n-1}$'in tamamındaki bir çözüm afin midir? $n = 3$ için bunu Kısım 11.7'de gösteririz. Bölüm 12 soruyu bütün boyutlarda yanıtlar.

::: check chk:mnsr-graphs
1. Rakipleri $D \times \mathbb{R}$ içinde değil de $\mathbb{R}^n$ içinde alırsak, @thm:mnsr-graph-minimizes teoreminin ispatı bir grafiğin altındaki bölge için neden geçersiz olur?
2. $E$, $n = 2$ için $|x|$'in grafiğinin altındaki bölge olsun. @thm:mnsr-lipschitz-smooth teoreminin ispatının hangi adımı $E$'nin en küçükleyen bir küme olmadığını gösterir?
3. Scherk yüzeyinin $(0, 0)$ üzerindeki noktada ve $(\frac\pi4, 0)$ üzerindeki noktada birim normalini bulun.
:::
