---
title: Alıştırmalar
source: content/G3-curves-and-surfaces/07-theorema-egregium/exercises.md
source_hash: "0817ab04"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:egr-sphere-symbols {level=1}
$\mathbf{x}(u, v) = r(\cos v\cos u, \cos v\sin u, \sin v)$, $-\pi/2 < v < \pi/2$ için $r$ yarıçaplı kürenin haritası olsun.

1. $E$, $F$, $G$ değerlerini bulun ve sıfır olmayan Christoffel sembollerinin yalnızca $\Gamma^2_{11} = \sin v\cos v$ ve $\Gamma^1_{12} = -\tan v$ olduğunu gösterin.
2. @eq:egr-gauss ile $K = 1/r^2$ bulunduğunu gösterin.
3. $K$'yi @eq:egr-orthogonal ile ikinci kez bulun.
:::

::: exercise exr:egr-half-plane-symbols {level=1}
@ex:egr-half-plane içindeki gibi, $v > 0$ yarı düzleminde $E = G = 1/v^2$ ve $F = 0$ olsun.

1. Altı Christoffel sembolünü bulun.
2. @eq:egr-gauss ile $K = -1$ çıktığını kontrol edin.
3. $\mathbb{R}^2$ üzerindeki $du^2 + e^{2u}\,dv^2$ metriğinin $K = -1$ olduğunu gösterin. $w = e^{-u}$ değişken değiştirmesinin onu $w > 0$ üzerindeki $(dv^2 + dw^2)/w^2$ metriğine dönüştürdüğünü gösterin.
:::

::: exercise exr:egr-parabolic {level=1}
$u > 0$ için $\mathbf{x}(u, v) = (u^2 - v^2, 2uv, 0)$, düzlemin bir açık kümesinin haritası olsun.

1. $E = G = 4(u^2 + v^2)$ ve $F = 0$ olduğunu gösterin.
2. Altı Christoffel sembolünü bulun. Sıfır mıdırlar?
3. @eq:egr-isothermal ile $K = 0$ olduğunu gösterin.
:::

::: exercise exr:egr-torus-brioschi {level=2}
$E = (A + R\cos v)^2$, $F = 0$, $G = R^2$, $A > R > 0$ için @eq:gmap-torus simidinin metriği olsun.

1. $K$'yi bulmak için @eq:egr-orthogonal kullanın ve @eq:gcv-torus ile karşılaştırın.
2. $K$'yi @eq:egr-brioschi ile ikinci kez bulun. İki determinantı açın ve $\varphi(v) = A + R\cos v$ için $K = -\varphi''/(\varphi G)$ olduğunu gösterin.
3. Simidin hangi çemberlerinde $K = 0$ olur? @thm:egr-theorema-egregium ile, simidin $v = 0$ çemberiyle kesişen hiçbir açık kümesinin düzlemin bir açık kümesine yerel izometrik olmadığını gösterin.
:::

::: exercise exr:egr-codazzi-revolution {level=2}
@prop:gcv-revolution içindeki gibi, $\varphi > 0$ ve $\varphi'^2 + \psi'^2 = 1$ olmak üzere $\mathbf{x}(u, v) = (\varphi(v)\cos u, \varphi(v)\sin u, \psi(v))$ olsun.

1. Harita normalinin $e = -\varphi\psi'$, $f = 0$ ve $g = \varphi''\psi' - \varphi'\psi''$ verdiğini gösterin.
2. @ex:egr-revolution ile, @eq:egr-codazzi denkleminin ilk satırının $\psi'(\varphi'\varphi'' + \psi'\psi'') = 0$ denklemi olduğunu gösterin. Bu denklem neden geçerlidir?
3. @eq:egr-codazzi denkleminin ikinci satırının $0 = 0$ dediğini gösterin.
:::

::: exercise exr:egr-flat-metrics {level=2}
Her metrik için $K = 0$ olduğunu yalnızca metrikten gösterin. Sonra haritanın onu gerçekleştirdiğini kontrol edin.

1. $0 < \alpha < \pi$ sabit olmak üzere $E = 1$, $F = \cos\alpha$, $G = 1$ ve $(u + v\cos\alpha, \ v\sin\alpha, \ 0)$ haritası.
2. $u > 0$ üzerinde $E = 1$, $F = 0$, $G = u^2$ ve $0 < a < \pi/2$ sabit olmak üzere bir koninin $u\big(\sin a\cos(v/\sin a), \ \sin a\sin(v/\sin a), \ \cos a\big)$ haritası.
3. $E = G = e^{2u}$, $F = 0$ ve $(e^u\cos v, \ e^u\sin v, \ 0)$ haritası.
:::

::: exercise exr:egr-log-helicoid {level=2}
Bu alıştırma, @prop:egr-same-k-not-isometric önermesini Bölüm 6'nın formülleriyle kontrol eder.

1. $S_1$ yüzeyi $h(x, y) = \frac12\log(x^2 + y^2)$ fonksiyonunun grafiğidir. $r = \sqrt{x^2 + y^2}$ üzerindeki noktalarda $K = -1/(1 + r^2)^2$ olduğunu göstermek için @prop:gcv-graph kullanın.
2. Helikoit haritası $\mathbf{y}$ için $e = g = 0$ ve $f = -1/\sqrt{1 + u^2}$ olduğunu gösterin ve @thm:gcv-formulas ile $K$'yi bulun.
3. $v = 0$ eğrisinin $u = 1$ ile $u = 2$ arasındaki uzunluğunu her iki yüzeyde bulun. $\sqrt{1 + u^2}/u$ fonksiyonunun bir ters türevi $\sqrt{1 + u^2} - \operatorname{arsinh}(1/u)$ ifadesidir. @prop:egr-same-k-not-isometric ispatı, bir yerel izometrinin bu eğriyi helikoidin, $u$ için aynı aralığa sahip bir $v = b$ eğrisi üzerine götüreceğini gösterir. Bu neden imkânsızdır?
:::

::: exercise exr:egr-isothermal-gauss {level=3}
$E = G = \lambda$ ve $F = 0$ olsun; $a = \lambda_u/(2\lambda)$ ve $b = \lambda_v/(2\lambda)$ alın.

1. $\Gamma^1_{11} = \Gamma^2_{12} = a$, $\Gamma^2_{22} = \Gamma^1_{12} = b$, $\Gamma^1_{22} = -a$ ve $\Gamma^2_{11} = -b$ olduğunu gösterin.
2. @eq:egr-gauss denkleminin sol tarafının $a_u + b_v$ olduğunu gösterin. Bu, @eq:egr-isothermal denklemini Brioschi formülü olmadan ispatlar.
3. @eq:egr-gauss-f denkleminin her $\lambda$ için geçerli olduğunu gösterin.
4. Birim disk üzerindeki $4(du^2 + dv^2)/(1 - u^2 - v^2)^2$ metriği için $K$'yi bulun ve @ex:egr-sphere-stereo ile karşılaştırın.
:::

::: exercise exr:egr-gradient-k {level=3}
$K$'nin gradyanı, her $\mathbf{w}$ teğet vektörü için $\langle \nabla K, \mathbf{w} \rangle = dK(\mathbf{w})$ koşulunu sağlayan $\nabla K$ teğet vektörüdür.

1. Bir haritada şu eşitliği gösterin:
$$ \lVert \nabla K \rVert^2 = \frac{G K_u^2 - 2F K_u K_v + E K_v^2}{EG - F^2} , $$
Buradan $\lVert \nabla K \rVert$ değerinin içsel bir özellik olduğunu çıkarın.
2. @prop:egr-same-k-not-isometric içindeki iki yüzeyde $\lVert \nabla K \rVert^2$ değerini $u$'nun fonksiyonları olarak hesaplayın.
3. Sonucu kullanarak, $S_1$'in hiçbir açık kümesinin $S_2$'nin bir açık kümesine yerel izometrik olmadığının ikinci bir ispatını verin.
:::

::: exercise exr:egr-constant-principal {level=3}
@ex:egr-codazzi-lines içindeki gibi $F = f = 0$ olan bir $\mathbf{x}$ haritası olsun. $k_1 = e/E$ değeri $c \ne 0$ sabiti olsun ve her noktada $k_2 \ne k_1$ olsun.

1. $E_v = 0$ olduğunu gösterin.
2. $\mathbf{x} + \mathbf{N}/c$ değerinin her $v = v_0$ eğrisi boyunca sabit olduğunu gösterin.
3. $E = 1$ olacak şekilde $u$'yu değiştirin. Her $v = v_0$ eğrisi boyunca $\mathbf{x}_{uu} = -c^2(\mathbf{x} - \mathbf{m})$ olduğunu gösterin; burada $\mathbf{m}$, madde 2'deki sabit noktadır. Bu eğrilerin $1/\lvert c \rvert$ yarıçaplı çember yayları olduğunu çıkarın.
4. @eq:gmap-torus simidinin hangi asli eğriliği sabittir ve madde 3 hangi çemberleri verir?
:::

::: exercise exr:egr-normal-mixed {level=3}
Bu alıştırma, @thm:egr-codazzi teoreminden sonraki, $\mathbf{N}$'nin karışık türevlerinin yeni bir şey vermediği iddiasını ispatlar.

1. $\langle \mathbf{N}_u, \mathbf{x}_u \rangle = -e$, $\langle \mathbf{N}_v, \mathbf{x}_u \rangle = -f$ ve @eq:egr-frame bağıntılarını kullanarak şunu gösterin:
$$ \langle \mathbf{N}_{uv} - \mathbf{N}_{vu}, \mathbf{x}_u \rangle = f_u - e_v + e\,\Gamma^1_{12} + f\,(\Gamma^2_{12} - \Gamma^1_{11}) - g\,\Gamma^2_{11} . $$
2. $\langle \mathbf{N}_{uv} - \mathbf{N}_{vu}, \mathbf{x}_v \rangle$ ifadesini aynı yolla bulun.
3. Her harita için $\langle \mathbf{N}_{uv}, \mathbf{N} \rangle = \langle \mathbf{N}_{vu}, \mathbf{N} \rangle$ olduğunu gösterin. $\mathbf{N}_{uv} = \mathbf{N}_{vu}$ koşulunun @eq:egr-codazzi ile denk olduğunu çıkarın.
:::

::: exercise exr:egr-gauss1827 {level=4 source=gauss1827}
Gauss, Disquisitiones adlı eserinin 11. maddesinde [@gauss1827] çizgi elemanını $p$, $q$ koordinatlarında $ds^2 = E\,dp^2 + 2F\,dp\,dq + G\,dq^2$ olarak yazar. Eğrilik ölçüsü $k$'yi şu formülden bulur:
$$ \begin{aligned} 4(EG - F^2)^2\,k &= E\big( E_qG_q - 2F_pG_q + G_p^2 \big) + G\big( E_pG_p - 2E_pF_q + E_q^2 \big) \\ &\quad + F\big( E_pG_q - E_qG_p - 2E_qF_q + 4F_pF_q - 2F_pG_p \big) - 2(EG - F^2)\big( E_{qq} - 2F_{pq} + G_{pp} \big) , \end{aligned} $$
burada alt indisler kısmi türevlerdir. 12. maddede şu sonuca varır: eğri bir yüzey başka herhangi bir yüzey üzerine açılırsa, her noktadaki eğrilik ölçüsü aynı kalır. Buna bir egregium theorema der.

1. $F = 0$ için formülün @thm:egr-orthogonal ispatındaki formül olduğunu gösterin.
2. $p = u$ ve $q = v$ alarak @eq:egr-brioschi denkleminin iki determinantını açın ve $4(EG - F^2)^2$ ile @eq:egr-brioschi denkleminin sağ tarafının çarpımının Gauss formülünün sağ tarafı olduğunu gösterin.
3. Gauss 12. maddede ayrıca, yüzey üzerindeki bir şeklin integral eğriliğinin yüzey açılınca değişmediğini belirtir. Bunu @thm:egr-theorema-egregium ile ispatlayın.
:::

::: exercise exr:egr-brioschi1852 {level=4 source=brioschi1852}
Brioschi, Tortolini'ye yazdığı ve 1852'de basılan bir mektupta [@brioschi1852] determinantların özellikleri üzerinde çalıştığını yazar. İki determinantın çarpımı hakkındaki teoremin, asli eğrilik yarıçaplarının çarpımının tersi olan $1/(R_1R_2)$ için Gauss'un ifadesini verdiğini görmüştür. Şu bağıntıdan başlar:
$$ \frac{1}{R_1R_2} = \frac{DD_1 - D'^2}{(EG - F^2)^2} , $$
burada $D$, $D'$ ve $D_1$, sırasıyla $\mathbf{x}_{uu}$, $\mathbf{x}_{uv}$ ve $\mathbf{x}_{vv}$ satırlarına sahip determinantlardır; her birini $\mathbf{x}_u$ ve $\mathbf{x}_v$ satırları izler.

1. $D = \sqrt{EG - F^2}\,e$, $D' = \sqrt{EG - F^2}\,f$ ve $D_1 = \sqrt{EG - F^2}\,g$ olduğunu ve Brioschi'nin çıkış noktasının $K$ için @eq:gcv-formulas olduğunu gösterin.
2. Formülünü $(x, y, h(x, y))$ grafiğine uygulayın ve $K$ için @prop:gcv-graph sonucunu elde edin.
3. @thm:egr-brioschi ispatı $\langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle - \lvert \mathbf{x}_{uv} \rvert^2$ farkına ihtiyaç duyar. $s = (u + v)/\sqrt2$ ve $t = (u - v)/\sqrt2$ olsun. Düzlemin $(s, t, 0)$ haritasını bir silindirin $(\cos s, \sin s, t)$ haritasıyla karşılaştırın. İkisinin $E$, $F$, $G$ değerlerinin aynı olduğunu, $\langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle$ değerinin farklı olduğunu ve yukarıdaki farkın değişmediğini gösterin.
:::

::: exercise exr:egr-codazzi1868 {level=4 source=codazzi1868}
Codazzi, 1868 tarihli incelemesinin ikinci kısmında [@codazzi1868] bir yüzey üzerindeki koşulları koordinat eğrilerinin yön kosinüsleriyle yazar. Sonunda ortogonal koordinat eğrilerini alır. Bu durumun denklemlerinin, Paris Akademisi'nin 1860 ödülü için koyduğu uygulanabilir yüzeyler sorusunda kullandığı denklemler olduğunu söyler. Bonnet'nin bunları 16 Kasım 1863 tarihli bir notta geometrik bir ispatla yayımladığını ekler.

1. $F = 0$ için @eq:egr-codazzi denklemini, @eq:egr-christoffel-orthogonal kullanarak şöyle yazın:
$$ \begin{aligned} e_v - f_u &= \frac{E_v}{2}\Big( \frac{e}{E} + \frac{g}{G} \Big) - \frac{f}{2}\Big( \frac{E_u}{E} - \frac{G_u}{G} \Big) , \\ g_u - f_v &= \frac{G_u}{2}\Big( \frac{e}{E} + \frac{g}{G} \Big) - \frac{f}{2}\Big( \frac{G_v}{G} - \frac{E_v}{E} \Big) . \end{aligned} $$
2. $f = 0$ alın ve @ex:egr-codazzi-lines içindeki iki denklemi elde edin.
3. Bir haritada $F = f = 0$ olsun ve asli eğrilikler $k_1 = e/E$ ile $k_2 = g/G$ sabit olsun, $k_1 \ne k_2$ olsun. $E_v = G_u = 0$ olduğunu gösterin ve @eq:egr-orthogonal ile $k_1k_2 = 0$ olduğunu çıkarın. Hangi yüzeylerin böyle haritaları vardır?
:::

::: exercise exr:egr-bonnet1867 {level=4 source=bonnet1867}
Bonnet'nin, verilen bir yüzeye bükülebilen yüzeyler üzerine incelemesinin ikinci kısmı 1867'de yayımlandı [@bonnet1867]. Bu kısımda, iki formun Gauss ve Codazzi-Mainardi denklemlerini sağladığında bir yüzeyi uzaydaki konumu farkıyla belirlediğini ispatlar. Bu alıştırma, birinci formu düzlemin birinci formu olan ve ikinci formunda $f = g = 0$ olan yüzeyleri bulur.

1. Bir disk üzerinde $E = G = 1$, $F = 0$, $f = g = 0$ ve $e = e(u, v)$ olsun. @eq:egr-gauss denkleminin geçerli olduğunu ve @eq:egr-codazzi denkleminin ancak ve ancak $e$ yalnızca $u$'ya bağlıysa geçerli olduğunu gösterin.
2. $e = c$, $c \ne 0$ sabiti olsun. @eq:egr-frame-system sistemini yazın. $\mathbf{x}_v$ vektörünün sabit bir birim vektör olduğunu ve $\mathbf{x}_u$ vektörünün $\mathbf{x}_{uuu} = -c^2\mathbf{x}_u$ denklemini sağladığını gösterin. Yüzeyin $1/\lvert c \rvert$ yarıçaplı bir silindirin parçası olduğunu çıkarın.
3. $e = e(u)$ olsun. Yüzeyin, $\mathbf{b}$ birim vektörüne ortogonal bir düzlemdeki, birim hızlı ve eğriliği $\lvert e(u) \rvert$ olan bir $\boldsymbol{\gamma}$ düzlem eğrisi üzerindeki $\boldsymbol{\gamma}(u) + v\mathbf{b}$ silindiri olduğunu gösterin. $e(u) = u$ için eğri bir klotoittir; eğriliği uzunluğuyla orantılı olarak artar.
:::

::: exercise exr:egr-brioschi-compute {level=2 compute=true}
`examples/G3/surface` paketinin `Metric`, `Induced`, `BrioschiK` ve `Ellipsoid` öğelerini kullanın.

1. $E = G = 1/v^2$, $F = 0$ yarı düzlem metriği için `BrioschiK` hatasını $(0, v)$ noktasında $v = 1$, $0.1$, $0.01$ için $h = 10^{-3}$ ve $10^{-4}$ adımlarıyla bulun. Hatanın yaklaşık $3(h/v)^2$ olduğunu ve $h = 10^{-3}v$ adımının üç noktada da aynı hatayı verdiğini gösterin. Hata neden yalnızca $h/v$'ye bağlıdır?
2. $\mathbf{x}$, `Ellipsoid(3, 2, 1)` olsun; yani $(3\cos v\cos u, 2\cos v\sin u, \sin v)$ haritası. $(0.3, 0.5)$ noktasında $h_1 \in \{10^{-3}, 10^{-5}, 10^{-7}\}$ ve $h_2 \in \{10^{-2}, 10^{-3}, 10^{-4}\}$ için `BrioschiK(Induced(x, h1), 0.3, 0.5, h2)` değerini hesaplayın ve @exr:gcv-level-set formülünden gelen tam değerle karşılaştırın. Hangi adım çifti en iyisidir? Hataları, metriğin $\varepsilon/h_1$ yuvarlama hatasıyla ve $h_2^2$'ye bölmeyle açıklayın.
:::

::: exercise exr:egr-lean {level=2 lean=true}
@thm:egr-gauss-equation ispatı Weingarten katsayılarının iki özdeşliğini kullanır ve @thm:egr-orthogonal ispatı $F = 0$ iken iki determinantı açar. İspatları tamamlayın. $D = EG - F^2$ yazın ve $a_{ij}$ katsayıları için @thm:gmap-weingarten kullanın. `field_simp` ve `ring` taktikleri ile `Matrix.det_fin_three` lemması yardımcı olur.

```lean
example (E F G e f g : ℝ) (hD : E * G - F ^ 2 ≠ 0) :
    e * ((f * F - g * E) / (E * G - F ^ 2)) - f * ((e * F - f * E) / (E * G - F ^ 2))
        = -E * ((e * g - f ^ 2) / (E * G - F ^ 2)) ∧
      e * ((g * F - f * G) / (E * G - F ^ 2)) - f * ((f * F - e * G) / (E * G - F ^ 2))
        = F * ((e * g - f ^ 2) / (E * G - F ^ 2)) := by
  sorry

example (E G Eu Ev Gu Gv Evv Guu : ℝ) :
    Matrix.det !![-Evv / 2 - Guu / 2, Eu / 2, -Ev / 2; -Gu / 2, E, 0; Gv / 2, 0, G]
        - Matrix.det !![0, Ev / 2, Gu / 2; Ev / 2, E, 0; Gu / 2, 0, G]
      = -(Evv + Guu) * E * G / 2 + (Eu * Gu * G + Ev * Gv * E + Ev ^ 2 * G + Gu ^ 2 * E) / 4 := by
  sorry
```
:::

::: lean exr:egr-lean
:::
