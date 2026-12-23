---
title: Eğrilerin temel teoremi
source: content/G3-curves-and-surfaces/01-space-curves/05-scv-fundamental.md
source_hash: "947e4119"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N2, bir açıklamada eğriliğin ve burulmanın bir eğriyi belirlediğini söylemişti (@rem:cur-fundamental-theorem). Şimdi bunu ispatlıyoruz. İspat Frenet denklemlerini tersine çevirir. Verilen bir çatıdan $\kappa$ ve $\tau$ değerlerini okumak yerine, $\kappa$ ve $\tau$ verilmişken denklemleri çatı için çözeriz, sonra eğriyi elde etmek için teğetin integralini alırız. İki noktada dikkatli olmak gerekir. Denklemlerin çözümü ortonormal bir çatı olmalıdır ve ondan kurulan eğrinin eğriliği ve burulması verilen değerler olmalıdır.

## Çatı ortonormal kalır

Çatıyı, satırları $\mathbf{T}$, $\mathbf{N}$ ve $\mathbf{B}$ olan $F$ matrisi olarak yazın. @eq:cur-frenet içindeki Frenet denklemleri $F' = KF$ demektir; burada $K$ şudur:
$$ K = \begin{pmatrix} 0 & \kappa & 0 \\ -\kappa & 0 & \tau \\ 0 & -\tau & 0 \end{pmatrix} , \qquad K^{\mathsf T} = -K . $$ {#eq:scv-frenet-matrix}
Bir çatı, ancak ve ancak $F$ bir ortogonal matris ise, yani $FF^{\mathsf T} = I$ ise ortonormaldir. Çarpık simetrik bir $K$ bu özelliği korur.

::: lemma lem:scv-skew-orthonormal (Çarpık simetrik sistemler çatıları ortonormal tutar)
$K : [a, b] \to \mathbb{R}^{3 \times 3}$ sürekli olsun ve her $s$ için $K(s)^{\mathsf T} = -K(s)$ olsun. $F$, $F' = KF$ denkleminin çözümü olsun ve $F(s_0)$ ortogonal olsun. O zaman her $s \in [a, b]$ için $F(s)$ ortogonaldir ve $\det F(s) = \det F(s_0)$ olur.
:::

::: proof
$P = FF^{\mathsf T}$ olsun. Çarpım kuralı ve $K^{\mathsf T} = -K$ ile,
$$ P' = F'F^{\mathsf T} + F(F')^{\mathsf T} = KFF^{\mathsf T} + FF^{\mathsf T}K^{\mathsf T} = KP - PK . $$
Bu, $P$'nin dokuz elemanı için sürekli katsayılı doğrusal bir sistemdir ve $P(s_0) = I$ olur. $I$ sabit fonksiyonu da aynı sistemi sağlar, çünkü $KI - IK = 0$. @thm:scv-linear-ode teoreminin teklik iddiası gereğince her $s$ için $P(s) = I$ olur. Yani $F(s)$ ortogonaldir ve $\det F(s) = \pm 1$ olur. Bir aralıkta değerleri $\{1, -1\}$ kümesinde olan sürekli bir fonksiyon, ara değer teoremi gereğince sabittir.
:::

## Teorem

::: theorem thm:scv-fundamental (Eğrilerin yerel teorisinin temel teoremi)
$I$ bir aralık olsun, $\kappa : I \to \mathbb{R}$, $C^1$ sınıfından ve $\kappa > 0$ olsun, $\tau : I \to \mathbb{R}$ sürekli olsun.

1. Eğriliği $\kappa$ ve burulması $\tau$ olan, $C^3$ sınıfında bir birim hızlı $\boldsymbol{\beta} : I \to \mathbb{R}^3$ eğrisi vardır.
2. $s_0 \in I$, bir $\mathbf{p}_0$ noktası ve $\mathbf{B}_0 = \mathbf{T}_0 \times \mathbf{N}_0$ olan bir $\mathbf{T}_0, \mathbf{N}_0, \mathbf{B}_0$ ortonormal tabanı için, $\boldsymbol{\beta}(s_0) = \mathbf{p}_0$ olan ve $s_0$ noktasındaki çatısı $\mathbf{T}_0, \mathbf{N}_0, \mathbf{B}_0$ olan böyle tek bir eğri vardır.
3. $I$ üzerinde eğriliği $\kappa$ ve burulması $\tau$ olan iki birim hızlı eğri, bir yön koruyan rijit hareketle birbirine taşınır: $\boldsymbol{\beta}_2 = M \circ \boldsymbol{\beta}_1$.
:::

::: proof
*Varlık.* Önce $I = [a, b]$ olsun. $F$, $I$ üzerinde $F' = KF$ denkleminin çözümü olsun; burada $K$, @eq:scv-frenet-matrix içindendir ve $F(s_0)$, satırları $\mathbf{T}_0, \mathbf{N}_0, \mathbf{B}_0$ olan matristir (@thm:scv-linear-ode). Satırlarına $\mathbf{T}, \mathbf{N}, \mathbf{B}$ diyelim. @lem:scv-skew-orthonormal gereğince bunlar her $s$ için bir ortonormal taban oluşturur ve $\det F = \det F(s_0) = 1$ olduğundan $\mathbf{B} = \mathbf{T} \times \mathbf{N}$ olur. Şu eğriyi tanımlayalım:
$$ \boldsymbol{\beta}(s) = \mathbf{p}_0 + \int_{s_0}^s \mathbf{T}(u)\,du . $$
O zaman $\boldsymbol{\beta}' = \mathbf{T}$ vektörünün uzunluğu $1$'dir, ayrıca $\boldsymbol{\beta}'' = \mathbf{T}' = \kappa\mathbf{N}$ olur. $\kappa$ ile $\mathbf{N}$, $C^1$ sınıfından olduğundan $\boldsymbol{\beta}$, $C^3$ sınıfındadır. Eğriliği $\lVert \kappa\mathbf{N} \rVert = \kappa$, asal normali $\mathbf{T}'/\kappa = \mathbf{N}$, binormali $\mathbf{T} \times \mathbf{N} = \mathbf{B}$ olur. $\mathbf{B}' = -\tau\mathbf{N}$ olduğundan burulması $\tau$'dur (@def:torsion).

*Teklik.* $\tilde{\boldsymbol{\beta}}$, $s_0$ noktasındaki noktası ve çatısı aynı olan ikinci bir böyle eğri olsun. @thm:frenet-equations gereğince çatısı $\tilde F$, aynı $K$ ile $\tilde F' = K\tilde F$ denklemini ve $s_0$ noktasında aynı değeri sağlar. @thm:scv-linear-ode gereğince $\tilde F = F$ olur. Böylece $\tilde{\boldsymbol{\beta}}' = \mathbf{T} = \boldsymbol{\beta}'$ olur ve iki eğri $s_0$ noktasında çakıştığı için her yerde çakışır.

*Herhangi bir aralık.* $I$ kapalı ve sınırlı değilse, $s_0$ noktasını içeren ve $n$ ile büyüyen $[a_n, b_n]$ kapalı aralıklarının birleşimidir. Bu aralıklardaki eğriler, teklik gereğince kesişimlerinde çakışır ve birlikte $I$ üzerindeki eğriyi oluşturur.

*Rijit hareketler.* $\boldsymbol{\beta}_1$ ve $\boldsymbol{\beta}_2$ eğrilerinin eğriliği $\kappa$, burulması $\tau$ ve çatıları $F_1$ ile $F_2$ olsun. $Q$, $\boldsymbol{\beta}_1$ eğrisinin $s_0$ noktasındaki çatısını $\boldsymbol{\beta}_2$ eğrisinin çatısına götüren matris olsun: $Q = F_2(s_0)^{\mathsf T}F_1(s_0)$. $Q$ ortogonaldir ve $\det Q = 1 \cdot 1 = 1$ olur. $M(\mathbf{x}) = Q\mathbf{x} + \boldsymbol{\beta}_2(s_0) - Q\boldsymbol{\beta}_1(s_0)$ olsun. @prop:scv-invariance gereğince $M \circ \boldsymbol{\beta}_1$ eğrisinin eğriliği $\kappa$, burulması $\tau$ ve $s_0$ noktasındaki çatısı, satırlar olarak, $QF_1(s_0)$ olur. Bu, $\boldsymbol{\beta}_2$ eğrisinin $s_0$ noktasındaki çatısıdır ve $M(\boldsymbol{\beta}_1(s_0)) = \boldsymbol{\beta}_2(s_0)$ olur. Madde 2 gereğince $M \circ \boldsymbol{\beta}_1 = \boldsymbol{\beta}_2$ bulunur.
:::

Teorem, $\kappa > 0$ olan bir uzay eğrisinin biçiminin iki fonksiyonla belirlendiğini söyler: yay uzunluğunun fonksiyonları olarak eğriliği ve burulması. Bunlar eğrinin [doğal denklem]{.idx}leridir. $\kappa$'ları aynı, $\tau$'ları zıt olan iki eğri birbirinin ayna görüntüsüdür. @prop:scv-invariance gereğince birincinin ayna görüntüsünün burulması $-\tau$'dur ve madde 3 gereğince ikinciden bir yön koruyan hareketle farklıdır. Yani ikisi, yön değiştiren bir hareketle birbirinden farklıdır.

## Sabit eğrilik ve burulma

::: corollary cor:scv-helix-unique (Eğriliği ve burulması sabit olan eğriler)
$\kappa > 0$ ve $\tau$ sabit olsun. Eğriliği $\kappa$ ve burulması $\tau$ olan her birim hızlı eğri, bir yön koruyan rijit hareket farkıyla şu helistir:
$$ \boldsymbol{\beta}(s) = \big(r\cos(s/w), \, r\sin(s/w), \, cs/w\big) , \qquad r = \frac{\kappa}{\kappa^2 + \tau^2} , \quad c = \frac{\tau}{\kappa^2 + \tau^2} , \quad w = \sqrt{r^2 + c^2} . $$
$\tau = 0$ için bu, yarıçapı $1/\kappa$ olan bir çemberdir.
:::

::: proof
@ex:cur-helix-frenet gereğince bu helisin eğriliği $r/w^2$ ve burulması $c/w^2$ olur; bu $c \le 0$ için de geçerlidir. Verilen $r$ ve $c$ ile $w^2 = r^2 + c^2 = 1/(\kappa^2 + \tau^2)$ olur, bu yüzden $r/w^2 = \kappa$ ve $c/w^2 = \tau$ olur. Gerisini @thm:scv-fundamental teoreminin 3. maddesi yapar.
:::

Böylece helis, uzay eğrileri arasında çemberin düzlem eğrileri arasında oynadığı rolü oynar: her noktada aynı görünen tek eğridir. Her $\ell$ için, helisi kendi boyunca kaydıran bir rijit hareket, yani bir vida hareketi, $s$ parametreli noktayı $s + \ell$ parametreli noktaya taşır. @fig:scv-helix-family içindeki resim, $\kappa = 1$ olan helisleri gösterir. $\tau$, $0$ değerinden büyüdükçe çember, yarıçapı küçülen ve adımı önce büyüyüp sonra küçülen bir helise açılır.

::: figure fig:scv-helix-family {fig=g3-scv-helix-family width=1.0}
Eğriliği $\kappa = 1$ ve burulmaları $0$, $0.3$, $0.7$, $1.2$ ve $2$ olan, aynı uzunlukta beş birim hızlı eğri. Her biri yarıçapı $\kappa/(\kappa^2 + \tau^2)$ olan bir helistir ve ilki birim çemberdir.
:::

Aynı fikir periyodik fonksiyonlara da uygulanır. $\kappa$ ve $\tau$ fonksiyonlarının periyodu $\ell$ ise, $s \mapsto \boldsymbol{\beta}(s + \ell)$ eğrisinin eğriliği ve burulması $\boldsymbol{\beta}$'nınkilerle aynıdır.

::: corollary cor:scv-periodic (Periyodik eğrilik ve burulma)
$\kappa$ ve $\tau$, $\mathbb{R}$ üzerinde tanımlıysa ve periyotları $\ell > 0$ ise, öyle bir $M$ yön koruyan rijit hareketi vardır ki her $s$ için $\boldsymbol{\beta}(s + \ell) = M(\boldsymbol{\beta}(s))$ olur. Eğri, ancak ve ancak $M$ birim dönüşüm ise $\ell$ periyoduyla kapalıdır.
:::

::: proof
@thm:scv-fundamental teoreminin 3. maddesini $\boldsymbol{\beta}$ ve $s \mapsto \boldsymbol{\beta}(s + \ell)$ eğrilerine uygulamak $M$'yi verir. $M$ birim dönüşümse $\boldsymbol{\beta}(s + \ell) = \boldsymbol{\beta}(s)$ olur. Tersine, eğri $\ell$ periyoduyla kapalı olsun. O zaman $M$, $\boldsymbol{\beta}(s_0)$ noktasını sabit tutar ve doğrusal kısmı $Q$, $s_0$ noktasındaki çatıyı sabit tutar. Yani $Q = I$ olur ve $M$ birim dönüşümdür.
:::

Çoğu periyodik $\kappa$ ve $\tau$ için $M$ birim dönüşüm değildir ve eğri kapalı değildir. Periyotlar üzerindeki parçaları, @fig:scv-rebuild içindeki eğrinin gösterdiği gibi, birbirinin eş kopyalarıdır.

::: check chk:scv-fundamental
1. Hangi birim hızlı eğrilerde $\kappa = 2$ ve $\tau = 0$ olur? Hangilerinde $\kappa = 1$ ve $\tau = -1$ olur?
2. @lem:scv-skew-orthonormal ispatında $K^{\mathsf T} = -K$ nerede kullanılıyor?
3. Bir birim hızlı eğride $s \le 0$ için $\kappa(s) = 1$ ve $\tau(s) = 0$, $s > 0$ için $\kappa(s) = 1$ ve $\tau(s) = 1$ olsun. Eğriyi anlatın.
:::
