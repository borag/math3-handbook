---
title: Ortogonal tümleyenler
source: content/A1-linear-algebra/10-orthogonality/03-complements.md
source_hash: "ab81b3aa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$ içinde orijinden geçen bir düzlemin bir [[normal-vector|normal vektörü]] $\mathbf{n}$ vardır ve düzlem, $\mathbf{n}$'ye ortogonal vektörlerin kümesidir. Şimdi bunu tersine çevirin. Düzlemin her vektörüne ortogonal olan bütün vektörlerin kümesi, $\mathbf{n}$'den geçen doğrudur. Doğru ile düzlem yalnızca $\mathbf{0}$'da kesişir ve birlikte bütün uzayı verir: her vektör, doğrunun bir vektörü ile düzlemin bir vektörünün toplamıdır. Bu kısım “doğru ve normal düzlem” ikilisini, sonlu boyutlu her iç çarpım uzayının her alt uzayı için var olan bir alt uzay ikilisine dönüştürür. Bir matris için bu ikili, Bölüm 5'te @fig:four-subspaces ile çizilen dört alt uzayın ortogonalliğini verir.

## Tanım

::: definition def:orthogonal-complement (Ortogonal tümleyen)
$W$, bir $V$ iç çarpım uzayının alt uzayı olsun. $W$'nin **ortogonal tümleyen**i (orthogonal complement) şu kümedir:
$$ W^{\perp} = \{ \mathbf{v} \in V : \langle \mathbf{v}, \mathbf{w} \rangle = 0 \text{ şu vektörlerin her biri için: } \mathbf{w} \in W \} . $$
:::

::: lean def:orthogonal-complement
:::

$W^{\perp}$ sembolü “W dik” diye okunur. Bir $\mathbf{v}$ vektörü, $W$'nin her vektörüne ortogonal olduğunda $W$'ye ortogonaldir. Bu yüzden $W^{\perp}$, $W$'ye ortogonal vektörlerin kümesidir.

::: proposition prop:orth-complement-subspace (Tümleyen bir alt uzaydır)
$W$, bir $V$ iç çarpım uzayının alt uzayı olsun.

1. $W^{\perp}$, $V$'nin bir [[subspace|alt uzayı]]dır ve $W \cap W^{\perp} = \{\mathbf{0}\}$.
2. $W = \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k)$ ise bir $\mathbf{v}$ vektörü ancak ve ancak $i = 1, \dots, k$ için $\langle \mathbf{v}, \mathbf{w}_i \rangle = 0$ olduğunda $W^{\perp}$ içindedir.
3. $U \subseteq W$ ise $W^{\perp} \subseteq U^{\perp}$. Ayrıca $\{\mathbf{0}\}^{\perp} = V$ ve $V^{\perp} = \{\mathbf{0}\}$.
:::

::: proof
1. Her $\mathbf{w}$ için $\langle \mathbf{0}, \mathbf{w} \rangle = 0$ olduğundan $\mathbf{0} \in W^{\perp}$. $\mathbf{u}$ ve $\mathbf{v}$, $W^{\perp}$ içinde ve $c$ bir sayı ise $W$'nin her $\mathbf{w}$ vektörü için $\langle \mathbf{u} + c\mathbf{v}, \mathbf{w} \rangle = \langle \mathbf{u}, \mathbf{w} \rangle + c\langle \mathbf{v}, \mathbf{w} \rangle = 0$. $\mathbf{v}$ hem $W$ içinde hem $W^{\perp}$ içindeyse kendisine ortogonaldir, yani $\langle \mathbf{v}, \mathbf{v} \rangle = 0$ ve pozitiflikten $\mathbf{v} = \mathbf{0}$.
2. $\mathbf{v}$ her $\mathbf{w}_i$'ye ortogonal ve $\mathbf{w} = c_1\mathbf{w}_1 + \dots + c_k\mathbf{w}_k$ ise $\langle \mathbf{v}, \mathbf{w} \rangle = c_1\langle \mathbf{v}, \mathbf{w}_1 \rangle + \dots + c_k\langle \mathbf{v}, \mathbf{w}_k \rangle = 0$. Karşıtı da doğrudur, çünkü her $\mathbf{w}_i$ vektörü $W$ içindedir.
3. $W$'nin her vektörüne ortogonal olan bir vektör, daha küçük olan $U$ kümesinin her vektörüne de ortogonaldir. Her vektör $\mathbf{0}$'a ortogonaldir. $V^{\perp}$ içindeki bir vektör hem $V$ içinde hem $V^{\perp}$ içindedir, bu yüzden 1. maddeden $\mathbf{0}$'dır.
:::

::: lean prop:orth-complement-subspace
:::

2\. madde, $W^{\perp}$ hesabını sonlu bir denklem listesine çevirir: $W$'nin sonsuz sayıdaki vektörünün hepsine karşı değil, geren bir listeyle denersiniz.

::: example ex:orth-complements (Tümleyenler)
1. $\mathbb{R}^3$ içinde $L$, $\mathbf{n} = (1, 2, 2)$ vektöründen geçen doğru olsun. O zaman 2. maddeden $L^{\perp}$, $x + 2y + 2z = 0$ düzlemidir. @fig:complement-line-plane ikiliyi gösteriyor.
2. $\mathbb{R}^2$ içinde $x$ ekseninin tümleyeni $y$ eksenidir.
3. $V$, derecesi en çok 1 olan polinomlar olsun ve $\langle p, q \rangle = \int_0^1 p q \, dx$ olsun. $W$ de sabitler olsun. $a + bx$ polinomu ancak ve ancak $\langle a + bx, 1 \rangle = a + b/2 = 0$ olduğunda $W^{\perp}$ içindedir. Böylece $W^{\perp}$, $x - \tfrac12$ ile gerilen doğrudur. Bu, @fig:function-angle içindeki (b) resminin fonksiyonudur.
:::

::: figure fig:complement-line-plane {fig=a1-complement-line-plane width=0.6}
$\mathbf{n} = (1, 2, 2)$ vektöründen geçen $L$ doğrusu ve tümleyeni $L^{\perp}$, yani $x + 2y + 2z = 0$ düzlemi. $(3, 3, 0)$ vektörü $(1, 2, 2) + (2, 1, -2)$ olarak ayrılır ve her parça birinin üzerindedir.
:::

## Dört alt uzay, yeniden

$A\mathbf{x} = \mathbf{0}$ olduğunda $\mathbf{x}$ vektörü [[null-space|sıfır uzayı]] $N(A)$ içindedir. Satır satır bakarsak bu, $\mathbf{x}$'in $A$'nın her satırına ortogonal olduğunu söyler. Satırlar [[row-space|satır uzayını]] $C(A^{\mathsf T})$ gerer, bu yüzden @prop:orth-complement-subspace önermesinin 2. maddesi aşağıdaki ifadenin ilk yarısını verir.

::: proposition prop:fundamental-orthogonality (Dört alt uzayın ortogonalliği)
Her $m \times n$ matrisi $A$ için
$$ N(A) = C(A^{\mathsf T})^{\perp} \quad\text{uzay: } \mathbb{R}^n, \qquad N(A^{\mathsf T}) = C(A)^{\perp} \quad\text{uzay: } \mathbb{R}^m . $$ {#eq:orth-four-subspaces}
:::

::: proof
$A\mathbf{x}$ vektörünün $i$. elemanı, $A$'nın $i$. satırı ile $\mathbf{x}$'in standart iç çarpımıdır. Yani $A\mathbf{x} = \mathbf{0}$ eşitliği ancak ve ancak $\mathbf{x}$ her satıra ortogonal olduğunda sağlanır. @prop:orth-complement-subspace önermesinin 2. maddesine göre bu da ancak ve ancak $\mathbf{x}$ vektörü $C(A^{\mathsf T})^{\perp}$ içinde olduğunda doğrudur. Aynısını $A$ yerine $A^{\mathsf T}$ için uygulayın: $A^{\mathsf T}$'nin satırları $A$'nın sütunlarıdır, dolayısıyla $N(A^{\mathsf T}) = C(A)^{\perp}$.
:::

::: lean prop:fundamental-orthogonality
:::

@fig:row-null-orthogonal ilk yarıyı $2 \times 3$ bir matris için gösteriyor. İkinci yarı, [[left-null-space|sol sıfır uzayı]] adının nedenidir: $\mathbf{y}^{\mathsf T}A = \mathbf{0}^{\mathsf T}$ olan bir $\mathbf{y}$ vektörü her sütuna ortogonaldir. Resimdeki matris için $\operatorname{rank} A = 2$ olduğundan @eq:dim-column-null gereğince $\dim N(A) = 3 - 2 = 1$ ve $1 + 2 = 3$. Bu sayım bir rastlantı değildir.

::: figure fig:row-null-orthogonal {fig=a1-row-null-orthogonal width=0.6}
Satırları $(1, 0, -1)$ ve $(1, 1, 1)$ olan $A$ için satır uzayı $C(A^{\mathsf T})$, $\mathbb{R}^3$ içinde bir düzlemdir ve sıfır uzayı $N(A)$, $(1, -2, 1)$ vektöründen geçen doğrudur. Doğru, düzleme dik açıyla durur.
:::

## $\mathbb{R}^n$ içinde tümleyenler

::: theorem thm:complement (Ortogonal tümleyen)
$W$, iç çarpımı standart iç çarpım olan $\mathbb{R}^n$ uzayının bir alt uzayı olsun. O zaman
$$ \mathbb{R}^n = W \oplus W^{\perp}, \qquad \dim W + \dim W^{\perp} = n, \qquad (W^{\perp})^{\perp} = W . $$ {#eq:orth-complement}
:::

::: proof
$k = \dim W$ olsun ve $\mathbf{w}_1, \dots, \mathbf{w}_k$, $W$'nin bir tabanı olsun. $k = 0$ ise $W^{\perp} = \mathbb{R}^n$ olur ve üç iddia da doğrudur. $A$, satırları $\mathbf{w}_1^{\mathsf T}, \dots, \mathbf{w}_k^{\mathsf T}$ olan $k \times n$ matrisi olsun. O zaman $C(A^{\mathsf T}) = W$ ve @prop:fundamental-orthogonality gereğince $W^{\perp} = N(A)$. Satırlar bağımsızdır, dolayısıyla @thm:row-rank-column-rank gereğince $\operatorname{rank} A = \dim C(A^{\mathsf T}) = k$. @eq:dim-column-null gereğince
$$ \dim W^{\perp} = \dim N(A) = n - \operatorname{rank} A = n - k . $$
$W \cap W^{\perp} = \{\mathbf{0}\}$ olduğundan @thm:direct-sum-criterion gereğince $W + W^{\perp}$ toplamı direkttir. @thm:dimension-of-sum gereğince $\dim(W + W^{\perp}) = \dim W + \dim W^{\perp} - \dim(W \cap W^{\perp}) = k + (n - k) - 0 = n$ ve @prop:subspace-dimension gereğince $W + W^{\perp} = \mathbb{R}^n$.

Son iddia için, $W$'nin her $\mathbf{w}$ vektörü $W^{\perp}$'nin her vektörüne ortogonaldir, yani $W \subseteq (W^{\perp})^{\perp}$. İkinci iddiayı $W^{\perp}$'ye uygularsak $\dim (W^{\perp})^{\perp} = n - (n - k) = k = \dim W$ bulunur. $(W^{\perp})^{\perp}$ içinde aynı boyutlu bir alt uzay, @prop:subspace-dimension gereğince onun tamamıdır.
:::

::: lean thm:complement
:::

İspat, $W^{\perp}$'yi bir sıfır uzayına çevirmek için $\mathbb{R}^n$ üzerindeki standart iç çarpımı kullanır. @sec:gram-schmidt kısmındaki @cor:orth-complement-any sonucu, matris yerine bir ortonormal taban kullanarak aynı üç iddiayı sonlu boyutlu her iç çarpım uzayında ispatlar. Sonsuz boyutlu bir uzayda üçüncü iddia yanlış olabilir. A2 bununla karşılaşır.

$W = C(A^{\mathsf T})$ alınırsa teorem, $N(A)$ ile $C(A^{\mathsf T})$'nin $\mathbb{R}^n$'yi ayırdığını ve satır uzayının sıfır uzayının tümleyeni olduğunu söyler: $C(A^{\mathsf T}) = N(A)^{\perp}$. $\mathbb{R}^n$ içindeki her $\mathbf{x}$ vektörü, satır uzayında olan $\mathbf{x}_r$ ile sıfır uzayında olan $\mathbf{x}_n$ için $\mathbf{x}_r + \mathbf{x}_n$ biçimindedir ve $A\mathbf{x} = A\mathbf{x}_r$. Aynı biçimde $\mathbb{R}^m = C(A) \oplus N(A^{\mathsf T})$. Bu, Bölüm 5'in vaadidir ve @fig:four-subspaces resminde artık dik açılar vardır.

::: example ex:orth-complement-r4 ($\mathbb{R}^4$ içinde bir tümleyen)
$W$, $\mathbb{R}^4$ içinde $\mathbf{w}_1 = (1, 1, 0, 0)$ ve $\mathbf{w}_2 = (0, 1, 1, 1)$ vektörlerinin gerdiği alt uzay olsun. $W^{\perp}$ için bir taban bulun.

$\mathbf{x}$ vektörü, $x_1 + x_2 = 0$ ve $x_2 + x_3 + x_4 = 0$ olduğunda $W^{\perp}$ içindedir. Bu, satırları $\mathbf{w}_1$ ve $\mathbf{w}_2$ olan $A\mathbf{x} = \mathbf{0}$ sistemidir. Matris zaten basamak biçimindedir. Pivotlar 1. ve 2. sütundadır, serbest değişkenler $x_3$ ve $x_4$'tür. Temel çözümler
$$ \mathbf{s}_1 = (1, -1, 1, 0) \quad (x_3 = 1, x_4 = 0), \qquad \mathbf{s}_2 = (1, -1, 0, 1) \quad (x_3 = 0, x_4 = 1) . $$
Böylece @thm:complement teoreminin dediği gibi $\dim W^{\perp} = 2 = 4 - \dim W$. Kontrol edin: $\mathbf{s}_1 \cdot \mathbf{w}_1 = 0$, $\mathbf{s}_1 \cdot \mathbf{w}_2 = -1 + 1 = 0$, $\mathbf{s}_2 \cdot \mathbf{w}_1 = 0$ ve $\mathbf{s}_2 \cdot \mathbf{w}_2 = -1 + 1 = 0$. $\mathbf{s}_1, \mathbf{s}_2$ tabanı ortogonal değildir, çünkü $\mathbf{s}_1 \cdot \mathbf{s}_2 = 2$. $\mathbf{s}_1$, $\mathbf{s}_2 - \mathbf{s}_1 = (0, 0, -1, 1)$ tabanı ortogonaldir. @sec:gram-schmidt bu adımı bir yönteme dönüştürür.
:::

::: pitfall pit:orth-perpendicular-planes
İki alt uzay, gündelik anlamda “dik” olduğu hâlde ortogonal tümleyen olmayabilir, hatta ortogonal bile olmayabilir. $\mathbb{R}^3$ içinde $z = 0$ düzlemi ile $x = 0$ düzlemi dik açıyla kesişir, ama ikisi de $\mathbf{e}_2 = (0, 1, 0)$ vektörünü içerir ve bu vektör kendisine ortogonal değildir. $z = 0$ düzleminin tümleyeni $z$ ekseninin doğrusudur ve $2 + 1 = 3$. $\mathbb{R}^n$ içinde $U \subseteq W^{\perp}$ olan iki alt uzay $U$ ve $W$ için $\dim U + \dim W \le n$ olur, bu yüzden $\mathbb{R}^3$ içindeki iki düzlem hiçbir zaman ortogonal değildir.
:::

::: check chk:complements
1. $\mathbb{R}^3$ içinde $(1, 0, 1)$ ve $(0, 1, 1)$ vektörlerinin gerdiği $W$ düzlemi için $W^{\perp}$ kümesini bulun.
2. $3 \times 5$ boyutlu bir $A$ matrisinin rankı 2'dir. $C(A^{\mathsf T})^{\perp}$ ve $C(A)^{\perp}$ uzaylarının boyutları nedir?
3. $\mathbb{R}^3$ içinde $(1, 1, 1)$ vektöründen geçen doğru, $(1, -1, 0)$ vektöründen geçen doğrunun ortogonal tümleyeni midir?
:::
