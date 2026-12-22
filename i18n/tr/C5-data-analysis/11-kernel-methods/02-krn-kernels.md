---
title: "Pozitif tanımlı çekirdekler"
source: content/C5-data-analysis/11-kernel-methods/02-krn-kernels.md
source_hash: "5af3131c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Özniteliklerin bir iç çarpımı, pozitif yarı tanımlı Gram matrisleri verir. Bu kısım o özelliği tanım olarak alır, eski çekirdeklerden yenilerini yapan kurallar bulur ve Gauss çekirdeğinin bu özelliği taşıdığını ispatlar. @sec:krn-rkhs, özelliğin yeterli olduğunu ispatlar: böyle her fonksiyon, bir öznitelik dönüşümünün bir iç çarpımıdır.

## Tanım

Baştan sona $\mathcal{X}$, boş olmayan bir küme, olası veri noktalarının kümesidir. Çoğu zaman $\mathcal{X} = \mathbb{R}^p$'dir, ama karakter dizilerinden ya da çizgelerden oluşan bir küme de olabilir.

::: definition def:krn-kernel (Pozitif tanımlı çekirdek)
$k \colon \mathcal{X} \times \mathcal{X} \to \mathbb{R}$ bir fonksiyon olsun. Bütün $x, y$ için $k(x, y) = k(y, x)$ ise ve her $n \ge 1$ ve bütün $x_1, \dots, x_n \in \mathcal{X}$ noktaları için $K_{ij} = k(x_i, x_j)$ olan $K \in \mathbb{R}^{n \times n}$ Gram matrisi pozitif yarı tanımlıysa (@def:positive-semidefinite), $k$'ye $\mathcal{X}$ üzerinde bir **pozitif tanımlı çekirdek** (positive definite kernel) denir. Yani her $c \in \mathbb{R}^n$ için şu geçerlidir:
$$ c^{\mathsf T} K c = \sum_{i = 1}^n \sum_{j = 1}^n c_i c_j \, k(x_i, x_j) \ge 0 . $$ {#eq:krn-psd}
:::

::: lean def:krn-kernel
:::

Ad bir gelenektir. Gram matrislerinin pozitif yarı tanımlı olması yeter ve bazı yazarlar aynı kavrama pozitif yarı tanımlı çekirdek der. $n = 1$ için tanım $k(x, x) \ge 0$ verir. $n = 2$ için matrisin determinantı negatif değildir, dolayısıyla $k(x, y)^2 \le k(x, x) \, k(y, y)$ olur; bu, çekirdeğin Cauchy-Schwarz eşitsizliğidir.

Her simetrik fonksiyonun çekirdek olduğu doğru değildir. $k(x, y) = \lVert x - y \rVert^2$ uzaklık karesinin, $d = \lVert x - y \rVert^2 > 0$ olan iki noktadaki Gram matrisi $\begin{pmatrix} 0 & d \\ d & 0 \end{pmatrix}$'dır. Determinantı $-d^2 < 0$'dır, dolayısıyla negatif bir özdeğeri vardır.

## Eskilerden yeni çekirdekler

Temel örnek, özniteliklerin bir iç çarpımıdır. Ötekiler ondan toplamlarla, çarpımlarla ve limitlerle elde edilir. Çarpımlar, aynı boyutlu iki matrisin $(A \circ B)_{ij} = A_{ij} B_{ij}$ eleman eleman çarpımı üzerine Schur'un bir teoremini gerektirir.

::: theorem thm:krn-schur (Schur çarpım teoremi)
$A, B \in \mathbb{R}^{n \times n}$ pozitif yarı tanımlıysa $A \circ B$ de öyledir.
:::

::: proof
Spektral teorem (@thm:spectral-real) gereğince, $\mu_l \ge 0$ özdeğerleri ve ortonormal $v_l$ özvektörleriyle $B = \sum_{l = 1}^n \mu_l v_l v_l^{\mathsf T}$'dir. O zaman $B_{ij} = \sum_l \mu_l v_{li} v_{lj}$ olur ve $c \in \mathbb{R}^n$ için
$$ c^{\mathsf T} (A \circ B) c = \sum_{l = 1}^n \mu_l \sum_{i, j} (c_i v_{li}) A_{ij} (c_j v_{lj}) = \sum_{l = 1}^n \mu_l \, (c \circ v_l)^{\mathsf T} A \, (c \circ v_l) \ge 0 , $$
olur, çünkü her $\mu_l \ge 0$'dır ve $A$'nın her kuadratik formu negatif olmayan bir sayıdır.
:::

::: lean thm:krn-schur
:::

::: proposition prop:krn-closure (Çekirdekler için kurallar)
$k_1$ ve $k_2$, $\mathcal{X}$ üzerinde pozitif tanımlı çekirdekler olsun.

1. $\varphi$, $\mathcal{X}$'ten bir $V$ iç çarpım uzayına giden bir dönüşümse $k(x, y) = \langle \varphi(x), \varphi(y) \rangle$ pozitif tanımlı bir çekirdektir.
2. $a, b \ge 0$ için $a k_1 + b k_2$ fonksiyonu pozitif tanımlı bir çekirdektir.
3. $k_1(x, y) \, k_2(x, y)$ çarpımı pozitif tanımlı bir çekirdektir.
4. Pozitif tanımlı $k_m$ çekirdekleri her $(x, y)$ ikilisinde $k(x, y)$'ye yakınsıyorsa $k$ pozitif tanımlı bir çekirdektir.
5. $q(t) = \sum_m a_m t^m$, her $a_m \ge 0$ olan bir polinomsa $q(k_1(x, y))$ pozitif tanımlı bir çekirdektir; $\exp(k_1(x, y))$ de öyledir.
6. Her $f \colon \mathcal{X} \to \mathbb{R}$ fonksiyonu için $f(x) \, k_1(x, y) \, f(y)$ fonksiyonu pozitif tanımlı bir çekirdektir.
:::

::: proof
Her maddede simetri açıktır. $x_1, \dots, x_n$ noktalarını ve bir $c \in \mathbb{R}^n$ vektörünü sabitleyin; $K_1$ ve $K_2$, $k_1$ ve $k_2$'nin Gram matrisleri olsun.

1. İç çarpımın her iki yerdeki doğrusallığından $\sum_{i, j} c_i c_j \langle \varphi(x_i), \varphi(x_j) \rangle = \big\lVert \sum_i c_i \varphi(x_i) \big\rVert^2 \ge 0$ olur.
2. $c^{\mathsf T} (a K_1 + b K_2) c = a \, c^{\mathsf T} K_1 c + b \, c^{\mathsf T} K_2 c \ge 0$.
3. Çarpımın Gram matrisi $K_1 \circ K_2$'dir ve @thm:krn-schur gereğince pozitif yarı tanımlıdır.
4. Her $\sum_{i, j} c_i c_j k_m(x_i, x_j)$ kuadratik formu en az 0'dır ve en az 0 olan sayıların limiti en az 0'dır.
5. Sabit 1 fonksiyonu, $\varphi(x) = 1 \in \mathbb{R}$ ile madde 1 gereğince bir çekirdektir. Madde 3 ve tümevarımla her $k_1^m$ kuvveti bir çekirdektir ve madde 2 gereğince $q(k_1)$ de öyledir. $\exp(t) = \sum_m t^m / m!$ serisinin kısmi toplamlarının katsayıları negatif değildir ve bunlar her $t$'de yakınsar, dolayısıyla madde 4 $\exp(k_1)$'i verir.
6. $F$, elemanları $f(x_i)$ olan köşegen matris olsun. Gram matrisi $F K_1 F$'dir ve $c^{\mathsf T} F K_1 F c = (F c)^{\mathsf T} K_1 (F c) \ge 0$ olur.
:::

::: lean prop:krn-closure
:::

$\varphi(x) = x$ ile madde 1, $\mathbb{R}^p$ üzerindeki $\langle x, y \rangle$ doğrusal çekirdeğinin pozitif tanımlı olduğunu gösterir. Gram matrisi, Bölüm 1'in $X X^{\mathsf T}$ Gram matrisidir (@def:dmx-gram). Madde 2 ve 5 ile, $(\langle x, y \rangle + r)^d$ polinom çekirdeği $r \ge 0$ ve her $d$ derecesi için pozitif tanımlıdır. Düzlemde $r = 0$ ve $d = 2$ için bu, @exr:krn-square-features alıştırmasının gösterdiği gibi, $(x_1^2, \sqrt2 \, x_1 x_2, x_2^2)$ özniteliklerinin iç çarpımıdır.

## Gauss çekirdeği

Bir $\sigma > 0$ genişliği için $\mathbb{R}^p$ üzerindeki **Gauss çekirdeği** (Gaussian kernel) şudur:
$$ k(x, y) = \exp\Big( -\frac{\lVert x - y \rVert^2}{2 \sigma^2} \Big) . $$ {#eq:krn-gaussian}
Yalnızca iki noktanın uzaklığına bağlıdır. $x = y$ iken 1'e eşittir ve noktalar birbirinden uzaklaştıkça, $\sigma$ ölçeğinde, 0'a doğru azalır.

::: proposition prop:krn-gaussian (Gauss çekirdeği pozitif tanımlıdır)
Her $\sigma > 0$ için @eq:krn-gaussian Gauss çekirdeği, $\mathbb{R}^p$ üzerinde pozitif tanımlı bir çekirdektir.
:::

::: proof
Kareyi açın: $\lVert x - y \rVert^2 = \lVert x \rVert^2 - 2 \langle x, y \rangle + \lVert y \rVert^2$. O zaman şu geçerlidir:
$$ k(x, y) = f(x) \, \exp\Big( \frac{\langle x, y \rangle}{\sigma^2} \Big) \, f(y) , \qquad f(x) = \exp\Big( -\frac{\lVert x \rVert^2}{2 \sigma^2} \Big) . $$
$\langle x, y \rangle / \sigma^2$ fonksiyonu doğrusal çekirdeğin pozitif bir katıdır, dolayısıyla @prop:krn-closure önermesinin 1. ve 2. maddeleri gereğince bir çekirdektir. Üsteli madde 5 gereğince bir çekirdektir ve $f(x)$ ile $f(y)$ çarpanları madde 6 gereğince bunu korur.
:::

::: lean prop:krn-gaussian
:::

İspat, sonsuz boyutlu bir öznitelik dönüşümü verir. Üstelin serisinin her $m$ derecesi için bir $\langle x, y \rangle^m / (\sigma^{2m} m!)$ terimi vardır; bu, $m$ dereceli tek terimlilerin, derece arttıkça hızla düşen ağırlıklarla bir iç çarpımıdır.

@fig:krn-kernels içindeki resim, doğru üzerinde üç çekirdeğin $k(\cdot, y)$ fonksiyonlarını çizer. Doğrusal fonksiyonların bir $\sum_i \alpha_i k(\cdot, x_i)$ toplamı yine doğrusaldır, tümseklerin bir toplamı ise hemen hemen her biçimi alabilir. Gauss çekirdeğinin eğri sınırlara ve eğri eğilimlere uyabilmesinin nedeni budur.

::: figure fig:krn-kernels {fig=c5-krn-kernels width=0.95}
$y = -1$, $0.5$ ve $1$ için $[-2, 2]$ üzerinde $x \mapsto k(x, y)$ fonksiyonları. (a) $xy$ doğrusal çekirdeği. (b) $x = 0$'da 1'e eşit olan $(1 + xy)^2$ polinom çekirdeği. $y = -1$ ve $y = 1$ eğrileri bir uçta 9'a ulaşır. (c) 1 genişlikli Gauss çekirdeği: merkezi $y$'de olan, 1 yüksekliğinde bir tümsek.
:::

## Genişlik

Genişlik, neyin yakın sayıldığını belirler. Gauss çekirdeğinin bir $\varphi$ öznitelik dönüşümü için $k(x, x) = 1$, öznitelikleri birim kürenin üzerine koyar ve şu geçerlidir:
$$ \lVert \varphi(x) - \varphi(y) \rVert^2 = k(x, x) + k(y, y) - 2 k(x, y) = 2 - 2 k(x, y) . $$
Uzaklığı $\sigma$'dan çok daha küçük olan iki noktanın öznitelikleri birbirine yakındır. Uzaklığı $\sigma$'dan çok daha büyük olan iki noktanın öznitelikleri neredeyse ortogonaldir.

@fig:krn-gram içindeki resim, halkaların 40 noktasının Gram matrisini üç genişlik için gösterir. Bu matris $\sigma \to 0$ iken birim matrise, $\sigma \to \infty$ iken bütün elemanları 1 olan matrise yakınsar. Bu iki limitin hiçbiri veri hakkında bilgi taşımaz. Yararlı bir genişlik, bir grubun içindeki uzaklıklar ile gruplar arasındaki uzaklıklar arasında yer alır.

::: figure fig:krn-gram {fig=c5-krn-gram width=0.95}
Simüle edilmiş halkaların, her halkadan 20 tane olmak üzere, açıya göre sıralanmış 40 noktasının Gauss çekirdeğiyle Gram matrisi; genişlikler $\sigma = 0.3$, 1 ve 3. Eleman 1'e yakınken hücre koyu, 0'a yakınken beyazdır. (a) $\sigma = 0.3$: köşegen boyunca bir şerit; halkalar arasındaki bütün elemanlar $10^{-4}$'ün altındadır. (b) $\sigma = 1$: iç halka, halkalar arasındaki elemanlardan daha koyu bir blok oluşturur ve halkalar arasındaki en büyük eleman 0.285'tir. (c) $\sigma = 3$: halkalar arasındaki her eleman en az 0.377'dir.
:::

::: check chk:krn-kernels
1. $\{1, 2\}$ üzerindeki $k(x, y) = \min(x, y)$'nin 1 ve 2 noktalarındaki Gram matrisinin pozitif yarı tanımlı olduğunu gösterin.
2. $k(x, y) = \langle x, y \rangle - 1$, $\mathbb{R}^p$ üzerinde pozitif tanımlı bir çekirdek midir? Bir noktayla deneyin.
3. $\sigma$ genişlikli Gauss çekirdeği için hangi uzaklıkta $k(x, y) = 1/2$ olur?
:::
