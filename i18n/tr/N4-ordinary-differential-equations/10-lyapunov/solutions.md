---
title: Çözümler
source: content/N4-ordinary-differential-equations/10-lyapunov/solutions.md
source_hash: "8af61910"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lyap-stability
1. $x' = 0$ denkleminin her çözümü sabittir, bu yüzden her $t$ için $|x(t) - 0| = |\xi|$ olur ve $\delta = \varepsilon$ işe yarar. Demek ki $0$ kararlıdır. Asimptotik kararlı değildir, çünkü $\xi \ne 0$ olan hiçbir çözüm $0$'a yakınsamaz.
2. Çözüm $x(t) = \xi / (1 - t\xi)$ olur. $\xi > 0$ için, $\xi$ ne kadar küçük olursa olsun, $t \to 1/\xi$ iken çözüm sonsuza ıraksar. Bu yüzden $\varepsilon = 1$ için hiçbir $\delta$ işe yaramaz ve $0$ kararsızdır. $\xi < 0$ için çözüm her $t \ge 0$ için vardır ve $|x(t)| = |\xi| / (1 + t|\xi|) \to 0$.
3. Çözüm $(\xi_1 e^{at}, \xi_2 e^{-t})$ olur. $a \le 0$ için kararlıdır, $a < 0$ için asimptotik kararlıdır. $a = 0$ için $(\xi_1, 0)$ noktaları denge noktalarıdır, bu yüzden orijin onları çekmez.
:::

::: answer chk:lyap-functions
1. $\dot V = 2x \cdot (-x^3) = -2x^4 \le 0$ ve $V$, $0$ dışında pozitiftir. Demek ki $V$, $\mathbb{R}$ üzerinde bir Lyapunov fonksiyonudur ve $0$ kararlıdır.
2. $\dot V = 2 x_1 x_2 + 2 x_2 (-x_1) = 0$, bu yüzden $V$ bir Lyapunov fonksiyonudur ve $\mathbf{0}$ kararlıdır. Asimptotik kararlı değildir: $V$ her çözüm boyunca sabittir, bu yüzden $V(\boldsymbol{\xi}) > 0$ olan bir çözüm kendi çemberinde kalır.
3. $\dot V = 2 x_1 (-x_1 + x_2) - 2a x_2^2 = -2 (x_1^2 - x_1 x_2 + a x_2^2)$. $x_1^2 - x_1 x_2 + a x_2^2$ formu, $1 - 4a \le 0$ olduğunda negatif olmaz. Demek ki her $a \ge \frac14$ işe yarar, örneğin $a = 1$.
:::

::: answer chk:lyap-asymptotic
1. $\dot V = -2 x_1^2 - 2 x_2^2 + 2 x_1 x_2^2$. $(2, 3)$ noktasında değeri $-8 - 18 + 36 = 10 > 0$ olur, bu yüzden $V$, $\mathbb{R}^2$ üzerinde kesin değildir. $x_1 = r\cos\theta$ ve $x_2 = r\sin\theta$ ile $x_1 x_2^2 \le r^3 \cdot \frac{2}{3\sqrt3}$ olur; $\frac{2}{3\sqrt3}$, $\cos\theta \sin^2\theta$ ifadesinin en büyük değeridir. Demek ki $0 < r^2 < \frac{27}{4}$ için $\dot V < 0$.
2. Denge noktaları $0$ ve $\pm 1$'dir. Faz doğrusuna göre $(-1, 1)$ içindeki çözümler $0$'a yakınsar, $|\xi| > 1$ olan çözümler $0$'dan uzaklaşır. Demek ki çekim havzası $(-1, 1)$'dir.
3. İkinci bir $\mathbf{q}$ denge noktasından geçen çözüm sabittir, bu yüzden $\mathbf{p}$'ye yakınsamaz.
:::

::: answer chk:lyap-linear
1. Köşegen bir $A$ için denklem, köşegende $2 a_i p_{ij}$, köşegen dışında $(a_i + a_j) p_{ij}$ olarak okunur. Demek ki $P = \operatorname{diag}(\frac12, \frac16)$.
2. $A$'nın özdeğerleri $a$ ve $-1$'dir. @thm:lyap-equation gereğince pozitif tanımlı bir çözüm ancak ve ancak $a < 0$ iken vardır. $a = 1$ için $a + (-1) = 0$ olduğundan denklemin hiçbir çözümü yoktur (@exr:lyap-sylvester).
3. Denklemin devriğini alın: $P^{\mathsf T}$, $A^{\mathsf T} P^{\mathsf T} + P^{\mathsf T} A = -Q^{\mathsf T} = -Q$ denklemini çözer. Çözüm tek ise $P^{\mathsf T} = P$ olur.
:::

::: answer chk:lyap-lasalle
1. Her yerde $\dot V = 0$ olduğu için $E$ bütün disktir. $\mathbf{0}$ merkezli her çember bir yörüngedir, bu yüzden disk değişmezdir ve $M$ bütün disktir. Teorem yalnızca çözümlerin diske yakın kaldığını söyler, bunu zaten biliyorduk.
2. $\varphi_t(\boldsymbol{\xi}) = (\xi_1 e^{-t}, \xi_2 e^{-2t}) \to \mathbf{0}$, bu yüzden $\omega(\boldsymbol{\xi}) = \{ \mathbf{0} \}$.
3. $\dot V = 2 x_1 x_2 + 2 x_2 (-x_1 - x_2) = -2 x_2^2$, bu yüzden $Z$, $x_1$ eksenidir. $Z$ içindeki bir yörüngede her $t$ için $x_2 = 0$ olur, dolayısıyla $x_2' = -x_1 = 0$. Böyle tek yörünge $\{ \mathbf{0} \}$'dır ve $\mathbf{0}$ asimptotik kararlıdır.
:::

::: answer chk:lyap-gradient-hamiltonian
1. Birincisi $V = x_1^2 + 2 x_2^2$ fonksiyonunun gradyan sistemidir. İkincisi değildir, çünkü $\partial f_1 / \partial x_2 = 1$ ve $\partial f_2 / \partial x_1 = -1$. O, $H = \frac12 (x_1^2 + x_2^2)$ fonksiyonunun Hamilton sistemidir.
2. $H = \frac12 x_2^2 + \frac12 x_1^2 - \frac13 x_1^3$ için $\partial H / \partial x_2 = x_2$ ve $-\partial H / \partial x_1 = -x_1 + x_1^2$ olur. Denge noktaları $\mathbf{0}$ ve $(1, 0)$'dır. $\mathbf{0}$'da Hesse matrisi $I$'dır, yani kesin bir minimumdur ve $\mathbf{0}$ kararlıdır. $(1, 0)$'da Hesse matrisi $\operatorname{diag}(-1, 1)$'dir ve $u = x_1 - 1$ ile doğrusallaştırma $u' = x_2$, $x_2' = u$ olur; özdeğerler $\pm 1$'dir, bu yüzden $(1, 0)$ kararsızdır.
3. Hayır. Doğrusallaştırma, Hesse matrisinin eksisidir; bu simetrik bir matristir ve özdeğerleri gerçektir.
:::

::: answer chk:lyap-instability
1. $x \ne 0$ için $\dot V = 2x \cdot x^3 = 2x^4 > 0$ ve $0$ yakınında $V > 0$. @thm:lyap-chetaev teoreminin en basit durumu gereğince $0$ kararsızdır.
2. $\dot V = 2 x_1 \cdot x_1 - 2 x_2 \cdot (-x_2) = 2 (x_1^2 + x_2^2)$. $G = \{ \mathbf{x} \in B_1 : |x_1| > |x_2| \}$ alın. Orada $V > 0$ ve $\dot V > 0$ olur; $B_1$ içindeki sınırında ise $|x_1| = |x_2|$ ve $V = 0$.
3. İkinci ve dördüncü kadranlarda $V = uv < 0$ olur, bu yüzden 2. koşul orada sağlanmaz.
:::

## Alıştırmalar

::: solution exr:lyap-scalar
1. $\dot V = -2x^4$, $\mathbb{R}$ üzerinde kesindir. Her $V \le c$ kümesi $[-\sqrt c, \sqrt c]$ kompakt aralığıdır, bu yüzden @prop:lyap-sublevel gereğince her çözüm $0$'a yakınsar.
2. $\dot V = -2x^2 (1 - x^2)$, $(-1, 1)$ üzerinde kesindir. $c < 1$ için $[-\sqrt c, \sqrt c]$ aralığı çekim havzasında yer alır, bu yüzden $(-1, 1)$ de havzadadır.
3. $\dot V = -2x \sin x$, $(-\pi, \pi)$ üzerinde kesindir, çünkü $0 < |x| < \pi$ için $x \sin x > 0$. $c < \pi^2$ olan $[-\sqrt c, \sqrt c]$ aralıkları, $(-\pi, \pi)$'nin çekim havzasında yer aldığını gösterir.
:::

::: solution exr:lyap-vdot
1. $\dot V = 2 x_1 (-x_1 + x_2) + 2 x_2 (-x_1 - x_2) = -2 (x_1^2 + x_2^2)$. Fonksiyon $\mathbb{R}^2$ üzerinde kesindir ve orijin global asimptotik kararlıdır.
2. $\dot V = 0$. Orijin @thm:lyap-stability gereğince kararlıdır; her çözüm kendi çemberinde kaldığı için asimptotik kararlı değildir.
3. $\dot V = -2 x_1^4 + 2 x_1 x_2 - 2 x_1 x_2 - 2 x_2^4 = -2 (x_1^4 + x_2^4)$. Fonksiyon $\mathbb{R}^2$ üzerinde kesindir ve orijin global asimptotik kararlıdır.
:::

::: solution exr:lyap-equation-practice
1. $P = \begin{pmatrix} a & b \\ b & c \end{pmatrix}$ ile,
$$ A^{\mathsf T} P + PA = \begin{pmatrix} -2a & a - 3b \\ a - 3b & 2b - 4c \end{pmatrix} . $$
Bunu $-I$'ya eşitlemek $a = \frac12$, $b = \frac16$ ve $c = \frac13$ verir.
2. $a = \frac12 > 0$ ve $\det P = \frac16 - \frac{1}{36} = \frac{5}{36} > 0$, bu yüzden @thm:positive-definite-tests gereğince $P$ pozitif tanımlıdır.
3. $\dot V = 2 \mathbf{x}^{\mathsf T} P A \mathbf{x} = \mathbf{x}^{\mathsf T} (A^{\mathsf T} P + PA) \mathbf{x} = -\lVert \mathbf{x} \rVert^2$.
:::

::: solution exr:lyap-gradient-check
1. $\partial f_1 / \partial x_2 = -1 = \partial f_2 / \partial x_1$. Alan, $V = x_1^2 + x_1 x_2 + x_2^2$ için $-\nabla V$'dir.
2. $\partial f_1 / \partial x_2 = 1$ ve $\partial f_2 / \partial x_1 = -1$.
3. $H = x_1 x_2$, çünkü $\partial H / \partial x_2 = x_1$ ve $-\partial H / \partial x_1 = -x_2$. Orijin $H$'nin bir eyer noktasıdır, kesin bir ekstremum değildir, bu yüzden önerme uygulanmaz.
:::

::: solution exr:lyap-cubic-friction
1. $Z$, $x_1$ eksenidir. $Z$ içindeki bir yörüngede her $t$ için $x_2 = 0$ olur, bu yüzden $x_2' = -x_1 = 0$. Demek ki $Z$ içinde yalnızca $\{ \mathbf{0} \}$ vardır.
2. Her $V \le c$ diski kompakttır ve @prop:lyap-sublevel gereğince pozitif değişmezdir. Onun $E$ kümesi, içindeki $x_1$ ekseni parçasıdır ve 1. maddedeki gibi $M = \{ \mathbf{0} \}$ olur. @thm:lyap-lasalle gereğince her çözüm $\mathbf{0}$'a yakınsar.
3. $\dot V = 2 x_1^3 x_2 + 2 x_2 (-x_1^3 - x_2) = -2 x_2^2$. $\{ x_2 = 0 \}$ içindeki bir yörüngede $x_2' = -x_1^3 = 0$ olur, yani $x_1 = 0$. $V \le c$ kümeleri kompakttır ve 1. ile 2. maddelerdeki akıl yürütme aynen geçerlidir.
:::

::: solution exr:lyap-basin-open
1. $\varphi_t(\boldsymbol{\xi}) \to \mathbf{p}$ olduğu için $\varphi_T(\boldsymbol{\xi}) \in B_\eta$ olacak şekilde bir $T$ vardır. Akışın tanım kümesi açıktır ve akış bu küme üzerinde süreklidir, bu yüzden $\boldsymbol{\xi}$ merkezli, her $\boldsymbol{\zeta} \in B$ için $\varphi_T(\boldsymbol{\zeta})$ tanımlı ve $B_\eta$ içinde olan bir $B$ yuvarı vardır. O zaman $\varphi_t(\boldsymbol{\zeta}) = \varphi_{t - T}(\varphi_T(\boldsymbol{\zeta})) \to \mathbf{p}$, yani $B \subseteq \mathcal{A}(\mathbf{p})$.
2. $t \mapsto \varphi_t(\boldsymbol{\xi})$, $0 \le t \le T$ yolu, $\boldsymbol{\xi}$'yi, havzanın içinden geçerek $B_\eta$'nın bir noktasına bağlar, çünkü havza değişmezdir. $B_\eta$ yuvarı yol bağlantılıdır. Demek ki havzanın herhangi iki noktası, havza içinde bir yolla bağlanır.
3. Denge noktaları $0$ ve $\pm 1$'dir. Faz doğrusuna göre $\xi > 0$ olan çözümler $1$'e yakınsar, diğerleri yakınsamaz. Demek ki $\mathcal{A}(1) = (0, \infty)$.
:::

::: solution exr:lyap-exponential
1. $B_\rho$ üzerinde $\dot V \le 0$. $\{ V \le c \}$ kümesinden çıkan bir çözümün, $B_\rho$ içinde $V > c$ olduğu ilk bir anı olurdu; orada $V$ artmaz. Bu, @prop:lyap-sublevel içindeki argümandır.
2. $\dot V \le -\frac12 \lVert \mathbf{y} \rVert^2 \le -V / (2\nu)$. Demek ki $\frac{d}{dt} \big( e^{t/(2\nu)} V \big) \le 0$ ve sınır buradan çıkar.
3. $\mu \lVert \mathbf{x}(t) - \mathbf{p} \rVert^2 \le V(\mathbf{x}(t)) \le V(\boldsymbol{\xi}) e^{-t/(2\nu)} \le \nu \lVert \boldsymbol{\xi} - \mathbf{p} \rVert^2 e^{-t/(2\nu)}$. Karekök alın.
4. $P$'nin özdeğerleri $\frac{17}{8} \pm \frac{\sqrt{17}}{8}$'dir, bu yüzden $\nu \approx 2.640$ ve $1/(4\nu) \approx 0.095$. $A$'nın özdeğerlerinin gerçek kısmı $-\frac14$'tür. Sınır doğrudur ama yavaştır, çünkü $Q = I$ bu sistemin sönümüne uymaz.
:::

::: solution exr:lyap-pendulum-level
1. $\mathbf{p} = \mathbf{0}$ ile @cor:lyap-linearization ispatına göre $\dot V = -\lVert \mathbf{x} \rVert^2 + 2 \mathbf{x}^{\mathsf T} P \mathbf{g}$. $P\mathbf{x}$'in ikinci bileşeni $\frac12 x_1 + 2 x_2$'dir, bu yüzden $2 \mathbf{x}^{\mathsf T} P \mathbf{g} = (x_1 + 4 x_2)(x_1 - \sin x_1)$.
2. $|x_1 + 4 x_2| \le 5 \lVert \mathbf{x} \rVert$ ve $|x_1 - \sin x_1| \le \lVert \mathbf{x} \rVert^3 / 6$, bu yüzden ikinci terim en çok $\frac56 \lVert \mathbf{x} \rVert^4$'tür.
3. Demek ki $0 < \lVert \mathbf{x} \rVert^2 < \frac65$ için $\dot V < 0$. $V \le c$ elipsinde $\lVert \mathbf{x} \rVert^2 \le c / 1.6096$ olur ve bu, $c < 1.9315$ için $\frac65$'ten küçüktür. Elips kompakttır ve @prop:lyap-sublevel onu çekim havzasına yerleştirir.
:::

::: solution exr:lyap-circle-outside
1. $r^2 \ge 1$ iken $\frac{d}{dt} r^2 = 2 x_2^2 (1 - r^2) \le 0$. Birim çember değişmezdir, bu yüzden tekliğe göre dışındaki bir çözüm ona ulaşamaz. Demek ki $r^2$ artmaz ve $1$'in üstünde kalır.
2. $c = (r^2 - 1)^2 \ge 1$ ve $V \le c$ ifadesi $r^2 \le 1 + \sqrt c$ demektir, yani kapalı bir disk. Kompakttır ve $\dot V \le 0$ olduğundan pozitif değişmezdir. $E$, birim çember ile diskin içindeki $x_1$ ekseni parçasının birleşimidir. Eksen üzerinde yalnızca orijin bir yörüngedir, bu yüzden $M$, çember ile orijinin birleşimidir.
3. Çözümün $M$'ye uzaklığı $0$'a yakınsar ve çözüm orijinden en az $1$ uzaklıkta kalır. Demek ki çembere uzaklığı $0$'a yakınsar.
:::

::: solution exr:lyap-source
1. $-A$'nın özdeğerlerinin gerçek kısmı negatiftir, bu yüzden $(-A)^{\mathsf T} P + P(-A) = -I$ denkleminin pozitif tanımlı bir $P$ çözümü vardır. Bu, $A^{\mathsf T} P + PA = I$ demektir.
2. $\mathbf{f}(\mathbf{x}) = A\mathbf{y} + \mathbf{g}(\mathbf{x})$ ile $\dot V = \lVert \mathbf{y} \rVert^2 + 2 \mathbf{y}^{\mathsf T} P \mathbf{g} \ge \big( 1 - 2 \lVert P \rVert \omega(r) \big) \lVert \mathbf{y} \rVert^2$. $\omega(\rho) < 1/(4 \lVert P \rVert)$ olacak şekilde $\rho$ seçin.
3. $V(\mathbf{p}) = 0$, başka yerde $V > 0$ ve $B_\rho$ üzerinde, $\mathbf{p}$ dışında $\dot V > 0$. $G = B_\rho \setminus \{\mathbf{p}\}$ alın. 3. koşul sağlanır, çünkü $G$'nin $B_\rho$ içindeki tek sınır noktası $\mathbf{p}$'dir.
4. $A = \begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}$ matrisinin özdeğerleri $\frac12 (1 \pm i\sqrt3)$'tür, bu yüzden orijin kararsızdır.
:::

::: solution exr:lyap-compute
1. $A = \begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}$, özdeğerleri $\frac12 (-1 \pm i\sqrt3)$ ve $P = \begin{pmatrix} 3/2 & -1/2 \\ -1/2 & 1 \end{pmatrix}$.
2. `LargestLevel` $c \approx 2.30$ verir. Elipsin alanı $\pi c / \sqrt{\det P} = \pi c / \sqrt{5/4} \approx 6.46$'dır.
3. Izgara noktalarının yaklaşık $\%37.5$'i çekilir; bu, yaklaşık $13.5$ alan eder.
4. Çekilen noktalar orijin çevresinde yuvarlak bir bölgeyi doldurur ve bu bölge elipsin yaklaşık iki katı büyüklüktedir. Kenarı kapalı bir eğridir: van der Pol denkleminin zamanda geriye doğru çalıştırılmış periyodik yörüngesi. Bölüm 12 bu tür yörüngeleri inceler.
:::

::: solution exr:lyap-lean
Zincir kuralıyla $V' = 2 x x' + 2 y y' = -2x^2 - 2y^2$. Lean'de `HasDerivAt.pow` ve `HasDerivAt.add` türevi verir, `ring` de biçimi eşler. $V$ fonksiyonunun türevi pozitif olmadığı için `antitone_of_hasDerivAt_nonpos` ile antitondur ve `show` işaret koşulunu yazdıktan sonra `nlinarith` onu kontrol eder. Dosya Mathlib ile kontrol edildi.

```lean
theorem lyap_deriv (x y : ℝ → ℝ) (t : ℝ)
    (hx : HasDerivAt x (-x t) t) (hy : HasDerivAt y (-y t) t) :
    HasDerivAt (fun t => x t ^ 2 + y t ^ 2) (-2 * (x t ^ 2 + y t ^ 2)) t := by
  have h := (hx.pow 2).add (hy.pow 2)
  convert h using 1
  push_cast
  ring

theorem lyap_antitone (x y : ℝ → ℝ)
    (hx : ∀ t, HasDerivAt x (-x t) t) (hy : ∀ t, HasDerivAt y (-y t) t) :
    Antitone (fun t => x t ^ 2 + y t ^ 2) := by
  apply antitone_of_hasDerivAt_nonpos (fun t => lyap_deriv x y t (hx t) (hy t))
  intro t
  show -2 * (x t ^ 2 + y t ^ 2) ≤ 0
  nlinarith [sq_nonneg (x t), sq_nonneg (y t)]
```
:::

::: solution exr:lyap-basin-exact
1. $u' = -x_1' / x_1^2 = (x_1 - x_1^2 x_2) / x_1^2 = u - x_2$ ve $x_2 = \xi_2 e^{-t}$. $C e^t + \frac12 \xi_2 e^{-t}$ fonksiyonu bu doğrusal denklemi çözer ve $u(0) = 1/\xi_1$ koşulu $C$'yi belirler.
2. $\xi_1 \xi_2 < 2$ olsun. O zaman $C = (2 - \xi_1 \xi_2) / (2 \xi_1) \ne 0$. $u$'nun bir sıfırı için $e^{2t} = -\xi_2 / (2C) = \xi_1 \xi_2 / (\xi_1 \xi_2 - 2)$ gerekir. $0 \le \xi_1 \xi_2 < 2$ için sağ taraf pozitif değildir; $\xi_1 \xi_2 < 0$ için $(0, 1)$ içindedir ve bu $t < 0$ verir. Demek ki $u$'nun $t \ge 0$ için sıfırı yoktur ve $|u| \ge |C| e^t - \frac12 |\xi_2| \to \infty$. Dolayısıyla $x_1 = 1/u \to 0$. $\xi_1 = 0$ için her $t$ için $x_1 = 0$.
3. Şimdi $C$ ve $\xi_1$ ters işaretlidir ve $\frac12 \xi_2$, $\xi_1$ ile aynı işaretlidir. Bu yüzden $u$'nun $e^{2t} = -\xi_2 / (2C) = \xi_1 \xi_2 / (\xi_1 \xi_2 - 2)$ olan yerde bir sıfırı vardır ve $x_1 = 1/u$ orada $\pm\infty$'a ıraksar.
4. $C = 0$, yani $x_1 = \xi_1 e^t$ ve $x_2 = \xi_2 e^{-t}$; her $t$ için $x_1 x_2 = 2$. Hiperbolün her kolu tek bir yörüngedir ve onun üzerinde $x_1 \to \pm\infty$.
5. Madde 2 ile 4 arası $\mathcal{A}(\mathbf{0}) = \{ x_1 x_2 < 2 \}$ verir. $\Omega_{c^*}$ üzerinde $x_1^2 + x_2^2 \le c^*$, bu yüzden $|x_1 x_2| \le \frac12 c^* = 8/(3\sqrt3) \approx 1.54 < 2$.
:::

::: solution exr:lyap-sylvester
1. $P = \begin{pmatrix} a & b \\ b & c \end{pmatrix}$ ile $L(P) = \begin{pmatrix} -2b & a - c \\ a - c & 2b \end{pmatrix}$. Bu ancak ve ancak $b = 0$ ve $a = c$ iken $0$'dır. $-I$'ya ancak $-2b = -1$ ve $2b = -1$ ise eşit olur, bu da imkânsızdır.
2. $A^{\mathsf T} \mathbf{u} \mathbf{w}^{\mathsf T} = \lambda \mathbf{u} \mathbf{w}^{\mathsf T}$ ve $\mathbf{u} \mathbf{w}^{\mathsf T} A = \mathbf{u} (A^{\mathsf T} \mathbf{w})^{\mathsf T} = \mu \mathbf{u} \mathbf{w}^{\mathsf T}$.
3. $A^{\mathsf T}$ ile $A$'nın özdeğerleri aynıdır. $\lambda + \mu = 0$ ise sıfırdan farklı $\mathbf{u} \mathbf{w}^{\mathsf T}$ matrisi, karmaşık matrislere genişletilmiş $L$'nin çekirdeğinde yer alır. Gerçek ve sanal kısımları çekirdekteki gerçek matrislerdir ve bunların en az biri $0$ değildir.
4. $A$ köşegenleştirilebilir ise $A^{\mathsf T}$ de öyledir ve özvektörlerinden oluşan bir $\mathbf{u}_1, \dots, \mathbf{u}_n$ tabanı vardır. $n^2$ tane $\mathbf{u}_i \mathbf{u}_j^{\mathsf T}$ matrisi, karmaşık $n \times n$ matrislerin bir tabanını oluşturur ve 2. madde gereğince bunlar $L$'nin $\lambda_i + \lambda_j$ özdeğerli özvektörleridir. Hiçbir toplam $0$ değilse $L$ karmaşık matrisler üzerinde ve dolayısıyla gerçek matrisler üzerinde tersinirdir.
:::

::: solution exr:lyap-cubic-blowup
1. $(x_1^2 + x_2^2)^2 = x_1^4 + x_2^4 + 2 x_1^2 x_2^2$ ve $0 \le 2 x_1^2 x_2^2 \le x_1^4 + x_2^4$. Demek ki $\frac12 V^2 \le x_1^4 + x_2^4 \le V^2$ ve $\dot V = 2(x_1^4 + x_2^4)$, $V^2$ ile $2V^2$ arasındadır.
2. Çözüm boyunca $V > 0$ ve $\frac{d}{dt} \frac1V = -\dot V / V^2 \le -1$. Demek ki $\frac{1}{V(t)} \le \frac{1}{v_0} - t$ ve bu, $t \ge 1/v_0$ için pozitif değildir.
3. $\frac{d}{dt} \frac1V \ge -2$, bu yüzden $\frac{1}{V(t)} \ge \frac{1}{v_0} - 2t$ ve $V(t) \le v_0 / (1 - 2 v_0 t)$, $t_1 < 1/(2v_0)$ olan her $[0, t_1]$ aralığında sınırlıdır. @thm:exu-blowup gereğince çözüm orada vardır.
4. Maksimal aralığın sağ ucu $T$, $[1/(2v_0), 1/v_0]$ içindedir. @thm:exu-blowup gereğince çözüm $t \to T$ iken her kompakt kümeyi terk eder ve $V$ arttığı için $V \to \infty$.
:::

::: solution exr:lyap-krasovskii
1. $\mathbf{f}(\mathbf{0}) = \mathbf{0}$ olduğundan $\mathbf{f}(\mathbf{x}) = \int_0^1 D\mathbf{f}(s\mathbf{x}) \mathbf{x} \, ds$. Her $B$ matrisi için $\mathbf{x}^{\mathsf T} B \mathbf{x} = \frac12 \mathbf{x}^{\mathsf T} (B + B^{\mathsf T}) \mathbf{x}$ ve varsayım $\mathbf{x}^{\mathsf T} D\mathbf{f}(s\mathbf{x}) \mathbf{x} \le -\frac12 \lVert \mathbf{x} \rVert^2$ verir. Cauchy-Schwarz eşitsizliğiyle $\lVert \mathbf{x} \rVert \lVert \mathbf{f}(\mathbf{x}) \rVert \ge \frac12 \lVert \mathbf{x} \rVert^2$.
2. $\nabla V = 2 D\mathbf{f}^{\mathsf T} \mathbf{f}$, bu yüzden $\dot V = 2 \mathbf{f}^{\mathsf T} D\mathbf{f} \, \mathbf{f} = \mathbf{f}^{\mathsf T} (D\mathbf{f} + D\mathbf{f}^{\mathsf T}) \mathbf{f} \le -\lVert \mathbf{f} \rVert^2$.
3. Madde 1 gereğince $V(\mathbf{x}) \ge \frac14 \lVert \mathbf{x} \rVert^2$, bu yüzden $V$, $\mathbf{0}$ dışında pozitiftir ve $\{ V \le c \}$ kapalıdır ve $2\sqrt c$ yarıçaplı yuvarın içinde yer alır. Madde 2 gereğince $\mathbf{0}$ dışında $\dot V < 0$. Demek ki her $\Omega_c$ çekim havzasında yer alır ve birleşimleri $\mathbb{R}^n$'dir.
4. $D\mathbf{f} + D\mathbf{f}^{\mathsf T} + I = \begin{pmatrix} -3 - 6 x_1^2 & 2 \\ 2 & -3 - 6 x_2^2 \end{pmatrix}$ matrisinin izi negatiftir ve determinantı $(3 + 6x_1^2)(3 + 6x_2^2) - 4 \ge 5$'tir, bu yüzden negatif tanımlıdır.
:::

::: solution exr:lyap-lyapunov-paper
1. Lyapunov, mekanik bir sistemin verilen bir hareketini ve ona yakın başlayan bozulmuş hareketleri inceler. $x_1, \dots, x_n$ değişkenleri bozulmuş bir hareketin verilen hareketten sapmalarıdır, bu yüzden verilen hareket $\mathbf{x} = \mathbf{0}$'dır, yani bizim $\mathbf{p}$'miz. Sapmalar üzerindeki her sınır için, bütün sonraki zamanlarda sapmaları o sınırın içinde tutan başlangıç sapması sınırları varsa hareket kararlıdır; bu, @def:lyap-stable tanımıdır.
2. Onun $V$ fonksiyonları tanımlıdır; bu, @def:lyap-function tanımının 1. koşuludur. Kararlılık teoremi, bozulmuş hareketin denklemleri boyunca türevin ters işaretli olmasını ya da sıfır olmasını ister; bu 2. koşuldur. Asimptotik kararlılık için türevin ters işaretli tanımlı olmasını ister, tıpkı kesin bir Lyapunov fonksiyonunda olduğu gibi. Katsayıları zamana bağlı denklemlere izin verir, bu yüzden her zaman için geçerli $V$ sınırları da ister.
3. Teoremi, türevi tanımlı olan ve $\mathbf{0}$'a istediğimiz kadar yakın noktalarda türevin işaretinde değerler alan bir $V$ ister. Bu, $G$ kümesi $V$'nin bu işarette olduğu küme alınarak, @thm:lyap-chetaev teoreminden sonra verilen en basit durumdur.
4. Karakteristik köklerinin gerçek kısmı negatif olan, sabit katsayılı doğrusal bir sistem alın. Her verilen $W$ kuadratik formu için türevi $W$ olan bir $V$ kuadratik formu bulunduğunu ve $W$ tanımlı olduğunda $V$'nin de tanımlı olduğunu gösterir. $W = -\mathbf{x}^{\mathsf T} Q \mathbf{x}$ ve $V = \mathbf{x}^{\mathsf T} P \mathbf{x}$ ile bu, @thm:lyap-equation içindeki 1'den 2'ye adımdır.
:::

::: solution exr:lyap-lasalle-paper
1. Bizim gösterimimizle: $V$, $C^1$ sınıfındadır, $\varphi_t(\boldsymbol{\xi})$ çözümü $t \ge 0$ için sınırlıdır ve çözümü içeren bir bölgede $\dot V \le 0$ olduğundan $V$ çözüm boyunca artmaz. Sonuç, çözümün $\{ \dot V = 0 \}$ içindeki en büyük değişmez kümeye yakınsadığıdır.
2. $\Omega$ kapalıdır ve $K$ içinde yer alır, bu yüzden kompakttır. $\mathbf{q} = \lim \varphi_{s_k}(\boldsymbol{\xi})$, $\Omega$'nın bir noktası olsun ve $t \ge 0$, $J(\mathbf{q})$ içinde olsun. @prop:dep-flow-continuous ve @thm:exu-flow gereğince $\varphi_t(\mathbf{q}) = \lim \varphi_{t + s_k}(\boldsymbol{\xi}) \in \Omega$. Demek ki $\mathbf{q}$'dan geçen çözüm $K$ içinde kalır, @thm:exu-blowup gereğince her $t \ge 0$ için vardır ve $\Omega$ pozitif değişmezdir. $\Omega \subseteq K$ üzerinde $\dot V \le 0$ olduğundan @thm:lyap-lasalle uygulanır. Onun $M$ kümesi, $\{ \mathbf{x} \in K : \dot V(\mathbf{x}) = 0 \}$ içindeki en büyük değişmez alt kümede yer alır, bu yüzden çözüm o kümeye yakınsar.
3. $V$'nin minimumunu aldığı bir denge noktası çevresinde, $\dot V \le 0$ olan sınırlı bir $\{ V < \ell \}$ bölgesi alın. Onun içinde başlayan çözümler içinde kalır, yani sınırlıdır ve $\{ \dot V = 0 \}$ içindeki en büyük değişmez küme denge noktasıysa ona yakınsar. Demek ki bölge çekim bölgesinde yer alır. Bu, $\dot V$ için kesin işaret olmadan @prop:lyap-sublevel önermesidir.
4. $\dot E = x_2 (-x_1 + x_1^3 - x_2) + (x_1 - x_1^3) x_2 = -x_2^2 \le 0$. $c < \frac14$ için $\Omega = \{ |x_1| < 1, E \le c \}$ olsun. $|x_1| = 1$ olduğu yerde $E \ge \frac14$, bu yüzden $\Omega$ kapalı ve sınırlıdır ve $\Omega$ içindeki bir çözüm $|x_1| = 1$ doğrularına ulaşamaz. $\Omega$ içinde $\{ x_2 = 0 \}$ üzerindeki bir yörüngede $x_2' = -x_1 + x_1^3 = 0$, yani $x_1 = 0$. Böylece $M = \{ \mathbf{0} \}$ ve $\Omega$ içinde başlayan her çözüm $\mathbf{0}$'a yakınsar. $|x_1| < 1$ ve $E < \frac14$ olan her nokta böyle bir kümededir.
:::
