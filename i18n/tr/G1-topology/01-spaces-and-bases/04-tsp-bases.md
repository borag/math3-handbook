---
title: Tabanlar
source: content/G1-topology/01-spaces-and-bases/04-tsp-bases.md
source_hash: "a10b7662"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir topolojide listelenemeyecek kadar çok açık küme olabilir. Bir metrik uzayda her açık küme yuvarların birleşimidir ve topolojiyi tanımlamak için yuvarlar yeterlidir.

::: definition def:tsp-basis (Taban)
$X$ bir küme olsun. $X$ üzerindeki bir topoloji için bir **taban** (basis), $X$'in alt kümelerinden oluşan ve iki özelliği olan bir $\mathcal{B}$ ailesidir.

1. Her $x \in X$ bir $B \in \mathcal{B}$ içinde yer alır.
2. $B_1, B_2 \in \mathcal{B}$ için $x \in B_1 \cap B_2$ ise $x \in B_3 \subseteq B_1 \cap B_2$ koşulunu sağlayan bir $B_3 \in \mathcal{B}$ vardır.

$\mathcal{B}$ ile üretilen topolojinin açık kümeleri, her $x \in U$ için $x \in B \subseteq U$ koşulunu sağlayan bir $B \in \mathcal{B}$ bulunan $U$ kümeleridir.
:::

::: lean def:tsp-basis
:::

Özellik 2, @fig:tsp-basis-criterion içindeki resimdir.

::: figure fig:tsp-basis-criterion {fig=g1-tsp-basis-criterion width=0.5}
İki taban kümesi $B_1$ ve $B_2$ içindeki bir $x$ noktası ve $x$'i içeren, $B_1 \cap B_2$ içinde yer alan üçüncü bir taban kümesi $B_3$.
:::

::: theorem thm:tsp-basis-criterion (Taban ölçütü)
1. $\mathcal{B}$ bir taban olsun. $\mathcal{B}$ ile üretilen topoloji gerçekten bir topolojidir ve açık kümeleri $\mathcal{B}$'nin üyelerinin birleşimleridir.
2. $(X, \mathcal{T})$ bir uzay ve $\mathcal{B} \subseteq \mathcal{T}$ olsun. O zaman $\mathcal{B}$, ancak ve ancak her $U \in \mathcal{T}$ ve her $x \in U$ için $x \in B \subseteq U$ koşulunu sağlayan bir $B \in \mathcal{B}$ varsa $\mathcal{T}$'yi üreten bir tabandır.
:::

::: proof
Madde 1 için: boş küme hiç noktası olmadığından açıktır, $X$ de özellik 1 gereğince açıktır. Açık kümelerin birleşimi açıktır: birleşimin bir noktası kümelerden birinde yer alır ve o noktanın çevresindeki bir taban kümesi o kümenin içinde kalır. $U$ ve $V$ açık olsun ve $x \in U \cap V$ olsun. $x \in B_1 \subseteq U$ ve $x \in B_2 \subseteq V$ koşullarını sağlayan $B_1, B_2 \in \mathcal{B}$ seçin. Özellik 2, $x \in B_3 \subseteq U \cap V$ olan bir $B_3$ verir. Her $B \in \mathcal{B}$ açıktır, çünkü $B$'nin kendisi her noktası için işe yarar. Bu yüzden taban kümelerinin birleşimleri açıktır. Her açık $U$, noktaları çevresinde seçilen taban kümelerinin birleşimidir.

Madde 2 için: $\mathcal{B}$, $\mathcal{T}$'yi üretiyorsa koşul tanımın kendisidir. Tersine, koşulun sağlandığını varsayalım. Koşul, $U = X$ ile özellik 1'i, $U = B_1 \cap B_2$ açık kümesiyle de özellik 2'yi verir. Koşul gereği her $U \in \mathcal{T}$, $\mathcal{B}$ ile üretilen topolojide açıktır. O topolojide açık olan her küme, $\mathcal{B} \subseteq \mathcal{T}$ üyelerinin birleşimidir, bu yüzden $\mathcal{T}$ içinde yer alır.
:::

::: lean thm:tsp-basis-criterion
:::

Bir metrik uzayın yuvarları topolojisinin bir tabanını oluşturur. Rasyonel $1/m$ yarıçaplı yuvarlar da öyledir. Uçları rasyonel olan açık aralıklar $\mathbb{R}$'nin sayılabilir bir tabanını oluşturur. $\{x\}$ kümeleri ayrık topolojinin bir tabanını oluşturur. Sonlu bir uzayda @sec:tsp-closed kısmındaki en küçük açık kümeler $U_x$ bir taban oluşturur, çünkü $x$'i içeren her açık $U$, $U_x$'i içerir.

## Sonlu topolojileri saymak

Sonlu bir küme üzerindeki bir topoloji $U_x$ kümeleriyle belirlenir, çünkü bu kümeler bir taban oluşturur. Bu kümeler iki kurala uyar: $x \in U_x$ ve $y \in U_x$ ise $U_y \subseteq U_x$, çünkü $U_x$, $y$'yi içeren bir açık kümedir. Tersine, bu kurallara uyan kümeler, taban olarak ürettikleri topolojinin en küçük açık kümeleridir. Böylece $0, \dots, n - 1$ noktaları üzerindeki bir topoloji, iki kurala uyan $U_x$ kümelerinin bir seçimidir.

Program bunları her seferinde bir nokta ekleyerek kurar. $0, \dots, k$ noktaları üzerindeki bir topoloji, $U_y$ yerine $U_y \setminus \{k\}$ alınarak $0, \dots, k - 1$ üzerinde bir topolojiye kısıtlanır. Küçük uzay verildiğinde, yeni $k$ noktası iki küme ile belirlenir. $S = U_k \setminus \{k\}$ kümesi $U_y$ kümelerinin birleşimidir, bu yüzden açıktır. $k \in U_y$ olan eski $y$ noktalarının $T$ kümesi kapalıdır, çünkü $y \in T$ ve $y \in U_z$ ise $k \in U_z$ olur. Ayrıca $y \in T$ için $U_k \subseteq U_y$ olur, dolayısıyla $S \subseteq U_y$.

::: algorithm alg:tsp-count ($n$ nokta üzerindeki topolojileri sayma)
1. girdi: $n$; noktası olmayan uzayla başlayın
2. $k = 0, \dots, n - 1$ için, $0, \dots, k - 1$ üzerindeki her uzayı genişlemeleriyle değiştirin:
3. | her açık $S$ kümesi ve her $y \in T$ için $S \subseteq U_y$ koşulunu sağlayan her kapalı $T$ kümesi için:
4. | | $U_k = S \cup \{k\}$ olsun; her $y \in T$ için $k$'yı $U_y$'ye ekleyin
5. $n$ nokta üzerindeki uzayların sayısını döndürün
:::

$n$ nokta üzerindeki her topoloji, ilk noktalarının topolojilerinden bir kez elde edilir. Go fonksiyonu adım 3 ve 4'ü yapar. Uzayları derinlik öncelikli sırayla dolaşıp sayar, bu yüzden hiçbir liste saklamaz:

```go file=examples/G1/finitetop/finitetop.go region=extend
for _, S := range opens {
    for _, T := range closeds {
        ok := true
        for y := 0; y < n && ok; y++ {
            if T>>y&1 == 1 && S&^s.U[y] != 0 {
                ok = false
            }
        }
        if !ok {
            continue
        }
        u := make([]uint32, n+1)
        for y := 0; y < n; y++ {
            u[y] = s.U[y]
            if T>>y&1 == 1 {
                u[y] |= 1 << n
            }
        }
        u[n] = S | 1<<n
        f(Space{N: n + 1, U: u})
    }
}
```

$n = 0, \dots, 7$ için sayılar 1, 1, 4, 29, 355, 6942, 209 527 ve 9 535 241'dir (@fig:tsp-count). Bu sayılar için bilinen kapalı bir formül yoktur.

::: figure fig:tsp-count {fig=g1-tsp-count width=0.8}
$n$ nokta üzerindeki topolojilerin sayısı $T(n)$, 10 tabanında logaritma ölçeğinde. Sayılar bu kısmın Go programından gelir.
:::

## Daha ince topolojiler

::: definition def:tsp-finer (Daha ince topoloji)
$\mathcal{T}$ ve $\mathcal{T}'$, $X$ üzerinde topolojiler olsun. $\mathcal{T} \subseteq \mathcal{T}'$ olduğunda $\mathcal{T}'$'ye $\mathcal{T}$'den **daha ince** (finer), $\mathcal{T}$'ye de $\mathcal{T}'$'den **daha kaba** (coarser) denir. Ayrıca $\mathcal{T} \ne \mathcal{T}'$ ise $\mathcal{T}'$'ye **kesin olarak daha ince** (strictly finer) denir.
:::

::: lean def:tsp-finer
:::

Ayrık topoloji $X$ üzerindeki en ince topolojidir, aşikâr topoloji ise en kabadır.

::: proposition prop:tsp-finer-bases (Tabanlarla karşılaştırma)
$\mathcal{B}$ ve $\mathcal{B}'$, sırasıyla $\mathcal{T}$ ve $\mathcal{T}'$'yi üreten tabanlar olsun. O zaman $\mathcal{T}'$, ancak ve ancak her $B \in \mathcal{B}$ ve her $x \in B$ için $x \in B' \subseteq B$ koşulunu sağlayan bir $B' \in \mathcal{B}'$ varsa $\mathcal{T}$'den daha incedir.
:::

::: proof
$\mathcal{T} \subseteq \mathcal{T}'$ ise her $B \in \mathcal{B}$, $\mathcal{T}'$ içindedir ve @thm:tsp-basis-criterion içindeki madde 2, $B'$'yi verir. Tersine, $U \in \mathcal{T}$ ve $x \in U$ olsun. $x \in B \subseteq U$ olan bir $B \in \mathcal{B}$ seçin, sonra $x \in B' \subseteq B$ olan $B'$'yi seçin. Böylece $U \in \mathcal{T}'$ olur.
:::

$\mathbb{R}^2$'de açık daireler ve açık kareler aynı topolojiyi verir, çünkü bir noktanın çevresindeki her daire o noktanın çevresinde bir kare içerir ve her kare bir daire içerir.

::: example ex:tsp-sorgenfrey (Sorgenfrey doğrusu)
$a < b$ olmak üzere $[a, b)$ yarı açık aralıkları $\mathbb{R}$ üzerinde bir taban oluşturur: bunlardan ikisinin kesişimi boştur ya da yine bu biçimdedir. Bu aralıkların ürettiği topolojiyle birlikte $\mathbb{R}$'ye **Sorgenfrey doğrusu** (Sorgenfrey line) denir ve $\mathbb{R}_{\ell}$ ile gösterilir. Standart topolojiden kesin olarak daha incedir. $x \in (a, b)$ için $[x, b)$ aralığı $x$'i içerir ve $(a, b)$ içinde yer alır, bu yüzden @prop:tsp-finer-bases gereğince $\mathbb{R}_{\ell}$ daha incedir. $[0, 1)$ kümesi $\mathbb{R}_{\ell}$'de açıktır ama $\mathbb{R}$'de açık değildir, çünkü $0$ çevresindeki hiçbir açık aralık onun içinde kalmaz (@fig:tsp-sorgenfrey).
:::

::: figure fig:tsp-sorgenfrey {fig=g1-tsp-sorgenfrey width=0.6}
Üstte: $[x, b)$ yarı açık aralığı $(a, b)$ açık aralığının içinde yer alır. Altta: $x$ çevresindeki her $(a', b')$ açık aralığının $x$'in solunda noktaları vardır ve bu noktalar $[x, x + \varepsilon)$ dışında kalır.
:::

Bir topoloji ne kadar inceyse o kadar çok açık kümesi ve o kadar az yakınsak dizisi vardır. @fig:tsp-comparison içindeki resim, $\mathbb{R}$ üzerindeki altı topolojiyi karşılaştırır. Sonlu tümleyenler topolojisi standart topolojiden daha kabadır, çünkü sonlu kümeler $\mathbb{R}$'de kapalıdır; sayılabilir tümleyenler topolojisinden de daha kabadır. Sayılabilir tümleyenler topolojisi standart topolojiyle karşılaştırılamaz: $(0, 1)$ yalnızca standart topolojide açıktır, $\mathbb{R} \setminus \mathbb{Q}$ ise yalnızca sayılabilir tümleyenler topolojisinde açıktır. Aynı şekilde $\mathbb{R}_{\ell}$ ile de karşılaştırılamaz, çünkü her $[x, x + \varepsilon)$ rasyonel sayılar içerir.

::: figure fig:tsp-comparison {fig=g1-tsp-comparison width=0.6}
$\mathbb{R}$ üzerinde altı topoloji, daha ince olanlar daha yukarıda. Üstteki topoloji alttakinden kesin olarak daha inceyse ve aralarında şemadaki hiçbir topoloji yoksa iki topolojiyi bir çizgi birleştirir.
:::

::: check chk:tsp-bases
1. $b - a < 1$ olan $(a, b)$ açık aralıklarının ailesi, $\mathbb{R}$ üzerindeki standart topolojinin bir tabanı mıdır?
2. $a < b$ olan $[a, b]$ kapalı aralıkları $\mathbb{R}$ üzerinde bir taban oluşturur mu? $a \le b$ olan $[a, b]$ aralıkları oluşturur mu?
3. Her $[a, b)$ kümesinin $\mathbb{R}_{\ell}$'de kapalı olduğunu gösterin.
:::
