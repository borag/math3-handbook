---
title: n boyutta Gauss integralleri
source: content/N2-multivariable-calculus/11-change-of-variables/06-cov-gaussian.md
source_hash: "e24cbcf5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Olasılık teorisindeki normal dağılımların yoğunlukları $e^{-q(\mathbf{x})}$ biçimindedir. Burada $q$ bir kuadratik formdur. Bir yoğunluk elde etmek için $e^{-q}$ fonksiyonunun $\mathbb{R}^n$ üzerindeki integraline bölmemiz gerekir. Bu kısım o integrali doğrusal bir değişken değiştirmeyle hesaplar. Aynı fikir, yani bir kuadratik formun kareler toplamı olduğu koordinatları seçmek, A1'de simetrik bir matrisin köşegen biçimi olarak karşımıza çıkmıştı.

## Standart durum

Negatif olmayan fonksiyonların $\mathbb{R}^n$ üzerindeki has olmayan integralleri, @sec:mult-improper içindeki gibi, $Q_a = [-a, a]^n$ küpleri üzerindeki limitlerdir. $\mathbb{R}^n$'yi dolduran, artan ve Jordan ölçülebilir kümelerden oluşan her başka aile de, bir ailenin her kümesi öbür ailenin bir kümesinde yer aldığı sürece aynı limiti verir. İspat, düzlemdeki kareler ve diskler için yapılanla aynıdır.

$Q_a$ küpü üzerinde $e^{-\lVert \mathbf{x} \rVert^2} = e^{-x_1^2} \cdots e^{-x_n^2}$ fonksiyonu bir çarpımdır. Bu yüzden Fubini teoremi (@cor:mult-iterated) gereğince şunu buluruz:
$$ \int_{Q_a} e^{-\lVert \mathbf{x} \rVert^2} \, d\mathbf{x} = \Big( \int_{-a}^a e^{-t^2} \, dt \Big)^n \to \pi^{n/2} , $$
burada limit @prop:gaussian-integral-polar gereğincedir. Dolayısıyla şu eşitlik geçerlidir:
$$ \int_{\mathbb{R}^n} e^{-\lVert \mathbf{x} \rVert^2} \, d\mathbf{x} = \pi^{n/2} . $$ {#eq:cov-gauss-standard}

## Pozitif tanımlı formlar

$A$, $n \times n$ boyutunda simetrik bir matris olsun. Her $\mathbf{x} \ne \mathbf{0}$ için $\mathbf{x} \cdot A\mathbf{x} > 0$ ise $\mathbf{x} \cdot A\mathbf{x}$ kuadratik formu pozitif tanımlıdır. A1'deki spektral teorem (@thm:spectral-real) gereğince $A = Q \Lambda Q^{\mathsf{T}}$ yazılır. Burada $Q$ ortogonal bir matristir, $\Lambda$ ise $\lambda_1, \dots, \lambda_n$ özdeğerlerinden oluşan bir köşegen matristir. Form ancak ve ancak bütün $\lambda_i > 0$ ise pozitif tanımlıdır ve bu durumda $\det A = \lambda_1 \cdots \lambda_n > 0$ olur.

::: proposition prop:gaussian-integral-rn ($\mathbb{R}^n$ içinde Gauss integrali) {lean="none: this library has only the case where the matrix is a positive multiple of the identity, not of each positive definite matrix"}
$A$, $n \times n$ boyutunda simetrik ve pozitif tanımlı bir matris olsun. O zaman şu eşitlik geçerlidir:
$$ \int_{\mathbb{R}^n} e^{-\mathbf{x} \cdot A\mathbf{x}} \, d\mathbf{x} = \frac{\pi^{n/2}}{\sqrt{\det A}} . $$ {#eq:cov-gauss-rn}
:::

::: proof
$\Lambda^{-1/2}$, elemanları $1/\sqrt{\lambda_i}$ olan köşegen matris olsun ve $B = Q \Lambda^{-1/2}$ alalım. O zaman şu eşitlik geçerlidir:
$$ B^{\mathsf{T}} A B = \Lambda^{-1/2} Q^{\mathsf{T}} Q \Lambda Q^{\mathsf{T}} Q \Lambda^{-1/2} = \Lambda^{-1/2} \Lambda \Lambda^{-1/2} = I , $$
bu yüzden $\mathbf{x} = B\mathbf{u}$ için $\mathbf{x} \cdot A\mathbf{x} = \mathbf{u} \cdot B^{\mathsf{T}} A B \mathbf{u} = \lVert \mathbf{u} \rVert^2$ buluruz. $Q$'nun determinantı $\pm 1$'dir, dolayısıyla $|\det B| = 1/\sqrt{\lambda_1 \cdots \lambda_n} = 1/\sqrt{\det A}$ olur. @thm:linear-change-volume gereğince şunu buluruz:
$$ \int_{B(Q_a)} e^{-\mathbf{x} \cdot A\mathbf{x}} \, d\mathbf{x} = \frac{1}{\sqrt{\det A}} \int_{Q_a} e^{-\lVert \mathbf{u} \rVert^2} \, d\mathbf{u} . $$
$B(Q_a)$ paralelyüzleri $a$ ile birlikte büyür ve $\mathbb{R}^n$'yi doldurur. Bunların her biri bir $Q_b$ küpünün içinde yer alır ve her $Q_b$ küpü bir $B(Q_a)$ içinde yer alır, çünkü $B$ ve $B^{-1}$ uzunlukları en çok $\lVert B \rVert$ ve $\lVert B^{-1} \rVert$ çarpanlarıyla değiştirir. Bu yüzden $a \to \infty$ iken sol taraf $\mathbb{R}^n$ üzerindeki integrale, sağ taraf ise @eq:cov-gauss-standard gereğince $\pi^{n/2} / \sqrt{\det A}$ değerine yakınsar.
:::

@fig:cov-ellipse-area değişken değiştirmeyi $n = 2$ için gösteriyor. $\mathbf{x} \cdot A\mathbf{x}$ ifadesinin düzey kümeleri, eksenleri $A$'nın özvektörleri doğrultusunda olan elipslerdir. $B$ dönüşümü çemberleri bu elipslere gönderir ve $1/\sqrt{\det A}$ çarpanı, $\mathbf{x} \cdot A\mathbf{x} \le 1$ elipsinin alanının $\pi$'ye bölünmüş hâlidir.

::: figure fig:cov-ellipse-area {fig=n2-ellipse-area width=0.85}
$A = \begin{bmatrix} 1 & 1/2 \\ 1/2 & 1 \end{bmatrix}$ olmak üzere $x^2 + xy + y^2 = \mathbf{x} \cdot A\mathbf{x}$ formu. (a) $\mathbf{u}$-düzleminde $\lVert \mathbf{u} \rVert = 0.5, 1, 1.5$ çemberleri. (b) Bunların $B = Q\Lambda^{-1/2}$ altındaki görüntüleri, $x^2 + xy + y^2 = 0.25, 1, 2.25$ düzey eğrileridir. Özdeğerler $(1, 1)$ yönünde $\frac32$, $(1, -1)$ yönünde $\frac12$'dir, bu yüzden elipsler $(1, -1)$ yönünde uzundur. Boyalı $x^2 + xy + y^2 \le 1$ elipsinin alanı $\pi/\sqrt{\det A} = 2\pi/\sqrt3 \approx 3.628$'dir.
:::

::: example ex:cov-gauss-2d (Düzlemde bir Gauss fonksiyonu)
$q(x, y) = x^2 + xy + y^2$ için matris $A = \begin{bmatrix} 1 & 1/2 \\ 1/2 & 1 \end{bmatrix}$ ve $\det A = \frac34$'tür. Böylece şunu buluruz:
$$ \iint_{\mathbb{R}^2} e^{-(x^2 + xy + y^2)} \, dA = \frac{\pi}{\sqrt{3/4}} = \frac{2\pi}{\sqrt3} \approx 3.6276 . $$
Bunu özvektörler kullanmadan kontrol etmek için tam kareye tamamlayın: $x^2 + xy + y^2 = (x + y/2)^2 + \frac34 y^2$. $x$ üzerindeki iç integral her $y$ için $\sqrt\pi$'dir, dış integral ise $\int e^{-3y^2/4} \, dy = \sqrt{4\pi/3}$'tür. Çarpım $\pi \cdot 2/\sqrt3$ eder.
:::

## Normal dağılım

$\Sigma$ simetrik ve pozitif tanımlı bir matris, $\boldsymbol{\mu}$ da $\mathbb{R}^n$ içinde bir vektör olsun. @eq:cov-gauss-rn eşitliğini $\det A = 2^{-n} / \det\Sigma$ olan $A = \frac12 \Sigma^{-1}$ ile uygulayın ve merkezi $\boldsymbol{\mu}$ noktasına taşıyın. Bu, integrali değiştirmez. Sonuç şudur:
$$ \int_{\mathbb{R}^n} \exp\Big( -\frac12 (\mathbf{x} - \boldsymbol{\mu}) \cdot \Sigma^{-1} (\mathbf{x} - \boldsymbol{\mu}) \Big) \, d\mathbf{x} = (2\pi)^{n/2} \sqrt{\det\Sigma} . $$
Dolayısıyla
$$ \frac{1}{(2\pi)^{n/2} \sqrt{\det\Sigma}} \exp\Big( -\frac12 (\mathbf{x} - \boldsymbol{\mu}) \cdot \Sigma^{-1} (\mathbf{x} - \boldsymbol{\mu}) \Big) $$
fonksiyonunun integrali 1'dir. Bu fonksiyon, ortalaması $\boldsymbol{\mu}$ ve kovaryans matrisi $\Sigma$ olan, $\mathbb{R}^n$ üzerindeki normal dağılımın yoğunluğudur. $n = 1$ ve $\Sigma = (\sigma^2)$ için bu, P1'deki $\frac{1}{\sigma\sqrt{2\pi}} e^{-(x - \mu)^2 / (2\sigma^2)}$ yoğunluğudur. $\sqrt{\det\Sigma}$ çarpanı, standart normal bir vektörü bu vektöre dönüştüren doğrusal dönüşümün hacim çarpanıdır.

::: pitfall pit:cov-gauss-positive
Formül pozitif tanımlı bir $A$ ister. Bir özdeğer 0 ya da negatifse, integrand özvektör yönünde 0'a yakınsamaz ve integral sonsuzdur. Örneğin $x^2 + 3xy + y^2$ formunun matrisi için $\det A = 1 - \frac94 < 0$'dır ve @eq:cov-gauss-rn negatif bir sayının karekökünü almak zorunda kalırdı. $y = -x$ doğrusu boyunca form $-x^2$'dir ve integrand büyür.
:::

::: check chk:cov-gaussian
1. $\iint_{\mathbb{R}^2} e^{-(2x^2 + 3y^2)} \, dA$ integralini hesaplayın.
2. $\int_{\mathbb{R}^3} e^{-(x^2 + y^2 + z^2 + 2xy)} \, d\mathbf{x}$ integralini, sonluysa hesaplayın; değilse nedenini açıklayın.
:::
