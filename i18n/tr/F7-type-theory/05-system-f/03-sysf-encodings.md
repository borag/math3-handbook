---
title: "F sisteminde veri"
source: content/F7-type-theory/05-system-f/03-sysf-encodings.md
source_hash: "f436a76a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F sisteminde temel tip yoktur, ama yine de Boolean değerleri, sayıları, ikilileri, toplamları ve listeleri tanımlayabilir. Fikir, bir veriyi onunla neler yapılabileceğine göre tanımlamaktır. Bir Boolean değer, herhangi bir tipteki iki değer arasında seçim yapmak için kullanılır. Bu yüzden Boolean tipi, seçicilerin tipidir. Bir $n$ sayısı, herhangi bir tipte bir fonksiyonu $n$ kez yinelemek için kullanılır. Bu yüzden bir sayı kendi yineleyicisidir.

## Kodlamalar

::: definition def:sysf-encoding (Verilerin kodlamaları)
Boolean değerlerin, doğal sayıların, çarpımların, toplamların, listelerin ve boş tipin tipleri şunlardır:
$$ \mathrm{Bool} = \forall X.X \to X \to X, \qquad \mathrm{Nat} = \forall X.(X \to X) \to X \to X, \qquad \bot = \forall X.X, $$
$$ \begin{gathered} A \times B = \forall X.(A \to B \to X) \to X, \qquad A + B = \forall X.(A \to X) \to (B \to X) \to X, \\ \mathrm{List}\,A = \forall X.(A \to X \to X) \to X \to X, \end{gathered} $$
burada $X$, $A$ ya da $B$ içinde serbest değildir. Kurucular, aşağıdaki kütüphanenin $\mathrm{true}$, $\mathrm{false}$ terimleri, $\overline{n} = \Lambda X.\lambda f{:}X \to X.\lambda x{:}X.f^n x$ sayı terimleri, $\mathrm{succ}$, $\mathrm{pair}$, $\mathrm{inl}$, $\mathrm{inr}$, $\mathrm{nil}$ ve $\mathrm{cons}$ terimleridir. Bunlara veri tiplerinin **impredikatif kodlama**ları (impredicative encodings) denir.
:::

::: lean def:sysf-encoding
:::

Denetleyici kütüphanedeki her tanımı tipler ve `sysf -defs` tipleri yazdırır. Örneğin $\mathrm{pair} : \forall A.\forall B.A \to B \to A \times B$ ve $\mathrm{map} : \forall A.\forall B.(A \to B) \to \mathrm{List}\,A \to \mathrm{List}\,B$:

```go file=examples/F7/sysf/encode.go region=sysf-encode
// Defs is the library of encodings. An entry may use the names before it.
var Defs = [][2]string{
    {"id", "ΛX.λx:X.x"},
    {"true", "ΛX.λx:X.λy:X.x"},
    {"false", "ΛX.λx:X.λy:X.y"},
    {"not", "λb:Bool.b [Bool] false true"},
    {"succ", "λn:Nat.ΛX.λf:X → X.λx:X.f (n [X] f x)"},
    {"add", "λm:Nat.λn:Nat.m [Nat] succ n"},
    {"mul", "λm:Nat.λn:Nat.m [Nat] (add n) 0"},
    {"iszero", "λn:Nat.n [Bool] (λb:Bool.false) true"},
    {"pair", "ΛA.ΛB.λa:A.λb:B.ΛX.λk:A → B → X.k a b"},
    {"fst", "ΛA.ΛB.λp:A × B.p [A] (λa:A.λb:B.a)"},
    {"snd", "ΛA.ΛB.λp:A × B.p [B] (λa:A.λb:B.b)"},
    {"inl", "ΛA.ΛB.λa:A.ΛX.λf:A → X.λg:B → X.f a"},
    {"inr", "ΛA.ΛB.λb:B.ΛX.λf:A → X.λg:B → X.g b"},
    {"case", "ΛA.ΛB.ΛC.λs:A + B.λf:A → C.λg:B → C.s [C] f g"},
    {"step", "λp:Nat × Nat.pair [Nat] [Nat] (snd [Nat] [Nat] p) (succ (snd [Nat] [Nat] p))"},
    {"pred", "λn:Nat.fst [Nat] [Nat] (n [Nat × Nat] step (pair [Nat] [Nat] 0 0))"},
    {"nil", "ΛA.ΛX.λc:A → X → X.λn:X.n"},
    {"cons", "ΛA.λh:A.λt:List A.ΛX.λc:A → X → X.λn:X.c h (t [X] c n)"},
    {"map", "ΛA.ΛB.λf:A → B.λl:List A.l [List B] (λa:A.λr:List B.cons [B] (f a) r) (nil [B])"},
    {"append", "ΛA.λk:List A.λl:List A.k [List A] (cons [A]) l"},
    {"rev", "ΛA.λl:List A.l [List A → List A] (λa:A.λk:List A → List A.λr:List A.k (cons [A] a r)) (λr:List A.r) (nil [A])"},
    {"twice", "ΛA.λl:List A.append [A] l l"},
    {"exfalso", "ΛA.λe:∀X.X.e [A]"},
}
```

Her tip, verisinin nasıl kullanıldığını söyler. $A \times B$ tipinin bir $p$ elemanı, $k : A \to B \to X$ fonksiyonunu alır ve ona iki bileşeni verir. Bu yüzden $\mathrm{fst}$, $\lambda a.\lambda b.a$ fonksiyonunu geçirir. $A + B$ tipinin bir elemanı iki fonksiyon alır ve bunlardan birini çağırır. Bu yüzden durum analizi $\mathrm{case}$ onları yalnızca iletir. $\mathrm{cons}$ ve $\mathrm{nil}$ ile kurulan $[a_1, a_2, a_3]$ listesinin normal biçimi, tipler çıkarılınca $\Lambda X.\lambda c.\lambda n.c\,a_1\,(c\,a_2\,(c\,a_3\,n))$ olur. Bu, $\mathrm{cons}$ yerine $c$, $\mathrm{nil}$ yerine $n$ konarak alınan liste katlamasıdır. Şu adımlar
$$ \mathrm{fst}\,[A]\,[B]\,(\mathrm{pair}\,[A]\,[B]\,a\,b) \twoheadrightarrow_\beta a, \qquad \mathrm{case}\,[A]\,[B]\,[C]\,(\mathrm{inl}\,[A]\,[B]\,a)\,f\,g \twoheadrightarrow_\beta f\,a $$
Bölüm 3'teki dolambaç indirgemeleridir ve $\beta$ ile $\beta\forall$ tarafından yapılır. Boş tip $\bot$'un eleyicisi $\mathrm{exfalso} : \forall A.\bot \to A$'dır ve argümanını $A$'ya uygular.

## Boolean değerler ve sayılar

Bir F sistemi terimi, redeksi olmadığında normal biçimdedir. @lem:cuho-normal-shape içindeki gibi, bir normal terim $\lambda x{:}A.N$, $\Lambda X.N$ ya da $x\,P_1 \cdots P_k$ biçimindedir. Burada her $P_i$ bir normal terim ya da bir $[B]$ tipidir. Bir uygulamanın başı bir değişken değilse, bir şeye uygulanmış bir $\lambda$ ya da bir $\Lambda$'dır. Tipli bir terimde $\lambda$ yalnızca terimlere, $\Lambda$ yalnızca tiplere uygulanır. Bu yüzden bu bir redekstir.

::: proposition prop:sysf-booleans (Kapalı normal Boolean değerler ve sayılar)
1. $\mathrm{Bool}$ tipindeki kapalı normal terimler $\mathrm{true}$ ve $\mathrm{false}$'tur.
2. $\mathrm{Nat}$ tipindeki kapalı normal terimler, $n \ge 0$ için $\overline{n}$ sayı terimleri ve $\Lambda X.\lambda f{:}X \to X.f$'tir.
:::

::: proof
Kapalı bir normal terim argümanlara uygulanmış bir değişken değildir, çünkü başı serbest olurdu. Bu yüzden $\forall X.A$ tipindeki kapalı bir normal terim, $\vdash N : A$ olan $\Lambda X.N$'dir. $A \to B$ tipindeki kapalı bir normal terim ise tiplerin tekliği gereğince $\lambda x{:}A.N$'dir.

1. $\mathrm{Bool}$ tipindeki kapalı bir normal terim, $x : X \vdash N : X \to X$ olan ve $N$'nin normal olduğu $\Lambda X.\lambda x{:}X.N$'dir. $N$, $x\,P_1 \cdots P_k$ olsaydı $k = 0$ olurdu ve $N$ $X$ tipinde olurdu, bu ise $X \to X$ değildir. Yani $N = \lambda y{:}X.N'$ ve $x : X, y : X \vdash N' : X$ olur. Bir $\lambda$ ya da $\Lambda$ $X$ tipinde değildir ve iki değişken de argüman almaz. Bu yüzden $N'$, $x$ ya da $y$'dir.
2. $\mathrm{Nat}$ tipindeki kapalı bir normal terim, $f : X \to X \vdash N : X \to X$ olan $\Lambda X.\lambda f{:}X \to X.N$'dir. Ya $N = f$ ya da $f : X \to X, x : X \vdash N' : X$ olan $N = \lambda x{:}X.N'$ olur. İkinci durumda $N'$, argümanlara uygulanmış bir değişkendir. $N'$ üzerinde tümevarımla, o $x$ ya da böyle bir $N''$ için $f\,N''$'dür. Böylece bir $n$ için $N' = f^n x$ olur.
:::

::: lean prop:sysf-booleans
:::

Bölüm 6'daki Girard teoremi gereğince her kapalı terimin bir normal biçimi vardır ve @thm:sysf-church-rosser gereğince bu biçim tektir. Bu yüzden $\mathrm{Bool}$ tipindeki her kapalı terim, $\mathrm{true}$ ve $\mathrm{false}$'tan tam olarak birine indirgenir.

::: proposition prop:sysf-numerals (Sayı terimleri üzerinde aritmetik)
Her $A$ tipi, her $f : A \to A$ ve $a : A$ kapalı terimi ve her $m, n \ge 0$ için:

1. $\overline{n}\,[A]\,f\,a \twoheadrightarrow_\beta f^n a$;
2. $\mathrm{succ}\,\overline{n} \twoheadrightarrow_\beta \overline{n + 1}$, $\mathrm{add}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \overline{m + n}$ ve $\mathrm{mul}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \overline{m n}$;
3. $\mathrm{iszero}\,\overline{0} \twoheadrightarrow_\beta \mathrm{true}$ ve $\mathrm{iszero}\,\overline{n + 1} \twoheadrightarrow_\beta \mathrm{false}$.
:::

::: proof
1. Bir $\beta\forall$ adımı ve iki $\beta$ adımı.
2. $\mathrm{succ}\,\overline{n}$, $\Lambda X.\lambda f.\lambda x.f\,(\overline{n}\,[X]\,f\,x)$ terimine indirgenir ve bağlayıcıların altında 1. madde $\overline{n + 1}$ verir. 1. madde gereğince $\mathrm{add}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \mathrm{succ}^m\,\overline{n}$ olur. Bu da, ilk iddia $m$ kez kullanılarak $\overline{m + n}$'ye indirgenir. Aynı şekilde $\mathrm{mul}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta (\mathrm{add}\,\overline{n})^m\,\overline{0}$ olur. Bu da $m$ üzerinde tümevarımla $\overline{m n}$'ye indirgenir.
3. 1\. madde gereğince $\mathrm{iszero}\,\overline{n} \twoheadrightarrow_\beta (\lambda b{:}\mathrm{Bool}.\mathrm{false})^n\,\mathrm{true}$ olur. Bu, $n = 0$ için $\mathrm{true}$'dur, aksi hâlde $\mathrm{false}$'a indirgenir.
:::

::: lean prop:sysf-numerals
:::

Bölüm 2'deki sayı terimleri, sabit bir $A$ için $N_A = (A \to A) \to A \to A$ tipindedir ve @prop:stlc-no-predecessor bunlar üzerinde öncelin tanımlanamadığını göstermişti. F sisteminde tek bir sayı terimi her tipte kullanılır ve $\mathrm{Nat}$ üzerindeki bir fonksiyon, $\mathrm{Nat}$'ın kendisinden kurulan bir tipte yineleme yapabilir. Öncel, ikililer üzerinde yineleme yapar: $(0, 0)$'dan başlayıp $(a, b) \mapsto (b, b + 1)$ adımını $n$ kez uygulamak, $n \ge 1$ için $(n - 1, n)$ verir ve cevap birinci bileşendir.

::: proposition prop:sysf-predecessor (Öncel)
$\mathrm{pred}\,\overline{0} \twoheadrightarrow_\beta \overline{0}$ ve her $n \ge 0$ için $\mathrm{pred}\,\overline{n + 1} \twoheadrightarrow_\beta \overline{n}$.
:::

::: proof
$\mathrm{pair}\,[\mathrm{Nat}]\,[\mathrm{Nat}]\,a\,b$ yerine $\langle a, b \rangle$ yazalım. $\mathrm{snd}$ ve $\mathrm{fst}$ de kendi $\mathrm{Nat}$, $\mathrm{Nat}$ örneklerini göstersin. $p \twoheadrightarrow_\beta \langle \overline{a}, \overline{b} \rangle$ ise @prop:sysf-numerals gereğince $\mathrm{step}\,p \twoheadrightarrow_\beta \langle \mathrm{snd}\,p, \mathrm{succ}\,(\mathrm{snd}\,p) \rangle \twoheadrightarrow_\beta \langle \overline{b}, \overline{b + 1} \rangle$ olur. $k$ üzerinde tümevarımla, $\mathrm{step}^k \langle \overline{0}, \overline{0} \rangle$ terimi $k = 0$ için $\langle \overline{0}, \overline{0} \rangle$'a, $k \ge 1$ için $\langle \overline{k - 1}, \overline{k} \rangle$'a indirgenir. Şimdi @prop:sysf-numerals önermesinin 1. maddesi gereğince $\mathrm{pred}\,\overline{n} \twoheadrightarrow_\beta \mathrm{fst}\,(\overline{n}\,[\mathrm{Nat} \times \mathrm{Nat}]\,\mathrm{step}\,\langle \overline{0}, \overline{0} \rangle) \twoheadrightarrow_\beta \mathrm{fst}\,(\mathrm{step}^n \langle \overline{0}, \overline{0} \rangle)$ olur ve $\mathrm{fst}$ birinci bileşeni alır.
:::

::: lean prop:sysf-predecessor
:::

`sysf -norm "pred 3"` komutu terimi normal sırayla indirger ve şunu yazdırır:

```text
type      Nat
typed     59 steps: 36 β, 23 β∀; normal true
typed nf  ΛX.λf:X → X.λx:X.f (f x)
erased    36 steps in normal order; normal true
value     2
```

Değeri normal biçimden, tipine bakarak okuruz. @fig:sysf-pred, $n = 0, \dots, 10$ için adım sayılarını gösterir: $n$'nin her birimi $10$ $\beta$ adımına ve $6$ $\beta\forall$ adımına mal olur. Yani bu kodlamada öncel $n$ ile doğrusal zaman alır. F4'teki sayıların tümevarımsal tipinde ise öncel, özyineleyicinin tek bir adımıdır.

::: figure fig:sysf-pred {fig=f7-sysf-pred width=1.0}
$n = 0, \dots, 10$ için $\mathrm{pred}\,\overline{n}$ teriminin normal sırayla indirgeme adımları, `sysf -norm` çıktısından: tipli terimin bütün adımları ve silinmiş terimin adımlarına eşit olan $\beta$ adımları. $n = 1$'den itibaren tipli terimin sayısı $16 n + 11$, silinmiş terimin sayısı $10 n + 6$'dır.
:::

F sisteminin $\mathrm{Nat}$ üzerinde tanımladığı fonksiyonlar, @thm:stlc-schwichtenberg içindeki genişletilmiş polinomların çok ötesine geçer: Ackermann fonksiyonu, $\mathrm{Nat} \to \mathrm{Nat}$ tipinde bir yinelemeyle tanımlanabilir. Hangi fonksiyonların tanımlanabilir olduğunu Bölüm 6 söyler.

::: check chk:sysf-encodings
1. Birinci argümanının tek bir örneğini kullanarak $\mathrm{and} : \mathrm{Bool} \to \mathrm{Bool} \to \mathrm{Bool}$ terimini yazın.
2. $\Lambda X.\lambda f{:}X \to X.f$ neden bir sayı terimi değildir ve hangi sayı terimi gibi davranır?
3. Liste kodlamasında $[a, b]$ kütüphanenin hangi terimidir ve $\mathrm{append}\,[A]\,[a]\,[b]$ normal biçimde nedir?
:::
