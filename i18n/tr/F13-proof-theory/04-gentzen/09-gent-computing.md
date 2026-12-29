---
title: Adlarla hesaplama
source: content/F13-proof-theory/04-gentzen/09-gent-computing.md
source_hash: "45637823"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Adların tanımı zaten bir programdır. `examples/F13/omegaproofs` paketi onu içerir ve Kısım 4.8'in tabloları ile sayıları bu paketin testlerinden gelir. Formüller ve sonlu türetimler @sec:focl-computing kısmındaki paketinkilerdir, kodlar ise @sec:onot-computing kısmındakilerdir.

## Algoritma

::: algorithm alg:gent-names (Sonsuz dallı bir türetimde yürüyüş) {lean="none: the program in examples/F13/omegaproofs checks it by tests"}
Girdi: bir $h$ adı, adım sayısı için bir sınır ve her kuralın bir öncülünü seçmenin bir yolu.

1. @def:gent-names içindeki maddelerle, $h$ ifadesi üzerinde özyinelemeyle $r = \operatorname{rule}(h)$'yi hesaplayın.
2. $r$ bir aksiyomsa durun.
3. $r$'nin bir $n$ öncülünü seçin: bir öncülü olan kural için yalnızca 0, iki öncülü olan için 0 ya da 1, ω-kuralı için herhangi bir sayı.
4. $h$'nin yerine $h[n]$ koyun. Son sekuentini, ordinalini ve $c$ sayısını hesaplayın. Sınıra ulaşılmadıysa adım 1'e gidin.
:::

@thm:gent-names gereğince yürüyüşte ordinaller azalır ve kodlar iyi sıralıdır. Demek ki yürüyüş sınır olmadan da bir aksiyomda biter. Sonsuz sayıda dalı olabilen bir ağaçtan geçer ve dallardan yalnızca birine bakar.

Üç işlem, başka adlardan bir ad yapar. Program her adla birlikte son sekuenti, ordinali ve $c$ sayısını (`rank` adıyla) saklar.

```go file=examples/F13/omegaproofs/name.go region=operations
// Invert puts the sign of inversion on h. It replaces c = ∀x B in the last sequent by B(k), and c = B_0 ∧ B_1 by B_k.
func Invert(c *Formula, k int, h *Name) *Name {
    return &Name{Kind: Inv, F: c, K: k, Sub: []*Name{h}, end: h.end.Minus(c).Plus(minor(c, k)), ord: h.ord,
        rank: h.rank}
}

// Reduce puts the sign of reduction on names h and g for sequents with c and ¬c. It exchanges them if needed, so that c
// is a conjunction, a formula ∀x B, a true literal or a formula X(n).
func Reduce(c *Formula, h, g *Name) *Name {
    n := cutelim.Not(c)
    if c.Op == cutelim.Or || c.Op == cutelim.Ex || TrueLit(n) || c.Op == cutelim.Lit && c.Rel == "X" && c.Neg {
        c, h, g = n, g, h
    }
    return &Name{Kind: Red, F: c, Sub: []*Name{h, g}, end: joined(c, h, g), ord: ordinals.Oplus(h.ord, g.ord),
        rank: max(h.rank, g.rank, c.Rank())}
}

// Eliminate puts the sign of elimination on h. It lowers the rank of each cut.
func Eliminate(h *Name) *Name {
    return &Name{Kind: Elim, Sub: []*Name{h}, end: h.end, ord: ordinals.Pow(h.ord), rank: max(h.rank-1, 0)}
}
```

Son kural ve parçalar, (a)-(d) durumlarını ve $\mathsf{I}$ ile $\mathsf{E}$'nin maddelerini kelimesi kelimesine izler.

```go file=examples/F13/omegaproofs/part.go region=rule
// Rule is the last rule of the derivation with the name h.
func (h *Name) Rule() Rule {
    switch h.Kind {
    case Inv:
        r := h.Sub[0].Rule()
        if r.uses(h.F) {
            return Rule{Kind: RepR}
        }
        return r
    case Red:
        if IsAxiom(h.end) {
            return Rule{Kind: AxR}
        }
        switch r := h.Sub[1].Rule(); {
        case r.uses(cutelim.Not(h.F)):
            return Rule{Kind: CutR, Main: minor(h.F, r.K)}
        case r.Kind == AxR:
            return h.Sub[0].Rule()
        default:
            return r
        }
    case Elim:
        r := h.Sub[0].Rule()
        if r.Kind == CutR {
            return Rule{Kind: RepR}
        }
        return r
    }
    return h.ownRule()
}

// Part is the name of the premise number n of h.
func (h *Name) Part(n int) *Name {
    switch h.Kind {
    case Inv:
        if r := h.Sub[0].Rule(); r.uses(h.F) {
            n = h.K
        }
        return Invert(h.F, h.K, h.Sub[0].Part(n))
    case Red:
        c, h0, h1 := h.F, h.Sub[0], h.Sub[1]
        switch r := h1.Rule(); {
        case r.uses(cutelim.Not(c)) && n == 0:
            return Invert(c, r.K, h0)
        case r.uses(cutelim.Not(c)):
            return Reduce(c, h0, h1.Part(0))
        case r.Kind == AxR:
            return h0.Part(n)
        default:
            return Reduce(c, h0, h1.Part(n))
        }
    case Elim:
        g := h.Sub[0]
        if r := g.Rule(); r.Kind == CutR {
            return Reduce(r.Main, Eliminate(g.Part(0)), Eliminate(g.Part(1)))
        }
        return Eliminate(g.Part(n))
    }
    return h.ownPart(n)
}

// uses says whether r is a logical rule with the main formula f.
func (r Rule) uses(f *Formula) bool { return r.Kind != CutR && r.Main != nil && r.Main.Eq(f) }
```

`Path` fonksiyonu @alg:gent-names içindeki yürüyüştür. @eq:gent-small-name içindeki `Small(3)` adı ve iki $\mathsf{E}$ işaretiyle @ex:gent-names içindeki on satırı verir.

## Aritmetiğin bir teoremi

Pakette @ex:gent-embedding içindeki, aksiyomlar üzerinde üç kesmesi olan $\forall x \, (0 + x = x)$ ispatı da vardır. Adının ordinali $\omega + 7$'dir ve $c = 5$'tir. Beş $\mathsf{E}$ işareti kesmesiz bir ad verir ve onun ordinali, tepesinde $\omega + 7$ bulunan, $\omega$'nın beş kuvvetinden oluşan bir kuledir. Bu addan başlayan yürüyüş 8 yinelemeyle başlar. Sonra esas formülü $\forall x \, (0 + x = x)$ olan ω-kuralı gelir. 5 numaralı öncülü seçersek sonraki sekuent $\bar{5} = \bar{5}$'i içerir ve bir aksiyomdur. Demek ki program, yinelemeler dışında, @ex:gent-left-identity içindeki yüksekliği 1 olan türetimi yeniden bulur. Onu tümevarımlı ispattan hesaplamıştır.

Testler @thm:gent-names hakkında ne söyler? Bir test, 50 addan başlayan 1000 rastgele yol boyunca yürür. Adlardan biri ordinali $\omega + 7$ olan addır, ikisi @eq:gent-small-name içindeki gibi küçük adlardır, öbürlerinde ise rankı en çok 4 olan rastgele formüller üzerinde kesmeler vardır. Her iki yoldan biri, bütün kesmeler elendikten sonra başlar. Her ω-kuralının öncülü 0'dan 5'e kadar rastgele bir sayıdır. Test her adımda teoremin üç maddesini kontrol eder. Kesmesiz yollarda ayrıca hiçbir kuralın kesme olmadığını ve her formülün ilk sekuentin bir alt formülü olduğunu kontrol eder. Burada bir $B(n)$ örneği, $\forall x \, B(x)$'in ve $\exists x \, B(x)$'in bir alt formülü sayılır. Başka bir test, $\mathsf{Q}$'nun sekiz aksiyomunun türetimlerini her ω-kuralının 0-7 numaralı öncülleri için kontrol eder. $\mathsf{T}(A)$ için program bir tanığı yalnızca formüldeki en büyük sayıya kadar arar ve bu, $\mathsf{Q}$ aksiyomları için doğrudur, ama her formül için doğru değildir. Testler daha büyük sayılar ya da başka adlar hakkında hiçbir şey söylemez. Onlar için ispat elimizdedir.

::: check chk:gent-computing

1. `Rule` fonksiyonunun hangi satırları indirgemenin (c) durumudur?
2. $\bar{0} = \bar{1}$ için kesmesiz bir addan başlayan yürüyüş neden hiçbir zaman adım 2'ye bir aksiyomla gelmez?
3. `Part` fonksiyonu `Rule` fonksiyonunu yalnızca daha küçük ifadeler için çağırır. `Red` durumundaki hangi çağrı bunu gösterir?
:::
