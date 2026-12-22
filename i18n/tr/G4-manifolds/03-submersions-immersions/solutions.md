---
title: Çözümler
source: content/G4-manifolds/03-submersions-immersions/solutions.md
source_hash: "bb3a8b3e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sie-rank
1. Jacobi matrisi $\operatorname{diag}(2x, 1)$'dir. Rankı $x \ne 0$ olan yerlerde $2$, $x = 0$ doğrusu üzerinde $1$'dir. Böylece $F$'nin batırma olduğu noktaların kümesi $\{ x \ne 0 \}$ açık kümesidir.
2. Hız $(-\sin t, \cos t, 1)$ hiçbir zaman sıfır olmaz, bu yüzden helis bir daldırmadır. $x^2 + y^2$ fonksiyonunun diferansiyelinin matrisi $(2x, 2y, 0)$'dır ve bu matris $z$ ekseni üzerinde sıfırdır. Bu nedenle dönüşüm bir batırma değildir, ama $z$ ekseninin tümleyeni üzerinde bir batırmadır.
3. Bir daldırma, boyutu $3$ olan bir uzaydan boyutu $2$ olan bir uzaya giden birebir bir doğrusal dönüşüm $T_pS^3 \to \mathbb{R}^2$ ister. Böyle bir dönüşüm yoktur.
:::

::: answer chk:sie-rank-theorem
1. $\varphi^{-1}(u, v) = (u - v^2, v)$ ve $F \circ \varphi^{-1}(u, v) = u - v^2 + v^2 = u$.
2. Burada $Q(x, y) = x + y$ ve $\varphi(x, y) = (x + y, y)$. O zaman $F \circ \varphi^{-1}(u, y) = (u, u^2)$, dolayısıyla $\tilde{R}(u, y) = u^2$ ve $S(u) = u^2$.
3. $x^3$ fonksiyonunun rankı $0$'da $0$, başka yerlerde $1$'dir, bu yüzden $0$ yakınında sabit değildir. $r = 0$ olan biçim, $F$'yi $0$ yakınında sabit yapardı. $r = 1$ olan biçim, $F = \psi^{-1} \circ \varphi$ dönüşümünü $F'(0) \ne 0$ olan bir yerel difeomorfizma yapardı. İkisi de yanlıştır.
:::

::: answer chk:sie-embeddings
1. Hayır. Dönüşüm $t = 0$'da pürüzsüz değildir, çünkü $|t|$ orada türevlenebilir değildir.
2. Bu birebir bir daldırmadır ve görüntü üzerindeki tersi, $(1, 0)$ çıkarılmış çember üzerinde sürekli olan, $(0, 2\pi)$ içindeki açıdır. Dolayısıyla bir pürüzsüz gömmedir. Has değildir: kompakt çemberin ters görüntüsü $(0, 2\pi)$'dir ve bu kompakt değildir.
3. O zaman $\gamma(t + 2) = \gamma(t)$ olur, bu yüzden $\gamma$ birebir değildir. Görüntüsü kapalı bir eğridir; $\mathbb{R}/2\mathbb{Z}$ çemberinin $[t] \mapsto \gamma(t)$ gömmesinin görüntüsüdür ve yoğun değildir.
:::

::: answer chk:sie-submanifolds
1. $\mathbb{R}^2$'nin birim haritası her noktada boyutu $1$ olan bir dilim haritasıdır, çünkü ekseni $\mathbb{R} \times 0$'a gönderir. Onun $\hat\varphi$ haritası $(x, 0) \mapsto x$'tir.
2. Hayır. $\mathbb{R}^2$ içinde açık değildir ve ayrık da değildir, bu yüzden boyutu $1$ olurdu. @prop:sie-tangent-subspace gereğince yarı doğru içinde $\gamma(0) = (0, 0)$ ve $\gamma'(0) \ne 0$ olan, $\gamma(t) = (\gamma_1(t), 0)$ biçiminde pürüzsüz bir eğri bulunurdu. Ama $\gamma_1 \ge 0$ ve $\gamma_1(0) = 0$ olduğundan $\gamma_1$'in $0$'da bir minimumu vardır ve $\gamma_1'(0) = 0$ olur.
3. $t \mapsto (t, t^2)$ eğrisi $S$ içindedir ve $t = 1$'de hızı $(1, 2)$'dir. Böylece $T_{(1,1)}S$, $(a, 2a)$ vektörlerinin doğrusudur.
:::

::: answer chk:sie-level-sets
1. Diferansiyelin matrisi $(2x, -2y)$'dir ve yalnızca orijinde sıfır olur. $f(\mathbf{0}) = 0$ olduğundan $0$ değeri kritiktir, regüler değildir. $f^{-1}(1)$ seviye kümesi orijini içermez, bu yüzden $1$ bir regüler değerdir.
2. $\dim O(4) = 4 \cdot 3/2 = 6$ ve $\dim SL(3, \mathbb{R}) = 9 - 1 = 8$.
3. $f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2$ için $df_{\mathbf{p}}(\mathbf{v}) = 2\,\mathbf{p} \cdot \mathbf{v}$. Çekirdeği $\mathbf{p}^\perp$'dir.
:::

::: answer chk:sie-submersions
1. $H(1/\sqrt{2}, i/\sqrt{2}) = \big( 2 \cdot \tfrac{1}{\sqrt{2}} \cdot \tfrac{-i}{\sqrt{2}}, \ \tfrac12 - \tfrac12 \big) = (-i, 0)$, yani $S^2$'nin $(0, -1, 0)$ noktası.
2. Hayır. $(x, y) \in S^1$ noktasında teğet doğruyu $(-y, x)$ gerer ve diferansiyel onu $-y$'ye gönderir. Bu, $(\pm 1, 0)$ noktalarında sıfırdır; bunlar kritik noktalardır.
3. @prop:sie-open-map gereğince görüntü hem açık hem kompakt, dolayısıyla kapalı olurdu. $S^1 \times \mathbb{R}$ bağlantılı olduğundan görüntü onun tamamı olurdu. Ama $S^1 \times \mathbb{R}$ kompakt değildir.
:::

::: answer chk:sie-immersed
1. Yalnızca orijinde. $E \setminus \{(0, 0)\}$ kümesi iki yapıda da açıktır ve gömülü bir altmanifolddur (@exr:sie-eight-not-submanifold). @thm:sie-slice-chart içindeki teklik gereğince iki yapı da onun üzerinde aynı yapıyı ve aynı teğet doğruları verir.
2. Evet. Kısıtlanmış topoloji ve yapıyla, içerme dönüşümü bir açık alt kümenin içermesinin, yani bir yerel difeomorfizmanın, ve $S$'nin içermesinin bileşkesidir. İkisi de daldırmadır.
3. Evet. $E_\beta$ içine bir dönüşüm olarak $\beta$ ile $t \mapsto t/2$'nin bileşkesidir ve $\beta$, $(-\pi, \pi)$ aralığının $E_\beta$ üzerine bir difeomorfizmasıdır.
:::

::: answer chk:sie-link-g3
1. $f = x^2 + y^2 + z^2$ için $f^{-1}(4)$'tür. $(0, 0, 2)$ noktasında gradyan $(0, 0, 4)$'tür, bu yüzden teğet düzlem $(a, b, 0)$ vektörlerinin kümesidir.
2. $(x, y, z) \mapsto (x, y, z - x^2 + y^2)$ dönüşümü, yüzeyi $z = 0$ düzlemi üzerine gönderen, $\mathbb{R}^3$'ün bir difeomorfizmasıdır.
:::

## Alıştırmalar

::: solution exr:sie-rank-square
Gerçek koordinatlarda $F(x, y) = (x^2 - y^2, 2xy)$ olur; Jacobi matrisi ve determinantı şunlardır:
$$ \begin{pmatrix} 2x & -2y \\ 2y & 2x \end{pmatrix} , \qquad \det = 4(x^2 + y^2) . $$
Rank, $z \ne 0$ için $2$ ve $z = 0$'da $0$'dır. Ters fonksiyon teoremi gereğince $F$, $\mathbb{C} \setminus \{0\}$ üzerinde bir yerel difeomorfizmadır. Tek kritik nokta $0$'dır, dolayısıyla tek kritik değer $F(0) = 0$'dır. Her $w \ne 0$ değerinin $\pm\sqrt{w}$ olmak üzere iki karekökü vardır, bu yüzden $F^{-1}(w)$ iki noktalıdır, $F^{-1}(0) = \{0\}$ ise tek noktalıdır.
:::

::: solution exr:sie-torus-critical
$c = 0$ için $(2 + \cos v)\sin u = 0$ denklemi, $2 + \cos v \ge 1$ olduğundan $\sin u = 0$ demektir. Yani $u = 0$ ya da $u = \pi$ olur ve $h^{-1}(0)$, $v \mapsto X(0, v)$ ile $v \mapsto X(\pi, v)$ olmak üzere iki çemberin birleşimidir.

$c = 2$ için $\sin u = 2/(2 + \cos v)$ gerekir ve bu değer yalnızca $\cos v \ge 0$ iken en çok $1$'dir. $|v| < \pi/2$ için $u \in (0, \pi/2)$ olmak üzere $u$ ve $\pi - u$ biçiminde iki çözüm vardır ve bunlar $v = \pm\pi/2$ iken $u = \pi/2$'de buluşur. Böylece çözümler, maksimumun $(\pi/2, 0)$ noktası çevresinde tek bir kapalı eğri oluşturur ve $h^{-1}(2)$ bir çemberdir.

$c \ne \pm 1, \pm 3$ değerleri regülerdir, bu yüzden seviye kümeleri gömülüdür. $c = \pm 3$ için seviye kümesi tek bir noktadır ve boyutu $0$ olan gömülü bir altmanifolddur. $c = 1$ için $u = \pi/2 + a$ ve $v = \pi + b$ yazın. O zaman $\hat{h} = (2 - \cos b)\cos a = 1 + b^2/2 - a^2/2 + O(4)$ olur. Dolayısıyla kritik nokta yakınında seviye kümesi, eğimleri $\pm 1$ olan ve kesişen iki eğridir ve @exr:sie-eight-not-submanifold alıştırmasındaki gibi orada gömülü bir altmanifold değildir. $-1$ değeri, $u \mapsto -u$ simetrisi gereğince aynıdır. Cevap $c = \pm 1$'dir.
:::

::: solution exr:sie-sl2
$ad - bc$ fonksiyonunun gradyanı $(d, -c, -b, a)$'dır. Yalnızca sıfır matriste sıfır olur ve sıfır matris $SL(2, \mathbb{R})$ içinde değildir. Dolayısıyla $1$ bir regüler değerdir ve $SL(2, \mathbb{R})$, boyutu $3$ olan kapalı, gömülü bir altmanifolddur. $I$ noktasında gradyan $(1, 0, 0, 1)$'dir ve teğet uzay $\{ a + d = 0 \}$, yani izi $0$ olan matrislerdir. $A = \operatorname{diag}(2, 1/2)$ noktasında gradyan $(1/2, 0, 0, 2)$'dir ve teğet uzay, $\alpha/2 + 2\delta = 0$ olan $\begin{pmatrix} \alpha & \beta \\ \gamma & \delta \end{pmatrix}$ matrisleri kümesidir. Bu küme $\{ AB : \operatorname{tr} B = 0 \}$'dir. $\operatorname{diag}(t, 1/t)$ matrisleri her $t > 0$ için $SL(2, \mathbb{R})$ içindedir, bu yüzden küme sınırlı değildir ve kompakt değildir.
:::

::: solution exr:sie-curve-immersion
$c'(t) = (3t^2 - 1, 2t)$ hızı yalnızca $t = 0$ ve $3t^2 = 1$ ise sıfır olur ve bu imkânsızdır. Dolayısıyla $c$ her aralıkta bir daldırmadır. $s \ne t$ için $c(s) = c(t)$ ise $s^2 = t^2$ olduğundan $s = -t$ olur ve $t^3 - t = -(t^3 - t)$ ifadesi $t^3 = t$ verir, yani $\{s, t\} = \{1, -1\}$. Tek çift nokta $c(1) = c(-1) = (0, 1)$'dir.

- $\mathbb{R}$ üzerinde $c$, birebir olmayan bir daldırmadır.
- $(-1, \infty)$ üzerinde $c$, birebir bir daldırmadır. $t \to -1$ iken $c(t)$ noktası $c(1)$'e yakınsar, bu yüzden @prop:sie-figure-eight içindeki gibi $(1/2, 3/2)$ aralığının görüntüsü, görüntü içinde açık değildir ve $c$ bir gömme değildir.
- $(-1, 1)$ üzerinde $c$ bir pürüzsüz gömmedir. $[-1, 1]/(-1 \sim 1)$ çemberinin, kompakt görüntüsü üzerine bir homeomorfizma olan sürekli ve birebir bir dönüşümüne genişler ve $c$, bunun bir noktası çıkarılmış çembere kısıtlamasıdır.

$(t^3, t^2)$ dönüşümü birebir ve görüntüsü üzerine bir homeomorfizmadır; tersi $(x, y) \mapsto x^{1/3}$'tür. Hızı $(3t^2, 2t)$, $0$'da sıfırdır, bu yüzden daldırma değildir ve pürüzsüz gömme de değildir.
:::

::: solution exr:sie-eight-not-submanifold
$E$'nin boyutu $k$ olan bir gömülü altmanifold olduğunu varsayın. Ayrık değildir, bu yüzden $k \ge 1$. $\beta$ ve $\tilde\beta$ eğrileri $\mathbb{R}^2$ içine pürüzsüzdür, değerleri $E$ içindedir ve $t = 0$'da orijinden $(2, 1)$ ve $(2, -1)$ hızlarıyla geçer. @prop:sie-tangent-subspace gereğince ikisi de $T_{(0,0)}E$ içindedir, bu yüzden $k = 2$. O zaman $E$, $\mathbb{R}^2$ içinde açık olurdu. Ama $\sin^2 2t = 4\sin^2 t \cos^2 t$ olduğundan $E$'nin her noktası $x^2 = 4y^2(1 - y^2)$ denklemini sağlar ve sıfırdan farklı bir polinom açık bir diskin tamamında sıfır olamaz. Dolayısıyla $E$ gömülü bir altmanifold değildir.

$E \setminus \{(0, 0)\}$ kümesi $(-\pi, 0) \cup (0, \pi)$'nin görüntüsüdür ve iki parça onun $\{ y < 0 \}$ ve $\{ y > 0 \}$ açık kümeleridir. $(0, \pi)$ üzerinde $\beta$, $[0, \pi]/(0 \sim \pi)$ çemberinin, kompakt görüntüsü üzerine bir homeomorfizma olan sürekli ve birebir bir dönüşümüne genişler. Dolayısıyla $\beta$, $(0, \pi)$'nin orijini çıkarılmış ilmek üzerine bir homeomorfizmasıdır. Aynısı $(-\pi, 0)$ için de geçerlidir. Böylece $\beta$'nın $(-\pi, 0) \cup (0, \pi)$'ye kısıtlaması bir pürüzsüz gömmedir ve görüntüsü $E \setminus \{(0, 0)\}$, boyutu $1$ olan gömülü bir altmanifolddur.
:::

::: solution exr:sie-tangent-on
$dF_A(B) = B^{\mathsf{T}} A + A^{\mathsf{T}} B$ dönüşümünün çekirdeği için $B = AC$ yazın; burada $C = A^{\mathsf{T}} B$. O zaman $B^{\mathsf{T}} A = C^{\mathsf{T}} A^{\mathsf{T}} A = C^{\mathsf{T}}$ ve $A^{\mathsf{T}} B = C$, dolayısıyla $dF_A(B) = C^{\mathsf{T}} + C$ olur ve bu, ancak ve ancak $C$ çarpık simetrik ise sıfırdır.

Eğrilerle: soldan çarpma $L_A(X) = AX$, $M(n, \mathbb{R})$'nin $O(n)$'yi kendi üzerine gönderen bir doğrusal izomorfizmasıdır. $O(n)$ içinde $I$'dan geçen ve $\gamma'(0) = C$ olan bir $\gamma$ eğrisi, $A$'dan geçen ve hızı $AC$ olan $A\gamma$ eğrisini verir ve $A$'dan geçen her eğri, $I$'dan geçen $A^{-1}\gamma$ eğrisinden elde edilir. @prop:sie-tangent-subspace gereğince hızlar $T_A O(n) = A \, T_I O(n)$ eşitliğini verir.

$A = \operatorname{diag}(1, -1)$ ve $C = \begin{pmatrix} 0 & -s \\ s & 0 \end{pmatrix}$ için $AC = \begin{pmatrix} 0 & -s \\ -s & 0 \end{pmatrix}$. Yani $T_A O(2)$, köşegeni sıfır olan simetrik matrislerin doğrusudur.
:::

::: solution exr:sie-graph-saddle
$\varphi(x, y, z) = (x, y, z - xy)$ dönüşümü, tersi $\varphi^{-1}(u_1, u_2, u_3) = (u_1, u_2, u_3 + u_1 u_2)$ olan bir $\mathbb{R}^3$ difeomorfizmasıdır ve $S$'yi $u_3 = 0$ düzlemi üzerine gönderir. $F = z - xy$ fonksiyonunun gradyanı $(-y, -x, 1)$'dir ve hiçbir zaman sıfır olmaz, bu yüzden $0$ bir regüler değerdir ve $S = F^{-1}(0)$.

$(u_1, u_2) = (1, 2)$ olan $p = (1, 2, 2)$ noktasında $\varphi$'nin koordinat vektörleri $D\varphi^{-1}$'in sütunlarıdır: $\partial/\partial u_1 = (1, 0, u_2) = (1, 0, 2)$ ve $\partial/\partial u_2 = (0, 1, u_1) = (0, 1, 1)$. @eq:sie-kernel gereğince teğet düzlem, $\nabla F(p) = (-2, -1, 1)$ vektörünün çekirdeği, yani $-2a - b + c = 0$ düzlemidir. İki vektör de bu denklemi sağlar, dolayısıyla iki betimleme uyuşur.
:::

::: solution exr:sie-cone
1. $\mathbb{R}^3 \setminus \{\mathbf{0}\}$ açık kümesinde $g = x^2 + y^2 - z^2$ fonksiyonunun kritik noktası yoktur, bu yüzden $C \setminus \{\mathbf{0}\} = g^{-1}(0) \cap (\mathbb{R}^3 \setminus \{\mathbf{0}\})$ bu açık kümenin gömülü bir altmanifoldudur ve açık kümenin dilim haritaları $\mathbb{R}^3$'ün dilim haritalarıdır.
2. İzdüşüm süreklidir ve sürekli tersi $(x, y) \mapsto (x, y, \sqrt{x^2 + y^2})$'dir.
3. $C_+$'nın gömülü bir altmanifold olduğunu varsayın. $C_+ \setminus \{\mathbf{0}\}$, 1. maddedeki yüzeyin açık bir alt kümesi olduğundan boyutu $2$'dir. $P = T_{\mathbf{0}} C_+$ olsun ve $P$'nin $p$ izdüşümünün birebir olduğu bir koordinat düzlemi seçin. O zaman $d(p \circ \iota)_{\mathbf{0}}$ bir izomorfizmadır. Ters fonksiyon teoremi gereğince $p$, $C_+$ içinde $\mathbf{0}$'ın bir komşuluğunu düzlemin açık bir kümesi üzerine difeomorf olarak gönderir ve $C_+$, $\mathbf{0}$ yakınında bu küme üzerinde pürüzsüz bir fonksiyonun grafiğidir. $(x, y)$-düzlemi üzerinde fonksiyon $\sqrt{x^2 + y^2}$'dir ve $\mathbf{0}$'da türevlenebilir değildir. $(x, z)$-düzlemi üzerinde bu imkânsızdır, çünkü $C_+$'nın $(0, t, t)$ ve $(0, -t, t)$ noktaları aynı $(0, t)$ noktasının üzerindedir. $(y, z)$-düzlemi için de durum aynıdır. Dolayısıyla $C_+$ gömülü bir altmanifold değildir.
:::

::: solution exr:sie-hopf-fibre
$H(1/\sqrt{2}, 1/\sqrt{2}) = (2 \cdot \tfrac12, \tfrac12 - \tfrac12) = (1, 0)$, yani $(1, 0, 0)$ noktası. @prop:sie-hopf-map gereğince lif $e^{it}(1, 1)/\sqrt{2}$'dir, yani $\mathbb{R}^4$'ün $(\cos t, \sin t, \cos t, \sin t)/\sqrt{2}$ noktaları. Stereografik görüntüsü şu eğridir:
$$ t \mapsto \frac{(\cos t, \sin t, \cos t)}{\sqrt{2} - \sin t} , $$
Bu eğride $x_1 = x_3$ olur. $x_3$-eksenini yalnızca $\cos t = \sin t = 0$ ise keser ve bu imkânsızdır.
:::

::: solution exr:sie-rank-normal-form
Jacobi matrisi $\begin{pmatrix} 1 & 1 \\ 2(x + y) & 2(x + y) \end{pmatrix}$'dir. Satırları orantılıdır ve birincisi sıfır değildir, bu yüzden rank her yerde $1$'dir. İspatın 2. adımı $Q(x, y) = x + y$ ve $\varphi(x, y) = (x + y, y)$ kullanır; bu, $\varphi^{-1}(u, v) = (u - v, v)$ olan bir doğrusal izomorfizmadır. O zaman $F \circ \varphi^{-1}(u, v) = (u, u^2)$, dolayısıyla $S(u) = u^2$. 4. adım, tersi $(a, b) \mapsto (a, b + a^2)$ olan bir $\mathbb{R}^2$ difeomorfizması $\psi(a, b) = (a, b - a^2)$ kullanır. O zaman $\psi \circ F \circ \varphi^{-1}(u, v) = (u, 0)$. $F$'nin görüntüsü $b = a^2$ parabolüdür ve $(a, a^2)$ üzerindeki seviye kümesi $x + y = a$ doğrusudur.
:::

::: solution exr:sie-level-set-chart
$\{ z > 0 \}$ üzerinde $u = x$, $v = y$, $s = x^2 + y^2 + z^2 - 1$ denklemlerinin, $1 + s - u^2 - v^2 > 0$ olduğunda tek çözümü $z = \sqrt{1 + s - u^2 - v^2}$'dir. Dolayısıyla $\varphi$, yarı uzaydan $\{ 1 + s > u^2 + v^2 \}$ açık kümesine birebir örten bir dönüşümdür ve pürüzsüz tersi şudur:
$$ \varphi^{-1}(u, v, s) = \big( u, v, \sqrt{1 + s - u^2 - v^2} \big) . $$
Bir nokta ancak ve ancak $s = 0$ ise $S^2$ içindedir, bu yüzden $\varphi$, dilim koordinatı sonda olan bir dilim haritasıdır. Onun $\hat\varphi(x, y, z) = (x, y)$ haritası, üst yarım kürenin diske izdüşümüdür. $z = \sqrt{1 - x^2 - y^2}$ için @prop:sie-graph içindeki grafik haritası, açık diskin üzerindeki silindirde tanımlı $(x, y, z - \sqrt{1 - x^2 - y^2})$ olan farklı bir dilim haritasıdır, ama aynı $\hat\varphi$ haritasını verir.
:::

::: solution exr:sie-dense-not-embedded
$(U, \varphi)$ bir dilim haritası ise $U \cap S = \varphi^{-1}\big( \varphi(U) \cap (\mathbb{R}^k \times 0) \big)$ kümesi $U$ içinde kapalıdır. Yani gömülü bir altmanifold yerel kapalıdır.

$S$ yerel kapalı ve yoğun olsun, $p \in S$ ve $U$ yukarıdaki gibi olsun. $U$ açık ve $S$ yoğun olduğundan $U \cap S$, $U$ içinde yoğundur. Aynı zamanda $U$ içinde kapalıdır, bu yüzden $U \cap S = U$ ve $U \subseteq S$. Dolayısıyla $S$ açıktır.

$c \in \mathbb{R}$ için $\gamma_c(t) = (e^{2\pi i t}, e^{2\pi i (\alpha t + c)})$ olsun. $\gamma_c(t) = \gamma(s)$ ise $t - s \in \mathbb{Z}$ ve $\alpha(t - s) + c \in \mathbb{Z}$, yani $c \in \mathbb{Z} + \alpha\mathbb{Z}$. Bu küme sayılabilirdir, bu yüzden $c$'yi onun dışında seçebiliriz. O zaman $\gamma_c(\mathbb{R})$, $T^2 \setminus L$ içindedir ve $L$'nin ikinci çarpan üzerinde $e^{2\pi i c}$ kadar dönmesiyle elde edilen görüntü olduğundan yoğundur. $L$ gömülü olsaydı açık ve boş olmayan olurdu ve yoğun $\gamma_c(\mathbb{R})$ kümesiyle kesişirdi, bu imkânsızdır.
:::

::: solution exr:sie-hopf-cpn
$\{ z_j \ne 0 \}$ üzerindeki haritada $\pi$'nin bileşenleri $k \ne j$ için $z_k/z_j$'dir ve bunlar $\mathbb{C}^{n+1}$'in $z_j \ne 0$ açık kümesinde pürüzsüzdür. Her doğru birim vektörler içerir, bu yüzden $\pi$ örtendir. İki birim vektör ancak ve ancak $|\lambda| = 1$ olmak üzere $w = \lambda z$ ise aynı doğruyu gerer ve bu, lifleri verir.

$z \in S^{2n+1}$ ve $z_j \ne 0$ olsun; $(c_k)_{k \ne j}$, $\mathbb{C}^n$ içinde herhangi bir hedef vektör olsun. $v_j = 0$ ve $v_k = c_k z_j$ alın. $z_k/z_j$ fonksiyonunun $v$ boyunca türevi $(v_k z_j - z_k v_j)/z_j^2 = c_k$'dir. $z_k/z_j$ fonksiyonları $z$ radyal yönü boyunca sabittir, bu yüzden aynısı, $z$'ye ortogonal ve dolayısıyla $S^{2n+1}$'e teğet olan $v' = v - \operatorname{Re}\langle v, z \rangle z$ için de geçerlidir. Böylece $d\pi_z$ örtendir ve $\pi$ bir batırmadır.

$n = 1$ için, $(z_1, z_2)$ koordinatlarıyla, $\{ z_2 \ne 0 \}$ üzerindeki harita $[z] \mapsto z_1/z_2$'dir. @eq:sie-hopf-chart gereğince $H = \Phi \circ \pi$ olur; burada $\Phi \colon \mathbb{C}P^1 \to S^2$, $\Phi([z]) = \varphi_N^{-1}(z_1/z_2)$ ve $\Phi([1 : 0]) = N$ olan bir difeomorfizmadır.
:::

::: solution exr:sie-compact-no-submersion
Her $dF_p$, aynı boyutlu uzaylar arasında birebir bir doğrusal dönüşümdür, bu yüzden bir izomorfizmadır ve $F$ hem bir batırma hem bir yerel difeomorfizmadır. @prop:sie-open-map gereğince $F$ örtendir ve $N$ kompakttır. Her noktanın, $F$'nin birebir olduğu bir komşuluğu vardır, bu yüzden her lif ayrıktır. Lif aynı zamanda kompakt $M$ içinde kapalıdır, dolayısıyla kompakt ve sonludur. $\mathbb{R}^2$ düzlemi ve $S^1 \times \mathbb{R}$ silindiri bağlantılıdır ve kompakt değildir, bu yüzden $S^2$ ya da $T^2$'den böyle bir dönüşüm almazlar.
:::

::: solution exr:sie-hopf
Stereografik görüntünün üçüncü koordinatı için $X_3 = x_3/(1 - x_4)$ yazın.

1. Güney kutbu üzerindeki lif $(0, e^{it})$, yani $(0, 0, \cos t, \sin t)$ noktalarıdır ve görüntüleri $(0, 0, \cos t/(1 - \sin t))$'dir. Görüntü $X_3 = 0$ düzlemini yalnızca $t = -\pi/2$'de, $D$ içinde bulunan orijinde keser. $t = \pi/2$ noktası izdüşümün kutbudur.
2. $r = \sqrt{1 + |a|^2}$ ve $a \ne 0$ olsun. Lif üzerinde $x_3 = \cos t/r$ ve $x_4 = \sin t/r$'dir, bu yüzden ancak ve ancak $\cos t = 0$ ise $X_3 = 0$ olur. $t = \pi/2$'de $z_1 = ia/r$ noktası, eksenden $(|a|/r)/(1 - 1/r) = |a|/(r - 1)$ uzaklıkta bir noktaya izdüşer. $r < 1 + |a|$ olduğundan bu uzaklık $1$'den büyüktür. $t = -\pi/2$'de uzaklık $|a|/(r + 1) < 1$'dir. Yani iki noktadan tam olarak biri $D$ içindedir.
3. $t = -\pi/2$'de $dx_3/dt = -\sin t/r = 1/r$ ve $x_3 = 0$'dır, bu yüzden $dX_3/dt = (1/r)/(1 + 1/r) \ne 0$. Lif düzlemi, dolayısıyla $D$ diskini, tek bir noktada transversal olarak keser ve düzlemle diğer kesişimi kapalı diskin dışındadır. Böylece $D$ ile kesişimlerin işaretli sayısı $\pm 1$'dir ve bağlanma sayısı $\pm 1$'dir. 1. madde gereğince güney kutbu üzerindeki lif için de aynısı geçerlidir.
:::

::: solution exr:sie-whitney
1. Jacobi matrisinin sütunları $(2x, y, 0)$ ve $(0, x, 1)$'dir. İkinci sütun sıfır değildir. Birincisi onun bir $\lambda$ katı olsaydı, üçüncü bileşenler $\lambda = 0$ verirdi, yani $x = y = 0$. Dolayısıyla $W$, orijin dışında bir daldırmadır.
2. $X = x^2 \ge 0$ ve $Y^2 = x^2 y^2 = XZ^2$. Tersine, $Y^2 = XZ^2$ ve $X \ge 0$ olsun. $Z \ne 0$ ise $W(Y/Z, Z) = (Y^2/Z^2, Y, Z) = (X, Y, Z)$. $Z = 0$ ise $Y = 0$ ve $W(\sqrt{X}, 0) = (X, 0, 0)$.
3. $W(x, y) = W(x', y')$ eşitliği $y = y'$, $x^2 = x'^2$ ve $xy = x'y$ verir. $x' = -x \ne 0$ ise $xy = 0$, yani $y = 0$. Böylece çift noktalar, $X > 0$ yarı ekseni üzerindeki $W(x, 0) = W(-x, 0) = (x^2, 0, 0)$ noktalarıdır.
4. Bir taslak. $W$'nin çift noktaları, orijinin görüntüsünde biten bir eğri oluşturur. İki yaprağın transversal olarak kesiştiği bir çift nokta yakınında, bir dönüşümün çift noktaları, iki yerel parametrizasyonun farkına uygulanan @thm:sie-regular-level-set gereğince ucu olmayan bir eğri oluşturur. Whitney, küçük bir değişiklikten sonra çift noktalar eğrisinin orijin yakınında hâlâ bir ucu olduğunu gösterdi. Böyle bir uçta dönüşüm, transversal kesişimli bir daldırma olamaz, bu yüzden tekil nokta ortadan kaldırılamaz.
:::

::: solution exr:sie-compute
1. `RankAt`, $1000$ noktanın her birinde $2$ döndürür. Elle hesaplarsak $X_u = (2 + \cos v)(-\sin u, 0, \cos u)$ ve $X_v = (-\sin v \cos u, \cos v, -\sin v \sin u)$. Bunlar ortogonaldir ve uzunlukları $2 + \cos v$ ile $1$'dir. Böylece $dX^{\mathsf{T}} dX = \operatorname{diag}\big( (2 + \cos v)^2, 1 \big)$ ve tekil değerler $2 + \cos v$ ile $1$'dir. `SingularValues` bunu $10^{-10}$ duyarlıkla doğrular ve en küçük tekil değer hiçbir zaman $1$'in altına inmez.
2. $n = 20$ ve $n = 200$ ile program $(\pm\pi/2, 0)$ ve $(\pm\pi/2, -\pi)$ olmak üzere dört nokta bulur. $n = 50$ ile $(\pm\pi/2, 0)$ iki noktasını ikişer kez listeler. Bu ızgarada $\pi/2$, $u$'nun iki ızgara değerinin tam ortasındadır, gradyan ikisinde de aynı uzunluktadır ve ikisi de yerel minimum testini geçer. Newton yöntemi ikisini de aynı noktaya götürür. Genel amaçlı bir program, bir toleranstan daha yakın olan noktaları birleştirir.
3. Gradyan $\big( (2 + \cos v)\cos u - 0.3\sin u, \ -\sin v \sin u \big)$'dur. $\sin u = 0$ ise birinci bileşen $\pm(2 + \cos v) \ne 0$'dır. Dolayısıyla $\sin v = 0$. $v = 0$ için $\tan u = 10$, $v = \pi$ için $\tan u = 10/3$. Dört kritik nokta vardır: yaklaşık $(1.4711, 0)$, $(-1.6705, 0)$, $(1.2793, \pi)$ ve $(-1.8623, \pi)$; kritik değerler $\pm\sqrt{9.09} \approx \pm 3.01496$ ve $\pm\sqrt{1.09} \approx \pm 1.04403$'tür. `Critical` aynı dört noktayı, $\pi$ yerine $-\pi$ ile bulur.
:::

::: solution exr:sie-lean
Mathlib'deki `contMDiff_coe_sphere` lemması, birim kürenin içerme dönüşümünün pürüzsüz olduğunu söyler.

```lean
open Metric Module in
open scoped Manifold ContDiff in
example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] {n : ℕ}
    [Fact (finrank ℝ E = n + 1)] :
    ContMDiff (𝓡 n) 𝓘(ℝ, E) ∞ ((↑) : sphere (0 : E) 1 → E) := by
  exact contMDiff_coe_sphere
```

Mathlib, küreye pürüzsüz yapısını Bölüm 1'deki gibi stereografik haritalarla verir. İçerme dönüşümünün bir daldırma olması, yani kürenin gömülü bir altmanifold olması, $\lVert \mathbf{x} \rVert^2$ için @thm:sie-regular-level-set içinde söylenen sonuçtur.
:::
