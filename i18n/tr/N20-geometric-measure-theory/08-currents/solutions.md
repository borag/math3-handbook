---
title: Cevaplar ve çözümler
source: content/N20-geometric-measure-theory/08-currents/solutions.md
source_hash: "1314f225"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:curr-opening
1. Kestirim $k \cdot \pi \cdot \frac1k = \pi$ olur. $0$'a gitmez. Toplamın $0$'a yakınsaması gerekmez: diskler karenin sabit bir parçasını eşit biçimde dolduruyorsa $\omega$ üzerindeki limit, $d\omega$'nın bir integralidir.
2. Kapağın alanı, $D$'den kesilip çıkarılan deliğin alanına eşittir.
3. Yarıçapı $k^{-2}$ olan, $k^3$ kez dolaşılan bir çember. Uzunluk $2\pi k$, disklerle elde edilen kestirim ise $k^3 \cdot \pi k^{-4} = \frac{\pi}{k}$ olur.
:::

::: answer chk:curr-comass
1. Her ikisi de $5$'tir, çünkü $2 = n - 1$.
2. Hiçbir basit birim $2$-vektör her iki düzlemi de içermez. $\frac{1}{\sqrt2}(e_1 \wedge e_2 + e_3 \wedge e_4)$ çarpımının uzunluğu $1$, değeri $\sqrt2$'dir ama kendisi basit değildir. $e_1 \wedge e_2 + e_3 \wedge e_4$ toplamının kütle normu $2$'dir.
3. Her iki iddiada da. $\Lambda_m L \, \xi$'nin uzunluğu, uzunlukların bir çarpımıyla kestirilir ve bunun için $\xi = u_1 \wedge \dots \wedge u_m$ gerekir. Sonra madde 1 sınırı bütün $\xi$'lere genişletir.
:::

::: answer chk:curr-currents
1. $(\partial [\![0, 1]\!]) \llcorner h = h(1) [\![1]\!] - h(0) [\![0]\!]$. Bir $f$ fonksiyonu için @eq:curr-product-rule eşitliğinin sol tarafı $\int_0^1 h f' \, dx$ olur. Sağ taraf $h(1) f(1) - h(0) f(0) - \int_0^1 h' f \, dx$ olur. Bu, kısmi integrasyondur.
2. $\mathbf{M}(T) = 1$ olur, $\lVert T \rVert$, $0$'daki nokta kütlesidir ve $\partial T(f) = \frac{\partial f}{\partial x}(0)$. Sınırın kütlesi sonsuzdur, çünkü $|f| \le 1$ türev için bir sınır vermez.
3. $\vec{T}$ alanı yalnızca bir Borel dönüşümüdür ve en iyi kovektör noktadan noktaya sıçrayabilir. Supremumdaki form ise pürüzsüzdür. Bu yüzden ispat, kompakt kümeler üzerinde en iyiye yakın sabit kovektörler alır.
:::

::: answer chk:curr-pushforward
1. Üst yarım çember $(1, 0)$'dan $(-1, 0)$'a gider, alt yarım çember geri döner. Görüntüler $[\![(1, 0), (-1, 0)]\!]$ ve $[\![(-1, 0), (1, 0)]\!]$ olur, toplamları $0$'dır. Ayrıca $f_\#[\![D]\!] = 0$ olur, çünkü bir doğruya giden bir dönüşüm için bir $2$-formun $f^*$ geri çekmesi $0$'dır. Demek ki $f_\#[\![S]\!] = \partial f_\#[\![D]\!] = 0$.
2. $T$, $Q$ ve $\partial T$ işaret değiştirir. Bu yüzden @eq:curr-homotopy eşitliğinin bütün terimleri işaret değiştirir ve $Q$'nun yönlendirmesi saat yönünün tersinedir.
3. Yarıçapı $R$ olan çember ve merkezi için: $\frac{R}{2} \cdot 2 \pi R = \pi R^2$ alandır, dolayısıyla eşitlik vardır. Kenarı $2$ olan kare için: $R = \sqrt2$ ve $\frac{\sqrt2}{2} \cdot 8 = 4 \sqrt2 > 4$. Eşitlik yoktur.
:::

::: answer chk:curr-normal
1. $u$, $0$'da $1$, $1$'de $1$ ve $3$'te $-2$ kadar sıçrar. Bu yüzden sınır $-[\![0]\!] - [\![1]\!] + 2 [\![3]\!]$ olur ve kütlesi $4$'tür.
2. $T = 0$. @cor:curr-constancy gereğince $T = c [\![\mathbb{R}^2]\!]$ olur ve destek yalnızca $c = 0$ için kompakttır.
3. Evet. $S$ çemberi için $[\![S]\!]$ akımı normaldir, $\mathcal{H}^1(S) = 2\pi$ sonludur ve $\lVert [\![S]\!] \rVert(S) = 2\pi > 0$. Demek ki $\mathcal{H}^m(A) < \infty$ yeterli değildir.
:::

::: answer chk:curr-integral
1. $E$, yedi ayrıtın birleşimidir. $p$'den $q$'ya giden doğru parçası üzerinde $\theta = 3$, öbür altısı üzerinde $\theta = 1$ olur. $\tau$; $q - p$'nin, $r_i - q$'nun ve $p - r_i$'nin birim vektörüdür.
2. Normaldir; birim çember için kütlesi $\pi$, sınırı $0$'dır. İntegral akım değildir, çünkü $\theta = \frac12$ bir tam sayı değildir ve $\theta$ hemen her yerde biriciktir.
3. $y$'nin üstündeki iki nokta üzerinden toplam. Görüntülerinin yönlendirmeleri terstir, bu yüzden toplam $1 - 1 = 0$ olur.
:::

::: answer chk:curr-slicing
1. $0 < r < 1$ için $\langle T, f, r \rangle = [\![(r, 0), (0, r)]\!]$ olur: dış normal $\frac{1}{\sqrt2}(1, 1)$'dir ve sınır saat yönünün tersine dolaşır. Kütle $r \sqrt2$'dir. Simetri gereğince $1 < r < 2$ için $(2 - r) \sqrt2$ olur. İntegral $\sqrt2$'dir ve $L \, \mathbf{M}(T) = \sqrt2 \cdot 1$. Eşitlik vardır.
2. $0$. Bu durumda $T \llcorner \{f \le r\} = T$ olur ve her iki terim de $\partial T$'dir.
3. Bütün dilim işaret değiştirir, çünkü $\{f \le r\}$ ve $\{f > r\}$ için iki akımın toplamı $\partial T - \partial T = 0$'dır.
:::

::: answer chk:curr-flat-norm
1. $B = [\![D]\!]$ ile $\partial [\![D]\!] = 0 + \partial [\![D]\!]$ yazılışının maliyeti $\pi r^2$, $B = 0$'ın maliyeti $2\pi r$'dir. $r < 2$ için disk daha iyidir.
2. Ötelemenin afin homotopisi işaret farkıyla $T_j = \partial B_j$ verir; burada birim çember için @eq:curr-affine-homotopy gereğince $\mathbf{M}(B_j) \le \frac1j \cdot 2\pi$ olur. İki çember yalnızca iki noktada kesişir, bu yüzden her $j$ için $\mathbf{M}(T_j) = 4\pi$ olur ve limit de budur.
3. $u(p) = 1$ ve $u(q) = -1$. Bu yüzden $p$, $E_0$ ve $E_1$'in içindedir; $q$ ise hiçbirinin içinde değildir.
:::

::: answer chk:curr-computing
1. Karenin maliyeti $1$, dört ayrıtın maliyeti $4$'tür. Sınır boyunca $w_e = \frac14$ formunun kare çevresindeki toplamı $1$'dir. Komşu bir kare çevresinde toplam mutlak değerce en çok $\frac14$'tür. Bu yüzden $\sum_e T_e w_e = 1$ olur ve en küçük maliyet $1$'dir.
2. Izgaradaki bir $B$ zinciri bir $B$ akımıdır ve $T - \partial B$ bir $A$ akımıdır. Maliyet $\mathbf{M}(A) + \mathbf{M}(B)$'dir ve $\mathbf{F}(T)$, daha çok ikili üzerinden alınan infimumdur.
3. Dıştan $s$'ye giden yayın her iki yönde de yeri vardır ve kazancı $0$'dır. Bu yüzden $p(s) \ge p(\text{dış})$ ve $p(\text{dış}) \ge p(s)$ olur, dolayısıyla $B_s = p(\text{dış}) - p(s) = 0$.
:::

## Alıştırmalar

::: solution exr:curr-triple-segment
$\partial T = 3 [\![q]\!] - 3 [\![p]\!]$, $\mathbf{M}(T) = 3 \cdot 2 = 6$ ve $\mathbf{M}(\partial T) = 6$. $r$, doğru parçasının dışında bir nokta olsun. $2 [\![p, q]\!] + [\![p, r]\!] + [\![r, q]\!]$ akımının sınırı aynıdır ve kütlesi $4 + |p - r| + |r - q| > 6$'dır. Sınırı bu olan hiçbir $R$ akımının kütlesi $6$'dan küçük değildir. $e = \frac{q - p}{2}$ ve $f(x) = x \cdot e$ olsun; $R$'nin desteği kompakt ise $f$ uzakta kesilsin. O zaman $R(df) = \partial R(f) = 3 (f(q) - f(p)) = 6$ ve $|df| = 1$ olur.
:::

::: solution exr:curr-boundary-twice
$m \ge 2$ ve $\omega \in \mathcal{D}^{m-2}(U)$ için $\partial \partial T(\omega) = \partial T(d\omega) = T(dd\omega) = 0$ olur. $m \le 1$ için $\partial \partial T$ akımı tanım gereği $0$'dır. $V = U \setminus \operatorname{supp} T$ olsun ve $\omega \in \mathcal{D}^{m-1}(U)$ formunun desteği $V$'nin içinde olsun. O zaman $d\omega$'nın desteği de $V$'nin içindedir, dolayısıyla $\partial T(\omega) = T(d\omega) = 0$. Demek ki $V$, $\partial T$'nin üzerinde sıfır olduğu en büyük açık kümenin içindedir ve $\operatorname{supp} \partial T \subset \operatorname{supp} T$ olur.
:::

::: solution exr:curr-half-discs
$D^+$'nın sınırı, saat yönünün tersine dolaşılan üst yarım çember ile $(-1, 0)$'dan $(1, 0)$'a giden çaptır. $D^-$'nin sınırı, alt yarım çember ile $(1, 0)$'dan $(-1, 0)$'a giden çaptır. Bu yüzden $\mathbf{M}(T^+) = \mathbf{M}(T^-) = \pi + 2$. Toplamda çaplar birbirini götürür: $T^+ + T^- = [\![S]\!]$ olur ve kütlesi $2\pi$'dir. Farkta çapın katlılığı $2$'dir ve yarım çemberler örtüşmez. Bu yüzden $\mathbf{M}(T^+ - T^-) = \pi + \pi + 2 \cdot 2 = 2\pi + 4$.
:::

::: solution exr:curr-comass-one-form
$m = 1$ için kokütle Öklid normudur, bu yüzden $\lVert \omega(x, y) \rVert = \sqrt{x^2 + y^2}$. Bu değer $D$ üzerinde en çok $1$'dir. $\gamma \colon [0, \ell] \to D$, $|\gamma'| = 1$ olan kapalı bir eğri olsun. O zaman $\big| \int \omega \big| \le \int_0^\ell \lVert \omega(\gamma) \rVert \, |\gamma'| \, ds \le \ell$ olur.

Eşitlik için hemen her $s$ için $\lVert \omega(\gamma(s)) \rVert = 1$ olması gerekir; dolayısıyla eğri $S$ üzerindedir ve $\gamma'$ ya hemen her $s$ için $(-y, x)$ birim vektörüdür ya da hemen her $s$ için onun ters işaretlisidir. Demek ki $\gamma$, $S$'nin çevresini $1$ hızıyla bir yönde dolaşır. Bir kez dolaşılan ve eşitliği sağlayan bir eğri, iki yönlendirmesinden biriyle $S$'dir ve $\int \omega = \pm 2\pi$ olur.
:::

::: solution exr:curr-comass-four
Parçaları $\mathbb{R}^2$'de olmak üzere $v = (v', v'')$ ve $w = (w', w'')$ yazın. O zaman $\varphi(v, w) = \lambda \det(v', w') + \mu \det(v'', w'')$ olur ve düzlemde $|\det(a, b)| \le |a| |b|$ geçerlidir. Ortonormal $v, w$ için şu geçerlidir:
$$ \varphi(v, w) \le \lambda |v'| |w'| + \mu |v''| |w''| \le \lambda \big( |v'| |w'| + |v''| |w''| \big) \le \lambda |v| |w| = \lambda . $$
$e_1, e_2$ düzlemi $\lambda$ değerini verir, bu yüzden kokütle budur.

Eşitlik olsun. Son adımda, yani Cauchy ve Schwarz eşitsizliğinde, eşitlik için $|v'| = |w'|$ ve $|v''| = |w''|$ gerekir, çünkü her iki ikili de $\mathbb{R}^2$'nin birim vektörüdür. $\lambda > \mu$ için ikinci adım $|v''| |w''| = 0$ gerektirir, dolayısıyla $v'' = w'' = 0$. Düzlem, bu yönlendirmeyle $e_1, e_2$ düzlemidir. $\lambda = \mu$ için ilk adım $\det(v', w') = |v'| |w'|$ ve $\det(v'', w'') = |v''| |w''|$ gerektirir. Bu yüzden $w'$, $v'$'nün saat yönünün tersine bir dik açı kadar döndürülmüşüdür ve $w''$, $v''$'nün aynı biçimde döndürülmüşüdür. Bu, @ex:curr-two-planes içindeki $J$ ile $w = Jv$ demektir. Öte yandan $w = Jv$, her $v$ birim vektörü için $\lambda$ değerini verir. Düzlemler karmaşık doğrulardır.
:::

::: solution exr:curr-infinite-mass
1. $T$ doğrusaldır ve bütün türevlerle birlikte $g_j \to g$ olması $g_j'(0) \to g'(0)$ verir. $\psi \in C_c^\infty(\mathbb{R})$, $|\psi| \le 1$ ve $\psi'(0) = c > 0$ olsun. $g_j(x) = \psi(jx)$ fonksiyonları $|g_j| \le 1$ ve $T(g_j \, dx) = jc \to \infty$ koşullarını sağlar. Bu yüzden $\mathbf{M}(T) = \infty$. Bir $f$ fonksiyonu için $\partial T(f) = T(f' \, dx) = f''(0)$ olur.
2. $T_j(g \, dx) = j \big( g(\tfrac1j) - g(0) \big)$ olsun. O zaman $T_j(g \, dx) \to g'(0)$ ve $\mathbf{M}(T_j) = 2j$ olur. @eq:curr-lsc gereğince böyle her dizi için $\liminf_j \mathbf{M}(T_j) = \infty$ olur. Bu yüzden $\mathbf{M}(T_j) \to \infty$.
:::

::: solution exr:curr-semicontinuity
1. @prop:curr-finite-mass gereğince açık $V$ için $\lVert T \rVert(V) = \mathbf{M}_V(T)$ olur ve iddia @eq:curr-lsc ile aynıdır. @fig:curr-opening içindeki $T_j$ çemberleri için limit $0$'dır ve her $j$ için $\mathbf{M}(T_j) = 2\pi$ olur.
2. $\mathbf{M}(T) = 0$ ise iddia açıktır. $K \subset U$ kompakt olsun. $U \setminus K$ için madde 1 gereğince şu geçerlidir:
$$ \limsup_j \lVert T_j \rVert(K) = \limsup_j \big( \mathbf{M}(T_j) - \lVert T_j \rVert(U \setminus K) \big) \le \mathbf{M}(T) - \lVert T \rVert(U \setminus K) = \lVert T \rVert(K) . $$
$f \in C_c(U)$, $f \ge 0$ ve maksimumu $M > 0$ olsun. @prop:fub-layer-cake gereğince $\int f \, d\lVert T_j \rVert = \int_0^M \lVert T_j \rVert(\{f > t\}) \, dt$. $\{f > t\}$ kümesi açıktır. Bu yüzden madde 1 ve @thm:mct-fatou birlikte $\int f \, d\lVert T \rVert \le \liminf_j \int f \, d\lVert T_j \rVert$ verir.

$\{f > t\}$ ve $\{f \ge t\}$ kümelerinin farkı $\{f = t\}$'dir ve bunun ölçüsü en çok sayılabilir sayıda $t$ için pozitiftir. Bu yüzden $\int f \, d\lVert T_j \rVert = \int_0^M \lVert T_j \rVert(\{f \ge t\}) \, dt$ olur ve $\{f \ge t\}$ kümesi $t > 0$ için kompakttır. Büyük $j$ için $a_j(t)$ integrandları en çok $C = \mathbf{M}(T) + 1$'dir. Bu yüzden $C - a_j$ için @thm:mct-fatou, $\limsup_j \int f \, d\lVert T_j \rVert \le \int f \, d\lVert T \rVert$ verir. $C_c(U)$'daki her fonksiyon, $C_c(U)$'da $f \ge 0$ olan iki fonksiyonun farkıdır.
:::

::: solution exr:curr-constant-map
1. $m \ge 1$ için her $f^*\omega$ geri çekmesi $0$'dır, bu yüzden $f_\# T = 0$. $m = 0$ ve bir $\omega$ fonksiyonu için $f^*\omega$, $\omega(c)$ sabitidir. Bu yüzden $f_\# T(\omega) = T(\omega(c)) = \omega(c) \, T(1)$ ve $f_\# T = T(1) \, [\![c]\!]$ olur.
2. $f^*\omega(x)(v_1, \dots, v_m) = \omega(f(x))(Df(x) v_1, \dots, Df(x) v_m)$. $m$ tane $Df(x) v_i$ vektörü doğrusal bağımlıdır, bu yüzden değer $0$'dır. Demek ki $f^*\omega = 0$ ve $f_\# T = 0$.
3. @prop:curr-lipschitz-image gereğince $f_\# T$, desteği $K = f(\operatorname{supp} T)$ kompakt kümesinin içinde olan normal bir akımdır. $\mathcal{H}^m(K) = 0$ olduğundan @thm:curr-absolute, $\lVert f_\# T \rVert(K) = 0$ verir. Ölçünün desteğin dışında kütlesi yoktur. Bu yüzden $f_\# T = 0$.
:::

::: solution exr:curr-cone-circle
*Tepe noktası $0$.* $(t, \theta) \mapsto t(\cos\theta, \sin\theta, 0)$ dönüşümü, diskin yönlendirmesiyle, diskin kutupsal koordinatlarda bir parametrizasyonudur. Bu yüzden $x_3 = 0$ düzlemindeki bir akım olarak $C_0(T) = [\![D]\!]$ olur ve kütle $\pi$'dir. Sınır $\frac{1}{2} \cdot 2\pi = \pi$'dir, yani eşitlik vardır.

*Tepe noktası $(0, 0, h)$.* Akım, kenarı çember olan koninin yüzeyidir. $a$'dan çemberin noktalarına giden doğru parçalarının uzunluğu $\sqrt{1 + h^2}$'dir ve bunlar çemberin teğetine ortogonaldir. Bu yüzden $t$ ve $\theta$ ile verilen parametrizasyonun alan çarpanı $t \sqrt{1 + h^2}$, alan da $\pi \sqrt{1 + h^2}$ olur. Sınır $\frac{\sqrt{1 + h^2}}{2} \cdot 2\pi$'dir, yani eşitlik vardır.

*Tepe noktası $(\frac12, 0, 0)$.* Bütün doğru parçaları düzlemin içindedir, bu yüzden $C_a(T)$ düzlemin kompakt destekli ve sınırı $T$ olan bir akımıdır. $C_a(T) - [\![D]\!]$ akımının sınırı $0$'dır. @cor:curr-constancy gereğince bu akım $[\![\mathbb{R}^2]\!]$'nin bir katıdır ve desteği kompakt olduğu için $0$'dır. Demek ki $C_a(T) = [\![D]\!]$ olur ve kütlesi $\pi$'dir. $R = \frac32$ ile elde edilen sınır $\frac{3\pi}{2}$'dir ve bu daha büyüktür.
:::

::: solution exr:curr-circle-constancy
1. @prop:curr-finite-mass gereğince $T(g\eta) = \int g \, \langle \eta, \vec{T} \rangle \, d\lVert T \rVert$. Ölçü $S$ üzerinde yaşar ve orada $g = 0$'dır. Bu yüzden $T(g \eta) = 0$. Bir $\varphi$ fonksiyonu için $0 = \partial T(g \varphi) = T(\varphi \, dg) + T(g \, d\varphi) = T(\varphi \, dg)$ olur. Burada $T(\omega)$'nın bütün pürüzsüz formlar için tanımlı olduğunu kullanırız, çünkü $S$ kompakttır.
2. Madde 1 gereğince bütün $\varphi$ için $\int \varphi \, \langle dg, \vec{T} \rangle \, d\lVert T \rVert = 0$ olur, bu yüzden hemen her yerde $\langle dg, \vec{T} \rangle = 0$'dır. $S$ üzerinde $dg = 2x \, dx + 2y \, dy \ne 0$ olduğundan $\vec{T}$ birim vektörü, $t = (-y, x)$ olmak üzere $\pm t$'dir. Bu yüzden $T(\omega) = \int_S \langle \omega, t \rangle \, d\sigma$ olur; burada $\sigma = \langle \vec{T}, t \rangle \, \lVert T \rVert$ işaretli ölçüsündeki çarpan hemen her yerde $1$ ya da $-1$'dir.

$b(\theta)$ çember üzerinde pürüzsüz bir fonksiyon, $f$ de $\mathbb{R}^2$ üzerinde, $S$ yakınında $f = b(\theta)$ olan pürüzsüz bir fonksiyon olsun. O zaman $S$ üzerinde $\langle df, t \rangle = b'(\theta)$ ve $0 = \partial T(f) = \int_S b' \, d\sigma$ olur. $a$, çember üzerinde ortalaması $\bar{a}$ olan pürüzsüz bir fonksiyon olsun. O zaman pürüzsüz ve periyodik bir $b$ için $a - \bar{a} = b'$ olur. Bu yüzden şu geçerlidir:
$$ \int_S a \, d\sigma = \bar{a} \, \sigma(S) = c \int_0^{2\pi} a \, d\theta \qquad \text{burada } c = \frac{\sigma(S)}{2\pi} . $$
Demek ki $\sigma = c \, \mathcal{H}^1 \llcorner S$ ve $T = c \, [\![S]\!]$.

3. $\partial R$ akımının desteği $S$'nin içindedir ve $\partial \partial R = 0$'dır. $\eta = -y \, dx + x \, dy$ olsun. Madde 1 gereğince $[\![S]\!]$'nin bir katı $g \eta$ üzerinde $0$'dır. Ama $d(g\eta) = dg \wedge \eta + g \, d\eta$ olur ve bu, $S$ üzerinde $(2x \, dx + 2y \, dy) \wedge (-y \, dx + x \, dy) = 2(x^2 + y^2) \, dx \wedge dy = 2 \, dx \wedge dy$'dir. Bu yüzden $\partial R(g \eta) = 2 \cdot 2\pi \ne 0$ olur ve $\partial R$, $[\![S]\!]$'nin bir katı değildir. Kütlesi sonsuzdur.
:::

::: solution exr:curr-two-points
$T = [\![q]\!] - [\![p]\!]$ olsun. $B = [\![p, q]\!]$ ve $A = 0$ ile $\mathbf{F}(T) \le d$ elde ederiz. $B = 0$ ile $\mathbf{F}(T) \le \mathbf{M}(T) = 2$ elde ederiz.

Alt sınır için $a = \min(1, \frac d2)$ ve $f(x) = \max(a - |x - q|, 0) - \max(a - |x - p|, 0)$ olsun. İki parça, $q$ ve $p$ çevresindeki, içleri kesişmeyen yuvarlar üzerinde yaşar. $|f| \le a \le 1$ olur. Her parçanın Lipschitz sabiti $1$'dir. Bu yüzden $f(x)$ ve $f(y)$ ters işaretli değilse $|f(x) - f(y)| \le |x - y|$ olur. $f(x) > 0 > f(y)$ ise $f(x) - f(y) = 2a - |x - q| - |y - p| \le d - |x - q| - |y - p| \le |x - y|$ olur. $f_\varepsilon$, $f$'nin yumuşatmaları olsun. Bunlar pürüzsüz ve kompakt desteklidir; $|f_\varepsilon| \le 1$ ve $|df_\varepsilon| \le 1$ sağlanır. @eq:curr-flat-bound gereğince $\mathbf{F}(T) \ge T(f_\varepsilon) \to f(q) - f(p) = 2a = \min(2, d)$.
:::

::: solution exr:curr-segment-slices
Doğru parçası üzerinde $f(x_1, 1) = \sqrt{x_1^2 + 1}$ olur ve değerleri $1$ ile $\sqrt5$ arasındadır. $r < 1$ için ve $r > \sqrt5$ için dilim $0$'dır. $1 < r < \sqrt5$ için $s = \sqrt{r^2 - 1}$ olsun. O zaman $T \llcorner \{f \le r\} = [\![(-s, 1), (s, 1)]\!]$ olur ve $T$'nin uçları $\{f \le r\}$ kümesine ait değildir. Bu yüzden şu geçerlidir:
$$ \langle T, f, r \rangle = [\![(s, 1)]\!] - [\![(-s, 1)]\!] , \qquad \int \mathbf{M}(\langle T, f, r \rangle) \, dr = 2 (\sqrt5 - 1) \approx 2.47 . $$
Burada $L = 1$ ve $\mathbf{M}(T) = 4$'tür, bu yüzden @thm:curr-slicing $4$ sınırını verir. Doğru parçası boyunca gradyan $|\nabla^E f| = \frac{|x_1|}{\sqrt{x_1^2 + 1}}$'dir ve @prop:curr-integral-slices şunu verir:
$$ \int_{-2}^2 \frac{|x_1|}{\sqrt{x_1^2 + 1}} \, dx_1 = 2 \Big[ \sqrt{x_1^2 + 1} \Big]_0^2 = 2 (\sqrt5 - 1) . $$
Yönlendirme de uyuşur: $(s, 1)$'de fonksiyon $T$'nin yönünde artar, bu da $+$ işaretini verir; $(-s, 1)$'de ise azalır.
:::

::: solution exr:curr-not-rectifiable
@prop:curr-finite-mass gereğince $\lVert T \rVert$, Lebesgue ölçüsünün $|X|$ katıdır, bu yüzden $\mathbf{M}(T) = \int |X| \, dx$. Bir $f$ fonksiyonu için $\partial T(f) = \int \langle df, X \rangle \, dx = - \int f \operatorname{div} X \, dx$ olur. Demek ki $\partial T$, $-\operatorname{div} X$'e karşı integral almaktır ve $\mathbf{M}(\partial T) = \int |\operatorname{div} X| \, dx < \infty$. Bu yüzden $T$ normaldir.

$T$ doğrultulabilir ise $\lVert T \rVert$, $\mathcal{H}^1(E) < \infty$ olan bir $E$ kümesi üzerinde yaşar. Böyle bir kümenin Lebesgue ölçüsü $0$'dır. Bu yüzden $\mathbf{M}(T) = \int_E |X| \, dx = 0$ ve $X = 0$ olur.

$\varphi \in C_c^\infty(\mathbb{R}^2)$, $|x|$'in bir fonksiyonu ve $\varphi \ne 0$ olsun; $X(x, y) = \varphi \cdot (-y, x)$ alalım. $\varphi$'nin $(-y, x)$ yönündeki türevi $0$'dır, $\operatorname{div} (-y, x)$ de öyle. Bu yüzden $\operatorname{div} X = 0$ ve $\partial T = 0$. Bu akım, $0$ çevresindeki çemberlerin katlarının bir integralidir.
:::

::: solution exr:curr-grid-loops
1. Kareyi doldurmanın maliyeti $s^2$, $B = 0$'ın maliyeti $4s$'dir. Alt sınır için karenin merkezini orijine koyun. $c = \min(\frac12, \frac2s)$ olsun ve $\kappa(t)$, $[-1, 1]$ içinde $ct$'ye en yakın sayı olsun. $y$ yüksekliğinde $e_1$ yönündeki bir ayrıt $w_e = -\kappa(y)$ değerini, $x$ konumunda $e_2$ yönündeki bir ayrıt $w_e = \kappa(x)$ değerini alır. Bu yüzden $|w_e| \le 1$ olur. Köşeleri $(x, y)$ ve $(x + 1, y + 1)$ olan karenin çevresinde toplam şudur:
$$ -\kappa(y) + \kappa(x + 1) + \kappa(y + 1) - \kappa(x) , $$
ve bu toplam $0$ ile $2c \le 1$ arasındadır. Demek ki $w$ izinlidir. $T$'nin her ayrıtında $T$ boyunca değer $\kappa(\frac s2) = \min(\frac{cs}{2}, 1) = \min(\frac s4, 1)$'dir. Bu yüzden $\sum_e T_e w_e = 4s \cdot \min(\frac s4, 1) = \min(s^2, 4s)$.

2. Program $28$ verir. Minimal zincir, deliğin dört karesi üzerinde $B = -1$ ve başka her yerde $0$'dır. Yani uzunluğu $24$ olan dış ilmek korunur ve delik $4$ maliyetle doldurulur. Halkayı doldurmanın maliyeti $36 - 4 = 32$ olurdu, her şeyi korumanın maliyeti de $24 + 8 = 32$'dir.
:::

::: solution exr:curr-zigzag
Her diş, tabanı $\frac1k$ ve yüksekliği $\frac{1}{2k}$ olan bir üçgendir. Grafiğin uzunluğu $\sqrt2$'dir. $T = [\![(0, 0), (1, 0)]\!]$ olsun ve $B_k$, grafik ile doğru parçası arasındaki bölge olsun; yönlendirmesi $\partial [\![B_k]\!] = T - T_k$ olacak biçimde seçilsin. Alan $k \cdot \frac12 \cdot \frac1k \cdot \frac{1}{2k} = \frac{1}{4k}$'dir. Bu yüzden $\mathbf{F}(T_k - T) \le \frac{1}{4k}$ ve $T_k \to T$ olur.

$f \in C_c(\mathbb{R}^2)$ olsun ve $\zeta_k$, grafiği $\gamma_k$ olan fonksiyon olsun. O zaman $\int f \, d\lVert T_k \rVert = \int_0^1 f(x, \zeta_k(x)) \sqrt2 \, dx \to \sqrt2 \int_0^1 f(x, 0) \, dx$ olur. Bu yüzden $\lVert T_k \rVert$, $\sqrt2 \, \lVert T \rVert$'ye zayıf yıldız yakınsar. $T$ akımının kütlesi $1$'dir. Demek ki ölçülerin zayıf yıldız limiti $\lVert T \rVert$'den büyüktür. $\frac{1}{\sqrt2}(1, \pm 1)$ yönlerinin düşey parçaları limitte birbirini götürür.
:::

::: solution exr:curr-product-mass
*Normlar.* $\omega \in \Lambda^{m+1}(\mathbb{R} \times \mathbb{R}^n)$, $\lVert \omega \rVert \le 1$ olsun ve $\beta \in \Lambda^m \mathbb{R}^n$, $\langle \beta, \zeta \rangle = \langle \omega, \partial_t \wedge \zeta \rangle$ kovektörü olsun. $\mathbb{R}^n$'nin basit bir $\zeta$ birim $m$-vektörü için $\partial_t \wedge \zeta$, basit bir birim $(m+1)$-vektördür. Bu yüzden $\lVert \beta \rVert \le 1$ ve $\langle \omega, \partial_t \wedge \xi \rangle = \langle \beta, \xi \rangle \le \lVert \xi \rVert$ olur. Bu, $\lVert \partial_t \wedge \xi \rVert \le \lVert \xi \rVert$ verir. Öbür eşitsizlik için $\varphi \in \Lambda^m \mathbb{R}^n$, $\lVert \varphi \rVert \le 1$ ve $\langle \varphi, \xi \rangle = \lVert \xi \rVert$ olsun. $\varphi$'nin $\mathbb{R} \times \mathbb{R}^n$'ye geri çekmesinin kokütlesi, @prop:curr-comass-rules içindeki madde 5 gereğince en çok $1$'dir. Madde 4 gereğince $\lVert dt \wedge \varphi \rVert \le 1$ olur. Ayrıca $\langle dt \wedge \varphi, \partial_t \wedge \xi \rangle = \langle \varphi, \xi \rangle$ olur, çünkü $\xi$'deki vektörlerin $\partial_t$ yönünde parçası yoktur. Bu yüzden $\lVert \partial_t \wedge \xi \rVert \ge \lVert \xi \rVert$.

*Akımlar.* @eq:curr-product eşitliğindeki gibi $\omega = \alpha_t + dt \wedge \beta_t$ olsun. O zaman $\xi \in \Lambda_m \mathbb{R}^n$ için $\langle \omega, \partial_t \wedge \xi \rangle = \langle \beta_t, \xi \rangle$ olur ve şu geçerlidir:
$$ ([\![0, 1]\!] \times T)(\omega) = \int_0^1 \int \langle \beta_t, \vec{T} \rangle \, d\lVert T \rVert \, dt = \int \langle \omega, \partial_t \wedge \vec{T} \rangle \, d \big( \mathcal{L}^1 \llcorner [0, 1] \times \lVert T \rVert \big) . $$
Burada $\mathcal{L}^1$, $\mathbb{R}$ üzerindeki Lebesgue ölçüsüdür. $\partial_t \wedge \vec{T}$ alanının kütle normu hemen her yerde $1$'dir. @prop:curr-finite-mass içindeki biriciklik gereğince çarpım ölçüsü kütle ölçüsüdür. Toplam kütlesi $\mathbf{M}(T)$'dir.
:::

::: solution exr:curr-lean
Mathlib'in dış türevi `extDeriv`'dir. `extDeriv_extDeriv` lemması, $C^2$ sınıfından bir forma iki kez uygulandığında bunun $0$ olduğunu söyler; `extDeriv_add` ise onun bir noktadaki toplam kuralıdır. Geri kalanı, doğrusal bir dönüşümün $0$'ı $0$'a ve toplamları toplamlara götürmesidir.

```lean
import Mathlib.Analysis.Calculus.DifferentialForm.Basic

variable {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {k : ℕ}

/-- The boundary of a function `T` of `(k+1)`-forms, a function of `k`-forms. -/
noncomputable def boundary (T : (E → E [⋀^Fin (k + 1)]→L[ℝ] ℝ) → ℝ)
    (ω : E → E [⋀^Fin k]→L[ℝ] ℝ) : ℝ :=
  T (extDeriv ω)

/-- The boundary of the boundary of a linear functional is `0` on forms of class `C^2`. -/
theorem boundary_boundary (T : (E → E [⋀^Fin (k + 1 + 1)]→L[ℝ] ℝ) →ₗ[ℝ] ℝ)
    {ω : E → E [⋀^Fin k]→L[ℝ] ℝ} (hω : ContDiff ℝ 2 ω) :
    boundary (boundary T) ω = 0 := by
  have h : extDeriv (extDeriv ω) = 0 :=
    extDeriv_extDeriv hω (by simp)
  simp only [boundary]
  rw [h, map_zero]

/-- The boundary of a linear functional is additive on differentiable forms. -/
theorem boundary_add (T : (E → E [⋀^Fin (k + 1)]→L[ℝ] ℝ) →ₗ[ℝ] ℝ)
    {ω η : E → E [⋀^Fin k]→L[ℝ] ℝ}
    (hω : Differentiable ℝ ω) (hη : Differentiable ℝ η) :
    boundary T (ω + η) = boundary T ω + boundary T η := by
  have h : extDeriv (ω + η) = extDeriv ω + extDeriv η := by
    funext x
    exact extDeriv_add (hω x) (hη x)
  simp only [boundary]
  rw [h, map_add]
```
:::

::: solution exr:curr-flat-duality
$\sigma$ supremum olsun. @eq:curr-flat-bound gereğince $\sigma \le \mathbf{F}(T)$. $\mathbf{F}(T) \le \sigma$ olduğunu gösterelim.

*Genişletme.* $X$, $\mathbb{R}^n$ üzerinde sonsuzda sıfıra giden sürekli bir $m$-form ile sürekli bir $(m+1)$-formdan oluşan $(\alpha, \beta)$ ikililerinin, $\max(\sup \lVert \alpha \rVert, \sup \lVert \beta \rVert)$ normuyla uzayı olsun. $\omega \in \mathcal{D}^m(\mathbb{R}^n)$ olmak üzere $(\omega, d\omega)$ ikililerinin alt uzayında $\ell(\omega, d\omega) = T(\omega)$ fonksiyoneli doğrusaldır ve $|\ell|$ en çok normun $\sigma$ katıdır. @thm:hahn-norming gereğince bu fonksiyonel aynı sınırla $X$'e genişler. $A(\alpha) = \ell(\alpha, 0)$ ve $B(\beta) = \ell(0, \beta)$ koyun. Kompakt destekli pürüzsüz formlar üzerinde bunlar sonlu kütleli akımlardır ve şu geçerlidir:
$$ T(\omega) = A(\omega) + B(d\omega) = (A + \partial B)(\omega) . $$
$\varepsilon > 0$ verildiğinde $\sup \lVert \alpha \rVert \le 1$, $\sup \lVert \beta \rVert \le 1$, $A(\alpha) \ge \mathbf{M}(A) - \varepsilon$ ve $B(\beta) \ge \mathbf{M}(B) - \varepsilon$ olan $\alpha$ ve $\beta$ alın. $(\alpha, \beta)$ ikilisinin normu en çok $1$'dir, bu yüzden $\mathbf{M}(A) + \mathbf{M}(B) - 2\varepsilon \le \ell(\alpha, \beta) \le \sigma$. Demek ki $\mathbf{M}(A) + \mathbf{M}(B) \le \sigma$.

*Kompakt destekler.* $R > 0$ olsun ve $\chi \in C_c^\infty(\mathbb{R}^n)$; $0 \le \chi \le 1$, $|d\chi| \le \frac1R$ ve $\operatorname{supp} T$ yakınında $\chi = 1$ koşullarını sağlasın. Böyle bir $\chi$ vardır: büyük bir yuvarın dışında $2R$ kadar bir uzaklık boyunca $1$'den $0$'a insin. O zaman şu geçerlidir:
$$ T(\omega) = T(\chi \omega) = A(\chi \omega) + B(d\chi \wedge \omega) + B(\chi \, d\omega) . $$
Bu yüzden $A' = A \llcorner \chi + B \llcorner d\chi$ ve $B' = B \llcorner \chi$ olmak üzere $T = A' + \partial B'$ olur. Her ikisinin de desteği kompakttır. @prop:curr-comass-rules içindeki madde 4 gereğince $\mathbf{M}(A') + \mathbf{M}(B') \le \mathbf{M}(A) + \frac1R \mathbf{M}(B) + \mathbf{M}(B) \le (1 + \frac1R) \sigma$. Demek ki her $R$ için $\mathbf{F}(T) \le (1 + \frac1R) \sigma$ ve $\mathbf{F}(T) \le \sigma$ olur.
:::
