---
title: "Spektral teorem"
source: content/N7-functional-analysis/10-compact-spectral-theorem/02-cst-theorem.md
source_hash: "158eb145"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $H \ne \{0\}$'dır ve $T \in B(H)$ kompakt ve öz-eşleniktir, dolayısıyla bütün $x, y \in H$ için $\langle x, T y \rangle = \langle T x, y \rangle$ olur. O zaman her $x$ için $\langle x, T x \rangle$ gerçektir. İspatın dört adımı vardır.

## Adım 1: modülü en büyük olan bir özdeğer

Simetrik bir matris için, $\langle x, A x \rangle$'in birim küre üzerindeki en büyük ve en küçük değeri, özvektörlerde ulaşılan özdeğerlerdir. @fig:cst-quadratic-form içindeki resim bunu şu matris için gösteriyor:
$$ A = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix} , \qquad \langle x, A x \rangle = 1 + 2 \sin 2\theta \quad \text{şu durumda: } x = (\cos\theta, \sin\theta) . $$
En büyük değer $3$, $\theta = \pi/4$'te, $(1, 1)/\sqrt2$ özvektöründe alınır; en küçük değer $-1$ ise $\theta = 3\pi/4$'te, $(-1, 1)/\sqrt2$ özvektöründe alınır. Demek ki $\lVert A \rVert = 3$'tür; bu, bir özdeğerin en büyük modülüdür.

::: figure fig:cst-quadratic-form {fig=n7-cst-quadratic-form width=0.95}
Satırları $(1, 2)$ ve $(2, 1)$ olan simetrik $A$ matrisi. Solda: birim çember ve onun $A$ altındaki görüntüsü, yani eksenleri özvektörler (oklar) boyunca olan bir elips. Sağda: $0 \le \theta \le \pi$ olmak üzere $x = (\cos\theta, \sin\theta)$ için $\langle x, A x \rangle$, en büyük ve en küçük değerleriyle (noktalar).
:::

Sonsuz boyutlu bir uzayda $|\langle x, T x \rangle|$'in supremumuna ulaşılmayabilir. Onun yerine özvektörü $T$'nin kompaktlığı verir.

::: proposition prop:cst-norm-eigenvalue (Modülü en büyük olan bir özdeğer)
$T \in B(H)$ kompakt ve öz-eşlenik olsun. O zaman $\lVert T \rVert$ ya da $-\lVert T \rVert$, $T$'nin bir özdeğeridir.
:::

::: proof
$T = 0$ ise her $x \ne 0$, $0 = \lVert T \rVert$ için bir özvektördür. $T \ne 0$ olsun. @prop:sptr-numerical-norm gereğince $|\langle x_n, T x_n \rangle| \to \lVert T \rVert$ olan $x_n$ birim vektörleri vardır. Bu önermenin ispatı yalnızca paralelkenar yasasını ve $\langle x, T y \rangle = \langle T x, y \rangle$ eşitliğini kullanır, dolayısıyla gerçek skalerler için de geçerlidir. $\langle x_n, T x_n \rangle$ sayıları gerçektir, dolayısıyla bir alt dizi $\mu = \lVert T \rVert$'ye ya da $\mu = -\lVert T \rVert$'ye yakınsar. Bu alt diziyi tutun. O zaman şu geçerlidir:
$$ \lVert T x_n - \mu x_n \rVert^2 = \lVert T x_n \rVert^2 - 2 \mu \langle x_n, T x_n \rangle + \mu^2 \le 2 \mu^2 - 2 \mu \langle x_n, T x_n \rangle \to 0 . $$
$T$ kompakt ve $(x_n)$ sınırlı olduğundan, bunun bir alt dizisi için $T x_{n_k} \to y$ olur. O zaman $\mu x_{n_k} \to y$ de olur, dolayısıyla $\lVert y \rVert = |\mu| > 0$'dır. Süreklilik gereğince $T y = \lim T(\mu x_{n_k}) = \mu y$ olur. Demek ki $\mu$, özvektörü $y$ olan bir özdeğerdir.
:::

::: lean prop:cst-norm-eigenvalue
:::

$K$ için önerme, @exr:bop-k-norm alıştırmasındaki $\lVert K \rVert = 1/\pi^2$ özdeğerini verir. Karmaşık skalerler için ikinci bir yol vardır. @thm:sptr-self-adjoint gereğince $W(T)$'nin uç noktaları $\sigma(T)$ içindedir ve @prop:sptr-numerical-norm gereğince modülü daha büyük olanı $\lVert T \rVert$ ya da $-\lVert T \rVert$'dir. $T \ne 0$ için @thm:fred-spectrum teoreminin 1. maddesi onu bir özdeğer yapar.

## Adım 2: değişmez tümleyenler

::: proposition prop:cst-invariant (Değişmez ortogonal tümleyenler)
$T \in B(H)$ öz-eşlenik ve $E \subseteq H$, $T(E) \subseteq E$ olan bir alt uzay olsun. O zaman $T(E^\perp) \subseteq E^\perp$ olur. Ayrıca $T$ kompakt ise $T$'nin kapalı $E^\perp$ alt uzayına kısıtlaması, $E^\perp$ Hilbert uzayı üzerinde kompakt öz-eşlenik bir operatördür.
:::

::: proof
$y \in E^\perp$ ve $x \in E$ olsun. O zaman $T x \in E$'dir, dolayısıyla $\langle x, T y \rangle = \langle T x, y \rangle = 0$ olur. Böylece $T y \in E^\perp$ olur. $T$'nin $E^\perp$'e kısıtlaması olan $S$, $x, y \in E^\perp$ için $\langle x, S y \rangle = \langle S x, y \rangle$ eşitliğini sağlar, dolayısıyla öz-eşleniktir. $E^\perp$'in birim yuvarı $H$'nin birim yuvarının içindedir, dolayısıyla onun $S$ altındaki görüntüsü $H$ içinde göreli kompakttır. $E^\perp$ kapalı olduğundan bu görüntünün kapanışı $E^\perp$ içindedir ve orada kompakttır.
:::

::: lean prop:cst-invariant
:::

## Adım 3: özvektörlerin bir dizisi

$\mu_1$, @prop:cst-norm-eigenvalue önermesinin, $|\mu_1| = \lVert T \rVert$ olan özdeğeri ve $e_1$ ona ait birim bir özvektör olsun. $\mu_1 = 0$ ise $T = 0$'dır ve dururuz. Aksi hâlde $H_1 = \{ e_1 \}^\perp$ olsun. $e_1$'in germesi değişmezdir, dolayısıyla @prop:cst-invariant gereğince $T$'nin $H_1$'e $T_1$ kısıtlaması kompakt ve öz-eşleniktir. @prop:cst-norm-eigenvalue önermesini $T_1$'e uygulayın. Bu, $T e_2 = \mu_2 e_2$ ve $|\mu_2| = \lVert T_1 \rVert \le |\mu_1|$ olan birim bir $e_2 \in H_1$ vektörü verir.

Aynı biçimde sürdürün. $n$ adımdan sonra elimizde ortonormal $e_1, \dots, e_n$ özvektörleri vardır ve şunlar geçerlidir:
$$ T e_k = \mu_k e_k , \qquad |\mu_k| = \lVert T_{k-1} \rVert , \qquad |\mu_1| \ge |\mu_2| \ge \cdots \ge |\mu_n| > 0 , $$
burada $T_k$, $T$'nin $H_k = \{ e_1, \dots, e_k \}^\perp$'e kısıtlamasıdır ve $T_0 = T$'dir. Süreç, $T_n = 0$ ya da $H_n = \{0\}$ olunca durur. Aksi hâlde sonsuz bir ortonormal dizi verir. O zaman $\mu_n \to 0$ olur. Gerçekten de $n \ne m$ için şu geçerlidir:
$$ \lVert T e_n - T e_m \rVert^2 = \lVert \mu_n e_n - \mu_m e_m \rVert^2 = \mu_n^2 + \mu_m^2 . $$
$T$ kompakt olduğundan $(T e_n)$ dizisinin yakınsak bir alt dizisi vardır. Bu alt dizi boyunca sol yan $0$'a yakınsar, dolayısıyla alt dizi boyunca $\mu_n^2 \to 0$ olur. $|\mu_n|$ azaldığından $\mu_n \to 0$ olur.

## Adım 4: açılım

::: theorem thm:cst-spectral (Kompakt öz-eşlenik operatörler için spektral teorem)
$H$, $\mathbb{R}$ ya da $\mathbb{C}$ üzerinde bir Hilbert uzayı ve $T \in B(H)$ kompakt ve öz-eşlenik olsun. $H$ içinde, sonlu ya da sonsuz bir $(e_n)$ ortonormal dizisi ve $T e_n = \mu_n e_n$ ile $|\mu_1| \ge |\mu_2| \ge \cdots$ koşullarını sağlayan $\mu_n \ne 0$ gerçek sayıları vardır, öyle ki:

1. dizi sonsuz ise $\mu_n \to 0$ olur;
2. her $x \in H$ için şu geçerlidir:
$$ T x = \sum_{n} \mu_n \langle e_n, x \rangle \, e_n ; $$ {#eq:cst-expansion}
3. $H$, $\ker T$ ile $e_n$'lerin kapalı germesinin ortogonal toplamıdır;
4. $T$'nin her $\mu \ne 0$ özdeğeri bir $\mu_n$'ye eşittir ve özuzayı, $\mu_n = \mu$ olan sonlu sayıda $e_n$ ile gerilir.
:::

::: proof
$e_n$ ve $\mu_n$'yi Adım 3'ten alın. Madde 1 orada gösterildi. Madde 2 için $x \in H$ olsun ve $y_N$'yi şöyle tanımlayalım:
$$ y_N = x - \sum_{n \le N} \langle e_n, x \rangle \, e_n . $$
O zaman $y_N \in H_N$'dir ve Bessel eşitsizliği gereğince $\lVert y_N \rVert \le \lVert x \rVert$ olur. $T e_n = \mu_n e_n$ olduğundan şu geçerlidir:
$$ \Big\lVert T x - \sum_{n \le N} \mu_n \langle e_n, x \rangle \, e_n \Big\rVert = \lVert T y_N \rVert \le \lVert T_N \rVert \, \lVert y_N \rVert \le \lVert T_N \rVert \, \lVert x \rVert . $$
Dizi $N$'de durursa $T_N = 0$ ya da $H_N = \{0\}$'dır ve sağ yan $0$'dır. Aksi hâlde $\lVert T_N \rVert = |\mu_{N+1}| \to 0$ olur. Bu, @eq:cst-expansion eşitliğini ispatlar.

Madde 3 için $P x = \sum_n \langle e_n, x \rangle e_n$, $e_n$'lerin kapalı $E$ germesi üzerine ortogonal izdüşüm olsun ($E$ içinde uygulanan @thm:hilb-parseval). @eq:cst-expansion ve $T$'nin sürekliliği gereğince $T(x - P x) = T x - \sum_n \mu_n \langle e_n, x \rangle e_n = 0$ olur. Demek ki $x - P x \in \ker T$ olmak üzere $x = P x + (x - P x)$'tir. Tersine, $\langle e_n, z \rangle = \langle T e_n, z \rangle / \mu_n = \langle e_n, T z \rangle / \mu_n = 0$ olduğundan her $z \in \ker T$, $E$'ye ortogonaldir.

Madde 4 için $\mu \ne 0$ ile $T x = \mu x$ olsun. O zaman @eq:cst-expansion gereğince $x = T x / \mu$, $E$ içindedir ve @eq:cst-expansion eşitliğinin $e_m$ ile iç çarpımı $(\mu_m - \mu) \langle e_m, x \rangle = 0$ verir. Demek ki $x$, $\mu_m = \mu$ olan sonlu sayıda $e_m$'nin bir bileşimidir.
:::

::: lean thm:cst-spectral
:::

Buna **kompakt öz-eşlenik operatörler için spektral teorem** (spectral theorem for compact self-adjoint operators) denir. $H$'nin ayrılabilir olduğu varsayılmadan geçerlidir. $(\mu_n)$ dizisi, sıfırdan farklı her özdeğeri, özuzayının sonlu olan boyutu kadar sayıda listeler. Bu, yine @thm:fred-spectrum teoreminin 1. ve 2. maddeleridir; bu kez ispat gerçek skalerler için de geçerlidir. @fig:cst-steps içindeki resim dört adımı $\mathbb{R}^3$'te gösteriyor.

::: figure fig:cst-steps {fig=n7-cst-steps width=0.5}
Simetrik bir $3 \times 3$ matris için dört adım. $e_1$ özvektörü, içinde $e_2$ ile değişmez $H_1 = \{e_1\}^\perp$ düzlemi (boyalı) ve $e_3$'ün $H_2 = \{e_1, e_2\}^\perp$ doğrusu (kesikli).
:::

::: corollary cor:cst-eigenbasis (Özvektörlerin tam bir sistemi)
$H$ ayrılabilir ve $T \in B(H)$ kompakt ve öz-eşlenik olsun. O zaman $H$'nin, $T$'nin özvektörlerinden oluşan sayılabilir bir tam ortonormal sistemi vardır. $\ker T = \{0\}$ ise @thm:cst-spectral teoreminin $e_n$'leri böyle bir sistem oluşturur.
:::

::: proof
Kapalı $\ker T$ alt uzayı ayrılabilirdir, dolayısıyla @thm:hilb-separable gereğince sayılabilir bir tam ortonormal sistemi vardır. Bu sistemin vektörleri $0$ için özvektörlerdir. $e_n$'lerle birlikte ortonormal bir sistem oluştururlar ve bu sistem @thm:cst-spectral teoreminin 3. maddesi gereğince tamdır.
:::

::: lean cor:cst-eigenbasis
:::

## Yeniden sinüsler

$K$ için özvektörler $e_n = \sqrt2 \sin(n \pi x)$'in katlarıdır ve $\ker K = \{0\}$'dır. $K f = 0$ olsun ve $u$, $u(0) = u(1) = 0$ ile $C^2$ sınıfından olsun. O zaman $u = K(-u'')$'dür, dolayısıyla $\langle u, f \rangle = \langle -u'', K f \rangle = 0$ olur ve bu $u$'lar yoğundur. Demek ki @cor:cst-eigenbasis ve @thm:cst-spectral teoreminin 4. maddesi gereğince $e_n$'ler $L^2[0, 1]$'in bir tam ortonormal sistemini oluşturur. Bu tabanda $K$, Bölüm 3'te söz verildiği gibi, elemanları $1/(n^2 \pi^2)$ olan köşegen matristir ve @eq:cst-string-expansion her $f \in L^2[0, 1]$ için geçerlidir.

A2'nin Bölüm 9 ile Kısım 14.6'da ve N3'ün Bölüm 10'da verdiği sözler @thm:cst-spectral ile yerine gelir.

::: check chk:cst-theorem
1. $T$, $\ell^2$ üzerindeki $T x = (x_1, x_2/2, x_3/3, \ldots)$ köşegen operatörü olsun. @thm:cst-spectral teoreminin $\mu_n$ ve $e_n$'lerini bulun.
2. $T$, $\lVert T \rVert = 1$ olan kompakt öz-eşlenik bir operatör olsun ve $1$'in bir özdeğer olmadığını varsayın. @prop:cst-norm-eigenvalue ne verir?
3. $u$ birim bir vektör ve, birim bir $v \perp u$ vektörüyle, $T x = \langle u, x \rangle u - \langle v, x \rangle v$ olsun. $\ker T$'yi ve @eq:cst-expansion açılımını bulun.
:::
