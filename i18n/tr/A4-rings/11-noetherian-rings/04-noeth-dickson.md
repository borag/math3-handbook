---
title: Tek terimli idealler ve Dickson lemması
source: content/A4-rings/11-noetherian-rings/04-noeth-dickson.md
source_hash: "d8c3d0fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Vektör olarak tek terimliler

$F$ bir cisim olsun. $F[x_1, \dots, x_n]$ içinde bir *tek terimli*, $\mathbb{N}^n$ içinde $\alpha = (\alpha_1, \dots, \alpha_n)$ için $x^\alpha = x_1^{\alpha_1} \cdots x_n^{\alpha_n}$ çarpımıdır. Bir *terim*, $c \in F$ sıfırdan farklı olmak üzere $c x^\alpha$ ifadesidir. Her polinom, farklı tek terimlilere sahip terimlerin toplamıdır ve bu yazım tektir. $x^\alpha$ tek terimlisi $x^\beta$ tek terimlisini ancak ve ancak her $i$ için $\alpha_i \leq \beta_i$ ise böler. $\mathbb{N}^n$ üzerindeki bu sıralamayı $\alpha \leq \beta$ ile yazarız. Bu bir kısmi sıralamadır: $(2, 0)$ ve $(0, 1)$ karşılaştırılamaz.

::: definition def:noeth-monomial-ideal (Tek terimli ideal)
$F[x_1, \dots, x_n]$ halkasının bir **tek terimli ideal**i (monomial ideal), bir tek terimli kümesi tarafından üretilen bir idealdir. Küme sonsuz olabilir.
:::

::: lean def:noeth-monomial-ideal
:::

Böylece $(x^2, xy^3)$ ve $(x^k y^{10-k} : 0 \leq k \leq 10)$, $F[x, y]$ halkasının tek terimli idealleridir. $(x + y)$ ise aşağıdaki lemmanın göstereceği gibi tek terimli bir ideal değildir. Bir polinomun bir tek terimli idealde olup olmadığı sorusu, vektörler hakkında bir sorudur.

::: lemma lem:noeth-monomial-membership (Tek terimli idealde üyelik)
$I$, bir $M$ tek terimli kümesi tarafından üretilen ideal olsun.

1. Bir $x^\beta$ tek terimlisi ancak ve ancak $M$ içindeki bir $x^\alpha$ tek terimlisi onu bölüyorsa $I$ içindedir.
2. Bir $f$ polinomu ancak ve ancak $f$ polinomunun her terimi $I$ içindeyse $I$ içindedir.
:::

::: proof
$f \in I$ olsun. O zaman $h_j \in F[x_1, \dots, x_n]$ ve $x^{\alpha(j)} \in M$ olmak üzere $f = h_1 x^{\alpha(1)} + \dots + h_k x^{\alpha(k)}$ yazılır. Her $h_j$ polinomunu terimlerin toplamı olarak yazın ve çarpımı açın. Sağdaki her terim bir $x^{\alpha(j)}$ tek terimlisinin katıdır. $f$ içindeki $x^\beta$ katsayısı, bu terimlerden $x^\beta$ tek terimlisine sahip olanların katsayılarının toplamıdır. Bu katsayı $0$ değilse, bir terim $x^\beta$ tek terimlisine sahiptir ve dolayısıyla $x^\beta$ bir $x^{\alpha(j)}$ tek terimlisinin katıdır. Bu, iki maddenin de bir yönünü ispatlar. Öbür yönler $I$ bir ideal olduğu için geçerlidir.
:::

::: lean lem:noeth-monomial-membership
:::

Lemmaya göre $x + y \notin (x^2, xy^3)$ olur ve $(x + y)$ tek terimli bir ideal değildir: öyle olsaydı lemma $x$ terimini onun içine koyardı.

## Dickson lemması

$F[x, y]$ halkasının bir tek terimli idealinin tek terimlileri, $\mathbb{N}^2$ içinde bir üretecin üstünde ve sağında kalan noktalardır. Bunların birleşiminin sınırı bir merdiven biçimindedir ve önemli üreteçler @fig:noeth-opening içindeki gibi köşelerde durur. Sonraki teorem köşelerin yalnızca sonlu sayıda olduğunu söyler.

::: theorem thm:noeth-dickson (Dickson lemması)
1. $I$, $F[x_1, \dots, x_n]$ halkasının bir $M$ tek terimli kümesi tarafından üretilen ideali olsun. O zaman $M$ içindeki sonlu sayıda tek terimli $I$ idealini üretir.
2. $\mathbb{N}^n$ içindeki her $\alpha(1), \alpha(2), \dots$ sonsuz dizisi için $\alpha(i) \leq \alpha(j)$ olacak şekilde $i < j$ indisleri vardır.
:::

::: proof
1. @cor:noeth-polynomials gereğince $I$ ideali sonlu üreteçlidir, örneğin $I = (f_1, \dots, f_k)$. Her $f_j$ polinomunun her terimi @lem:noeth-monomial-membership gereğince $I$ içindedir, dolayısıyla $M$ içindeki bir tek terimli onu böler. $M_0$, her $f_j$ polinomunun her terimi için böyle bir bölen içeren, $M$ içindeki sonlu bir tek terimli kümesi olsun. O zaman her $f_j$, $(M_0)$ içindedir ve $I \subseteq (M_0) \subseteq I$ olur.
2. $I_k = (x^{\alpha(1)}, \dots, x^{\alpha(k)})$ idealleri artan bir zincir oluşturur ve zincir @cor:noeth-polynomials gereğince durur. Yani bir $N$ için $I_N = I_{N+1}$ olur. O zaman $x^{\alpha(N+1)} \in I_N$ ve @lem:noeth-monomial-membership gereğince $i \leq N$ olan bir $x^{\alpha(i)}$ onu böler. $j = N + 1$ alın.
:::

::: lean thm:noeth-dickson
:::

Bu ispat taban teoremini kullanır. Dickson lemmasının, $n$ üzerinde tümevarıma dayanan ve hiç halka kullanmayan doğrudan bir ispatı da vardır (@exr:noeth-dickson-induction). Doğrudan ispatla, bu kısmın sonundaki argüman, bir cisim üzerinde taban teoreminin ikinci bir ispatını verir.

Teoremin 2. maddesi, $\mathbb{N}^n$ içinde sonsuz antizincir ve sonsuz kesin azalan zincir olmadığını söyler: bu özelliğe sahip bir sıralamaya *iyi yarı sıralama* denir. Sonlu bir dizi böyle bir çiftten kaçınabilir. $\mathbb{N}^2$ içinde $(k, 10 - k)$ biçimindeki $11$ vektör bir antizincir oluşturur. Ama sonsuz bir dizi kaçınamaz ve @fig:noeth-dickson içindeki resim, çift ortaya çıkana kadar bir diziyi izler.

::: figure fig:noeth-dickson {fig=a4-noeth-dickson width=0.6}
$\mathbb{N}^2$ içinde $(1, 6), (2, 4), (4, 3), (5, 1), (0, 7), (7, 0), (3, 5)$ dizisi. Her nokta dizideki yeriyle numaralanmıştır ve boyalı bölge, ilk altı noktadan birinin üstünde kalan vektörleri içerir. Yedinci nokta $(3, 5)$ bölgeye düşen ilk noktadır: ikinci nokta $(2, 4)$'ün üstündedir, dolayısıyla $x^2 y^4$, $x^3 y^5$ tek terimlisini böler.
:::

## Minimal üreteçler

Bir $I$ tek terimli idealinin en iyi bir üreteç kümesi vardır. $I$ içindeki bir tek terimliye, $I$ içindeki başka hiçbir tek terimli onu bölmüyorsa *minimal* diyelim. @thm:noeth-dickson gereğince $I$ içindeki sonlu sayıda tek terimli onu üretir. Minimal bir tek terimli bunlardan birinin katıdır, dolayısıyla bunlardan birinin kendisidir ve minimal tek terimlilerin sayısı sonludur. Bunlar $I$ idealini üretir: $I$ içindeki bir tek terimlinin, $I$ içinde en küçük dereceli bir böleni vardır ve bu bölen minimaldir. $I$ için her tek terimli üreteç kümesi her minimal $m$ tek terimlisini içermelidir: bir üreteç $m$ tek terimlisini böler ve bu yalnızca $m$'nin kendisi olabilir. Yani minimal tek terimliler, tek terimli üreteçlerden oluşan en küçük kümeyi oluşturur ve bu küme tektir. $F[x, y]$ içinde bunlar merdivenin köşeleridir.

Sonlu bir üreteç listesinden onları bulmak için, başka bir üreteç tarafından bölünen her üreteci atarız.

::: algorithm alg:noeth-minimal-generators (Minimal tek terimli üreteçler)
1. listedeki her $g$ üreteci için
2. | başka bir $h$ üreteci $g$ üretecini bölüyorsa $g$ üretecini atın; ancak $h = g$ ise ve $h$ listede daha sonra geliyorsa atmayın
3. kalan üreteçleri sırayla döndürün
:::

`monomial` paketi bir tek terimliyi üs vektörü olarak, yani bir `int` dilimi olarak saklar. Eşit iki üretecin ilkini tutar ve sonucu sıralar:

```go file=examples/A4/monomial/monomial.go region=minimal
// MinimalGenerators returns the minimal generators of the ideal generated by
// gens: the generators that no other generator divides, each once. Every
// set of monomial generators of the ideal contains them, so the answer does
// not depend on the list it starts from. The result is sorted.
func MinimalGenerators(gens []Monomial) []Monomial {
    var min []Monomial
    for i, g := range gens {
        keep := true
        for j, h := range gens {
            if j == i || !Divides(h, g) {
                continue
            }
            // h divides g. Drop g, unless h = g and h comes later:
            // of equal generators we keep the first.
            if !slices.Equal(h, g) || j < i {
                keep = false
                break
            }
        }
        if keep {
            min = append(min, slices.Clone(g))
        }
    }
    slices.SortFunc(min, slices.Compare)
    return min
}
```

$I = (x^3, x^2 y, y^4, x y^3, x^2 y^2)$ için $x^2 y^2$ üreteci $x^2 y$ tek terimlisinin katıdır ve minimal üreteçler $y^4$, $x y^3$, $x^2 y$ ve $x^3$ olur.

## Merdivenin altındaki tek terimliler

$I$ içinde olmayan tek terimliler merdivenin altında yer alır. Bunlar $I$ idealinin *standart tek terimlileri*dir.

::: proposition prop:noeth-standard-basis (Standart tek terimliler bir tabandır)
$I$, $F[x_1, \dots, x_n]$ halkasının bir tek terimli ideali olsun. $I$ idealinin standart tek terimlilerinin sınıfları, $F$ üzerindeki $F[x_1, \dots, x_n] / I$ vektör uzayının bir tabanını oluşturur. Bu uzay ancak ve ancak her $i$ için $x_i$ değişkeninin bir kuvveti $I$ içindeyse sonlu boyutludur.
:::

::: proof
Bütün tek terimlilerin sınıfları bölüm uzayını gerer ve $I$ içindeki bir tek terimlinin sınıfı $0$'dır. Yani standart tek terimlilerin sınıfları da bölüm uzayını gerer. Standart tek terimliler üzerinde sonlu bir toplam olan $\sum c_\beta x^\beta \in I$ olsun. @lem:noeth-monomial-membership gereğince $c_\beta \neq 0$ olan her $c_\beta x^\beta$ terimi $I$ içindedir, ama $x^\beta \notin I$. Yani her $c_\beta$ sıfırdır ve sınıflar doğrusal bağımsızdır.

Her $i$ için $x_i^{b_i} \in I$ ise, bir $x^\beta$ standart tek terimlisi için her $i$ için $\beta_i < b_i$ olur. Bunlardan en çok $b_1 b_2 \cdots b_n$ tane vardır. $x_i$ değişkeninin hiçbir kuvveti $I$ içinde değilse, $1, x_i, x_i^2, \dots$ sonsuz sayıda standart tek terimlidir.
:::

@fig:noeth-opening içindeki resimde $(x^5, x^3 y, x y^2, y^4)$ idealinin $10$ standart tek terimlisi vardır, dolayısıyla bölüm uzayının boyutu $10$'dur. Üç değişkende standart tek terimliler bir köşeye yığılmış küplerdir; @fig:noeth-staircase-3d içindeki resme bakın.

::: figure fig:noeth-staircase-3d {fig=a4-noeth-staircase-3d width=0.6}
$F[x, y, z]$ içinde $I = (x^3, y^2, z^2, xyz)$ idealinin standart tek terimlileri; $x^a y^b z^c$ tek terimlisi, köşesi $(a, b, c)$ noktasında olan birim küp olarak çizilmiştir. $10$ küp vardır. $xyz$ için küp eksiktir ve yanındaki $x^2 y z$ için küp de eksiktir.
:::

İkinci algoritma standart tek terimlileri listeler. Üreteçler arasındaki saf kuvvetlerden her değişken için bir $b_i$ sınırı bulur, sonra $0 \leq \beta_i < b_i$ kutusundaki her vektörü dener.

::: algorithm alg:noeth-standard-monomials (Standart tek terimliler)
1. her $x_i$ değişkeni için
2. | $b_i$, $x_i^e$ bir üreteç olacak en küçük $e$ olsun; böyle bir $e$ yoksa listenin sonsuz olduğunu bildirin
3. her $i$ için $0 \leq \beta_i < b_i$ olan her $\beta$ için
4. | hiçbir üreteç $x^\beta$ tek terimlisini bölmüyorsa $x^\beta$ tek terimlisini tutun
5. tutulan tek terimlileri döndürün
:::

$I$ idealinde $x_i$ değişkeninin bir kuvveti varsa, @lem:noeth-monomial-membership gereğince bir üreteç $x_i$ değişkeninin bir kuvvetidir. Yani 2. adım bir sınırı kaçırmaz. Kutu üzerindeki gezinti, değişkenler üzerinde bir özyinelemedir:

```go file=examples/A4/monomial/monomial.go region=standard
// StandardMonomials returns the monomials that are not in the ideal, the
// cells under the staircase. Their classes form a basis of the quotient
// F[x_1, ..., x_n] / I, so their number is its dimension. The list is finite
// exactly when, for each variable x_i, some power of x_i lies in the ideal;
// otherwise the function returns false. The monomials come in the order of
// their exponent vectors.
func StandardMonomials(gens []Monomial, n int) ([]Monomial, bool) {
    bound := make([]int, n) // the least b with x_i^b in the ideal
    for i := range bound {
        bound[i] = -1
        for _, g := range gens {
            if pure(g, i) && (bound[i] < 0 || g[i] < bound[i]) {
                bound[i] = g[i]
            }
        }
        if bound[i] < 0 {
            return nil, false
        }
    }
    var out []Monomial
    m := make(Monomial, n)
    var walk func(i int)
    walk = func(i int) {
        if i == n {
            if !In(gens, m) {
                out = append(out, slices.Clone(m))
            }
            return
        }
        for e := 0; e < bound[i]; e++ {
            m[i] = e
            walk(i + 1)
        }
        m[i] = 0
    }
    walk(0)
    return out, true
}

// pure reports whether g is a power x_i^e with e >= 0.
func pure(g Monomial, i int) bool {
    for j, e := range g {
        if j != i && e != 0 {
            return false
        }
    }
    return true
}
```

Paketin testleri, bir kutudaki standart tek terimlilerin sayısının, üreteçlerin en küçük ortak katları üzerinde içerme ve dışlama ile yapılan bir sayımla uyuştuğunu kontrol eder. Ayrıca @thm:noeth-dickson teoreminin 2. maddesini rastgele dizilerde test eder. $\{0, \dots, b - 1\}^n$ kutusundaki $b^n + 1$ uzunluğunda bir dizi bir vektörü tekrarlar, dolayısıyla bir çifti olmalıdır ve arama ilk çifti bulur:

```go file=examples/A4/monomial/monomial.go region=dickson
// DicksonPair returns the first j, and an i < j, such that seq[i] divides
// seq[j]. Dickson's lemma says that every infinite sequence of monomials has
// such a pair, so a long enough sequence has one; the function reports false
// when the given finite sequence has none.
func DicksonPair(seq []Monomial) (i, j int, ok bool) {
    for j = range seq {
        for i = 0; i < j; i++ {
            if Divides(seq[i], seq[j]) {
                return i, j, true
            }
        }
    }
    return 0, 0, false
}
```

## Taban teoreminin ikinci bir ispatı

Tek terimlileri sıraladığımızda baş terimler birçok değişkende de işe yarar. *Sözlük sırası*, $\alpha - \beta$ farkının ilk sıfırdan farklı bileşeni pozitifse $x^\alpha > x^\beta$ sayar. Yani $F[x, y]$ içinde $x > y^{100}$ ve $x^2 y > x^2 > x y^5$ olur. Bu sıralama tamdır ve $x^\alpha > x^\beta$ ise $x^{\alpha + \gamma} > x^{\beta + \gamma}$ olur. Aynı zamanda bir iyi sıralamadır: boş olmayan bir vektör kümesinde ilk bileşeni en küçük olanları, bunlar arasında ikinci bileşeni en küçük olanları alın ve böyle sürdürün. $f \neq 0$ polinomunun *baş terimi*, en büyük tek terimliye sahip terimidir ve bu tek terimliye $\mathrm{LM}(f)$ diyoruz.

::: proposition prop:noeth-leading-terms (Baş tek terimliler ve üreteçler)
$I$, $F[x_1, \dots, x_n]$ halkasının sıfırdan farklı bir ideali olsun ve $\mathrm{LM}(I)$, $I$ içindeki sıfırdan farklı $f$ için $\mathrm{LM}(f)$ tek terimlilerinin ürettiği tek terimli ideal olsun. $g_1, \dots, g_k \in I$ ise ve $\mathrm{LM}(g_j)$ tek terimlileri $\mathrm{LM}(I)$ idealini üretiyorsa, $I = (g_1, \dots, g_k)$ olur.
:::

::: proof
Öyle olmadığını varsayalım. $I$ içinde olup $(g_1, \dots, g_k)$ içinde olmayan sıfırdan farklı $f$ polinomları arasından, iyi sıralamanın izin verdiği gibi, $\mathrm{LM}(f)$ en küçük olanı seçin. @lem:noeth-monomial-membership gereğince bir $\mathrm{LM}(g_j)$, $\mathrm{LM}(f)$ tek terimlisini böler, örneğin $\mathrm{LM}(f) = x^\gamma \mathrm{LM}(g_j)$. $c$, $f$ ve $g_j$ polinomlarının baş katsayılarının oranı olsun ve $f' = f - c x^\gamma g_j$ koyun. Baş terimler birbirini götürür ve $f$ ile $x^\gamma g_j$ polinomlarının diğer her tek terimlisi $\mathrm{LM}(f)$ tek terimlisinden küçüktür. Yani $f' \in I$ ya $0$'dır ya da daha küçük bir baş tek terimliye sahiptir. Her iki durumda da $f' \in (g_1, \dots, g_k)$ olur ve o zaman $f$ de orada yer alır, bu bir çelişkidir.
:::

Şimdi @thm:noeth-dickson teoremini @exr:noeth-dickson-induction alıştırmasındaki gibi doğrudan ispatlayın. O zaman $\mathrm{LM}(I)$, $g_j \in I$ olmak üzere sonlu sayıda $\mathrm{LM}(g_1), \dots, \mathrm{LM}(g_k)$ tek terimlisi tarafından üretilir ve önerme $I = (g_1, \dots, g_k)$ olduğunu gösterir. Bu, bir $F$ cismi için @cor:noeth-polynomials sonucunu @thm:noeth-hilbert-basis kullanmadan ispatlar. Önermedeki gibi bir $g_1, \dots, g_k$ kümesine $I$ idealinin bir *Gröbner tabanı* denir. Hesaplama rafı, bu tür kümeleri Buchberger algoritmasıyla bulur ve $I$ içinde üyeliğe karar vermek için kullanır.

::: check chk:noeth-dickson
1. $x^3 y^2 - x y^5$ polinomu $(x^2 y, y^4)$ içinde midir? $x^3 y^2 - x y^3$ polinomu içinde midir?
2. $(x^4, x^2 y, x^3 y^2, y^3, x y^3)$ idealinin minimal üreteçlerini ve standart tek terimlilerinin sayısını bulun.
3. $F[x, y]$ içindeki $y^3$, $x y$, $x^2$ ve $x y^4$ tek terimlilerini sözlük sırasına göre sıralayın.
:::
