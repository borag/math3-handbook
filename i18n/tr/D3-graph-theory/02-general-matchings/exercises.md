---
title: Alıştırmalar
source: content/D3-graph-theory/02-general-matchings/exercises.md
source_hash: "a0dec2ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:gmat-tutte-small {level=1 compute=true}
Aşağıdaki çizgelerin her biri için $\nu$ değerini, eksikliği ve bir engeli bulun. Cevaplarınızı `examples/D3/blossom` içindeki `Max`, `GallaiEdmonds` ve `Odd` ile kontrol edin.

1. $K_{1,4}$ yıldızı.
2. 7 köşeli $P_7$ yolu.
3. Tek bir ayrıtla birleştirilmiş iki üçgen.
4. @fig:gmat-opening içindeki çizge.
5. $K_{2,5}$ tam iki parçalı çizgesi.
:::

::: exercise exr:gmat-find-barrier {level=1}
$T$ ağacı, $a\,b\,c\,d\,e$ yoludur. $b$ köşesine fazladan bir $f$ yaprağı, $d$ köşesine fazladan bir $g$ yaprağı bağlıdır. $\nu(T)$ değerini ve $T$ için bir engel bulun. Sonra @fig:gmat-gallai-edmonds içindeki çizge için $\emptyset$, $\{a_1\}$ ve $\{a_1, a_2\}$ kümelerinin hepsinin engel olduğunu gösterin.
:::

::: exercise exr:gmat-ge-path-star {level=1}
$n$'nin çift sayı ve tek sayı olduğu durumlarda $P_n$ yolunun, ayrıca $k \ge 2$ için $K_{1,k}$ yıldızının $D$, $A$ ve $C$ kümelerini bulun.
:::

::: exercise exr:gmat-tree-unique {level=2}
Bir ağacın en çok bir mükemmel eşlemesi olduğunu ispatlayın.
:::

::: exercise exr:gmat-petersen-minus {level=2}
$P$, Petersen çizgesi olsun. Her $v$ köşesi için $P - v$ çizgesinin 4 ayrıtlı bir eşlemesi olduğunu ispatlayın. Ayrıca herhangi iki $u$ ve $v$ köşesi için $P - u - v$ çizgesinin bir mükemmel eşlemesi olduğunu ispatlayın.
:::

::: exercise exr:gmat-edge-through {level=2}
$G$, köprüsüz ve 3-düzenli bir çizge olsun ve $xy$, $G$'nin bir ayrıtı olsun. $G$'nin, $xy$ ayrıtını içeren bir mükemmel eşlemesi olduğunu ispatlayın. @thm:gmat-tutte teoremini $G - x - y$ çizgesine uygulayın ve @cor:gmat-petersen-again ispatını izleyin.
:::

::: exercise exr:gmat-blossom-run {level=2}
@alg:gmat-blossom algoritmasını, köşeleri $1, \dots, 9$ ve ayrıtları $12$, $23$, $34$, $37$, $45$, $56$, $67$, $48$ ve $89$ olan çizge üzerinde elle çalıştırın. $\{45, 67, 89\}$ eşlemesinden başlayın. Kuyruğu ilk giren ilk çıkar biçiminde tutun ve her köşe komşularını artan sırayla tarasın. Her yeni tek köşeyi, her daraltmayı ve her artırmayı kaydedin. En sonda $A$ engelini verin ve @eq:gmat-tutte-berge eşitliğini onunla kontrol edin.
:::

::: exercise exr:gmat-cube-gallai {level=2}
$Q_3$ küpü ve Petersen çizgesi için $\alpha$, $\beta$, $\nu$ ve $\beta'$ değerlerini bulun ve @thm:gmat-gallai-identities teoremini kontrol edin.
:::

::: exercise exr:gmat-factor-critical-condition {level=2}
Bir $G$ çizgesinin ancak ve ancak köşelerin boş olmayan her $S$ kümesi için $\operatorname{odd}(G - S) \le \lvert S \rvert - 1$ ise faktör-kritik olduğunu ispatlayın.
:::

::: exercise exr:gmat-tutte-berge-from-tutte {level=3}
@thm:gmat-tutte-berge teoreminin ispatını tamamlayın. $d = \operatorname{def}(G)$ olsun ve $G'$, $G$'ye her biri diğer bütün köşelere komşu olan $d$ yeni köşe eklenerek elde edilen çizge olsun. $G'$ çizgesinin @thm:gmat-tutte koşulunu sağladığını ispatlayın.
:::

::: exercise exr:gmat-factor-critical-ears {level=3}
$H$ faktör-kritik olsun ve $P$, $H$'nin tek sayıda ayrıtı olan bir kulağı ya da kapalı kulağı olsun. $H \cup P$ çizgesinin faktör-kritik olduğunu ispatlayın. Bu, @thm:gmat-factor-critical-ears teoreminin ispatını tamamlar.
:::

::: exercise exr:gmat-stability {level=3}
@lem:gmat-stability lemmasını ispatlayın. $D(G - a) \subseteq D(G)$ için bir $v \in D(G - a)$ köşesi, $G - a$'nın $v$'yi dışarıda bırakan bir $M'$ en büyük eşlemesi, $a$'ya komşu bir $b \in D(G)$ köşesi ve $G$'nin $b$'yi dışarıda bırakan bir $N$ en büyük eşlemesi alın. $M' \mathbin{\triangle} N$ kümesinin $b$'yi içeren bileşenini inceleyin.
:::

::: exercise exr:gmat-dulmage-mendelsohn {level=3}
$G$, parçaları $X$ ve $Y$, Gallai-Edmonds kümeleri $D$, $A$ ve $C$ olan iki parçalı bir çizge olsun.

1. $D$ kümesinin bir bağımsız küme olduğunu ispatlayın.
2. $A \cup (C \cap X)$ kümesinin $\nu(G)$ köşeli bir köşe örtüsü olduğunu ispatlayın. Buradan Kőnig teoremini (@thm:konig) çıkarın.
:::

::: exercise exr:gmat-nested-blossoms {level=3}
@alg:gmat-blossom algoritmasının tek bir köşeye daralttığı köşelerin, çiçek başka çiçekler içerse bile, $G$'nin faktör-kritik bir alt çizgesini ürettiğini ispatlayın [@edmonds1965]. @thm:gmat-gallai-edmonds teoreminin 1. maddesiyle karşılaştırın.
:::

::: exercise exr:gmat-tutte-matrix {level=4}
$G$'nin köşeleri $1, \dots, n$ olsun. $G$'nin Tutte matrisi $T$'de, $i < j$ olan her $ij$ ayrıtı için $T_{ij} = x_{ij}$ ve $T_{ji} = -x_{ij}$ olur; burada her ayrıt için yeni bir $x_{ij}$ değişkeni alınır. Öteki elemanlar için $T_{ij} = 0$ olur. $\det T$ ifadesinin ancak ve ancak $G$'nin bir mükemmel eşlemesi varsa sıfır polinomu olmadığını ispatlayın [@tutte1947]. Uzunluğu tek sayı olan bir devri bulunan her permütasyonu, uzunluğu tek sayı olan bir devrini ters yönde dolaşan permütasyonla eşleyin.
:::

::: exercise exr:gmat-anderson {level=4}
Anderson'ın yaptığı gibi [@anderson1971], @thm:gmat-tutte teoremini Hall teoreminden ispatlayın. $G$, Tutte koşulunu sağlasın ve $S$, $\operatorname{odd}(G - S) = \lvert S \rvert$ olan en büyük küme olsun. $G - S$ çizgesinin çift sayıda köşesi olan bileşeni olmadığını, tek sayıda köşesi olan her bileşenin faktör-kritik olduğunu ve Hall koşulunun $S$ ile tek bileşenler arasında sağlandığını ispatlayın.
:::

::: exercise exr:gmat-blocks {level=4}
Bir çizgenin ancak ve ancak bağlantılıysa ve bloklarının her biri faktör-kritikse faktör-kritik olduğunu ispatlayın [@lovasz1986].
:::
