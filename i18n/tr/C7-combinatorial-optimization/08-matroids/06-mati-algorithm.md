---
title: Artırıcı yollarla algoritma
source: content/C7-combinatorial-optimization/08-matroids/06-mati-algorithm.md
source_hash: "9091498d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 8.1'de $g, d, f, a, e, b, h$ zinciri $I = \{a, b, c, d\}$ seçimini onardı. Böyle bir zinciri nasıl buluruz? Her adım için hangi değiştirmelerin birinci kuralı, hangilerinin ikinci kuralı koruduğunu bilmemiz gerekir. Örneğin $I - d + f$'nin döngüsü yoktur ve $I - a + f$'de iki kez gelen bir renk yoktur. Demek ki bütün iyi değiştirmelerin bir listesini yaparız. Bu bir yönlü çizgedir ve bir zincir onda bir yoldur.

## Değiştirme çizgesi

$M_1$ ve $M_2$, $E$ üzerinde matroidler ve $I$ bir ortak bağımsız küme olsun. $I$'nın [değiştirme çizgesi]{.idx}nin köşe kümesi $E$'dir. $y \in I$ ve $x \notin I$ için bu çizgede şunlar vardır:

- $I - y + x$, $M_1$'de bağımsızsa $y \to x$ yayı;
- $I - y + x$, $M_2$'de bağımsızsa $x \to y$ yayı.

*Başlangıçlar*, $I + x$'in $M_1$'de bağımsız olduğu $x \notin I$ elemanlarıdır. *Bitişler*, $I + x$'in $M_2$'de bağımsız olduğu $x \notin I$ elemanlarıdır. Demek ki bir başlangıçtan bir bitişe giden bir yol sırayla $I$'ya girer ve çıkar. İlk ve son eleman $I$'da değildir. @fig:mati-exchange, açılış örneği için çizgeyi gösterir.

::: figure fig:mati-exchange {fig=c7-mati-exchange width=0.98}
Açılış çizgesinde $I = \{a, b, c, d\}$'nin değiştirme çizgesi. Üst sıra $I$'dır. (a) Birinci matroidin yayları: bu değiştirmeler bir orman verir. (b) İkinci matroidin yayları: bu değiştirmeler farklı renkler verir. Renkli yaylar $g, d, f, a, e, b, h$ yoludur. $g$ başlangıcı ve $h$ bitişi doludur, öbür başlangıç $i$'dir.
:::

Zinciri @fig:mati-exchange içinde okuyabiliriz. $I + g$ ve $I + i$'nin döngüsü olmadığından başlangıçlar $g$ ve $i$'dir. Tek bitiş $h$'dir. İkinci matroidin $g$'den çıkan tek yayı $d$'ye gider, çünkü ikisinin de rengi 4'tür. $d$'den birinci matroidin bir yayı $f$'ye gider; sonra $a$'ya, $e$'ye, $b$'ye ve $h$'ye gideriz. Bir başlangıçtan $h$'ye giden daha kısa bir yol yoktur.

Bir başlangıç aynı zamanda bir bitişse yolun yalnızca bir elemanı vardır ve onu ekleriz. Bu, açgözlü adımdır.

## Yol neden bir en kısa yol olmalıdır?

Bir yol aynı anda birkaç değiştirme kullanır. Bunların her biri, tek başına yaparsak iyidir. Birlikte kötü olabilirler.

::: example ex:mati-shortcut (Başarısız olan bir yol)
@fig:mati-shortcut, dört köşeli ve beş ayrıtlı bir çizge gösterir. $I = \{y_1, y_2\}$ kümesi, renkleri 1 ve 2 olan bir yoldur. $x_0$ ayrıtı bir başlangıç, $x_2$ bir bitiştir. $x_0, y_1, x_1, y_2, x_2$ yolu değiştirme çizgesindedir. Ama sonucu olan $\{x_0, x_1, x_2\}$ iki paralel ayrıt içerir. Nedeni, $y_1 \to x_2$'nin de bir yay olmasıdır. Bu bir kestirmedir ve $x_0, y_1, x_2$ yolu $\{x_0, y_2, x_2\}$ kümesini verir. Bu, renkleri 1, 2, 3 olan bir ağaçtır.
:::

::: figure fig:mati-shortcut {fig=c7-mati-shortcut width=0.95}
(a) Ayrıtlarının renkleriyle bir çizge. Kalın ayrıtlar $I$'dır. (b) Değiştirme çizgesinin burada önemli olan yayları. $x_0$'dan $x_2$'ye giden uzun yol $x_1$ ve $y_2$'den geçer. $y_1 \to x_2$ yayı bir kestirmedir.
:::

Demek ki en az yaylı bir yol alırız. Onun kestirmesi yoktur. Bir sonraki lemma bunun neden yettiğini söyler. İlk okumada ifadesinden sonra devam edebilirsiniz.

::: lemma lem:mati-exchange (Aynı anda birçok değiştirme) {lean="none: not in Mathlib"}
$I$ bir matroidde bağımsız olsun. $Y \subseteq I$ ve $X \subseteq E \setminus I$ aynı büyüklükte olsun. $I - y + x$ bağımsızsa $y \in Y$ ile $x \in X$'i birleştirin. Bu iki parçalı çizgenin tam olarak bir mükemmel eşlemesi varsa $(I \setminus Y) \cup X$ bağımsızdır.
:::

::: proof
*Bir sıra.* Yalnızca bir komşusu olan bir $x \in X$ bulunduğunu ileri sürüyoruz. Aksi hâlde bir $x$'ten, mükemmel eşlemedeki eşi olmayan bir $y$ komşusuna, sonra $y$'nin eşine gidin ve böyle sürdürün. Bir an gelir, bir köşeye geri döneriz ve ayrıtlarının her ikincisi eşlemede olan bir döngü elde ederiz. Bu döngü üzerindeki ayrıtları değiştirin. Bu, ikinci bir mükemmel eşleme verir ve bu bir çelişkidir.

Bu elemana $x_1$, komşusuna $y_1$ deyin. Onları çıkarın ve bunu geri kalanlarla yineleyin. Sonunda $X = \{x_1, \dots, x_m\}$ ve $Y = \{y_1, \dots, y_m\}$ olur; burada $x_i$ ile $y_i$ komşudur ve $j > i$ için $y_j$, $x_i$'nin komşusu değildir.

*Küme bağımsızdır.* $(I \setminus Y) \cup X$'in bir $C$ devresi içerdiğini varsayın. $i$, $x_i \in C$ olan en büyük sayı olsun. $I$ hiçbir devre içermediğinden böyle bir sayı vardır. $C$'nin öbür elemanları $I - y_i$'dedir ya da $l < i$ olan bir $x_l$'dir. $y_i$ elemanı $x_l$'nin komşusu değildir, dolayısıyla $I - y_i + x_l$ kümesi bağımlıdır. Bu, $x_l$'nin $I - y_i$'nin rankını yükseltmediği anlamına gelir. @lem:mati-no-gain gereğince $(I - y_i) \cup (C - x_i)$ kümesinin rankı $\lvert I \rvert - 1$'dir. $x_i$ elemanı $C - x_i$'nin rankını yükseltmez, dolayısıyla daha büyük bir kümenin rankını da yükseltmez. Demek ki $(I - y_i) \cup C$'nin rankı $\lvert I \rvert - 1$'dir. Ama bu küme, $\lvert I \rvert$ elemanlı ve bağımsız olan $I - y_i + x_i$'yi içerir. Bu bir çelişkidir.
:::

::: lemma lem:mati-path (Bir en kısa yol boyunca artırma) {lean="none: not in Mathlib"}
$x_0, y_1, x_1, \dots, y_m, x_m$, $I$'nın değiştirme çizgesinde bir başlangıçtan bir bitişe giden, en az yaylı bir yol olsun. O zaman $I' = (I \setminus \{y_1, \dots, y_m\}) \cup \{x_0, \dots, x_m\}$ kümesi iki matroidde de bağımsızdır ve $\lvert I' \rvert = \lvert I \rvert + 1$'dir.
:::

::: proof
*İkinci matroid.* Yol üzerindeki yayları $i = 1, \dots, m$ için $x_{i-1} \to y_i$'dir. $j > i + 1$ olan bir $x_i \to y_j$ yayı yoktur, çünkü yolu kısaltırdı. Demek ki $\{x_0, \dots, x_{m-1}\}$ ile $\{y_1, \dots, y_m\}$ arasındaki ikililerin iki parçalı çizgesinin tam olarak bir mükemmel eşlemesi vardır: $y_m$ yalnızca $x_{m-1}$ ile, sonra $y_{m-1}$ yalnızca $x_{m-2}$ ile gidebilir ve bu böyle sürer. @lem:mati-exchange gereğince $J = I' - x_m$ kümesi $M_2$'de bağımsızdır. $\lvert I \rvert$ elemanı vardır.

Şimdi $x_m$'yi ekliyoruz. $i < m$ olan hiçbir $x_i$ bir bitiş değildir, yoksa yol orada dururdu. Demek ki $x_i$, $M_2$'de $I$'nın rankını yükseltmez ve $W = I \cup \{x_0, \dots, x_{m-1}\}$'in rankı $\lvert I \rvert$'dır (@lem:mati-no-gain). Dolayısıyla $J$, $W$'nin maksimal bir bağımsız alt kümesidir. $W + x_m$ kümesi $I + x_m$'yi içerir, dolayısıyla rankı $\lvert I \rvert + 1$'dir. $J + x_m$ bağımlı olsaydı $J$, $W + x_m$'de de maksimal olurdu ve rank $\lvert I \rvert$ olurdu. Demek ki $I' = J + x_m$, $M_2$'de bağımsızdır.

*Birinci matroid.* Yol üzerindeki yayları $y_i \to x_i$'dir. $j > i$ olan bir $y_i \to x_j$ yayı yoktur ve $i > 0$ olan hiçbir $x_i$ bir başlangıç değildir. Aynı gerekçeyle $I' - x_0$, $M_1$'de bağımsızdır, sonra $I'$ de öyledir.
:::

## Algoritma ve sertifikası

::: algorithm alg:mati-intersection (Matroid kesişimi)
**Girdi.** $E$ üzerinde, şu sorunun cevaplarıyla verilen iki $M_1$, $M_2$ matroidi: bu küme bağımsız mı?

**Çıktı.** En büyük bir ortak bağımsız $I$ kümesi ve $\lvert I \rvert = r_1(S) + r_2(E \setminus S)$ olan bir $S$ kümesi.

1. $I = \emptyset$ ile başlayın.
2. $I$'nın değiştirme çizgesinde bütün başlangıçlardan, uzaklık sırasıyla, bir bitişe ulaşılana ya da yeni bir şey bulunmayana kadar arayın.
3. Bir bitişe ulaşılırsa arama boyunca bir başlangıca geri gidin. Bu yolun her elemanını $I$'da değilse $I$'ya koyun, $I$'daysa çıkarın. 2. adıma gidin.
4. Hiçbir bitişe ulaşılmazsa $R$, ulaşılan elemanların kümesi olsun. $I$ ve $S = E \setminus R$ ile durun.
:::

Program metni aramayı gösterir. Değiştirme çizgesi hiçbir zaman yazılmaz. Arama bir yayı gerektirdiğinde onu sorarız. `Exchange(I, y, x)` fonksiyonu $I - y + x$'i döndürür ve $-1$, eleman olmadığını gösterir.

```go file=examples/C7/matroid/intersection.go region=search
for e := range n {
    from[e] = -2
    if !slices.Contains(I, e) && m1.Independent(Exchange(I, -1, e)) {
        from[e], queue = -1, append(queue, e)
    }
}
for k := 0; k < len(queue); k++ {
    e := queue[k]
    inside := slices.Contains(I, e)
    if !inside && m2.Independent(Exchange(I, -1, e)) {
        for v := e; v >= 0; v = from[v] {
            path = append([]int{v}, path...)
        }
        return path, nil
    }
    for f := range n {
        if from[f] != -2 || slices.Contains(I, f) == inside {
            continue
        }
        if inside && m1.Independent(Exchange(I, e, f)) || !inside && m2.Independent(Exchange(I, f, e)) {
            from[f], queue = e, append(queue, f)
        }
    }
}
```

::: theorem thm:mati-algorithm (Doğruluk ve soru sayısı) {lean="none: checked by the Go tests"}
@alg:mati-intersection en büyük bir ortak bağımsız $I$ kümesi ve $\lvert I \rvert = r_1(S) + r_2(E \setminus S)$ olan bir $S$ kümesi bulur. Sonda $r = \lvert I \rvert$ olsun. Algoritma $r + 1$ arama yapar ve en çok $(r + 1)(r + 2) \lvert E \rvert$ soru sorar. $r \ge 1$ için bu $O(r^2 \lvert E \rvert)$'dir.
:::

::: proof
@lem:mati-path gereğince sonuncusu dışında her arama $I$'yı bir eleman büyütür ve $I$ iki matroidde de bağımsız kalır. Demek ki $r + 1$ arama vardır.

*Sertifika.* Son aramada $R$, ulaşılan elemanların kümesi ve $S = E \setminus R$ olsun. $I \cap S$'nin, $S$'nin $M_1$'de bağımsız olan maksimal bir alt kümesi olduğunu gösteririz. $x \in S \setminus I$ olsun. $x$'e ulaşılmamıştır, dolayısıyla $x$ bir başlangıç değildir ve $I + x$, $M_1$'in bir $C$ devresini içerir. Her $y \in C - x$ için $y \to x$ yayı vardır (@lem:mati-unique-circuit). Demek ki $y$'ye de ulaşılmamıştır ve $C \subseteq (I \cap S) + x$'tir. Dolayısıyla $\lvert I \cap S \rvert = r_1(S)$'dir.

Aynı biçimde $x \in R \setminus I$ olsun. $x$'e ulaşılmıştır ve $x$ bir bitiş değildir, dolayısıyla $I + x$, $M_2$'nin bir $C$ devresini içerir. Her $y \in C - x$ için $x \to y$ yayı vardır, dolayısıyla $y$'ye ulaşılmıştır ve $C \subseteq (I \cap R) + x$'tir. Dolayısıyla $\lvert I \cap R \rvert = r_2(R)$'dir. Birlikte $\lvert I \rvert = r_1(S) + r_2(E \setminus S)$ olur ve @eq:mati-weak gereğince hiçbir ortak bağımsız küme daha büyük değildir.

*Sorular.* Bir aramada $\lvert I \rvert = i$ olsun. Her $x \notin I$ için $I + x$'in bağımsız olup olmadığını, her matroid için bir kez olmak üzere en çok iki kez sorarız. Her $y \in I$ ve $x \notin I$ ikilisi için en çok iki kez sorarız. Bunlar en çok $2(i + 1) \lvert E \rvert$ sorudur. $i = 0, \dots, r$ üzerinden toplam $(r + 1)(r + 2) \lvert E \rvert$'dir.
:::

Bu, @thm:mati-intersection teoreminin ikinci bir ispatıdır ve birincisini kullanmaz.

::: example ex:mati-run (Son arama)
$f$ ayrıtının rengi yine 4 olsun. Algoritma, açgözlü seçimdeki gibi $a$, $b$, $c$ ve $d$'yi ekler. Beşinci aramada başlangıçlar $g$ ve $i$'dir. İkisinin de rengi 4'tür, dolayısıyla ikinci matroiddeki tek yayları $d$'ye gider. $d$'den $f$, $g$ ve $i$'ye ulaşırız. $f$ ayrıtının rengi de 4'tür ve yalnızca $d$'ye geri götürür. Demek ki $R = \{d, f, g, i\}$'dir ve hiçbir bitişe ulaşılmaz: tek bitiş $h$'dir. Sertifika $S = \{a, b, c, e, h\}$'dir. Bu, @fig:mati-certificate resminin kümesidir ve şimdi nasıl bulunduğunu biliyoruz.
:::

İki parçalı bir çizgenin iki bölüntü matroidi için (@ex:mati-bipartite) algoritmanın yolu, D1'deki gibi eşlemenin bir artırıcı yoludur.

::: check chk:mati-algorithm
1. @fig:mati-exchange içinde $i$ başlangıcından hangi yolu elde edersiniz? Bu yol hangi kümeyi verir?
2. $M_1 = M_2$ olsun. Başlangıçlar ve bitişler nasıldır ve yollar ne kadar uzundur?
3. $x$ elemanı $M_1$'in bir ilmeğidir ve $I$'da değildir. Ona hangi yaylar girer?
4. Matroidler hakkında hiçbir şey bilmesek de algoritma neden en çok $\lvert E \rvert + 1$ aramadan sonra durur?
:::
