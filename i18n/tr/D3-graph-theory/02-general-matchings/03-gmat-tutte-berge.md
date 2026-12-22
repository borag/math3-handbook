---
title: Tutte-Berge formülü
source: content/D3-graph-theory/02-general-matchings/03-gmat-tutte-berge.md
source_hash: "a7d95bd7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:gmat-deficiency-parity ile verilen sınır kesindir. Tutte teoremini daha büyük bir çizgeye uygulamak $\nu(G)$ için bir formül verir ve formüldeki en küçük değere ulaşan kümeler bir eşlemenin en büyük olduğunu ispatlar.

## Formül

::: theorem thm:gmat-tutte-berge (Tutte-Berge formülü) {lean="none: Mathlib has Tutte's theorem only for perfect matchings; the form with the deficiency is a long proof"}
$n$ köşeli her $G$ çizgesi için,
$$ \nu(G) = \frac{n - \operatorname{def}(G)}{2} = \min_{S \subseteq V(G)} \frac{n + \lvert S \rvert - \operatorname{odd}(G - S)}{2} . $$ {#eq:gmat-tutte-berge}
:::

::: proof
İki sağ taraf $\operatorname{def}(G)$ tanımı gereğince eşittir ve @prop:gmat-deficiency-parity ile $\nu(G) \le (n - \operatorname{def}(G))/2$ elde edilir. Karşıt yön için $d = \operatorname{def}(G)$ olsun. $G'$, $G$'ye $d$ yeni köşe eklenerek elde edilen çizge olsun. Yeni köşelerin her biri, eski ve yeni bütün diğer köşelere komşudur. O zaman $G'$, @thm:gmat-tutte içindeki koşulu sağlar (@exr:gmat-tutte-berge-from-tutte), dolayısıyla bir $M'$ mükemmel eşlemesi vardır. $M'$ içindeki yeni köşelere bağlanan ayrıtlar en çok $d$ tanedir. Diğer ayrıtlar, $G$'nin en az $(n + d)/2 - d = (n - d)/2$ ayrıtlı bir eşlemesini oluşturur.
:::

@eq:gmat-tutte-berge eşitliğine **Tutte-Berge formülü** (Tutte-Berge formula) denir. Bu formül Tutte teoremini içerir: $G$'nin ancak ve ancak $\nu(G) = n/2$, yani $\operatorname{def}(G) = 0$ ise mükemmel eşlemesi vardır. Formül bir sertifika olarak da kullanılır. Formülde eşit değerler veren bir eşleme ve bir $S$ kümesi, birbirlerinin en iyi olduğunu ispatlar.

## Engeller

::: definition def:gmat-barrier (Engel)
$\operatorname{odd}(G - S) - \lvert S \rvert = \operatorname{def}(G)$ koşulunu sağlayan bir $S$ köşe kümesine $G$ çizgesi için bir **engel** (barrier) denir.
:::

::: lean def:gmat-barrier
:::

Bir çizgenin birçok engeli olabilir. $G$'nin mükemmel eşlemesi varsa boş küme bir engeldir. Uzunluğu tek sayı olan bir döngü için de boş küme bir engeldir, çünkü geriye tek sayıda köşesi olan bir bileşen bırakır ve $\nu = (n - 1)/2$ olur. @fig:gmat-barrier üç köşeli bir engeli gösteriyor.

::: figure fig:gmat-barrier {fig=d3-gmat-barrier width=0.75}
İçi boş gösterilen $S = \{s_1, s_2, s_3\}$ kümesi bir engeldir. $G - S$ çizgesinin tek bileşenleri $u_1$, $u_2$, $u_3$, $abc$ ve $def$, çift bileşeni $gh$'dir. Bu yüzden $\operatorname{def}(G) = 5 - 3 = 2$ ve $\nu(G) = (14 - 2)/2 = 6$ olur.
:::

::: corollary cor:gmat-barrier-maximum (Engeller ve en büyük eşlemeler) {lean="none: rests on the Tutte-Berge formula"}
1. $M$, $G$'nin bir eşlemesi ve $S$, $2\lvert M \rvert = n - \operatorname{odd}(G - S) + \lvert S \rvert$ koşulunu sağlayan bir köşe kümesi olsun. O zaman $M$ bir en büyük eşlemedir ve $S$ bir engeldir.
2. $S$ bir engel ve $M$ bir en büyük eşleme olsun. O zaman $M$, $S$'nin her köşesini $G - S$'nin tek bileşenlerinden birinin bir köşesiyle eşler ve $S$'nin farklı köşeleri için farklı bileşenler kullanılır. $G - S$'nin tek sayıda köşesi olan her $K$ bileşeninde, $K$'nin bir köşesiyle eşlenmemiş tam olarak bir köşe vardır. $G - S$'nin her çift bileşeni, kendi içindeki $M$ ayrıtlarıyla örtülür.
:::

::: proof
1\. madde için @prop:gmat-deficiency-parity, her $M'$ eşlemesi için $2\lvert M' \rvert \le n - \operatorname{def}_G(S) = 2\lvert M \rvert$ verir, dolayısıyla $M$ en büyüktür. O zaman @thm:gmat-tutte-berge ile $\operatorname{def}(G) = n - 2\lvert M \rvert = \operatorname{def}_G(S)$ olur.

2\. madde için @prop:gmat-deficiency-parity ispatını izleyin. $k$, $M$'nin farklı bileşenler olacak biçimde tek bileşenlerle eşlediği $S$ köşelerinin sayısı olsun. Tek sayıda köşesi olan diğer her bileşen serbest bir köşe içerir, bu yüzden $M$ en az $\operatorname{odd}(G - S) - k$ köşeyi serbest bırakır. Tam olarak $\operatorname{def}(G) = \operatorname{odd}(G - S) - \lvert S \rvert$ köşeyi serbest bıraktığı için $k = \lvert S \rvert$ olur. O zaman serbest köşeler, $S$ içinde eşi olmayan ve köşe sayısı tek sayı olan her bileşende tam olarak birer tanedir. Yani böyle her bileşende bir köşe ya serbesttir ya da $S$'ye eşlenmiştir ve diğerleri bileşenin içinde eşlenir. $S$'nin tamamı kullanıldığı için çift bileşenlerin köşeleri kendi içlerinde eşlenir.
:::

::: example
@fig:gmat-barrier içinde $\{s_1 u_1, s_2 u_2, s_3 u_3, bc, de, gh\}$ eşlemesinin altı ayrıtı vardır ve $a$ ile $f$ serbest kalır. $S$ ile birlikte sonucun 1. maddesini sağlar, dolayısıyla en büyüktür. 2. maddenin söylediği gibi, $S$ tek sayıda köşesi olan üç farklı bileşene gider, üçgenlerin her biri kendi içinde eşleme dışında bir köşe tutar ve $gh$ kendi içinde eşlenir.
:::

@prop:gmat-hall-from-tutte, Hall teoremini Tutte teoreminden türetmişti. İki parçalı bir çizge için, @sec:gmat-gallai-edmonds içindeki engel de Kőnig teoremini (@thm:konig) verir ve ondan bir köşe örtüsü okunur (@exr:gmat-dulmage-mendelsohn).

::: check chk:gmat-tutte-berge
1. $k \ge 2$ için $K_{1,k}$ yıldızının $\nu$ değerini ve bir engelini bulun.
2. @fig:gmat-barrier içindeki çizgenin, $u_1$'in serbest kaldığı bir en büyük eşlemesini bulun.
3. $S$, $G$'nin bir engeli ve $M$ bir en büyük eşleme olsun. $M$'nin $S$'nin her köşesini örttüğünü gösterin.
:::
