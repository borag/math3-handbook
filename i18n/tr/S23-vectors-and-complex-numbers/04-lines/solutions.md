---
title: Çözümler
source: content/S23-vectors-and-complex-numbers/04-lines/solutions.md
source_hash: "2f72287f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:vector-equation
1. $\mathbf{r} = (1, -2) + t(3, 5)$. $t = -1$ değeri $(-2, -7)$ noktasını verir.
2. Doğrultu $(2, 0) - (0, 4) = (2, -4)$ olur: $x = 2t$ ve $y = 4 - 4t$. $(1, 2)$ noktası için $t = \tfrac{1}{2}$'dir.
3. Evet. $(-2, 2) = -2(1, -1)$ ve $(3, -1) = (1, 1) + 2(1, -1)$ olduğundan @prop:line-same-line uygulanır.
4. $t$ 0'dan 2'ye gittiği ve $\lVert \mathbf{d} \rVert = \sqrt{5}$ olduğu için $2\sqrt{5} \approx 4.47$ km.
:::

::: answer chk:normal-vector
1. Bir normal vektör $(5, -2)$, bir doğrultu vektörü $(2, 5)$'tir.
2. Bir normal vektör $(3, -1)$'dir ve $c = (3, -1) \cdot (2, -1) = 7$ olur. Böylece doğru $3x - y = 7$'dir.
3. Paralel. İkinci doğrunun normali $(3, -2)$, dolayısıyla doğrultusu $(2, 3)$'tür. $(0, 0)$ noktası ikinci doğru üzerinde değildir, bu yüzden doğrular farklıdır.
4. Doğrultular $(1, 1)$ ve $(1, 0)$: $\cos\theta = 1 / \sqrt{2}$, dolayısıyla $\theta = 45^\circ$.
:::

::: answer chk:intersections
1. $t = 4 - s$ ve $t = s$ olduğundan $t = s = 2$ ve nokta $(2, 2)$'dir.
2. Hayır. $(-4, 2) = -2(2, -1)$ olduğundan doğrultular paraleldir. $(0, 3)$ noktası birinci doğru üzerinde değildir: $x = 0$ için $t = -\tfrac{1}{2}$ gerekir ve o zaman $y = \tfrac{1}{2}$ olur.
3. $x = t$ ve $y = 2 + t$ değerlerini denklemde yerine koyun: $t + 6 + 3t = 10$, dolayısıyla $t = 1$ ve nokta $(1, 3)$'tür.
:::

::: answer chk:distance
1. $|4 \cdot 2 - 3 \cdot 3 - 5| / 5 = 6/5$.
2. $t_0 = (1, 2) \cdot (0, 5) / 5 = 2$, dolayısıyla $F = (2, 4)$. Kontrol edin: $(0, 5) - (2, 4) = (-2, 1)$ vektörü $(1, 2)$'ye diktir.
3. $P$ noktası doğru üzerindedir.
:::

## Alıştırmalar

::: solution exr:line-points-on
(a) $(2, -1)$, $(5, 1)$ ve $(-4, -5)$.

(b) $(8, 3)$: $2 + 3t = 8$ denkleminden $t = 2$ bulunur ve o zaman $-1 + 2 \cdot 2 = 3$ olur. Demek ki $(8, 3)$ noktası $\ell$ üzerindedir. $(5, 2)$: $2 + 3t = 5$ denkleminden $t = 1$ bulunur ve o zaman $y = 1 \ne 2$ olur. Demek ki $(5, 2)$ noktası $\ell$ üzerinde değildir.
:::

::: solution exr:line-through-two
$\mathbf{b} - \mathbf{a} = (2, -6)$ olduğundan $\mathbf{r} = (1, 4) + t(2, -6)$ yani $x = 1 + 2t$ ve $y = 4 - 6t$ olur. Orta nokta için $t = \tfrac{1}{2}$ olur ve nokta $(2, 1)$'dir. $t = 2$ değeri $(5, -8)$ noktasını verir.
:::

::: solution exr:line-normal-read
Bir normal vektör $(2, -5)$'tir. $(2, -5) \cdot (5, 2) = 0$ olduğundan bir doğrultu vektörü $(5, 2)$'dir. $2 + 5 = 7$ olduğundan $(1, -1)$ noktası doğru üzerindedir. Böylece $\mathbf{r} = (1, -1) + t(5, 2)$ olur. @prop:line-same-line gereğince başka cevaplar da doğrudur.
:::

::: solution exr:line-to-normal-form
(a) Bir normal vektör $(1, 3)$'tür ve $c = (1, 3) \cdot (1, 2) = 7$ olur: doğru $x + 3y = 7$'dir.

(b) Bir normal vektör $(4, -1)$'dir ve $c = (4, -1) \cdot (0, -2) = 2$ olur: doğru $4x - y = 2$'dir.
:::

::: solution exr:line-parallel-perp
Doğrultu vektörleri: $\ell_1$ için $(2, 3)$; $\ell_2$'nin normali $(3, -2)$ olduğundan doğrultusu $(2, 3)$; $\ell_3$ için $(-3, 2)$; $\ell_4$'ün normali $(2, 3)$ olduğundan doğrultusu $(-3, 2)$. Demek ki $\ell_1$ ile $\ell_2$ paraleldir, $\ell_3$ ile $\ell_4$ de paraleldir. $(2, 3) \cdot (-3, 2) = 0$ olduğundan $\ell_1$ ve $\ell_2$'nin her biri $\ell_3$ ve $\ell_4$'ün her birine diktir. Doğrulardan hiçbir ikisi aynı değildir: $(0, 1)$ noktası $\ell_2$ üzerinde değildir ve $(4, 0)$ noktası $\ell_4$ üzerinde değildir.
:::

::: solution exr:line-distance-compute
(a) $|5 - 24 - 6| / \sqrt{25 + 144} = 25 / 13$.

(b) $|0 + 0 - 4| / \sqrt{2} = 4 / \sqrt{2} = 2\sqrt{2}$.
:::

::: solution exr:line-meet-compute
Denklemler $1 + t = s$ ve $2t = 5 - s$'tir. O zaman $2t = 5 - 1 - t$ olur, dolayısıyla $t = \tfrac{4}{3}$ ve $s = \tfrac{7}{3}$ bulunur. Nokta $(1, 0) + \tfrac{4}{3}(1, 2) = (\tfrac{7}{3}, \tfrac{8}{3})$'tür. Kontrol edin: $(0, 5) + \tfrac{7}{3}(1, -1) = (\tfrac{7}{3}, \tfrac{8}{3})$.
:::

::: solution exr:line-same-or-not
(a) $(-4, 2) = -2(2, -1)$ doğrultusu paraleldir ve $(5, -1) = (1, 1) + 2(2, -1)$ noktası $\ell$ üzerindedir. @prop:line-same-line gereğince bu doğru $\ell$'dir.

(b) Doğrultu paraleldir. $(3, 1)$ noktası $\ell$ üzerinde değildir: $x = 3$ için $t = 1$ gerekir ve o zaman $y = 0$ olur. Demek ki doğru $\ell$'ye paraleldir ve ondan farklıdır.

(c) $(2, -1)$ ve $(1, 1)$ doğrultuları paralel değildir, bu yüzden doğrular tek bir noktada kesişir. $1 + 2t = 3 + s$ ve $1 - t = 1 + s$ denklemlerinden $s = -t$ ve $t = \tfrac{2}{3}$ bulunur. Nokta $(\tfrac{7}{3}, \tfrac{1}{3})$'tür.
:::

::: solution exr:line-angle-compute
Doğruların normalleri $\mathbf{n}$ ve $\mathbf{m}$ olsun. O zaman $\mathbf{d} = (-n_2, n_1)$ ve $\mathbf{e} = (-m_2, m_1)$ doğrultu vektörleridir ve $\lVert \mathbf{d} \rVert = \lVert \mathbf{n} \rVert$, $\lVert \mathbf{e} \rVert = \lVert \mathbf{m} \rVert$ ve $\mathbf{d} \cdot \mathbf{e} = n_2 m_2 + n_1 m_1 = \mathbf{n} \cdot \mathbf{m}$ olur. Böylece @eq:line-angle eşitliği, normallerle de doğrultularla da aynı $\cos\theta$ değerini verir.

İki doğru için $\mathbf{n} = (1, -2)$ ve $\mathbf{m} = (3, 1)$ olduğundan $\cos\theta = |3 - 2| / (\sqrt{5}\,\sqrt{10}) = 1 / \sqrt{50} \approx 0.141$ ve $\theta \approx 81.9^\circ$ bulunur.
:::

::: solution exr:line-ship-speed
(a) 14:30'da $t = 2.5$ olur: $(2, -1) + 2.5(3, 4) = (9.5, 9)$.

(b) $\lVert (3, 4) \rVert = 5$ olduğundan hız 5 km/sa'tir.

(c) $-1 + 4t = 11$ denkleminden $t = 3$ bulunur. Yani saat 15:00'te, $(11, 11)$ noktasında.

(d) $\tfrac{1}{5}(3, 4) = (0.6, 0.8)$ birim vektörü $\mathbf{r} = (2, -1) + s(0.6, 0.8)$ denklemini verir. Burada $s$, başlangıçtan itibaren km cinsinden uzaklıktır.
:::

::: solution exr:line-foot-compute
Burada $\mathbf{p} - \mathbf{a} = (5, -1)$ ve $\mathbf{d} = (1, 1)$ olduğundan $t_0 = 4 / 2 = 2$ ve $F = (2, 3)$ olur. O zaman $\overrightarrow{FP} = (3, -3)$ vektörü $(1, 1)$'e diktir ve $PF = \sqrt{18} = 3\sqrt{2}$ olur. Formülle: bir normal $(1, -1)$'dir ve $c = (1, -1) \cdot (0, 1) = -1$ olduğundan doğru $x - y = -1$'dir. Uzaklık $|5 - 0 + 1| / \sqrt{2} = 6 / \sqrt{2} = 3\sqrt{2}$'dir.
:::

::: solution exr:line-parallel-distance
(a) $6 - 4 = 2$ olduğundan $(2, -1)$ noktası birinci doğru üzerindedir. Bu noktanın ikinci doğruya uzaklığı $|6 - 4 - 17| / 5 = 3$'tür.

(b) $P$, birinci doğrunun bir noktası olsun, yani $\mathbf{n} \cdot \mathbf{p} = c_1$. @thm:distance-point-line gereğince bu noktanın ikinci doğruya uzaklığı $|\mathbf{n} \cdot \mathbf{p} - c_2| / \lVert \mathbf{n} \rVert = |c_1 - c_2| / \lVert \mathbf{n} \rVert$ olur ve bu her $P$ noktası için aynıdır.
:::

::: solution exr:line-reflect
@exr:line-foot-compute gereğince $x - y = -1$ doğrusu o alıştırmadaki doğrudur ve $P$'den indirilen dikmenin ayağı $F = (2, 3)$'tür. O zaman $\overrightarrow{FP} = (3, -3)$ olur ve $\mathbf{p}' = \mathbf{f} - (3, -3) = (-1, 6)$ bulunur. Kontrol edin: $-1 - 6 = -7$ olduğundan $P'$, doğrunun öbür tarafında $|-7 + 1| / \sqrt{2} = 3\sqrt{2}$ uzaklıktadır.
:::

::: hint exr:line-two-ships
\(a) için iki yol için iki farklı parametre kullanın. (c) için $t$ anında gemi 1'den gemi 2'ye giden vektöre bakın. Bu vektör iki sabit vektör için $\mathbf{w}_0 + t\mathbf{v}$ biçimindedir, dolayısıyla ucu bir doğru üzerinde hareket eder ve bu doğrunun orijine en yakın noktasını istersiniz.
:::

::: solution exr:line-two-ships
(a) $(3t, t) = (6 + s, -2 + 3s)$ denklemini çözün. İkinci bileşen $t = -2 + 3s$ verir, birinci bileşen $3(-2 + 3s) = 6 + s$ verir, dolayısıyla $s = \tfrac{3}{2}$ ve $t = \tfrac{5}{2}$ olur. Yollar $(7.5, 2.5)$ noktasında kesişir.

(b) Hayır. Gemi 1 kesişme noktasından 14:30'da, gemi 2 ise 13:30'da geçer.

(c) Gemi 1'den gemi 2'ye giden vektör $(6, -2) + t(-2, 2)$'dir. $\mathbf{a} = (6, -2)$, $\mathbf{d} = (-2, 2)$ ve $\mathbf{p} = \mathbf{0}$ için @prop:line-foot gereğince en yakın zaman $t_0 = (-2, 2) \cdot (-6, 2) / 8 = 16/8 = 2$'dir. 14:00'te gemiler $(6, 2)$ ve $(8, 4)$ noktalarındadır ve aralarındaki uzaklık $\lVert (2, 2) \rVert = 2\sqrt{2} \approx 2.83$ km'dir.
:::

::: hint exr:line-bisectors
$x$ eksenini $0x + 1y = 0$ biçiminde yazın ve @thm:distance-point-line teoremindeki iki uzaklığı eşitleyin. $|u| = |v|$ denklemi $u = v$ ya da $u = -v$ demektir.
:::

::: solution exr:line-bisectors
$(x, y)$ noktasının birinci doğruya uzaklığı $|3x + 4y - 12| / 5$, $x$ eksenine uzaklığı $|y|$'dir. Bunlar $3x + 4y - 12 = 5y$ ya da $3x + 4y - 12 = -5y$ olduğunda, yani $3x - y = 12$ doğrusu üzerinde ya da $x + 3y = 4$ doğrusu üzerinde eşittir. $(3, -1)$ ve $(1, 3)$ normallerinin iç çarpımı $3 - 3 = 0$ olduğundan bu iki doğru diktir. İki doğru, verilen iki doğrunun kesiştiği $(4, 0)$ noktasında kesişir.
:::

::: hint exr:line-triangle-area
\(b) için $AB$ doğrusunun normali $(u_2, -u_1)$'dir. @eq:distance-point-line formülünü $|\mathbf{n} \cdot (\mathbf{c} - \mathbf{a})| / \lVert \mathbf{n} \rVert$ biçiminde kullanın.
:::

::: solution exr:line-triangle-area
(a) $\overrightarrow{AB} = (4, 1)$ olduğundan $AB = \sqrt{17}$'dir. $AB$ doğrusunun bir normali $(1, -4)$'tür ve $c = 1 - 4 = -3$ olduğundan doğru $x - 4y = -3$'tür. $C$'nin doğruya uzaklığı $|2 - 24 + 3| / \sqrt{17} = 19 / \sqrt{17}$'dir. Alan $\tfrac{1}{2} \sqrt{17} \cdot 19 / \sqrt{17} = \tfrac{19}{2}$'dir.

(b) $\lVert \mathbf{n} \rVert = \lVert \overrightarrow{AB} \rVert$ olan $\mathbf{n} = (u_2, -u_1)$ ile $C$'den inen yükseklik $|u_2 v_1 - u_1 v_2| / \lVert \overrightarrow{AB} \rVert$ olur. Alan, taban çarpı yüksekliğin yarısıdır: $\tfrac{1}{2}|u_1 v_2 - u_2 v_1|$. (a) için $u = (4, 1)$ ve $v = (1, 5)$ değerleri $\tfrac{1}{2}|20 - 1| = \tfrac{19}{2}$ verir.
:::

::: hint exr:line-sides
$PQ$ doğru parçası, $0 \le t \le 1$ için $\mathbf{r} = \mathbf{p} + t(\mathbf{q} - \mathbf{p})$'dir. $g(t) = \mathbf{n} \cdot \mathbf{r} - c$ değerinin $(1 - t)g(0) + t\,g(1)$ olduğunu gösterin.
:::

::: solution exr:line-sides
İpucuyla, $g(t) = \mathbf{n} \cdot \mathbf{p} - c + t\,\mathbf{n} \cdot (\mathbf{q} - \mathbf{p}) = (1 - t)g(0) + t\,g(1)$ olur. Burada $g(0) = \mathbf{n} \cdot \mathbf{p} - c$ ve $g(1) = \mathbf{n} \cdot \mathbf{q} - c$'dir. $P$ ve $Q$ noktaları $\ell$ üzerinde olmadığı için ikisi de 0 değildir. İşaretleri aynıysa, $0 \le t \le 1$ için $g(t)$, 0 ya da o işaretli ve ikisi birden 0 olmayan iki terimin toplamıdır. Dolayısıyla $g(t) \ne 0$ olur ve doğru parçası $\ell$'yi kesmez. İşaretleri farklıysa, $t = g(0) / (g(0) - g(1))$ değeri 0 ile 1 arasındadır ve $g(t) = 0$ verir. Demek ki doğru parçası $\ell$'yi keser.
:::

::: hint exr:line-perp-bisector
$PA = PB$ demek $\lVert \mathbf{r} - \mathbf{a} \rVert^2 = \lVert \mathbf{r} - \mathbf{b} \rVert^2$ demektir. İki tarafı da iç çarpımın kurallarıyla açın.
:::

::: solution exr:line-perp-bisector
Açınca $\mathbf{r} \cdot \mathbf{r} - 2\mathbf{a} \cdot \mathbf{r} + \mathbf{a} \cdot \mathbf{a} = \mathbf{r} \cdot \mathbf{r} - 2\mathbf{b} \cdot \mathbf{r} + \mathbf{b} \cdot \mathbf{b}$ olur; bu da $2(\mathbf{b} - \mathbf{a}) \cdot \mathbf{r} = \lVert \mathbf{b} \rVert^2 - \lVert \mathbf{a} \rVert^2$ demektir. $\mathbf{b} - \mathbf{a} \ne \mathbf{0}$ olduğundan @prop:line-normal-equation bunun normali $\mathbf{b} - \mathbf{a}$ olan bir doğru olduğunu söyler, yani doğru $AB$'ye diktir. $(\mathbf{b} - \mathbf{a}) \cdot (\mathbf{a} + \mathbf{b}) = \lVert \mathbf{b} \rVert^2 - \lVert \mathbf{a} \rVert^2$ olduğundan orta nokta $\tfrac{1}{2}(\mathbf{a} + \mathbf{b})$ denklemi sağlar. $A = (1, 2)$ ve $B = (5, 4)$ için: $2(4x + 2y) = 41 - 5$, yani $2x + y = 9$. $(3, 3)$ orta noktası bu doğru üzerindedir.
:::

::: hint exr:bisectors-meet
$AB$ ve $BC$ kenarları için @exr:line-perp-bisector alıştırmasındaki denklemleri kullanın. Bu iki doğru paralel değildir, bu yüzden bir $M$ noktasında kesişir. İki denklemi toplayın ve toplamı $CA$ kenarının denklemiyle karşılaştırın.
:::
