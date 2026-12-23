---
title: Akışlarla eşleme
source: content/D12-algorithms/09-network-flows/06-flw-matching.md
source_hash: "ef628789"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Beş işçi beş işe başvuruyor ve her işçi işlerin yalnızca bir kısmını yapabiliyor. Her işe en çok bir işçi olmak üzere, kaç işçi iş bulabilir? D1 bu problemi artırıcı yollarla çözdü (@alg:bipartite-matching). Akışlar problemi yeniden çözer ve en büyük akış en küçük kesim teoremi, Kőnig ve Hall teoremlerini birkaç satırda verir.

## İki parçalı bir çizgenin ağı

$G$, parçaları $U$ ve $W$, ayrıt kümesi $E$ olan iki parçalı bir çizge olsun. Köşeleri $U \cup W$ ile iki yeni köşe $s$ ve $t$ olan bir $N_G$ ağı kurun. Bu ağın yayları şunlardır:

- her $u \in U$ için kapasitesi 1 olan $(s, u)$;
- $u \in U$ ve $w \in W$ olmak üzere her $uw \in E$ ayrıtı için kapasitesi 1 olan $(u, w)$;
- her $w \in W$ için kapasitesi 1 olan $(w, t)$.

@fig:flw-matching içindeki resim, her tarafında beş köşe ve dokuz ayrıt bulunan bir çizgenin ağını gösteriyor.

::: figure fig:flw-matching {fig=d12-flw-matching width=0.9}
Parçaları $\{u_1, \dots, u_5\}$ ve $\{v_1, \dots, v_5\}$ olan ve dokuz ayrıtı bulunan iki parçalı bir çizgenin ağı. Bütün yayların kapasitesi 1'dir. Vurgu renginde gösterilen $u_1 v_2$, $u_2 v_1$, $u_3 v_3$, $u_5 v_4$ ayrıtları en büyük bir eşleme oluşturur ve akışı 1 olan yaylar aynı renktedir. $u_2$ ve $u_4$ köşelerinin tek komşusu $v_1$'dir, bu yüzden hiçbir eşleme ikisini birden örtmez.
:::

::: theorem thm:flw-bipartite-matching (Eşlemeler tam değerli akışlardır) {lean="none: the proof needs integral maximum flows, which this library has not stated yet"}
$G$'nin en büyük bir [[matching|eşlemesinin]] büyüklüğü, $N_G$ içindeki bir en büyük akışın değerine eşittir. $f$ tam değerli bir en büyük akışsa, $f(u, w) = 1$ olan $uw$ ayrıtları en büyük bir eşleme oluşturur. $G$'nin köşe sayısı $n$, ayrıt sayısı $m$ olmak üzere, Ford-Fulkerson yöntemi böyle bir eşlemeyi $O(n(n + m))$ adımda bulur.
:::

::: proof
$M$ bir eşleme olsun. Her $uw \in M$ ayrıtı için $s, u, w, t$ yolu boyunca bir birim gönderin. $M$'nin ayrıtları köşe paylaşmaz, bu yüzden her yaya en çok bir birim düşer ve bu, değeri $|M|$ olan bir akıştır.

Tersine, $f$ tam değerli bir akış olsun, yani her yay 0 ya da 1 taşısın. $u \in U$ köşesi $(s, u)$ yayından en çok 1 alır, bu yüzden 1'i en çok bir $(u, w)$ yayından gönderir. Aynı biçimde $w \in W$ köşesi $(w, t)$ yayından en çok 1 gönderir, bu yüzden 1'i en çok bir $(u, w)$ yayından alır. Böylece $f(u, w) = 1$ olan $uw$ ayrıtları köşe paylaşmaz ve bir $M$ eşlemesi oluşturur. $S = \{s\} \cup U$ olan kesime @lem:flw-cut-flow içindeki eşitliği uygulayın. $T$'den $S$'ye giden yay yoktur ve $S$'den $T$'ye giden yaylar $(u, w)$ yaylarıdır. Dolayısıyla $|f| = f(S, T) = |M|$.

@thm:flw-integrality gereğince tam değerli bir en büyük akış vardır ve yöntem böyle bir akış bulur. Bu akışın eşlemesinin büyüklüğü bir en büyük akışın değerine eşittir ve ispatın ilk kısmından dolayı hiçbir eşleme bundan büyük değildir. Değer en çok $|U| \le n$ olduğu için en çok $n$ artırma yapılır ve her biri $O(n + m)$ adımdır.
:::

::: algorithm alg:flw-bipartite-matching (Bir akışla iki parçalı eşleme)
Girdi: parçaları $U$ ve $W$ olan iki parçalı bir $G$ çizgesi.

1. $N_G$ ağını kurun
2. $N_G$ içinde @alg:flw-edmonds-karp algoritmasıyla tam değerli bir en büyük $f$ akışı bulun
3. $f(u, w) = 1$ olan $uw$ ayrıtlarını döndürün
:::

Go dilindeki `BipartiteMatching` fonksiyonu sol köşeleri $0, \dots, n_l - 1$, sağ köşeleri $n_l, \dots, n_l + n_r - 1$, sonra $s$ ve $t$ olarak numaralandırır. Her ayrıtın yayının indisini saklar ve sonunda yay üzerindeki akışı okur.

```go file=examples/D12/flow/matching.go region=bipartite-matching
s, t := nl+nr, nl+nr+1
g := New(nl + nr + 2)
for u := range nl {
    g.AddArc(s, u, 1)
}
for v := range nr {
    g.AddArc(nl+v, t, 1)
}
idx := make([]int, len(edges))
for k, e := range edges {
    idx[k] = g.AddArc(e[0], nl+e[1], 1) // each edge becomes an arc from left to right
}
EdmondsKarp(g, s, t)
var m [][2]int
for k, e := range edges {
    if g.Arcs[idx[k]].Flow == 1 { // the arcs with flow 1 form the matching
        m = append(m, e)
    }
}
return m
```

`TestBipartiteMatching` testi, her tarafında en çok 6 köşe bulunan rastgele iki parçalı çizgelerde sonucun büyüklüğünü, ayrıt alt kümelerinin tamamını tarayan bir aramayla karşılaştırır.

$N_f$ içindeki bir artırıcı yol, D1 anlamında eşleme için de bir artırıcı yoldur (@def:augmenting-path). Yol $s$'den, $M$'nin hiçbir ayrıtının örtmediği bir $u$ köşesine gider ve $t$'ye, $M$'nin hiçbir ayrıtının örtmediği bir $w$ köşesinden ulaşır. Arada $M$ içinde olmayan ayrıtlar boyunca $U$'dan $W$'ya ileri, $M$'nin ayrıtları boyunca $W$'dan $U$'ya geri gider. Yani D1'in yöntemi, $N_G$ üzerinde uygulanan Ford-Fulkerson yöntemidir.

## Kőnig teoremi ve Hall teoremi

$N_G$'nin bir en küçük kesimi, en küçük bir [[vertex-cover|köşe örtüsü]] verir (@def:vertex-cover). $(u, w)$ yaylarının kapasitesi $|U|$'dan büyük, örneğin $n + 1$ olursa ispat daha temiz olur. Bu, @thm:flw-bipartite-matching ispatındaki hiçbir akışı değiştirmez, çünkü bir $u$ köşesi yine en çok 1 alır ve akışlar aynı kalır.

::: proposition prop:flw-konig (Kőnig teoremi) {lean="none: the proof needs integral maximum flows, which this library has not stated yet"}
İki parçalı bir çizgede en büyük bir eşlemenin büyüklüğü, en küçük bir köşe örtüsünün büyüklüğüne eşittir.
:::

::: proof
Bir $M$ eşlemesinin her ayrıtı, bir $C$ örtüsünde kendi köşesine ihtiyaç duyar, çünkü hiçbir köşe $M$'nin iki ayrıtını örtmez. Bu yüzden $|M| \le |C|$.

$(u, w)$ yaylarına $n + 1$ kapasitesi verin ve $(S, T)$, $N_G$'nin bir en küçük kesimi olsun. $S = \{s\}$ olan kesimin kapasitesi $|U| \le n$'dir, bu yüzden $(S, T)$ kesiminin $(u, w)$ biçiminde bir ileri yayı yoktur. $C = (U \cap T) \cup (W \cap S)$ olsun. Kesimin ileri yayları, $u \in U \cap T$ için $(s, u)$ yayları ve $w \in W \cap S$ için $(w, t)$ yaylarıdır, bu yüzden $c(S, T) = |C|$. $C$ kümesi bir köşe örtüsüdür. $u \notin C$ ve $w \notin C$ olan bir $uw$ ayrıtı için $u \in S$ ve $w \in T$ olurdu ve bu ayrıtın yayı kesimin bir ileri yayı olurdu. @thm:flw-max-flow-min-cut ve @thm:flw-bipartite-matching gereğince en büyük bir eşlemenin büyüklüğü $c(S, T) = |C|$ olur.
:::

Bu, D1'deki teoremdir (@thm:konig); burada en büyük akış en küçük kesim teoreminin bir özel durumu olarak çıktı. @fig:flw-matching içindeki ağda en küçük kesim için $S = \{s, u_2, u_4, v_1\}$ olur ve bu kesim büyüklüğü 4 olan $\{u_1, u_3, u_5, v_1\}$ örtüsünü verir. Bir $X \subseteq U$ kümesi için $N(X)$, $X$ içinde komşusu olan $W$ köşelerinin kümesi olsun. Hall koşulu aynı kesimden çıkar.

::: proposition prop:flw-hall (Hall teoremi)
Parçaları $U$ ve $W$ olan iki parçalı bir çizgenin, ancak ve ancak her $X \subseteq U$ için $|N(X)| \ge |X|$ ise $U$'yu örten bir eşlemesi vardır.
:::

::: proof
$U$'yu örten bir eşleme varsa, bu eşleme $X$'i $N(X)$ içindeki $|X|$ farklı köşeye gönderir. Tersine, $U$'yu örten hiçbir eşleme olmadığını varsayın. O zaman $(u, w)$ yaylarının kapasitesi $n + 1$ olan $N_G$ ağında en büyük akışın değeri $|U|$'nun altındadır. $(S, T)$ bir en küçük kesim olsun, yani $c(S, T) < |U|$, ve $X = U \cap S$ olsun. Kesimin $(u, w)$ biçiminde bir ileri yayı yoktur, bu yüzden $N(X) \subseteq W \cap S$. Böylece
$$|U| > c(S, T) = |U \setminus X| + |W \cap S| \ge |U| - |X| + |N(X)|,$$
ve buradan $|N(X)| < |X|$ olur.
:::

::: lean prop:flw-hall
:::

@fig:flw-matching içindeki çizgede $X = \{u_2, u_4\}$ için $N(X) = \{v_1\}$ olur. Bu yüzden hiçbir eşleme beş sol köşenin hepsini örtmez ve en büyük eşlemenin büyüklüğü 4'tür. @sec:flw-lean kısmı Hall teoremini Mathlib'deki biçimiyle ifade eder.

## Daha hızlı eşleme

@thm:flw-bipartite-matching içindeki sınır, her köşenin bir ayrıtı olduğunda $O(nm)$ adım verir. J. E. Hopcroft ve R. M. Karp, $O(m \sqrt{n})$ adım süren bir algoritma buldu [@hopcroft1973]. Algoritma her turda, köşe paylaşmayan en kısa artırıcı yolların en büyük bir kümesi boyunca artırma yapar ve $O(\sqrt{n})$ tur yeter. Akışların diliyle bu, $N_G$ üzerinde Dinitz algoritmasıdır: bir tur bir evredir ve bir evrenin yolları bir engelleyici akış oluşturur.

::: check chk:flw-matching
1. @fig:flw-matching içindeki çizgede ikinci bir en büyük eşleme verin ve $\{u_1, u_3, u_5, v_1\}$ örtüsünün dokuz ayrıtın hepsini örttüğünü kontrol edin.
2. @prop:flw-konig için verilen ispat, $(u, w)$ yaylarında neden büyük bir kapasiteye ihtiyaç duyar?
3. @fig:flw-matching içindeki çizgeye $u_4 v_5$ ayrıtını ekleyin. Şimdi bir mükemmel eşleme var mı?
:::
