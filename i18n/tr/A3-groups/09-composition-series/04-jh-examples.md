---
title: Bilinen grupların bileşim çarpanları
source: content/A3-groups/09-composition-series/04-jh-examples.md
source_hash: "2a1d3a39"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir grubun bileşim çarpanlarını bulmak için önce grubu bir normal alt grupta kesmek işe yarar.

::: proposition prop:jh-normal-factors (Bir normal alt grubun ve bölüm grubunun çarpanları)
$N$, sonlu bir $G$ grubunun normal alt grubu olsun. $G$'nin bileşim çarpanları, $N$'nin bileşim çarpanlarıyla $G/N$'nin bileşim çarpanlarının, katlılıklarıyla sayılmış birleşimidir.
:::

::: proof
$G/N$ için bir bileşim serisi alın: $G/N = Q_0 \supseteq Q_1 \supseteq \dots \supseteq Q_k = \{N\}$ (@prop:jh-existence). Karşılık teoremine (@thm:hom-correspondence) göre, $G$'nin $N$'yi içeren bir $G_i$ alt grubu için $Q_i = G_i/N$ olur ve $G_0 = G$, $G_k = N$ olur. $G_i$ grubu ve onun normal alt grubu $N$ için karşılık teoremi, $G_{i+1}/N$, $G_i/N$ içinde normal olduğundan $G_{i+1}$'in $G_i$ içinde normal olduğunu gösterir. Üçüncü izomorfizma teoremi (@thm:hom-third-isomorphism) şunu verir:
$$ G_i / G_{i+1} \cong (G_i/N) / (G_{i+1}/N) = Q_i / Q_{i+1} , $$
bu da basittir. $G_0 \supseteq \dots \supseteq G_k = N$ serisinin ardına $N$'nin bir bileşim serisini ekleyin. Sonuç, çarpanları önce $G/N$'nin sonra $N$'nin çarpanları olan, $G$'nin bir bileşim serisidir. @thm:jh-jordan-holder gereğince $G$'nin her bileşim serisinin çarpanları bunlardır.
:::

::: corollary cor:jh-product-factors (Çarpımlar)
$G$ ve $H$ sonlu gruplar olmak üzere $G \times H$'nin bileşim çarpanları, $G$'nin çarpanlarıyla $H$'nin çarpanlarının birleşimidir.
:::

::: proof
$(g, h) \mapsto h$ izdüşümü, $G \times H$'den $H$'ye çekirdeği $G \times \{e\}$ olan bir homomorfizmadır (@sec:sdp-external). Yani $G \times \{e\}$ normaldir, $G$'ye izomorftur ve bölüm grubu, birinci izomorfizma teoremine (@thm:hom-first-isomorphism) göre $H$'ye izomorftur. @prop:jh-normal-factors önermesini uygulayın.
:::

## Devirli gruplar

$n = p_1^{a_1} \cdots p_r^{a_r}$ olsun, $p_i$ farklı asallar olsun ve $k = a_1 + \dots + a_r$ alın. @ex:jh-z60 içindeki $\mathbb{Z}/60$ örneğinde olduğu gibi, $\mathbb{Z}/n$'nin bir bileşim serisi her adımda mertebeyi bir asala böler. Bu yüzden bileşim çarpanları, her biri $a_i$ kez olmak üzere $\mathbb{Z}/p_i$ gruplarıdır ve bileşim uzunluğu $k$'dir. Asal listesinin her sıralaması için bir bileşim serisi vardır, dolayısıyla
$$ \frac{k!}{a_1! \, a_2! \cdots a_r!} $$
tane bileşim serisi vardır. $n = 60 = 2^2 \cdot 3 \cdot 5$ için bu $4!/(2! \, 1! \, 1!) = 12$ verir. @fig:jh-opening bunlardan ikisini gösterir.

## Simetrik ve alterne gruplar

::: example ex:jh-s4 ($S_4$'ün bileşim serileri)
@fig:jh-s4-series şu bileşim serisini gösterir:
$$ S_4 \supseteq A_4 \supseteq V \supseteq \langle (1\ 2)(3\ 4) \rangle \supseteq \{e\} , $$
burada $V = \{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$'dir. $A_4$'ün $S_4$ içindeki indeksi 2'dir, $V$ grubu $A_4$ içinde normaldir (@ex:alt-classes-a4) ve bölüm grubunun mertebesi 3'tür, son iki adımın indeksi 2'dir. $S_4$'ün bileşim çarpanları $\mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2$'dir. @sec:jh-series kısmındaki program, $S_4$'ün tek maksimal normal alt grubunun $A_4$ olduğunu, $A_4$'ün tek maksimal normal alt grubunun da $V$ olduğunu bulur. Yani $S_4$'ün tam üç bileşim serisi vardır, $V$'nin mertebesi 2 olan her alt grubu için bir tane.
:::

::: figure fig:jh-s4-series {fig=a3-jh-s4-series width=0.9}
$S_4$'ün bir bileşim serisi; çarpanlar adımların üzerinde, mertebeler alt grupların altında. Son iki adımın indeksi 2'dir ve her biri kendinden önceki terimde normaldir. $\langle (1\ 2)(3\ 4) \rangle$ alt grubu $S_4$ içinde normal değildir.
:::

$n \geq 5$ için $S_n$'nin normal alt grupları yalnızca $\{e\}$, $A_n$ ve $S_n$'dir (@cor:alt-normal-sn) ve $A_n$ basittir (@thm:alt-an-simple). Bu yüzden $S_n \supseteq A_n \supseteq \{e\}$, $S_n$'nin tek bileşim serisidir ve çarpanları $\mathbb{Z}/2$ ile $A_n$'dir. Bir grup büyük olup yine de kısa bir bileşim serisine sahip olabilir: $S_5$'in mertebesi 120, bileşim uzunluğu 2'dir.

## Dihedral gruplar

Dönmeler $\langle r \rangle$, $D_n$ içinde indeksi 2 olan bir alt grup oluşturur, dolayısıyla normaldir ve $D_n / \langle r \rangle \cong \mathbb{Z}/2$ olur. @prop:jh-normal-factors gereğince $D_n$'nin bileşim çarpanları $\mathbb{Z}/2$ ile $\langle r \rangle \cong \mathbb{Z}/n$'nin çarpanlarıdır. Mertebesi 12 olan $D_6$ için bunlar $\mathbb{Z}/2$, $\mathbb{Z}/2$ ve $\mathbb{Z}/3$'tür.

## Mertebesi asal kuvvet olan gruplar

::: proposition prop:jh-p-group-series (Bir p-grubunun serisi)
$G$, $p$ asal olmak üzere mertebesi $p^n$ olan bir grup olsun. $G$'nin
$$ G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\} $$
biçiminde, $|G_i| = p^{n-i}$ olan normal alt grupları vardır. Özellikle $G$'nin her bileşim çarpanı $\mathbb{Z}/p$'dir.
:::

::: proof
$n$ üzerinden tümevarım kullanırız. $n = 0$ için ispatlanacak bir şey yoktur. $n \geq 1$ olsun. $Z(G)$ merkezinin birden fazla elemanı vardır (@prop:act-p-group-center) ve mertebesi $p$'nin bir kuvvetidir, bu yüzden Cauchy teoremine (@thm:act-cauchy) göre mertebesi $p$ olan bir $z$ elemanı vardır. $N = \langle z \rangle$ alt grubu $G$ içinde normaldir, çünkü $z$ her elemanla değişmelidir. $G/N$ bölüm grubunun mertebesi $p^{n-1}$'dir. Tümevarım hipotezine göre $|Q_i| = p^{n-1-i}$ olan $G/N = Q_0 \supseteq \dots \supseteq Q_{n-1} = \{N\}$ normal alt grupları vardır. Karşılık teoremine göre, $N$'yi içeren ve $G$ içinde normal olan bir $G_i$ alt grubu için $Q_i = G_i/N$ olur ve $|G_i| = p \cdot |Q_i| = p^{n-i}$ bulunur. $G_n = \{e\}$ alın. Her çarpanın mertebesi $p$'dir, yani $\mathbb{Z}/p$'dir ve bu basittir.
:::

::: lean prop:jh-p-group-series
:::

Mertebesi 8 olan $D_4$ için ispat, merkez olan $\langle r^2 \rangle$'den başlar ve @fig:jh-p-group-series içindeki seriyi verebilir. Üç adımın hepsi yalnızca kendinden önceki terimde değil, $D_4$ içinde de normaldir.

::: figure fig:jh-p-group-series {fig=a3-jh-p-group-series width=0.9}
$D_4$'ün normal alt gruplarının $D_4 \supseteq \langle r \rangle \supseteq \langle r^2 \rangle \supseteq \{e\}$ serisi, sekiz elemanının çevresinde iç içe kutular olarak. Her adımın indeksi 2'dir. $\langle r^2 \rangle$ alt grubu $D_4$'ün merkezidir.
:::

## Çarpanlar grubu belirlemez

@fig:jh-factor-bars, farklı grupların bileşim çarpanlarının aynı olabileceğini gösterir. $S_4$ ve $\mathbb{Z}/24$ gruplarının ikisi de $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3$ çarpanlarına sahiptir ve @prop:jh-p-group-series gereğince mertebesi 8 olan her grubun çarpanları $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/2$'dir. Bileşim çarpanları bir grubun parçalarıdır ve parçaların birbirine nasıl oturduğu ek bir bilgidir. Verilen çarpanlara sahip bütün grupları bulmak, @sec:sdp-extensions kısmındaki genişleme problemidir.

::: figure fig:jh-factor-bars {fig=a3-jh-factor-bars width=0.95}
Sekiz grubun bileşim çarpanları, üst üste dizilmiş çubuklar olarak. Bir bloğun yüksekliği çarpanın mertebesinin $\log_2$ değeridir, dolayısıyla bir çubuğun yüksekliği $\log_2 |G|$'dir ve $|G|$ mertebesi en üstte durur. $S_4$ ve $\mathbb{Z}/24$ gruplarının çarpanları aynıdır, $Q_8$, $D_4$ ve $\mathbb{Z}/8$ için de durum aynıdır.
:::

::: check chk:jh-examples
1. $D_5$'in ve $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/3$'ün bileşim çarpanlarını bulun.
2. $\mathbb{Z}/72$'nin kaç bileşim serisi vardır?
3. $A_4 \times \mathbb{Z}/5$'in ve $S_5 \times S_3$'ün bileşim çarpanlarını bulun.
:::
