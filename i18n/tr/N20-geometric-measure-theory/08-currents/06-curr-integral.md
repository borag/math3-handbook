---
title: Doğrultulabilir akımlar ve integral akımlar
source: content/N20-geometric-measure-theory/08-currents/06-curr-integral.md
source_hash: "9786fb97"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@ex:curr-spread içindeki akış bir yüzey değildir. En küçük alan problemi için, Bölüm 4'teki doğrultulabilir kümeler üzerinde yaşayan ve yaprakları tam sayılarla sayan akımlar istiyoruz.

## Tanımlar

::: definition def:curr-rectifiable (Doğrultulabilir akım)
$1 \le m \le n$ olsun. Kompakt destekli bir $T \in \mathcal{D}_m(U)$ akımına, aşağıdakiler varsa *doğrultulabilir* denir:

- bir $m$-doğrultulabilir $E \subset U$ kümesi,
- $\int_E \theta \, d\mathcal{H}^m < \infty$ koşulunu sağlayan ölçülebilir bir $\theta \colon E \to \{1, 2, 3, \dots\}$ fonksiyonu, yani *katlılık*,
- $E$ üzerinde ölçülebilir bir $\tau$ dönüşümü, yani *yönlendirme*; bunun için $\mathcal{H}^m$'ye göre hemen her $x$ noktasında, $T_xE$'nin bir ortonormal tabanıyla $\tau(x) = u_1 \wedge \dots \wedge u_m$ olur,

öyle ki
$$ T(\omega) = \int_E \langle \omega, \tau \rangle \, \theta \, d\mathcal{H}^m \qquad \text{şu formlar için: } \omega \in \mathcal{D}^m(U) . $$ {#eq:curr-rectifiable}
Boyutu $0$ olan doğrultulabilir bir akım, $z_i$ tam sayılarıyla yazılan sonlu bir $\sum_i z_i [\![p_i]\!]$ toplamıdır.
:::

Bazı kitaplar buna tam sayı katlılıklı akım der ve doğrultulabilir bir akımda gerçek değerli $\theta$'ya izin verir. $T_xE$ düzleminin iki yönlendirmesi vardır ve $\tau$ bunlardan birini seçer. $\theta \ge 1$ olduğundan $E$ kümesinin ölçüsü sonludur.

$\tau$ alanı basittir, dolayısıyla $\lVert \tau \rVert = 1$ olur. @prop:curr-finite-mass içindeki biriciklik gereğince şunlar geçerlidir:
$$ \lVert T \rVert = \theta \, \mathcal{H}^m \llcorner E , \qquad \vec{T} = \tau , \qquad \mathbf{M}(T) = \int_E \theta \, d\mathcal{H}^m . $$ {#eq:curr-rectifiable-mass}
Demek ki $T$, $E$'yi bir sıfır kümesi farkıyla, $\theta$ ile $\tau$'yu da hemen her yerde belirler.

İki doğrultulabilir akımın toplamı doğrultulabilirdir. Her iki kümeye de ait olan hemen her noktada teğet düzlemler eşittir (@cor:rcfb-locality). Bu yüzden iki yönlendirme ya eşittir ya da zıttır ve katlılıklar toplanır ya da çıkarılır. Katlılıkların birbirini götürdüğü noktalar kümeden çıkar. Destekleri aynı kompakt kümede bulunan doğrultulabilir akımların sonsuz bir toplamı, kütlelerin toplamı sonluysa doğrultulabilirdir.

::: definition def:curr-integral (İntegral akım)
$\partial T$ sınırı da doğrultulabilir olan doğrultulabilir bir $T$ akımına **integral akım** (integral current) denir. $m = 0$ için her doğrultulabilir akım integraldir.
:::

Bir integral akım normaldir. Bölüm 9'daki sınır teoremi, ikinci koşulun göründüğünden daha zayıf olduğunu söyler: sınırının kütlesi sonlu olan doğrultulabilir bir akım integraldir. Bir integral akımın sınırı integraldir, çünkü $\partial \partial T = 0$ olur. Sınırı olan kompakt yönlendirilmiş yüzeyler integral akımlar verir. *Çokyüzlü zincirler* de integral akımlar verir. Bunlar, $m$ boyutlu yönlendirilmiş simplekslerin $z_i$ tam sayılarıyla yazılan sonlu $\sum_i z_i [\![\sigma_i]\!]$ toplamlarıdır.

## Görüntüler

::: proposition prop:curr-rectifiable-image (Doğrultulabilir akımların görüntüleri) {lean="none: Mathlib has no currents and no rectifiable sets"}
$m \ge 1$ olmak üzere $T \in \mathcal{D}_m(\mathbb{R}^n)$, $\mathbf{M}(\partial T) < \infty$ koşulunu sağlayan ve $E, \theta, \tau$ ile verilen doğrultulabilir bir akım olsun. $f \colon \mathbb{R}^n \to \mathbb{R}^p$ Lipschitz olsun. O zaman
$$ f_\# T(\omega) = \int_E \langle \omega \circ f, \, \Lambda_m(d^E f) \, \tau \rangle \, \theta \, d\mathcal{H}^m , $$ {#eq:curr-rectifiable-image}
eşitliği geçerlidir ve $f_\# T$ doğrultulabilirdir. Kümesinin hemen her $y$ noktası $f(E)$ içindedir ve oradaki katlılığı, $f(x) = y$ olan $x \in E$ noktaları üzerinden alınan $\big| \sum_x \pm \theta(x) \big|$ sayısıdır. Bir integral akımın görüntüsü integraldir.
:::

::: proof
$p < m$ ise $\mathbb{R}^p$'nin $0$ dışında $m$-formu ve $m$-vektörü yoktur, dolayısıyla her iki taraf da $0$ olur. $p \ge m$ olsun.

*Düz parçalar.* $\varphi \in C_c^\infty(\mathbb{R}^m)$ ve $S = [\![\mathbb{R}^m]\!] \llcorner \varphi$ olsun; bu bir normal akımdır. $g \colon \mathbb{R}^m \to \mathbb{R}^p$ Lipschitz, yumuşatmaları da $g_j$ olsun. Bunlar için $g_{j\#} S(\omega) = \int \varphi \, \langle \omega \circ g_j, \partial_1 g_j \wedge \dots \wedge \partial_m g_j \rangle \, dy$ olur. $g_j$'nin türevleri, $g$'nin türevlerinin yumuşatmalarıdır (@thm:lipf-rademacher). Demek ki sınırlıdırlar ve yuvarlar üzerinde @prop:lsp-mollify gereğince bir alt dizi hemen her yerde $g$'nin türevlerine yakınsar. Böylece baskın yakınsaklıkla şunu buluruz:
$$ g_\# S(\omega) = \int_{\mathbb{R}^m} \varphi \, \langle \omega \circ g, \, \partial_1 g \wedge \dots \wedge \partial_m g \rangle \, dy . $$ {#eq:curr-flat-piece}

*Formül.* $K = K_i$, $E$'nin @lem:rcfb-pieces ile verilen ve bir $g$ grafik dönüşümünün görüntüsü içinde bulunan bir parçası olsun. Grafiğin fonksiyonunu $\mathbb{R}^m$'ye bir Lipschitz fonksiyonu olarak genişletin; böylece $g$ birebir kalır. Alan formülü gereğince $T \llcorner K$, @eq:curr-flat-piece içindeki gibi bir integraldir; burada $\varphi$'nin yerinde $\rho = \pm \theta \circ g \in L^1(\mathbb{R}^m)$ vardır ve $g^{-1}(K)$ dışında $\rho = 0$ olur. $L^1$'de $\varphi_j \to \rho$ olan $\varphi_j \in C_c^\infty(\mathbb{R}^m)$ fonksiyonlarını ve $N_j = g_\#([\![\mathbb{R}^m]\!] \llcorner \varphi_j)$ akımlarını alın. O zaman $\mathbf{M}(N_j - T \llcorner K) \to 0$ olur. @prop:curr-lipschitz-image gereğince $f_\# N_j = (f \circ g)_\#([\![\mathbb{R}^m]\!] \llcorner \varphi_j)$ olur. @eq:curr-flat-piece eşitliğini $f \circ g$ için kullanın ve $j \to \infty$ alın. @eq:rcfb-chain gereğince $f_\# N_j(\omega)$, @eq:curr-rectifiable-image eşitliğinin $E$ yerine $K$ yazılmış sağ tarafına yakınsar. $i$ üzerinden sonlu toplamlar $T$'ye kütle anlamında yaklaşır. Demek ki destekleri ortak bir kompakt kümede bulunan ve $\mathbf{M}(T - N)$ değeri istediğimiz kadar küçük olan öyle $N$ normal akımları vardır ki $f_\# N(\omega)$, @eq:curr-rectifiable-image eşitliğinin sağ tarafına istediğimiz kadar yakındır. $T - N$ normal olduğundan $|f_\# T(\omega) - f_\# N(\omega)| \le \operatorname{Lip}(f)^m \, \mathbf{M}(T - N) \sup \lVert \omega \rVert$ olur. Bu, formülü ispatlar.

*Katlılık.* $J^E f = 0$ olan noktalar @eq:curr-rectifiable-image eşitliğine hiçbir şey katmaz. Öbür noktalarda $\Lambda_m(d^E f) \tau = J^E f \, \zeta$ olur; burada $\zeta(x)$, $d^E f(T_xE)$ düzleminin basit bir birim $m$-vektörüdür. @thm:rcfb-area gereğince
$$ f_\# T(\omega) = \int_{f(E)} \Big\langle \omega(y), \, \sum_{x \in E, \, f(x) = y} \theta(x) \zeta(x) \Big\rangle \, d\mathcal{H}^m(y) , $$ {#eq:curr-image-sum}
eşitliği geçerlidir ve toplam hemen her $y$ için sonludur. $F = f(E)$ kümesi doğrultulabilirdir ve $\mathcal{H}^m(F) < \infty$ olur. İddiamız şudur: hemen her $y \in F$ için, toplamdaki her $x$ noktasında $\zeta(x) = \pm \tau_F(y)$ olur; burada $\tau_F$, $F$'nin bir yönlendirmesidir. $F$'yi bir sıfır kümesi farkıyla, $C^1$ sınıfından $G'_l$ grafikleri içinde bulunan $K'_1, K'_2, \dots$ parçalarıyla örtün. $E$'nin bir $K = g(A)$ parçası için hemen her $u \in A \cap (f \circ g)^{-1}(K'_l)$, bu kümenin $f \circ g$'nin türevlenebilir olduğu bir yoğunluk noktasıdır. Küme boyunca alınan fark bölümleri, türevin görüntüsünün $G'_l$'nin teğet düzlemi içinde olduğunu gösterir; bu düzlem hemen her $y \in K'_l$ için $T_yF$'dir. $J^E f(x) > 0$ olan istisnai $x$ noktaları bir sıfır kümesi oluşturur ve alan formülü gereğince görüntüleri de bir sıfır kümesi oluşturur. Boyutlar eşittir, dolayısıyla $\zeta(x)$, $T_yF$'nin bir yönlendirmesidir.

Demek ki @eq:curr-image-sum içindeki toplam, $z(y) = \sum_x \pm \theta(x)$ olmak üzere $\tau_F(y)$'nin bir tam sayı katı olan $z(y) \tau_F(y)$'dir. $z \ne 0$ olan küme, $|z|$ katlılığı ve $\pm \tau_F$ yönlendirmesi doğrultulabilir bir akım verir. $T$ integral ise $\partial f_\# T = f_\# \partial T$ aynı sonuç gereğince doğrultulabilirdir ve $m = 1$ için noktaların sonlu bir toplamıdır.
:::

$T$ doğrultulabilir ise $[\![0, 1]\!] \times T$ de doğrultulabilirdir; kümesi $[0, 1] \times E$, yönlendirmesi $\partial_t \wedge \tau$'dur ve katlılığı aynıdır. Bu, $(t, u) \mapsto (t, g(u))$ dönüşümleri için alan formülünden çıkar.

::: corollary cor:curr-integral-cone (İntegral akımlar üzerindeki koniler) {lean="none: Mathlib has no currents"}
$m \ge 1$ olsun ve $T \in \mathcal{D}_m(\mathbb{R}^n)$, $\partial T = 0$ koşulunu sağlayan bir integral akım olsun. O zaman her $C_a(T)$ konisi integraldir ve sınırı $T$'dir.
:::

::: proof
@eq:curr-product-boundary gereğince $[\![0, 1]\!] \times T$'nin sınırı $[\![1]\!] \times T - [\![0]\!] \times T$'dir. Demek ki bu doğrultulabilir akım integraldir. $h$'yi Lipschitz yapmak için desteğin uzağında değiştirirsek, bu akımın görüntüsü olan $C_a(T)$ de @prop:curr-rectifiable-image gereğince integraldir. Sınırın $T$ olduğu @cor:curr-cone ile elde edilir.
:::

::: check chk:curr-integral
1. @ex:curr-triangles içindeki $\partial([\![p, q, r_1]\!] + [\![p, q, r_2]\!] + [\![p, q, r_3]\!])$ için $E$, $\theta$ ve $\tau$'yu verin.
2. Bir $S$ çemberi için $\frac12 [\![S]\!]$ bir normal akım mıdır? Bir integral akım mıdır?
3. Bir çemberin bir doğruya izdüşümü $0$ görüntüsünü verir. @eq:curr-image-sum içindeki hangi toplam bunu gösterir?
:::
