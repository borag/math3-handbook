---
title: "Alıştırmalar"
source: content/N9-partial-differential-equations/03-laplace-equation/exercises.md
source_hash: "3726bd1e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:plp-which {level=1}
Bu fonksiyonların hangileri harmoniktir? Her birinin Laplasyenini hesaplayın.

1. $\mathbb{R}^2$ üzerinde $x^3 - 3xy^2$.
2. $\mathbb{R}^2$ üzerinde $e^{2x} \sin y$.
3. $\mathbb{R}^3$ üzerinde $x^2 + y^2 - 2z^2$.
4. $\mathbb{R}^4 \setminus \{0\}$ üzerinde $|x|^{-2}$.
5. $\mathbb{R}^2 \setminus \{0\}$ üzerinde $|x|^{-1}$.
:::

::: exercise exr:plp-constant {level=1}
$x^2 + y^2 + az^2$'nin $\mathbb{R}^3$ üzerinde harmonik olduğu $a$ sabitini bulun. Hangi $a$'lar için alt harmoniktir?
:::

::: exercise exr:plp-mean {level=1}
$x^2 + 3y$'nin $\mathbb{R}^3$'ün birim küresi üzerindeki ortalamasını integral almadan bulun. Sonra merkezi $(1, 2, 0)$ ve yarıçapı $2$ olan küre üzerindeki ortalamasını bulun.
:::

::: exercise exr:plp-max-disc {level=1}
$x^2 - y^2$'nin kapalı birim disk üzerindeki maksimumunu ve minimumunu ve bunlara ulaşılan bütün noktaları bulun.
:::

::: exercise exr:plp-radial {level=2}
@prop:plp-radial önermesini ispatlayın.

1. @eq:plp-radial-laplacian eşitliğini türetin.
2. $\frac{d}{dr} \big( r^{n-1} \varphi'(r) \big)$'yi hesaplayın ve bütün $\varphi$'leri bulun.
:::

::: exercise exr:plp-square-harmonic {level=2}
$u$ ve $u^2$, bağlantılı bir $U$ açık kümesi üzerinde harmonik olsun. $u$'nun sabit olduğunu gösterin. $U$ bağlantılı değilse ne doğrudur?
:::

::: exercise exr:plp-ball-source {level=2}
$\mathbb{R}^n$'nin birim yuvarı üzerinde $-\Delta u = 1$ ve sınırda $u = 0$ olsun; $u$ kapalı yuvar üzerinde sürekli olsun. $u$'yu üstten ve alttan sınırlamak için @prop:plp-bound önermesini kullanın. Sonra $u$'yu bulun.
:::

::: exercise exr:plp-gradient-subharmonic {level=2}
$u$, $U$ üzerinde harmonik olsun. $|\nabla u|^2$'nin alt harmonik olduğunu gösterin. $u$ afin değilse, bağlantılı bir $U$ üzerinde $|\nabla u|$'nun maksimumu nerede olabilir?
:::

::: exercise exr:plp-positive {level=2}
$u$, $\mathbb{R}^n$ üzerinde $u > 0$ ile harmonik olsun. $u$'nun sabit olduğunu gösterin. Buradan, $\mathbb{R}^n$ üzerinde bir üst sınırı olan bir harmonik fonksiyonun sabit olduğunu çıkarın.
:::

::: exercise exr:plp-gradient {level=3}
@prop:plp-gradient önermesinin $|\nabla u(x)| \le \frac{n}{r} \max_{\partial B(x, r)} |u|$ sınırını diverjans teoremiyle ispatlayın.

1. Bir $e$ birim vektörü için ortalama değer özelliğini $e \cdot \nabla u$'ya uygulayın ve yuvar üzerindeki integrali küre üzerindeki bir integrale dönüştürün.
2. $|e \cdot \nu|$ çarpanını koruyun ve $n = 3$ için daha iyi olan $\frac{3}{2r}$ sabitini bulun.
:::

::: exercise exr:plp-polynomial {level=3}
$u$, $\mathbb{R}^n$ üzerinde harmonik olsun ve bir $k \ge 0$ tam sayısıyla her $x$ için $|u(x)| \le C(1 + |x|)^k$ olsun. $u$'nun, derecesi en çok $k$ olan bir polinom olduğunu gösterin.
:::

::: exercise exr:plp-removable {level=3}
$n \ge 2$ olsun ve $u$, $0 < |x| < R$ için harmonik ve sınırlı olsun. $u$'nun $B(0, R)$ üzerinde harmonik bir fonksiyona genişlediğini gösterin. Bir yuvarda Dirichlet probleminin sürekli veriler için bir çözümü olduğunu kullanabilirsiniz ($n = 2$ için N5, bütün $n$'ler için Bölüm 4).

1. $0 < \rho < R$ olsun ve $h$, $B(0, \rho)$'da problemi, küre üzerinde $h = u$ ile çözsün. $u - h$'yi, $|x| = \rho$ için $0$ olan radyal bir harmonik fonksiyonun küçük bir katıyla karşılaştırın.
2. İspat, $u$'nun sınırlı olduğunu nerede kullanır? $n \ge 3$ için hangi daha zayıf koşul yeterlidir?
:::

::: exercise exr:plp-exterior {level=3}
$E = \{ x \in \mathbb{R}^n : |x| > 1 \}$ olsun.

1. Her $n \ge 2$ için, $E$ üzerinde harmonik, $\bar E$ üzerinde sürekli, $|x| = 1$ için $0$ olan, ama özdeş olarak $0$ olmayan bir fonksiyon bulun.
2. $n \ge 3$ olsun. $|x| = 1$ üzerinde verilen değerler için, $|x| \to \infty$ iken $u(x) \to 0$ olan en çok bir çözüm olduğunu gösterin.
3. $n = 2$ olsun. En çok bir sınırlı çözüm olduğunu gösterin.
:::

::: exercise exr:plp-corner {level=3}
$Q = (0, 1)^2$ ve $u(x, y) = -xy$ olsun.

1. $u$'nun harmonik olduğunu, $\bar Q$ üzerindeki maksimumunu, $Q$'da $u < u(0)$ olmak üzere, $0$ köşesinde aldığını ve $0$'daki bütün yönlü türevlerinin $0$ olduğunu gösterin.
2. $Q$ içindeki hiçbir açık yuvarın sınırında $0$'ın bulunmadığını gösterin.
3. $S$, kutupsal koordinatlarda $\alpha < \pi$ ile $0 < r < 1$, $0 < \theta < \alpha$ dilimi olsun. $S$ üzerinde, $0$'da aynı bozulmayı gösteren bir harmonik fonksiyon bulun.
:::

::: exercise exr:plp-harnack-1887 {level=4 source=harnack1887}
Harnack, logaritmik potansiyel üzerine 1887 tarihli kitabında eşitsizliğini düzlemde ispatladı. $u$, $|z| < R$ için harmonik olsun ve $q(r) = \frac{R + r}{R - r}$ yazın.

1. $u \ge 0$ olsun. $|z| = r < R$ için $\frac{1}{q(r)} u(0) \le u(z) \le q(r) u(0)$ olduğunu göstermek için N5'in Poisson formülünü (@thm:harm-poisson-formula) kullanın.
2. $|z| < R$ için $m \le u \le M$ olsun. Madde 1'i $M - u$ ve $u - m$'ye uygulayın ve şunu gösterin:
$$ \max_{|z| \le r} u - \min_{|z| \le r} u \le \frac{2r}{R + r} (M - m) . $$
3. $u$, $\mathbb{R}^2$ üzerinde harmonik olsun ve $\omega(R)$, $u$'nun $|z| < R$ için supremumu ile infimumu arasındaki fark olsun. $R \to \infty$ iken $\omega(R)/R$ pozitif bir sayının üstünde kalmıyorsa $u$'nun sabit olduğunu gösterin.
:::

::: exercise exr:plp-hopf-1952 {level=4 source=hopf1952}
Hopf'un 1952 tarihli makalesi değişken katsayılı denklemleri ele alır. $U$ üzerindeki $a_{ij} = a_{ji}$ ve $b_i$ fonksiyonlarıyla $Lu = \sum_{i,j} a_{ij} u_{x_i x_j} + \sum_i b_i u_{x_i}$ olsun. $\lambda |\xi|^2 \le \sum a_{ij}(x) \xi_i \xi_j \le \Lambda |\xi|^2$ ve $|b(x)| \le \beta$ eşitsizliklerini her $x \in U$ ve $\xi \in \mathbb{R}^n$ için sağlayan $0 < \lambda \le \Lambda$ ve $\beta \ge 0$ sabitlerinin var olduğunu varsayalım.

1. $U$ üzerinde $Lw > 0$ olmasının, $w$'nin $U$'da yerel maksimumu olmasını olanaksız kıldığını gösterin.
2. @eq:plp-barrier ile verilen $v$ fonksiyonu için, $\frac{R}{2} < |x| < R$ iken $Lv > 0$ olan bir $\alpha$ bulun. @thm:plp-hopf teoremini, $\Delta u \ge 0$ yerine $Lu \ge 0$ ile çıkarın.
3. $U$ bağlantılı, $u$, $Lu \ge 0$ ile $C^2$ sınıfından olsun ve $u$, $U$ üzerindeki maksimumunu $U$'nun bir noktasında alsın. $u$'nun sabit olduğunu gösterin. Bu ispat ortalama değerleri kullanmaz.
:::

::: exercise exr:plp-best-factor {level=2 compute=true}
Bir kenarı sıcak olan kare için @alg:plp-relax algoritmasını $10^{-10}$ toleransıyla kullanın. $N = 8, 16, 32$ için $\omega = 1.00, 1.01, \dots, 1.99$ çarpanlarını deneyin ve en az tarama isteyeni bulun. En iyi çarpan ve tarama sayısı $N$ ile nasıl değişir? $\frac{2}{\omega} - 1$'i $\sin \frac{\pi}{N}$ ile karşılaştırın.
:::

::: exercise exr:plp-lean-add {level=1 lean=true}
Lean'de Mathlib ile, bir $U \subseteq \mathbb{R}^3$ kümesi üzerinde harmonik olan iki fonksiyonun toplamının $U$ üzerinde harmonik olduğunu ispatlayın. `InnerProductSpace.HarmonicOnNhd.add` teoremini kullanın.
:::

## Konuşalım

- Bu bölümde maksimum ilkesinin üç ispatı geçer: ortalamalarla, $\varepsilon |x|^2$ ile ve Hopf'un halkasıyla. Bunların hangisi $\Delta u + u_{x_1} = 0$ için ya da $\Delta u + u = 0$ için ayakta kalırdı?
- Bir harita her bölgenin ortalama sıcaklığını gösteriyor. Bir bölge bütün komşularından daha sıcaksa gerçek sıcaklık harmonik olabilir mi? Harita ısı kaynakları hakkında ne söyleyebilir?
- Ortalama değer özelliğini, yalnızca ortalamaları bilen birine öğretin. @sec:plp-discrete kısmının ızgarasıyla ve $N = 2$ ile başlayın.
- Proje: programı, karenin $1$ sıcaklığında tutulan bir deliği olacak biçimde değiştirin. Ayrık maksimum ilkesini kontrol edin ve en iyi çarpanın nasıl değiştiğini bulun.
