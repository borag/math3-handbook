---
title: Hesaplama
source: content/F13-proof-theory/09-bounded-arithmetic/09-barm-computing.md
source_hash: "d6da3845"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

“En çok polinom sayıda adım”, test edilebilecek bir iddiadır. Bu kısmın programları sınırlı özyinelemeleri uygular, adımları sayar ve bir formülün sınıfını okur. `examples/F13/bounded` içindedirler.

## Sayaçlı özyineleme

::: algorithm alg:barm-recursion (Sayaçlı sınırlı özyineleme) {lean="none: the program in examples/F13/bounded checks it by tests"}
Girdi: $g$, $h$, $k$ fonksiyonları, $\vec{x}$ ve $z$ sayıları ve bir üst sınır. Çıktı: @def:barm-bounded-recursion tanımındaki $f(\vec{x}, z)$ değeri ve adım sayısı.

1. $v = g(\vec{x})$ olsun.
2. $j = 1, \dots, |z|$ için $z_j$, $z$'nin ilk $j$ basamağının oluşturduğu sayı olsun. $h(\vec{x}, z_j, v)$ ve $k(\vec{x}, z_j)$'yi hesaplayın. Küçük olanı yeni $v$'dir.
3. $v$ değerini verin. Sayaç üst sınırı aşarsa bir hatayla durun.

Bir *adım*, temel bir fonksiyonun ya da 2. satırdaki küçük sayı seçiminin okuduğu veya yazdığı bir basamaktır. Temel bir fonksiyon her çağrıda, biri okumak biri yazmak için olmak üzere iki adım daha öder. 2. satırdaki her seçim bir adım daha öder.
:::

Bu, @thm:barm-cobham teoreminin ispatının ilk yarısındaki döngüdür. Programda bir `Fn` fonksiyonunun, bir değer hesaplayan ve adımları bir `m` sayacına ödeyen bir `At` metodu vardır.

```go file=examples/F13/bounded/recursion.go region=rec
// Rec is the function f with f(x, 0) = g(x) and, for z > 0,
// f(x, z) = min(h(x, z, f(x, z/2)), k(x, z)).
func Rec(g, h, k Fn) Fn {
    n := g.Args
    must(h.Args == n+2 && k.Args == n+1, "wrong number of arguments")
    return Fn{n + 1, func(m *Meter, x []N) N {
        x, z := x[:n:n], x[n]
        v := g.At(m, x...)
        for j := z.BitLen() - 1; j >= 0; j-- {
            zj := new(big.Int).Rsh(z, uint(j)) // z without its last j digits
            next := h.At(m, append(x, zj, v)...)
            bound := k.At(m, append(x, zj)...)
            m.pay(zj.BitLen() + next.BitLen() + bound.BitLen())
            m.Rounds++
            if next.Cmp(bound) > 0 {
                next = bound
                m.Cuts++
            }
            v = next
        }
        return v
    }}
}
```

Bileşke için `Comp` ile @ex:barm-addition içindekileri oldukları gibi yazabiliriz. Sonuç doğrudur, ama bedele bakın. $5 + 3$ için program 48 441 adım, $4999 + 4999$ için 113 127 300 adım gerektirir. Tanım, kaydırmaları her basamak için yeniden hesaplar ve yaklaşık $n^2$ basamağı olan bir $w$ sayısıyla çalışır. Denediğimiz bütün toplamlarda, $n \le 13$ basamak sayısı olmak üzere, adımlar $10 (n + 2)^6$'nın altındadır. Bütün $x, y < 32$'leri, daha büyük sayılar için yalnızca $4999 + 4999$'u ve $x = 63, 127, \dots, 4095$ ile $x + x$ ve $(x + 1) + 1$'i denedik. Teoremin söylediği gibi sınır bir polinomdur. Ama $\mathcal{C}$'deki bir tanım, bir fonksiyonun $\mathsf{FP}$'de olduğunu gösterir, nasıl hesaplanması gerektiğini göstermez.

## İki tanık fonksiyonu

İspatlardan gelen programlar için daha büyük yapı taşları alıyoruz. $a$ ve $b$ basamaklı sayıların toplamları, çarpımları ve bölümleri artık, okuldaki yöntemlerde olduğu gibi, $a + b$ ve $a \cdot b$ adım, her işlem için de bir adım daha öder. Sayıları yan yana koymak ya da onları geri okumak, basamakları kadar ve bir adım daha tutar. @ex:barm-root-program içindeki fonksiyon şudur.

```go file=examples/F13/bounded/witness.go region=root
// rootStep is the step g(x, (a, b)) of the text. Here a is the root of x/2
// and b is the root of x/4.
var rootStep = Fn{2, func(m *Meter, in []N) N {
    x, n := in[0], in[0].BitLen()
    v := m.unpack(n-1, 2, in[1])
    a, b := v[0], v[1]
    even := m.add(b, b)
    odd := m.add(even, big.NewInt(1))
    if m.less(x, m.mul(odd, odd)) {
        return m.pack(n, even, a)
    }
    return m.pack(n, odd, a)
}}

// Roots gives the roots of x and of x/2, side by side with |x| digits each.
var Roots = Rec(Zero(0), rootStep, Comp(Smash, Proj(0, 1), three))
```

İspat bir kök ikilisini $\langle a, b \rangle$ olarak kodlar. Bu kodu çözmek için bir karekök gerekir ve burada onu kullanmak tuhaf olurdu. Bu yüzden program $a$ ve $b$'yi, her birini $|x|$ basamakla, yan yana yazar. O zaman $x \mathbin{\#} 3$ bir sınırdır.

En büyük ortak bölenin adımı, @eq:barm-gcd-invariant içindeki altı sayıyı aynı biçimde tutar.

```go file=examples/F13/bounded/witness.go region=euclid
// euclid has the numbers r, s, p, q, p1, q1 with a = p*r + q*s and
// b = p1*r + q1*s, and does one division.
var euclid = Fn{4, func(m *Meter, in []N) N {
    e := width(m, in[0], in[1])
    v := m.unpack(e, 6, in[3])
    r, s, p, q, p1, q1 := v[0], v[1], v[2], v[3], v[4], v[5]
    if s.Sign() == 0 {
        return in[3]
    }
    k, rest := m.quoRem(r, s)
    return m.pack(e, s, rest, m.add(m.mul(p, k), q), p, m.add(m.mul(p1, k), q1), p1)
}}
```

Testler sonuçları doğrudan hesapla karşılaştırır: kök için her $x < 5000$'de, bölen için bütün $b \le a < 200$ ikililerinde ve daha büyük her $a < 5000$ için $b$'nin dört değerinde. Kırpma hiç devreye girmez. Tur sayısı, üzerinde özyineleme yaptığımız sayının uzunluğudur.

| Fonksiyon | Girdi | Tur | Adım |
| --- | --- | --- | --- |
| kök | 99 999 | 17 | 3772 |
| kök | 100 basamak | 100 | 179 871 |
| kök | 200 basamak | 200 | 1 044 746 |
| kök | 400 basamak | 400 | 6 829 492 |
| bölen | 252, 198 | 16 | 5463 |

Üç uzun girdi $2^n - 1$ sayılarıdır. Uzunluk iki katına çıkarsa bu sayılar için adımlar 5 ile 7 arasında bir çarpanla büyür. Derecesi 3 olan bir polinom için bu çarpan 8'e yaklaşır. Test ettiğimiz bütün girdiler için, $n$ girdinin basamak sayısı olmak üzere, adımlar kök için en çok $(n + 3)^3$, bölen için en çok $(n + 5)^3$'tür. Testler bunu yalnızca bu girdiler için gösterir. Bütün girdiler için @sec:barm-witnessing ve @thm:barm-cobham ispatları vardır.

## Sınırlı bir formülün sınıfı

Son program, @alg:frag-classify algoritmasının karşılığıdır. Bir formül için, formül $\Sigma^b_s$'deki bir formüle ve $\Pi^b_p$'deki bir formüle denk olacak biçimde $s$ ve $p$ sayıları bulur. Açık bir formülde $s = p = 0$'dır. Bir değilleme sayıların yerlerini değiştirir, $\wedge$ ve $\vee$ büyük olanları alır. Bir $\exists y \le t$ niceleyicisi $s' = \max(1, s)$ ve $p' = s' + 1$ verir, $\forall y \le t$ de rollerin yerleri değişmiş olarak aynısını verir. Bu, @lem:barm-closure lemmasıdır. $|t|$ sınırlı bir niceleyici, @cor:barm-tools sonucunun 3. maddesi gereğince, açık bir formülün önünde bedelsizdir.

@eq:barm-composite için cevap $\Sigma^b_1$'dir, @eq:barm-jump içindeki $C(u)$ formülü için $i = 1$ ile $\Pi^b_2$'dir. Bölüm 8'deki gibi cevap bir üst sınırdır. Bir sayının bileşik olduğu açık bir formülle söylenebilir, çünkü asalların hızlı bir testi vardır. Program bunu görmez.

::: check chk:barm-computing

1. `Roots`, 1000 ikili basamaklı bir sayı için kaç tur gerektirir? 0'dan başlayan bir arama, böyle en büyük sayı için kaç test gerektirir?
2. Program, $A$ ve $B$ açık olmak üzere $\exists y \le t \; A \wedge \forall y \le t \; B$ için hangi $s$ ve $p$ sayılarını verir?
3. @ex:barm-unbounded içindeki özyinelemenin yalnızca $|z|$ turu vardır. $k$ hiç devreye girmeyecek kadar büyükse, @alg:barm-recursion algoritmasının hangi satırında yavaşlar?
:::
