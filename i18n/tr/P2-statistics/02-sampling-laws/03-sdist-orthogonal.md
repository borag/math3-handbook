---
title: Normal vektörlerin ortogonal dönüşümleri
source: content/P2-statistics/02-sampling-laws/03-sdist-orthogonal.md
source_hash: "2c4ed915"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ içindeki bir standart normal $\mathbf{Z}$ vektörünün yoğunluğu şudur:
$$ \prod_{i=1}^n \frac{1}{\sqrt{2\pi}} e^{-z_i^2/2} = (2\pi)^{-n/2} e^{-\lVert \mathbf{z} \rVert^2 / 2} . $$
Bu yoğunluk $\mathbf{z}$ noktasına yalnızca uzunluğu aracılığıyla bağlıdır. Yani dağılımın ayrıcalıklı bir yönü yoktur: uzayın bir dönmesi onu değiştirmez. Bu kısım bu gözlemi bir araca dönüştürür. Standart normal bir vektörün herhangi bir ortonormal tabandaki koordinatları da bağımsız ve standart normaldir. Sonraki iki kısmın bütün sonuçlarının arkasında bu olgu vardır.

## Dönmeler standart normal dağılımı korur

::: proposition prop:sdist-orthogonal-invariance (Ortogonal değişmezlik)
$\mathbf{Z}$, $\mathbb{R}^n$ içinde standart normal bir vektör olsun ve $Q$, $n \times n$ boyutlu bir ortogonal matris olsun. O zaman $Q\mathbf{Z}$ standart normal bir vektördür. Daha genel olarak, $\mathbf{X} \sim \mathcal{N}_n(\boldsymbol{\mu}, \sigma^2 I)$ ise $Q\mathbf{X} \sim \mathcal{N}_n(Q\boldsymbol{\mu}, \sigma^2 I)$ olur.
:::

::: proof
@thm:sdist-mvn-affine gereğince $Q\mathbf{X}$ normaldir; ortalaması $Q\boldsymbol{\mu}$, kovaryans matrisi $Q(\sigma^2 I)Q^{\mathsf T} = \sigma^2 QQ^{\mathsf T} = \sigma^2 I$ olur, çünkü $Q$ ortogonaldir (@def:orthogonal-matrix). İlk ifade $\boldsymbol{\mu} = \mathbf{0}$, $\sigma = 1$ durumudur.
:::

::: lean prop:sdist-orthogonal-invariance
:::

Önerme, $\sigma^2 I$ biçiminde bir kovaryans matrisi ister. Başka bir $\Sigma$ için $Q\mathbf{X}$ vektörünün kovaryans matrisi $Q\Sigma Q^{\mathsf T}$ genel olarak $\Sigma$ değildir ve bir dönme, @fig:sdist-mvn-contours içindeki elipslerin eksenlerini çevirir.

$\mathbf{u}_1, \ldots, \mathbf{u}_n$, $\mathbb{R}^n$ için bir ortonormal taban olsun (@def:orthonormal). $\mathbf{Z}$ vektörünün bu tabandaki koordinatları $\mathbf{u}_i^{\mathsf T}\mathbf{Z}$ sayılarıdır ve bunlar, satırları $\mathbf{u}_i^{\mathsf T}$ olan $Q$ matrisi için $Q\mathbf{Z}$ vektörünün bileşenleridir. Bu $Q$ ortogonaldir, bu yüzden önerme şunu verir:

$$ \text{koordinatlar } \mathbf{u}_1^{\mathsf T}\mathbf{Z}, \ldots, \mathbf{u}_n^{\mathsf T}\mathbf{Z} \text{ bağımsızdır ve hepsi } \mathcal{N}(0, 1) . $$ {#eq:sdist-coordinates}

::: example ex:sdist-sum-difference (İki ölçümün toplamı ve farkı)
Sara bir uzunluğu iki kez ölçer. Okuduğu iki değer, $X_1$ ve $X_2$, bağımsızdır ve dağılımları $\mathcal{N}(\mu, \sigma^2)$'dir. $\mathbf{u}_1 = \frac{1}{\sqrt 2}(1, 1)^{\mathsf T}$, $\mathbf{u}_2 = \frac{1}{\sqrt 2}(1, -1)^{\mathsf T}$ ortonormal tabanını alın; bu, eksenlerin $45^\circ$ çevrilmesi ve birinin ters yöne alınmasıdır. @prop:sdist-orthogonal-invariance gereğince şu iki koordinat
$$ \frac{X_1 + X_2}{\sqrt 2} \sim \mathcal{N}(\sqrt 2 \, \mu, \sigma^2) , \qquad \frac{X_1 - X_2}{\sqrt 2} \sim \mathcal{N}(0, \sigma^2) $$
bağımsızdır. Böylece $\overline{X} = \frac{X_1 + X_2}{2}$ ortalaması $X_1 - X_2$ farkından, dolayısıyla $S^2 = \frac{(X_1 - X_2)^2}{2}$ değerinden de bağımsızdır ve $\frac{S^2}{\sigma^2}$, standart normal bir değişkenin karesidir. Bu, @sec:sdist-normal-sample kısmındaki sonucun $n = 2$ durumudur.
:::

## Ortogonal alt uzaylara izdüşümler

@eq:sdist-coordinates içindeki koordinatlar gruplanabilir. $L_1, \ldots, L_m$, $\mathbb{R}^n$ içinde ikişer ikişer ortogonal olan ve birlikte $\mathbb{R}^n$'yi geren alt uzaylar olsun; yani $\mathbb{R}^n = L_1 \oplus \cdots \oplus L_m$. $P_j$, $L_j$ üzerine izdüşüm matrisi olsun (@prop:orth-projection-matrix). Bu matris simetriktir ve $P_j^2 = P_j$ sağlar. $i \ne j$ için $P_iP_j = 0$ olur, çünkü $P_j$ matrisinin görüntüsü $L_i$ alt uzayına ortogonaldir. Bir vektör, ortogonal parçalarla $\mathbf{z} = P_1\mathbf{z} + \cdots + P_m\mathbf{z}$ biçiminde ayrışır.

::: corollary cor:sdist-independent-projections (Ortogonal alt uzaylara izdüşümler bağımsızdır)
$\mathbf{Z}$, $\mathbb{R}^n$ içinde standart normal bir vektör olsun ve $P_1, \ldots, P_m$, ikişer ikişer ortogonal $L_1, \ldots, L_m$ alt uzayları üzerine izdüşüm matrisleri olsun. O zaman $P_1\mathbf{Z}, \ldots, P_m\mathbf{Z}$ vektörleri bağımsızdır ve $P_j\mathbf{Z} \sim \mathcal{N}_n(\mathbf{0}, P_j)$ olur.
:::

::: proof
Vektörleri, uzunluğu $mn$ olan tek bir $B\mathbf{Z}$ vektöründe üst üste dizin; burada $B$, $P_1, \ldots, P_m$ bloklarını alt alta taşıyan $mn \times n$ boyutlu matristir. @thm:sdist-mvn-affine gereğince $B\mathbf{Z}$ normaldir ve kovaryans matrisi $BB^{\mathsf T}$'dir; bu matrisin $(i, j)$ bloğu $P_iP_j^{\mathsf T} = P_iP_j$'dir. $i \ne j$ için bu blok 0'dır, bu yüzden @thm:sdist-mvn-independence gereğince $P_j\mathbf{Z}$ blokları bağımsızdır. $(j, j)$ bloğu $P_j^2 = P_j$ olur.
:::

::: lean cor:sdist-independent-projections
:::

Normal veride, verinin korelasyonsuz parçaları bağımsız bilgi taşır. Ortalaması $\mu\mathbf{1}$ olan bir örneklem için, $\mathbf{1} = (1, \ldots, 1)^{\mathsf T}$ doğrusu üzerine izdüşüm $\overline{X}$ değerini, onun ortogonal tümleyeni üzerine izdüşüm ise $X_i - \overline{X}$ sapmalarını taşır. @sec:sdist-normal-sample kısmı tam olarak bu ayrışımı kullanır.

## Helmert matrisi

$\mathbf{1}$ yönüyle başlayan bir ortonormal taban, bu ayrışımı somut hâle getirir. Jeodezist Friedrich Robert Helmert, 1876'da normal hataların örneklem varyansının dağılımını bulmak için şu tabanı kullandı [@helmert1876].

::: definition def:sdist-helmert-matrix (Helmert matrisi)
$n \ge 2$ olsun. İlk satırı $\frac{1}{\sqrt n}(1, 1, \ldots, 1)$ olan ve $k = 1, \ldots, n - 1$ için $k + 1$ numaralı satırı aşağıdaki gibi olan $n \times n$ boyutlu $H$ matrisine $n$ mertebeli **Helmert matrisi** (Helmert matrix) denir:
$$ \mathbf{h}_{k+1}^{\mathsf T} = \frac{1}{\sqrt{k(k + 1)}} (\underbrace{1, \ldots, 1}_{k}, -k, 0, \ldots, 0) . $$
:::

::: lean def:sdist-helmert-matrix
:::

Matris ortogonaldir. $k + 1$ numaralı satırın uzunluğunun karesi $\frac{k + k^2}{k(k + 1)} = 1$'dir ve elemanlarının toplamı 0'dır, bu yüzden bu satır ilk satıra ortogonaldir. $k < l$ için $l + 1$ numaralı satır, $k + 1$ numaralı satırın sıfırdan farklı elemanlarının bulunduğu ilk $k + 1$ yerde sabittir, bu yüzden bu iki satır ortogonaldir. $n = 4$ için:
$$ H = \begin{pmatrix} \frac12 & \frac12 & \frac12 & \frac12 \\ \frac{1}{\sqrt 2} & -\frac{1}{\sqrt 2} & 0 & 0 \\ \frac{1}{\sqrt 6} & \frac{1}{\sqrt 6} & -\frac{2}{\sqrt 6} & 0 \\ \frac{1}{\sqrt{12}} & \frac{1}{\sqrt{12}} & \frac{1}{\sqrt{12}} & -\frac{3}{\sqrt{12}} \end{pmatrix} . $$

Bir $\mathbf{x}$ veri vektörü için $\mathbf{Y} = H\mathbf{x}$ olsun. İlk koordinat $Y_1 = \frac{1}{\sqrt n}\sum_i x_i = \sqrt n \, \overline{x}$ olur. $Y_{k+1}$ koordinatı $x_{k+1}$ değerini $x_1, \ldots, x_k$ değerlerinin ortalamasıyla karşılaştırır: $\overline{x}_k - x_{k+1}$ farkının bir katıdır. Ortogonal bir matris uzunlukları korur (@prop:orthogonal-matrix), bu yüzden $\sum_i Y_i^2 = \sum_i x_i^2$ ve
$$ Y_2^2 + \cdots + Y_n^2 = \sum_{i=1}^n x_i^2 - n\overline{x}^2 = \sum_{i=1}^n (x_i - \overline{x})^2 . $$ {#eq:sdist-helmert-split}
Sapmaların kareleri toplamı, $\overline{x}$ içermeyen $n - 1$ koordinatın kareleri toplamıdır. @fig:sdist-helmert içindeki resim, $n = 3$ için geometriyi gösterir.

::: figure fig:sdist-helmert {fig=p2-sdist-helmert width=0.8}
$\mathbb{R}^3$ içinde $\mathbf{x} = (1, 2, 6)^{\mathsf T}$ veri vektörü, onun $\mathbf{1}$ doğrusu üzerindeki $\overline{x}\mathbf{1} = (3, 3, 3)^{\mathsf T}$ izdüşümü ve $\mathbf{1}$'e ortogonal olan $\mathbf{x} - \overline{x}\mathbf{1} = (-2, -1, 3)^{\mathsf T}$ artığı. Uzunlukların kareleri $41 = 27 + 14$ olur ve $14$, sapmaların kareleri toplamıdır, yani $2S^2$. Artık, açık renkli bir disk olarak çizilen $x_1 + x_2 + x_3 = 0$ düzlemi içinde yer alır.
:::

$H$ matrisini $\mathbf{X} \sim \mathcal{N}_n(\mu\mathbf{1}, \sigma^2 I)$ normal örneklemine uygulayın. @prop:sdist-orthogonal-invariance gereğince $\mathbf{Y} = H\mathbf{X} \sim \mathcal{N}_n(H\mu\mathbf{1}, \sigma^2 I)$ olur. $H$ matrisinin $2, \ldots, n$ numaralı satırları $\mathbf{1}$'e ortogonaldir, bu yüzden $H\mathbf{1} = \sqrt n \, \mathbf{e}_1$ olur. Dolayısıyla $Y_1, \ldots, Y_n$ bağımsızdır, $Y_1 \sim \mathcal{N}(\sqrt n \, \mu, \sigma^2)$ ve $Y_2, \ldots, Y_n$ değişkenleri $\mathcal{N}(0, \sigma^2)$ dağılımına sahiptir. @eq:sdist-helmert-split ile birlikte bu, @sec:sdist-normal-sample kısmındaki sonucun Helmert ispatıdır (@exr:sdist-normal-sample-helmert).

::: check chk:sdist-orthogonal
1. $Z_1, Z_2$ bağımsız standart normal olsun. $(0.6Z_1 + 0.8Z_2, \, 0.8Z_1 - 0.6Z_2)$ vektörünün dağılımını bulun.
2. Mertebesi 4 olan Helmert matrisi ve $\mathbf{x} = (2, 4, 4, 6)^{\mathsf T}$ için $H\mathbf{x}$ vektörünü hesaplayın ve @eq:sdist-helmert-split eşitliğini kontrol edin.
3. $\mathbf{X} \sim \mathcal{N}_2(\mathbf{0}, \Sigma)$ olsun ve $\Sigma$, köşegen elemanları 1 ve 4 olan köşegen matris olsun. $90^\circ$'lik $Q$ dönmesi için $Q\mathbf{X}$ vektörünün dağılımı $\mathbf{X}$ vektörünün dağılımıyla aynı mıdır?
:::
