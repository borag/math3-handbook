---
title: "Sonlu cisimler ve birim formlar"
source: content/T5-local-fields/11-hilbert-symbol/03-lqfm-unimodular.md
source_hash: "766f3e3e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}$ ve $\mathbb{C}$'den sonra en kolay cisimlerle başlıyoruz. $k$, $q$ elemanlı sonlu bir cisim ve $q$ tek sayı olsun. Kareler, $k^\times$'in indeksi $2$ olan bir alt grubunu oluşturur. Demek ki $k^\times/k^{\times 2}$'nin iki sınıfı vardır.

::: proposition prop:lqfm-finite (Sonlu bir cisim üzerinde kuadratik formlar) {lean="none: Mathlib has no classification of quadratic forms over a finite field"}
$k$, eleman sayısı $q$ tek sayı olan sonlu bir cisim olsun.

1. Rankı en az $2$ olan, dejenere olmayan her form evrenseldir.
2. Rankı en az $3$ olan, dejenere olmayan her form izotroptur.
3. Rankı $n \geq 1$ olan, dejenere olmayan bir $Q$ formu, $d = d(Q)$ ile $\langle 1, \dots, 1, d \rangle$'ye denktir. İki form ancak ve ancak rankları ve diskriminantları aynıysa denktir.
:::

::: proof
1. $\langle a, b \rangle$'ye bakmak yeterlidir. $c \in k^\times$ olsun. $ax^2$ ve $c - by^2$ ifadelerinin her biri $\frac{q + 1}2$ değer alır. Bunlar birlikte $q + 1 > q$ değerdir, dolayısıyla $ax^2 = c - by^2$ olan $x$ ve $y$ vardır.

2. $Q = \langle a, b, c, \dots \rangle$ olsun. 1. madde gereğince $\langle a, b \rangle$, $-c$'yi temsil eder. Demek ki @cor:lqfm-represents gereğince $\langle a, b, c \rangle$ izotroptur.

3. $n \geq 2$ ise $Q$, $1$'i temsil eder ve @eq:lqfm-split gereğince $d(Q') = d(Q)$ ile $Q \cong \langle 1 \rangle \perp Q'$'dür. Rank $1$ oluncaya kadar $Q'$ ile devam ediyoruz. Geriye $\langle d \rangle$ kalır. Denk formların rankları ve diskriminantları aynıdır.
:::

Demek ki her $n \geq 1$ rankı için iki sınıf vardır.

## Birim formlar

$K$, $k$ kalan sınıfı cisminin eleman sayısı $q$ tek sayı olan bir yerel cisim olsun. O zaman $2$, $\mathcal{O}_K$'de bir birimdir. Rankı $n$ olan bir *birim form*, şöyle bir kuadratik formdur:
$$ Q(x) = \sum_{i, j} s_{ij}x_ix_j , \qquad s_{ij} = s_{ji} \in \mathcal{O}_K , \qquad \det(s_{ij}) \in U_K . $$ {#eq:lqfm-unit-form}
Kitaplar böyle bir forma *unimodüler* der. $P$, elemanları $\mathcal{O}_K$'de ve determinantı bir birim olan bir matris olmak üzere $Q'(x) = Q(Px)$ ise iki $Q$ ve $Q'$ birim formunun $\mathcal{O}_K$ *üzerinde* denk olduğunu söylüyoruz. O zaman $\det(s_{ij}') = \det(P)^2\det(s_{ij})$'dir. Demek ki determinantın $U_K/U_K^2$'deki sınıfı bir değişmezdir. Ona yine $d(Q)$ diyoruz. Katsayıları $\pi$ modülünde indirgersek $k$ üzerinde dejenere olmayan bir $\bar Q$ formu elde ederiz.

::: proposition prop:lqfm-unimodular (Birim formlar) {lean="none: the proof needs Hensel's lemma for forms over the ring of integers, which this library has not stated yet"}
$K$, kalan sınıfı cisminin eleman sayısı tek sayı olan bir yerel cisim ve $Q$, rankı $n \geq 1$ olan bir birim form olsun.

1. $Q$, $\mathcal{O}_K$ üzerinde, $d(Q)$ sınıfındaki bir $d$ birimi ile $\langle 1, \dots, 1, d \rangle$'ye denktir. İki birim form $\mathcal{O}_K$ üzerinde ancak ve ancak rankları ve diskriminantları aynıysa denktir. Her rank için iki sınıf vardır.
2. $n \geq 2$ ise her $c \in U_K$ için $Q(x) = c$ olan bir $x \in \mathcal{O}_K^n$ vardır.
3. $n \geq 3$ ise $Q$ izotroptur. $n = 2$ ise $Q$ ancak ve ancak $-d(Q)$ bir birimin karesiyse izotroptur.
4. $Q$, ancak ve ancak $\bar Q$, $k$ üzerinde izotropsa $K$ üzerinde izotroptur.
:::

::: proof
*Adım 1: köşegen bir form.* $\mathcal{O}_K^n$'nin bir tabanında, $Q(v) \in U_K$ olan bir $v$ vektörü arıyoruz. Bir $s_{ii}$ birimse $v = e_i$ taban vektörünü alın. Değilse, determinant bir birim olduğundan $i \neq j$ olan bir $s_{ij}$ birimdir. O zaman $Q(e_i + e_j) = s_{ii} + 2s_{ij} + s_{jj}$ bir birimdir, çünkü $2$ bir birimdir. $v = e_i + e_j$ vektörü tabanda $e_i$'nin yerini alabilir.

$v, w_2, \dots, w_n$ yeni taban olsun. $w_i$ yerine $w_i - \frac{B(w_i, v)}{Q(v)}v$ koyun. Katsayılar $\mathcal{O}_K$'dedir, dolayısıyla bu yine $\mathcal{O}_K^n$'nin bir tabanıdır ve son $n - 1$ vektör $v$'ye ortogonaldir. Demek ki $Q$, $\mathcal{O}_K$ üzerinde, $a_1 = Q(v)$ ile $\langle a_1 \rangle \perp Q'$'ye denktir ve $Q'$ bir birim formdur. Tümevarımla $Q$, $a_i$'leri birim olan $\langle a_1, \dots, a_n \rangle$'ye denktir.

*Adım 2: değerler.* $n \geq 2$ ve $c \in U_K$ olsun. @prop:lqfm-finite gereğince $a_1x^2 + a_2y^2 \equiv c \pmod \pi$ olan $x, y \in \mathcal{O}_K$ vardır. $c$ bir birim olduğundan bunlardan biri bir birimdir. Demek ki $2a_1x$ ve $2a_2y$ türevlerinden biri bir birimdir. Öteki değişkeni olduğu gibi bırakıyoruz ve @prop:lhen-newton gereğince bu değişkeni değiştirerek $\mathcal{O}_K$'de $a_1x^2 + a_2y^2 = c$'nin bir çözümünü elde edebiliyoruz. Bu, 2. maddedir.

*Adım 3: normal biçim.* $n \geq 2$ olsun. Adım 2 gereğince $Q(v) = 1$ olan bir $v = (x, y, 0, \dots, 0)$ vardır ve $x$ ya da $y$ bir birimdir. Demek ki $v$, $\mathcal{O}_K^n$'nin bir tabanına aittir. Adım 1'deki gibi, rankı $n - 1$ olan bir $Q'$ birim formu ile $\langle 1 \rangle \perp Q'$ elde ederiz. Tümevarımla bu, $d$'nin $U_K^2$ modülünde belirli olduğu $\langle 1, \dots, 1, d \rangle$'yi verir. Hensel lemması gereğince bir birim ancak ve ancak $k$'deki sınıfı bir kareyse bir karedir. Demek ki $U_K/U_K^2$'nin iki elemanı vardır ve 1. madde ispatlanmıştır.

*Adım 4: sıfırlar.* $n \geq 3$ ise adım 2 gereğince $\langle a_1, a_2 \rangle$, $-a_3$ değerini alır. Bu bir sıfır verir. $n = 2$ için @prop:lqfm-isotropic kullanın. $-d$ birimi $K$'nin bir elemanının karesiyse bu eleman bir birimdir. Bu, 3. maddeyi ispatlar.

Madde 4, hiçbir sıfırın olmadığı $n = 1$ için ve iki tarafta da bir sıfırın olduğu $n \geq 3$ için açıktır. $n = 2$ için iki taraf da $-d$'nin $k$'deki sınıfının bir kare olduğunu söyler.
:::

$K$ üzerindeki köşegen bir formun elemanları, $u$'lar birim olmak üzere $\pi^mu$'dur ve $\pi^m$'deki kareler çıkarılabilir. Demek ki $K$ üzerindeki her form iki birim formdan oluşur.

::: corollary cor:lqfm-two-parts (İki birim form belirler) {lean="none: the proof needs the unit forms, which this library has not stated yet"}
$K$, kalan sınıfı cisminin eleman sayısı tek sayı olan bir yerel cisim olsun. $K$ üzerinde dejenere olmayan her form, köşegen $Q_0$ ve $Q_1$ birim formlarıyla $Q_0 \perp \pi Q_1$'e denktir. Bu form ancak ve ancak $\bar Q_0$ ya da $\bar Q_1$, $k$ üzerinde izotropsa izotroptur. Demek ki rankı en az $5$ olan her form izotroptur.
:::

::: proof
Köşegen bir formun, değerlemesi çift sayı olan elemanlarını $Q_0$'a, ötekileri $\pi Q_1$'e koyun. $\bar Q_0$ ya da $\bar Q_1$ izotropsa @prop:lqfm-unimodular önermesinin 4. maddesi gereğince $Q_0$ ya da $Q_1$ izotroptur ve toplam da öyledir.

Şimdi $\bar Q_0$ ve $\bar Q_1$ anizotrop olsun ve ilkel bir $(x, y)$ vektörü ile $Q_0(x) + \pi Q_1(y) = 0$ olduğunu varsayın. $\pi$ modülünde $\bar Q_0(\bar x) = 0$ elde ederiz, dolayısıyla $\pi$, $x$'i böler. O zaman $\pi^2$, $Q_0(x)$'i böler, dolayısıyla $\pi$, $Q_1(y)$'yi böler ve $\pi$, $y$'yi de böler. Bu bir çelişkidir.

Rank en az $5$ ise $Q_0$ ya da $Q_1$'in rankı en az $3$'tür ve @prop:lqfm-finite bir sıfır verir.
:::

::: example ex:lqfm-three-squares (Üç kare)
$x^2 + y^2 + z^2$ formu, tek sayı olan her $p$ için $\mathbb{Z}_p$ üzerinde bir birim formdur. Demek ki $\mathbb{Q}_p$'de bir sıfırı vardır.

- $p = 3$: $1 + 1 + 1 \equiv 0 \pmod 3$'tür. $-2 \equiv 1$ sayısı $\mathbb{Z}_3$'te bir karedir ve sıfır $(1, 1, \sqrt{-2})$'dir.
- $p = 5$: sıfır, $\sqrt{-1} \equiv 2$ ile $(1, \sqrt{-1}, 0)$'dır.
- $p = 7$: $1 + 4 + 9 = 14 \equiv 0$'dır ve $-5 \equiv 9 \pmod 7$ bir karedir. Sıfır $(1, 2, \sqrt{-5})$'tir.

$p = 2$ için, @sec:lqfm-opening kısmındaki $4$ modülündeki kalanlarla yapılan akıl yürütme gereğince hiçbir sıfır yoktur.
:::

::: example ex:lqfm-two-parts (Bir satırlık bir test)
$Q = \langle 2, 5, 14, 21 \rangle$, $\mathbb{Q}_7$ üzerinde izotrop mudur? Burada $Q_0 = \langle 2, 5 \rangle$ ve $Q_1 = \langle 2, 3 \rangle$'tür. $7$ modülünde kareler $1, 2, 4$'tür. $-d(Q_0) = -10 \equiv 4$'tür ve bu bir karedir. Demek ki $Q_0$'ın bir sıfırı vardır ve $Q$'nun da bir sıfırı vardır.

$Q' = \langle 1, 1, 7, 7 \rangle$ için iki kısımda da $-d = -1 \equiv 6$'dır ve bu, $7$ modülünde bir kare değildir. Demek ki $Q'$ anizotroptur.
:::

::: pitfall pit:lqfm-two ($2$ asalı farklıdır)
$\mathbb{Z}_2$ üzerinde bu kısmın hemen hemen her adımı bozulur. $x^2 + y^2 + z^2$ formunun rankı $3$, diskriminantı $1$'dir ve $\mathbb{Q}_2$'de hiçbir sıfırı yoktur. $2xy$ formunun matrisi, satırları $(0, 1)$ ve $(1, 0)$ olan, determinantı $-1$ olan matristir, ama formun bütün değerleri çift sayıdır. Demek ki $\mathbb{Z}_2$ üzerinde, elemanları birim olan bir köşegen forma denk değildir. Ayrıca bir birim ancak $8$ modülünde $1$ ise bir karedir, dolayısıyla $\mathbb{F}_2$'deki sınıfı hiçbir şey söylemez.
:::

::: check chk:lqfm-unimodular
1. $\langle 1, 2 \rangle$ formu $\mathbb{F}_3$, $\mathbb{F}_5$, $\mathbb{F}_7$ ve $\mathbb{F}_{11}$ üzerinde izotrop mudur?
2. $\langle 1, 1, 5 \rangle$, $\langle 1, 2, 5 \rangle$ ve $\langle 1, 2, 5, 5 \rangle$ formlarından hangileri $\mathbb{Q}_5$ üzerinde izotroptur?
3. $\langle 1, 1 \rangle$'in temsil ettiği bütün $c \in \mathbb{Q}_7^\times$ sayılarını bulun.
:::
