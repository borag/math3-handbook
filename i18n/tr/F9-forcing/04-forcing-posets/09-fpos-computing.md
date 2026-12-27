---
title: Sonlu kısmi sıralı kümelerle hesap
source: content/F9-forcing/04-forcing-posets/09-fpos-computing.md
source_hash: "a1ccc024"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayar, bir model üzerinde jenerik bir filtre kuramaz. Ama inşanın her adımını yapabilir ve sonlu bir kısmi sıralı küme için bütün antizincirleri ve bütün düzenli açık kümeleri listeleyebilir. Programlar `examples/F9/posets` içindedir.

## İnşanın bir çalıştırılması

$\operatorname{Fn}(\omega, 2)$'nin bir koşulu 3 tabanında bir sayı alır. $k$ yerindeki basamak, $k$ tanım kümesinde değilse $0$, tanım kümesindeyse $1 + p(k)$'dir. Örneğin $\{(1, 1)\}$ koşulunun sayısı $2 \cdot 3 = 6$'dır. Böylece bütün koşullar bir liste oluşturur ve ihtiyacımız olanı yapan ilk koşulu alabiliriz. Hiçbir seçim kullanılmaz.

::: algorithm alg:fpos-generic (Sonlu sayıda yoğun küme için bir filtre)
Girdi: bir $p_0$ koşulu ve $\operatorname{Fn}(\omega, 2)$'nin $D_1, \dots, D_n$ yoğun kümeleri için testler. Çıktı: $p_k \in D_k$ olmak üzere $p_0 \ge p_1 \ge \dots \ge p_n$ koşulları.

1. $p = p_0$ olsun.
2. $k = 1, \dots, n$ için:
   1. $q$ koşullarını sayılarının sırasıyla gözden geçirin ve $q \le p$ ve $q \in D_k$ olan ilk $q$'da durun;
   2. $p = q$ olsun ve $p$'yi $p_k$ olarak çıktıya verin.
:::

$D_k$ yoğun olduğu için her arama sona erer. Filtre $\{q : p_n \le q\}$ kümesidir. Sonsuz sayıda yoğun küme için aynı adımlar sonu olmayan bir dizi verir. Programda `Decode(n, 2)`, sayısı `n` olan koşuldur.

```go file=examples/F9/posets/cohen.go region=generic
p := start
for _, d := range dense {
    n := 0
    for !Decode(n, 2).Extends(p) || !d.Has(Decode(n, 2)) {
        n++
    }
    p = Decode(n, 2)
    run = append(run, p)
}
```

@ex:fpos-run içindeki beş istek için program, oradaki tabloyu $\emptyset$'den $110001$'e kadar verir.

## Antizincirler ve düzenli açık kümeler

Sonlu bir kısmi sıralı kümede koşulları numaralandırırız ve bir koşullar kümesini, bitleri hangi koşulların kümede olduğunu söyleyen bir sayı olarak saklarız. Her $p$ koşulu için $n(p) = \{q \in \mathbb{P} : q \perp p\}$ olsun.

Antizincirleri listelemek için koşulları sayılarının sırasıyla ekleriz. Bir $a$ antizinciriyle birlikte, $a$'nın hiçbir elemanıyla bağdaşmayan bütün koşulların `free` kümesini tutarız. Bu küme, $p \in a$ için $n(p)$ kümelerinin kesişimidir. Antizincir ancak ve ancak `free` boş ise maksimaldir.

```go file=examples/F9/posets/posets.go region=antichains
// a is an antichain, free is the set of the conditions that are incompatible with each member of a.
var grow func(a, free uint64, from int)
grow = func(a, free uint64, from int) {
    visit(a, free == 0)
    for p := from; p < P.Len(); p++ {
        if free>>p&1 == 1 {
            grow(a|1<<p, free&neg[p], p+1)
        }
    }
}
grow(0, P.All(), 0)
```

Düzenli açık kümeler aynı $n(p)$ kümelerinden elde edilir.

::: proposition prop:fpos-regular-open-finite (Bağdaşmayan koşullardan düzenli açık kümeler)
$\mathbb{P}$ bir zorlama kısmi sıralı kümesi olsun. Bir $U \subseteq \mathbb{P}$ kümesi ancak ve ancak en az bir $A \subseteq \mathbb{P}$ için $U = \{q \in \mathbb{P} : q \perp a \text{, her eleman için: } a \in A\}$ ise düzenli açıktır.
:::

::: proof
$U$ düzenli açık ise $W = \neg U$ için $U = \neg W$ olur (@lem:fpos-regular-open) ve $\neg W = \{q : q \perp a \text{, her eleman için: } a \in W\}$ olur. Şimdi $A$ herhangi bir küme olsun. Bir koşul ancak ve ancak $\mathord{\downarrow} A$'nın hiçbir elemanıyla bağdaşmıyor ise hiçbir $a \in A$ ile bağdaşmaz. Bu yüzden $A$ için elde edilen küme $\neg \mathord{\downarrow} A$'dır ve bu düzenli açıktır.
:::

Buna göre program, sıfır tane kümenin kesişimi olan kısmi sıralı kümenin tamamıyla başlar ve birbiri ardına her $p$ için $n(p)$ ile kesişimleri ekler.

```go file=examples/F9/posets/posets.go region=regular
list := []uint64{P.All()}
seen := map[uint64]bool{P.All(): true}
for p := range P.Down {
    n := P.Neg(p)
    for _, a := range list { // the sets that the conditions before p give
        if b := a & n; !seen[b] {
            seen[b] = true
            list = append(list, b)
        }
    }
}
```

| Kısmi sıralı küme | Koşullar | Antizincirler | Maksimal olanlar | Düzenli açık kümeler | Atomlar |
|---|---|---|---|---|---|
| $\{\mathbb{1}, a, b\}$, $a \perp b$ | 3 | 5 | 2 | 4 | 2 |
| $\operatorname{Fn}(1, 3)$ | 4 | 9 | 2 | 8 | 3 |
| yüksekliği 2 olan ikili ağaç | 7 | 26 | 5 | 16 | 4 |
| $\operatorname{Fn}(2, 2)$ | 9 | 35 | 8 | 16 | 4 |
| $\operatorname{Fn}(3, 2)$ | 27 | 2089 | 154 | 256 | 8 |

Antizincirler, boş olan ve tek elemanlı olanlar da dâhil edilerek sayılmıştır. Yüksekliği 2 olan ağacın tamlaması, Kısım 4.7'nin öngördüğü gibi $\operatorname{Fn}(2, 2)$'ninkiyle aynıdır, ama antizincirleri farklıdır.

Her satırda düzenli açık kümelerin sayısı $2^a$'dır; burada $a$, atomların sayısıdır. Bu, her sonlu kısmi sıralı küme için geçerlidir, çünkü sonlu bir Boole cebiri, atomlarının kümesinin bütün alt kümelerinin cebiridir. Sonlu kısmi sıralı kümelerde her jenerik filtre bir atoma aittir ve bunların hepsi $M$'dedir. Yeni nesneler yalnızca sonsuz kısmi sıralı kümelerden gelir.

::: check chk:fpos-computing
1. $\operatorname{Fn}(\omega, 2)$'nin hangi koşulunun sayısı 19'dur? $\{(0, 1), (2, 0)\}$ koşulunun sayısı kaçtır?
2. $a \perp b$ olan $\{\mathbb{1}, a, b\}$ kısmi sıralı kümesinde $n(\mathbb{1})$, $n(a)$, $n(b)$ kümelerini ve bunların bütün kesişimlerini verin.
3. Bir $D_k$ yoğun değilse algoritma neden genel olarak durmaz?
:::
