---
title: "Eylemsizlik"
source: content/C8-classical-mechanics/06-rigid-bodies/03-rigb-inertia.md
source_hash: "178a42c5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kütlesi $m$ olan bir noktanın kinetik enerjisi $\frac12m\lvert\mathbf{v}\rvert^2$'dir. Dönen bir cisimde $\mathbf{v}$'nin yerini açısal hız, $m$'nin yerini ise simetrik bir matris alır.

## Eylemsizlik tensörü

@prop:rigb-velocities gereğince $\mathbf{b}_i$ noktasının hızı $\lvert\boldsymbol{\Omega} \times \mathbf{b}_i\rvert$'dir ve @prop:cross-orthogonal gereğince $\lvert\boldsymbol{\Omega} \times \mathbf{b}\rvert^2 = \lvert\boldsymbol{\Omega}\rvert^2\lvert\mathbf{b}\rvert^2 - (\boldsymbol{\Omega} \cdot \mathbf{b})^2$'dir. Bu, $\boldsymbol{\Omega}$'ya göre bir kuadratik formdur.

::: definition def:rigb-inertia-tensor (Eylemsizlik tensörü)
Cismin $\mathbf{0}$ etrafındaki **eylemsizlik tensörü** (inertia tensor) şu simetrik matristir:
$$ \mathbb{I} = \sum_i m_i\bigl(\lvert\mathbf{b}_i\rvert^2\,I - \mathbf{b}_i\mathbf{b}_i^{\mathsf T}\bigr) . $$ {#eq:rigb-inertia}
:::

::: lean def:rigb-inertia-tensor
:::

Demek ki kinetik enerji şudur:
$$ T = \tfrac12\sum_i m_i\lvert\boldsymbol{\Omega} \times \mathbf{b}_i\rvert^2 = \tfrac12\,\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega} . $$ {#eq:rigb-kinetic}
Bir $\mathbf{n}$ birim vektörü için $\mathbb{I}\mathbf{n} \cdot \mathbf{n} = \sum_i m_i\lvert\mathbf{n} \times \mathbf{b}_i\rvert^2$ sayısı, kütlelerin, $\mathbf{n}$'nin doğrusuna uzaklıklarının kareleriyle çarpımlarının toplamıdır. Bu, o eksen etrafındaki eylemsizlik momentidir (@def:moment-of-inertia). $\mathbb{I}$ matrisi sabittir, çünkü $\mathbf{b}_i$'ler sabittir. Uzay çatısında matris $R\,\mathbb{I}R^{\mathsf T}$ olurdu ve bu, cisimle birlikte değişir.

Açısal momentumun matrisi de aynıdır. Uzayda $\mathbf{M}_s = \sum_i m_i\,\mathbf{x}_i \times \mathbf{x}_i'$'dür (@def:nwtn-angular-momentum). @prop:rigb-velocities ve @eq:rigb-cross-rotation gereğince bu, $R\sum_i m_i\,\mathbf{b}_i \times (\boldsymbol{\Omega} \times \mathbf{b}_i)$'dir. $\mathbf{b} \times (\boldsymbol{\Omega} \times \mathbf{b}) = \lvert\mathbf{b}\rvert^2\boldsymbol{\Omega} - (\mathbf{b} \cdot \boldsymbol{\Omega})\mathbf{b}$ özdeşliği şunu verir:
$$ \mathbf{M}_s = R\,\mathbf{M} , \qquad \mathbf{M} = \mathbb{I}\,\boldsymbol{\Omega} . $$ {#eq:rigb-momentum}
$\mathbf{M}$ vektörü, cisim çatısındaki açısal momentumdur. Genel olarak $\boldsymbol{\Omega}$'ya paralel değildir ve bölümün geri kalanı bu olgu hakkındadır.

::: definition def:rigb-principal-moments (Asal eylemsizlik momentleri)
$\mathbb{I}$'nın $I_1, I_2, I_3$ özdeğerlerine cismin $\mathbf{0}$ etrafındaki **asal eylemsizlik momentleri** (principal moments of inertia) denir. Özvektörlerden oluşan bir ortonormal tabanın doğruları cismin asal eksenleridir.
:::

::: lean def:rigb-principal-moments
:::

@cor:principal-axes gereğince böyle bir taban vardır. Cisim koordinatlarını, eksenler koordinat eksenleri olacak biçimde döndürürüz. O zaman $\mathbb{I} = \operatorname{diag}(I_1, I_2, I_3)$ ve $2T = I_1\Omega_1^2 + I_2\Omega_2^2 + I_3\Omega_3^2$'dir.

@eq:rigb-kinetic gereğince $\mathbb{I}\mathbf{w} \cdot \mathbf{w} \ge 0$'dır ve bu, yalnızca bütün $\mathbf{b}_i$'ler $\mathbf{w}$'ye paralelse $0$'dır. Demek ki @def:rigb-rigid-body anlamında bir katı cisim için $\mathbb{I}$ matrisi pozitif tanımlıdır ve $I_1, I_2, I_3 > 0$'dır. Kütle $\mathbf{0}$'dan geçen bir doğru üzerindeyse en az bir moment $0$'dır ve $\mathbb{I}$'nın tersi yoktur. Bu kısmın formülleri böyle bir cisim için de geçerlidir, ama aşağıdaki Euler denklemleri $I_i > 0$ gerektirir.

## Momentleri hesaplamak

::: example ex:rigb-rod-box-cube (Bir çubuk, bir kutu ve bir küp)
Üçünün de yoğunluğu sabit, kütlesi $m$'dir ve $\mathbf{0}$ merkezdir.

1. $\mathbf{e}_3$ boyunca, uzunluğu $l$ olan ince bir çubuk: $\int b_3^2 = \frac ml\int_{-l/2}^{l/2}z^2\,dz = \frac{1}{12}ml^2$. Demek ki $I_1 = I_2 = \frac{1}{12}ml^2$ ve $I_3 = 0$'dır.
2. Eksenler boyunca kenarları $a_1, a_2, a_3$ olan bir kutu: $\rho\,b_j^2$'nin integrali, çubukta olduğu gibi, $\frac{1}{12}ma_j^2$'dir ve $b_jb_k$ çarpımlarının integrali simetri nedeniyle $0$'dır. Demek ki
$$ I_1 = \tfrac{1}{12}m(a_2^2 + a_3^2) , \qquad I_2 = \tfrac{1}{12}m(a_3^2 + a_1^2) , \qquad I_3 = \tfrac{1}{12}m(a_1^2 + a_2^2) . $$ {#eq:rigb-box}
3. Kenarı $a$ olan bir küp için $\mathbb{I} = \frac16ma^2I$'dır. Demek ki merkezden geçen her eksen bir asal eksendir ve küpün bir köşegeni etrafındaki moment de $\frac16ma^2$'dir.
:::

En uzun kenarın momenti en küçüktür. Bir A4 kâğıdının kenarlarının oranı $\sqrt2$'dir. $a_1 = \sqrt2\,a_2$ ve $a_3 = 0$ ile @eq:rigb-box formülü $1 : 2 : 3$ momentlerini verir. Bu bizim standart cismimizdir: uygun bir birimde $I = (1, 2, 3)$.

::: proposition prop:rigb-parallel-axis (Paralel eksenler)
$m$ cismin kütlesi, $\mathbb{I}_c$ kütle merkezi etrafındaki eylemsizlik tensörü ve $\mathbf{a}$, başka bir $P$ noktasından kütle merkezine giden vektör olsun. Eksenler paralel olmak üzere, $P$ etrafındaki eylemsizlik tensörü şudur:
$$ \mathbb{I}_P = \mathbb{I}_c + m\bigl(\lvert\mathbf{a}\rvert^2\,I - \mathbf{a}\mathbf{a}^{\mathsf T}\bigr) . $$ {#eq:rigb-parallel-axis}
:::

::: proof
$P$'den bakıldığında noktalar, $\sum_i m_i\mathbf{b}_i = \mathbf{0}$ olmak üzere, $\mathbf{a} + \mathbf{b}_i$'dir. Bir $\mathbf{w}$ vektörü için
$$ \mathbb{I}_P\mathbf{w} \cdot \mathbf{w} = \sum_i m_i\lvert\mathbf{w} \times \mathbf{a} + \mathbf{w} \times \mathbf{b}_i\rvert^2 = m\lvert\mathbf{w} \times \mathbf{a}\rvert^2 + \mathbb{I}_c\mathbf{w} \cdot \mathbf{w} . $$
Karma terim $2(\mathbf{w} \times \mathbf{a}) \cdot (\mathbf{w} \times \sum_i m_i\mathbf{b}_i) = 0$'dır. Kuadratik formları aynı olan iki simetrik matris eşittir.
:::

::: lean prop:rigb-parallel-axis
:::

Demek ki her yön için en küçük moment, kütle merkezinden geçen eksen etrafındaki momenttir ve $d$ uzaklığındaki bir eksen $md^2$ ekler.

::: proposition prop:rigb-triangle (Hangi momentler olanaklıdır)
Asal momentler $I_1 + I_2 \ge I_3$, $I_2 + I_3 \ge I_1$ ve $I_3 + I_1 \ge I_2$ eşitsizliklerini sağlar. $I_1 + I_2 = I_3$ eşitliği, ancak ve ancak bütün kütle $b_3 = 0$ düzleminde bulunuyorsa geçerlidir.
:::

::: lean prop:rigb-triangle
:::

İspat @exr:rigb-triangle alıştırmasıdır. Demek ki hiçbir cismin momentleri $1, 1, 3$ değildir. $1, 2, 3$ momentleri, düz bir cismin verdiği uç durumdur.

@fig:rigb-ellipsoid, bir kutu için $\mathbb{I}\mathbf{w} \cdot \mathbf{w} = 1$ kümesini, yani kutunun eylemsizlik elipsoidini gösteriyor. Elipsoidin $\mathbf{n}$ birim vektörünün yönündeki noktalarının $\mathbf{0}$'dan uzaklığı $1/\sqrt{\mathbb{I}\mathbf{n} \cdot \mathbf{n}}$'dir. Elipsoit, momentin küçük olduğu yönde uzundur, dolayısıyla biçimi kabaca cismin biçimidir.

::: figure fig:rigb-ellipsoid {fig=c8-rigb-ellipsoid width=0.7}
Kenarları $1.6$, $1$, $0.5$ olan bir kutu ve uygun bir ölçekle çizilmiş $\mathbb{I}\mathbf{w} \cdot \mathbf{w} = 1$ eylemsizlik elipsoidi. İkisinin asal eksenleri aynıdır ve elipsoidin en uzun ekseni en uzun kenar boyuncadır.
:::

::: check chk:rigb-inertia
1. Dört eşit kütle, $b_3 = 0$ düzleminde, merkezi $\mathbf{0}$ olan bir karenin köşelerindedir. $I_1 = I_2$ ve $I_3 = 2I_1$ olduğunu gösterin.
2. $\mathbb{I}$ hangi cisimler için pozitif tanımlı değildir?
3. Bir cismin bir eksen etrafındaki momenti $5$, kütlesi $2$'dir ve eksenin kütle merkezinden uzaklığı $1$'dir. Kütle merkezinden $2$ uzaklığındaki paralel eksen etrafındaki momentini bulun.
:::
