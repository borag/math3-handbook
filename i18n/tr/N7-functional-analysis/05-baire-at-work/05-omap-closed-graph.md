---
title: "Kapalı grafik teoremi"
source: content/N7-functional-analysis/05-baire-at-work/05-omap-closed-graph.md
source_hash: "2cf73946"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğrusal bir $T$ dönüşümünün sınırlı olduğunu ispatlamak için, $x_n \to x$'in $T x_n \to T x$ verdiğini göstermeliyiz. Kapalı grafik teoremi, $T x_n$'nin yakınsadığını varsaymamıza izin verir ve o zaman yalnızca limiti belirlememiz gerekir. Analizin birçok operatörü yalnızca bir alt uzay üzerinde etki eder, dolayısıyla bir tanım kümesine izin veririz.

## Kapalı operatörler

$X$ ve $Y$ normlu uzaylar olsun. $X \times Y$ çarpımının normu $\lVert (x, y) \rVert = \lVert x \rVert + \lVert y \rVert$'dir. $X \times Y$ içinde bir dizi, ancak ve ancak iki koordinatı da yakınsıyorsa yakınsar ve $X$ ile $Y$ Banach uzayları ise $X \times Y$ de öyledir.

::: definition def:omap-closed-operator (Kapalı operatör)
$X$ ve $Y$ normlu uzaylar, $\operatorname{dom} T$, $X$'in bir alt uzayı ve $T \colon \operatorname{dom} T \to Y$ doğrusal olsun. $T$'nin grafiği $\Gamma_T = \{ (x, T x) : x \in \operatorname{dom} T \} \subseteq X \times Y$'dir. $\Gamma_T$, $X \times Y$ içinde kapalı ise $T$ operatörüne **kapalı operatör** (closed operator) denir.
:::

::: lean def:omap-closed-operator
:::

Demek ki $T$, şu özelliği olduğunda kapalı bir operatördür: $x_n \in \operatorname{dom} T$, $x_n \to x$ ve $T x_n \to y$ ise $x \in \operatorname{dom} T$ ve $T x = y$ olur. $X$'in tamamında tanımlı sınırlı bir operatör kapalı bir operatördür. Süreklilik, $T x_n$'nin yakınsamasını ve limitinin doğru olmasını ister. Kapalılık yalnızca, varsa limitin doğru olmasını ister.

$T$'nin grafik normu, $\operatorname{dom} T$ üzerinde $\lVert x \rVert_T = \lVert x \rVert + \lVert T x \rVert$'tir. $x \mapsto (x, T x)$ dönüşümü, grafik normlu $\operatorname{dom} T$'den $\Gamma_T$ üzerine bir izometridir. Demek ki $X$ ve $Y$ Banach uzayları ise $T$, ancak ve ancak grafik normu $\operatorname{dom} T$'yi tam yapıyorsa kapalı bir operatördür. $\lVert T x \rVert \le \lVert x \rVert_T$ olduğundan $T$'nin bu normla normu en çok $1$'dir. Demek ki tanım kümesine daha güçlü olan bu normu verdiğimizde kapalı bir operatör sınırlı bir operatör olur.

::: theorem thm:omap-closed-graph (Kapalı grafik teoremi)
$X$ ve $Y$ Banach uzayları ve $T \colon X \to Y$, $X$'in tamamında tanımlı doğrusal bir dönüşüm olsun. $T$ kapalı bir operatör ise $T$ sınırlıdır.
:::

::: proof
$\Gamma_T$ grafiği, $X \times Y$ Banach uzayının kapalı bir alt uzayıdır, dolayısıyla bir Banach uzayıdır. $\Pi (x, T x) = x$ dönüşümü, $\Gamma_T$'den $X$ üzerine doğrusal ve birebirdir ve $\lVert x \rVert \le \lVert x \rVert + \lVert T x \rVert$ olduğundan sınırlıdır. Demek ki @thm:omap-bounded-inverse, tersi olan $x \mapsto (x, T x)$'in normu için bir $C$ sınırı verir. O zaman $\lVert x \rVert + \lVert T x \rVert \le C \lVert x \rVert$ ve $\lVert T x \rVert \le C \lVert x \rVert$ olur.
:::

::: lean thm:omap-closed-graph
:::

Bu teoreme **kapalı grafik teoremi** (closed graph theorem) denir. @fig:omap-closed-graph içindeki resim ispatı düzlemde gösteriyor.

::: figure fig:omap-closed-graph {fig=n7-omap-closed-graph width=0.5}
Kapalı grafik teoreminin ispatı. $\Gamma_T$ grafiği $X \times Y$ içinde kapalı bir kümedir, dolayısıyla noktalarının $(x, T x)$ limitini içerir ve $\Gamma_T$ bir Banach uzayıdır. $\Pi$ izdüşümü $\Gamma_T$'yi $X$ üzerine birebir gönderir ve tersi olan $x \mapsto (x, T x)$ sınırlı bir operatördür.
:::

## Türev

Türev, sınırlı olmayan kapalı bir operatörün ilk örneğidir.

::: proposition prop:omap-derivative-closed (Türev kapalıdır)
$D f = f'$, $\operatorname{dom} D = C^1[0, 1]$ olmak üzere, ikisi de maksimum normlu $C[0, 1]$'den $C[0, 1]$'e bir operatör olsun.

1. $D$ kapalı bir operatördür.
2. $D$ sınırlı bir operatör değildir.
3. $D$'nin polinomlara kısıtlaması kapalı bir operatör değildir.
:::

::: proof
1. @exr:omap-derivative-closed bu maddeyi ispatlamanızı ister.
2. $f_n(x) = \sin(n x)/n$ olsun. O zaman $\lVert f_n \rVert_\infty \le 1/n$ ve $\lVert D f_n \rVert_\infty = \lVert \cos(n x) \rVert_\infty = 1$ olur.
3. $p_n(x) = \sum_{k=0}^n x^k / k!$ olsun. O zaman $[0, 1]$ üzerinde düzgün olarak $p_n \to e^x$ ve $p_n' = p_{n-1} \to e^x$ olur, ama $e^x$ bir polinom değildir.
:::

::: lean prop:omap-derivative-closed
:::

1\. madde gereğince, Kısım 5.3'ün kullandığı gibi, $D$'nin $\lVert f \rVert_\infty + \lVert f' \rVert_\infty$ grafik normu $C^1[0, 1]$'i tam yapar. @fig:omap-graph içindeki resim 2. maddenin fonksiyonlarını gösteriyor. Küçük fonksiyonların büyük türevleri olabilir, dolayısıyla $D$ sınırlı bir operatör değildir. Ama 1. madde gereğince $D$ kapalı bir operatördür. Kapalı grafik teoremi şimdi tanım kümesinin önemli olduğunu gösterir. $C[0, 1]$'in tamamında tanımlı hiçbir kapalı operatör $D$'yi genişletmez, çünkü kapalı grafik teoremi onun için, dolayısıyla $D$ için bir sınır verirdi. 3\. madde, daha küçük bir tanım kümesinin kapalılığı yitirebileceğini gösterir. $D$'nin polinomlar üzerindeki grafiğinin kapanışı, $D$'nin $C^1[0, 1]$ üzerindeki grafiğidir. Gerçekten, $f \in C^1[0, 1]$ için @thm:sw-weierstrass düzgün olarak $q_n \to f'$ olan polinomlar verir ve $p_n(x) = f(0) + \int_0^x q_n$ için $p_n \to f$ ve $p_n' = q_n \to f'$ olur. Bir operatör, grafiğinin kapanışı da bir operatörün grafiği ise kapatılabilirdir; bu ikinci operatör ilkinin kapanışıdır.

::: figure fig:omap-graph {fig=n7-omap-graph width=0.95}
$n = 1, 4, 16$ için $[0, \pi]$ üzerinde $f_n(x) = \sin(n x)/n$ fonksiyonları (solda) $0$'a düzgün yakınsar. $\cos(n x)$ türevleri (sağda) $1$ normunu korur. Resim, $n = 1$ için $\sin x$'in bütün yayını göstermek üzere $[0, 1]$ yerine $[0, \pi]$'yi kullanır.
:::

## $\ell^2$ üzerinde matrisler

Kapalı grafik teoremi çoğu zaman, bir formülün sınırlı bir operatör verdiğini ispatlar. $(a_{ij})$, $r_i = (a_{i1}, a_{i2}, \ldots)$ satırları $\ell^2$ içinde olan sonsuz bir gerçek matris olsun ve şunu tanımlayın:
$$ (A x)_i = \sum_{j=1}^\infty a_{ij} x_j = \langle r_i, x \rangle , \qquad x \in \ell^2 . $$
Her $x \in \ell^2$ için $A x \in \ell^2$ olduğunu varsayın. O zaman $A$, $\ell^2$ üzerinde sınırlı bir operatördür.

$A$'nın kapalı bir operatör olduğunu göstermek için $\ell^2$ içinde $x_n \to x$ ve $A x_n \to y$ olsun. Her $i$ için $(A x_n)_i = \langle r_i, x_n \rangle$ koordinatı $\langle r_i, x \rangle = (A x)_i$'ye yakınsar. Her $z \in \ell^2$ için $|z_i| \le \lVert z \rVert$ olduğundan $y_i$'ye de yakınsar. Demek ki $y = A x$ olur ve @thm:omap-closed-graph, $A$'nın sınırlı bir operatör olduğunu gösterir. Doğrudan bir ispat, bütün $x$'ler için aynı anda $\sum_i \langle r_i, x \rangle^2$'yi kestirmek zorundadır. Kapalı grafik teoremi her seferinde tek bir koordinata bakar ve $\lVert A \rVert$ için bir sınır vermez. Aynı ispat, Banach uzayları arasındaki doğrusal bir $T \colon X \to Y$ dönüşümü için, $Y$'nin noktalarını ayıran bir sınırlı fonksiyoneller ailesindeki her $f$ için $f \circ T$ sınırlı bir fonksiyonel iken de işe yarar.

## Simetrik operatörler

$H$ gerçek bir Hilbert uzayı olsun. Bütün $x, y \in H$ için $\langle T x, y \rangle = \langle x, T y \rangle$ ise doğrusal bir $T \colon H \to H$ dönüşümü simetriktir.

::: theorem thm:omap-hellinger-toeplitz (Hellinger-Toeplitz teoremi)
Bir $H$ Hilbert uzayının tamamında tanımlı simetrik ve doğrusal bir $T$ dönüşümü sınırlıdır.
:::

::: proof
$T$'nin kapalı bir operatör olduğunu gösterelim. $x_n \to x$ ve $T x_n \to z$ olsun. Her $y \in H$ için şu geçerlidir:
$$ \langle z, y \rangle = \lim_n \langle T x_n, y \rangle = \lim_n \langle x_n, T y \rangle = \langle x, T y \rangle = \langle T x, y \rangle . $$
Demek ki $z = T x$ olur ve @thm:omap-closed-graph, $T$'nin sınırlı bir operatör olduğunu gösterir.
:::

::: lean thm:omap-hellinger-toeplitz
:::

Bu teoreme **Hellinger-Toeplitz teoremi** (Hellinger-Toeplitz theorem) denir. Sınırlı ve simetrik bir operatör [[self-adjoint-operator|öz-eşleniktir]]. Teoremin fizik için bir sonucu vardır. Kuantum mekaniğinde, $L^2(\mathbb{R})$ üzerindeki $(M f)(x) = x f(x)$ konum operatörü, $x f \in L^2(\mathbb{R})$ olan fonksiyonlar üzerinde simetriktir ve sınırlı bir operatör değildir. Teorem gereğince $L^2(\mathbb{R})$'nin tamamında tanımlı hiçbir simetrik operatör onu genişletmez. Demek ki kuantum mekaniğinin operatörleri yalnızca yoğun alt uzaylar üzerinde etki eder. N12 böyle operatörleri inceler: tanım kümesi yoğun olan kapalı operatörleri, bunların eşlenik operatörlerini ve spektral teorilerini.

::: check chk:omap-closed-graph
1. Kapalı bir operatörün çekirdeğinin kapalı bir alt uzay olduğunu gösterin. Çekirdeği $\{0\}$ olan doğrusal bir $T \colon \ell^2 \to \ell^2$ dönüşümü her zaman kapalı bir operatör müdür?
2. $\ell^2$ üzerinde, tanım kümesi $(k x_k) \in \ell^2$ olan $x$'ler olmak üzere, $M x = (k x_k)$ olsun. $M$'nin kapalı bir operatör olduğunu ve sınırlı olmadığını gösterin.
3. @thm:omap-hellinger-toeplitz teoreminin ispatı, $T$'nin tanım kümesinin $H$'nin tamamı olduğunu nerede kullanır?
:::
