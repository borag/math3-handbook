---
title: Hesaplama
source: content/F13-proof-theory/05-provably-total/09-ptot-computing.md
source_hash: "65184b58"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayar böyle büyüyen fonksiyonlar hakkında bir şey söyleyebilir mi? Değerleri hakkında pek söyleyemez. Ama adımlar basittir ve küçük argümanlar için onları izleyebiliriz. `examples/F13/fastgrowing` paketinde iki hiyerarşi, en uzun denetimli diziler ve yanlışlar yolu vardır. Paket @sec:onot-computing kısmının kodlarını ve @sec:gent-computing kısmının adlarını kullanır. Bu bölümün metinde hesaplanmamış bütün sayıları onun testlerinden gelir.

## Hiyerarşiler

::: algorithm alg:ptot-hierarchy (Sınırlı Hardy yürüyüşü) {lean="none: the program in examples/F13/fastgrowing checks it by tests"}
Girdi: bir $\alpha$ kodu, bir $n$ sayısı ve bir $L$ sınırı. $F_\alpha(n)$'yi hesaplamak için $\alpha$ yerine $\omega^\alpha$ koduyla başlayın.

1. $a = \alpha$, $m = n$ ve $i = 0$ olsun.
2. $a = 0$ ise $m$ değeriyle durun.
3. $i$ ile $a$'nın terim sayısının toplamı $L$'den büyükse “çok büyük” cevabıyla durun.
4. $a = b + 1$ ise $(a, m)$ yerine $(b, m + 1)$ koyun. $a$ bir limitse $a$ yerine $a[m]$ koyun. $i$'ye 1 ekleyin ve 2. adıma gidin.
:::

@thm:ptot-hardy gereğince elde edilen bir $m$ değeri doğru değerdir. 3. adımda durabiliriz, çünkü her terim en az bir adım daha gerektirir. “Çok büyük” cevabı, yürüyüşün $L$'den fazla adımı olduğu anlamına gelir. Yürüyüşün sonsuz olduğunu söylemez, olmadığını da biliyoruz. 3. adım belleği de korur. $\omega^\omega[m]$ kodu kısadır, ama $\omega^3[m]$'nin $m + 1$ terimi vardır ve bir sınır olmazsa böyle bir kod belleği bir adımda doldurabilir.

```go file=examples/F13/fastgrowing/hierarchy.go region=hardy
// A State is a pair of a code and a number. The walk of Hardy goes from one state to the next.
type State struct {
    A Code
    N int
}

// Next is one step: from b+1 to b, and the number grows by 1; or from a limit a to a[n] with the same number n.
func (s State) Next() State {
    if ordinals.IsSucc(s.A) {
        return State{s.A[:len(s.A)-1], s.N + 1}
    }
    return State{ordinals.Step(s.A, s.N), s.N}
}

// Hardy returns H_a(n) of the hierarchy of Hardy (def:ptot-hardy) and the number of steps of the walk from (a, n) to the
// code 0. It answers ErrTooLarge if there are more than limit steps.
func Hardy(a Code, n, limit int) (value, steps int, err error) {
    s := State{a, n}
    for len(s.A) > 0 {
        if steps+len(s.A) > limit { // each term needs a step
            return 0, steps, ErrTooLarge
        }
        s = s.Next()
        steps++
    }
    return s.N, steps, nil
}
```

Yürüyüş en az $F_\alpha(n) - n$ adım gerektirir, bu yüzden yalnızca küçük değerlere ulaşır. Daha büyükler için `Fast` fonksiyonu $F_0$, $F_1$ ve $F_2$'nin formüllerini kullanır, $F_3$ için de $F_2$'yi yineler. Sayılar herhangi bir uzunlukta tam sayılardır ve sınır, ikili basamakların sayısıdır.

```go file=examples/F13/fastgrowing/hierarchy.go region=fast
// Fast returns F_a(n) of the fast-growing hierarchy (def:ptot-fast-growing) if this number has at most bits binary
// digits, and ErrTooLarge if it has more.
func Fast(a Code, n *big.Int, bits int) (*big.Int, error) {
    switch {
    case len(a) == 0: // F_0(n) = n + 1
        return fit(new(big.Int).Add(n, one), bits)
    case ordinals.Equal(a, ordinals.One): // F_1(n) = 2n + 1
        return fit(new(big.Int).Add(new(big.Int).Lsh(n, 1), one), bits)
    case ordinals.Equal(a, codeTwo): // F_2(n) = 2^(n+1) (n+1) - 1
        m := new(big.Int).Add(n, one)
        if !m.IsInt64() || m.Int64() >= int64(bits) {
            return nil, ErrTooLarge
        }
        return fit(m.Sub(m.Lsh(m, uint(m.Int64())), one), bits)
    case n.Sign() == 0: // F_a(0) = 1 for each a
        return big.NewInt(1), nil
    case ordinals.Equal(a, ordinals.Omega) && n.Cmp(two) <= 0: // F_ω(n) = F_{n+1}(n)
        return Fast(ordinals.At(a, int(n.Int64())), n, bits)
    case ordinals.Equal(a, ordinals.Nat(3)) && n.Cmp(two) <= 0: // n + 1 repetitions of F_2
        v, err := n, error(nil)
        for i := int64(0); i <= n.Int64() && err == nil; i++ {
            v, err = Fast(codeTwo, v, bits)
        }
        return v, err
    }
    return nil, ErrTooLarge // the value is at least F_3(3), and this has more than 2^69 binary digits
}

// fit returns v if it has at most bits binary digits.
func fit(v *big.Int, bits int) (*big.Int, error) {
    if v.BitLen() > bits {
        return nil, ErrTooLarge
    }
    return v, nil
}
```

Testler neleri kapsar? Normu en çok 5 olan kodlar için $F_\alpha(n)$'yi hesaplamanın üç yolunu karşılaştırırlar: `Fast` fonksiyonu, tanımın üç denklemi ve $\omega^\alpha$'dan başlayan Hardy yürüyüşü. Sonlu $\alpha$ için $n \le 13$, öbür kodlar için $n \le 3$ ve sınır olarak 5000 denklemle, karşılaştırılacak 73 $(\alpha, n)$ ikilisi vardır. Üç yolun hepsi bunların tümünde uyuşur. Normu en çok 6 olan $\alpha \ge 3$ kodları için, $1 \le n \le 2$ olan yalnızca dört değerin en çok $2^{30}$ ikili basamağı vardır: $F_3(1)$, $F_3(2)$, $F_\omega(1)$ ve $F_\omega(2)$. Program $F_3(2)$'yi bütün basamaklarıyla hesaplar ve @eq:ptot-f3-of-2 ile karşılaştırır.

Bu, hiyerarşinin çok küçük bir parçasıdır. @thm:ptot-domination teoreminin testi, normu en çok 5 olan kodları, $n \le 8$'i ve en çok 5000 ikili basamaklı değerleri alır. Geriye 28 karşılaştırma kalır. $\alpha \ge \omega + 1$ ve $n \ge 1$ için hiçbir test $F_\alpha$'nın bir değerine dokunmaz. Bir bilgisayarın yardım ettiği yer $F_\alpha$'nın tablosu değildir. Bilgisayar yürüyüşlerde yardım eder.

## En uzun yürüyüşler

En uzun denetimli dizi, her adımda izin verilen en büyük kodu alır. Bu yüzden $N(b) \le m$ olan en büyük $b < a$ kodunu bulan bir fonksiyona ihtiyacımız vardır. Bu fonksiyon $a$'nın olabildiğince çok terimini korur, sonraki üssü küçültür ve bütçenin geri kalanını sığan en büyük terimlerle doldurur.

```go file=examples/F13/fastgrowing/controlled.go region=controlled
// Below returns the largest code b < a with a norm of at most m. The code a is not 0.
func Below(a Code, m int) Code {
    for k := len(a) - 1; ; k-- { // keep the first k terms, and make the next exponent smaller
        front := a[:k:k]
        r := m - ordinals.Norm(front)
        switch {
        case r < 0:
            continue
        case r == 0 || len(a[k]) == 0:
            return front
        }
        return append(front, fill(Below(a[k], r-1), r)...)
    }
}

// fill returns the largest code with the first exponent e and a norm of at most r, where N(e) < r.
func fill(e Code, r int) Code {
    c := Code{e}
    for r -= 1 + ordinals.Norm(e); r > 0; r -= 1 + ordinals.Norm(e) {
        if ordinals.Norm(e) >= r {
            e = Below(e, r-1)
        }
        c = append(c, e)
    }
    return c
}

// Longest returns the longest sequence a > a_1 > a_2 > ... > a_l such that the norm of a_i is at most g(g(...g(n))) with i
// signs g (def:ptot-controlled). Each member is the largest one that is allowed. It gives up with ErrTooLarge if l is
// more than limit.
func Longest(a Code, g func(int) int, n, limit int) ([]Code, error) {
    var s []Code
    for len(a) > 0 {
        if len(s) == limit {
            return s, ErrTooLarge
        }
        n = min(g(n), limit+1) // a larger bound for the norm changes nothing below the limit
        a = Below(a, n)
        s = append(s, a)
    }
    return s, nil
}
```

Test, `Below`'u, normu en çok 6 olan bütün kodlarda yapılan bir aramayla karşılaştırır. `Longest`'ı da, normu en çok 5 olan başlangıçlar, $g(x) = x + 1$ fonksiyonu ve $n = 0, 1$ için, bütün denetimli dizilerde yapılan bir aramayla karşılaştırır. Daha büyük $n$ için bakılacak dizilerin sayısı çok fazladır ve @sec:ptot-controlled kısmının argümanına güveniriz.

$g(x) = x + 1$ ve $n = 2$ için $\omega^2$'den ve $\omega^\omega$'dan başlayan dizilere bakın:
$$ \begin{aligned} & \omega^2 > \omega + 1 > \omega > 5 > 4 > \dots > 0 , \\ & \omega^\omega > \omega^2 > \omega \cdot 2 > \omega + 3 > \omega + 2 > \omega + 1 > \omega > 9 > 8 > \dots > 0 . \end{aligned} $$
İlkinin 8, ikincisinin 16 elemanı vardır. $\omega^\omega$ ile 3 bütçesi $\omega^2$ için yeter, bu kod ise $\omega^2$'den küçük değildir. İkinci dizi $\omega$'nın üstündeki kodlardan aşağı inerken bütçe büyür ve böylece bir sayıya sıçrayış daha büyük olur. $\omega^\omega + 1$ başlangıcı için ilk eleman $\omega^\omega$'dır ve ondan ayrıldığımızda bütçe bir fazladır. Uzunluk 16'dan 184'e çıkar.

$g$ daha hızlıysa ne olur? $g(x) = 2x + 2$ ile, $\omega \cdot 2$'den başlayan, $n = 1$ için en uzun dizinin 50 elemanı vardır; $g(x) = x + 1$ ile 5 elemanı vardır. @thm:ptot-controlled gereğince ilkel özyinelemeli bir $g$ seçimi sınırdaki $\beta$ kodunu değiştirir, ama $\beta$, $\varepsilon_0$'ın altında kalır.

## Yanlışlar yolu

Son fonksiyon, @lem:ptot-false-path lemmasının yanlışlar yolunu izler. Adlar, son kuralları ve parçaları Bölüm 4'ün paketinden gelir.

```go file=examples/F13/fastgrowing/falsepath.go region=falsepath
// FalsePath goes up from a name h without cuts whose last sequent has the formula goal = ∃y A(y), where A has only
// bounded quantifiers, and else only false formulas with bounded quantifiers. At each rule it takes a premise with the
// same property. It stops at the first step for ∃ with a number k such that A(k) is true, and returns the names on the
// path and k (lem:ptot-false-path). It gives up with ErrTooLarge after limit steps.
func FalsePath(h *om.Name, goal *om.Formula, limit int) (path []*om.Name, k int, err error) {
    path = append(path, h)
    for range limit {
        r, n := h.Rule(), 0
        switch r.Kind {
        case om.ExR:
            if r.Main.Eq(goal) && om.Test(Instance(goal, r.K)) {
                return path, r.K, nil
            }
        case om.AndR:
            if om.Test(r.Main.A) {
                n = 1 // the first part is true, so the second one is false
            }
        case om.AllR:
            n, _ = om.Witness(cutelim.Not(r.Main)) // the least n with a false instance
        }
        h = h.Part(n)
        path = append(path, h)
    }
    return path, 0, ErrTooLarge
}
```

Test her adda lemmanın değişmezini kontrol eder: ordinal bir öncekinden küçüktür ve hedef dışındaki bütün formüller yanlıştır. Bunu, $0, 1, \dots, 6$ girdileriyle @ex:ptot-half içindeki teorem için ve @ex:ptot-ladder içindeki merdiven için yapar. Bunlar iki küçük teoremdir. $\mathsf{PA}$ içindeki öbür bütün ispatlar için elimizde lemma vardır.

Yanlışlar yolu, bir ispattan çıkan bir programdır. Bu, daha geniş bir konunun örüntüsüdür: Bölüm 7, ispatları başka bir yöntemle programlara çevirir.

::: check chk:ptot-computing

1. `Hardy`, $\omega^3$, $n = 2$ ve 5000 sınırı için “çok büyük” cevabını verir. Bu cevaptan $F_3(2)$ hakkında ne bilirsiniz?
2. @alg:ptot-hierarchy algoritmasının 3. adımında $a$'nın terimlerini sayarız. Her terimin kendine ait bir adım gerektirmesi neden doğrudur?
3. $\omega^2$'den küçük olup normu en çok 5 olan en büyük kodu, önce elle, sonra `Below`'un kuralıyla hesaplayın.
4. @ex:ptot-half içinde $n = 6$ için yanlışlar yolunda 119 ad vardır. $y = 0, 1, 2, \dots$ değerlerini test eden bir döngü dört test gerektirir. Neden uzun yolu inceliyoruz?
:::
