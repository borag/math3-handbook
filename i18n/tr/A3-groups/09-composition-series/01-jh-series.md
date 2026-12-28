---
title: Bir grubu parçalara ayırmak
source: content/A3-groups/09-composition-series/01-jh-series.md
source_hash: "dc1134af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir pozitif tam sayı asal sayılara ayrılır ve bir asal sayı daha fazla ayrılmaz. Sonlu bir grup da benzer biçimde parçalara ayrılır. $G = \mathbb{Z}/12$ alın. $\langle 2 \rangle = \{0, 2, 4, 6, 8, 10\}$ alt grubunun indeksi 2'dir ve onun içinde $\langle 4 \rangle = \{0, 4, 8\}$ alt grubunun indeksi yine 2'dir. Bu bir zincir verir:
$$ \mathbb{Z}/12 \supseteq \langle 2 \rangle \supseteq \langle 4 \rangle \supseteq \{0\} $$
Bölüm grupları sırasıyla $(\mathbb{Z}/12)/\langle 2 \rangle \cong \mathbb{Z}/2$, sonra $\langle 2 \rangle / \langle 4 \rangle \cong \mathbb{Z}/2$, sonra $\langle 4 \rangle / \{0\} \cong \mathbb{Z}/3$ olur. Değişmeli bir grubun her alt grubu normaldir, bu yüzden bu bölümlerin her biri bir gruptur. $\mathbb{Z}/12 \supseteq \langle 2 \rangle \supseteq \langle 6 \rangle \supseteq \{0\}$ zinciri $\mathbb{Z}/2$, $\mathbb{Z}/3$, $\mathbb{Z}/2$ bölüm gruplarını, $\mathbb{Z}/12 \supseteq \langle 3 \rangle \supseteq \langle 6 \rangle \supseteq \{0\}$ zinciri ise $\mathbb{Z}/3$, $\mathbb{Z}/2$, $\mathbb{Z}/2$ bölüm gruplarını verir. Parçaların sırası değişir, parçalar aynı kalır. Bu bölüm, bunun her zaman olduğunu ispatlar.

## Alt normal seri

::: definition def:jh-subnormal-series (Alt normal seri)
Bir $G$ grubunun **alt normal seri**si (subnormal series), her $G_{i+1}$ alt grubunun $G_i$ içinde normal olduğu
$$ G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\} $$
alt grup zinciridir. $n$ sayısı serinin uzunluğudur.
:::

::: lean def:jh-subnormal-series
:::

::: definition def:jh-factors (Bir serinin çarpanları)
@def:jh-subnormal-series içindeki alt normal serinin çarpanları, $G_0/G_1, G_1/G_2, \dots, G_{n-1}/G_n$ bölüm gruplarıdır.
:::

::: lean def:jh-factors
:::

Son çarpan $G_{n-1}/\{e\} \cong G_{n-1}$ olur. Tanım $G_i = G_{i+1}$ olmasına izin verir ve o zaman $G_i/G_{i+1}$ çarpanı aşikârdır. Sonlu bir grup için Lagrange teoremi (@thm:cos-lagrange) her $i$ için $|G_i| = |G_i/G_{i+1}| \cdot |G_{i+1}|$ verir, dolayısıyla
$$ |G| = |G_0/G_1| \cdot |G_1/G_2| \cdots |G_{n-1}/G_n| . $$
Bir tam sayı asal çarpanlarının çarpımı olduğu gibi, grubun mertebesi de çarpanların mertebelerinin çarpımıdır.

Her $G_{i+1}$ kendinden önceki terimde normal olmalıdır, bütün $G$ içinde olması gerekmez. $D_4$ içinde
$$ D_4 \supseteq \{e, r^2, s, r^2 s\} \supseteq \{e, s\} \supseteq \{e\} $$
zinciri bir alt normal seridir: her adımın indeksi 2'dir ve indeksi 2 olan bir alt grup normaldir (@prop:hom-index-two). Ama $rsr^{-1} = r^2 s$ olduğundan $\{e, s\}$, $D_4$ içinde normal değildir. “Alt normal” sözcüğünün nedeni budur.

## Bileşim serisi

Bazı seriler uzatılabilir. $\mathbb{Z}/12 \supseteq \langle 4 \rangle \supseteq \{0\}$ zincirinde ilk çarpan $\mathbb{Z}/4$'tür ve $\langle 2 \rangle$ alt grubu $\mathbb{Z}/12$ ile $\langle 4 \rangle$ arasına sığar. Çarpanı basit grup (@def:alt-simple-group) olan bir adıma hiçbir alt grup sığmaz:

::: lemma lem:jh-maximal-simple (Basit çarpanlar)
$N$, $G$'nin $N \neq G$ olan bir normal alt grubu olsun. $G/N$ bölüm grubu, ancak ve ancak $N \subsetneq M \subsetneq G$ sağlayan hiçbir $M$ normal alt grubu $G$'de yoksa basittir.
:::

::: proof
Karşılık teoremine (@thm:hom-correspondence) göre $M \mapsto M/N$, $G$'nin $N$'yi içeren normal alt gruplarından $G/N$'nin normal alt gruplarına birebir örten bir fonksiyondur. $N$ ve $G$ alt grupları $\{N\}$ ve $G/N$'ye gider ve $N \neq G$ olduğundan $G/N \neq \{N\}$ olur. Bu yüzden $G/N$'nin bu ikisinden başka normal alt grubu olmaması, ancak ve ancak $G$'nin $N$ ile $G$ arasında kesin olarak yer alan bir normal alt grubunun olmamasıyla aynıdır.
:::

::: lean lem:jh-maximal-simple
:::

Bu özelliği taşıyan bir $N \neq G$ normal alt grubuna $G$'nin bir maksimal normal alt grubu denir. $\mathbb{Z}/12$ içinde maksimal normal alt gruplar, indeksi asal olan $\langle 2 \rangle$ ve $\langle 3 \rangle$ alt gruplarıdır.

::: definition def:jh-composition-series (Bileşim serisi)
Bir $G$ grubunun **bileşim serisi** (composition series), bütün çarpanları basit grup olan bir alt normal seridir. Bu serinin çarpanları, serinin **bileşim çarpanı**larıdır (composition factors).
:::

::: lean def:jh-composition-series
:::

Basit bir grup aşikâr değildir, bu yüzden bir bileşim serisinin terimleri kesin olarak küçülür. @lem:jh-maximal-simple gereğince her $G_{i+1}$, $G_i$'nin bir maksimal normal alt grubudur ve iki terimin arasına hiçbir alt grup konamaz. Bu kısmın başındaki $\mathbb{Z}/12$ zincirlerinin üçü de, çarpanları asal mertebeli olan bileşim serileridir. $\mathbb{Z}/12 \supseteq \langle 4 \rangle \supseteq \{0\}$ zinciri değildir. Basit bir $G$ grubunun uzunluğu 1 olan $G \supseteq \{e\}$ bileşim serisi vardır ve aşikâr grubun uzunluğu 0 olan $\{e\}$ bileşim serisi vardır.

Devirli bir grupta alt gruplar, mertebe $n$'nin her $d$ böleni için bir tane olan $\langle g^{n/d} \rangle$ alt gruplarıdır (@thm:cos-cyclic-subgroups) ve hepsi normaldir. Dolayısıyla $\mathbb{Z}/n$'nin bir bileşim serisi, @fig:jh-z12-paths içindeki gibi, alt grup kafesinde her adımda asal bir indeksle inen bir yoldur.

::: figure fig:jh-z12-paths {fig=a3-jh-z12-paths width=0.95}
$\mathbb{Z}/12$'nin alt grup kafesi, @fig:cos-lattice-z12 içindeki gibi, üç kez çizilmiştir. Her panel, $\mathbb{Z}/12$'den $\{0\}$'a her adımda asal bir indeksle inen bir yolu çarpanlarıyla birlikte renklendirir. Bu üç yol, $\mathbb{Z}/12$'nin üç bileşim serisidir.
:::

::: proposition prop:jh-existence (Bileşim serileri vardır)
Her sonlu grubun bir bileşim serisi vardır.
:::

::: proof
$|G|$ üzerinden tümevarım kullanırız. $|G| = 1$ ise $G = \{e\}$, uzunluğu 0 olan bir bileşim serisidir. $|G| > 1$ olsun. $G$'nin $N \neq G$ olan normal alt grupları sonlu bir küme oluşturur ve $\{e\}$ bu kümede olduğundan küme boş değildir. Mertebesi en büyük olan böyle bir $N$ seçin. $N \subsetneq M \subsetneq G$ olan bir $M$ normal alt grubunun mertebesi $N$'ninkinden büyük olurdu, dolayısıyla böyle bir alt grup yoktur ve @lem:jh-maximal-simple gereğince $G/N$ basittir. $|N| < |G|$ olduğundan tümevarım hipotezi bir $N = N_0 \supseteq \dots \supseteq N_k = \{e\}$ bileşim serisi verir. O zaman $G \supseteq N_0 \supseteq \dots \supseteq N_k$, $G$'nin bir bileşim serisidir.
:::

$\mathbb{Z}$ grubu sonsuzdur ve bir bileşim serisi yoktur (@prop:jh-z-no-series).

## Bilgisayarla bir bileşim serisi bulmak

@prop:jh-existence ispatı bir algoritmadır. Tablosuyla verilen bir grup için program alt grupları @alg:cos-all-subgroups ile bulur, normal olanları tutar ve her seferinde bir adım aşağı iner.

::: algorithm alg:jh-maximal-normal (Maksimal normal alt gruplar)
Girdi: sonlu bir $G$ grubunun tablosu, alt gruplarının listesi ve bir $K$ alt grubu. Çıktı: $K$'nin maksimal normal alt grupları.

1. $G$'nin $N \subseteq K$, $N \neq K$ ve her $x \in K$ ile $y \in N$ için $x y x^{-1} \in N$ koşullarını sağlayan $N$ alt gruplarını tutun.
2. Tutulan alt gruplardan, tutulan daha büyük bir alt grubun içinde yer almayanları döndürün.
:::

$G$'nin bir bileşim serisi için $K = G$ alın ve $K = \{e\}$ olana kadar $K$'yi maksimal normal alt gruplarından biriyle değiştirin. `series` paketinde bir alt grup, sıralı bir eleman listesidir ve `contains` yardımcı fonksiyonu içermeyi test eder.

```go file=examples/A3/series/series.go region=maximal
var normal [][]int
for _, n := range subs {
    if len(n) < len(k) && NormalIn(t, k, n) {
        normal = append(normal, n)
    }
}
var maximal [][]int
for _, n := range normal {
    top := true
    for _, m := range normal {
        if len(m) > len(n) && contains(m, n) {
            top = false
            break
        }
    }
    if top {
        maximal = append(maximal, n)
    }
}
```

`examples/A3/series/` içindeki testler programı $\mathbb{Z}/12$, $\mathbb{Z}/60$, $\mathbb{Z}/24$, $S_4$, $D_6$, $Q_8$ ve $A_5$ üzerinde çalıştırır. Ayrıca bütün bileşim serilerini listeler: $\mathbb{Z}/12$ için 3, $\mathbb{Z}/60$ için 12, $S_4$ için 3, $D_6$ için 4 ve $A_5$ için 1. Her grupta bütün serilerin çarpan mertebeleri aynıdır. Bir sonraki kısım bunun her sonlu grupta geçerli olduğunu ispatlar.

::: check chk:jh-series
1. $\mathbb{Z}/30$ için bir bileşim serisi ve çarpanlarını yazın.
2. $D_4 \supseteq \langle r \rangle \supseteq \{e\}$ bir bileşim serisi midir? Değilse içine bir alt grup daha koyun.
3. $S_3$'ün bütün bileşim serilerini bulun.
:::
