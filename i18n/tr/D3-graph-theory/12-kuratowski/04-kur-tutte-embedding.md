---
title: Tutte'nin esnek yay çizimi
source: content/D3-graph-theory/12-kuratowski/04-kur-tutte-embedding.md
source_hash: "867937e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1 ayrıtları çokgensel yaylar olarak çizmişti. Bu kısım, doğru parçalarının yeterli olduğunu ve 3-bağlantılı bir düzlemsel çizgenin, her yüzü dışbükey bir çokgen olan bir çiziminin bile olduğunu gösterir. Yöntem W. T. Tutte'ye aittir [@tutte1963]. Bir yüzün köşelerini dışbükey bir çokgenin üzerine sabitleyin ve ayrıtları esnek yaylar gibi düşünün. O zaman diğer her köşe, komşularının ortalamasında dengeye gelir.

## Dışbükey çizimler

::: definition def:kur-convex-drawing (Dışbükey çizim) {lean="none: needs the faces of straight-line drawings, which Mathlib does not have"}
Her ayrıtın bir doğru parçası olduğu ve her iç yüzün dışbükey bir çokgenin içi olduğu çizime $G$ çizgesinin bir **dışbükey çizim**i (convex drawing) denir. Dış yüz, dışbükey bir çokgenin dışı olmalıdır.
:::

$G$ bağlantılı bir çizge olsun ve $C$, $G$'nin $c_1 c_2 \dots c_k$ döngüsü olsun. $c_1, \dots, c_k$ köşelerini, bu sırayla, dışbükey bir çokgenin $q_1, \dots, q_k$ köşe noktalarına yerleştirin. Hiçbir üç köşe noktası bir doğru üzerinde olmasın. Diğer köşelere iç köşeler diyoruz. Düzlemde, her $v$ köşesi için bir $p_v$ noktası arıyoruz. Bu noktalar $p_{c_i} = q_i$ koşulunu ve şu denklemi sağlamalıdır:
$$ \deg(v)\, p_v = \sum_{w \in N(v)} p_w \qquad \text{şu iç köşelerin her biri için: } v . $$ {#eq:kur-barycentre}
Yani her iç köşe, komşularının ağırlık merkezinde durur. İki koordinat, matrisi aynı olan iki doğrusal denklem sistemi verir.

::: proposition prop:kur-barycentre-solution (Esnek yay denklemlerinin tek bir çözümü vardır) {lean="none: needs the spring equations and the faces of a drawing; the proof is long"}
$G$ bağlantılı olsun. O zaman @eq:kur-barycentre denkleminin tek bir çözümü vardır. $G$ 3-bağlantılı ise her iç köşe çokgenin iç bölgesindedir, sınırının üzerinde değildir.
:::

::: proof
$I$ iç köşelerin kümesi olsun ve $M$, $x$ koordinatları için sistemin $I$ ile indekslenen matrisi olsun. $(v, v)$ elemanı $\deg(v)$'dir. $(v, w)$ elemanı, $vw$ bir ayrıt ise $-1$, değilse $0$'dır. $\mathbf{x} \in \mathbb{R}^I$ için, @eq:gmx-laplacian-form içindeki gibi,
$$ \mathbf{x}^{\mathsf T} M \mathbf{x} = \sum_{vw \in E(G[I])} (x_v - x_w)^2 + \sum_{v \in I} d_C(v)\, x_v^2 , $$
olur. Burada $d_C(v)$, $v$'nin $C$ üzerindeki komşu sayısıdır. Bu ifade 0 ise $\mathbf{x}$, $G[I]$'nin her $D$ bileşeninde sabittir ve $v$'nin $C$ üzerinde bir komşusu varsa $x_v = 0$'dır. $G$ bağlantılı olduğundan her $D$ böyle bir köşe içerir. Böylece $\mathbf{x} = 0$ olur, $M$ matrisi pozitif tanımlı ve tersinirdir ve sistemin tek bir çözümü vardır.

Şimdi $G$ 3-bağlantılı olsun ve $\ell$, düzlemde çokgen üzerindeki maksimumu $\mu$ olan doğrusal bir fonksiyon olsun. Hiçbir üç köşe bir doğru üzerinde olmadığından en çok iki köşe noktasında $\ell = \mu$ olur. Bir iç köşenin $\ell(p_v) \ge \mu$ sağladığını varsayalım ve $\nu \ge \mu$, bütün köşeler üzerinde $\ell(p_v)$'nin en büyük değeri olsun. $D$, $G[I]$'nin $\nu$ değerinde bir köşesi olan bir bileşeni olsun. $\nu$ değerindeki bir köşe komşularının ortalamasıdır, dolayısıyla bütün komşuları da $\nu$ değerindedir. Bu yüzden $D$'nin tamamı ve $D$'nin $C$ üzerindeki bütün komşuları $\nu$ değerindedir. Bu komşular çokgenin köşe noktalarıdır, bu yüzden $\nu = \mu$ olur ve $D$'nin $C$ üzerinde en çok iki komşusu vardır. Bu iki köşe $D$'yi $C$'nin diğer köşelerinden ayırır ve bu, 3-bağlantılılıkla çelişir. Demek ki her iç $v$ ve her $\ell$ için $\ell(p_v) < \mu$ olur. Bu da $p_v$'nin çokgenin iç bölgesinde olduğunu, sınırının üzerinde olmadığını söyler.
:::

Tutte teoreminin geri kalanı, her köşenin çevresindeki komşuların sırası üzerine daha uzun bir akıl yürütme ister. Biz teoremi yalnızca ifade ediyoruz.

::: theorem thm:kur-tutte-embedding (Tutte teoremi) {lean="none: Tutte's embedding theorem is not in Mathlib, and it needs the faces of drawings"}
$G$ 3-bağlantılı bir düzlemsel çizge olsun ve $C$, $G$'nin bir çiziminin bir yüzünün sınırı olsun. $C$'nin köşelerini sıralarına göre dışbükey bir çokgenin üzerine yerleştirin ve @eq:kur-barycentre denklemini çözün. O zaman $vw$ ayrıtları için $p_v p_w$ doğru parçaları, dış yüzü $C$ olan, $G$'nin bir dışbükey çizimini oluşturur.
:::

İspat [@tutte1963] içinde ve [@diestel2017, Bölüm 4] içinde yer alır. Örnek olarak $Q_3$ küpünü alın. Dış kare, merkezi $0$ olan bir karenin $u_1, \dots, u_4$ köşelerinde çizilsin. Her iç $v_i$ köşesinin komşuları $u_i$, $v_{i-1}$ ve $v_{i+1}$'dir. $p_{v_i} = t u_i$ deneyin. O zaman $u_{i-1} + u_{i+1} = 0$ olur ve @eq:kur-barycentre denklemi $3 t u_i = u_i$ biçimini alır, yani $t = 1/3$ bulunur. İç kare, dış karenin $1/3$ ile ölçeklenmiş hâlidir. @fig:kur-tutte-embedding içindeki resimde de böyledir.

::: algorithm alg:kur-tutte-embedding (Tutte çizimi)
Girdi: 3-bağlantılı bir düzlemsel $G$ çizgesi ve $G$'nin bir çiziminin bir yüz döngüsü $c_1 \dots c_k$.

1. $c_1, \dots, c_k$ köşelerini bu sırayla dışbükey bir çokgenin köşe noktalarına yerleştirin
2. her diğer $v$ köşesi için, $p_v$'nin koordinatları için @eq:kur-barycentre denkleminin verdiği iki denklemi yazın
3. iki doğrusal sistemi çözün
4. her $vw$ ayrıtını $p_v$'den $p_w$'ye giden doğru parçası olarak çizin
:::

`examples/D3/planarity` içindeki `Tutte` fonksiyonu, dış köşeleri $k = 0, 1, 2, \dots$ için $(k, k^2)$ noktalarına yerleştirir. Bu noktalar bir parabol üzerinde durur ve bu yüzden dışbükey bir çokgen oluşturur. Fonksiyon sistemi rasyonel sayılar üzerinde kesin olarak çözer:

```go file=examples/D3/planarity/planarity.go region=tutte
idx, free := map[int]int{}, []int{}
for v := 0; v < n; v++ {
    if !fixed[v] {
        idx[v] = len(free)
        free = append(free, v)
    }
}
k := len(free)
// row i: deg(v) x_v - (sum of x_w over free neighbours w) = sum of x_w over fixed neighbours w
a := make([][]*big.Rat, k)
for i, v := range free {
    a[i] = make([]*big.Rat, k+2)
    for j := range a[i] {
        a[i][j] = new(big.Rat)
    }
    a[i][i].SetInt64(int64(g.Degree(v)))
    for _, w := range g.Neighbors(v) {
        if fixed[w] {
            a[i][k].Add(a[i][k], pt[w].X)
            a[i][k+1].Add(a[i][k+1], pt[w].Y)
        } else {
            a[i][idx[w]].Sub(a[i][idx[w]], big.NewRat(1, 1))
        }
    }
}
solve(a)
for i, v := range free {
    pt[v] = Point{a[i][k], a[i][k+1]}
}
```

Testler, kesin aritmetikle, en çok 20 köşeli 200 rastgele üçgenleme için, ayrıca küp ve onikiyüzlü için hiçbir iki ayrıtın kesişmediğini kontrol eder.

::: figure fig:kur-tutte-embedding {fig=d3-kur-tutte-embedding width=0.8}
Tutte çizimleri. (a) Küp: iç kare, dış karenin $1/3$ ile ölçeklenmiş hâlidir. (b) Dış beşgenli onikiyüzlü: iç köşeler merkeze doğru toplanır ama her yüz dışbükeydir.
:::

## Her düzlemsel çizge için düz ayrıtlar

::: theorem thm:kur-fary (Fáry teoremi) {lean="none: Fáry's theorem is not in Mathlib, and it needs straight-line drawings"}
Her düzlemsel çizgenin, her ayrıtın bir doğru parçası olduğu bir çizimi vardır.
:::

::: proof
En çok üç köşeli çizgelerin böyle çizimleri vardır. $G$, $n \ge 4$ köşeli düzlemsel bir çizge olsun. @prop:kur-triangulation-edges gereğince $G$, maksimal düzlemsel bir $T$ çizgesinin kapsayan alt çizgesidir ve $T$ 3-bağlantılıdır. $T$'nin her çizimi bir üçgenlemedir, bu yüzden bir yüzü bir $C$ üçgeniyle sınırlanır. @thm:kur-tutte-embedding, $T$'yi düz ayrıtlarla ve dış üçgeni $C$ olacak şekilde çizer. $T$'nin $G$'de olmayan ayrıtlarını silin.
:::

I. Fáry bunu 1948'de doğrudan bir tümevarımla ispatladı [@fary1948]. Tutte'nin yöntemi daha fazlasını verir: çizim bir doğrusal sistemden gelir ve yüzleri dışbükeydir. Zayıf noktası sayıların büyüklüğüdür. Dış yüzden uzak köşeler, @fig:kur-tutte-embedding içindeki onikiyüzlüde olduğu gibi birbirine çok yaklaşır.

## Her 3-bağlantılı çizge için tek bir çizim

3-bağlantılı bir düzlemsel çizgede yüzler çizime bağlı değildir. 3-bağlantılı bir düzlem çizgesinin bir $C$ döngüsü, ancak ve ancak $C$ üretilmiş bir döngüyse ve $G - V(C)$ bağlantılıysa bir yüzü sınırlar [@diestel2017, Bölüm 4]. Bu koşul çizimden söz etmez ve H. Whitney'in şu teoremini verir.

::: theorem thm:kur-whitney-unique (Whitney'in tek çizim teoremi) {lean="none: needs the faces of plane drawings, which Mathlib does not have"}
3-bağlantılı bir düzlemsel çizgenin bütün çizimlerinde yüzleri aynı döngüler sınırlar.
:::

Yani 3-bağlantılı bir düzlemsel çizgenin tek bir yüz kümesi ve tek bir duali vardır. 2-bağlantılı bir çizgenin birçok yüz kümesi ve duali olabilir: bir 2-ayırımın bir tarafını ters çevirirseniz bazı yüzler değişir. Küpün her çiziminde 6 yüz vardır ve Tutte'nin yöntemi bunlardan herhangi birini dış yüz olarak kullanabilir.

::: check chk:kur-tutte
1. $K_4$'ü, dış yüzü bir üçgen olacak şekilde @alg:kur-tutte-embedding ile çizin. Dördüncü köşe nerededir?
2. @thm:kur-tutte-embedding için dış yüz neden bir çizimin yüzü olmalıdır?
3. $W_5$ tekerleğinde bir merkez, 5 uzunluğunda bir döngüye bağlanır. Yüzlerini hangi döngüler sınırlar?
:::
