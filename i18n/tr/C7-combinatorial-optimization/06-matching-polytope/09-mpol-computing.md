---
title: "Hesaplama"
source: content/C7-combinatorial-optimization/06-matching-polytope/09-mpol-computing.md
source_hash: "ad9a296f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:mpol-opening içindeki oyuncuları bir döngüden geçirin. İlk programda yalnızca $x \ge 0$ ve denklemler vardır. Altı yarımla 3 avro cevabını verir. Tek pariteli kesim araması, üçgenler arasındaki kesimi 0 değeriyle döndürür. Onun eşitsizliğini ekleyin ve yeniden çözün: 12 avro olur ve bütün değerler tam sayıdır. Döngüye, sistemdeki on eşitsizlikten biri yetti.

## Döngü

Döngü, araması @alg:mpol-odd-cut olan @alg:pldy-cutting-loop algoritmasıdır. Son noktanın programın bir *köşesi* olması gerekir. O zaman bu nokta $\operatorname{PM}(G)$'nin de bir köşesidir, çünkü $\operatorname{PM}(G)$'dedir ve politop, programın kümesinin bir parçasıdır. Demek ki o bir mükemmel eşlemedir. Simpleks yöntemi böyle köşeler verir.

```go file=examples/C7/matchpoly/loop.go region=loop
c := polyhedra.Vec(cost...)
minus := make([]*big.Rat, len(c)) // the simplex method maximizes −cx
for i := range c {
    minus[i] = new(big.Rat).Neg(c[i])
}
var rows []polyhedra.Row
for v := range g.N {
    rows = append(rows, g.Star(v)...)
}
t := polyhedra.New(minus, rows) // no entry of −c is positive, so the dual method can start
for {
    if err = t.Dual(); err != nil {
        return rounds, t.Pivots, err
    }
    x := t.X()
    cuts := Violated(g, x)
    rounds = append(rounds, Round{x, polyhedra.Dot(c, x), len(cuts)})
    if len(cuts) == 0 {
        return rounds, t.Pivots, nil
    }
    for _, r := range cuts {
        t.Add(r)
    }
}
```

`t` değişkeni simpleks yönteminin tablosudur. $c \ge 0$ maliyetleri için dual yöntem hemen başlayabilir. Her turdan sonra eski tablodan devam eder, çünkü yeni bir eşitsizlik dual çözümün olurluluğunu değil, yalnızca $x$'in olurluluğunu bozar. `Violated` fonksiyonu $x$ kapasiteleri için bir Gomory-Hu ağacı kurar. Ağacın, tek sayılı parçalar veren ve etiketi 1'in altında olan bütün ayrıtlarının eşitsizliklerini döndürür, yalnızca en iyisini değil.

Bütün sayılar kesin kesirlerdir. Bu yüzden “1'in altında” testi kesindir ve hiçbir tolerans gerekmez. Ondalık sayılarla çalışan bir programa $10^{-6}$ gibi küçük bir $\tau$ gerekir ve o, “$1 - \tau$'nun altında” testini yapar. Yoksa bir yuvarlama hatası ona aynı eşitsizliği tekrar tekrar ekletebilir.

Döngü durur mu? Her tur, son noktanın ihlal ettiği en az bir eşitsizlik ekler. Demek ki hiçbir eşitsizlik iki kez gelmez ve bunlardan sonlu sayıda vardır. Bu sınır üsteldir, ama çalıştırmalar çok daha iyidir.

Tablo için kenarı 1000 olan bir karede $n$ rastgele nokta alıyoruz. $K_n$'nin bir ayrıtının maliyeti, bir tam sayıya yukarı yuvarlanmış uzaklıktır.

| $n$ | tek pariteli kesimlerin eşitsizlikleri | onlarsız değer | turlar | eklenen eşitsizlikler | pivotlar | sondaki değer |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 10 | 246 | 1693 | 1 | 0 | 12 | 1693 |
| 20 | 262 124 | 1814 | 1 | 0 | 20 | 1814 |
| 30 | $2.7 \cdot 10^8$ | 1748 | 3 | 4 | 33 | 1798 |
| 40 | $2.7 \cdot 10^{11}$ | 1945.5 | 5 | 8 | 53 | 2060 |
| 60 | $2.9 \cdot 10^{17}$ | 2272.5 | 5 | 10 | 84 | 2386 |

Bir test her son değeri ağırlıklı çiçek algoritmasıyla (@alg:wmat-weighted-blossom) karşılaştırır ve ikisi aynıdır. O algoritma çok daha hızlıdır. Ama döngüde problem değiştirilebilir: çiftler üzerine yeni bir koşul, yalnızca bir satır daha demektir.

## Çok sayıda eşlemeden biri

Çok sayıda işlemci aynı anda bir mükemmel eşleme arasın. Her biri çizgenin kendi parçasına bakıyorsa *aynı* mükemmel eşleme üzerinde anlaşmaları gerekir. Bunu konuşmadan nasıl yapabilirler? Her ayrıta rastgele bir ağırlık verin. Şanslıysak en hafif eşleme tektir.

Bunu $w_{11} = w_{22} = 1$, $w_{12} = 2$, $w_{21} = 3$ ağırlıklarının $2 \times 2$ tablosuyla deneyin. İki mükemmel eşlemenin ağırlıkları 2 ve 5'tir. $B_{ij} = 2^{w_{ij}}$ koyun. O zaman $\det B = 2 \cdot 2 - 4 \cdot 8 = -28 = -2^2 \cdot 7$'dir. Determinanttaki 2'nin üssü, en hafif eşlemenin ağırlığı olan 2'dir.

Bu, en hafif $M$ mükemmel eşlemesi tekse, her tarafında $k$ köşe olan her iki parçalı çizge için işler. $ij$ ayrıtı yoksa $B_{ij} = 0$ koyun. Determinant, $N$ mükemmel eşlemeleri üzerinden $\pm 2^{w(N)}$ terimlerinin bir toplamıdır. $M$'ninki dışında bütün terimler $2^{w(M) + 1}$'e bölünür. Demek ki $W = w(M)$, $\det B$'deki 2'nin üssüdür. Aynı yoldan, $B^{ij}$, $B$'nin $i$ satırı ve $j$ sütunu olmadan kalan hâli olsun. $ij$ ayrıtı ancak ve ancak şu koşul geçerliyse $M$'dedir:
$$ 2^{w_{ij}} \det(B^{ij}) / 2^{W} \quad \text{tek sayı} . $$ {#eq:mpol-odd-minor}
Bütün bu determinantlar aynı anda hesaplanabilir ve her biri çok sayıda işlemciyle $O(\log^2 k)$ adımda hesaplanabilir. Bu algoritmayı Mulmuley, Vazirani ve Vazirani buldu; genel çizgeler için de buldular ve orada $B$'nin yerini bir Tutte matrisi alır [@mulmuley1987]. Ama en hafif eşleme neden tektir?

Onların *yalıtma lemması* şunu söyler: $\mathcal{F}$, $m \ge 1$ elemanlı bir $E$ kümesinin alt kümelerinin boş olmayan herhangi bir ailesi olsun. Her elemana $1, \dots, 2m$ arasından, bağımsız ve eşit olasılıklarla bir ağırlık verin. O zaman en az $\frac12$ olasılıkla $\mathcal{F}$'nin yalnızca bir kümesinin ağırlığı en küçüktür. Bunu @exr:mpol-isolation alıştırmasında ispatlayacaksınız. $K_4$'ün üç mükemmel eşlemesi ve 1'den 12'ye kadar olan ağırlıklar için program bütün durumları sayar: ağırlıkların $12^6 = 2\,985\,984$ seçiminin 2 741 508'i, yani yaklaşık $\%92$'si bir eşlemeyi yalıtır.

Rastgele sayılar gerekli midir? Fenner, Gurjar ve Thierauf, iki parçalı çizgeler için, ağırlıkların $n^{O(\log n)}$ seçiminden oluşan ve en az biri bir mükemmel eşlemeyi yalıtan bir aile kurdu. Demek ki iki parçalı bir çizgenin bir mükemmel eşlemesi, büyüklüğü $n^{O(\log n)}$ ve derinliği $O(\log^2 n)$ olan devrelerle, rastgele sayılar olmadan bulunabilir [@fennergurjarthierauf2021]. İspat, @thm:mpol-bipartite teoreminin iki parçalı politopunu kullanır: ağırlığı en küçük olan noktalar bir yüz oluşturur ve her yeni ağırlık yüzü küçültür. Svensson ve Tarnawski aynısını genel çizgeler için Edmonds'ın politopunun yüzleriyle yaptı. $n^{O(\log^2 n)}$ işlemciyle $O(\log^3 n)$ adıma ihtiyaçları vardır [@svenssontarnawski2017]. İki sonucu da ispatsız veriyoruz.

::: check chk:mpol-computing
1. Döngünün son noktası neden bir karışım değil de bir mükemmel eşlemedir?
2. $2 \times 2$ örneğinde 12 ayrıtını @eq:mpol-odd-minor ile test edin.
3. Örnekte bütün ağırlıklar 1 ise ne ters gider?
4. Döngü, bir turdan sonra hâlâ yarımları olan bir noktayla duruyor. Bu mümkün müdür?
:::
