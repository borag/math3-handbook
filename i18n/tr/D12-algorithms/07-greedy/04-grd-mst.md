---
title: Yeniden en küçük kapsayan ağaçlar
source: content/D12-algorithms/07-greedy/04-grd-mst.md
source_hash: "06d0303d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kesim ve döngü için iki özellik

D1, $n$ köşeli ve $m$ ayrıtlı bağlantılı ve ağırlıklı bir $G = (V, E)$ çizgesinin [[minimum-spanning-tree|en küçük kapsayan ağacını]] iki açgözlü yolla buldu. Kruskal algoritması (@alg:kruskal) ayrıtları en hafiften başlayarak alır ve hiçbir döngü kapatmayan her ayrıtı tutar. Prim algoritması (@alg:prim) bir köşeden tek bir ağaç büyütür ve ağaçtan çıkan en hafif ayrıtı ekler. İkisi de kesim özelliğine (@thm:cut-property) dayanır. Bir en küçük kapsayan ağaçta bulunan ve bir $S$ kümesinin kesimindeki hiçbir ayrıtı içermeyen bir ayrıt kümesi alın. O zaman kesimdeki en hafif ayrıtlardan biri bu kümeye eklenebilir. D1'deki kesim özelliğinin ispatı bir değiştirme argümanıdır. İkinci bir özellik onun ayna görüntüsüdür. Hangi ayrıtlara hiçbir zaman gerek olmadığını söyler.

::: proposition prop:grd-cycle-property (Döngü özelliği) {lean="none: this library has no minimum spanning trees yet"}
$C$, $G$'nin bir döngüsü olsun ve $e$, $C$'nin diğer her ayrıtından daha ağır olan bir ayrıtı olsun. O zaman hiçbir en küçük kapsayan ağaç $e$'yi içermez.
:::

::: proof
$T$, $e = uv$ ayrıtını içeren bir kapsayan ağaç olsun. $e$'yi $T$'den çıkarmak, köşe kümeleri $S \ni u$ ve $V \setminus S \ni v$ olan iki ağaç bırakır. $C - e$ yolu $u$'dan $v$'ye gider, bu yüzden $S$'nin kesiminde bir $e'$ ayrıtı vardır. O zaman $T - e + e'$ bağlantılıdır ve $n - 1$ ayrıta sahiptir, yani bir kapsayan ağaçtır. Ağırlığı $w(T) - w(e) + w(e') < w(T)$'dir. Demek ki $T$ bir en küçük kapsayan ağaç değildir.
:::

Döngü özelliği, Kruskal'ınkinin tersi olan üçüncü bir açgözlü algoritma verir: ayrıtları en ağırdan başlayarak alın ve çizgeyi bağlantısız yapmayan her ayrıtı çıkarın. Ağırlıklar birbirinden farklı olduğunda, iki özellik ağacın tek olduğunu da gösterir.

::: proposition prop:grd-mst-unique (Farklı ağırlıklar tek bir ağaç verir) {lean="none: this library has no minimum spanning trees yet"}
$G$'nin ayrıtlarının ağırlıkları ikişer ikişer farklıysa, $G$'nin tek bir en küçük kapsayan ağacı vardır.
:::

::: proof
$T$ ve $T'$ iki farklı en küçük kapsayan ağaç olsun ve $e$, birinde bulunup ikisinde birden bulunmayan en hafif ayrıt olsun. Diyelim ki $e \in T \setminus T'$. O zaman $T' + e$, $e$'den geçen bir $C$ döngüsü içerir. $C$ döngüsü $T$'nin içinde değildir, bu yüzden $e' \notin T$ olan bir $e'$ ayrıtı vardır ve $e' \in T' \setminus T$'dir. $e$'nin seçimi ve ağırlıkların farklı olması nedeniyle $w(e') > w(e)$ olur. Böylece $T' + e - e'$, $T'$'den daha hafif bir kapsayan ağaçtır ve bu bir çelişkidir.
:::

Eşit ağırlıklar, problemi değiştirmeden farklı yapılabilir: iki ayrıtı ağırlığa göre, ağırlıklar eşitse indise göre karşılaştırın. Bu sıraya göre en küçük olan bir ağaç, ağırlıklara göre de en küçüktür. Go dilindeki `lighter` fonksiyonu bunu yapar.

## Borůvka algoritması

En küçük kapsayan ağaçlar için en eski algoritma 1926'dandır [@boruvka1926]. O. Borůvka onu Moravya'daki bir elektrik şebekesi için tasarladı. Evreler hâlinde çalışır. Her evrede, şimdiye kadar kurulan ormanın her bileşeni dışarı giden en hafif ayrıtını seçer ve bu ayrıtların hepsi bir anda eklenir.

::: algorithm alg:grd-boruvka (Borůvka algoritması)
Girdi: $1, \dots, n$ köşeleri üzerinde, ağırlıkları farklı bağlantılı bir çizge.

1. $F = \emptyset$ olsun; böylece her köşe $(V, F)$'nin bir bileşeni olur
2. $(V, F)$ birden fazla bileşene sahip olduğu sürece:
3. $\quad$ her $K$ bileşeni için, bir ucu $K$'de ve bir ucu $K$'nin dışında olan en hafif ayrıt $e_K$ olsun
4. $\quad$ bütün $e_K$ ayrıtlarını $F$'ye ekleyin
5. $F$'yi döndürün
:::

Go dilindeki `Boruvka` fonksiyonu, bileşenleri Bölüm 5'teki birleştir-bul yapısında tutar. Ayrıtlar üzerinden tek bir geçiş, her kökün dışarı giden en hafif ayrıtını bulur. Sonra bir `Union` çağrısı (@alg:dsu-union) her ayrıtı ekler ve iki bileşenin birden seçtiği bir ayrıtı atlar.

```go file=examples/D12/greedy/boruvka.go region=boruvka
for {
    best := make([]int, n) // the lightest edge that leaves each component, or -1
    for i := range best {
        best[i] = -1
    }
    for i, ed := range e {
        r, s := f.Find(ed.U), f.Find(ed.V)
        if r == s {
            continue
        }
        for _, c := range []int{r, s} {
            if best[c] < 0 || lighter(e, i, best[c]) {
                best[c] = i
            }
        }
    }
    added := false
    for c := range n {
        if i := best[c]; i >= 0 && f.Union(e[i].U, e[i].V) { // skip an edge chosen twice
            tree = append(tree, e[i])
            total += e[i].W
            added = true
        }
    }
    if !added {
        break
    }
    phases++
}
```

::: theorem thm:grd-boruvka (Borůvka algoritması) {lean="none: the proof needs minimum spanning trees and the cut property, which this library has not stated yet"}
Ağırlıkları farklı bağlantılı bir çizge için @alg:grd-boruvka algoritması en küçük kapsayan ağacı döndürür. Her evre bileşen sayısını yarısına ya da daha azına indirir, bu yüzden en çok $\lfloor \log_2 n \rfloor$ evre vardır ve algoritma $O(m \log n)$ adımda çalışır.
:::

::: proof
$T$, @prop:grd-mst-unique gereğince tek olan en küçük kapsayan ağaç olsun. Bir evrede $e_K$ ayrıtı, $K$'nin kesimindeki en hafif ayrıttır. Evrenin başında $F \subseteq T$ olduğunu varsayın. @thm:cut-property teoremini $F$ kümesi ve kesiminde $F$'nin hiçbir ayrıtı bulunmayan $K$ kümesi ile uygulayın. Bu, $F \cup \{e_K\}$ kümesini içeren bir en küçük kapsayan ağaç verir ve bu ağaç $T$'dir. Yani evrede eklenen her ayrıt $T$'nin içindedir. Tümevarımla her zaman $F \subseteq T$'dir. Özellikle bir evrenin ayrıtları birlikte hiçbir döngü kapatmaz ve sonunda $F$, $T$'nin içinde bir kapsayan ağaçtır, dolayısıyla $F = T$'dir.

Bir evrede her bileşen başka bir bileşene bir ayrıt ekler. Bu yüzden yeni ormanın her bileşeni en az iki eski bileşeni birleştirir ve bileşen sayısı $k$, en çok $k / 2$ olur. $j$ evreden sonra en çok $n / 2^j$ bileşen kalır. Son evre en az 2 bileşenle başlar, bu yüzden evre sayısı $p$ için $2 \le n / 2^{p-1}$ sağlanır ve $p \le \log_2 n$'dir. Bir evre her ayrıtı bir kez okur ve $O(m)$ kez `Find` ve `Union` çağırır. Yol sıkıştırma ve büyüklüğe göre birleştirme ile bunlar $O(m \, \alpha(n))$ adım sürer (@thm:dsu-alpha). Bu, $O(m \, \alpha(n) \log n)$ adım verir. Her evreden sonra köşeleri bileşenlerine göre yeniden etiketler ve düz bir dizi kullanırsak, bir evre $O(n + m)$ adım sürer. Bağlantılı bir çizge için $n \le m + 1$'dir ve sınır $O(m \log n)$'dir.
:::

@fig:grd-boruvka içindeki resim, on iki köşe üzerinde bir çalıştırmayı gösterir. İlk evre sekiz ayrıt ekler ve dört bileşen bırakır. İkinci evre iki ayrıt, üçüncü evre bir ayrıt ekler.

::: figure fig:grd-boruvka {fig=d12-grd-boruvka width=0.95}
On iki köşe ve ağırlıkları 1'den 23'e kadar olan 23 ayrıt üzerinde Borůvka algoritması. 1. evre $1, 2, 3, 4, 5, 6, 7, 13$ ayrıtlarını ekler ve dört bileşen bırakır. 2. evre 9 ve 10 ayrıtlarını, 3. evre 12 ayrıtını ekler. Kesik ayrıtlar ağaçta değildir.
:::

Algoritmanın iki güçlü yanı vardır. Bileşenler ayrıtlarını bağımsız seçer, bu yüzden paralel bir bilgisayar bir evreyi hızlı çalıştırabilir. Ayrıca bir evre çizgeyi küçültür, bu da Borůvka evrelerini bilinen en hızlı algoritmaların bir parçası yapar. Karger, Klein ve Tarjan'ın rastgele algoritması beklenen $O(m)$ sürede çalışır ve Borůvka evrelerini ayrıtların rastgele örneklemleriyle dönüşümlü uygular [@karger1995].

::: check chk:grd-mst
1. Ağırlıkları $1, 3, 2, 4$ olan $ab, bc, ca, cd$ ayrıtlarına sahip bir çizgede, @prop:grd-cycle-property gereğince hangi ayrıt hiçbir en küçük kapsayan ağaçta yer almaz?
2. @alg:grd-boruvka algoritmasını, ayrıt ağırlıkları $2, 1, 4, 3$ olan $1, 2, 3, 4, 5$ yolu üzerinde çalıştırın. Kaç evre sürer?
3. Eşit ağırlıklara sahip ve iki en küçük kapsayan ağacı olan bir çizge verin.
:::
