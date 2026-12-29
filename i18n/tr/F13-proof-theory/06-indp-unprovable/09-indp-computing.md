---
title: Hesaplama
source: content/F13-proof-theory/06-indp-unprovable/09-indp-computing.md
source_hash: "0d7357d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün süreçlerini programlamak kolaydır, sonuna kadar çalıştırmak ise umutsuzdur. Programlar ilk adımları, az sayıdaki kısa durumun bütün adımlarını ve sayılar küçük kalmazken küçük kalan ordinalleri gösterir. Her fonksiyonun adım sayısı ve sayıların büyüklüğü için sınırları vardır ve bunlardan birine rastlayınca “çok büyük” cevabını verir. Üç paket vardır: `examples/F13/goodstein`, `examples/F13/hydra` ve `examples/F13/largesets`. Bunlar @sec:onot-computing kısmının kodlarını kullanır. Bu bölümün metinde hesaplanmamış bütün sayıları onların testlerinden gelir.

## Goodstein dizileri

`Ordinal` fonksiyonu $o_b(m)$ kodunu $m$'nin $b$ tabanındaki basamaklarından hesaplar ve üsler için kendini çağırır. `Value` fonksiyonu @eq:indp-value içindeki $v_b(\alpha)$'yı hesaplar. Dizinin bir adımı ikisini de kullanır.

```go file=examples/F13/goodstein/goodstein.go region=sequence
// Sequence returns the terms of the sequence that starts with m in base b. It stops after the term 0. If more than
// steps steps are needed, or a number has more than bits binary digits, it returns the terms so far and ErrTooLarge.
func Sequence(b int, m *big.Int, steps, bits int) ([]Term, error) {
    out := []Term{{b, m, Ordinal(b, m)}}
    for i := 0; ; i++ {
        t := out[i]
        if t.Value.Sign() == 0 {
            return out, nil
        }
        if i == steps {
            return out, ErrTooLarge
        }
        v, err := Value(t.Base+1, t.Code, bits) // the base b becomes b + 1
        if err != nil {
            return out, err
        }
        v.Sub(v, big.NewInt(1))
        out = append(out, Term{t.Base + 1, v, Ordinal(t.Base+1, v)})
    }
}
```

Sayılarla uzağa gidilemez. Ama ikinci bir fonksiyon olan `Next`, yalnızca bir terimin kodunu ve tabanını alır. @lem:indp-step lemmasının limit adımlarını ve ardıl adımını atar. Test, 1'den 299'a kadar bütün $m$ ve 2, 3, 4 tabanları için `Next`'i sayılarla karşılaştırır. Kodun adımda küçüldüğünü ve bütün katsayıların tabandan küçük olduğunu da kontrol eder. @thm:indp-cichon için test, son tabanı Bölüm 5'in `Hardy` fonksiyonuyla karşılaştırır. 2'den 6'ya kadarki tabanlarda $m < 60$ başlangıçlarını alır. Bu 300 diziden 90'ı, en çok 64 bitlik sayılarla 300 adım içinde biter ve 90 durumun hepsinde iki değer uyuşur.

Program, 4'ten başlayan dizinin son tabanını nasıl bulur? Yürümez. $\omega^2$'nin altında bir formül vardır: taban $x$'ten $2x + 1$'e gidince bir $\omega$ terimi tükenir. Demek ki $k$ tane $\omega$ terimi $x$ tabanını $2^k (x + 1) - 1$'e götürür. Bununla test, 23 tabanından, kodu $\omega^2$ olan 402 653 183 tabanına gider. Son tabanı yazmaz. @eq:indp-last-base-four sonucunu veren, sayılar arasındaki iki eşitliği kontrol eder.

## Savaşlar

::: algorithm alg:indp-hydra (Sağdaki başla bir savaş) {lean="none: the program in examples/F13/hydra checks it by tests"}
Girdi: bir $h$ hidrası, bir ilk $s$ aşaması ve bir $L$ sınırı.

1. $n = s$ olsun.
2. $h$ yalnızca bir kökse $n$ değeriyle durun.
3. $n - s = L$ ise “çok büyük” cevabıyla durun.
4. Kökten başlayıp, bir $x$ başına kadar, hep son çocuğa gidin. $p$ onun ebeveyni olsun. $x$'i kaldırın.
5. $p$ kök değilse $q$, $p$'nin ebeveyni olsun. $p$'deki dalın $n$ kopyasını, $q$'da onun yanına koyun.
6. $n$'ye 1 ekleyin ve 2. adıma gidin.
:::

Adım sayısı, değer eksi $s$'dir. @thm:indp-hydra-ends gereğince döngü 3. adım olmadan da biter. Programda bir hidra, dallarının listesidir ve her dal yine bir hidradır. Bir baş, ona götüren yolla verilir.

```go file=examples/F13/hydra/hydra.go region=cut
// Cut returns the hydra after the head at the given path is cut and n copies grow (def:indp-hydra).
func (h Hydra) Cut(path []int, n int) Hydra {
    i := path[0]
    out := append(Hydra{}, h[:i]...)
    switch {
    case len(path) == 1: // the head goes, and the caller makes the copies
    case len(path) == 2: // h is the grandparent: the damaged branch and n copies of it
        damaged := h[i].Cut(path[1:], n)
        for range n + 1 {
            out = append(out, damaged)
        }
    default:
        out = append(out, h[i].Cut(path[1:], n))
    }
    return append(out, h[i+1:]...)
}

// Right returns the path to the head on the right: always the last branch.
func (h Hydra) Right() []int {
    if len(h) == 0 {
        return nil
    }
    return append([]int{len(h) - 1}, h[len(h)-1].Right()...)
}

// Battle cuts the head on the right in each step, from the given stage on, until only the root is left. It returns the
// stage at that moment. The battle may take at most limit steps.
func Battle(h Hydra, stage, limit int) (end int, err error) {
    for ; len(h) > 0; stage++ {
        if limit == 0 {
            return 0, ErrTooLarge
        }
        h = h.Cut(h.Right(), stage)
        limit--
    }
    return stage, nil
}
```

Kopyalar ilk dalın belleğini paylaşır, çünkü bir kesim hiçbir zaman bir dalı değiştirmez, yenisini kurar. Demek ki bir milyon düğümlü bir hidra az bellek kaplayabilir.

Testler, normu en çok 5 olan kodlar, 1'den 4'e kadarki ilk aşamalar ve her savaşın ilk 12 adımı için @eq:indp-right-cut ifadesini kontrol eder. Bunların arasında 200 adım içinde biten 55 savaş için son aşamayı Hardy fonksiyonuyla karşılaştırırlar. Normu en çok 6 olan bütün kodlara da bakarlar. Orada 0'dan 4'e kadar kopyalı her kesim ordinali küçültür ve dallarının sırası başka olan bir hidranın ordinali aynıdır. En kısa ve en uzun savaşların tablosu için bir program, Herkül'ün bütün seçimlerine bakar.

## Görece büyük kümeler

Görece büyük homojen bir kümesi olmayan bütün boyamaları bulmak için sayıları birbiri ardına ekleriz. $y$ sayısı gelince onun bütün küçük sayılarla ikililerini bütün yollarla boyarız. O zaman yalnızca en büyük elemanı $y$ olan kümeler yenidir. Bunlardan biri homojense, en az $m$ elemanı varsa ve görece büyükse bu dalı bırakırız.

```go file=examples/F13/largesets/largesets.go region=search
// Pairs is a colouring of pairs of numbers below 64 with red and blue: the bit x of Pairs[y] says that {x, y} with
// x < y is red.
type Pairs []uint64

// Avoiding visits the colourings of the pairs of the numbers from n to top that have no relatively large set of one
// colour with at least m members. It stops when visit answers false.
func Avoiding(n, top, m int, visit func(Pairs) bool) {
    red, blue := make(Pairs, top+1), make(Pairs, top+1)
    var row func(y int) bool
    row = func(y int) bool { // colour the pairs whose larger member is y, then the later ones
        if y > top {
            return visit(red)
        }
        all := uint64(1)<<y - uint64(1)<<n
        for mask := all; ; mask = (mask - 1) & all {
            red[y], blue[y] = mask, all&^mask
            if !red.large(y, m) && !blue.large(y, m) && !row(y+1) {
                return false
            }
            if mask == 0 {
                return true
            }
        }
    }
    row(n)
}

// large says if some relatively large set with at least m members and the largest member y has all its pairs in c.
func (c Pairs) large(y, m int) bool {
    var grow func(left uint64, least, size int) bool
    grow = func(left uint64, least, size int) bool { // left has the numbers that fit to all members so far
        if size >= max(m, least) {
            return true
        }
        for rest := left; rest != 0; rest &= rest - 1 {
            x := bits.TrailingZeros64(rest) // the next member, below all members so far
            if grow(left&c[x], x, size+1) {
                return true
            }
        }
        return false
    }
    return grow(c[y], y, 1)
}
```

Bu, @ex:indp-small-intervals içindeki sayıları verir: 1'den 5'e kadarki aralık için 12, 2'den 7'ye 24, 2'den 8'e 0 ve 3'ten 9'a 7230. 1'den 5'e ve 2'den 6'ya kadarki aralıklar için ikinci bir program, hiçbir kısayol kullanmadan $2^{10}$ boyamanın hepsini dener ve aynı sayıları bulur. Bu programın arkasında @thm:indp-paris-harrington-true içindeki ağaç vardır. Aramasının bir dalı, kötü boyamalar ağacının bir dalıdır.

@sec:indp-paris-harrington kısmının boyaması için `Difference` ve `Colour` fonksiyonları vardır. Testler @ex:indp-colours içindeki üçlüleri ve @lem:indp-colouring lemmasının sınırını kontrol eder. $d = 1$ ve $n = 2, 3$ için, art arda 24 taban arasındaki, en küçük elemanı $n$'den sonraki ilk 8 tabandan biri olan bütün homojen kümelere bakarlar. $d = 2$ için bunu art arda 14 taban ve ilk 4 tabanla yaparlar. Bu durumlarda sınır geçerlidir. Bu, programın ve işaretlerimizin bir kontrolüdür. @thm:indp-paris-harrington için önemli olan tabanlar erişim dışındadır.

::: check chk:indp-computing

1. `Next` fonksiyonu dizinin sayılarını hiç görmez. Koddan başka neyi bilmesi gerekir?
2. @alg:indp-hydra algoritmasının 5. adımında kopyalar $q$'nun dallarının sol ucuna konursa ne olur? Ordinal etkilenir mi? @eq:indp-right-cut etkilenir mi?
3. 3'ten 9'a kadarki aralık için arama 7230 boyama bulur. 7 sayının ikililerinin toplam kaç boyaması vardır?
:::
