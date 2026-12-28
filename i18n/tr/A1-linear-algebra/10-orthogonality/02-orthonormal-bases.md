---
title: Ortonormal tabanlar
source: content/A1-linear-algebra/10-orthogonality/02-orthonormal-bases.md
source_hash: "46aa13d5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbf{v} = (1, 2, 3)$ vektörünü, $\mathbb{R}^3$ uzayının $\mathbf{u}_1 = (1, 1, 1)$, $\mathbf{u}_2 = (1, -1, 0)$, $\mathbf{u}_3 = (1, 1, -2)$ tabanında yazın. Bölüm 5'te bu, koordinatlar için $3 \times 3$ boyutlu bir sistemi çözmek demekti. Ama bu üç vektör birbirine ortogonaldir: $\mathbf{u}_1 \cdot \mathbf{u}_2 = 0$, $\mathbf{u}_1 \cdot \mathbf{u}_3 = 0$ ve $\mathbf{u}_2 \cdot \mathbf{u}_3 = 0$. $\mathbf{v} = c_1\mathbf{u}_1 + c_2\mathbf{u}_2 + c_3\mathbf{u}_3$ eşitliğinin iki yanının $\mathbf{u}_1$ ile standart iç çarpımını alın. Sağdaki üç terimden ikisi 0'dır ve geriye $\mathbf{v} \cdot \mathbf{u}_1 = c_1 \, \mathbf{u}_1 \cdot \mathbf{u}_1$ kalır, yani $c_1 = 6/3 = 2$. Aynı yolla $c_2 = -1/2$ ve $c_3 = -3/6 = -1/2$ bulunur. Kontrol edin: $2(1, 1, 1) - \tfrac12(1, -1, 0) - \tfrac12(1, 1, -2) = (1, 2, 3)$. Her koordinat tek bir standart iç çarpımdan gelir, çözülecek bir sistem yoktur.

## Ortogonal ve ortonormal listeler

::: definition def:orthogonal-set (Ortogonal küme)
Bir iç çarpım uzayının $\mathbf{u}_1, \dots, \mathbf{u}_k$ vektör listesi, her $i \neq j$ için $\langle \mathbf{u}_i, \mathbf{u}_j \rangle = 0$ olduğunda bir **ortogonal küme** (orthogonal set) olur.
:::

::: lean def:orthogonal-set
:::

::: definition def:orthonormal (Ortonormal liste ve ortonormal taban)
$\mathbf{q}_1, \dots, \mathbf{q}_k$ listesi, birim vektörlerden oluşan bir ortogonal küme olduğunda **ortonormal** (orthonormal) olur:
$$ \langle \mathbf{q}_i, \mathbf{q}_j \rangle = \begin{cases} 1 & \text{eğer } i = j, \\ 0 & \text{eğer } i \neq j. \end{cases} $$ {#eq:orth-orthonormal}
Bir $V$ iç çarpım uzayının **ortonormal taban**ı (orthonormal basis), $V$'nin bir [[basis|taban]]ı olan bir ortonormal listedir.
:::

::: lean def:orthonormal
:::

Bir ortonormal listenin vektörleri için $\mathbf{q}$ harfini kullanırız. Bir ortogonal küme sıfır vektörünü içerebilir ama bir ortonormal liste içeremez, çünkü vektörlerinin her birinin uzunluğu 1'dir. $\mathbf{u}_1, \dots, \mathbf{u}_k$ sıfırdan farklı vektörlerin bir ortogonal kümesi ise $\mathbf{u}_1 / \lVert \mathbf{u}_1 \rVert, \dots, \mathbf{u}_k / \lVert \mathbf{u}_k \rVert$ ortonormaldir: pozitif bir sayıya bölmek iç çarpımları 0 bırakır ve uzunlukları 1 yapar.

::: example ex:orth-orthonormal-lists (Ortonormal listeler)
1. $\mathbb{R}^n$ uzayının [[standard-basis|standart taban]]ı $\mathbf{e}_1, \dots, \mathbf{e}_n$ bir ortonormal tabandır.
2. $\mathbf{q}_1 = (\tfrac35, \tfrac45)$ ve $\mathbf{q}_2 = (-\tfrac45, \tfrac35)$ vektörleri $\mathbb{R}^2$ için bir ortonormal taban oluşturur. Bunlar, $\cos\theta = \tfrac35$ olan $\theta$ açısı kadar döndürülmüş standart tabandır.
3. $(1, 1, 1)/\sqrt3$, $(1, -1, 0)/\sqrt2$ ve $(1, 1, -2)/\sqrt6$ vektörleri, baştaki örneğin vektörlerinin uzunluğu 1 olacak biçimde ölçeklenmiş hâlidir. Bunlar $\mathbb{R}^3$ için bir ortonormal taban oluşturur.
4. $[-\pi, \pi]$ üzerindeki sürekli fonksiyonların $\langle f, g \rangle = \int_{-\pi}^{\pi} f g \, dx$ ile verilen uzayında $1, \cos x, \sin x, \cos 2x, \sin 2x, \dots$ fonksiyonları bir ortogonal küme oluşturur. Örneğin $\int_{-\pi}^{\pi} \sin x \cos x \, dx = \tfrac12 \int_{-\pi}^{\pi} \sin 2x \, dx = 0$. Bölüm 11 bu kümeyi fonksiyonlara yaklaşmak için kullanır.
5. $(1, 0)$, $(1, 1)$ listesi $\mathbb{R}^2$ için bir tabandır ama bir ortogonal küme değildir, çünkü $(1, 0) \cdot (1, 1) = 1$.
:::

## Ortogonal kümeler bağımsızdır

::: theorem thm:orthogonal-independent (Ortogonal kümeler bağımsızdır)
Sıfırdan farklı vektörlerin bir ortogonal kümesi $\mathbf{u}_1, \dots, \mathbf{u}_k$ [[linear-independence|doğrusal bağımsız]]dır. Özellikle her ortonormal liste doğrusal bağımsızdır ve [[dimension|boyut]]u $n$ olan bir uzayda $n$ vektörlük bir ortonormal liste bir ortonormal tabandır.
:::

::: proof
$c_1\mathbf{u}_1 + \dots + c_k\mathbf{u}_k = \mathbf{0}$ olsun. İki yanın $\mathbf{u}_j$ ile iç çarpımını alın. Doğrusallıktan,
$$ c_1 \langle \mathbf{u}_1, \mathbf{u}_j \rangle + \dots + c_k \langle \mathbf{u}_k, \mathbf{u}_j \rangle = \langle \mathbf{0}, \mathbf{u}_j \rangle = 0 . $$
$i \neq j$ olan her terim 0'dır, bu yüzden $c_j \langle \mathbf{u}_j, \mathbf{u}_j \rangle = 0$. $\mathbf{u}_j \neq \mathbf{0}$ olduğundan pozitiflik $\langle \mathbf{u}_j, \mathbf{u}_j \rangle > 0$ verir, dolayısıyla $c_j = 0$. Bu her $j$ için geçerlidir. Son iddia @cor:n-vectors-basis sonucundan çıkar: boyutu $n$ olan bir uzayda $n$ bağımsız vektör bir taban oluşturur.
:::

::: lean thm:orthogonal-independent
:::

Teorem size örneğin $1, \cos x, \sin x, \dots, \cos nx, \sin nx$ fonksiyonlarının bağımsız olduğunu söyler. Bunu grafiklerine bakarak görmek kolay değildir.

## İç çarpımlarla koordinatlar

Baştaki hesap her iç çarpım uzayında işler.

::: proposition prop:orth-coordinates (Ortogonal tabanda koordinatlar)
$\mathbf{u}_1, \dots, \mathbf{u}_n$, $V$ uzayının sıfırdan farklı vektörlerden oluşan bir ortogonal tabanı olsun. O zaman $V$'deki her $\mathbf{v}$ için
$$ \mathbf{v} = \frac{\langle \mathbf{v}, \mathbf{u}_1 \rangle}{\langle \mathbf{u}_1, \mathbf{u}_1 \rangle}\mathbf{u}_1 + \dots + \frac{\langle \mathbf{v}, \mathbf{u}_n \rangle}{\langle \mathbf{u}_n, \mathbf{u}_n \rangle}\mathbf{u}_n . $$
$\mathbf{q}_1, \dots, \mathbf{q}_n$ tabanı ortonormal ise formül şu olur:
$$ \mathbf{v} = \langle \mathbf{v}, \mathbf{q}_1 \rangle \mathbf{q}_1 + \dots + \langle \mathbf{v}, \mathbf{q}_n \rangle \mathbf{q}_n . $$ {#eq:orth-coordinates}
:::

::: proof
$\mathbf{u}_i$ vektörleri bir taban oluşturduğundan bazı $c_i$ sayıları için $\mathbf{v} = c_1\mathbf{u}_1 + \dots + c_n\mathbf{u}_n$ olur. $\mathbf{u}_j$ ile iç çarpım, @thm:orthogonal-independent teoreminin ispatındaki gibi $\langle \mathbf{v}, \mathbf{u}_j \rangle = c_j \langle \mathbf{u}_j, \mathbf{u}_j \rangle$ verir. $\langle \mathbf{u}_j, \mathbf{u}_j \rangle > 0$ değerine bölün. Bir ortonormal tabanda her $\langle \mathbf{q}_j, \mathbf{q}_j \rangle$ değeri 1'dir.
:::

::: lean prop:orth-coordinates
:::

Demek ki $\mathbf{v}$ vektörünün bir ortonormal tabandaki $j$. [[coordinate-vector|koordinat]]ı $\langle \mathbf{v}, \mathbf{q}_j \rangle$ sayısıdır. Bu, $\mathbf{v}$'nin $\mathbf{q}_j$ doğrusu üzerindeki gölgesinin işaretli uzunluğudur. @fig:orthonormal-coordinates bunu düzlemde gösteriyor.

::: figure fig:orthonormal-coordinates {fig=a1-orthonormal-coordinates width=0.6}
$\mathbf{v} = (2, 1)$ vektörü, $\mathbf{q}_1 = (\tfrac35, \tfrac45)$, $\mathbf{q}_2 = (-\tfrac45, \tfrac35)$ ortonormal tabanında. Kesikli çizgiler $\mathbf{v}$'den iki doğruya dik olarak iner ve $\langle \mathbf{v}, \mathbf{q}_1 \rangle \mathbf{q}_1 = 2\mathbf{q}_1$ ile $\langle \mathbf{v}, \mathbf{q}_2 \rangle \mathbf{q}_2 = -\mathbf{q}_2$ noktalarına ulaşır.
:::

Burada $\mathbf{v} \cdot \mathbf{q}_1 = \tfrac65 + \tfrac45 = 2$ ve $\mathbf{v} \cdot \mathbf{q}_2 = -\tfrac85 + \tfrac35 = -1$, dolayısıyla $\mathbf{v} = 2\mathbf{q}_1 - \mathbf{q}_2$. Kontrol edin: $2(\tfrac35, \tfrac45) - (-\tfrac45, \tfrac35) = (2, 1)$.

Bir ortonormal tabanda iç çarpımlar ve uzunluklar, uzay ne olursa olsun, koordinatlardan standart iç çarpımla hesaplanır.

::: proposition prop:orth-parseval (Koordinatlardan uzunluklar)
$\mathbf{q}_1, \dots, \mathbf{q}_n$, $V$ uzayının bir ortonormal tabanı olsun ve $\mathbf{v} = \sum a_i\mathbf{q}_i$ ile $\mathbf{w} = \sum b_i\mathbf{q}_i$ alınsın. O zaman
$$ \langle \mathbf{v}, \mathbf{w} \rangle = a_1 b_1 + \dots + a_n b_n \quad\text{ve}\quad \lVert \mathbf{v} \rVert^2 = a_1^2 + \dots + a_n^2 . $$ {#eq:orth-parseval}
:::

::: proof
Her yuvada doğrusallıkla açın: $\langle \mathbf{v}, \mathbf{w} \rangle = \sum_i \sum_j a_i b_j \langle \mathbf{q}_i, \mathbf{q}_j \rangle$. @eq:orth-orthonormal gereğince yalnızca $i = j$ olan terimler kalır ve her biri $a_i b_i$ olur. İkinci formül için $\mathbf{w} = \mathbf{v}$ alın.
:::

::: lean prop:orth-parseval
:::

Yukarıdaki $\mathbf{v} = (2, 1)$ için $\lVert \mathbf{v} \rVert^2 = 2^2 + (-1)^2 = 5$ olur ve bu, standart tabanda $2^2 + 1^2$ ile de aynıdır. @eq:orth-parseval formülü, $n$ ortogonal kenarlı Pisagor'dur. Ortonormal olmayan bir tabanda yanlıştır: $(1, 0)$, $(1, 1)$ tabanında $(0, 1)$ vektörünün koordinatları $-1$ ve $1$'dir ve $(-1)^2 + 1^2 = 2 \neq 1$.

## Ortonormal sütunlu matrisler

$\mathbb{R}^m$ uzayının $\mathbf{q}_1, \dots, \mathbf{q}_k$ vektörlerini $m \times k$ boyutlu bir $Q$ matrisinin sütunları yapın. $Q^{\mathsf T}Q$ matrisinin $(i, j)$ elemanı, $Q^{\mathsf T}$'nin $i$. satırının $Q$'nun $j$. sütunuyla çarpımıdır, yani $\mathbf{q}_i \cdot \mathbf{q}_j$. Dolayısıyla
$$ \text{Matris } Q \text{'nun sütunları ortonormaldir} \quad\text{ancak ve ancak}\quad Q^{\mathsf T}Q = I_k . $$ {#eq:orth-qtq}
Bu, @eq:orth-orthonormal bağıntısının bütün ikililer için aynı anda yazılışıdır. $k = m$ ise bir $\mathbf{v}$ vektörünün sütunların tabanındaki koordinatları $\mathbf{c} = (\mathbf{q}_1 \cdot \mathbf{v}, \dots, \mathbf{q}_m \cdot \mathbf{v}) = Q^{\mathsf T}\mathbf{v}$ olur. Bölüm 5'te koordinatlar $\mathbf{c} = Q^{-1}\mathbf{v}$ idi, yani böyle bir $Q$'nun tersi onun [[transpose|devrik]]idir. @sec:orthogonal-matrices bu matrisleri inceler.

::: example ex:orth-coordinates-matrix (Tek bir matris çarpımıyla koordinatlar)
$Q$ matrisinin sütunları $(1, 1, 1)/\sqrt3$, $(1, -1, 0)/\sqrt2$ ve $(1, 1, -2)/\sqrt6$ olsun ve $\mathbf{v} = (1, 2, 3)$ alınsın. O zaman
$$ Q^{\mathsf T}\mathbf{v} = \left( \frac{6}{\sqrt3}, \frac{-1}{\sqrt2}, \frac{-3}{\sqrt6} \right) = \left( 2\sqrt3, -\frac{\sqrt2}{2}, -\frac{\sqrt6}{2} \right) . $$
Bunlar ortonormal tabandaki koordinatlardır. Baştaki $2, -\tfrac12, -\tfrac12$ sayılarından $\sqrt3$, $\sqrt2$, $\sqrt6$ çarpanlarıyla ayrılırlar. Bunlar, ölçeklemeden önceki vektörlerin uzunluklarıdır. Koordinatların karelerinin toplamı $12 + \tfrac12 + \tfrac32 = 14 = \lVert \mathbf{v} \rVert^2$ olur, tıpkı @prop:orth-parseval önermesinin söylediği gibi.
:::

::: pitfall pit:orth-formula-needs-orthogonal
$c_j = \langle \mathbf{v}, \mathbf{u}_j \rangle / \langle \mathbf{u}_j, \mathbf{u}_j \rangle$ formülü yalnızca ortogonal tabanlar içindir. $\mathbf{u}_1 = (1, 0)$, $\mathbf{u}_2 = (1, 1)$ tabanında $\mathbf{v} = (0, 1)$ için $0$ ve $\tfrac12$ sayılarını verir ve $0\mathbf{u}_1 + \tfrac12\mathbf{u}_2 = (\tfrac12, \tfrac12) \neq \mathbf{v}$ olur. Gerçek koordinatlar $-1$ ve $1$'dir. Taban ortogonal değilse sistemi çözün ya da önce @sec:gram-schmidt ile tabanı ortogonal yapın.
:::

::: check chk:orthonormal-bases
1. $(1, 2, 2)/3$, $(2, 1, -2)/3$ ve $(2, -2, 1)/3$ vektörlerinin $\mathbb{R}^3$ için bir ortonormal taban oluşturduğunu gösterin ve $(3, 0, 3)$ vektörünün bu tabandaki koordinatlarını bulun.
2. Hangi $a$ ve $b$ sayıları için $(a, b)$, $(\tfrac35, \tfrac45)$ vektörüne ortogonal bir birim vektördür?
3. $4 \times 2$ boyutlu bir $Q$ matrisi için $Q^{\mathsf T}Q = I_2$. $\mathbf{x} = (3, 4)$ için $\lVert Q\mathbf{x} \rVert$ kaçtır?
:::
