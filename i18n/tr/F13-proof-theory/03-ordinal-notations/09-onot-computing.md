---
title: Hesaplama
source: content/F13-proof-theory/03-ordinal-notations/09-onot-computing.md
source_hash: "a716d30c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

`ordinals` paketi bu bölümün kodlarını içerir ve Bölüm 4-6'nın programları onu kullanır. Bir kod, üslerinin listesi olarak saklanır: `type Code []Code`. Demek ki $0$ boş listedir, `Pow(a)` $\omega^a$'dır ve `Nat(n)` $n$ sayısıdır.

## Karşılaştırma

Bu, kelimesi kelimesine @alg:onot-compare algoritmasıdır:

```go file=examples/F13/ordinals/code.go region=compare
// Compare returns -1, 0 or 1 if a is smaller than b, equal to b or larger than b (alg:onot-compare).
func Compare(a, b Code) int {
    for i := 0; i < len(a) && i < len(b); i++ {
        if c := Compare(a[i], b[i]); c != 0 {
            return c // the first exponents that differ decide
        }
    }
    return cmp.Compare(len(a), len(b)) // one sum continues the other
}
```

Bu tipin, $1 + \omega$ gibi, kod olmayan değerleri de vardır. Bunları `IsCode` fonksiyonu bulur. İşlem fonksiyonları kod bekler ve kod döndürür.

## İşlemler

::: algorithm alg:onot-arithmetic (Kodların aritmetiği) {lean="none: planned in math3-lean with an own type of codes"}
Girdi: üsleri $\alpha_1, \dots, \alpha_k$ ve $\beta_1, \dots, \beta_l$ olan $\alpha$ ve $\beta$ kodları ve bir $n$ sayısı.

1. *Doğal toplam* $\alpha \oplus \beta$: iki listede de terim oldukça, birinci iki terimden büyük olanını sonucun sonuna taşıyın. Sonra geri kalanı ekleyin.
2. *Olağan toplam* $\alpha + \beta$: $\beta = 0$ ise $\alpha$'yı döndürün. Değilse $\alpha$'nın sonundan $\alpha_i < \beta_1$ olan bütün terimleri silin ve $\beta$'nın terimlerini ekleyin.
3. *Olağan çarpım* $\alpha \cdot \beta$: $\alpha = 0$ ise $0$ döndürün. Değilse $0$ ile başlayın. $j = 1, \dots, l$ için, ikisini de adım 2 ile yapmak üzere, $\beta_j = 0$ ise $\alpha$, $\beta_j > 0$ ise $\omega^{\alpha_1 + \beta_j}$ ekleyin.
4. *Norm* $N(\alpha)$: $k + N(\alpha_1) + \dots + N(\alpha_k)$ döndürün.
5. *Adım* $\alpha[n]$: $\alpha = 0$ ise $0$ döndürün. $\alpha_k = 0$ ise son terimi silin. $\alpha_k$ bir $\eta + 1$ ardılıysa son terimin yerine $n + 1$ tane $\omega^\eta$ terimi koyun. $\alpha_k$ bir limitse son terimin yerine $\omega^{\alpha_k[n]}$ koyun.
:::

Adım 1 doğrudur, çünkü iki sıralı listenin birleştirilmesidir. Adım 2, @eq:onot-ordinary-sum eşitliğidir. Adım 3, çarpmanın sağdaki bir toplam üzerine dağıldığını (@prop:oar-mul-laws içindeki madde 3) ve bir kuvvetle çarpımı, yani @lem:oar-normal-arith lemmasını kullanır. Adım 5, @def:onot-fundamental-sequence tanımıdır ve kodu kısadır:

```go file=examples/F13/ordinals/walk.go region=walk
// At returns a[n], the n-th member of the fundamental sequence of a limit a (def:onot-fundamental-sequence).
func At(a Code, n int) Code {
    k := len(a) - 1
    front, e := a[:k], a[k] // a = front + w^e
    if IsSucc(e) {
        return join(front, repeat(e[:len(e)-1], n+1))
    }
    return join(front, Pow(At(e, n)))
}

// Step goes one step down with the number n: from b+1 to b, and from a limit a to a[n]. The code 0 has no step, and Step
// returns it again.
func Step(a Code, n int) Code {
    switch {
    case IsSucc(a):
        return a[:len(a)-1]
    case IsLimit(a):
        return At(a, n)
    }
    return a
}

// Walk returns the walk down from a with the number n: a, its step, the next step, and so on to 0. It ends early after
// limit steps, since many walks are too long for any machine.
func Walk(a Code, n, limit int) []Code {
    w := []Code{a}
    for len(a) > 0 && len(w) <= limit {
        a = Step(a, n)
        w = append(w, a)
    }
    return w
}
```

Pakette daha fazlası vardır: @exr:onot-two-power içindeki $2^\alpha$ kuvvetleri için `Exp2`, @exr:onot-natural-product içindeki çarpım için `Otimes` ve @eq:onot-number içindeki kod numarası için `Number`.

## Normu verilen bütün kodlar

Normu $n \ge 1$ olan bir kodun, $N(\xi) + N(\rho) = n - 1$ olmak üzere bir birinci terimi $\omega^\xi$ ve bir geri kalanı $\rho$ vardır. Demek ki $0, \dots, n - 1$ normlarının listeleri $n$'nin listesini verir: Normları uygun her $\xi, \rho$ ikilisini alın ve $\rho = 0$ ise ya da $\xi$ en az $\rho$'nun birinci üssü kadarsa onu tutun. `Codes` fonksiyonu bunu yapar ve sonucu sıralar. @sec:onot-norm kısmındaki sayıları verir. Bir test bunları, kod kullanmayan bir köklü ağaç formülüyle karşılaştırır.

Testler bu listeleri örnek kaynağı olarak kullanır. Normu en çok 4 olan kodların bütün üçlüleri için @prop:onot-natural-sum içindeki madde 1-3'ün yasalarını kontrol ederler. Normu en çok 5 olan bütün ikililer için @lem:onot-norm-step içindeki madde 2'yi, en çok 200 adımlık yürüyüşler için de madde 3'ü kontrol ederler. Böyle bir test, bir ispata başlamadan önce iyi bir alışkanlıktır. Bir sınırın çok zayıf olduğunu hemen gösterir: $N(\beta) \le n$ yerine $N(\beta) \le n + 2$ alınırsa lemmadaki madde 2 daha $\beta = 2$, $\lambda = \omega$ ve $n = 0$ için geçersiz olur, çünkü $\omega[0] = 1$'dir.

::: check chk:onot-computing

1. `Compare` fonksiyonunu $\omega^2 + 1$ ve $\omega^2 + \omega$ için adım adım izleyin. Kaç çağrı vardır?
2. İşlemlerin hangileri kodların karşılaştırılmasını gerektirir, hangileri gerektirmez?
3. $(\omega + 1) \cdot (\omega + 2)$ çarpımını @alg:onot-arithmetic içindeki adım 3 ile yapın.
:::
