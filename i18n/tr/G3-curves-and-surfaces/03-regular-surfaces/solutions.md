---
title: Çözümler
source: content/G3-curves-and-surfaces/03-regular-surfaces/solutions.md
source_hash: "e783cbf6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rsf-definition
1. $\mathbb{R}^2$ üzerindeki $\mathbf{x}(u, v) = (u, v, 0)$ dönüşümü pürüzsüzdür, tersi $(x, y, z) \mapsto (x, y)$ izdüşümünün kısıtlamasıdır ve $\mathbf{x}_u \times \mathbf{x}_v = \mathbf{e}_3 \ne \mathbf{0}$. $\mathbb{R}^3$'ün düzlemle kesişimi açık birim disk olan açık kümeleri, $V \cap \{ z = 0 \} = \{ x^2 + y^2 < 1, \ z = 0 \}$ olan $V$ açık kümeleridir; örneğin açık birim yuvar ve $x^2 + y^2 < 1$ dolu silindiri.
2. Burada $1 - z = \frac95$ olduğundan $\pi_{\mathbf{n}}(\mathbf{p}) = (0, \frac13)$. @eq:rsf-stereo-inverse içinde $u = 0$ ve $v = \frac13$ için $u^2 + v^2 + 1 = \frac{10}{9}$ ve $\frac{9}{10}(0, \frac23, -\frac89) = (0, \frac35, -\frac45)$ bulunur.
3. $\mathbf{x}_u \times \mathbf{x}_v = (3u^2, 0, 0) \times (0, 1, 0) = (0, 0, 3u^2)$ ve bu, $u = 0$ doğrusu üzerinde $\mathbf{0}$ olur. Yani diferansiyel üzerindeki koşul orada bozulur. Düzlem yine de regüler bir yüzeydir, çünkü tanım her noktanın çevresinde bir harita olmasını ister ve $(u, v, 0)$ böyle bir haritadır.
:::

::: answer chk:rsf-graphs-levels
1. $\nabla F = (2x, 2y, 0)$ yalnızca $z$ ekseni üzerinde $\mathbf{0}$ olur ve orada $F = 0 \ne 1$. Yani $1$ bir regüler değerdir ve seviye kümesi $x^2 + y^2 = 1$ silindiridir.
2. Bu, $yz$ düzlemi üzerindeki $x = z^3$ grafiğidir. Koordinatlar yeniden adlandırılınca @thm:rsf-graph gereğince regülerdir. Aynı zamanda $F = x - z^3$ için $F = 0$ seviye kümesidir ve $\nabla F = (1, 0, -3z^2) \ne \mathbf{0}$.
3. $\nabla F = 2(x, y, -z)$ yalnızca orijinde $\mathbf{0}$ olur ve orada $F = 0$. Yani her $c \ne 0$ bir regüler değerdir. $c = 0$ için teorem bir şey söylemez ve seviye kümesi @prop:rsf-cone içindeki konidir.
:::

::: answer chk:rsf-change-of-parameters
1. Güney kutbundan alınan haritanın tersi $\pi_{-\mathbf{n}}(x, y, z) = (x, y)/(1 + z)$'dir. $r^2 = u^2 + v^2 > 0$ olmak üzere $\mathbf{p} = \pi_{\mathbf{n}}^{-1}(u, v)$ için $1 + z = 2r^2/(r^2 + 1)$ bulunur, dolayısıyla $\pi_{-\mathbf{n}}(\mathbf{p}) = \frac{(2u, 2v)}{r^2 + 1} \cdot \frac{r^2 + 1}{2r^2} = \frac{(u, v)}{r^2}$.
2. $f \circ \mathbf{x}(u, v) = (u^2 + v^2 - 1)/(u^2 + v^2 + 1)$ ifadesi, iki polinomun, paydası en az $1$ olan bir oranıdır, bu yüzden pürüzsüzdür. $\mathbf{n}$ noktasında güney kutbundan alınan harita $(1 - r^2)/(1 + r^2)$ verir ve bu da pürüzsüzdür.
3. Süreklilik, $\boldsymbol{\varphi}^{-1}(\mathbf{y}(V))$ kümesini $S_1$ içinde açık yapar. Böylece yerel gösterim, pürüzsüzlüğün anlam taşıdığı $\mathbb{R}^2$ içindeki bir açık kümede tanımlıdır.
:::

::: answer chk:rsf-tangent-plane
1. $F = x^2 + y^2 - z^2$ için $\nabla F(\mathbf{p}) = (2, 2, -2)$. @cor:rsf-level-tangent gereğince $T_{\mathbf{p}}S = \{ \mathbf{w} : w_1 + w_2 - w_3 = 0 \}$ ve afin teğet düzlem $x + y - z = 1$'dir.
2. $\boldsymbol{\varphi}$, doğrusal $-I$ dönüşümünün kısıtlamasıdır, dolayısıyla $d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}) = -\mathbf{w}$. Bu dönüşüm $T_{\mathbf{p}}S^2 = \mathbf{p}^\perp$ düzlemini $T_{-\mathbf{p}}S^2 = \mathbf{p}^\perp$ düzlemine örten biçimde gönderir ve tersinirdir. @thm:rsf-inverse-function gereğince $\boldsymbol{\varphi}$ her noktada bir yerel difeomorfizmadır. Kendi tersi olduğu için aynı zamanda bir difeomorfizmadır.
3. $\mathbf{x}(u, v) = (u, v, f(u, v))$ haritasında $\mathbf{x}_u = (1, 0, f_x)$ ve $\mathbf{x}_v = (0, 1, f_y)$. @thm:rsf-tangent-plane gereğince bunlar $T_{\mathbf{p}}S$ düzlemini gerer.
:::

::: answer chk:rsf-orientation
1. $\mathbf{N}(x, y, z) = (x, y, 0)$. Bu alan süreklidir, silindir üzerinde uzunluğu $1$'dir ve $F = x^2 + y^2$ için $\nabla F / \lVert \nabla F \rVert$ ifadesidir.
2. $\mathbf{x}_u \times \mathbf{x}_v = (1, 0, f_u) \times (0, 1, f_v) = (-f_u, -f_v, 1)$. Üçüncü koordinatı pozitiftir, yani harita normali yukarı bakar.
3. Bir disk yol bağlantılıdır, bu yüzden onun üzerinde $\mathbf{N} = \pm\mathbf{N}_{\mathbf{x}}$ içindeki işaret bütün noktalarda aynıdır. İki parçalı bir açık kümede işaret bu parçalarda farklı olabilir ve $u$ ile $v$'nin tek bir yer değiştirmesi ikisini birden düzeltmez. Bu yer değiştirme bir diski yine bir diske gönderir.
:::

::: answer chk:rsf-gallery
1. Harita, $f > 0$ olsun diye $-\pi/2 < v < \pi/2$ için $\mathbf{x}(u, v) = (\cos v\cos u, \ \cos v\sin u, \ \sin v)$ biçimindedir. Bu, @eq:rsf-spherical ifadesidir. Meridyenler, kutuplar hariç, güney kutbundan kuzey kutbuna giden yarım büyük çemberlerdir. Paralellerse $\sin v$ yüksekliğinde ve $\cos v$ yarıçapında enlem çemberleridir.
2. $\mathbf{x}_t = (1, -v\sin t, v\cos t)$ ve $\mathbf{x}_v = (0, \cos t, \sin t)$, dolayısıyla $\mathbf{x}_t \times \mathbf{x}_v = (-v, -\sin t, \cos t)$. Uzunluğu $\sqrt{1 + v^2} \ge 1$ olduğundan yüzey her yerde regülerdir.
3. $\boldsymbol{\beta}(s) = A(\cos(s/A), \sin(s/A), 0)$ ve $u = s/A$ olsun. O zaman $\mathbf{N} = -(\cos u, \sin u, 0)$ ve $\mathbf{B} = \mathbf{e}_3$, dolayısıyla @eq:rsf-tube şunu verir: $\big( (A - r\cos\theta)\cos u, \ (A - r\cos\theta)\sin u, \ r\sin\theta \big)$. $\theta \mapsto \pi - \theta$ değişimi bunu $a = r$, $R = A$ ve $v = \theta$ ile @eq:surf-torus ifadesine dönüştürür.
:::

::: answer chk:rsf-numeric
1. Test, ızgara noktaları arasında bir şey söylemez. $a$ fonksiyonu aralarındaki bir noktada $0$ olabilir. Test ayrıca haritanın birebir olup olmadığı hakkında da bir şey söylemez. Bir ispat için $a$'nın türevleri üzerinde bir sınır ya da elle bir hesap gerekir.
2. Veriler $25.8/n^2$ hatasını verir, örneğin $6.46 \cdot 10^{-4} \cdot 200^2 = 25.8$. Bu hata $n > 5100$ için, yani yaklaşık $2n^2 \approx 5 \cdot 10^7$ hücre için $10^{-6}$'nın altındadır. Bu boyutta toplamdaki yuvarlama hataları da önem kazanmaya başlar.
:::

## Alıştırmalar

::: solution exr:rsf-ellipsoid
1. $\mathbf{x}_u = (-a\cos v\sin u, \ b\cos v\cos u, \ 0)$ ve $\mathbf{x}_v = (-a\sin v\cos u, \ -b\sin v\sin u, \ c\cos v)$. Vektörel çarpımın koordinatları $bc\cos^2 v\cos u$, $ac\cos^2 v\sin u$ ve $ab\cos v\sin v$'dir, yani verilen vektördür. $U$ üzerinde $\cos v > 0$. Parantezin ilk iki koordinatı yalnızca $\cos v = 0$ ise birlikte $0$ olur, dolayısıyla parantez $\mathbf{0}$ değildir.
2. $L$ doğrusal ve tersinirdir ve $S^2$'yi $E$ üzerine gönderir. Yani $L \circ \mathbf{y}$ pürüzsüzdür, diferansiyeli $L \circ d\mathbf{y}$'nin rankı $2$'dir ve tersi $\mathbf{y}^{-1} \circ L^{-1}$ süreklidir. $L^{-1}$ sürekli olduğundan $L(\mathbf{y}(V))$ görüntüsü $E$ içinde açıktır. $L$ ile bileşke alınan iki stereografik haritadan biri $E$'yi $(0, 0, c)$ noktası dışında, öteki $(0, 0, -c)$ noktası dışında örter; ikisi birlikte $E$'nin tamamını örter.
:::

::: solution exr:rsf-graph-tangent
$(1, 1)$ noktasında $f(1, 1) = -2$, $f_x = 3x^2 - 3y^2 = 0$ ve $f_y = -6xy = -6$. Teğet düzlem $z = -2 - 6(y - 1) = 4 - 6y$'dir. @chk:rsf-orientation gereğince yukarı bakan normal $(-f_x, -f_y, 1) = (0, 6, 1)$'dir, dolayısıyla birim normaller $\pm(0, 6, 1)/\sqrt{37}$'dir. Orijinde $f_x = f_y = 0$ ve teğet düzlem $z = 0$'dır. $f = x(x - \sqrt3 y)(x + \sqrt3 y)$ olduğundan yüzey bu düzlemle $x = 0$ ve $x = \pm\sqrt3\,y$ olmak üzere üç doğru boyunca kesişir.
:::

::: solution exr:rsf-level-normal
1. $\mathbf{x}(u, v)$ noktasında $\rho = \sqrt{x^2 + y^2} = A + R\cos v > 0$ ve $\rho - A = R\cos v$. Böylece $\nabla F = 2\big( (\rho - A)x/\rho, \ (\rho - A)y/\rho, \ z \big) = 2R(\cos v\cos u, \ \cos v\sin u, \ \sin v)$. Uzunluğu $2R \ne 0$ olduğundan $R^2$ bir regüler değerdir.
2. $\mathbf{x}_u = \rho\,(-\sin u, \cos u, 0)$ ve $\mathbf{x}_v = R\,(-\sin v\cos u, \ -\sin v\sin u, \ \cos v)$. Vektörel çarpımları $R\rho\,(\cos v\cos u, \ \cos v\sin u, \ \sin v) = R(A + R\cos v)\,\nabla F/\lVert \nabla F \rVert$'dir. Çarpan pozitiftir, dolayısıyla iki birim normal eşittir. İkisi de merkez çemberinden dışarı bakar.
:::

::: solution exr:rsf-cylinder
1. $\mathbf{x}_u \times \mathbf{x}_v = (-\sin u, \cos u, 0) \times (0, 0, 1) = (\cos u, \sin u, 0) \ne \mathbf{0}$. $(\cos u, \sin u)$ noktası $u \in (0, 2\pi)$'yi belirler, dolayısıyla $\mathbf{x}$ birebirdir. Görüntüsü, $C$'den $\{ (1, 0, z) \}$ doğrusunun çıkarılmasıyla elde edilir ve doğru kapalı olduğundan bu küme $C$ içinde açıktır. Tersi, @sec:rsf-definition içindeki $\theta$ açı fonksiyonuyla $(\theta(x, y), z)$'dir ve süreklidir. $\mathbf{y}$ haritası aynıdır, yalnız kesik $\{ (-1, 0, z) \}$ doğrusu boyuncadır. İki görüntü $C$'yi örter.
2. Ortak kısım, $C$'den iki doğrunun da çıkarılmasıyla elde edilir. $u \in (0, \pi)$ için $\mathbf{h}(u, v) = (u, v)$ ve $u \in (\pi, 2\pi)$ için $\mathbf{h}(u, v) = (u - 2\pi, v)$. İki parçada da $D\mathbf{h} = I$ ve determinantı $1$'dir.
3. $\mathbf{N}_{\mathbf{x}} = (\cos u, \sin u, 0) = (x, y, 0)$ ve bu, @chk:rsf-orientation içindeki $F = x^2 + y^2$ için $\nabla F/\lVert \nabla F \rVert$ normalidir. Ortak kısım yol bağlantılı olmasa da $\{ \mathbf{x}, \mathbf{y} \}$ atlası @thm:rsf-orientable-atlas içindeki özelliğe sahiptir.
:::

::: solution exr:rsf-cone-tangent
1. $\mathbf{x}_t = v\,\mathbf{w}'$ ve $\mathbf{x}_v = \mathbf{w}$, dolayısıyla $v > 0$ için $\mathbf{x}_t \times \mathbf{x}_v = v\,\mathbf{w}' \times \mathbf{w} \ne \mathbf{0}$. $\mathbf{x}(t, v)$ noktasındaki teğet düzlemi $\mathbf{w}(t)$ ve $\mathbf{w}'(t)$ gerer ve bunlar $v$'ye bağlı değildir.
2. $\mathbf{p} - \mathbf{a} = v\,\mathbf{w}(t)$ vektörü $T_{\mathbf{p}}S$ içindedir, dolayısıyla $\mathbf{a} = \mathbf{p} - v\,\mathbf{w}(t)$ noktası $\mathbf{p} + T_{\mathbf{p}}S$ içindedir.
3. $\mathbf{a} = \mathbf{0}$ ve $\mathbf{w}(t) = (\cos t, \sin t, 1)$ ile $\mathbf{w} \times \mathbf{w}' = (-\cos t, -\sin t, 1) \ne \mathbf{0}$ bulunur. $F = x^2 + y^2 - z^2$ için $\nabla F(\mathbf{p}) = 2(x, y, -z)$ ve afin teğet düzlem $(\mathbf{q} - \mathbf{p}) \cdot (x, y, -z) = 0$'dır. $\mathbf{q} = \mathbf{0}$ noktası $-(x^2 + y^2 - z^2) = 0$ verir, yani düzlem üzerindedir. Ana doğru boyunca $\lambda > 0$ için $\nabla F(\lambda\mathbf{p}) = \lambda\nabla F(\mathbf{p})$ olduğundan düzlem aynıdır.
:::

::: solution exr:rsf-saddle-ruled
1. Her $s$ için $(a + sd_1)(b + sd_2) = ab + sd_3$ olması, $d_1d_2 = 0$ ve $d_3 = ad_2 + bd_1$ demektir. Bir çarpan farkıyla çözümler $(1, 0, b)$ ve $(0, 1, a)$'dır. Yani her noktadan tam iki doğru geçer.
2. $\mathbf{x}(t, v) = (t, 0, 0) + v\,(0, 1, t) = (t, v, tv)$. Burada $\boldsymbol{\alpha}' \times \mathbf{w} = (0, -t, 1)$ ve $\mathbf{w}' \times \mathbf{w} = (-1, 0, 0)$, dolayısıyla @eq:rsf-ruled-normal ifadesi $(-v, -t, 1) \ne \mathbf{0}$ olur. İkinci aile $(0, t, 0) + v\,(1, 0, t) = (v, t, tv)$'dir ve $\boldsymbol{\alpha}' \times \mathbf{w} + v\,\mathbf{w}' \times \mathbf{w} = (t, v, -1) \ne \mathbf{0}$.
:::

::: solution exr:rsf-helix-tube
$c^2 = a^2 + b^2$ olsun. O zaman $\boldsymbol{\beta}' \times \boldsymbol{\beta}'' = (ab\sin t, -ab\cos t, a^2)$ vektörünün uzunluğu $ac$'dir ve $\det(\boldsymbol{\beta}', \boldsymbol{\beta}'', \boldsymbol{\beta}''') = a^2 b$. Dolayısıyla $\kappa = ac/c^3 = a/c^2$ ve $\tau = a^2b/(ac)^2 = b/c^2$. @eq:rsf-tube-normal gereğince tüp, her $\theta$ için $r\kappa\cos\theta \ne 1$ olduğunda her noktada regülerdir. Bu ancak ve ancak $r\kappa < 1$ ise, yani $r < (a^2 + b^2)/a$ ise geçerlidir. $b = 0$ için helis $a$ yarıçaplı bir çemberdir ve $r < a$ koşulu @chk:rsf-gallery içindeki simit koşuludur. Regüler dönüşüm yine de kendisiyle kesişebilir, örneğin $r$, iki tur arasındaki $2\pi\lvert b \rvert$ uzaklığına göre büyükse.
:::

::: solution exr:rsf-torus-height
1. $h \circ \mathbf{x} = (A + R\cos v)\cos u$ ve $\partial_u = -(A + R\cos v)\sin u$, $\partial_v = -R\sin v\cos u$. @prop:rsf-differential gereğince $dh_{\mathbf{p}} = 0$ ancak ve ancak ikisi de $0$ ise sağlanır. $A + R\cos v > 0$ olduğundan $\sin u = 0$, yani $\cos u = \pm 1$ ve $\sin v = 0$. Dört noktada $u, v \in \{ 0, \pi \}$. $u \in (0, 2\pi)$ olan harita $u = 0$'ı kaçırır, ama aynı formül $u \in (-\pi, \pi)$ olan haritada geçerlidir.
2. $dh_{\mathbf{p}}(\mathbf{w}) = w_1$ ifadesi $T_{\mathbf{p}}S$ üzerinde ancak ve ancak $T_{\mathbf{p}}S = \mathbf{e}_1^\perp$ ise, yani $\mathbf{N} = \pm\mathbf{e}_1$ ise $0$'dır. Dört nokta $(\pm(A + R), 0, 0)$ ve $(\pm(A - R), 0, 0)$'dır ve $h$ değerleri $\pm(A + R)$ ile $\pm(A - R)$'dir. En büyük değer $A + R$, en küçük değer $-(A + R)$'dir. $(A - R, 0, 0)$ noktasında paralel boyunca $h = (A - R)\cos u$ bir maksimuma, meridyen boyunca $h = A + R\cos v$ bir minimuma sahiptir, dolayısıyla burası bir ekstremum değildir. Aynısı $(-(A - R), 0, 0)$ için de geçerlidir.
:::

::: solution exr:rsf-stereo-diffeo
1. $S^2 \setminus \{\mathbf{n}\}$ üzerinde @eq:rsf-stereo-inverse içindeki $\mathbf{x}$ haritasını ve $P$'nin $(u, v) \mapsto (u, v, 0)$ haritasını alın. Bu haritalarda hem $\pi_{\mathbf{n}}$ hem de tersi $(u, v) \mapsto (u, v)$ yerel gösterimine sahiptir ve bu pürüzsüzdür. Yani $\pi_{\mathbf{n}}$ bir difeomorfizmadır.
2. $T_{\mathbf{s}}S^2 = \mathbf{s}^\perp$, $z = 0$ düzlemidir. $\boldsymbol{\alpha}$, $S^2$ üzerinde $\boldsymbol{\alpha}(0) = \mathbf{s}$ ve $\boldsymbol{\alpha}'(0) = \mathbf{w}$ olan bir eğri olsun. O zaman $\pi_{\mathbf{n}} \circ \boldsymbol{\alpha} = (\alpha_1, \alpha_2)/(1 - \alpha_3)$. $\alpha_1(0) = \alpha_2(0) = 0$ ve $\alpha_3(0) = -1$ olduğundan $0$ noktasındaki türev $(w_1, w_2)/2$'dir. @eq:rsf-stereo-metric gereğince $(0, 0)$ noktasında $\mathbf{x}_u = (2, 0, 0)$ ve $\mathbf{x}_v = (0, 2, 0)$. Yani $d\mathbf{x}_{\mathbf{0}}$ $2$ ile çarpar ve tersi $d(\pi_{\mathbf{n}})_{\mathbf{s}}$ $2$'ye böler.
:::

::: solution exr:rsf-enneper
1. $\mathbf{x}_u = (1 - u^2 + v^2, \ 2uv, \ 2u)$ ve $\mathbf{x}_v = (2uv, \ 1 - v^2 + u^2, \ -2v)$. O zaman $\mathbf{x}_u \cdot \mathbf{x}_v = 2uv(1 - u^2 + v^2) + 2uv(1 - v^2 + u^2) - 4uv = 0$. Ayrıca $(1 - u^2 + v^2)^2 + 4u^2v^2 = (1 + u^2 + v^2)^2 - 4u^2$, dolayısıyla $\lVert \mathbf{x}_u \rVert^2 = (1 + u^2 + v^2)^2$ ve $\mathbf{x}_v$ için de, $u$ ile $v$ yer değiştirilerek aynısı geçerlidir. Alan elemanı $\lVert \mathbf{x}_u \rVert\,\lVert \mathbf{x}_v \rVert = (1 + u^2 + v^2)^2$'dir.
2. $(u, v) \mapsto (-u, v)$ dönüşümü ilk koordinat olan $u(1 - u^2/3 + v^2)$'nin işaretini değiştirir, diğer ikisini korur. İlk koordinat $u^2 = 3(1 + v^2)$ olduğunda $0$'dır ve o zaman $(u, v) \ne (-u, v)$ noktalarının görüntüsü aynıdır. Bu noktalarda $u^2 + v^2 = 3 + 4v^2$ olur ve küçük $v$ için $3$'e yakındır. $v = 0$ için $(\pm\sqrt3, 0)$ noktalarının ikisi de $(0, 0, 3)$'e gider.
3. Değerler yaklaşık $0.51$, $0.47$, $0.12$, $0.013$ ve $0.003$'tür. Değer $s = 1.7$ ile $s = 1.75$ arasında düşer. $s \ge \sqrt3 \approx 1.732$ olduğunda kare $(\pm\sqrt3, 0)$ çiftini içerir. $s = 1.7$ için en küçük uzaklık, $(\pm 1.7, 0)$ görüntülerinin uzaklığı olan $2(1.7 - 1.7^3/3) \approx 0.12$'dir. $\sqrt3$'ün üstündeki değerler $0$ değildir, çünkü ızgara tam çiftleri kaçırır.
:::

::: solution exr:rsf-lean
Payda pozitiftir, `field_simp` onu temizler ve `ring` $(2u)^2 + (2v)^2 + (r^2 - 1)^2 = (r^2 + 1)^2$ eşitliğini kontrol eder. İkinci iddia için sol taraftan $1$ çıkarılırsa $(1 + w^2)(\sin^2 t + \cos^2 t - 1)$ elde edilir ve `linear_combination` bunu `Real.sin_sq_add_cos_sq` özdeşliğiyle kontrol eder.

```lean
example (u v : ℝ) :
    (2 * u / (u ^ 2 + v ^ 2 + 1)) ^ 2 + (2 * v / (u ^ 2 + v ^ 2 + 1)) ^ 2
      + ((u ^ 2 + v ^ 2 - 1) / (u ^ 2 + v ^ 2 + 1)) ^ 2 = 1 ∧
    ∀ t w : ℝ, (Real.cos t - w * Real.sin t) ^ 2 + (Real.sin t + w * Real.cos t) ^ 2 - w ^ 2 = 1 := by
  constructor
  · have hd : u ^ 2 + v ^ 2 + 1 ≠ 0 := by positivity
    field_simp
    ring
  · intro t w
    linear_combination (1 + w ^ 2) * Real.sin_sq_add_cos_sq t
```

Nokta $\boldsymbol{\alpha}(t) + w\,(\boldsymbol{\alpha}'(t) + \mathbf{e}_3)$'dir, dolayısıyla $t$ sabit tutulduğunda elde edilen doğru, @prop:rsf-hyperboloid-ruled içindeki $+$ işaretli doğrudur.
:::

::: solution exr:rsf-two-orientations
1. $\mathbf{M}$ bir birim normal alan olsun. Her noktada $\mathbf{M}(\mathbf{p})$ ve $\mathbf{N}(\mathbf{p})$, $(T_{\mathbf{p}}S)^\perp$ doğrusu üzerinde birim vektörlerdir, dolayısıyla $\mathbf{M} \cdot \mathbf{N} = \pm 1$. Bu fonksiyon yol bağlantılı $S$ kümesi üzerinde süreklidir, bu yüzden @prop:path-connected-ivt gereğince sabittir. Yani $\mathbf{M} = \mathbf{N}$ ya da $\mathbf{M} = -\mathbf{N}$.
2. İki açık yarım küre yol bağlantılıdır ve madde 1 gereğince her birinde normal $\mathbf{p}$ ya da $-\mathbf{p}$'dir. Seçimler serbest olduğundan dört alan vardır.
:::

::: solution exr:rsf-abs-not-regular
$S$'nin regüler olduğunu varsayalım. @prop:rsf-local-graph gereğince öyle bir $V \ni \mathbf{0}$ açık kümesi vardır ki $V \cap S$, bir koordinat düzleminin bir $D$ açık kümesi üzerinde bir grafiktir.

- $xy$ düzlemi üzerinde: küçük $(x, y)$ için $(x, y)$ üzerindeki tek $S$ noktası $(x, y, \lvert x \rvert)$'dir ve $V$ içindedir. Yani $(0, 0)$ yakınında $f(x, y) = \lvert x \rvert$ olur ve bunun $(0, 0)$ noktasında $x$'e göre kısmi türevi yoktur.
- $xz$ düzlemi üzerinde: küçük $y$ için $(0, y, 0)$ noktaları $V \cap S$ içindedir ve hepsi $(0, 0)$ üzerindedir.
- $yz$ düzlemi üzerinde: küçük $\varepsilon > 0$ için $(\varepsilon, 0, \varepsilon)$ ve $(-\varepsilon, 0, \varepsilon)$ noktaları $V \cap S$ içindedir ve ikisi de $(0, \varepsilon)$ üzerindedir.

Her durum imkânsızdır, dolayısıyla $S$ regüler bir yüzey değildir.
:::

::: solution exr:rsf-compact-normals
$h(\mathbf{p}) = \mathbf{p} \cdot \mathbf{w}$ fonksiyonu kompakt $S$ kümesi üzerinde süreklidir, bu yüzden bir $\mathbf{p}$ noktasında en büyük değerini alır. $\boldsymbol{\alpha}$, $S$ üzerinde $\boldsymbol{\alpha}(0) = \mathbf{p}$ olan bir eğri olsun. O zaman $h \circ \boldsymbol{\alpha}$ fonksiyonunun $0$'da bir maksimumu vardır, dolayısıyla @ex:rsf-height içindeki gibi $\boldsymbol{\alpha}'(0) \cdot \mathbf{w} = 0$. Yani $T_{\mathbf{p}}S \subseteq \mathbf{w}^\perp$ ve ikisi de düzlem olduğundan eşittirler. O zaman $\mathbf{w}$, $T_{\mathbf{p}}S$'ye ortogonaldir, yani $S$'nin $\mathbf{p}$ noktasındaki bir normalidir.
:::

::: solution exr:rsf-mobius-surface
1. $c = \cos\frac{u}{2}$, $s = \sin\frac{u}{2}$, $\rho = 2 + vc$ olsun ve $\mathbf{e}_r = (\cos u, \sin u, 0)$, $\mathbf{e}_\theta = (-\sin u, \cos u, 0)$, $\mathbf{e}_3$ ortonormal çatısını kullanın. O zaman $\mathbf{r}_u = -\frac{v}{2}s\,\mathbf{e}_r + \rho\,\mathbf{e}_\theta + \frac{v}{2}c\,\mathbf{e}_3$ ve $\mathbf{r}_v = c\,\mathbf{e}_r + s\,\mathbf{e}_3$. Vektörel çarpımları $\rho s\,\mathbf{e}_r + \frac{v}{2}\,\mathbf{e}_\theta - \rho c\,\mathbf{e}_3$'tür ve uzunluğu $\sqrt{\rho^2 + v^2/4} \ge \rho \ge 2 - \frac12$'dir.
2. $M$'nin $y = 0$ ve $x > 0$ olan bir noktasında $\sin u = 0$ ve $\cos u = 1$ olur, yani bu nokta $\mathbf{r}(0, v)$'dir. Demek ki $\mathbf{x}$'in görüntüsü, $M$'den $\{ y = 0, \ x \ge 0 \}$ kapalı yarı düzlemindeki noktaların çıkarılmasıyla elde edilir ve bu küme $M$ içinde açıktır. $\mathbf{q} = \mathbf{r}(u, v)$ için $(x, y) = \rho\,(\cos u, \sin u)$ ve $\rho > 0$'dır, dolayısıyla $u \in (0, 2\pi)$, $(x, y)$'nin açısıdır. O zaman $\rho = \sqrt{x^2 + y^2}$, $\rho - 2 = vc$ ve $z = vs$, dolayısıyla $v = (\rho - 2)\cos\frac{u}{2} + z\sin\frac{u}{2}$. İkisi de $\mathbf{q}$'nun sürekli fonksiyonlarıdır. $\mathbf{y}$ haritası aynıdır, yalnız kesim $\mathbf{r}(\pi, v) = (-2, 0, v)$ doğru parçası boyuncadır.
3. Madde 1 ve 2 gereğince $\mathbf{x}$ ve $\mathbf{y}$ haritadır. $M$'nin her noktası $0 \le u < 2\pi$ için $\mathbf{r}(u, v)$ biçimindedir, dolayısıyla $\mathbf{x}$'in görüntüsündedir, ya da $u = 0$ ise $\mathbf{y}$'nin görüntüsündedir.
:::

::: solution exr:rsf-gauss-tangent
Madde 3, $A$'dan yüzeyin yakın noktalarına giden doğrular tek bir düzleme, yani teğet düzleme yaklaştığında, yüzeyin $A$ noktasında sürekli eğriliği olduğunu söyler. Gauss bunun sağlanmadığı noktaları, “örneğin bir koninin tepesinde olduğu gibi”, dışarıda bırakır ve yöntemlerinin orada belirsiz çözümler verdiğini not eder. @prop:rsf-cone, koninin tepe noktasında regüler olmadığını ispatlar ve orada $\nabla F = \mathbf{0}$ olur, yani onun $P$, $Q$, $R$ değerlerinin hepsi sıfırdır.

Madde 4, normali $X$, $Y$, $Z$ doğrultman kosinüsleriyle alır ve yüzey üzerindeki her doğrultu için $X\,dx + Y\,dy + Z\,dz = 0$ bulur. Bu, $T_{\mathbf{p}}S = \mathbf{N}^\perp$ demektir. Birinci yolu bir $W = 0$ denklemidir. $dW = P\,dx + Q\,dy + R\,dz$ için normal $\pm(P, Q, R)/\sqrt{P^2 + Q^2 + R^2}$'dir. Bu, @thm:rsf-level-set ve @cor:rsf-level-tangent ile verilen durumdur. İkinci yolu $x$, $y$, $z$'yi $p$ ve $q$'nun fonksiyonları olarak verir ve $dx = a\,dp + a'\,dq$ ve benzeri yazılır. Normal $(bc' - cb', \ ca' - ac', \ ab' - ba') = \mathbf{x}_p \times \mathbf{x}_q$ ile orantılıdır, @eq:rsf-unit-normal içindeki gibi. Üçüncü yolu, @thm:rsf-graph içindeki gibi $dz = t\,dx + u\,dy$ olan bir $z(x, y)$ grafiğidir ve normal $\pm(-t, -u, 1)/\sqrt{1 + t^2 + u^2}$'dir. Bu, birinci yolun $W = z - z(x, y)$ ile, ikinci yolun da $p = x$ ve $q = y$ ile özel bir hâlidir. İkisi de $(-t, -u, 1)$ vektörünü verir. Gauss dönüşümün birebir olmasını istemez, oysa @def:rsf-regular-surface bunu ister.
:::

::: solution exr:rsf-gauss-orientation
Madde 2 (VII) içinde, $L$, $L'$, $L''$ gibi üç birim vektörün $\Delta$ determinantı, bu vektörler $(1)$, $(2)$, $(3)$ eksenleriyle aynı sırada duruyorsa pozitif, ters sırada duruyorsa negatiftir. O zaman $\pm\Delta/6$, bu vektörlerin merkezle birlikte gerdiği piramidin hacmidir. Madde 5'te Gauss yüzeyin iki tarafını dış ve iç bölge olarak adlandırır ve normali dışa doğru alır.

- Birinci yol: $W$ dışa doğru pozitifse dış normal $+(P, Q, R)/\sqrt{P^2 + Q^2 + R^2}$'dir. $P$, $Q$, $R$ birlikte sıfır olmadıkça, süreklilik gereğince kural değişmez. Bu, bir regüler değer için @prop:rsf-level-orientable önermesidir.
- İkinci yol: $p$ doğrusu, $q$ doğrusu ve dış normal $x$, $y$, $z$ eksenleri gibi duruyorsa, yani $\det(\mathbf{x}_p, \mathbf{x}_q, \mathbf{N}) > 0$ ise birinci çözümü alın. $\det(\mathbf{x}_p, \mathbf{x}_q, \mathbf{N}) = (\mathbf{x}_p \times \mathbf{x}_q) \cdot \mathbf{N}$ olduğundan bu, $\mathbf{N}$'nin @eq:rsf-chart-normal içindeki harita normali olduğunu söyler.
- Üçüncü yol: $z$'nin artması dışa götürüyorsa birinci çözümü alın.

Madde 6'da eğrilik ölçüsü, yüzey üzerindeki küçük bir şekil ile küredeki görüntüsü aynı konumdaysa pozitif, zıt konumdaysa negatiftir. Gauss bunun “yalnızca her yüzeyde belirli bir yüz seçildiğinde geçerli olabileceğini”, yani normalin çizildiği yüzün seçilmesi gerektiğini not eder. Bizim sözlerimizle işaret, en azından noktanın yakınında, bir yönlendirme ister. Şekil ve normal birlikte öbür yüze geçerse işaretin değişmediğini de ekler. Bölüm 6 bunu şekil operatörünün determinantıyla gösterir.
:::
