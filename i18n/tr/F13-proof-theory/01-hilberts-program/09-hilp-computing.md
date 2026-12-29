---
title: Hesaplama
source: content/F13-proof-theory/01-hilberts-program/09-hilp-computing.md
source_hash: "b80b8e3a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölüm birçok kez “bir makine bunu denetleyebilir” der. Bölümün en küçük iki sistemi için makine burada: @sec:hilp-opening kısmındaki toplamlar hesabı ve @sec:hilp-arithmetization kısmındaki, $\mathsf{PRA}$'nın sayı terimleri arasındaki doğru eşitlikleri.

## Denetleyici

::: algorithm alg:hilp-check (Bir türetimi denetleme)
Girdi: bir satırlar listesi. Her satırda bir $t = u$ eşitliği, bir kuralın adı ve kuralın kullandığı satırların numaraları bulunur.

Çıktı: “doğru” ya da kendinden öncekilerden çıkmayan ilk satır.

1. Her satır için, adını verdiği satırların eşitliklerine bakın. Bu numaralardan biri satırın kendi numarasından küçük değilse durun ve satırı bildirin.
2. Satırın eşitliğini kuralın kalıbıyla karşılaştırın. Uymuyorsa durun ve satırı bildirin.
3. Son satırdan sonra “doğru” cevabını verin.
:::

Bir terim, düğümlerinde $0$, $S$ ve $+$ sembolleri olan bir ağaçtır ve `Same` iki ağacı sembol sembol karşılaştırır. `follows` fonksiyonunda sekiz kuralın her biri için bir durum vardır. Denetleyici $S$ sembollerini saymaz ve sayının ne olduğunu bilmez.

```go file=examples/F13/checker/check.go region=check
// Check tests a derivation of the calculus. It returns nil if each line follows by its rule from earlier lines.
func Check(d []Line) error {
    for i, l := range d {
        var p []Eq // the premises of line i
        for _, j := range l.From {
            if j < 0 || j >= i {
                return fmt.Errorf("line %d uses line %d", i, j)
            }
            p = append(p, d[j].Eq)
        }
        if !follows(l.Rule, p, l.Eq) {
            return fmt.Errorf("line %d: %v does not follow by %s", i, l.Eq, l.Rule)
        }
    }
    return nil
}

// follows decides whether the equation e comes from the premises p by one rule.
func follows(rule string, p []Eq, e Eq) bool {
    l, r := e.L, e.R
    switch {
    case rule == "refl" && len(p) == 0:
        return Same(l, r)
    case rule == "sym" && len(p) == 1:
        return Same(l, p[0].R) && Same(r, p[0].L)
    case rule == "trans" && len(p) == 2:
        return Same(l, p[0].L) && Same(p[0].R, p[1].L) && Same(r, p[1].R)
    case rule == "succ" && len(p) == 1:
        return Same(l, S(p[0].L)) && Same(r, S(p[0].R))
    case rule == "left" && len(p) == 1:
        return l.Op == '+' && Same(l.L, p[0].L) && Same(r, Add(p[0].R, l.R))
    case rule == "right" && len(p) == 1:
        return l.Op == '+' && Same(l.R, p[0].L) && Same(r, Add(l.L, p[0].R))
    case rule == "add0" && len(p) == 0:
        return Same(l, Add(r, Zero))
    case rule == "addS" && len(p) == 0:
        return l.Op == '+' && l.R.Op == 'S' && Same(r, S(Add(l.L, l.R.L)))
    }
    return false
}
```

Denetleyici her satırı bir kez okur ve sabit sayıda terimi karşılaştırır. Dolayısıyla süresi en çok, bir sabit çarpı satır sayısı çarpı en uzun satırın boyutudur. Adım 1'deki ilk koşul önemlidir. O olmasaydı bir satır gerekçe olarak kendisini kullanabilir ve $0 = S0$ denetlemeden geçerdi.

Denetlemek ucuzdur, bulmak daha zordur. Programın türetim bulmak için iki yolu vardır. `Derive`, @prop:hilp-toy-consistent önermesinden sonraki metni izler ve $t$ içindeki $S$ sembollerinin $n$ sayısı için $t = \bar{n}$ eşitliğini türetir. $SS0 + SS0$ için 17 satıra ihtiyaç duyar, elle yapılan türetimde ise 7 satır vardır. Yöntem geneldir ve kısa yolları görmez.

`Search` fonksiyonu hiçbir fikir olmadan çalışır. En çok $n$ sembollü bütün terimleri listeler, öncülü olmayan üç kuralın örneklerini yazar ve yeni bir şey çıkmayana kadar öbür kuralları uygular. $n = 5$ için 289 eşitlikten 83'ünü bulur, @prop:hilp-toy-consistent önermesinin izin verdiği kadar. $n = 6$ için 1444 eşitlikten 384'ünü bulur. @exr:hilp-seven-signs sonraki durumu sorar. Bu büyüklüklerde arama, yalnızca sınıra kadar olan terimleri kullandığı hâlde bütün doğru eşitlikleri bulur. Bunu her $n$ için bir teorem olarak değil, çalıştırmaların bir sonucu olarak belirtiyoruz.

## Değerler için ispatlar

İkinci program @lem:hilp-computes ve @thm:hilp-provable-completeness ispatlarını izler. Bir $f$ tanımını ve $n_1, \dots, n_k$ sayılarını alır ve $f(\bar{n}_1, \dots, \bar{n}_k) = \bar{m}$ biçiminde satırlar yazar. Her satır, bir tanımlayıcı eşitlikten ve adını verdiği satırlardan çıkar.

```go file=examples/F13/checker/pra.go region=prove
// Prove returns lines that end with f(args) = val. It follows the proof of Theorem thm:hilp-provable-completeness:
// one case for each way to define a function, and a recursion on the last argument for "rec".
func Prove(f *Fun, args ...int) []Value {
    var d []Value
    prove(f, args, &d)
    return d
}

// prove adds lines for f(args) and returns the number of the last one and its value.
func prove(f *Fun, args []int, d *[]Value) (int, int) {
    val, from := 0, []int(nil)
    n := len(args)
    switch f.Kind {
    case "succ":
        val = args[0] + 1
    case "proj":
        val = args[f.I-1]
    case "comp":
        var mid []int
        for _, h := range f.Fs {
            i, v := prove(h, args, d)
            from, mid = append(from, i), append(mid, v)
        }
        i, v := prove(f.G, mid, d)
        from, val = append(from, i), v
    case "rec", "recA":
        x, y := slices.Clone(args[:n-1]), args[n-1]
        if y > 0 {
            i, v := prove(f, append(x, y-1), d)
            j, w := prove(f.G, append(x, y-1, v), d)
            from, val = []int{i, j}, w
        } else if f.Kind == "recA" {
            val = f.K
        } else {
            i, v := prove(f.Fs[0], x, d)
            from, val = []int{i}, v
        }
    }
    *d = append(*d, Value{f, slices.Clone(args), val, from})
    return len(*d) - 1, val
}
```

`zero` ve $y = 0$ ile `recA` durumları, `val` değişkeninin ilk değerini ya da başlangıç değerini kullanır. İkinci bir fonksiyon listeyi denetler ve hiçbir zaman $f$'nin bir değerini hesaplamaz. Yalnızca sayı terimlerini karşılaştırır.

| Eşitlik | Satır sayısı |
| --- | --- |
| $2 + 2 = 4$ | 10 |
| $20 + 30 = 50$ | 122 |
| $3 \cdot 4 = 12$ | 74 |
| $6 \cdot 7 = 42$ | 212 |
| $2^5 = 32$ | 342 |
| $2^{10} = 1024$ | 8368 |

Satır sayısı değerlerin büyüklüğüyle artar, basamaklarının sayısıyla değil, çünkü özyineleme 0'a her seferinde bir adım iner. Yine de listeyi yazan fonksiyon ilkel özyinelemelidir ve @thm:hilp-provable-completeness teoreminin ihtiyaç duyduğu da yalnızca budur. Teorem, sabit her $f$ için ve bütün argümanlar için aynı anda, $\mathsf{PRA}$'nın bu programın doğru olduğunu bildiğini söyler.

Programların yapamadığı şey de bir o kadar ilginçtir. Hiçbir çalıştırma, toplamlar hesabının hiçbir zaman $0 = S0$'a ulaşmadığını göstermez. Beş sembole kadar olan arama ona ulaşmaz, ama bir türetim daha uzun terimler kullanabilir. Bütün türetimleri yalnızca @prop:hilp-toy-consistent ispatı kapsar. Bu, durumları kontrol etmekten sonlucu bir ispata giden adımdır ve Hilbert'in bütün matematik için istediği de bu adımdır.

::: check chk:hilp-computing

1. `Search` fonksiyonunda bir hata olsa bile, `Search` fonksiyonunun bulduğu bir türetime neden güvenilebilir?
2. Yedi sembole kadar bir arama $0 = S0$'ı bulmaz. Bu hangi önermeyi ispatlar?
3. 32, 42'den küçük olduğu hâlde `Prove` neden $2^5$ için $6 \cdot 7$ için olduğundan daha çok satıra ihtiyaç duyar?
:::
