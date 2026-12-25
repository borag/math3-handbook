---
title: Kalibrasyonlar
source: content/N20-geometric-measure-theory/09-federer-fleming/08-fefl-calibrations.md
source_hash: "5bb0849d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:fefl-plateau bir en küçük yapan akım verir ama onu göstermez. Burada verilen bir yüzeyden başlıyoruz ve aynı sınıra sahip başka hiçbir yüzeyin daha küçük alanı olmadığını ispatlıyoruz. İspat için bir diferansiyel form gerekir ve bu form yüzeyi bütün rakipleriyle aynı anda karşılaştırır.

::: definition def:fefl-calibration (Kalibrasyon)
$1 \le m \le n$ olsun. $\mathbb{R}^n$ üzerinde, kokütlesi her noktada en çok $1$ olan kapalı ve pürüzsüz bir $m$-form $\phi$'ye **kalibrasyon** (calibration) denir. Boyutu $m$ olan, kompakt destekli ve sonlu kütleli bir $T$ akımı $T(\phi) = \mathbf{M}(T)$ eşitliğini sağlıyorsa, $T$'ye $\phi$ için **kalibre edilmiş akım** (calibrated current) denir.
:::

Her zaman $T(\phi) = \int \langle \phi, \vec{T} \rangle \, d\lVert T \rVert \le \mathbf{M}(T)$ olur. Bu yüzden $T$ ancak ve ancak $\lVert T \rVert$ için hemen her yerde $\langle \phi, \vec{T} \rangle = 1$ ise kalibre edilmiştir.

::: proposition prop:fefl-calibration (Kalibre edilmiş akımların kütlesi en küçüktür) {lean="none: Mathlib has no currents and no comass"}
$T$, $\phi$ için kalibre edilmiş, boyutu $m \ge 1$ olan bir akım olsun. $T'$, sonlu kütleli, kompakt destekli ve $\partial T' = \partial T$ koşulunu sağlayan bir akım olsun. O zaman $\mathbf{M}(T) \le \mathbf{M}(T')$ olur; eşitlik ancak ve ancak $T'$ de $\phi$ için kalibre edilmiş ise geçerlidir. Özel olarak, kalibre edilmiş bir integral akım kütleyi en küçükler.
:::

::: proof
@cor:curr-cone gereğince $T' - T$ devri, kompakt destekli bir $R$ akımının sınırıdır. $d\phi = 0$ olduğundan $(T' - T)(\phi) = R(d\phi) = 0$ olur. Buna göre
$$ \mathbf{M}(T) = T(\phi) = T'(\phi) \le \mathbf{M}(T') , $$ {#eq:fefl-calibration}
ve son iki sayı ancak ve ancak $T'$ kalibre edilmiş ise eşittir.
:::

@fig:fefl-calibration içinde düz bir disk, üzerindeki bir kubbeyle karşılaştırılıyor.

::: figure fig:fefl-calibration {fig=n20-fefl-calibration width=0.95}
Aynı sınıra sahip düz bir disk ile bir kubbenin yandan görünüşü ve bir kalibrasyonun sabit alanı. (a) Alan, diskin birim normalidir, bu yüzden diskten geçen akı diskin yüzey alanıdır. (b) Kubbeden de aynı akı geçer, ama alan kubbeye her yerde normal değildir. Bu yüzden kubbenin yüzey alanı daha büyüktür.
:::

::: example ex:fefl-disc (Düz parçalar ve minimal grafikler)
$\mathbb{R}^3$ içindeki $x_3 = 0$ düzleminde bulunan birim disk $D$ için $T = [\![D]\!]$ olsun. Sabit form $\phi = dx^1 \wedge dx^2$ bir kalibrasyondur ve $T(\phi) = \pi$ olur. Bu yüzden disk kütleyi en küçükler. $T'$ en küçük kütleli başka bir akımsa hemen her yerde $\vec{T'} = e_1 \wedge e_2$ olur ve bir kubbenin bu özelliği yoktur.

$m = n - 1$ için bir form bir vektör alanıdır: $\phi = \sum_i (-1)^{i-1} X_i \, dx^1 \wedge \dots \widehat{dx^i} \dots \wedge dx^n$ ve $d\phi = \operatorname{div} X \, dx^1 \wedge \dots \wedge dx^n$. @prop:curr-comass-rules içindeki madde 3 gereğince kokütlesi $|X|$'tir. Buna göre bir hiperyüzeyin kalibrasyonu, diverjansı olmayan, uzunluğu en çok $1$ olan ve yüzey üzerinde birim normale eşit olan bir alandır. Pürüzsüz bir $v$ fonksiyonunun grafiği için birim normalin düşey ötelemeleri şu alanı verir:
$$ X(x, t) = \frac{(-\nabla v(x), 1)}{\sqrt{1 + |\nabla v(x)|^2}} , \qquad \operatorname{div} X = - \operatorname{div} \frac{\nabla v}{\sqrt{1 + |\nabla v|^2}} . $$
Bu alanın diverjansı ancak ve ancak $v$ minimal yüzey denklemini sağlıyor ise yoktur. $v$, $\mathbb{R}^{n-1}$ üzerinde bir çözümse, grafiğinin sınır kütlesi sonlu olan her sınırlı parçası kütleyi en küçükler.
:::

@eq:fefl-calibration gereğince kalibre edilmiş bir akım, gerçek katlılıklı akımlar arasında bile en küçük kütleye sahiptir. Bu yüzden yalnızca integral akımlar arasında en iyi olan bir integral akımın kalibrasyonu yoktur.

## Karmaşık yüzeyler

$\mathbb{C}^k = \mathbb{R}^{2k}$ üzerinde $z_j = x_j + i y_j$ koordinatlarını $(x_1, y_1, \dots, x_k, y_k)$ sırasıyla alalım. $Jv = iv$ olsun ve şunu tanımlayalım:
$$ \Omega = \sum_{j=1}^k dx^j \wedge dy^j , \qquad \Omega(v, w) = \langle Jv, w \rangle . $$ {#eq:fefl-kaehler}
Karmaşık boyutu $p$ olan bir karmaşık alt uzay $V$'nin *doğal yönlendirmesi*, bir üniter taban $u_1, \dots, u_p$ için $u_1, Ju_1, \dots, u_p, Ju_p$ ile verilir.

::: theorem thm:fefl-wirtinger (Formlar için Wirtinger eşitsizliği) {lean="none: Mathlib has the exterior powers of a module but no comass"}
$1 \le p \le k$ olsun. Ortonormal $v_1, \dots, v_{2p} \in \mathbb{C}^k$ vektörleri için
$$ \Big| \Big\langle \frac{\Omega^p}{p!} , \, v_1 \wedge \dots \wedge v_{2p} \Big\rangle \Big| \le 1 . $$ {#eq:fefl-wirtinger}
Değer ancak ve ancak vektörler bir karmaşık alt uzayı geriyor ve onun doğal yönlendirmesini taşıyor ise $1$'dir. Bu yüzden $\frac{1}{p!} \Omega^p$ bir kalibrasyondur.
:::

Bu eşitsizliğe **formlar için Wirtinger eşitsizliği** (Wirtinger's inequality for forms) denir.

::: proof
$V$ vektörlerin gerdiği uzay, $P$ de $V$ üzerine ortogonal izdüşüm olsun. $V$ üzerindeki $A = PJ$ dönüşümü $\langle Av, w \rangle = \Omega(v, w) = -\langle v, Aw \rangle$ eşitliğini sağlar. Bu yüzden $A$ ters simetriktir ve özel olarak normaldir. @cor:spec-real-normal-form ile verilen normal biçimi kullanırız. $A$'nın gerçek özdeğerleri $0$'dır ve mertebesi $2$ olan her bloğun özdeğerleri $\pm ib$'dir. $\dim V$ çift olduğundan sıfırların sayısı çifttir ve onları ikişer ikişer alırız. Böylece $V$'nin $Ae_j = \lambda_j f_j$, $Af_j = -\lambda_j e_j$ ve $\lambda_j \ge 0$ koşullarını sağlayan bir $e_1, f_1, \dots, e_p, f_p$ ortonormal tabanı vardır. Dual tabanda
$$ \Omega|_V = \sum_{j=1}^p \lambda_j \, e_j^* \wedge f_j^* , \qquad \frac{1}{p!} \Omega^p \big|_V = \lambda_1 \cdots \lambda_p \; e_1^* \wedge f_1^* \wedge \dots \wedge e_p^* \wedge f_p^* , $$
çünkü $2$-formlar değişmelidir ve $e_j^* \wedge f_j^*$ formunun karesi $0$'dır. @eq:fefl-wirtinger içindeki değer $\pm \lambda_1 \cdots \lambda_p$'dir; $v_1, \dots, v_{2p}$ yeni tabanın yönlendirmesini taşıyorsa işaret $+$ olur. Cauchy ve Schwarz eşitsizliği gereğince $\lambda_j = \langle Je_j, f_j \rangle \le |Je_j| \, |f_j| = 1$ olur. Bu, @eq:fefl-wirtinger eşitsizliğini ispatlar.

Değer $1$ ise işaret $+$'dır ve her $\lambda_j = 1$ olur. Cauchy ve Schwarz eşitsizliğindeki eşitlik $f_j = Je_j$ verir. Bu yüzden $V$ bir karmaşık alt uzaydır ve $e_j$'ler onun bir üniter tabanını oluşturur. Tersine, bir karmaşık alt uzay $V$ için $V$ üzerinde $A = J$ olur ve bir $u_1, Ju_1, \dots$ tabanı $\lambda_j = 1$ verir. $\Omega$ formunun katsayıları sabittir, bu yüzden kapalıdır.
:::

::: corollary cor:fefl-complex (Karmaşık yüzeylerin kütlesi en küçüktür) {lean="none: Mathlib has no currents"}
$T$, $\mathbb{C}^k$ içinde boyutu $2p$ olan, kompakt destekli bir integral akım olsun. $\lVert T \rVert$-hemen her noktada $\vec{T}$'nin bir karmaşık alt uzayın doğal yönlendirmesi olduğunu varsayalım. O zaman $T$ kütleyi en küçükler.
:::

Bu, bir karmaşık altmanifoldun sınır kütlesi sonlu olan her sınırlı parçasına uygulanır. Tekil noktalar bir sıfır kümesi oluşturuyorsa ve $T$ hâlâ aynı sınıra sahip bir integral akımsa, bu noktaların bir zararı olmaz.

::: example ex:fefl-cusp (En küçük alanlı tekil bir yüzey)
$t \in \mathbb{C}$ için $f(t) = (t^2, t^3)$ olsun ve $\mathbb{C}^2$ içinde $T = f_\# [\![ \{|t| \le \sigma\} ]\!]$ olsun. Görüntü $w^2 = z^3$ eğrisi üzerindedir, bkz. @fig:fefl-cusp. Dönüşüm birebirdir, çünkü $z \ne 0$ için $t = \frac wz$ olur. $t \ne 0$ için diferansiyeli karmaşık doğrusaldır ve görüntüsü $\mathbb{C} \cdot (2t, 3t^2)$'dir. Bu yüzden $T$, katlılığı $1$ olan bir integral akımdır ve @cor:fefl-complex gereğince kütleyi en küçükler.

$f$'nin Jacobi determinantı $|f'(t)|^2 = 4|t|^2 + 9|t|^4$'tür. $s = \sigma^2$ ile alan şudur:
$$ \mathbf{M}(T) = 2\pi \int_0^\sigma (4 \rho^2 + 9 \rho^4) \, \rho \, d\rho = \pi \, (2 s^2 + 3 s^3) . $$ {#eq:fefl-cusp-area}
$|f(t)|^2 = |t|^4 + |t|^6$ olduğundan, $r$ yarıçaplı yuvarın içindeki parça $s^2 + s^3 = r^2$ eşitliğine karşılık gelir. $r = 1$ için bu, $s = 0.7549$ değerini ve $\pi (2 + s^3) = 7.635$ alanını verir. $r \to 0$ için $s \approx r$ olur ve alanın $\pi r^2$'ye bölümü $2$'ye yakınsar. $0$'dan geçen bir $C^1$ yüzeyi için bu limit $1$'dir. Bu yüzden $T$'nin desteği $0$ yakınında bir $C^1$ yüzeyi değildir, ama yine de aynı sınıra sahip hiçbir yüzeyin daha küçük alanı yoktur.
:::

::: figure fig:fefl-cusp {fig=n20-fefl-cusp width=0.95}
$0$ yakınında $w^2 = z^3$ yüzeyi. (a) $|z| = r$ çemberi üzerinde $w$'nin iki gerçek kısmı, $z$'nin açısına göre. Bir eğri ancak iki turdan sonra kapanır. (b) $r$ yarıçaplı yuvarın içindeki alanın $\pi r^2$'ye bölümü. $r \to 0$ için $2$'ye yakınsar.
:::

Tekil noktalar ne kadar kötü olabilir? $T$, $\mathbb{R}^n$ içinde boyutu $m \ge 2$ olan, kütleyi en küçükleyen bir akım olsun ve $n - m \ge 2$ olsun. Almgren, $\operatorname{supp} T \setminus \operatorname{supp} \partial T$ kümesinin, yakınında desteğin pürüzsüz bir yüzey olmadığı noktalarının boyutu en çok $m - 2$ olan bir küme oluşturduğunu ispatladı [@almgren2000]. De Lellis ve Spadaro daha kısa bir ispat verdi [@delellisspadaro2014; @delellisspadaro2016; @delellisspadaro2016a]. Bu teoremi yalnızca ifade ediyoruz. @ex:fefl-cusp, $m - 2$ sayısının $m = 2$ için iyileştirilemeyeceğini gösterir.

::: check chk:fefl-calibrations
1. $\phi = 2 \, dx^1 \wedge dx^2$, $\mathbb{R}^3$ üzerinde bir kalibrasyon mudur? $\phi = \cos(x_1) \, dx^1 \wedge dx^2$ bir kalibrasyon mudur?
2. $x_3 = 0$ düzlemindeki iki ayrık disk için $T = [\![D]\!] - [\![D']\!]$ olsun. $T$, $dx^1 \wedge dx^2$ için kalibre edilmiş midir? Kütleyi en küçükler mi?
3. $\mathbb{C}^2$ içinde $\langle \Omega, v \wedge w \rangle$ değerini $v = \partial_{x_1}$ ve $w = \cos \alpha \, \partial_{y_1} + \sin \alpha \, \partial_{x_2}$ için hesaplayın.
:::
