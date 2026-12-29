---
title: "Bağımsızlık"
source: content/F8-model-theory/12-stability-forking/07-stbl-independence.md
source_hash: "081db266"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Vektörler bir alt uzaydan doğrusal bağımsız, bir cismin elemanları da bir alt cisimden cebirsel bağımsız olabilir. Mirasçılar, her kararlı teoride işleyen bir bağımsızlık tanımı verir.

Bu kısımda $T$ kararlı bir teoridir ve $\mathbb{U}$ büyük modelinde çalışırız.

::: definition def:stbl-independence (Bir model üzerinde bağımsızlık)
$\mathfrak{M}$ bir model, $a$ bir sıralı ve $B$ küçük bir küme olsun. $a$ sıralısının *$M$ üzerinde $B$'den bağımsız* olması, gösterimle
$$ a \mathrel{\perp\!\!\!\perp}_M B , $$
$\operatorname{tp}(a / M \cup B)$'nin, $\operatorname{tp}(a / M)$'nin mirasçısı olması demektir. Bu bağıntıya **model üzerinde bağımsızlık** (independence over a model) denir. Bir $b$ sıralısı için, $B$, $b$'nin bileşenlerinin kümesiyse $a \mathrel{\perp\!\!\!\perp}_M b$ yazarız.
:::

@cor:stbl-forking-types gereğince “mirasçısıdır” yerine “komirasçısıdır”, “$M$ üzerinde bölünmez” ya da “$M$ üzerinde çatallanmaz” koyabiliriz ve sonuç aynıdır. @thm:stbl-unique-heir gereğince tanımlarla bir test de vardır. $p = \operatorname{tp}(a / M)$ olsun. O zaman $a \mathrel{\perp\!\!\!\perp}_M B$, ancak ve ancak her $\varphi(x, y)$ formülü ve $M \cup B$ içindeki her $b$ sıralısı için şu geçerliyse doğrudur:
$$ \models \varphi(a, b) \iff \models d_p \varphi(b) . $$

::: theorem thm:stbl-independence (Bağımsızlığın kuralları)
$\mathfrak{M}$ bir model, $a$ ve $b$ sıralılar ve $B$ küçük bir küme olsun.

1. *Simetri.* $a \mathrel{\perp\!\!\!\perp}_M b$ ancak ve ancak $b \mathrel{\perp\!\!\!\perp}_M a$ ise geçerlidir.
2. *Sonlu karakter.* $a \mathrel{\perp\!\!\!\perp}_M B$ ancak ve ancak $B$ içindeki her sonlu $c$ sıralısı için $a \mathrel{\perp\!\!\!\perp}_M c$ ise geçerlidir.
3. *Varlık ve teklik.* Her $p \in S_n(M)$ için $p$'yi gerçekleyen ve $a' \mathrel{\perp\!\!\!\perp}_M B$ olan bir $a'$ vardır. Bunların herhangi ikisinin $M \cup B$ üzerindeki tipi aynıdır.
4. *Geçişlilik.* $\mathfrak{M} \preccurlyeq \mathfrak{N}$ modeller olsun. O zaman $a \mathrel{\perp\!\!\!\perp}_M N \cup B$ ancak ve ancak $a \mathrel{\perp\!\!\!\perp}_M N$ ve $a \mathrel{\perp\!\!\!\perp}_N B$ ise geçerlidir.
5. *Yerel karakter.* Her $\mathfrak{N}$ modeli için $\lvert M \rvert \leq \lvert \mathcal{L} \rvert$ ve $a \mathrel{\perp\!\!\!\perp}_M N$ olan bir $\mathfrak{M} \preccurlyeq \mathfrak{N}$ modeli vardır.
:::

::: proof
1. $a \mathrel{\perp\!\!\!\perp}_M b$ olsun. O zaman $\operatorname{tp}(a / Mb)$ bir mirasçıdır, dolayısıyla @lem:stbl-duality gereğince $\operatorname{tp}(b / Ma)$ bir komirasçıdır. @thm:stbl-unique-heir gereğince bu, mirasçının kendisidir. Demek ki $b \mathrel{\perp\!\!\!\perp}_M a$ olur. Öbür yön aynıdır.

2. $M \cup B$ üzerindeki bir formül $B$'nin yalnızca sonlu sayıda elemanını kullanır. Demek ki tanımlarla test, $B$ için ancak ve ancak $B$ içindeki her sonlu sıralı için geçerliyse geçerlidir.

3. Bu, $\mathbb{U}$'nun küçük bir küme üzerindeki her tipi gerçeklemesiyle birlikte @thm:stbl-unique-heir teoremidir.

4. $p = \operatorname{tp}(a / M)$ ve $q = \operatorname{tp}(a / N)$ olsun. $a \mathrel{\perp\!\!\!\perp}_M N$ olduğunu varsayalım. $N$ içindeki $c$ için $\varphi(x, c) \in q$ ancak ve ancak $\models d_p \varphi(c)$ ise geçerlidir. Demek ki $d_p \varphi$, $q$'nun da bir tanımıdır ve $d_p \varphi$ ile $d_q \varphi$ denktir. Demek ki $a \mathrel{\perp\!\!\!\perp}_M N \cup B$ ve $a \mathrel{\perp\!\!\!\perp}_N B$ için testler aynıdır. Bu, bir yönü ispatlar. Öbür yön için, $a \mathrel{\perp\!\!\!\perp}_M N \cup B$, 2. madde gereğince $a \mathrel{\perp\!\!\!\perp}_M N$'yi verir; sonra aynı akıl yürütme $a \mathrel{\perp\!\!\!\perp}_N B$'yi verir.

5. $\lvert N \rvert \leq \lvert \mathcal{L} \rvert$ ise $\mathfrak{M} = \mathfrak{N}$ alın. Aksi hâlde $q = \operatorname{tp}(a / N)$ olsun. En çok $\lvert \mathcal{L} \rvert$ tane $d_q \varphi$ formülü vardır ve her birinin $N$ içinde sonlu sayıda parametresi vardır. @thm:mstr-downward gereğince bunların hepsini içeren ve $\lvert M \rvert \leq \lvert \mathcal{L} \rvert$ olan bir $\mathfrak{M} \preccurlyeq \mathfrak{N}$ vardır. Demek ki $d_q \varphi$ formülleri $M$ üzerindedir ve $p = \operatorname{tp}(a / M)$'yi de tanımlar. Demek ki $q$, $p$'nin mirasçısıdır.
:::

Kural 4'ün arkasındaki resim, @fig:stbl-independence içindeki gibi, yan yana iki dikdörtgen biçimindedir. Küçük dikdörtgenlerin ikisi de bağımsızsa büyük dikdörtgen de bağımsızdır ve tersine.

::: figure fig:stbl-independence {fig=f8-stbl-independence width=0.95}
Solda geçişlilik kuralı. Alt satır $M$'den $N$'ye ve $N \cup B$'ye büyür, üst satıra ise $a$ eklenmiştir. Sağda cebirsel kapalı $k$ ve sırasıyla iki ve üç bağımsız bileşenli $a$ ve $b$ sıralıları. Bir ayrıttaki sayı bir aşkınlık derecesidir. Bağımsızlık, karşılıklı ayrıtların aynı sayıyı taşıması demektir. Çizim büyüklükleri değil, içermeleri gösterir.
:::

## Bağımsızlık ve rank

::: proposition prop:stbl-fields (Cebirsel kapalı cisimlerde bağımsızlık)
$p$, $0$ ya da bir asal sayı olmak üzere $\mathbb{U}$, $\operatorname{ACF}_p$'nin bir büyük modeli olsun. $k$ küçük ve cebirsel kapalı bir alt cisim olsun, $a$ ve $b$ sıralılar olsun. O zaman $a \mathrel{\perp\!\!\!\perp}_k b$ ancak ve ancak şu geçerliyse doğrudur:
$$ \operatorname{trdeg}_k k(a, b) = \operatorname{trdeg}_k k(a) + \operatorname{trdeg}_k k(b) . $$
:::

$k$ cismi @cor:acfm-complete gereğince bir modeldir. Koşul, $k(a)$'nın $k$ üzerindeki bir aşkınlık tabanının $k(b)$ üzerinde cebirsel bağımsız kaldığını söyler. İspat rankı kullanır ve ana adımı bütün tümüyle aşkın teorilerde geçerlidir.

::: proposition prop:stbl-rank (Bağımsızlık rankı korur)
$T$ tümüyle aşkın, $\mathfrak{M}$ bir model ve $M \subseteq B$ olsun. $q \in S_n(B)$, $p \in S_n(M)$'yi genişletsin. O zaman $q$, ancak ve ancak $\operatorname{MR}(q) = \operatorname{MR}(p)$ ise $p$'nin mirasçısıdır.
:::

::: proof
$T$ teorisi, @thm:morr-totally-transcendental teoreminin 1. maddesi ve @thm:stbl-stable-theories gereğince kararlıdır. $\alpha = \operatorname{MR}(p)$ olsun; bu bir ordinaldir. $\varphi \in p$'nin rankı $\alpha$ ve derecesi $\operatorname{MD}(p)$ olsun.

*$p$'nin $B$ üzerinde, rankı $\alpha$ olan bir genişlemesi vardır.* @prop:morr-type-formula önermesinin 2. maddesi gereğince $\varphi$ formülü, rankı $\alpha$ olan bir $q_0 \in S_n(B)$'nin içindedir. Aynı önermenin 1. maddesi gereğince her $\psi \in p$ için $\varphi \wedge \neg \psi$ formülünün rankı $\alpha$'dan küçüktür. Demek ki $q_0$ içinde değildir ve $\psi \in q_0$'dır. Demek ki $q_0$, $p$'yi genişletir.

*$p$'nin rankı $\alpha$ olan her $q$ genişlemesi bir komirasçıdır.* $q$ içindeki bir $\psi(x, b)$ formülünün $M$ içinde çözümü olmadığını varsayalım. $\varphi$ ile tümel evetlemesini alabiliriz; dolayısıyla $\psi(x, b)$, $\varphi(x)$'i gerektirir ve rankı $\alpha$'dır. @thm:stbl-forking-models gereğince $M$ üzerinde bölünür. Demek ki $M$ üzerinde ayırt edilemez olan, $b_0 = b$ olan bir $(b_i)$ dizisi ve $\psi(x, b_i)$ formüllerinin hiçbir $k$ tanesinin ortak çözümü olmayacak biçimde bir $k$ sayısı vardır. $M$ üzerinde bir otomorfizma $b$'yi $b_i$'ye götürür, dolayısıyla her $\psi(x, b_i)$'nin rankı $\alpha$'dır ve her biri $\varphi(x)$'i gerektirir. @prop:morr-rank-rules önermesinin 4. maddesi gereğince $\varphi$'nin rankı en az $\alpha + 1$'dir; bu bir çelişkidir.

@thm:stbl-unique-heir gereğince $p$'nin mirasçısı tek komirasçıdır. Demek ki $q_0$ mirasçıdır ve rankı $\alpha$ olan tek genişlemedir.
:::

::: proof {of=prop:stbl-fields}
$\operatorname{ACF}_p$ teorisi tümüyle aşkındır (@ex:morr-stable-examples). @prop:stbl-rank gereğince $a \mathrel{\perp\!\!\!\perp}_k b$ ancak ve ancak $\operatorname{MR}(a / k \cup b) = \operatorname{MR}(a / k)$ ise geçerlidir. @cor:morr-transcendence-degree gereğince sağ taraf $\operatorname{trdeg}_k k(a)$'dır. Sol taraf $\operatorname{trdeg}_{k(b)} k(a, b)$'dir, çünkü $k(b)$ cisminin her elemanı $k \cup b$ üzerinde tanımlanabilirdir.

$k(b)$'nin $k$ üzerindeki bir aşkınlık tabanı ile $k(a, b)$'nin $k(b)$ üzerindeki bir aşkınlık tabanı birlikte $k(a, b)$'nin $k$ üzerindeki bir aşkınlık tabanını oluşturur (@def:aclo-basis). Demek ki
$$ \operatorname{trdeg}_{k(b)} k(a, b) = \operatorname{trdeg}_k k(a, b) - \operatorname{trdeg}_k k(b) . $$
Bu, ifadeyi verir.
:::

::: corollary cor:stbl-degree-one (Modeller üzerindeki tiplerin derecesi 1'dir)
Tümüyle aşkın bir teoride bir model üzerindeki her tipin Morley derecesi $1$'dir.
:::

::: proof
$\varphi \in p$'nin rankı $\alpha = \operatorname{MR}(p)$ ve derecesi $d = \operatorname{MD}(p)$ olsun. @thm:morr-degree gereğince küçük bir $B \supseteq M$ kümesi ve $B$ üzerinde, rankı $\alpha$ olan, ikişer ikişer ortak çözümü olmayan ve $\varphi$'yi gerektiren $\varphi_1, \dots, \varphi_d$ formülleri vardır. Her $\varphi_i$, $B$ üzerinde rankı $\alpha$ olan bir tipin içindedir. @prop:stbl-rank önermesinin ispatındaki gibi bu tip $p$'yi genişletir, dolayısıyla $p$'nin mirasçısıdır. Tek bir mirasçı vardır, dolayısıyla $d = 1$'dir.
:::

::: example ex:stbl-pairwise (İkişer ikişer bağımsız, ama birlikte değil)
$k$ cebirsel kapalı olsun, $b$ ve $c$, $k$ üzerinde cebirsel bağımsız olsun ve $a = b + c$ olsun. O zaman $k(a, b) = k(b, c)$'nin aşkınlık derecesi $2 = 1 + 1$'dir. Demek ki $a \mathrel{\perp\!\!\!\perp}_k b$ ve aynı biçimde $a \mathrel{\perp\!\!\!\perp}_k c$ olur. Ama $a$, $k(b, c)$ içindedir, dolayısıyla $a$, $k$ üzerinde $(b, c)$'den bağımsız değildir.

Kural 4 neyin eksik olduğunu söyler. $K$, $k(b)$'nin cebirsel kapanışı olsun. O zaman $a \mathrel{\perp\!\!\!\perp}_k K$ olur, ama $a \mathrel{\perp\!\!\!\perp}_K c$ geçerli değildir, çünkü $a = b + c$, $K(c)$ üzerinde cebirsel, $K$ üzerinde aşkındır.
:::

## Başka kümeler üzerinde

@def:stbl-independence tanımında taban bir modeldir. Küçük bir $A$ kümesi için, $\operatorname{tp}(a / A \cup b)$, $A$ üzerinde çatallanmıyorsa $a$'nın $A$ üzerinde $b$'den bağımsız olduğunu söyleriz. @cor:stbl-forking-types gereğince bir model üzerinde bu aynı bağıntıdır. Kurallar, bir değişiklikle, geçerli kalır. Bir model üzerinde mirasçı tektir, ama $A$ üzerindeki bir tipin çatallanmayan birkaç genişlemesi olabilir. @pit:stbl-heir-model içinde, her sınıf için bir tane olmak üzere, iki tane vardır. İki sınıf, $\emptyset$ üzerinde cebirsel olan sanal elemanlardır (@def:mstr-eq). Onlara ad verirsek tip, biz onu genişletmeden önce ayrılır. $\operatorname{acl}^{\mathrm{eq}}(A)$, $\mathbb{U}^{\mathrm{eq}}$'nun $A$ üzerinde cebirsel olan bütün elemanlarının kümesi olsun.

::: theorem thm:stbl-general-base (Bir küme üzerinde bağımsızlık)
$T$ kararlı olsun ve $A \subseteq B \subseteq C$, $\mathbb{U}^{\mathrm{eq}}$'nun küçük alt kümeleri olsun.

1. $A$ üzerinde bağımsızlık simetriktir.
2. $\operatorname{tp}(a / C)$, ancak ve ancak $\operatorname{tp}(a / C)$ $B$ üzerinde çatallanmıyorsa ve $\operatorname{tp}(a / B)$ $A$ üzerinde çatallanmıyorsa $A$ üzerinde çatallanmaz.
3. $A$ üzerindeki her tipin $B$'ye, $A$ üzerinde çatallanmayan bir genişlemesi vardır.
4. $B$ üzerindeki her $p$ tipi için, $\lvert A_0 \rvert \leq \lvert \mathcal{L} \rvert$ olan ve $p$'nin $A_0$ üzerinde çatallanmadığı bir $A_0 \subseteq B$ vardır.
5. $A = \operatorname{acl}^{\mathrm{eq}}(A)$ ise 3. maddedeki genişleme tektir.
:::

Bu teoremi ispatlamıyoruz; bkz. [@chernikov2015, Kısım 3].

::: check chk:stbl-independence

1. $\mathfrak{M}$ bir model ve $a \mathrel{\perp\!\!\!\perp}_M a$ olsun. $a$'nın $M$ içinde olduğunu gösterin.
2. $k$ cebirsel kapalı, $b$, $k$ üzerinde aşkın ve $c$, $k(b)$ üzerinde aşkın olmak üzere $a = (b^2, c)$ olsun. $a$, $k$ üzerinde $b$'den bağımsız mıdır? $c$ bağımsız mıdır?
3. Geçişliliğin ispatı $\mathfrak{N}$'nin bir model olduğunu nerede kullanır?
:::
