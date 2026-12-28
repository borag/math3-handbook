---
title: Artırıcı yollar
source: content/D1-discrete-mathematics/12-matchings/04-augmenting-paths.md
source_hash: "a86805b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@pit:match-greedy içindeki açgözlü $\{x_1 y_1, x_2 y_3, x_3 y_2\}$ eşlemesine bir ayrıt daha eklenemez. Ama önce bazı ayrıtların yerini değiştirirsek büyüyebilir. Bu kısım, bu tür değişikliklerin nasıl bulunacağını ve bunların nasıl bir algoritmaya götürdüğünü gösterir.

## Değişimli ve artırıcı yollar

$M$, bir $G$ çizgesinde bir eşleme olsun. Ayrıtları sırayla $M$ içinde olan ve $M$ içinde olmayan bir yola (@def:path) [değişimli yol]{.idx} denir.

::: definition def:augmenting-path (Artırıcı yol)
$M$, bir $G$ çizgesinde bir eşleme olsun. $M$ için bir **artırıcı yol** (augmenting path), iki ucu da serbest olan ve en az bir ayrıtı bulunan bir değişimli yoldur.
:::

::: lean def:augmenting-path
:::

Artırıcı yolun ilk ve son ayrıtı $M$ içinde değildir, çünkü uçları serbesttir. Bu yüzden bir artırıcı yolda, bir $k \ge 0$ için, $M$ içinde $k$ ayrıt ve $M$ dışında $k + 1$ ayrıt vardır. İki ucu da serbest olan tek bir ayrıt, $k = 0$ olan bir artırıcı yoldur.

@fig:augmenting-path içindeki soldaki resimde $(x_4, y_1, x_1, y_2, x_3, y_4)$ yolu, açgözlü eşleme için artırıcıdır. $x_4 y_1$, $x_1 y_2$ ve $x_3 y_4$ ayrıtları $M$ dışındadır, $y_1 x_1$ ve $y_2 x_3$ ayrıtları $M$ içindedir ve uçları $x_4$ ile $y_4$ serbesttir. Yol üzerindeki iki $M$ ayrıtını çıkarır, öbür üç ayrıtı ekleriz. Yeni kümenin dört ayrıtı vardır ve bu küme @fig:matching içindeki eşlemedir.

::: figure fig:augmenting-path {fig=d1-augmenting-path width=0.75}
Solda: üç ayrıtlı açgözlü eşleme ve $x_4$'ten $y_4$'e bir artırıcı yol (kesikli ayrıtlar eşlemede değildir). Sağda: yol boyunca değişimden sonraki dört ayrıtlı eşleme.
:::

$A$ ve $B$ ayrıt kümeleri için [simetrik fark]{.idx} $A \mathbin{\triangle} B$, ikisinden yalnızca birinde bulunan ayrıtların kümesidir. Bir $P$ yolu boyunca değişim, $M$ yerine $M \mathbin{\triangle} E(P)$ koyar; burada $E(P)$, $P$ yolunun ayrıtlarının kümesidir.

::: proposition prop:match-switch (Değişim daha büyük bir eşleme verir)
$P$ bir $M$ eşlemesi için bir artırıcı yol ise, $M \mathbin{\triangle} E(P)$, $\lvert M \rvert + 1$ ayrıtlı bir eşlemedir.
:::

::: proof
Değişim, $P$ üzerindeki $k$ tane $M$ ayrıtını çıkarır ve $P$ yolunun öbür $k + 1$ ayrıtını ekler, böylece büyüklük bir artar. $P$ yolunun bir iç köşesi, $P$ yolunun $M$ içindeki bir ayrıtıyla örtülüyordu; değişimden sonra $P$ yolunun o köşedeki öbür ayrıtıyla örtülür. $P$ yolunun iki ucu serbestti; değişimden sonra her biri $P$ yolunun tek bir ayrıtıyla örtülür. $P$ dışındaki bir köşe, varsa $M$ ayrıtını korur ve bu ayrıt $P$ yoluna değmez. Bu yüzden hiçbir köşe yeni kümenin iki ayrıtının ucu olmaz.
:::

::: lean prop:match-switch
:::

## Berge teoremi

Bu kısmın ana olgusu bunun karşıtıdır: artırıcı yol yoksa eşleme zaten en büyüktür. Berge bunu 1957'de tüm çizgeler için ispatladı [@berge1957].

::: theorem thm:berge (Berge teoremi) {lean="none: this library has only one direction, that a maximum matching has no augmenting path, not the converse"}
Bir $G$ çizgesindeki bir $M$ eşlemesi, ancak ve ancak $G$ çizgesinde $M$ için artırıcı yol yoksa en büyük eşlemedir.
:::

::: proof
$G$ çizgesinde $M$ için bir artırıcı yol varsa @prop:match-switch daha büyük bir eşleme verir, yani $M$ en büyük değildir.

Tersine, $M$ en büyük olmasın ve $M'$, $\lvert M' \rvert > \lvert M \rvert$ olan bir eşleme olsun. $H$, $G$ çizgesinin köşeleri üzerinde ayrıt kümesi $M \mathbin{\triangle} M'$ olan çizge olsun. Bir köşe, $M$ içinde en çok bir ayrıtın ve $M'$ içinde en çok bir ayrıtın ucudur. Bu yüzden $H$ içinde her köşenin derecesi en çok 2'dir. Tüm dereceleri en çok 2 olan bağlantılı bir çizge bir yol ya da bir döngüdür: en küçük dereceli bir köşeden başlayan yürüyüş, geri dönene ya da durana kadar sürebilir. $H$ çizgesinin her bileşeni boyunca ayrıtlar sırayla $M$ ve $M'$ içindendir, çünkü aynı eşlemenin iki ayrıtının ortak ucu yoktur. Bu yüzden $H$ çizgesinin her döngüsü çift uzunluktadır ve her döngüde $M$ ayrıtları ile $M'$ ayrıtları aynı sayıdadır.

$M \mathbin{\triangle} M'$ kümesinde $M'$ ayrıtları $M$ ayrıtlarından fazladır. Bu yüzden $H$ çizgesinin bir bileşeninde de $M'$ ayrıtları daha fazladır. Bu bileşen, $M'$ ayrıtıyla başlayan ve biten bir $P$ yoludur. $v$, $P$ yolunun bir ucu olsun. $v$ köşesi $M$ içindeki bir $e$ ayrıtıyla örtülseydi, $e$ ayrıtı $M'$ içinde olmazdı, çünkü $v$ köşesindeki $M'$ ayrıtı $P$ üzerindedir ve $M$ içinde değildir. Bu durumda $e$, $H$ çizgesinde $v$ köşesindeki bir ayrıt olurdu ve $v$ köşesinin $H$ içindeki derecesi 2 olurdu. Bu, bir yolun ucu için yanlıştır. Bu yüzden $P$ yolunun iki ucu da $M$ için serbesttir ve $P$, $M$ için bir artırıcı yoldur.
:::

Teorem bir yöntem verir: herhangi bir eşlemeyle başlayın, bir artırıcı yol bulun, değişimi yapın ve tekrarlayın. Her değişim bir ayrıt ekler, bu yüzden $n$ köşeli bir çizgede en çok $n/2$ değişim olur. Zor kısım, bir artırıcı yolun aranmasıdır.

## İki parçalı çizgeler için algoritma

$G$, tarafları $X$ ve $Y$ olan iki parçalı bir çizge olsun. Serbest bir $u \in X$ köşesinden başlayan değişimli bir yol, $X$ tarafından $Y$ tarafına $M$ dışındaki ayrıtlarla, $Y$ tarafından $X$ tarafına $M$ içindeki ayrıtlarla gider. $u$ köşesinden bu kurallarla yapılan bir derinlik öncelikli arama (@alg:dfs), $u$ köşesinden başlayan değişimli bir yolun eriştiği $Y$ köşelerinin hepsini bulur. $Y$ tarafının her köşesi en çok bir kez ziyaret edilir.

::: algorithm alg:bipartite-matching (Artırıcı yollarla en büyük eşleme)
1. $M = \emptyset$ olsun
2. her $u \in X$ köşesi için:
3. $\quad$ $u$ köşesinden arayın: $X$ tarafından $Y$ tarafına $M$ dışındaki ayrıtlarla, $Y$ tarafından $X$ tarafına $M$ içindeki ayrıtlarla gidin ve $Y$ tarafının her köşesini en çok bir kez ziyaret edin
4. $\quad$ arama $Y$ tarafında serbest bir köşeye ulaşırsa, $M$ eşlemesini $u$ köşesinden o köşeye giden yol boyunca değiştirin
5. $M$ eşlemesini döndürün
:::

::: lean alg:bipartite-matching
:::

`examples/D1/matching` içindeki `Max` fonksiyonu bu adımları yapar. `try` fonksiyonu $X$ tarafının bir $u$ köşesinden arama yapar. Serbest olan bir $v$ komşusu, artırıcı yolu sonlandırır. Değilse arama, $v$ köşesinin eşinden devam eder. Arama başarılı olunca özyineleme, geri dönerken ayrıtları değiştirir:

```go file=examples/D1/matching/matching.go region=augment
var seen []bool
var try func(u int) bool
try = func(u int) bool { // look for an augmenting path from the left vertex u
    for _, v := range g.Adj[u] {
        if seen[v] {
            continue
        }
        seen[v] = true
        if matchR[v] < 0 || try(matchR[v]) { // v is free, or its partner can move on
            matchL[u], matchR[v] = v, u
            return true
        }
    }
    return false
}
for u := 0; u < g.L; u++ {
    seen = make([]bool, g.R)
    if try(u) {
        size++
    }
}
```

Her arama her ayrıta en çok bir kez bakar. Bu yüzden $n$ köşeli ve $m$ ayrıtlı bir çizgede süresi $n + m$ ile orantılıdır. Algoritmanın tamamı $n (n + m)$ ile orantılı sürer.

::: theorem thm:match-bipartite-correct (Algoritma doğrudur) {lean="none: needs the other direction of Berge's theorem and an invariant of the search in `matchBipartite`; the proof is long"}
İki parçalı bir çizge için @alg:bipartite-matching en büyük eşlemeyi döndürür.
:::

::: proof
@prop:match-switch gereğince $M$ bir eşleme olarak kalır. @thm:berge gereğince, sonunda hiçbir artırıcı yolun bulunmadığını göstermek yeter. Böyle bir yol, $X$ tarafının serbest bir köşesini $Y$ tarafının serbest bir köşesine bağlardı, çünkü iki parçalı bir çizgede tek sayıda ayrıtlı bir yol tarafı değiştirir. Sonda serbest olan bir $X$ köşesi, ondan yapılan arama başarısız olduğunda da serbestti. Bu yüzden şunu göstermek yeter. $M$ için $u \in X$ köşesinden başlayan hiçbir artırıcı yol olmasın ve $P$, başka bir $x' \in X$ köşesinden $y' \in Y$ köşesine giden bir artırıcı yol olsun. O zaman yeni $M' = M \mathbin{\triangle} E(P)$ eşlemesi için $u$ köşesinden başlayan hiçbir artırıcı yol yoktur.

$M'$ için $u$ köşesinden başlayan bir $Q$ artırıcı yolu olduğunu varsayalım. $Q$ yolu $P$ yoluyla kesişir, çünkü aksi hâlde $Q$ yolunun tüm ayrıtları $M$ ve $M'$ için aynı durumda olur ve $Q$, $M$ için artırıcı olurdu. $w$, $Q$ yolunun $P$ üzerindeki ilk köşesi olsun. $P$ yolunun her köşesi, $M'$ tarafından $P$ yolunun bir ayrıtıyla örtülür. $w$ köşesi $X$ içinde olsaydı $Q$ yolu $w$ köşesine, $w$ köşesindeki $M'$ ayrıtı boyunca girerdi; bu ayrıt $P$ üzerindedir, dolayısıyla $Q$ yolunun daha önceki bir köşesi $P$ üzerinde olurdu. Bu yüzden $w \in Y$ ve $Q$ yolu $w$ köşesine $M'$ dışındaki ve $P$ dışındaki, yani $M$ dışındaki bir ayrıt boyunca girer. $w \ne y'$ ise $P$ yolunun $w$ köşesinden $y'$ köşesine doğru giden ayrıtı $M$ içindedir. Bu yüzden $Q$ yolunun $u$ köşesinden $w$ köşesine kadar olan parçasını, $P$ yolunun $w$ köşesinden $y'$ köşesine kadar olan parçası izlerse $M$ için değişimli bir yol elde edilir. Ucu $y'$, $M$ için serbesttir ve $u$ da $M$ için serbesttir, çünkü $M'$, $M$ eşlemesinin örttüğü tüm köşeleri örter. Yani bu, $M$ için $u$ köşesinden başlayan bir artırıcı yoldur. Bu bir çelişkidir.
:::

Hopcroft ve Karp 1973'te daha hızlı bir yöntem buldu [@hopcroft1973]. Her tur, ortak köşesi olmayan birçok en kısa artırıcı yol bulur ve hepsi boyunca değişimi yapar. Yalnızca yaklaşık $2 \sqrt{n}$ tur gerekir, bu yüzden süre $m \sqrt{n}$ ile orantılıdır.

## Son aramadan bir örtü

Algoritma durduğunda son aramalar, eşlemenin en büyük olduğunun bir ispatını da verir. $Z$, $X$ tarafının serbest bir köşesinden başlayan değişimli bir yolun eriştiği köşelerin kümesi olsun. $X$ tarafının serbest köşeleri de bu kümeye dâhildir. Şunları tanımlayalım:
$$ C = (X \setminus Z) \cup (Y \cap Z) , \qquad S = X \cap Z . $$

::: proposition prop:match-cover-from-search (Arama bir örtü ve bir Hall kümesi verir) {lean="none: needs the state of the last search of `matchBipartite`; the proof is long"}
$M$, iki parçalı bir çizgenin en büyük eşlemesi olsun. O zaman $C$, $\lvert C \rvert = \lvert M \rvert$ olan bir köşe örtüsüdür. Ayrıca $N(S) = Y \cap Z$ ve $\lvert S \rvert - \lvert N(S) \rvert$, $X$ tarafının serbest köşelerinin sayısıdır.
:::

::: proof
Bir $y \in Y \cap Z$ köşesi $M$ tarafından örtülür, çünkü aksi hâlde ona ulaşan yol artırıcı olurdu. Eşine bir sonraki adımda ulaşılır, bu yüzden eşi $Z$ içindedir. $M$ tarafından örtülen bir $X \cap Z$ köşesine eşinden ulaşılır, çünkü yollar $X$ tarafına yalnızca $M$ ayrıtlarıyla döner. Bu yüzden $M$ ayrıtları, $Y \cap Z$ kümesini $S$ kümesinin örtülen köşeleriyle eşler ve $\lvert S \rvert - \lvert Y \cap Z \rvert$, $X$ tarafının serbest köşelerinin sayısıdır.

$xy$, $x \in S$ olan bir ayrıt olsun. $xy \notin M$ ise $x$ köşesine ulaşan yol $y$ köşesine devam eder, yani $y \in Z$. $xy \in M$ ise yukarıdaki paragraf gereğince $y \in Z$. Bu yüzden her ayrıtın bir ucu $X \setminus Z$ içinde ya da $Y \cap Z$ içindedir ve $C$ bir köşe örtüsüdür. Ayrıca $N(S) \subseteq Y \cap Z$ ve diğer kapsama da geçerlidir, çünkü $Y \cap Z$ içindeki her köşeye $S$ kümesinin bir köşesinden ulaşılır.

$X$ tarafının her serbest köşesi $Z$ içindedir, bu yüzden $C$ kümesinin her köşesi $M$ tarafından örtülür. $M$ içindeki hiçbir ayrıtın iki ucu da $C$ içinde değildir, çünkü $Y \cap Z$ içindeki bir köşenin eşi $Z$ içindedir. Bu yüzden $C$ kümesinin her köşesini kendi $M$ ayrıtına gönderen dönüşüm birebirdir ve $\lvert C \rvert \le \lvert M \rvert$ olur; @prop:match-weak-duality de eşitliği verir.
:::

Böylece algoritma, @thm:konig için ikinci bir ispat verir. Ayrıca @pit:match-hall-all-sets sorusunu da yanıtlar: $M$, $X$ tarafını örtmediğinde $S$ kümesinin komşuları eleman sayısından azdır. `examples/D1/matching` içindeki `Cover` fonksiyonu, $X$ tarafının tüm serbest köşelerinden yapılan ikinci bir derinlik öncelikli aramayla $Z$ kümesini hesaplar ve $C$ kümesini döndürür.


@fig:matching içindeki resimde $X$ tarafında yalnızca $x_5$ serbesttir. $x_5$ köşesinden başlayan değişimli yollar $y_1$ ve $y_3$ köşelerine, sonra onların eşleri $x_4$ ve $x_2$ köşelerine ulaşır, başka köşeye ulaşmaz. Bu yüzden @fig:hall-violator içindeki gibi $S = \{x_2, x_4, x_5\}$ ve @fig:konig-cover içindeki gibi $C = \{x_1, x_3, y_1, y_3\}$ olur.

::: pitfall pit:match-odd-cycles (Arama iki parçalı bir çizge ister)
@thm:berge tüm çizgeler için geçerlidir ama @alg:bipartite-matching içindeki arama her çizgede işe yaramaz. $(r, a, b, c, d)$ döngüsünü, $a$ köşesine komşu fazladan bir $f$ köşesini ve $M = \{ab, cd\}$ eşlemesini alın. $(r, d, c, b, a, f)$ yolu artırıcıdır. $r$ köşesinden başlayıp önce $a$ köşesini ziyaret eden bir arama $b$, $c$ ve $d$ köşelerine devam eder ve sonra durur, çünkü $a$ köşesi zaten ziyaret edilmiştir. Uzunluğu tek sayı olan döngüde bir köşeye bir yolun hem tek hem çift sırasında ulaşılabilir. Edmonds bunu 1965'te çözdü: algoritması, [çiçek]{.idx} denen uzunluğu tek sayı olan böyle bir döngüyü tek bir köşeye büzer [@edmonds1965].
:::

::: check chk:match-augmenting
1. @fig:augmenting-path içindeki resimde açgözlü eşleme için ikinci bir artırıcı yol bulun ve bu yol boyunca değişimden sonraki eşlemeyi yazın.
2. $P_6 = (v_1, \dots, v_6)$ yolunda $M = \{v_2 v_3, v_4 v_5\}$ olsun. Bir artırıcı yol bulun ve $M$ eşlemesinin maksimal olduğunu ama en büyük olmadığını gösterin.
3. @alg:bipartite-matching algoritmasını $K_{3,3}$ üzerinde, $X$ köşeleri $x_1, x_2, x_3$ sırasıyla ve her komşu listesi $y_1, y_2, y_3$ sırasıyla olacak şekilde çalıştırın. Hangi eşlemeyi döndürür?
:::
