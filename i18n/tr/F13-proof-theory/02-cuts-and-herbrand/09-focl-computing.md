---
title: Hesaplama
source: content/F13-proof-theory/02-cuts-and-herbrand/09-focl-computing.md
source_hash: "8054a952"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün bazı ispatları programdır: @lem:focl-inversion, @lem:focl-reduction ve @thm:focl-cut-elimination ispatları ve @thm:focl-herbrand teoreminde 1'den 2'ye giden adım. Bu kısım iki program yazar: kesmelerin elenmesi ve Herbrand'ın terimlerinin aranması. Kod `cutelim` ve `herbrand` paketlerindedir.

## Veri olarak türetimler

Programda bir formül her zaman değilleme normal biçimindedir ve `Not`, @def:focl-negation-normal-form içindeki işlemdir. Bağlı bir değişken bir sayı olarak, kendisiyle kendi niceleyicisi arasındaki niceleyicilerin sayısı olarak saklanır. Dolayısıyla yalnızca bağlı adları farklı olan iki formül aynı değerdir. Bir sekuent, kopya içermeyen sıralı bir listedir. Bir türetim bir ağaçtır:

```go file=examples/F13/cutelim/derivation.go region=derivation
// A Rule is one of the six rules of the calculus.
type Rule int

// The six rules.
const (
    Ax Rule = iota
    AndR
    OrR
    AllR
    ExR
    Cut
)

// A Derivation is a tree. Seq is its last sequent and Rule its last rule. Main is the main formula of the rule, or
// the cut formula. Side is the part that OrR uses, Term the term of ExR, and Var the eigenvariable of AllR.
type Derivation struct {
    Rule Rule
    Seq  Sequent
    Main *Formula
    Side *Formula
    Term Term
    Var  string
    Prem []*Derivation
}
```

`Check` fonksiyonu ağacı dolaşır ve her adımı @def:focl-calculus ile test eder. Esas formülü $A$, yardımcı formülü $M$ olan bir kural için $\Gamma$ sonucu verilir ve öncül, $A$ içinde olarak ya da olmadan $\Gamma, M$ olabilir. $\forall$ için, özdeğişkenin sonuçta serbest olmadığını test eder. Bir aksiyom için @lem:focl-axioms lemmasını kullanır. Testlerde aşağıdaki programların her sonucu `Check` ile denetlenir.

## Kesmeleri kaldırma

::: algorithm alg:focl-eliminate (Kesmelerin elenmesi) {lean="none: planned in math3-lean for a calculus as an inductive type"}
Girdi: $\Gamma$'nın bir türetimi. Çıktı: $\Gamma$'nın kesmesiz bir türetimi.

1. $r$, bir kesme formülünün en büyük rankı olsun. Kesme yoksa türetimi döndürün.
2. Türetimi aksiyomlardan aşağıya doğru dolaşın. Rankı $r$ olan bir $C$ formülü üzerindeki her kesmede, öncüllerin iki türetiminin yerine sonucun bir türetimini koyun. $C$ bir tikel evetlemeyse ya da $\exists$ ile başlıyorsa $C$ ile $\neg C$'nin yerlerini değiştirin. Sonra @lem:focl-reduction ispatındaki gibi $\Gamma, \neg C$'nin türetiminde yukarı çıkın.
3. Adım 1'e gidin.
:::

@lem:focl-reduction ispatı, 2. adımın sona erdiğini ve yalnızca rankı $r$'den küçük kesmeler verdiğini gösterir. Dolayısıyla $r$ azalır ve algoritma sona erer. Girdinin yüksekliği $d$, kesme rankı $\rho$ ise çıktının yüksekliği en çok $2_\rho(d)$'dir. İndirgeme aşağıdadır. `Weaken` ve `Invert`, @lem:focl-inversion lemmasının 1., 3. ve 4. maddeleridir. `avoid` ise bir özdeğişkeni değiştirir:

```go file=examples/F13/cutelim/eliminate.go region=reduce
// Reduce takes derivations of s, c and of s, Not(c), and derives s. It makes only cuts of a rank below the rank of c,
// and the height of the result is at most the sum of the two heights (Lemma lem:focl-reduction).
func Reduce(d, e *Derivation, c *Formula, s Sequent) *Derivation {
    if Axiom(s) {
        return AxOf(s)
    }
    if c.Op == Or || c.Op == Ex {
        return Reduce(e, d, Not(c), s)
    }
    nc := Not(c)
    if c.Rank() == 0 && e.Rule == Ax {
        if d.Rule == Ax {
            return AxOf(s)
        }
        d, e, c, nc = e, d, nc, c
    }
    e = avoid(e, s)
    if e.Rule != Cut && e.Main.Eq(nc) {
        // The last step of e makes nc from a part b of nc. First the cut on c goes up to its premise.
        b := e.minors()[0]
        up := Reduce(Weaken(d, s.Plus(b, c)), Weaken(e.Prem[0], s.Plus(b, nc)), c, s.Plus(b))
        return CutOf(s, Not(b), Invert(d, c, Not(b), e.Term, s.Plus(Not(b))), up)
    }
    f := *e
    f.Seq, f.Prem = s, nil
    for i, m := range e.minors() {
        t := s.Plus(m)
        f.Prem = append(f.Prem, Reduce(Weaken(d, t.Plus(c)), Weaken(e.Prem[i], t.Plus(nc)), c, t))
    }
    return &f
}
```

İlk test ispatta yoktur. Sonuç bir aksiyom olduğunda iş tasarrufu sağlar. Ortadaki durum, `e` türetiminin son adımının $\neg C$'yi yaptığı durum, ispatın 3. durumudur. Orada `up`, eski kesmeyi bir adım yukarıda içerir ve `CutOf` daha küçük formül üzerindeki yeni kesmeyi yapar. Öbür iki fonksiyon rankları dolaşır:

```go file=examples/F13/cutelim/eliminate.go region=eliminate
// Lower removes the cuts of rank r from a derivation whose cuts all have a rank of at most r. A height h becomes at
// most 2 to the power h (Theorem thm:focl-cut-elimination).
func Lower(d *Derivation, r int) *Derivation {
    e := *d
    e.Prem = nil
    for _, p := range d.Prem {
        e.Prem = append(e.Prem, Lower(p, r))
    }
    if d.Rule == Cut && d.Main.Rank() == r {
        return Reduce(e.Prem[0], e.Prem[1], d.Main, d.Seq)
    }
    return &e
}

// Eliminate removes all cuts, the ones of the largest rank first.
func Eliminate(d *Derivation) *Derivation {
    for r := d.CutRank() - 1; r >= 0; r-- {
        d = Lower(d, r)
    }
    return d
}
```

Testler, rastgele türetimlerde yükseklikleri $a + b$ ve $2^d$ sınırlarıyla karşılaştırır ve @sec:focl-lower-bound kısmındaki tabloyu yapar. Süre, aradaki türetimlerin boyutuna bağlıdır. $k = 3$ için bir düzeyin sonunda en çok 901 sekuent vardır.

## Terim arama

::: algorithm alg:focl-herbrand (Bir Herbrand tikel evetlemesi arama) {lean="none: a search that may not end is not a Lean function without a bound"}
Girdi: $A$'sı niceleyicisiz $\exists \vec x \, A$ cümlelerinin sonlu bir $\Gamma$ kümesi ve derinlik için bir $N$ sınırı. Bir $\forall \vec y \, B$ evrensel aksiyomu $\Gamma$'ya $\exists \vec y \, \neg B$ olarak konur. Çıktı: birlikte geçerli olan ve hiçbiri dışarıda bırakılamayan kapalı örneklerin bir listesi ya da $N$ derinliğinin yetmediği cevabı.

1. $k = 0, 1, \dots, N$ için 2-4 arasındaki adımları yapın.
2. Derinliği en çok $k$ olan kapalı terimleri listeleyin. Bir sabitin derinliği $0$'dır.
3. $\Gamma$'daki matrislerin bu terimlerle bütün örneklerini alın ve birlikte geçerli olup olmadıklarını @lem:focl-quantifier-free ile test edin. Değillerse sonraki $k$ ile sürdürün.
4. Kalanlar hâlâ geçerliyse, örnekleri birer birer dışarıda bırakın. Kalanı döndürün.
5. $N$ derinliğinin yetmediği cevabını döndürün.
:::

$\Gamma$ türetilebilirse arama, @thm:focl-herbrand gereğince bir $N$ için bir liste bulur.

```go file=examples/F13/herbrand/herbrand.go region=search
// Search tries the terms of depth 0, 1, ..., limit. It returns a list of instances that is valid together and from
// which no member can be left out. It returns nil when it finds none; then the problem may still have a solution
// with deeper terms.
func Search(p Problem, limit int) []*cutelim.Formula {
    for depth := 0; depth <= limit; depth++ {
        ts := Terms(p.Funcs, depth)
        var s cutelim.Sequent
        for _, f := range p.Gamma {
            s = s.Plus(Instances(f, ts)...)
        }
        if !cutelim.ValidQF(s) {
            continue
        }
        for _, f := range slices.Clone(s) {
            if r := s.Minus(f); cutelim.ValidQF(r) {
                s = r
            }
        }
        return s
    }
    return nil
}
```

Daha çok niceleyicili bir cümle için önce Herbrand normal biçimi alınır. İçici için arama $c$ ve $f(c)$ terimlerini, baştaki soru için @sec:focl-opening kısmındaki iki ikiliyi verir. @sec:focl-lower-bound kısmındaki $G_0, \dots, G_3$ için bir test, $\mathrm{Hyp}_1$'in $1$, $2$, $4$ ve $16$ örneğini ve öbür iki formülün bunlara ait örneklerini alır. Bunlar birlikte geçerlidir ve $\mathrm{Hyp}_1$'in bir örneği eksik olduğunda geçerli değildir.

Hiçbir şeyin dışarıda bırakılamadığı bir listenin en kısa liste olması gerekmez. `Fewest` fonksiyonu tek üyeli bütün listeleri, sonra iki üyelileri dener ve böyle sürdürür. @exr:focl-fewest onu kullanır.

::: check chk:focl-computing
1. `Reduce`, sekuentlerin küme olduğunu nerede kullanır?
2. $c$ sabiti ve $f$ sembolüyle $\exists x \, P(x)$ için arama hiçbir zaman bir liste bulmaz. Program neden yukarıdaki yöntemle bunu sonlu bir süre sonra bildiremez?
3. Bölümün hangi önermesi `Eliminate` fonksiyonunun sona erdiğini güvence altına alır?
:::
