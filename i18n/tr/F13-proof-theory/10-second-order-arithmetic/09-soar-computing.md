---
title: Hesaplama
source: content/F13-proof-theory/10-second-order-arithmetic/09-soar-computing.md
source_hash: "3877ffa5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:soar-opening kısmındaki dizi hesaplanabilirdir, limiti değildir. İlk aşamalar hesaplanırsa ne görülür? Programlar `examples/F13/secondorder` içindedir. Bütün sayılar kesin kesirlerdir.

## Toplamlar ve limitin söylediği

::: algorithm alg:soar-specker (Toplamlar ve limitten bir karar) {lean="none: the program in examples/F13/secondorder checks it by tests"}
Girdi: numaralanmış bir program dili, bir $e$ sayısı, toplamların $c$ limiti için $|c - q| \le 2^{-e - 3}$ olan bir $q$ rasyonel sayısı ve bir en büyük aşama. Çıktı: $e$ programının $e$ girdisinde durup durmadığı.

1. $s = e, e + 1, e + 2, \dots$ için $c_s$'yi hesaplayın (@eq:soar-specker): $0, \dots, s$ programlarını kendi numaraları üzerinde $s$ adım çalıştırın.
2. $c_s \ge q - 2^{-e - 2}$ olan ilk $s$'de durun. Daha önce en büyük aşamaya ulaşılırsa bir hata verin.
3. $e$ programı en çok $s$ adımda durduysa “evet”, durmadıysa “hayır” cevabını verin.
:::

@prop:soar-specker önermesinin ispatı cevabın doğru olduğunu gösterir. Dil, $e$ numaralı programı $e$ girdisinde birkaç adım çalıştırabilen ve durup durmadığını söyleyebilen herhangi bir şeydir.

```go file=examples/F13/secondorder/sum.go region=sum
// Sum is c_s: the sum of 2^(-e-1) over the programs e <= s that halt on e
// within s steps.
func Sum(l Language, s int) *big.Rat {
    must(l != nil && s >= 0, "no language, or the stage %d", s)
    c := new(big.Rat)
    for e := 0; e <= s; e++ {
        if _, halted := l.Run(e, s); halted {
            c.Add(c, pow(e+1))
        }
    }
    return c
}
```

```go file=examples/F13/secondorder/sum.go region=decide
// Decide says if program e halts on e. It needs a rational number q with
// |c - q| <= 2^(-e-3), where c is the limit of the sums. The stage is the
// one at which it stops. If limit is below e, no stage is tried and the
// answer is ErrLimit.
func Decide(l Language, e int, q *big.Rat, limit int) (halts bool, stage int, err error) {
    must(l != nil && e >= 0 && q != nil, "no language, no number, or program %d", e)
    low := new(big.Rat).Sub(q, pow(e+2))
    for s := e; s <= limit; s++ {
        if Sum(l, s).Cmp(low) >= 0 {
            _, halts = l.Run(e, s)
            return halts, s, nil
        }
    }
    return false, limit, ErrLimit
}
```

@ex:soar-eight-programs içindeki tablo ve $q = \frac{45}{64}$ sayısı için `Decide`, 3. aşamada program 1'in durmadığını bulur. Program, $q$'nun nereden geldiğini bilmez. Gerçek bir dil için hiç kimse ona her $e$ için doğru $q$'yu veremez.

## F5'in yazmaç programları

F5'teki numaralama (@prop:rgm-numbering) *her* sayıya bir program verir. Demek ki toplamda yalnızca bir programın durmadığı yerde boşluk vardır, bir sayının anlamsız olduğu yerde değil. İlk boşluk geç gelir: 0'dan 21'e kadar olan programlar en çok 3 adımda durur ve $c_{21} = 1 - 2^{-22}$'dir. Program 22 durmaz.

Bunu nereden biliyoruz? Bir programın 1000 adım içinde durmamış olması bir ispat değildir. Bir sayı tablosunda “henüz değil” ile “hiçbir zaman” aynı görünür. 0'dan 373'e kadar olan programlar arasında, en çok 3 adımda durmayan 36 program vardır. Bunların 35'inde çalışma, aynı satırla ve aynı yazmaçlarla, önceki bir duruma geri döner, dolayısıyla sonsuza kadar döner. Geriye kalan, program 348'dir. Yazmaç 1'e 1 ekler ve sonra geri döner, tekrar tekrar. Hiçbir durum iki kez gelmez, ama programı okuyabilir ve hiç durmadığını görebiliriz. Demek ki 36'nın her biri için bir gerekçemiz vardır. @thm:halt-halting gereğince hiçbir program, bütün programlar için bir gerekçe olup olmadığını bulmaz. Program 374 de bir uyarıdır. Her turda iki adımla kendi numarasını 0'a kadar geri sayar ve ancak 749 adımdan sonra durur.

## Bir düzeye kadar ağaç

```go file=examples/F13/secondorder/tree.go region=kleene
// Kleene is the tree of the text. A node of length n decides, for each
// program e < n, on which side e is. It must be 1 if program e halts within n
// steps with output 0, and 0 if program e halts within n steps with output 1.
func Kleene(l Language) Tree {
    must(l != nil, "no language")
    return func(node string) bool {
        digits(node)
        n := len(node)
        for e := range n {
            out, halted := l.Run(e, n)
            if halted && (out == 0 && node[e] != '1' || out == 1 && node[e] != '0') {
                return false
            }
        }
        return true
    }
}
```

`Level` bir düzeyin düğümlerini listeler. En çok $n$ basamaklı bir dizginin, başlangıç dilimlerinden biri olmadan bulunduğu bir kümeyi reddeder. $n$. düzeyin yukarısına bakmaz. `Alive`, $n$. düzeyin, daha yüksek bir $m$ düzeyinde uzantısı olan düğümlerini verir. Tablo için, 6. düzeyden bakılırsa 5. düzeyin sekiz düğümünün hepsi canlıdır. 7. düzeyden bakılırsa yalnızca 00110, 00111, 01110 ve 01111 canlıdır. Demek ki cevap $m$'ye bağlıdır ve program hiçbir $m$ için bir düğümün bir yol üzerinde olduğunu söyleyemez.

Yazmaç programları için ağaç başta incedir: 0'dan 9'a kadar olan düzeylerin her birinde bir, 10, 11 ve 12. düzeylerde iki düğüm vardır. İlk programların, program 9 dışında hepsi 0 ya da 1 çıktısıyla durur. Program 9'un çıktısı 2'dir ve basamağı serbesttir.

::: check chk:soar-computing

1. `Decide`, çağırandan, hiçbir programın hesaplayamadığı neyi ister?
2. 1000 adımlık bir çalışma sona ermedi. Neyi göstermiş oldunuz?
3. 5. düzeyin bir düğümünün 100. düzeyde bir uzantısı var. Düğüm bir yol üzerinde midir?
:::
