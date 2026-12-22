---
title: "İlk eşiklerin ötesi"
source: content/D4-probabilistic-method/04-random-graphs/07-gnp-beyond.md
source_hash: "c6c2ba2a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sayılabilir bir köşe kümesi üzerinde rastgele çizge, hemen hemen kesin olarak sabit bir çizgedir. Bu kısım bunu ispatlar, sonra mükemmel eşlemelerin ve Hamilton döngülerinin eşiklerini ifade eder.

## Sayılabilir rastgele çizge

$0 < p < 1$ olsun. $\mathbb{N} = \{0, 1, 2, \dots\}$'nin ikililerini $e_1, e_2, \dots$ olarak listeleyin. Beklenen değeri $p$ olan $n$ bağımsız Bernoulli değişkeninin $\nu_n$ dağılımları tutarlıdır, dolayısıyla @thm:indep-kolmogorov-extension, dağılımları bunlar olan bağımsız $X_1, X_2, \dots$ değişkenlerini verir. $G(\mathbb{N}, p)$ çizgesinde $e_k$, $X_k = 1$ olduğunda ayrıttır.

::: definition def:gnp-rado (Genişleme özelliği ve Rado çizgesi)
Sayılabilir bir $R$ çizgesi şunu sağladığında *genişleme özelliğine* sahiptir. Köşelerden oluşan, ayrık ve sonlu her $U$ ve $W$ kümesi için, $U$'nun her köşesine komşu olan ve $W$'nin hiçbir köşesine komşu olmayan bir $z \notin U \cup W$ köşesi vardır. Genişleme özelliğine sahip sayılabilir bir çizgeye **Rado çizgesi** (Rado graph) denir.
:::

::: lean def:gnp-rado
:::

Tanım boş değildir: @ex:gnp-bit bir Rado çizgesi verir; @prop:gnp-rado da rastgele bir sayılabilir çizgenin 1 olasılıkla bir Rado çizgesi olduğunu gösterir.

::: proposition prop:gnp-rado (Sayılabilir rastgele çizge) {lean="none: needs `G(ℕ, p)` as a measure and a back-and-forth isomorphism; the proof is long"}
$0 < p < 1$ olsun.

1. 1 olasılıkla $G(\mathbb{N}, p)$ genişleme özelliğine sahiptir.
2. Herhangi iki Rado çizgesi izomorftur.

Dolayısıyla $G(\mathbb{N}, p)$, her $p$ için, 1 olasılıkla sabit bir çizgeye [[graph-isomorphism|izomorftur]].
:::

::: proof
1. $a$ ve $b$ köşeli, ayrık ve sonlu $U$ ve $W$ kümelerini sabitleyin. Her $z \notin U \cup W$ için $A_z$, $z$'nin $U$'nun bütün köşelerine komşu olması ve $W$'nin hiçbir köşesine komşu olmaması olayı olsun. O zaman $\mathbb{P}(A_z) = p^a (1 - p)^b > 0$'dır. Farklı $z$'ler için $A_z$ olayları ayrık ikili kümelerine bağlıdır, dolayısıyla karşılıklı bağımsızdır. Olasılıklarının toplamı sonsuzdur, bu yüzden @thm:borel-cantelli-second gereğince 1 olasılıkla bunlardan sonsuz tanesi gerçekleşir, dolayısıyla en az biri gerçekleşir. Sayılabilir çoklukta $(U, W)$ ikilisi vardır ve olasılığı 0 olan olayların sayılabilir birleşiminin olasılığı 0'dır. Demek ki 1 olasılıkla özellik bütün ikililer için aynı anda sağlanır.

2. $G$ ve $H$, köşeleri $g_0, g_1, \dots$ ve $h_0, h_1, \dots$ olan Rado çizgeleri olsun. $G$'nin sonlu köşe kümelerinden $H$'nin sonlu köşe kümeleri üzerine, her biri bir öncekini genişleten $f_k$ birebir örten fonksiyonlarını kurarız. Her $f_k$ için $x$ ile $y$ ancak ve ancak $f_k(x)$ ile $f_k(y)$ $H$'de komşuysa $G$'de komşudur. Boş fonksiyonla başlayın. Çift numaralı bir adımda $g$, $G$'nin $f_k$'nin tanım kümesi dışındaki ilk köşesi olsun. $U$, tanım kümesinin $g$'ye komşu olan köşelerinin görüntüleri, $W$ ötekilerin görüntüleri olsun. $H$'nin genişleme özelliği bir $z \notin U \cup W$ verir, dolayısıyla $z$ görüntünün dışındadır ve $f_{k + 1} = f_k \cup \{(g, z)\}$ komşulukları korur. Tek numaralı bir adımda aynısını ters fonksiyonla $H$'den $G$'ye yapın. Bu, ileri geri yöntemidir. Her $g_i$ tanım kümesine, her $h_i$ görüntüye girer, dolayısıyla fonksiyonların birleşimi bir izomorfizmadır.
:::

Bir Rado çizgesi her sonlu çizgeyi üretilmiş bir alt çizge olarak içerir: köşeleri, her birini genişleme özelliğiyle, teker teker ekleyin (@exr:gnp-rado-universal).

::: example ex:gnp-bit (İkili basamaklar çizgesi)
$0, 1, 2, \dots$ köşelerini alın ve $i < j$ için, $j$'nin $2^i$'nin yerindeki ikili basamağı 1 olduğunda $i$ ile $j$'yi birleştirin. $U$ ve $W$ ayrık sonlu kümeler, $M$ de $U \cup W$'nin her elemanından büyük olsun. Şunu koyun:
$$ z = 2^M + \sum_{u \in U} 2^u . $$
O zaman $z \ge 2^M > M$'dir, dolayısıyla $z \notin U \cup W$'dir ve her $x \in U \cup W$, $z$'den küçüktür. $z$'nin $2^x$'teki basamağı $x \in U$ için 1, $x \in W$ için 0'dır. Demek ki $z$, $U$'nun bütün köşelerine komşudur, $W$'nin hiçbir köşesine komşu değildir ve bu çizge bir Rado çizgesidir. @fig:gnp-rado içinde $U = \{0, 1\}$ ve $W = \{2\}$ kümelerinin tanığı $z = 3$'tür ve bu en küçük tanıktır, çünkü $3$'ün 1, 2 ve 4'ün yerlerindeki basamakları 1, 1 ve 0'dır.
:::

::: figure fig:gnp-rado {fig=d4-gnp-rado width=1}
Genişleme özelliği. (a) Ayrık ve sonlu $U$ ve $W$ kümeleri için, ikisinin de dışındaki bir $z$ köşesi $U$'nun bütün köşelerine komşudur, $W$'nin hiçbir köşesine komşu değildir. (b) 0'dan 7'ye kadar olan köşeler üzerindeki, 12 ayrıtlı ikili basamaklar çizgesi. $U = \{0, 1\}$ ve $W = \{2\}$ için en küçük tanık $z = 3$'tür.
:::

## Mükemmel eşlemeler ve Hamilton döngüleri

Bir [[perfect-matching|mükemmel eşleme]] için hiç yalıtılmış köşe olmaması, bir [[hamiltonian-cycle|Hamilton döngüsü]] için her derecenin en az 2 olması gerekir. Her iki özellik için de son engel bu yerel engeldir.

::: proposition prop:gnp-hamilton (Eşlemeler ve Hamilton döngüleri, ispatsız) {lean="none: a cited result, stated without proof in the book"}
$c$ bir gerçek sabit olsun.

1. $n$ çift sayı ve $p = (\ln n + c)/n$ olsun. O zaman $\mathbb{P}(G(n, p) \text{'nin bir mükemmel eşlemesi var}) \to e^{-e^{-c}}$ olur.
2. $p = (\ln n + \ln \ln n + c)/n$ olsun. O zaman $\mathbb{P}(G(n, p) \text{'nin bir Hamilton döngüsü var}) \to e^{-e^{-c}}$ olur.
:::

Madde 1 Erdős ve Rényi'nindir [@erdosrenyi1966], madde 2 ise Komlós ve Szemerédi'nindir [@komlosszemeredi1983]. İki maddede de limit, en küçük derecenin sırasıyla en az 1 ya da en az 2 olmasının limit olasılığıdır. 2. madde için, derecesi 1 olan köşelerin beklenen sayısı
$$ n (n - 1) p (1 - p)^{n - 2} = (1 + o(1)) \, n \ln n \, e^{-\ln n - \ln \ln n - c} \to e^{-c} , $$
ve yalıtılmış köşelerin beklenen sayısı 0'a yakınsar. Demek ki eşik, bağlantılılığın eşiğinden $\ln \ln n / n$ kadar kayar.

İspatlar Pósa'nın döndürmelerini kullanır [@posa1976]. En uzun bir $P = v_0 v_1 \dots v_k$ yolu alın. $v_k$, $i < k - 1$ olan bir $v_i$'ye komşuysa $v_0 \dots v_i v_k v_{k - 1} \dots v_{i + 1}$, yeni ucu $v_{i + 1}$ olan başka bir en uzun yoldur. Rastgele bir çizgede döndürmeler birçok uç verir ve bir uç ikilisi, bir döngüyü kapatan bir ayrıttır. Tam ispatı D18 Rastgele Çizgeler verir.

::: check chk:gnp-beyond
1. @prop:gnp-rado önermesinin ispatındaki $A_z$ olayları neden karşılıklı bağımsızdır?
2. @ex:gnp-bit içindeki çizgede, $U = \{1\}$ ve $W = \{0, 2\}$ için ispatın $M = 3$ ile verdiği tanığı ve en küçük tanığı bulun.
3. $p = (\ln n + c)/n$'de, bir Hamilton döngüsü bulunması olasılığının limiti nedir?
:::
