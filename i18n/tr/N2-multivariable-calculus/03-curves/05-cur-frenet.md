---
title: Frenet çatısı ve burulma
source: content/N2-multivariable-calculus/03-curves/05-cur-frenet.md
source_hash: "953c76ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uzayda bir eğri bükülebilir, bir düzlemden dışarı doğru burulabilir de. Bir helis ikisini birden yapar: ekseni çevresinde bükülür ve yükselir. Bu kısımda bir uzay eğrisinin her noktasına, onunla birlikte hareket eden üç ortonormal vektör bağlarız; bu vektörlerin dönüş biçimi iki sayı verir: eğrilik ve burulma.

## Çatı

$\boldsymbol{\beta}$, $\mathbb{R}^3$ içinde $C^3$ sınıfından birim hızlı bir eğri olsun ve her $s$ için eğriliği $\kappa(s) > 0$ olsun. Düzlemde olduğu gibi $\mathbf{T} = \boldsymbol{\beta}'$ birim teğet vektördür ve $\mathbf{T}'$, $\mathbf{T}$'ye ortogonaldir. Ayrıca $\lVert \mathbf{T}' \rVert = \kappa$ olur.

::: definition def:frenet-frame (Frenet çatısı)
$\boldsymbol{\beta}$ eğrisinin $s$ noktasındaki **Frenet çatısı** (Frenet frame) şu vektör üçlüsüdür:
$$ \mathbf{T} = \boldsymbol{\beta}' , \qquad \mathbf{N} = \frac{\mathbf{T}'}{\kappa} , \qquad \mathbf{B} = \mathbf{T} \times \mathbf{N} , $$
burada hepsi $s$ noktasında alınır. $\mathbf{N}$ vektörüne [asal normal]{.idx}, $\mathbf{B}$ vektörüne [binormal]{.idx} denir.
:::

::: lean def:frenet-frame
:::

$\mathbf{T}$ ve $\mathbf{N}$ vektörleri birim vektördür ve birbirine ortogonaldir. @prop:cross-orthogonal gereğince $\mathbf{B}$ ikisine de ortogonaldir ve $\lVert \mathbf{B} \rVert^2 = \lVert \mathbf{T} \rVert^2 \lVert \mathbf{N} \rVert^2 - (\mathbf{T} \cdot \mathbf{N})^2 = 1$ olur. Yani Frenet çatısı her noktada $\mathbb{R}^3$'ün ortonormal bir tabanıdır ve yönlendirmesi standart tabanınkiyle aynıdır. $\mathbf{T}$ ve $\mathbf{N}$ vektörleri [oskülatör düzlem]{.idx}i, yani oskülatör çemberi içeren düzlemi gerer. Herhangi bir parametreyle verilen regüler bir eğride $t$ anındaki Frenet çatısı, eğrinin yay uzunluğuyla yeniden parametrizasyonunun $s(t)$ noktasındaki çatısıdır.

Çatı için $\kappa > 0$ gerekir. Bir doğrunun bir parçası üzerinde $\mathbf{T}' = \mathbf{0}$ olur ve normal yön diye belirli bir yön yoktur.

## Burulma

$\mathbf{B}$ binormali oskülatör düzleme ortogonaldir. Eğri bir düzlemde kalıyorsa $\mathbf{B}$, o düzlemin sabit bir normal vektörüdür. Bu yüzden $\mathbf{B}$'nin değişimi, eğrinin oskülatör düzlemini ne kadar hızlı terk ettiğini ölçer. Bunu hesaplayalım. Vektörel çarpım için @eq:cur-product-rules çarpım kuralı gereğince şunu buluruz:
$$ \mathbf{B}' = \mathbf{T}' \times \mathbf{N} + \mathbf{T} \times \mathbf{N}' = \kappa \, \mathbf{N} \times \mathbf{N} + \mathbf{T} \times \mathbf{N}' = \mathbf{T} \times \mathbf{N}' . $$
Yani $\mathbf{B}'$, $\mathbf{T}$'ye ortogonaldir. $\lVert \mathbf{B} \rVert = 1$ olduğundan $\mathbf{B}$'ye de ortogonaldir. $\mathbf{T}, \mathbf{N}, \mathbf{B}$ ortonormal tabanında geriye yalnızca $\mathbf{N}$ yönü kalır ve $\mathbf{B}'$, $\mathbf{N}$'nin bir katıdır.

::: definition def:torsion (Burulma)
Şu bağıntıyı sağlayan $\tau(s)$ sayısına $\boldsymbol{\beta}$ eğrisinin $s$ noktasındaki **burulma** (torsion) değeri denir:
$$ \mathbf{B}'(s) = -\tau(s) \, \mathbf{N}(s) . $$
:::

::: lean def:torsion
:::

Eksi işareti, @ex:cur-helix-frenet örneğinde görüldüğü gibi, sıradan bir vida gibi dönen bir helisin burulmasını pozitif yapar. Eğrilikten farklı olarak burulmanın bir işareti vardır. Bir eğrinin ve aynadaki görüntüsünün burulmaları zıt işaretlidir.

::: theorem thm:frenet-equations (Frenet denklemleri) {lean="none: this library has only the first equation, not the equations for the normal and the binormal"}
$\boldsymbol{\beta}$, $\mathbb{R}^3$ içinde $C^3$ sınıfından, $\kappa > 0$ olan birim hızlı bir eğri olsun. O zaman şu eşitlikler geçerlidir:
$$ \mathbf{T}' = \kappa \mathbf{N} , \qquad \mathbf{N}' = -\kappa \mathbf{T} + \tau \mathbf{B} , \qquad \mathbf{B}' = -\tau \mathbf{N} . $$ {#eq:cur-frenet}
:::

::: proof
Birinci denklem $\mathbf{N}$'nin tanımıdır, üçüncüsü $\tau$'nun tanımıdır. İkinci denklem için $\mathbf{N}'$ vektörünü ortonormal tabanda yazarız: $\mathbf{N}' = (\mathbf{N}' \cdot \mathbf{T})\mathbf{T} + (\mathbf{N}' \cdot \mathbf{N})\mathbf{N} + (\mathbf{N}' \cdot \mathbf{B})\mathbf{B}$. Sabit olan $\mathbf{N} \cdot \mathbf{T} = 0$, $\mathbf{N} \cdot \mathbf{N} = 1$ ve $\mathbf{N} \cdot \mathbf{B} = 0$ çarpımlarının türevini alırız:
$$ \mathbf{N}' \cdot \mathbf{T} = -\mathbf{N} \cdot \mathbf{T}' = -\kappa , \qquad \mathbf{N}' \cdot \mathbf{N} = 0 , \qquad \mathbf{N}' \cdot \mathbf{B} = -\mathbf{N} \cdot \mathbf{B}' = \tau . $$
Bunlar aranan üç katsayıdır.
:::

Matris biçiminde bu denklemler, çatının çarpık simetrik bir matrisle döndüğünü söyler:
$$ \frac{d}{ds} \begin{pmatrix} \mathbf{T} \\ \mathbf{N} \\ \mathbf{B} \end{pmatrix} = \begin{pmatrix} 0 & \kappa & 0 \\ -\kappa & 0 & \tau \\ 0 & -\tau & 0 \end{pmatrix} \begin{pmatrix} \mathbf{T} \\ \mathbf{N} \\ \mathbf{B} \end{pmatrix} . $$
Çatı ortonormal kaldığı için matris çarpık simetriktir. Eğrilik, $\mathbf{T}$'nin $\mathbf{N}$'ye doğru dönme hızıdır. Burulma ise $\mathbf{N}$'nin $\mathbf{B}$'ye doğru dönme hızıdır; bu, teğet çevresinde bir dönmedir.

::: example ex:cur-helix-frenet (Bir helisin Frenet çatısı)
@ex:cur-arc-length-examples örneğindeki, yay uzunluğuyla parametrize edilmiş helisi alalım: $r > 0$ ve $w = \sqrt{r^2 + c^2}$ olmak üzere $\boldsymbol{\beta}(s) = (r\cos(s/w), \, r\sin(s/w), \, cs/w)$. $\theta = s/w$ yazalım. O zaman şunlar elde edilir:
$$ \mathbf{T} = \tfrac{1}{w}(-r\sin\theta, \, r\cos\theta, \, c) , \qquad \mathbf{T}' = \tfrac{1}{w^2}(-r\cos\theta, \, -r\sin\theta, \, 0) . $$
Yani $\kappa = r/w^2 = r/(r^2 + c^2)$ olur ve $\mathbf{N} = (-\cos\theta, -\sin\theta, 0)$ vektörü eğriden eksene doğru yatay olarak yönelir. Binormal şudur:
$$ \mathbf{B} = \mathbf{T} \times \mathbf{N} = \tfrac{1}{w}(c\sin\theta, \, -c\cos\theta, \, r) , \qquad \mathbf{B}' = \tfrac{c}{w^2}(\cos\theta, \sin\theta, 0) = -\tfrac{c}{w^2}\mathbf{N} . $$
Yani $\tau = c/(r^2 + c^2)$ olur. Hem eğrilik hem burulma sabittir. $c > 0$ için helis sıradan bir vida gibi yükselirken saat yönünün tersine döner ve burulması pozitiftir. $c = 0$ için helis yarıçapı $r$ olan bir çemberdir ve $\kappa = 1/r$, $\tau = 0$ olur. @fig:cur-helix-frenet içindeki resim çatıyı üç noktada gösteriyor.
:::

::: figure fig:cur-helix-frenet {fig=n2-helix-frenet width=0.7}
$(\cos t, \sin t, 0.25\,t)$ helisinin iki turu ve üç noktadaki Frenet çatısı. $\mathbf{T}$ teğeti eğriyi izler, $\mathbf{N}$ asal normali yatay olarak eksene yönelir ve $\mathbf{B}$ binormali eksenin yönüne yakındır. $\kappa$ ve $\tau$ sabit olduğundan bütün çatılar birbirine eştir.
:::

## Düzlem eğrileri

Burulma, bir eğrinin düzlemi nasıl terk ettiğini ölçer. Sıradaki önerme bunu bir yönde kesinleştirir; öbür yön @exr:cur-planar-torsion alıştırmasında isteniyor.

::: proposition prop:cur-torsion-zero-planar (Sıfır burulma düzlem eğrisi verir) {lean="none: the proof needs the second and third Frenet equations, which this library has not stated yet"}
$\boldsymbol{\beta}$, bir aralık üzerinde tanımlı, $\mathbb{R}^3$ içinde $C^3$ sınıfından birim hızlı bir eğri olsun ve her noktada $\kappa > 0$ ve $\tau = 0$ olsun. O zaman $\boldsymbol{\beta}$ bir düzlemde yer alır.
:::

::: proof
$\mathbf{B}' = -\tau \mathbf{N} = \mathbf{0}$ olduğundan, her koordinata uygulanan @prop:zero-derivative-constant gereğince binormal sabit bir $\mathbf{B}_0$ vektörüdür. Bir $s_0$ parametresi seçelim ve $g(s) = (\boldsymbol{\beta}(s) - \boldsymbol{\beta}(s_0)) \cdot \mathbf{B}_0$ olsun. O zaman $g' = \mathbf{T} \cdot \mathbf{B}_0 = 0$ olur, yani $g$ sabittir ve $g(s_0) = 0$'dır. Böylece her $\boldsymbol{\beta}(s)$ noktası, $\boldsymbol{\beta}(s_0)$ noktasından geçen ve normal vektörü $\mathbf{B}_0$ olan düzlemde yer alır.
:::

Herhangi bir parametreyle verilen bir eğri için @eq:cur-curvature-space formülüne benzer bir formül vardır:
$$ \tau = \frac{(\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'') \cdot \boldsymbol{\gamma}'''}{\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2} , $$ {#eq:cur-torsion-formula}
bu formül @exr:cur-torsion-formula alıştırmasında türetiliyor. Pay, sütunları $\boldsymbol{\gamma}'$, $\boldsymbol{\gamma}''$, $\boldsymbol{\gamma}'''$ olan bir determinanttır. Üç türev bir düzlemde yer aldığında bu determinant 0'dır. Bu yüzden bir düzlemde kalan eğrinin burulması 0'dır.

::: remark rem:cur-fundamental-theorem (Eğrilik ve burulma eğriyi belirler)
@eq:cur-frenet Frenet denklemleri, çatı için doğrusal bir diferansiyel denklem sistemidir. Bu tür sistemler üzerine bir teorem, bir aralıkta tanımlı sürekli $\kappa > 0$ ve $\tau$ fonksiyonları için eğriliği ve burulması bunlar olan birim hızlı bir eğrinin var olduğunu gösterir. Böyle iki eğriden biri, ötekinden bir dönme ve ardından bir öteleme ile elde edilir. Bu, eğrilerin yerel teorisinin temel teoremidir. Özellikle, sabit $\kappa > 0$ ve sabit $\tau \ne 0$ olan bir eğri bir helistir.
:::

::: check chk:cur-frenet
1. $(\cos t, \sin t, t)$ helisi için $t = 0$ noktasında $\mathbf{T}$, $\mathbf{N}$, $\mathbf{B}$, $\kappa$ ve $\tau$ değerlerini bulun.
2. Birim hızlı bir eğri her noktada $\mathbf{N}' = -\kappa\mathbf{T}$ koşulunu sağlıyor. Burulması kaçtır ve biçimi hakkında ne söyleyebilirsiniz?
:::
