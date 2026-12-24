---
title: "Çözümler"
source: content/G6-riemann-surfaces/04-hodge-decomposition/solutions.md
source_hash: "774a3d07"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hodg-examples
1. Bütün köşeler tek bir $q$ köşesi olur, çünkü uzunluğu $1$ olan bir kenar başka hiçbir yerde kesilmez. $3$ karenin her birinin, ikişer ikişer yapıştırılan $4$ kenarı vardır, dolayısıyla $6$ kenar vardır. O zaman $\chi = 1 - 6 + 3 = -2$ ve $g = 2$'dir.
2. $2g - 2 = 2$'dir. $dz$ formunun $q$ dışında sıfırı yoktur ve $q$'da $2$ mertebeli bir sıfırı vardır.
3. $J(\varphi) = \int_{-1}^1 x^2 / 4 \, dx = 1/6$'dır. $\varepsilon = 0.1$ için sınır $0.1 / (2 \arctan 10) \approx 0.034$'tür.
:::

::: answer chk:hodg-harmonic
1. @eq:hodg-harmonic-chart gereğince: $x \, dx - y \, dy$ harmoniktir, çünkü $P_y = Q_x = 0$ ve $P_x = 1 = - Q_y$'dir. $x \, dy$ formu kapalı değildir. $y \, dx + x \, dy = d(xy)$ formu harmoniktir.
2. $dx = \frac{1}{2} dz + \overline{\frac{1}{2} dz}$'dir, dolayısıyla $\alpha = \beta = \frac{1}{2} dz$'dir.
3. Kutupsal koordinatlarda $\omega = dr/r$ ve $\star \omega = d\theta$'dır. Demek ki $\omega^{1, 0} = \frac{1}{2} (dr/r + i \, d\theta) = \frac{1}{2} \, dz/z$'dir.
:::

::: answer chk:hodg-l2
1. $f \, dz$'nin normunun karesi $2 \int |f|^2 \, dA$'dır. $dx$ ve $dz/z$ için sonsuzdur. $dz/z^2$ için $4 \pi \int_1^\infty r^{-3} \, dr = 2 \pi$'dir. $e^{-|z|^2} dz$ için de sonludur.
2. $E$ içindeki parça $\cos 2 \pi x \, dx = d(\sin(2 \pi x) / 2 \pi)$'dir. $E^\star$ içindeki parça, $g = - \sin(2 \pi y) / 2 \pi$ olmak üzere $\cos 2 \pi y \, dx = \star dg$'dir. Harmonik parça $dx$'tir.
3. Bir alt uzay $\frac{1}{2} (k_n + k_m)$ orta noktasını ve $k + c k'$ noktalarını içerir. Kapalılık, limit için $k \in K$ verir.
:::

::: answer chk:hodg-weyl
1. O zaman yalnızca $\partial_u P_\varepsilon + \partial_v Q_\varepsilon = 0$ çıkar. Ortalamalar harmonik olmayabilir ve $\xi$ pürüzsüz olmayabilir.
2. Ortalama değer teoremi çemberlerle ilgilidir. @eq:hodg-reproduce eşitliğini vermesi için ağırlık, $w$ merkezli her çember üzerinde sabit olmalıdır.
3. $u(0) = \int_0^\infty s \log s \; \kappa(s) \, ds$'dir. $0 < s < 1$ için $\log s$ çarpanı negatiftir, dolayısıyla $u(0) < 0$'dır.
:::

::: answer chk:hodg-decomposition
1. $\cos 2 \pi x \, dx$ tamdır, dolayısıyla $h = dx + 2 \, dy$'dir ve normu $\sqrt{5}$'tir.
2. $\mathbb{D}$ üzerinde her kapalı form tamdır, dolayısıyla yalnız bir sınıf vardır. Bu sınıf $0$ ve $dz$ harmonik diferansiyellerini içerir. $\mathbb{P}^1$ için üç madde de $g = 0$ ile geçerlidir ve onlardaki bütün uzaylar $0$'dır.
3. Bir küpün $8$ köşesi, $12$ kenarı ve $6$ karesi vardır, dolayısıyla boyut $12 - 7 - 5 = 0$'dır.
:::

::: answer chk:hodg-singularities
1. $p$ yakınında $\theta$ formunun tipi $(1, 0)$'dır, dolayısıyla orada $i \star \theta = \theta$ ve $\eta = 0$'dır.
2. $d(z^{-2}) = - 2 \, dz/z^3$'tür. $- \frac{1}{2} \sigma$ katının esas kısmı $dz/z^3$'tür.
3. $\frac{dz}{z} + \frac{dz}{z - 1}$. $w = 1/z$ ile bu, $w = 0$'daki rezidüsü $-2$ olan $- \frac{dw}{w} - \frac{dw}{w (1 - w)}$'dir.
:::

::: answer chk:hodg-functions
1. $V$'nin tabanı $1$, $\wp$, $\wp'$'dür. $V$'deki bir fonksiyondan, $3$ ve $2$ mertebeli kutupları yok etmek için $\wp'$ ve $\wp$'nin katlarını çıkarın. Kalanın tek bir noktada mertebesi en çok $1$ olan bir kutbu vardır, dolayısıyla sabittir. Boyut $3 = 3 + 1 - 1$'dir, yani @eq:hodg-riemann-inequality eşitsizliğinde eşitlik vardır.
2. $x^2$'nin $4$ mertebeli, $y$'nin $5$ mertebeli bir kutbu vardır. Demek ki $x^2/y$'nin $\infty$'da basit bir sıfırı vardır.
3. $|\nabla u|^2 = |n z^{n-1}|^2$'dir, dolayısıyla $E(u) = 2 \pi n^2 \int_0^1 r^{2n - 1} \, dr = \pi n$'dir.
:::

## Alıştırmalar

::: solution exr:hodg-torus-forms
1. Katsayılar sabittir, dolayısıyla $d(dx) = d(dy) = 0$'dır. Ayrıca $\star dx = dy$ ve $\star dy = - dx$ kapalıdır.
2. $dx = \frac{1}{2} (dz + d\bar z)$ ve $dy = \frac{1}{2i} (dz - d\bar z)$ ile $\omega^{1, 0} = \frac{1}{2} (a - ib) \, dz$ ve $\omega^{0, 1} = \frac{1}{2} (a + ib) \, d\bar z$ elde ederiz. Normun karesi $\int (|a|^2 + |b|^2) \, dA = (|a|^2 + |b|^2) A$'dır.
:::

::: solution exr:hodg-star-harmonic
1. $\omega$ harmonik olduğundan $d(\star \omega) = 0$'dır ve $d \star (\star \omega) = - d\omega = 0$'dır.
2. @eq:hodg-parts-star gereğince $\star \omega = - i \omega$, $\omega^{0, 1} = \frac{1}{2} (\omega - i \star \omega) = 0$ demektir, yani @prop:hodg-harmonic-split önermesinde $\bar\beta = 0$ demektir.
:::

::: solution exr:hodg-exact-coexact
1. @eq:hodg-by-parts içindeki gibi $df \wedge \star \overline{\star dg} = - df \wedge d\bar g = - d(f \, d\bar g)$'dir. Stokes teoremi gereğince bunun kompakt yüzey üzerindeki integrali $0$'dır.
2. $\star dy = - dx$'tir, dolayısıyla iç çarpım $- \| dx \|^2 = - \pi$'dir. $x$ ve $y$ fonksiyonlarının $\mathbb{D}$ içinde kompakt destekleri yoktur, dolayısıyla $dx$ ve $\star dy$, $E$ ve $E^\star$ içinde olmak zorunda değildir.
:::

::: solution exr:hodg-l-cover
1. $dz = dx + i \, dy$ için integrand $1 + 1 = 2$'dir, dolayısıyla $\| dz \|^2$ alanın iki katıdır: $2 (1 + a + b)$.
2. Bütün yapıştırma ötelemeleri $1$, $1 + a$, $i$ ya da $i (1 + b)$ kadardır ve bunlar kafestedir. Demek ki dönüşüm iyi tanımlıdır ve $z$ haritalarında holomorftur. $q$'da $w \mapsto w^3$'tür. Simidin genel bir noktasının, $P$'nin $1 + a + b$ birim karesinin her birinde yalnız bir ters görüntüsü vardır, dolayısıyla derece $1 + a + b$'dir. Biricik dallanma noktası $e_q = 3$ olan $q$'dur, çünkü başka yerlerde $z$ bir haritadır. Formül $2 = (1 + a + b) \cdot 0 + 2$ olarak okunur.
3. $\mathbb{Z} + i \mathbb{Z}$ kafesi için $\wp \circ f$ fonksiyonu.
:::

::: solution exr:hodg-split
1. $\alpha = 2 \omega^{1, 0}$, @prop:hodg-harmonic-split gereğince holomorftur. $\omega$ ve $\star \omega$ gerçek olduğundan $\operatorname{Re} \alpha = \omega$'dır. $\operatorname{Re} \alpha' = \omega$ da sağlanıyorsa $\gamma = \alpha - \alpha'$ için $\gamma = - \bar\gamma$ olur; bu, iki tipten de olan bir formdur, dolayısıyla $\gamma = 0$'dır.
2. $f$ holomorf olmak üzere $\alpha = du + i \star du = f \, dz$'dir. Disk üzerinde $f$'nin bir $F$ ilkeli vardır. O zaman $d \operatorname{Re} F = \operatorname{Re} \alpha = du$'dur ve $F$ artı gerçek bir sabitin gerçek kısmı $u$'dur.
:::

::: solution exr:hodg-parallelogram
1. $\| u \pm v \|^2 = \| u \|^2 \pm 2 \operatorname{Re} \langle u, v \rangle + \| v \|^2$'dir. İkisini toplayın.
2. $u = (1, 0)$ ve $v = (0, 1)$ için sol taraf $1 + 1 = 2$, sağ taraf $4$'tür. $(0, 1)$'in $(t, 0)$'a uzaklığı $\max(|t|, 1)$'dir. Bu, bütün $|t| \le 1$ için $1$'dir.
:::

::: solution exr:hodg-sphere
$\mathbb{P}^1$ basit bağlantılıdır, dolayısıyla kapalı $\omega$ formunun bütün periyotları $0$'dır ve $\omega = df$'dir. O zaman $d \star df = 0$'dır, dolayısıyla $f$ harmoniktir ve @lem:hodg-harmonic-constant gereğince sabittir; $\omega = 0$'dır. @prop:hodg-harmonic-split gereğince her $\alpha \in \Omega(\mathbb{P}^1)$ harmoniktir, dolayısıyla $0$'dır.
:::

::: solution exr:hodg-zero-periods
Madde 2, madde 1'i içerir. $\omega = \operatorname{Re} \alpha$ formu harmoniktir ve periyotları $\alpha$'nın periyotlarının gerçek kısımlarıdır. Demek ki $F$ pürüzsüz olmak üzere $\omega = dF$'dir, $F$ harmoniktir ve $F$, @lem:hodg-harmonic-constant gereğince sabittir. Demek ki $\operatorname{Re} \alpha = 0$'dır. @exr:hodg-split alıştırmasındaki biriciklik gereğince $\alpha = 0$'dır.
:::

::: solution exr:hodg-torus-parts
$\theta = 2 \pi (x + y)$, $f = \frac{1}{4 \pi} \sin \theta$ ve $g = - f$ olsun. O zaman $df = \frac{1}{2} \cos \theta \, (dx + dy)$ ve $\star dg = - \frac{1}{2} \cos \theta \, (dy - dx) = \frac{1}{2} \cos \theta \, (dx - dy)$ olur. Toplam $\cos \theta \, dx = \omega$'dır, dolayısıyla $h = 0$'dır. $\cos^2 \theta$'nın ortalaması $\frac{1}{2}$'dir, dolayısıyla $\| \omega \|^2 = \frac{1}{2}$ ve $\| df \|^2 = \| \star dg \|^2 = \frac{1}{4} \cdot 2 \cdot \frac{1}{2} = \frac{1}{4}$'tür.
:::

::: solution exr:hodg-disc
1. $\langle z^n \, dz, z^m \, dz \rangle = 2 \int_{\mathbb{D}} z^n \bar z^m \, dA = 2 \int_0^1 r^{n + m + 1} \, dr \int_0^{2 \pi} e^{i (n - m) \theta} \, d\theta$'dır. Bu, $n \ne m$ için $0$ ve $n = m$ için $4 \pi / (2n + 2)$'dir. Sıfırdan farklı ortogonal elemanlar bağımsızdır.
2. $\omega = f \, dz + \overline{h \, dz} \in \mathcal{H}(\mathbb{C})$ olsun. İki tip her noktada ortogonaldir, dolayısıyla $2 \int |f|^2 \, dA \le \| \omega \|^2$'dir. $f(w)$ değeri, $f$'nin $w$ merkezli ve $R$ yarıçaplı $D$ diski üzerindeki ortalamasıdır. Cauchy-Schwarz gereğince $|f(w)|^2 \le \frac{1}{\pi R^2} \int_D |f|^2 \, dA \le \| \omega \|^2 / (2 \pi R^2)$'dir. $R \to \infty$ yapın. Demek ki $f = 0$ ve aynı biçimde $h = 0$'dır.
:::

::: solution exr:hodg-convex
1. @thm:hodg-projection teoreminin ispatında 1. madde yalnızca $C$'nin boş olmadığını, kapalı olduğunu ve $\frac{1}{2} (k_n + k_m)$ orta noktasını içerdiğini kullanır.
2. $c \in C$ ve $0 < t \le 1$ için $k + t (c - k)$ noktası $C$ içindedir. Demek ki $\| x - k \|^2 \le \| x - k \|^2 - 2t \operatorname{Re} \langle x - k, c - k \rangle + t^2 \| c - k \|^2$'dir. $t$'ye bölün ve $t \to 0$ yapın. Tersine, $k$ bu özelliği taşıyorsa $\| x - c \|^2 = \| x - k \|^2 - 2 \operatorname{Re} \langle x - k, c - k \rangle + \| c - k \|^2 \ge \| x - k \|^2$ olur. Demek ki $k$ en yakın noktadır.
3. Bir $K$ alt uzayı dışbükeydir ve boş değildir. $k' \in K$ için herhangi bir $s$ skaleriyle $c = k + s k'$ alın. O zaman bütün $s$'ler için $\operatorname{Re} (\bar s \langle x - k, k' \rangle) \le 0$'dır. $s = \langle x - k, k' \rangle$ ile bu, $\langle x - k, k' \rangle = 0$ verir. Tersine, $x - k \in K^\perp$ madde 2'deki özelliği verir.
:::

::: solution exr:hodg-weyl-functions
$|w| \le R$ kapalı diski $U$ içinde olmak üzere, bir $|w| < R - \varepsilon$ diskindeki $w$ için $u_\varepsilon(w) = \langle \xi, \rho_\varepsilon(z - w) \rangle$ olsun. Destekleri ortak bir kompakt kümede olan düzgün yakınsama, normda yakınsamayı verir, dolayısıyla Kısım 4.4'ün iki kuralı geçerlidir. $w$'ye göre iki türev, $z$'ye göre iki türeve eşittir, dolayısıyla $\Delta u_\varepsilon(w) = \langle \xi, \Delta \rho_\varepsilon(z - w) \rangle = 0$'dır. Demek ki $u_\varepsilon$ harmoniktir. @thm:hodg-weyl teoreminin Adım 2'sindeki gibi, ikisinin de tanımlı olduğu yerde $u_\varepsilon = u_\delta$'dır ve bu, $|w| < R$ üzerinde harmonik bir $u$ verir. Adım 3'teki gibi, desteği diskte olan $\varphi$ için $\int u \bar\varphi \, dA = \langle \xi, \varphi_\varepsilon \rangle \to \langle \xi, \varphi \rangle$'dir. $u$ ve $u'$ iki diskten geliyorsa, desteği kesişimde olan bütün $\varphi$'ler için $\int (u - u') \bar\varphi \, dA = 0$'dır, dolayısıyla orada $u = u'$'dür. Bir birimin ayrışımı, iddiayı bütün $\varphi \in C^\infty_c(U)$ için verir.
:::

::: solution exr:hodg-real-dimension
1. $\omega$ gerçek kapalı bir form ve $h$ onun sınıfındaki harmonik diferansiyel olsun. O zaman $\omega - \bar h$ tamdır ve $\bar h$ harmoniktir, dolayısıyla $\bar h = h$'dir. Demek ki gerçek harmonik diferansiyeller, gerçek boyutu $2g$ olan $H^1(X)$'e izomorftur. @exr:hodg-split gereğince onlardan $\Omega(X)$'e giden gerçek doğrusal $\omega \mapsto \omega + i \star \omega$ dönüşümü, tersi $\operatorname{Re}$ olmak üzere, birebirdir. $\alpha \in \Omega(X)$'in gerçek kısmı harmoniktir, dolayısıyla dönüşüm örtendir. Demek ki $\dim_{\mathbb{R}} \Omega(X) = 2g$'dir.
2. $\alpha$'yı $\operatorname{Re} \int_{c_j} \alpha$ sayılarına götüren $\Omega(X) \to \mathbb{R}^{2g}$ dönüşümü $\mathbb{R}$ üzerinde doğrusaldır. @exr:hodg-zero-periods gereğince birebirdir. İki tarafın da boyutu $2g$'dir, dolayısıyla birebir örtendir.
:::

::: solution exr:hodg-genus-zero
1. $\sigma$, $p$ ve $n = 1$ için @thm:hodg-singularities teoreminin diferansiyeli olsun ve $G$, $p$ merkezli bir disk üzerinde holomorf olmak üzere $\sigma - d(1/z) = dG$ olsun. Desteği diskte olan ve $p$ yakınında $\chi = 1$ olan bir $\chi$ kesme fonksiyonu alın. $\tilde\sigma = \sigma - d(\chi \cdot (1/z + G))$ formu $p$ yakınında $0$'dır, dolayısıyla $X$ üzerinde pürüzsüz ve kapalıdır. $H^1(X; \mathbb{C}) = 0$ olduğundan $\tilde\sigma = dS$'dir. O zaman $f = S + \chi \cdot (1/z + G)$ için $p$ dışında $df = \sigma$'dır. Demek ki $f$ orada holomorftur ve $p$ yakınında $1/z$ artı holomorf bir fonksiyondur.
2. Bu, @cor:brc-simple-pole sonucudur.
:::

::: solution exr:hodg-weyl1940
1. $\nabla \cdot (v \times \nabla f) = \nabla f \cdot (\nabla \times v)$ özdeşliği ve diverjans teoremi $\langle \nabla f, \nabla \times v \rangle = 0$ verir. Demek ki $E \perp S$'dir, $E \oplus S$ toplamı Kısım 4.3'teki gibi kapalıdır ve $H = (E \oplus S)^\perp$, @thm:hodg-projection gereğince vardır.
2. $\xi \in H$ olsun, $\rho_\varepsilon$ Kısım 4.4'teki gibi $\mathbb{R}^3$ üzerinde radyal bir ağırlık olsun ve $e_1, e_2, e_3$ standart taban olsun. $F_j(w) = \langle \xi, \rho_\varepsilon(z - w) \, e_j \rangle$ ve $F = (F_1, F_2, F_3)$ koyun. $f = \rho_\varepsilon(z - w)$ ile $0 = \langle \xi, \nabla f \rangle = - (\nabla \cdot F)(w)$ elde ederiz. $v = f e_j$ alanlarının rotasyoneli $\nabla f \times e_j$'dir ve $j = 1, 2, 3$ için $\langle \xi, \nabla f \times e_j \rangle = 0$ olması $\nabla \times F = 0$ verir. Demek ki $\Delta F = \nabla (\nabla \cdot F) - \nabla \times (\nabla \times F) = 0$'dır ve her $F_j$ harmoniktir. Küreler üzerinde ortalama değer teoremi gereğince @thm:hodg-weyl teoreminin ispatındaki Adım 2-4, disklerin yerine yuvarlarla geçerli kalır.
3. Bir $h \in H$ alanının $h_j$ bileşenleri $\mathbb{R}^3$ üzerinde harmoniktir ve $\int |h_j|^2 \le \| h \|^2$'dir. $R$ yarıçaplı bir $B$ yuvarı üzerindeki ortalama ve Cauchy-Schwarz $|h_j(w)|^2 \le \| h \|^2 / \operatorname{vol}(B) \to 0$ verir.
:::

::: solution exr:hodg-hilbert1900
1. $\delta^2$ infimum olsun ve enerji için $\| f' \|^2$ yazın. $\frac{1}{2} (f_n + f_m)$ fonksiyonu kabul edilebilirdir, dolayısıyla $\| f_n' + f_m' \|^2 \ge 4 \delta^2$'dir ve @eq:hodg-parallelogram eşitliği $\| f_n' - f_m' \|^2 \le 2 \| f_n' \|^2 + 2 \| f_m' \|^2 - 4 \delta^2 \to 0$ verir. $f_n - f_m$, $0$'da $0$ olduğundan Cauchy-Schwarz $|f_n(x) - f_m(x)| \le \int_0^1 |f_n' - f_m'| \le \| f_n' - f_m' \|$ verir. Demek ki dizi düzgün yakınsar. $\ell(x) = a + (b - a) x$ ve kabul edilebilir bir $f$ için $\int_0^1 \ell' (f' - \ell') \, dx = 0$'dır, dolayısıyla $\| f' \|^2 = \| \ell' \|^2 + \| f' - \ell' \|^2$'dir. İnfimum $(b - a)^2$'dir ve $f_n \to \ell$'dir.
2. $x > 0$ için $\varphi_\varepsilon(x) \to 1$'dir, $x < 0$ için $0$'a gider ve $\varphi_\varepsilon(0) = \frac{1}{2}$'dir. Limit sürekli değildir, dolayısıyla yakınsama düzgün değildir.
3. $\varepsilon < |z| < 1$ için $|\nabla u_\varepsilon| = 1 / (r \log(1/\varepsilon))$ ve $|z| \le \varepsilon$ için $u_\varepsilon = 1$'dir. Enerji $\frac{2 \pi}{\log(1/\varepsilon)^2} \int_\varepsilon^1 \frac{dr}{r} = \frac{2 \pi}{\log(1/\varepsilon)} \to 0$'dır. Enerjisi $0$ olan bir fonksiyon sabittir; bu, çember üzerinde $u = 0$ ve $u(0) = 1$ ile çelişir.
:::

::: solution exr:hodg-compute-dirichlet
1. Hatalar, yaklaşık $45$, $184$, $712$ ve $2711$ taramadan sonra, $1.06 \cdot 10^{-3}$, $2.76 \cdot 10^{-4}$, $7.07 \cdot 10^{-5}$ ve $1.77 \cdot 10^{-5}$'tir.
2. Hata, $4$'e yakın bir çarpanla küçülür. Adım yarıya iner; ortalama denkleminin hatası adıma göre dördüncü mertebedendir ve bu hatalar toplanarak ikinci mertebeden bir hata verir. Tarama sayısı $4$'e yakın bir çarpanla büyür.
3. $s$ adımıyla $x^2 - y^2$'nin dört komşu üzerindeki ortalaması $\frac{1}{4} (4x^2 + 2s^2 - 4y^2 - 2s^2) = x^2 - y^2$'dir. Demek ki bu fonksiyon ayrık problemi çözer. Çözüm biriciktir, çünkü iki çözümün farkının en büyük ve en küçük değeri sınırda ortaya çıkar.
:::

::: solution exr:hodg-lean-projection
Tam bir uzayın kapalı bir alt uzayı tamdır ve o zaman Mathlib $K$ üzerine ortogonal izdüşümü bulur.

```lean
import Mathlib.Analysis.InnerProductSpace.Projection.Submodule

example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] [CompleteSpace V]
    (K : Submodule ℝ V) (hK : IsClosed (K : Set V)) : K ⊔ Kᗮ = ⊤ := by
  have : CompleteSpace K := hK.completeSpace_coe
  exact Submodule.sup_orthogonal_of_hasOrthogonalProjection
```
:::
