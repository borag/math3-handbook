---
title: Ortogonal matrisler
source: content/A1-linear-algebra/10-orthogonality/06-orthogonal-matrices.md
source_hash: "99a4a352"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kâğıdı masanın üzerinde döndürün ya da ters çevirin. Her nokta, diğer her noktaya olan uzaklığını korur ve kâğıda çizilmiş bir şeklin her açısı aynı kalır. $\mathbb{R}^n$ içinde bütün uzunlukları koruyan doğrusal dönüşümler, sütunları ortonormal olan kare matrislerle verilir. Bunlar dönmeler, yansımalar ve onların çarpımlarıdır. Veriye hiçbir uzaklığı değiştirmeden uygulayabileceğiniz matrisler de bunlardır. Tersleri devriklerine eşittir, bu yüzden geri almanın hiçbir maliyeti yoktur.

## Tanım

::: definition def:orthogonal-matrix (Ortogonal matris)
$Q^{\mathsf T}Q = I$ olan $n \times n$ boyutlu bir kare $Q$ matrisine **ortogonal matris** (orthogonal matrix) denir.
:::

::: lean def:orthogonal-matrix
:::

@eq:orth-qtq gereğince bu koşul, $Q$ matrisinin sütunlarının ortonormal olduğunu söyler. Dolayısıyla sütunlar $\mathbb{R}^n$ için bir ortonormal taban oluşturur. Ad “ortogonal” olsa da sütunlar daha fazlasıdır: ortonormaldir. Ad eskidir ve biz onu koruruz.

::: example ex:orth-matrices (Ortogonal matrisler)
1. $\theta$ açısıyla dönme, $\begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}$. Sütunları birim vektördür ve standart iç çarpımları $-\cos\theta\sin\theta + \sin\theta\cos\theta = 0$ olur.
2. Her [[permutation-matrix|permütasyon matrisi]]. Sütunları, $\mathbf{e}_1, \dots, \mathbf{e}_n$ vektörlerinin başka bir sırayla dizilmiş hâlidir.
3. $\tfrac13\begin{bmatrix} 1 & 2 & 2 \\ 2 & 1 & -2 \\ 2 & -2 & 1 \end{bmatrix}$ matrisi. Her sütunun uzunluğu $\sqrt{1 + 4 + 4}/3 = 1$'dir. Sütunların standart iç çarpımları $(2 + 2 - 4)/9$, $(2 - 4 + 2)/9$ ve $(4 - 2 - 2)/9$'dur ve hepsi 0'dır.
4. $\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ matrisi ortogonal değildir. Sütunları ortogonaldir ama uzunlukları $\sqrt2$'dir. $\sqrt2$'ye bölünürse ortogonal olur.
5. $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ kayması ortogonal değildir, çünkü $(1, 0) \cdot (1, 1) = 1$.
:::

## Uzunluklar ve açılar korunur

::: proposition prop:orthogonal-matrix (Ortogonal matrisler uzunlukları korur)
$n \times n$ boyutlu bir kare $Q$ matrisi için şunlar denktir:

1. $Q^{\mathsf T}Q = I$;
2. $QQ^{\mathsf T} = I$, yani $Q$ tersinirdir ve $Q^{-1} = Q^{\mathsf T}$;
3. $\mathbb{R}^n$ içindeki her $\mathbf{x}$ için $\lVert Q\mathbf{x} \rVert = \lVert \mathbf{x} \rVert$;
4. $\mathbb{R}^n$ içindeki her $\mathbf{x}$, $\mathbf{y}$ için $(Q\mathbf{x}) \cdot (Q\mathbf{y}) = \mathbf{x} \cdot \mathbf{y}$.
:::

::: proof
1 ve 2. maddeler @thm:one-sided-inverse gereğince denktir: kare matrislerde $Q^{\mathsf T}Q = I$ olması $Q^{\mathsf T}$'yi $Q$'nun tersi yapar, o zaman $QQ^{\mathsf T} = I$ de olur. Karşıtı da $Q$ yerine $Q^{\mathsf T}$ konarak aynı biçimde gösterilir.

1\. madde, @eq:transpose-dot gereğince 4. maddeyi verir: $(Q\mathbf{x}) \cdot (Q\mathbf{y}) = \mathbf{x}^{\mathsf T}Q^{\mathsf T}Q\mathbf{y} = \mathbf{x}^{\mathsf T}\mathbf{y}$. $\mathbf{y} = \mathbf{x}$ alınırsa 4. madde 3. maddeyi verir.

3\. madde, [polarizasyon]{.idx} denen bir hileyle 4. maddeyi verir. @prop:orth-pythagoras gereğince $\mathbf{x} \cdot \mathbf{y} = \tfrac12(\lVert \mathbf{x} + \mathbf{y} \rVert^2 - \lVert \mathbf{x} \rVert^2 - \lVert \mathbf{y} \rVert^2)$ olur, yani uzunluklar bilindiğinde standart iç çarpım da bilinir. 3. madde ve $Q\mathbf{x} + Q\mathbf{y} = Q(\mathbf{x} + \mathbf{y})$ ile,
$$ (Q\mathbf{x}) \cdot (Q\mathbf{y}) = \tfrac12\left(\lVert Q(\mathbf{x} + \mathbf{y}) \rVert^2 - \lVert Q\mathbf{x} \rVert^2 - \lVert Q\mathbf{y} \rVert^2\right) = \tfrac12\left(\lVert \mathbf{x} + \mathbf{y} \rVert^2 - \lVert \mathbf{x} \rVert^2 - \lVert \mathbf{y} \rVert^2\right) = \mathbf{x} \cdot \mathbf{y} . $$
4\. madde 1. maddeyi verir: $Q^{\mathsf T}Q$ matrisinin $(i, j)$ elemanı $(Q\mathbf{e}_i) \cdot (Q\mathbf{e}_j) = \mathbf{e}_i \cdot \mathbf{e}_j$'dir ve bu, $i = j$ için 1, aksi hâlde 0'dır.
:::

::: lean prop:orthogonal-matrix
:::

4\. maddeye göre ortogonal bir matris açıları da korur, çünkü bir açının kosinüsü, bir standart iç çarpımın uzunluklara bölümüdür. 2. maddeye göre ortogonal bir matrisin satırları da ortonormaldir. Bunu elemanlara bakarak görmek kolay değildir: yukarıdaki $3 \times 3$ örneğinde satırlar yine sütunlardır, ama $30^\circ$'lik bir dönmede satırlar ve sütunlar farklıdır ve ikisi de ortonormaldir.

::: proposition prop:orth-matrix-group (Çarpımlar, tersler ve determinantlar)
$Q$, $Q_1$ ve $Q_2$, $n \times n$ boyutlu ortogonal matrisler olsun. O zaman $Q_1Q_2$ ve $Q^{-1} = Q^{\mathsf T}$ ortogonaldir ve $\det Q = 1$ ya da $\det Q = -1$ olur.
:::

::: proof
@prop:transpose-product gereğince $(Q_1Q_2)^{\mathsf T}(Q_1Q_2) = Q_2^{\mathsf T}Q_1^{\mathsf T}Q_1Q_2 = Q_2^{\mathsf T}Q_2 = I$. Ters için, @prop:orthogonal-matrix içindeki 2. madde gereğince $(Q^{\mathsf T})^{\mathsf T}Q^{\mathsf T} = QQ^{\mathsf T} = I$. Determinant için @thm:det-product ve @prop:det-transpose şunu verir: $1 = \det I = \det(Q^{\mathsf T}Q) = \det Q^{\mathsf T} \det Q = (\det Q)^2$.
:::

::: lean prop:orth-matrix-group
:::

Bölüm 7 $|\det A|$ değerini, $A$ matrisinin hacimleri ölçeklediği çarpan olarak okumuştu. Ortogonal bir matris uzunlukları ve açıları korur, bu yüzden birim küpü birim küp olarak bırakır ve çarpan 1'dir. İşaret, $Q$ matrisinin yönelimi koruduğunu mu ($\det Q = 1$) yoksa ters çevirdiğini mi ($\det Q = -1$) söyler.

## Düzlem

Düzlemde iki tür vardır ve @fig:orthogonal-maps her birinden birini gösteriyor.

::: proposition prop:orth-two-by-two (Boyutu 2 olan ortogonal matrisler)
Her ortogonal $2 \times 2$ matrisi, bir $\theta$ açısı için
$$ \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix} \ (\det = 1), \qquad \begin{bmatrix} \cos\theta & \sin\theta \\ \sin\theta & -\cos\theta \end{bmatrix} \ (\det = -1) $$
matrislerinden biridir. Birincisi $\theta$ kadar dönmedir. İkincisi, orijinden geçen ve $\theta/2$ açısı yapan doğruya göre yansımadır.
:::

::: proof
İlk sütun bir birim vektördür, dolayısıyla bir $\theta$ için $(\cos\theta, \sin\theta)$'dır. İkinci sütun ona ortogonal bir birim vektördür. $(\cos\theta, \sin\theta)$ vektörüne ortogonal vektörler @thm:complement gereğince, $(-\sin\theta, \cos\theta)$ içinden geçen bir doğru oluşturur ve bu doğru üzerindeki iki birim vektör $\pm(-\sin\theta, \cos\theta)$'dır. Bunlar iki matrisi verir. Determinantlar $\cos^2\theta + \sin^2\theta = 1$ ve $-\cos^2\theta - \sin^2\theta = -1$'dir.

İkinci matris $F$ için $\mathbf{u} = (\cos\frac\theta2, \sin\frac\theta2)$ ve $\mathbf{u}' = (-\sin\frac\theta2, \cos\frac\theta2)$ olsun. $\theta - \frac\theta2$ için kosinüs ve sinüs formülleri $F\mathbf{u} = \mathbf{u}$ ve $F\mathbf{u}' = -\mathbf{u}'$ sonucunu verir. Yani $F$, $\mathbf{u}$ doğrusunu korur ve ona ortogonal doğruyu ters çevirir. Bu, $\mathbf{u}$ doğrusuna göre yansımadır.
:::

::: lean prop:orth-two-by-two
:::

::: figure fig:orthogonal-maps {fig=a1-orthogonal-maps width=0.95}
Boyutu 2 olan ortogonal matrislerin iki çeşidi. (a) $60^\circ$ kadar dönmenin determinantı 1'dir ve döndürülen bayrağın yönelimi aynı kalır. (b) @prop:orth-two-by-two içinde $\theta = 60^\circ$ iken, $30^\circ$'deki kesikli doğruya göre yansımanın determinantı $-1$'dir ve bayrağın yönelimi tersine döner.
:::

$\mathbb{R}^3$ içinde determinantı 1 olan ortogonal bir matris, bir eksen etrafında dönmedir. Eksen, $Q\mathbf{v} = \mathbf{v}$ olan vektörlerden oluşan bir doğrudur. Bölüm 8'in dilinde bunlar 1 özdeğerine ait özvektörlerdir. Boyutu $n$ olan her ortogonal matris en çok $n$ yansımanın çarpımıdır. @exr:orth-cartan-dieudonne bunu bir sonraki kısmın yansımalarıyla ispatlamanızı ister.

::: example ex:orth-symmetric-reflection (Simetrik bir ortogonal matris)
$Q = \tfrac13\begin{bmatrix} 1 & 2 & 2 \\ 2 & 1 & -2 \\ 2 & -2 & 1 \end{bmatrix}$ olsun. Bu, @ex:orth-matrices içindeki matristir. Simetriktir, bu yüzden $Q^{\mathsf T}Q = Q^2 = I$ olur: iki kez uygulamak birim matrisi verir, tıpkı bir yansımada olduğu gibi. Gerçekten, $\mathbf{u} = (1, -1, -1)/\sqrt3$ ile,
$$ \mathbf{u}\mathbf{u}^{\mathsf T} = \frac13\begin{bmatrix} 1 & -1 & -1 \\ -1 & 1 & 1 \\ -1 & 1 & 1 \end{bmatrix}, \qquad I - 2\mathbf{u}\mathbf{u}^{\mathsf T} = \frac13\begin{bmatrix} 1 & 2 & 2 \\ 2 & 1 & -2 \\ 2 & -2 & 1 \end{bmatrix} = Q . $$
$\mathbf{u}\mathbf{u}^{\mathsf T}$ matrisi, @eq:orth-line-matrix gereğince $\mathbf{u}$ doğrusu üzerine izdüşümdür. Yani $Q\mathbf{x} = \mathbf{x} - 2(\mathbf{u} \cdot \mathbf{x})\mathbf{u}$, $\mathbf{x}$ vektörünün $\mathbf{u}$ boyunca olan parçasının iki katını çıkarır: bu, $\mathbf{u}^{\perp}$ düzlemine, yani $x - y - z = 0$ düzlemine göre yansımadır. $\mathbf{x} = (1, 1, 1)$ için $Q\mathbf{x} = \tfrac13(5, 1, 1)$ olur. Uzunluğu kontrol edin: $\lVert \mathbf{x} \rVert^2 = 3$ ve $\lVert Q\mathbf{x} \rVert^2 = (25 + 1 + 1)/9 = 3$. Determinantı kontrol edin: ilk satır boyunca kofaktörlerle $27\det Q = 1(1 - 4) - 2(2 + 4) + 2(-4 - 2) = -27$, yani $\det Q = -1$ olur, her yansımada olduğu gibi.
:::

::: pitfall pit:orth-columns-orthonormal
“Ortogonal sütunlar” yetmez. $\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ matrisinin sütunları ortogonaldir ama $Q^{\mathsf T}Q = 2I$ olur; matris alanı iki katına çıkarır ve uzunlukları $\sqrt2$ katına çıkarır. Önce her sütunu kendi uzunluğuna bölün.
:::

::: pitfall pit:orth-det-not-enough
$\pm1$ determinantı bir matrisi ortogonal yapmaz. $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ kaymasının determinantı 1'dir ve alanları korur, ama $(0, 1)$ vektörünü uzunluğu $\sqrt2$ olan $(1, 1)$ vektörüne uzatır.
:::

::: pitfall pit:orth-tall-q
$Q$, $m \times n$ boyutlu ve sütunları ortonormalse ve $m > n$ ise, $Q^{\mathsf T}Q = I_n$ olur ama $QQ^{\mathsf T} \neq I_m$ olur. $QQ^{\mathsf T}$ çarpımı $C(Q)$ üzerine izdüşüm matrisidir ve rankı $n < m$'dir. Böyle bir $Q$ yine uzunlukları korur, $\lVert Q\mathbf{x} \rVert = \lVert \mathbf{x} \rVert$, ama kare olmadığı için ortogonal bir matris değildir.
:::

::: check chk:orthogonal-matrices
1. $a$ ve $b$ hangi sayılar için $\begin{bmatrix} a & b \\ \tfrac35 & \tfrac45 \end{bmatrix}$ matrisi ortogonaldir?
2. $Q$ ortogonal olsun. $\det Q^{\mathsf T}$, $\det Q^{-1}$ ve $\det Q^3$ değerleri nedir?
3. Ortogonal $Q$ matrisi $\mathbf{x}$ vektörünü $(3, 4, 12)$ vektörüne gönderiyor. $\lVert \mathbf{x} \rVert$ nedir?
:::
