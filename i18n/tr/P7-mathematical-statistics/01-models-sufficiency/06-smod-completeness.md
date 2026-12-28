---
title: Tam istatistikler
source: content/P7-mathematical-statistics/01-models-sufficiency/06-smod-completeness.md
source_hash: "d60f5b2a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yeterli bir istatistik, dağılımı $\theta$'ya bağlı olmayan bir parça taşıyabilir. @ex:smod-uniform-interval içindeki düzgün ailede $R = X_{(n)} - X_{(1)}$ açıklığı minimal istatistiğin bir fonksiyonudur ve dağılımı her $\theta$ için aynıdır. O zaman $n \ge 2$ için $R - E_\theta R$ farkı, istatistiğin, ortalaması bütün $\theta$ değerleri için $0$ olan bir fonksiyonudur ve $0$ değildir. Tam bir istatistiğin böyle bir fonksiyonu yoktur.

::: definition def:smod-complete (Tam ve sınırlı tam)
$T$, değerleri ölçülebilir bir $\mathcal{T}$ uzayında olan bir istatistik olsun. Bütün $\theta$ değerleri için $E_\theta \lvert \varphi(T) \rvert < \infty$ koşulunu sağlayan her ölçülebilir $\varphi \colon \mathcal{T} \to \mathbb{R}$ için aşağıdaki gerektirme doğruysa, $T$'ye model için [[complete-statistic|tam]] denir:
$$ \begin{aligned} & E_\theta \, \varphi(T) = 0 \ \text{ şu değerlerin hepsi için: } \theta \\ \text{ise} \quad & \varphi(T) = 0 \ P_\theta\text{-hemen hemen kesin olarak, şu değerlerin hepsi için: } \theta . \end{aligned} $$ {#eq:smod-complete}
@eq:smod-complete her sınırlı ölçülebilir $\varphi$ için sağlanıyorsa $T$'ye **sınırlı tam istatistik** (boundedly complete statistic) denir.
:::

$T$ tamsa, $T$'nin ortalamaları bütün $\theta$ değerleri için aynı olan iki fonksiyonu hemen hemen kesin olarak eşittir. Bölüm 3, en iyi yansız kestiricileri bu gerçeğin üzerine kurar.

## Parametre kümesi açık bir küme içeren aileler

::: lemma lem:smod-laplace (Açık bir küme üzerinde dönüşümler) {lean="none: Mathlib has MeasureTheory.Measure.ext_of_complexMGF_eq only on the line"}
$\nu_1$ ve $\nu_2$, $\mathbb{R}^k$'nin Borel kümeleri üzerinde ölçüler olsun ve $O \subseteq \mathbb{R}^k$ açık olsun, boş olmasın. Eğer
$$ \int e^{\langle \eta, t \rangle} \, \nu_1(dt) = \int e^{\langle \eta, t \rangle} \, \nu_2(dt) < \infty \qquad \text{şu değerlerin hepsi için: } \eta \in O , $$
ise $\nu_1 = \nu_2$ olur.
:::

::: proof
$\lvert u \rvert < r$ için $\eta_0 + u \in O$ olacak şekilde $\eta_0 \in O$ ve $r > 0$ seçin. $c$, integrallerin $\eta_0$ noktasındaki ortak değeri olsun. $c = 0$ ise iki ölçü de $0$'dır. Aksi hâlde $Q_i(dt) = \frac1c e^{\langle \eta_0, t \rangle} \nu_i(dt)$ olasılık ölçüleridir ve şunu sağlarlar:
$$ \int e^{\langle u, t \rangle} \, Q_1(dt) = \int e^{\langle u, t \rangle} \, Q_2(dt) < \infty \qquad (\lvert u \rvert < r) . $$ {#eq:smod-tilt}
$\mathbb{R}^k$ içinde herhangi bir $u \ne 0$ sabitleyin ve $\langle u, t \rangle$ gerçek değişkenine $Q_1$ ve $Q_2$ altında bakın. @eq:smod-tilt gereğince iki moment üreten fonksiyonu, $\lvert s \rvert < r/\lvert u \rvert$ olan her $s$ noktasında sonlu ve birbirine eşittir. @prop:chf-mgf-uniqueness gereğince $\langle u, t \rangle$'nin iki dağılımı eşittir. Demek ki karakteristik fonksiyonları $1$ noktasında aynıdır, yani $\int e^{\mathrm{i}\langle u, t \rangle} dQ_1 = \int e^{\mathrm{i}\langle u, t \rangle} dQ_2$ olur. Bu her $u$ için geçerlidir, dolayısıyla @prop:chf-vector-uniqueness gereğince $Q_1 = Q_2$ olur. $\frac1c e^{\langle \eta_0, t \rangle}$ yoğunluğu pozitiftir, dolayısıyla $\nu_1 = \nu_2$'dir.
:::

::: theorem thm:smod-full-rank-complete (Üstel ailelerde tamlık) {lean="none: Mathlib has no complete statistics"}
$\{P_\eta : \eta \in \Xi_0\}$, @def:smod-exponential içindeki gibi bir üstel aile olsun ve $\Xi_0$, boş olmayan bir $O$ açık kümesi içersin. O zaman $T$ istatistiği tamdır.
:::

::: proof
Bütün $\eta \in \Xi_0$ için $E_\eta \varphi(T) = 0$ olsun ve $\varphi^+$ ile $\varphi^-$, $\varphi$'nin pozitif ve negatif kısımları olsun. $\mathbb{R}^k$ üzerindeki ölçüleri $\nu_\pm(B) = \int \varphi^\pm(T) \, \mathbf{1}\{T \in B\} \, h \, d\mu$ ile tanımlayın. $\eta \in O$ için şu geçerlidir:
$$ \int e^{\langle \eta, t \rangle} \, \nu_+(dt) - \int e^{\langle \eta, t \rangle} \, \nu_-(dt) = e^{A(\eta)} E_\eta \varphi(T) = 0 , $$
İki integral de sonludur, çünkü $E_\eta \lvert \varphi(T) \rvert < \infty$'dur. Dolayısıyla @lem:smod-laplace gereğince $\nu_+ = \nu_-$ olur. Ama $\nu_-$, $\{\varphi > 0\}$ üzerinde $0$'dır ve $\nu_+$, bu kümenin tümleyeni üzerinde $0$'dır. Demek ki ikisi de $0$'dır ve $\int_N h \, d\mu = 0$ olan bir $N$ kümesinin dışında $\varphi(T) = 0$'dır; bu $N$, her $P_\eta$ için sıfır kümesidir.
:::

Demek ki toplam; Poisson, binom ya da üstel bir örneklem için tamdır ve $\big( \sum_i X_i, \sum_i X_i^2 \big)$, iki parametresi de bilinmeyen normal dağılımlar için tamdır.

## Tamlık minimalliği gerektirir

::: theorem thm:smod-bahadur (Bahadur) {lean="none: Mathlib has no sufficient statistics"}
$T$, değerleri $\mathbb{R}^k$'de olan bir istatistik olsun. $T$ yeterli ve sınırlı tam ise $T$ minimal yeterlidir.
:::

::: proof
$U$ yeterli bir istatistik olsun ve $J$, @lem:smod-one-number içindeki dönüşüm olmak üzere $Y = J(T)$ olsun; o zaman $0 < Y < 1$ olur. $U$ yeterli olduğundan $a(U) = E_\theta(Y \mid U)$, bütün $\theta$ değerleri için aynı olan bir $a$ fonksiyonudur: $J(T)$'nin $U$'nun çekirdeği altındaki integrali. $T$ yeterli olduğundan $b(T) = E_\theta(a(U) \mid T)$, bütün $\theta$ değerleri için aynı olan bir $b$ fonksiyonudur. O zaman şu geçerlidir:
$$ E_\theta \big( b(T) - J(T) \big) = E_\theta \, a(U) - E_\theta Y = 0 \qquad \text{şu değerlerin hepsi için: } \theta . $$
$b - J$ fonksiyonu sınırlıdır, dolayısıyla hemen hemen kesin olarak $b(T) = J(T) = Y$ olur. $E_\theta(Y a(U))$ değerini iki yoldan, $U$'ya koşullayarak ve $T$'ye koşullayarak hesaplayın:
$$ E_\theta(Y a(U)) = E_\theta(a(U)^2) , \qquad E_\theta(Y a(U)) = E_\theta(Y b(T)) = E_\theta(Y^2) . $$
Buradan $E_\theta (Y - a(U))^2 = E_\theta Y^2 - 2 E_\theta(Y a(U)) + E_\theta(a(U)^2) = 0$ çıkar, dolayısıyla her $P_\theta$ altında hemen hemen kesin olarak $Y = a(U)$ olur. O zaman $T = L(Y) = L(a(U))$ olur; burada $L$, aynı lemmadaki dönüşümdür ve $(0, 1)$'in dışında $0$ alınır. Demek ki $T$, $U$'nun bir fonksiyonudur.
:::

Bu, **Bahadur teoremi**dir (Bahadur's theorem). Karşıtı doğru değildir.

::: example ex:smod-minimal-not-complete (Minimal ama sınırlı tam olmayan)
@ex:smod-normal-curve gereğince $\big( \sum_i X_i, \sum_i X_i^2 \big)$ ikilisi, $\theta > 0$ ve $n \ge 2$ olmak üzere $N(\theta, \theta^2)$ için minimaldir. $E_\theta \sum_i X_i^2 = 2n\theta^2$ ve $E_\theta \big( \sum_i X_i \big)^2 = n\theta^2 + n^2\theta^2$ olur. Dolayısıyla $(n + 1) \sum_i X_i^2 - 2 \big( \sum_i X_i \big)^2$'nin ortalaması bütün $\theta$ değerleri için $0$'dır ve ikili tam değildir. Bu fonksiyon sınırlı değildir. Ama şunu alın:
$$ V = \frac{\big( \sum_i X_i \big)^2}{\sum_i X_i^2} , \qquad 0 \le V \le n . $$
$Z_i$'ler $N(1, 1)$'den olmak üzere $X_i = \theta Z_i$ yazın. $\theta$ çarpanları $V$'de birbirini götürür, dolayısıyla $V$'nin dağılımı $\theta$'ya bağlı değildir. $V - E V$ fonksiyonu sınırlıdır, ortalaması $0$'dır ve $0$ değildir. Demek ki ikili, sınırlı tam bile değildir.
:::

## Yoğunluğu olan bütün dağılımlar

::: theorem thm:smod-order-complete (Sıralanmış örneklem tamdır) {lean="none: Mathlib has no complete statistics"}
$\mathcal{P}$, $\mathbb{R}$ üzerinde Lebesgue ölçüsüne göre yoğunlukları olan dağılımların bir ailesi olsun. $\mathcal{P}$'nin, $\eta \in \mathbb{R}^n$ olmak üzere, yoğunluğu
$$ \exp\big( \eta_1 x + \eta_2 x^2 + \cdots + \eta_n x^n - x^{2n} \big) . $$ {#eq:smod-power-family}
ile orantılı olan her $Q_\eta$ dağılımını içerdiğini varsayın. $\mathcal{P}$ içindeki bilinmeyen bir dağılımdan alınan $n$ büyüklüğündeki bir örneklem için sıralanmış örneklem yeterli ve tamdır.
:::

::: proof
@ex:smod-ordered gereğince yeterlidir. @eq:smod-power-family içindeki fonksiyon her $\eta$ için integrallenebilirdir, çünkü $x^{2n}$ öteki terimlerden daha hızlı büyür. Demek ki $Q_\eta$ dağılımlarından alınan örneklemler, parametre kümesi $\mathbb{R}^n$ ve istatistiği $W = (W_1, \ldots, W_n)$, $W_j = \sum_i x_i^j$ olan bir üstel aile oluşturur. @thm:smod-full-rank-complete gereğince $W$ bu aile için tamdır.

*Kuvvet toplamları sıralanmış örneklemi belirler.* $P(z) = \prod_{i=1}^n (1 - x_i z) = \sum_{j=0}^n c_j z^j$ olsun. Küçük $\lvert z \rvert$ için geometrik seri şunu verir:
$$ \frac{P'(z)}{P(z)} = -\sum_{i=1}^n \frac{x_i}{1 - x_i z} = -\sum_{j \ge 1} W_j \, z^{j - 1} . $$
$P(z)$ ile çarpın ve $z^{j-1}$'in katsayılarını karşılaştırın: $c_0 = 1$ ve $1 \le j \le n$ için $j c_j = -\sum_{i=1}^{j} W_i \, c_{j-i}$ olur. Demek ki $W$, $c_1, \ldots, c_n$ sayılarını birbiri ardına, dolayısıyla $P$'yi belirler. $P$'nin sıfırları, katlarıyla birlikte, $x_i \ne 0$ olan $1/x_i$ sayılarıdır; geri kalan $x_i$'ler $0$'dır. Demek ki sıralanmış örneklemden $W$'ye giden sürekli dönüşüm, $\{x_1 \le \cdots \le x_n\}$ kapalı kümesi üzerinde birebirdir ve @lem:smod-inverse gereğince sıralanmış örneklem, ölçülebilir bir $G$ ile $G(W)$'dir.

Şimdi sıralanmış örneklemin bir $\varphi$ fonksiyonunun ortalaması, $\mathcal{P}$'deki bütün dağılımlar altında $0$ olsun. $Q_\eta$ dağılımları altında bu fonksiyon $\varphi(G(W))$'dir ve $W$ tamdır. Demek ki $\varphi$'nin $0$ olmadığı örneklemlerin $N \subseteq \mathbb{R}^n$ kümesi $Q_\eta$ için sıfır kümesidir. $Q_\eta$'dan alınan bir örneklemin ortak yoğunluğu $\mathbb{R}^n$ üzerinde pozitiftir, dolayısıyla $N$'nin Lebesgue ölçüsü $0$'dır. $\mathcal{P}$'deki her dağılımın bir yoğunluğu vardır, dolayısıyla $N$, $\mathcal{P}$'deki her dağılım için sıfır kümesidir.
:::

Teorem, yoğunluğu olan bütün dağılımlar için ve ayrıca yoğunluğu olan ve momentleri sonlu olan bütün dağılımlar için geçerlidir.

::: check chk:smod-completeness
1. $X$, $-1, 0, 1$ değerlerini $\theta, 1 - 2\theta, \theta$ olasılıklarıyla alsın; burada $0 < \theta < \frac12$. $X$ tam mıdır? $\lvert X \rvert$ tam mıdır?
2. @thm:smod-bahadur teoreminin ispatı $T$'nin yeterli olmasını nerede, $U$'nun yeterli olmasını nerede kullanır?
3. $n = 2$ için $W_1 = 3$ ve $W_2 = 5$ değerlerinden $x_1 \le x_2$ sayılarını $P$ polinomuyla bulun.
:::
