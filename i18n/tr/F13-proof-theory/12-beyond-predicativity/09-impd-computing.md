---
title: "Gösterimlerle hesaplama"
source: content/F13-proof-theory/12-beyond-predicativity/09-impd-computing.md
source_hash: "7c7c5f29"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Omega$ içeren adlar sayılamaz bir ordinalle yapılmıştı. Bir program yalnızca işaretleri görür. İki addan küçük olanı nasıl bulur?

::: algorithm alg:impd-compare (Hangi gösterim daha küçüktür?) {lean="none: planned in math3-lean on the notations as an inductive type"}
Girdi: $a$ ve $b$ gösterimleri. Çıktı: küçük, eşit ya da büyük.

1. İki $s$ ve $t$ terimi farklı olana kadar $a$ ve $b$'nin terimlerini soldan başlayarak gezin.
2. Toplamlardan biri önce biterse küçük olan odur. İkisi de biterse eşittirler.
3. $s$ ve $t$ aynı işaretle başlıyorsa argümanlarını karşılaştırın.
4. $s = \omega^c$ ise ve $t$, $\Omega$ ya da $\psi(d)$ ise $c$'yi $t$ ile karşılaştırın. Öbür durum bunun ayna görüntüsüdür.
5. Biri $\psi(d)$, öbürü $\Omega$ ise $\psi(d)$ daha küçüktür.
:::

Bunlar @def:impd-notation içindeki kurallardır. Bunlarla $\psi(a)$'nın bir gösterim olup olmadığına da karar verebiliriz: $a$'yı, $\psi(b)$'si $K(a)$'da olan her $b$ ile karşılaştırın.

```go file=examples/F13/collapse/collapse.go region=compare
// Compare returns -1, 0 or 1 if a is smaller than b, equal to b or larger than b (alg:impd-compare).
func Compare(a, b Notation) int {
    for i := 0; i < len(a.terms) && i < len(b.terms); i++ {
        if c := compareTerms(a.terms[i], b.terms[i]); c != 0 {
            return c // the first terms that differ decide
        }
    }
    return cmp.Compare(len(a.terms), len(b.terms))
}

// compareTerms compares two terms. Omega and each psi(b) are fixed points of the power of w.
func compareTerms(s, t Term) int {
    switch {
    case s.kind == t.kind:
        return Compare(s.arg, t.arg)
    case s.kind == power:
        return Compare(s.arg, single(t)) // w^a against t = w^t
    case t.kind == power:
        return Compare(single(s), t.arg)
    default:
        return cmp.Compare(s.kind, t.kind) // psi(b) < Omega
    }
}

// Normal tells if psi(a) is a notation: each psi(b) that occurs in a outside of any other psi has b < a.
func Normal(a Notation) bool {
    for _, b := range outer(a) {
        if Compare(b, a) >= 0 {
            return false
        }
    }
    return true
}

// outer returns the arguments b of all psi(b) that occur in a outside of any other psi.
func outer(a Notation) []Notation {
    var list []Notation
    for _, t := range a.terms {
        switch t.kind {
        case psi:
            list = append(list, t.arg)
        case power:
            list = append(list, outer(t.arg)...)
        }
    }
    return list
}
```

Demek ki bir program her boyuttaki gösterimleri sayabilir.

| boyut | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| gösterimler | 1 | 3 | 10 | 38 | 159 | 693 | 3148 | 14 654 |

Boyutu en çok 2 olan 14 gösterim, sıralarıyla, şunlardır:
$$ \begin{gathered} 0, \; 1, \; 2, \; \omega, \; \psi(0), \; \psi(0) + 1, \; \psi(0) \cdot 2, \; \psi(1), \; \psi(\psi(0)), \; \psi(\Omega), \\ \Omega, \; \Omega + 1, \; \Omega + \psi(0), \; \Omega \cdot 2 . \end{gathered} $$
Testler, boyutu 5'e kadar olan 904 gösterimin hepsini sıralar ve her ikiliyi yeniden karşılaştırır. $\Gamma_0$'ın altındaki adlar için ikinci bir test vardır. @thm:impd-psi-values gereğince $\psi(\Omega^\Omega)$'nın altındaki her gösterimin @sec:pdic-codes kısmındaki türden bir kodu vardır. Boyutu 7'ye kadar olanlar 10 985 tanedir ve iki program onları aynı sıraya koyar.

`inductive` paketi aşamaları hesaplar (@def:impd-inductive-definition). Girdisi sonlu bir kural listesidir. Her turda, öncüllerinin hepsi içeride olan sonuçları ekler ve yeni bir şey girmeyene kadar sürdürür. 30'a kadar söylenti için 12 sayı bulur ve en büyükleri olan 28, tur 4'te girer.

::: check chk:impd-computing

1. Boyutu 1 olan üç gösterim hangileridir?
2. $\psi(\Omega)$ ve $\omega^{\psi(1) + 1}$ için @alg:impd-compare adımlarını izleyin.
3. Farklı iki gösterim neden hiçbir zaman “eşit” cevabını almaz?
:::
