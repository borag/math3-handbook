---
title: Alıştırmalar
source: content/A1-linear-algebra/10-orthogonality/exercises.md
source_hash: "8015269f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:orth-check-inner {level=1}
Bunlardan hangileri $\mathbb{R}^2$ üzerinde iç çarpımdır? İç çarpım olmayan her biri için bozulan bir kuralı söyleyin ve bunu gösteren vektörler verin.

1. $\langle \mathbf{x}, \mathbf{y} \rangle = 2x_1y_1 + x_2y_2$
2. $\langle \mathbf{x}, \mathbf{y} \rangle = x_1y_1 + x_2y_2 + 1$
3. $\langle \mathbf{x}, \mathbf{y} \rangle = x_1y_2 + x_2y_1$
4. $\langle \mathbf{x}, \mathbf{y} \rangle = x_1y_1 + x_1y_2 + x_2y_1 + 2x_2y_2$
:::

::: exercise exr:orth-project-lines {level=1}
$\mathbf{b}$ vektörünü $\mathbf{a}$ vektöründen geçen doğru üzerine izdüşürün, $\mathbf{e}$ hatasını bulun ve $\mathbf{e} \cdot \mathbf{a} = 0$ olduğunu kontrol edin.

1. $\mathbf{b} = (1, 1)$ ve $\mathbf{a} = (3, 4)$.
2. $\mathbf{b} = (1, 2, 2)$ ve $\mathbf{a} = (1, 0, 1)$.
3. $\mathbf{b} = (1, 0, 0, 0)$ ve $\mathbf{a} = (1, 1, 1, 1)$.
:::

::: exercise exr:orth-check-orthonormal {level=1}
$\mathbf{q}_1 = \tfrac12(1, 1, 1, 1)$, $\mathbf{q}_2 = \tfrac12(1, 1, -1, -1)$, $\mathbf{q}_3 = \tfrac12(1, -1, 1, -1)$ ve $\mathbf{q}_4 = \tfrac12(1, -1, -1, 1)$ olsun.

1. Bu vektörlerin $\mathbb{R}^4$ için bir ortonormal taban oluşturduğunu gösterin.
2. $\mathbf{v} = (1, 2, 3, 4)$ vektörünün bu tabandaki koordinatlarını dört standart iç çarpımla bulun ve @eq:orth-parseval bağıntısını kontrol edin.
:::

::: exercise exr:orth-gs-hand {level=1}
Gram-Schmidt yöntemini $\mathbf{a}_1 = (1, 1, 1, 1)$ ve $\mathbf{a}_2 = (1, 2, 3, 4)$ vektörlerine uygulayın. Sonucu $A = QR$ olarak yazın. Burada $A$, sütunları $\mathbf{a}_1$ ve $\mathbf{a}_2$ olan $4 \times 2$ matristir.
:::

::: exercise exr:orth-angle-functions {level=1}
$\langle f, g \rangle = \int_0^1 f g \, dx$ iç çarpımını kullanın.

1. $x$ ve $x^2$ fonksiyonlarının uzunluklarını ve aralarındaki açıyı bulun.
2. $x^2 - cx$ fonksiyonunun $x$ fonksiyonuna ortogonal olduğu $c$ sayısını bulun.
:::

::: exercise exr:orth-complement-compute {level=1}
$W^{\perp}$ için bir taban bulun.

1. $W$, $\mathbb{R}^3$ içinde $(1, 2, 3)$ vektöründen geçen doğrudur.
2. $W$, $\mathbb{R}^4$ içinde $(1, 0, 1, 0)$ ve $(0, 1, 0, 1)$ vektörlerinin gerdiği alt uzaydır.
3. $W$, $\mathbb{R}^3$ içinde $x + y + z = 0$ düzlemidir.
:::

::: exercise exr:orth-projection-matrix {level=2}
$W$, $\mathbb{R}^3$ içinde $(1, 0, 1)$ ve $(1, 1, 0)$ vektörlerinin gerdiği düzlem olsun.

1. @eq:orth-projection-matrix ile $W$ üzerine izdüşüm matrisi $P$'yi bulun ve $P^2 = P = P^{\mathsf T}$ olduğunu kontrol edin.
2. $W$ için bir normal vektör $\mathbf{n}$ bulun ve $I - P = \mathbf{n}\mathbf{n}^{\mathsf T}/(\mathbf{n}^{\mathsf T}\mathbf{n})$ olduğunu kontrol edin.
3. $P^2 = P = P^{\mathsf T}$ koşulunu sağlayan her $P$ matrisinin, kendi sütun uzayı $C(P)$ üzerine izdüşüm matrisi olduğunu gösterin: her $\mathbf{b}$ için $P\mathbf{b}$, $C(P)$ içindedir ve $\mathbf{b} - P\mathbf{b}$, $C(P)$'ye ortogonaldir.
:::

::: exercise exr:orth-qr-small {level=2}
$A = \begin{bmatrix} 1 & 3 \\ 1 & 1 \\ 1 & 1 \\ 1 & 3 \end{bmatrix}$ için @thm:qr içindeki $A = QR$ ayrışımını bulun. Sonra $R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$ denklemini kullanarak $\mathbf{b} = (1, 2, 3, 4)$ vektörünün $C(A)$ üzerindeki izdüşümünü bulun.
:::

::: exercise exr:orth-four-subspaces {level=2}
$A = \begin{bmatrix} 1 & 2 & 0 \\ 2 & 4 & 1 \end{bmatrix}$ olsun. $A$'nın dört alt uzayının her biri için bir taban bulun ve $N(A) = C(A^{\mathsf T})^{\perp}$ ile $N(A^{\mathsf T}) = C(A)^{\perp}$ olduğunu kontrol edin. $\mathbf{x} = (1, 1, 1)$ vektörünü, $\mathbf{x}_r$ satır uzayında ve $\mathbf{x}_n$ sıfır uzayında olacak biçimde $\mathbf{x}_r + \mathbf{x}_n$ olarak ayırın ve $A\mathbf{x} = A\mathbf{x}_r$ olduğunu kontrol edin.
:::

::: exercise exr:orth-parallelogram {level=2}
1. Her iç çarpım uzayında $\lVert \mathbf{u} + \mathbf{v} \rVert^2 + \lVert \mathbf{u} - \mathbf{v} \rVert^2 = 2\lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{v} \rVert^2$ paralelkenar özdeşliğini ispatlayın. Bu özdeşlik bir paralelkenarın köşegenleri hakkında ne söylüyor?
2. $\mathbb{R}^2$ üzerinde $\lVert \mathbf{x} \rVert_{\max} = \max(|x_1|, |x_2|)$ olsun. Her $\mathbf{x}$ için $\langle \mathbf{x}, \mathbf{x} \rangle = \lVert \mathbf{x} \rVert_{\max}^2$ koşulunu sağlayan hiçbir iç çarpımın olmadığını gösterin.
:::

::: exercise exr:orth-reflector-three {level=2}
$\mathbf{x} = (1, 2, 2)$ olsun.

1. `Reflector` fonksiyonunun döndürdüğü $\mathbf{v}$ vektörünü ve $\alpha$ sayısını, ayrıca @eq:orth-householder içindeki $H$ matrisini bulun.
2. $H\mathbf{x} = \alpha\mathbf{e}_1$ olduğunu, $H$'nin simetrik olduğunu ve $H^2 = I$ olduğunu kontrol edin.
3. $H(0, 3, 0)$ vektörünü hesaplayın ve uzunluğunun 3 olduğunu kontrol edin.
:::

::: exercise exr:orth-nearest-line {level=2}
$\langle f, g \rangle = \int_0^1 f g \, dx$ iç çarpımını kullanın. $1, x$ tabanı için normal denklemlerle $x^2$ fonksiyonuna en yakın $a + bx$ polinomunu bulun. Hatanın $1$ ve $x$ fonksiyonlarına ortogonal olduğunu kontrol edin ve uzaklığı hesaplayın.
:::

::: exercise exr:orth-complement-proof {level=3 lean=true}
$W$, sonlu boyutlu bir $V$ iç çarpım uzayının bir alt uzayı olsun; boyutları sırasıyla $k$ ve $n$ olsun.

1. $\mathbf{q}_1, \dots, \mathbf{q}_k$, $W$ için bir ortonormal taban olsun ve @cor:orth-basis-exists gereğince $V$ için bir $\mathbf{q}_1, \dots, \mathbf{q}_n$ ortonormal tabanına tamamlansın. $W^{\perp} = \operatorname{span}(\mathbf{q}_{k+1}, \dots, \mathbf{q}_n)$ olduğunu ispatlayın. Buradan, $\mathbb{R}^n$ yerine $V$ için @thm:complement teoreminin üç iddiasını çıkarın.
2. $U$ ikinci bir alt uzay olsun. $(U + W)^{\perp} = U^{\perp} \cap W^{\perp}$ ve $(U \cap W)^{\perp} = U^{\perp} + W^{\perp}$ olduğunu ispatlayın.
:::

::: exercise exr:orth-group {level=3 lean=true}
1. İki ortogonal $n \times n$ matrisin çarpımının ortogonal olduğunu ve her ortogonal $Q$ için $\det Q = \pm 1$ olduğunu yeniden ispatlayın.
2. Üst üçgen olan bir ortogonal matrisin köşegen olduğunu ve her köşegen elemanının $1$ ya da $-1$ olduğunu ispatlayın.
3. 2\. maddeyi kullanarak, kare bir $A$ için @thm:qr içindeki tekliğin ikinci bir ispatını verin: $Q_1R_1 = Q_2R_2$ eşitliğinden yola çıkarak $Q_2^{\mathsf T}Q_1 = R_2R_1^{-1}$ ifadesine bakın.
:::

::: exercise exr:orth-legendre {level=3}
Derecesi en çok 3 olan polinomlar üzerinde $\langle p, q \rangle = \int_{-1}^{1} p q \, dx$ iç çarpımını kullanın.

1. Gram-Schmidt yöntemini $1, x, x^2, x^3$ polinomlarına uygulayın, ama uzunluğu 1 yapan ölçeklemeyi atlayın. $1$, $x$, $x^2 - \tfrac13$ ve $x^3 - \tfrac35 x$ polinomlarını elde ettiğinizi gösterin.
2. Her polinomu, $x = 1$ noktasındaki değeri 1 olacak biçimde ölçekleyin. Bunlar $P_0, \dots, P_3$ Legendre polinomları olur.
3. Bu iç çarpım için $x$'in her tek kuvvetinin her çift kuvvetine neden ortogonal olduğunu ve bunun 1. maddedeki işi nasıl yarıya indirdiğini açıklayın.
:::

::: exercise exr:orth-reorthogonalize {level=3 compute=true}
Klasik Gram-Schmidt yöntemini ikinci bir geçişle çalıştıran bir fonksiyon yazın: @alg:gram-schmidt içindeki gibi $\mathbf{v}_j$ hesaplandıktan sonra, onu ölçeklemeden önce $\mathbf{q}_1, \dots, \mathbf{q}_{j-1}$ üzerindeki izdüşümünü bir kez daha çıkarın. 6, 8, 10 ve 12. mertebeden Hilbert matrisleri için klasik Gram-Schmidt, değiştirilmiş Gram-Schmidt ve sizin fonksiyonunuz ile $\lVert Q^{\mathsf T}Q - I \rVert$ değerini ölçün. Sonucu @sec:householder kısmındaki argümanla açıklayın.
:::

::: exercise exr:orth-householder-count {level=4 compute=true source=householder1958}
1. $m \times n$ bir matris için @alg:householder-qr algoritmasının 3. adımdan 5. adıma kadar olan adımlarındaki çarpma ve toplamaları sayın ve toplamın yaklaşık $2mn^2 - \tfrac23 n^3$ olduğunu gösterin.
2. @alg:gram-schmidt algoritmasının işlemlerini aynı biçimde sayın ve karşılaştırın.
3. Go dilindeki `Householder` ve `Modified` fonksiyonlarına bir sayaç ekleyin, bunları birkaç boyut için $m = 2n$ ve $m = n$ olan rastgele matrislerde çalıştırın ve sayımları kendi formüllerinizle karşılaştırın. Householder'ın makalesi yöntemini yok etme ile aynı biçimde karşılaştırır.
:::

::: exercise exr:orth-cartan-dieudonne {level=4 source=gallier2011}
Her ortogonal $n \times n$ matrisi $Q$'nun en çok $n$ Householder yansımasının çarpımı olduğunu ispatlayın. Burada hiç yansıma içermeyen çarpım $I$'dır. Buradan, $\det Q = 1$ olmasının ancak ve ancak yansıma sayısı çift olduğunda gerçekleştiğini çıkarın. Bu, $\mathbb{R}^n$ için Cartan-Dieudonné teoremidir.
:::

## Konuşalım

- Bir düzlemin, düzlemin üstündeki bir noktaya en yakın noktasının neden dikmenin ayağı olduğunu bir arkadaşınıza açıklayın. Düzlem olarak bir kâğıt, hata olarak bir kalem kullanın ve Pisagor bağıntısından yararlanın.
- İki fonksiyonun ortogonal olmasının ne anlama geldiğini bir arkadaşınızla tartışın. $[0, 1]$ aralığında $1$ ve $x - \tfrac12$ fonksiyonlarını çizin ve alanların nerede birbirini götürdüğünü gösterin, sonra $[-\pi, \pi]$ aralığında $\sin x$ ve $\cos x$ fonksiyonlarını deneyin.
- $A = QR$ ayrışımını kesin olarak hesaplayabilen bir bilgisayarın Gram-Schmidt yöntemini mi yansımaları mı kullandığına neden aldırmayacağını, gerçek bir bilgisayarın ise neden aldırdığını açıklayın.
- Küçük proje: girdiğiniz bir matrisin sütunlarına Gram-Schmidt yöntemini uygulayan ve $Q$, $R$ ile $\lVert Q^{\mathsf T}Q - I \rVert$ değerlerini yazdıran bir program yazın. Bunu @sec:cost kısmındaki Hilbert matrisleri ve rastgele elemanlı bir matris üzerinde deneyin ve farkı başkalarına gösterin.
