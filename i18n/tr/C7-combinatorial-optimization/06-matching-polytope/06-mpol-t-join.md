---
title: "T-birleşimlerinin çokyüzlüsü"
source: content/C7-combinatorial-optimization/06-matching-polytope/06-mpol-t-join.md
source_hash: "a44bb420"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir döngünün köşeleri bu sırayla $s, a, t, b$'dir. $T = \{s, t\}$ olsun. İki $T$-birleşimi vardır: $a$ üzerinden giden yol ve $b$ üzerinden giden yol. Hangi eşitsizlikleri sağlarlar? İkisi de $s$'den çıkar, ikisi de $t$'ye varır ve ikisi de $s$'yi içeren, $t$'yi içermeyen her kümeden çıkar. Demek ki
$$ x_{sa} + x_{sb} \ge 1, \quad x_{at} + x_{bt} \ge 1, \quad x_{sb} + x_{at} \ge 1, \quad x_{sa} + x_{bt} \ge 1 . $$
Dört küme $\{s\}$, $\{s, a, b\}$, $\{s, a\}$ ve $\{s, b\}$'dir. $x_{sa} = x_{bt} = 1$ ve $x_{at} = x_{sb} = 0$ olan nokta ilk ikisini sağlar, ama onda $s$'den $t$'ye giden yol yoktur. Üçüncü eşitsizlik onu dışlar.

## T'yi tek sayılı parçalara bölen kesimler

$G = (V, E)$ ilmeği olmayan bir çizge ve $T \subseteq V$ olsun. $\lvert U \cap T \rvert$ tek sayıysa $\delta(U)$ kesimine bir *$T$-kesimi* denir. Her $J$ $T$-birleşiminin (@def:wmat-t-join) her $T$-kesiminde bir ayrıtı vardır. Çünkü $(V, J)$'deki dereceleri $U$'nun köşeleri üzerinden toplayın. Toplam tek sayıdır, çünkü derecesi tek sayı olan köşeler tam olarak $T$'nin köşeleridir. $J$'nin $U$'nun içindeki her ayrıtı iki kez sayılır. Demek ki
$$ \lvert J \cap \delta(U) \rvert \equiv \lvert U \cap T \rvert \pmod 2 , $$ {#eq:mpol-join-cut}
ve bu sayı bir tek sayıdır, dolayısıyla en az 1'dir. @fig:mpol-t-join, $J$'nin üç ayrıtını içeren bir kesimi gösteriyor.

::: figure fig:mpol-t-join {fig=c7-mpol-t-join width=0.8}
Bir ızgarada kalın çizilmiş bir $T$-birleşimi. Dolu kareler $T$'nin köşeleridir. Kesikli çizgi, $T$'nin üç köşesini içeren bir $U$ kümesini çevreler.
:::

$T$-birleşimleri için, maliyetler $c \ge 0$ iken bir en ucuzunu soruyoruz. Daha büyük bir ayrıt kümesinin zararı yoktur, bu yüzden $T$-birleşimlerinin karışımlarının üstündeki bütün noktaları betimliyoruz. Şu kümeye **T-birleşimi çokyüzlüsü** (T-join polyhedron) denir:
$$ \operatorname{conv} \{ \chi^J : J \text{ bir } T\text{-birleşimi} \} + \mathbb{R}^E_{\ge 0} . $$ {#eq:mpol-join-polyhedron}
$T$-birleşimlerinin bir $p$ karışımı için $p \le x$ olan bütün $x$'lerden oluşur.

::: theorem thm:mpol-t-join (Edmonds ve Johnson) {lean="none: Mathlib has no T-joins"}
$G = (V, E)$ ilmeği olmayan bir çizge ve $T \subseteq V$ olsun. $T$-birleşimi çokyüzlüsü, şu koşulları sağlayan bütün $x \in \mathbb{R}^E$'lerin kümesidir:
$$ x \ge 0, \qquad x(\delta(U)) \ge 1 \text{, şu kümeler için: } U \subseteq V \text{ ve } \lvert U \cap T \rvert \text{ tek sayı} . $$ {#eq:mpol-join-system}
Demek ki $x$ bu sistemi sağlıyorsa ve $c \ge 0$ ise maliyeti $c(J) \le cx$ olan bir $J$ $T$-birleşimi vardır.
:::

$G$'nin bir bileşeninin köşe kümesi $K$ ise ve $\lvert K \cap T \rvert$ tek sayıysa $T$-birleşimi yoktur. O zaman sistemin de çözümü yoktur, çünkü sistem $0 = x(\delta(K)) \ge 1$'i içerir. $T$ boşsa boş küme bir $T$-birleşimidir ve iki küme de $\mathbb{R}^E_{\ge 0}$'dır.

::: proof
$R(G, T)$, @eq:mpol-join-system çözümlerinin kümesi olsun. @eq:mpol-join-cut gereğince $T$-birleşimi çokyüzlüsünü içerir. Öbür kapsama için $R(G, T)$ boş olmasın. Bu küme, sonlu sayıda noktanın örtüsü ile $\mathbb{R}^E_{\ge 0}$ içindeki bir koninin toplamıdır (@thm:lpsx-minkowski-weyl). Olabildiğince az nokta alın. O zaman bunların her biri bir köşedir: $R(G, T)$'nin başka iki noktasının ortasındaki bir nokta dışarıda bırakılabilirdi, çünkü koni hiçbir doğru içermez. Demek ki her $x$ köşesi için $T$-birleşimlerinin bir $p \le x$ karışımını bulmak yeter. $\lvert V \rvert + \lvert E \rvert$ üzerinden tümevarım kullanırız. $\lvert T \rvert$'nin çift olduğuna dikkat edin, çünkü $x(\delta(V)) = 0$'dır.

*Durum 1: bir $x_e = 0$.* $e$'yi silin ve tümevarım varsayımını kullanın.

*Durum 2: bütün $x_e$'ler pozitif ve her tarafında en az iki köşe olan bir $T$-kesimi için $x(\delta(U)) = 1$.* $V \setminus U$'yu bir $z$ köşesine büzün ve $z$'yi yeni $T_1 = (T \cap U) \cup \{z\}$ kümesine koyun. @thm:mpol-edmonds ispatındaki gibi, $E[U] \cup \delta(U)$ üzerindeki değerler $R(G_1, T_1)$'in bir noktasını oluşturur. Tümevarımla bu nokta, $T_1$-birleşimlerinin bir $\sum_J \lambda_J \chi^J$ karışımının üstündedir. Her $J$'nin $z$'de tek sayıda, dolayısıyla en az bir ayrıtı vardır ve $1 \le \sum_J \lambda_J \lvert J \cap \delta(U) \rvert \le x(\delta(U)) = 1$'dir. Demek ki ağırlığı pozitif olan her $J$'nin $\delta(U)$'da tam olarak bir ayrıtı vardır ve karışımın değeri her $f \in \delta(U)$'da $x_f$'dir. Aynısı öbür tarafta $J'$ kümeleri ve $\mu_{J'}$ ağırlıklarıyla geçerlidir. $J$ ve $J'$, $f \in \delta(U)$ ayrıtını paylaşıyorsa $J \cup J'$, $G$'nin bir $T$-birleşimidir, çünkü her köşedeki derecesi $J$'nin ya da $J'$'nün derecesidir. $\lambda_J \mu_{J'} / x_f$ ağırlıklarıyla bu $T$-birleşimleri, @eq:mpol-glue içindeki gibi, $x$'in altında bir karışım oluşturur.

*Durum 3: ikisi de değil.* O zaman her sıkı $T$-kesimi $T$'nin bir köşesinin yıldızıdır. $x$ bir köşe olduğundan $\lvert E \rvert$ bağımsız sıkı yıldız vardır. $G$'nin $k$ köşeli ve $l$ ayrıtlı bir bileşenine bakın. Bu yıldızların $l$ tanesini içerir, bu yüzden $k - 1 \le l \le k$'dir.

$l = k$ olsun. O zaman $k$ yıldızın hepsi sıkı ve bağımsızdır ve bütün köşeler $T$'dedir. Bir köşenin yalnızca bir $uv$ ayrıtı olsaydı $x_{uv} = 1$ olurdu ve $u$'nun yıldızının başka ayrıtı olmazdı. Bileşen, $l = k - 1$ olan tek bir ayrıt olurdu. Demek ki bütün köşelerin iki ayrıtı vardır ve bileşen bir döngüdür. Uzunluğu çifttir, çünkü $T$'nin çift sayıda köşesini içerir. Ama o zaman denklemleri, @thm:mpol-edmonds ispatındaki gibi, bağımlıdır. Demek ki $l = k$ olanaksızdır.

O hâlde her bileşen bir ağaçtır. $J$, çıkarılınca ağacını, her birinde $T$'nin tek sayıda köşesi bulunan iki parçaya bölen bütün $e$ ayrıtlarının kümesi olsun. Böyle bir parçanın kesimi $\{e\}$'dir, bu yüzden $x_e \ge 1$'dir. Bu, $\chi^J \le x$ verir. Dahası, $J$ bir $T$-birleşimidir. Bir $v$ köşesinde dallar birlikte, belki $v$ dışında, $T$'nin ağaçtaki bütün köşelerini içerir. Bu sayı ancak ve ancak $v \in T$ ise tek sayıdır. Demek ki $T$'nin tek sayıda köşesini içeren dalların sayısı ancak ve ancak $v \in T$ ise tek sayıdır.

Son iddia için, $c \ge 0$ olduğundan $cx \ge cp$'dir ve $cp$, $c(J)$ maliyetlerinin bir ortalamasıdır. Demek ki karışımdaki en az bir $J$'nin maliyeti en çok $cx$'tir.
:::

::: example ex:mpol-join-k4 (Yıldızlardan bir sınır)
$G = K_4$, $T = V$ olsun ve her ayrıtın maliyeti 1 olsun. $x_e = \frac13$ olan nokta çokyüzlüdedir: $T$-kesimleri yalnızca, değeri 1 olan dört yıldızdır. Maliyeti 2'dir. Demek ki en çok iki ayrıtı olan bir $T$-birleşimi vardır ve bir mükemmel eşleme böyledir. Bir alt sınır için dört yıldızın her birine $\frac12$ ağırlığını verin. Her ayrıt iki yıldızdadır, bu yüzden 1 taşır. Her $T$-birleşimi her yıldızla kesişir, bu yüzden en az $4 \cdot \frac12 = 2$ ayrıtı vardır.
:::

Teoremin son cümlesi, Bölüm 12'nin onu kullandığı biçimdir. Orada, gezgin satıcı probleminin bir gevşetmesinden gelen bir $x$ noktasının yarısı sistemi sağlar. Demek ki maliyeti en çok $\frac12 cx$ olan bir $T$-birleşimi vardır ve kimsenin karışımı yazması gerekmez.

::: pitfall pit:mpol-join-hull (İki çokyüzlü)
$T$-birleşimi çokyüzlüsü $T$-birleşimlerinin örtüsü değildir. Daha büyük bütün noktaları da içerir. $c \ge 0$ için minimum aynıdır. Bir $c_e$ negatifse ve çokyüzlü boş değilse $cx$'in onun üzerinde alt sınırı yoktur, ama yine de bir en ucuz $T$-birleşimi vardır. Kısım 5.8, önce negatif maliyetlerin nasıl kaldırılacağını gösterir.
:::

::: check chk:mpol-t-join
1. $s, a, t, b$ döngüsünde $x_{sa} = x_{at} = \frac23$ ve $x_{sb} = x_{bt} = \frac13$ alın. $x$'i $T$-birleşimlerinin bir karışımı olarak yazın.
2. $T = \{s, t\}$ olsun. Teorem $s$'den $t$'ye giden bir en ucuz yol hakkında ne söyler?
3. Bir ağacın her ayrıtında $x_e = 1$ var ve $T$ onun yapraklarının kümesi. $x$ ne zaman çokyüzlüdedir?
4. $T = V$ olsun. Her köşede $x(\delta(v)) = 1$ koşulunu da istersek hangi sistem ortaya çıkar?
:::
