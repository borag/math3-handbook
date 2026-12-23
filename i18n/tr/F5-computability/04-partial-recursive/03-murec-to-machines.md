---
title: "Özyinelemeli fonksiyonlar hesaplanabilirdir"
source: content/F5-computability/04-partial-recursive/03-murec-to-machines.md
source_hash: "653fbcdd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@def:murec-partial-recursive içindeki her kural, programlardan program kurmanın bir yoludur. Bileşke bir çağrı dizisidir, ilkel özyineleme $y$ kez çalışan bir döngüdür, minimizasyon ise bir değer $0$ olana kadar çalışan bir döngüdür. Terimi izleyen bir derleyici gerisini yapar.

::: algorithm alg:murec-compile (Bir terimi yazmaç programına derleyin)
Girdi: $k$ argümanlı kısmi özyinelemeli bir $t$ terimi. Çıktı: $t$ teriminin fonksiyonunu hesaplayan bir yazmaç programı.

1. $t$ için bir makro program $M$ kurun. Argümanlar $R_1, \dots, R_k$ içinde, değer $R_0$ içinde olsun. $t$ teriminin son kuralına göre durumlara ayırın:
   - $\operatorname{zero}$: $\mathrm{halt}$; $\operatorname{succ}$: $\mathrm{copy}(1, 0)$, $\mathrm{inc}(0)$, $\mathrm{halt}$; $\operatorname{proj}^k_i$: $\mathrm{copy}(i, 0)$, $\mathrm{halt}$;
   - $g \circ (f_1, \dots, f_l)$: $j = 1, \dots, l$ için $R_{k + j} \leftarrow F_j(R_1, \dots, R_k)$ çağrıları, sonra $R_0 \leftarrow G(R_{k + 1}, \dots, R_{k + l})$ ve $\mathrm{halt}$. Burada $F_j$ ve $G$, $f_j$ ve $g$ fonksiyonlarından derlenen programlardır;
   - $\operatorname{Rec}(f, g)$, $y$ değeri $R_k$ içinde, sayaç $c = k + 1$ ve değer $h = k + 2$ olmak üzere:
     1. $R_h \leftarrow F(R_1, \dots, R_{k - 1})$
     2. $\mathrm{dec}(k, 6)$
     3. $R_h \leftarrow G(R_1, \dots, R_{k - 1}, R_c, R_h)$
     4. $\mathrm{inc}(c)$
     5. 2'ye gidin
     6. $\mathrm{copy}(h, 0)$
     7. $\mathrm{halt}$
   - $\operatorname{Mu}(f)$, aday $y = k + 1$ ve değer $v = k + 2$ olmak üzere:
     1. $R_v \leftarrow F(R_1, \dots, R_k, R_y)$
     2. $\mathrm{dec}(v, 5)$
     3. $\mathrm{inc}(y)$
     4. 1'e gidin
     5. $\mathrm{copy}(y, 0)$
     6. $\mathrm{halt}$
2. $M$ programının @alg:rgm-expand ile açılımını döndürün. Yeni yazmaçlar $R_k$ yazmacından sonra ve $M$ programının adını andığı her yazmaçtan sonra numaralansın.
:::

```go file=examples/F5/mu/compile.go region=compile
// Macro returns the macro program of Chapter 1 that computes t, with the
// arguments in R1, ..., Rk and the value in R0 (alg:murec-compile). Each
// part of t is compiled first and called with a line R := f[...]; the
// registers past Rk hold the values of the parts, the counter of a
// recursion and the candidate y of a search.
func Macro(t *Term) regm.MacroProgram {
    k := t.Arity()
    L, H, I, D := regm.L, regm.H, regm.I, regm.D
    args := func(n int) []int { // the registers 1, ..., n
        a := make([]int, n)
        for i := range a {
            a[i] = i + 1
        }
        return a
    }
    switch t.Kind {
    case KZero: // R0 is 0 at the start
        return regm.MacroProgram{L(H())}
    case KSucc:
        return regm.MacroProgram{regm.CopyL(1, 0), L(I(0)), L(H())}
    case KProj:
        return regm.MacroProgram{regm.CopyL(t.I, 0), L(H())}
    case KComp: // R(k+j) := f_j(x), then R0 := g(R(k+1), ..., R(k+l))
        var m regm.MacroProgram
        var ys []int
        for j, f := range t.Sub[1:] {
            m = append(m, regm.CallL(k+1+j, Compile(f), args(k)...))
            ys = append(ys, k+1+j)
        }
        return append(m, regm.CallL(0, Compile(t.Sub[0]), ys...), L(H()))
    case KRec: // y in R(k), the counter c in R(k+1), h in R(k+2)
        c, h := k+1, k+2
        step := append(args(k-1), c, h)
        return regm.MacroProgram{
            regm.CallL(h, Compile(t.Sub[0]), args(k-1)...), // 1: h := f(x)
            L(D(k, 6)), // 2: if y = 0 go to 6, else y := y - 1
            regm.CallL(h, Compile(t.Sub[1]), step...), // 3: h := g(x, c, h)
            L(I(c)),          // 4: c := c + 1
            regm.GotoL(2),    // 5
            regm.CopyL(h, 0), // 6: R0 := h
            L(H()),           // 7
        }
    default: // KMu: the candidate y in R(k+1), the value v in R(k+2)
        y, v := k+1, k+2
        return regm.MacroProgram{
            regm.CallL(v, Compile(t.Sub[0]), append(args(k), y)...), // 1: v := f(x, y)
            L(D(v, 5)),       // 2: if v = 0 go to 5
            L(I(y)),          // 3: y := y + 1
            regm.GotoL(1),    // 4
            regm.CopyL(y, 0), // 5: R0 := y
            L(H()),           // 6
        }
    }
}

// Compile returns the register program of t: the expansion of Macro(t),
// with the fresh registers after the k arguments of t.
func Compile(t *Term) regm.Program {
    return regm.ExpandK(Macro(t), t.Arity())
}
```

Algoritmanın 2. adımındaki yeni yazmaçlar, $M$ daha az yazmaç adlandırsa bile $R_k$ yazmacından sonra gelmelidir. $\operatorname{proj}^3_2$ için $\mathrm{copy}(2, 0)$, $\mathrm{halt}$ programı yalnızca $R_0$ ve $R_2$ yazmaçlarını adlandırır. Açılımı, hiç artırılmayan yazmaç olarak $z = R_3$ yazmacını alsaydı, üçüncü argüman $z$ içine düşerdi ve “gidin” adımı başarısız olurdu. `regm` paketindeki `ExpandK` fonksiyonu argüman sayısını hesaba katar.

::: theorem thm:murec-recursive-computable (Kısmi özyinelemeli fonksiyonlar hesaplanabilirdir) {lean="none: the proof needs register programs for minimization and composition, which this library has not stated yet"}
Her kısmi özyinelemeli fonksiyon, @def:rgm-computable anlamında hesaplanabilirdir. @alg:murec-compile programı onu hesaplar.
:::

::: proof
$t$ terimi üzerinden tümevarımla ilerleyelim; $k$, terimin argüman sayısı olsun. 1. adımdaki $M$ makro programının $t$ teriminin fonksiyonunu hesapladığını gösteririz. Yeni yazmaçlar $R_k$ yazmacından sonra olmak üzere @prop:rgm-macro, bunun açılımı için de aynı sonucu verir. Tümevarım hipotezi, parçalardan derlenen $F$, $G$, $F_j$ programlarının parçaların fonksiyonlarını hesapladığını söyler. $R_s \leftarrow F(\dots)$ çağrısı, $F$ durmuyorsa sonsuza dek çalışır. Aksi hâlde $R_s$ yazmacını değere eşitler ve $M$ programının başka hiçbir yazmacını değiştirmez.

Başlangıç fonksiyonları: $R_0$ başlangıçta $0$'dır, $\mathrm{copy}(i, 0)$, $x_i$ değerini $R_0$ içine koyar, $\mathrm{copy}(1, 0)$, $\mathrm{inc}(0)$ ise $x_1 + 1$ değerini koyar. Bileşke: bu, @prop:rgm-macro önermesinin 2. maddesindeki makro programdır. @prop:murec-composition-partial önermesinin 1. maddesinin istediği gibi, ancak ve ancak her $f_j(x)$ ve sonra $g$ tanımlıysa durur.

Özyineleme: $x = (x_1, \dots, x_{k - 1})$ ve $y = x_k$ olsun. $f(x)$ tanımsızsa 1. satır sonsuza dek çalışır ve $h(x, y)$, @prop:murec-composition-partial önermesinin 2. maddesi gereğince tanımsızdır. Aksi hâlde 1. satırdan sonra $R_h = h(x, 0)$ ve $R_c = 0$ olur. 2-5. satırlardan oluşan döngünün $i < y$ tur yaptığını ve $R_c = i$, $R_h = h(x, i)$, $R_k = y - i$ olduğunu varsayalım. 2. satır $R_k$ değerinden $1$ çıkarır, 3. satır ise, tanımlıysa $R_h = g(x, i, h(x, i)) = h(x, i + 1)$ ile biter, tanımlı değilse sonsuza dek çalışır. Böylece $i$ üzerinden tümevarımla, $h(x, y)$ tanımlıysa program 2. satıra $R_k = 0$ ve $R_h = h(x, y)$ ile ulaşır, tanımlı değilse sonsuza dek çalışır. $R_k = 0$ iken 2. satır 6. satıra atlar ve 6. satır $h(x, y)$ değerini $R_0$ içine koyar.

Minimizasyon: 1-4. satırlardan oluşan döngünün $i$. turundan önce $R_y = i$ olur. $f(x, i)$ tanımsızsa 1. satır sonsuza dek çalışır, aksi hâlde $R_v = f(x, i)$ olur. $f(x, i) = 0$ ise 2. satır 5. satıra atlar, değilse 3. ve 4. satırlar $i + 1$ ile devam eder. Böylece program ancak ve ancak $f(x, y) = 0$ olan ve her $i < y$ için $f(x, i)$ tanımlı ve sıfırdan farklı olan bir $y$ varsa durur. Bu durumda $R_0$ içinde böyle $y$ değerlerinin en küçüğü bulunur. Bu, @def:murec-minimization tanımıdır.
:::

@fig:murec-compile, çarpma programını, $\operatorname{mult} = \operatorname{Rec}(\operatorname{zero}, \operatorname{add} \circ (\operatorname{proj}^3_1, \operatorname{proj}^3_3))$, blok blok gösterir. Derlenmiş programlar uzundur. Her çağrı bir yazmaç bloğunu temizler ve argümanlarını kopyalar, çağrılar da terim kadar derine iner. Tablo, beş terim için makro programın satırlarını ve açılımın komutları ile yazmaçlarını listeler. Ayrıca açılımın verilen argümanlarla çalışmasının adımlarını ve aynı argümanlarla @alg:murec-eval algoritmasının çağrılarını verir.

::: figure fig:murec-compile {fig=f5-murec-compile width=1.0}
$x \cdot y$ teriminden derlenen yazmaç programı. Makro programın yedi satırı vardır, her satır sade komutlardan oluşan bir bloğa açılır. 1. satır, $R_4 \leftarrow \operatorname{zero}(R_1)$, $1$'den $23$'e kadar olan komutlardır. 3. satır, yani $G = \operatorname{add}(\operatorname{proj}^3_1, \operatorname{proj}^3_3)$ adımının $R_4 \leftarrow G(R_1, R_3, R_4)$ çağrısı, $25$'ten $571$'e kadar olan komutlardır. $\mathrm{dec}(2, 6)$ testi $24$. komut, sayaç $572$, geri atlama $573$, son kopyalama $574$'ten $582$'ye kadar olan komutlar, $\mathrm{halt}$ ise $583$. komuttur.
:::

| terim | argümanlar | değer | satırlar | komutlar | yazmaçlar | adımlar | çağrılar |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\operatorname{add}$ | $3, 2$ | $5$ | $7$ | $215$ | $28$ | $846$ | $8$ |
| $\operatorname{mult}$ | $3, 2$ | $6$ | $7$ | $583$ | $57$ | $2\,440$ | $21$ |
| $\operatorname{pred}$ | $3$ | $2$ | $4$ | $224$ | $29$ | $509$ | $8$ |
| $\dot -$ | $3, 2$ | $1$ | $7$ | $528$ | $53$ | $1\,591$ | $21$ |
| $\lfloor \sqrt{\cdot} \rfloor$ | $10$ | $3$ | $6$ | $2\,406$ | $175$ | $126\,673$ | $604$ |

$\operatorname{add}$ programı $215$ komuttan oluşur, Bölüm 1'deki Add programı ise $7$ komuttan. $3, 2$ girdisinde Add programı $3 \cdot 3 + 3 \cdot 2 + 2 = 17$ adım alırken (@prop:rgm-add) derlenen program $846$ adım alır. Terimi izleyen bir derleyicinin doğruluğunu ispatlamak kolaydır, ama çalıştırması savurgandır. Teorem yalnızca bir programın var olmasını ister.

::: check chk:murec-compile
1. @alg:murec-compile algoritmasının $\operatorname{Mu}(\operatorname{proj}^2_2)$ için makro programını yazın. Ne hesaplar?
2. $\operatorname{Rec}(f, g)$ programında $R_c$ sayacı neden $\mathrm{clear}$ olmadan $0$ ile başlar?
3. $\operatorname{Mu}(f)$ programının 1. satırı neden $R_v$ değerinin $0$ olmasını gerektirmez?
:::
