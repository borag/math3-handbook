---
title: "Özyineleyici"
source: content/F7-type-theory/08-inductive-types/03-indt-recursor.md
source_hash: "ba29a6e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Özyineleyicinin her kurucu için bir durumu vardır. Bu durumda kurucunun her argümanı için bir argüman ve her özyinelemeli argüman için bir tümevarım hipotezi bulunur. Bu kısım tarifi kesin hâle getirir, adımlarının tipi koruduğunu ispatlar ve tümevarımı, önermelere giden özyineleyici olarak okur.

::: definition def:indt-recursor (Özyineleyici)
@def:indt-declaration içindeki gibi bir bildirim alın. Bir motif, `motive : T p⃗ → Sort v` biçiminde bir ailedir. Bir $c : (a_1 : A_1) \to \cdots \to (a_m : A_m) \to T\,\vec{p}$ kurucusu için küçük öncül şu tiptir:
$$ M_c = (a_1 : A_1) \to \cdots \to (a_m : A_m) \to H_{l_1} \to \cdots \to H_{l_q} \to \mathrm{motive}\,(c\,\vec{a}), $$
burada $l_1 < \cdots < l_q$ özyinelemeli argümanlardır. $A_l = (\vec{y} : \vec{B}) \to T\,\vec{p}$ ise ve $\vec{y}$ içinde $r \ge 0$ bağlayıcı varsa $H_l = (\vec{y} : \vec{B}) \to \mathrm{motive}\,(a_l\,\vec{y})$ olur. $T$'nin $c_1, \dots, c_n$ kurucularına karşılık gelen özyineleyicisi, şu tipte bir sabittir:
$$ T.\mathrm{rec} : \{\vec{p}\} \to \{\mathrm{motive}\} \to M_{c_1} \to \cdots \to M_{c_n} \to (t : T\,\vec{p}) \to \mathrm{motive}\,t. $$
$f_1, \dots, f_n$ durumları için $\vec{f}$ yazalım. $c_j$ için adım şudur:
$$ T.\mathrm{rec}\,\vec{f}\,(c_j\,\vec{a}) \to f_j\,\vec{a}\,h_{l_1} \cdots h_{l_q}, \qquad h_l = \lambda \vec{y}.\,T.\mathrm{rec}\,\vec{f}\,(a_l\,\vec{y}). $$
:::

::: lean def:indt-recursor
:::

Bu adımlar $T$'nin ι-kurallarıdır. Hepsi birlikte, eleyicinin hesabı olan **ι-indirgeme** (ι-reduction) işlemini oluşturur. $r = 0$ için $h_l$ terimi $T.\mathrm{rec}\,\vec{f}\,a_l$ olur. T sisteminde $R_A\,a\,g\,n$, `Nat.rec (motive := fun _ => A) a g n` demektir ve @def:indt-system-t içindeki iki adımı `Nat`'ın ι-kurallarıdır. Herhangi bir motifle `Nat` için tanım, F4'teki @def:typ-recursor tanımını verir. ι-kuralları da @thm:typ-nat-rec içindeki iki denklemi verir. @fig:indt-recursor tarifi çizer.

::: figure fig:indt-recursor {fig=f7-indt-recursor width=1.0}
Bir özyineleyicinin tipi için tarif. Parametreler örtük argüman olur, sonra motif ve her kurucu için bir küçük öncül gelir, en sonda da ana öncül $t$ yer alır. Bir küçük öncül kurucusunun argümanlarını kopyalar, her özyinelemeli argüman için bir hipotez ekler ve kurucudaki motifle biter.
:::

`examples/F7/indt` içindeki `Minor`, tanımı izler ve hipotezleri Lean'in yaptığı gibi adlandırır:

```go file=examples/F7/indt/recursor.go region=indt-recursor
// Minor gives the case of the recursor for the constructor c: its arguments,
// a hypothesis for each recursive one, and the motive at c.
func (d *Decl) Minor(c Ctor) *Ty {
    args, res := d.Args(c)
    bs := append([]Binder{}, args...)
    for _, a := range args {
        if !d.Recursive(a) {
            continue
        }
        ys, r := named(a.Ty)
        var yv []*Ty
        for _, y := range ys {
            yv = append(yv, Name(y.Name))
        }
        ih := App("motive", append(d.indices(r), App(a.Name, yv...))...)
        bs = append(bs, Binder{Name: a.Name + "_ih", Ty: Close(ys, ih)})
    }
    goal := App("motive", append(d.indices(res), d.ctorApp(c, args))...)
    return Close(bs, goal)
}
```

İkili ağaçlarda `indt -decl Tree` bildirimi, `strictly positive` hükmünü ve ardından şunu yazdırır:

```text
Tree.rec : {α : Type} → {motive : Tree α → Sort u} → motive Tree.leaf → ((l : Tree α) → (a : α) → (r : Tree α) → motive l → motive r → motive (Tree.node l a r)) → (t : Tree α) → motive t
  Tree.rec leaf node Tree.leaf ⟶ leaf
  Tree.rec leaf node (Tree.node l a r) ⟶ node l a r (Tree.rec leaf node l) (Tree.rec leaf node r)
```

Lean de `set_option pp.fieldNotation false` ile `#check @Tree.rec` için aynı tipi yazdırır, yalnızca `Sort u` yerine `Sort u_1` görünür. Fonksiyon tipinde bir özyinelemeli argüman, her değer için bir hipotez alır: programın `Ord` tipinin `zero`, `succ` ve `lim (f : Nat → Ord)` kurucuları vardır ve `lim` durumu `(f : Nat → Ord) → ((a : Nat) → motive (f a)) → motive (Ord.lim f)` olur.

::: theorem thm:indt-recursor-type (Özyineleyicinin tipi)
@def:indt-declaration içindeki gibi her bildirim için her ι-kuralı tipi korur: sol tarafın bir tipi varsa sağ tarafın tipi de aynıdır: $\mathrm{motive}\,(c_j\,\vec{a})$.
:::

::: proof
Parametreler ve motif verilmiş olsun ve $T.\mathrm{rec}\,\vec{f}\,(c_j\,\vec{a})$ sol tarafının bir tipi olsun. O zaman her $f_i$'nin tipi $M_{c_i}$ olur ve $c_j\,\vec{a} : T\,\vec{p}$ olur. Dolayısıyla her $a_l$'nin tipi, önceki argümanların yerine konduğu $A_l$ olur. Uygulama kuralı gereğince sol tarafın tipi $\mathrm{motive}\,(c_j\,\vec{a})$ olur.

Sağ tarafta $f_j : M_{c_j}$, $a_1, \dots, a_m$ argümanlarına uygulanınca $H_{l_1} \to \cdots \to H_{l_q} \to \mathrm{motive}\,(c_j\,\vec{a})$ tipini alır. Verilen $\vec{a}$ her $H_l$ içine yerine konur. Hipotezler $M_{c_j}$ içinde bütün argümanlardan sonra geldiği için buna izin vardır. Geriye $h_l : H_l$ olduğunu göstermek kalır. $A_l = (\vec{y} : \vec{B}) \to T\,\vec{p}$ olsun. $\vec{y} : \vec{B}$ bağlayıcıları altında $a_l\,\vec{y}$ terimi $T\,\vec{p}$ tipindedir. Bu yüzden $T.\mathrm{rec}\,\vec{f}\,(a_l\,\vec{y}) : \mathrm{motive}\,(a_l\,\vec{y})$ olur ve $\vec{y}$ üzerinden soyutlama $h_l : H_l$ verir. Böylece sağ tarafın tipi $\mathrm{motive}\,(c_j\,\vec{a})$ olur.
:::

::: lean thm:indt-recursor-type
:::

$H_l$ hipotezi, $h_l$ özyinelemeli çağrısının tipidir ve adım bundan fazlasını gerektirmez. Bu yüzden motif herhangi bir aile olabilir ve tek bir özyineleyici hem fonksiyonlara hem de ispatlara hizmet eder.

## Değerler üzerinde adımlar

@fig:indt-iota, `[1, 2]` listesi üzerinde tek bir ι-adımını gösteriyor. Sonuçtaki özyineleyici çağrıları daha küçük listeler üzerindedir, bu yüzden çağrılar durur.

::: figure fig:indt-iota {fig=f7-indt-iota width=1.0}
Bir liste üzerinde ι-adımı. `List.cons 1 [2]` üzerindeki özyineleyici, başa, kuyruğa ve kuyruk üzerindeki özyineleyiciye uygulanmış `f` durumuna dönüşür. Kökteki `cons` (turuncu) tüketilir. Kuyruk (mavi) iki kez görünür: bir kez `f`'nin argümanı olarak, bir kez de özyineleyicinin altında.
:::

::: proposition prop:indt-iota (Her kurucu için bir ι-adımı) {lean="none: the iota steps on the syntax of terms are not defined in Lean, where the recursor is a function"}
$T$'nin kurucularının özyinelemeli argümanları $T\,\vec{p}$ biçiminde olsun ve $r = 0$ olsun. $v$, kuruculardan kurulmuş kapalı bir terim olsun ve $|v|$, $v$ içindeki $T$ kurucularının geçiş sayısı olsun. $\vec{f}$ değişkenler olsun. O zaman $T.\mathrm{rec}\,\vec{f}\,v$ teriminden başlayan her ι-adımı dizisi sonludur ve her maksimal dizinin $|v|$ adımı vardır ve özyineleyici içermeyen bir terimle biter.
:::

::: proof
Bir terimin ağırlığını, içindeki $T.\mathrm{rec}\,\vec{f}\,u$ geçişleri üzerinden $\sum |u|$ olarak tanımlayın. Böyle her $u$, $T\,\vec{p}$ tipinde $v$'nin bir alt terimidir, dolayısıyla bir kurucuyla başlar. $T.\mathrm{rec}\,\vec{f}\,(c\,\vec{a})$ üzerindeki bir ι-adımı $|c\,\vec{a}| = 1 + \sum_l |a_l|$ ağırlığını kaldırır ve $h_l = T.\mathrm{rec}\,\vec{f}\,a_l$ çağrılarının ağırlığı olan $\sum_l |a_l|$ kadarını ekler. $c$'nin öbür argümanları $T\,\vec{p}$ tipinde değildir ve özyineleyici içermez. Böylece her adım ağırlığı tam olarak 1 azaltır. Özyineleyicili bir terimin ağırlığı pozitiftir ve bir ι-redeksi vardır, çünkü $u$ bir kurucuyla başlar. İlk terimin ağırlığı $|v|$'dir. Bu yüzden her maksimal dizinin $|v|$ adımı vardır ve ağırlık 0'da, özyineleyicisiz biter.
:::

T sisteminde $\underline{n}$ sayı teriminin $n + 1$ kurucusu vardır ve `TestSystemT`, $R_{\mathbb{N}}\,0\,(\lambda k.\lambda r.S\,(S\,r))\,\underline{n}$ teriminin $n + 1$ ι-adımı attığını kontrol eder.

## Tümevarım

Motifin değerleri `Prop` içinde olduğunda, bir kurucunun durumu tümevarımla ispatın durumu olur ve özyineleyici bir ifadeyi her değer için ispatlar.

::: proposition prop:indt-induction (Tümevarım ve teklik)
1. `motive : T p⃗ → Prop` motifi için $T.\mathrm{rec}$ tipi, $T$ için yapısal tümevarım ilkesidir: özellik her özyinelemeli argümanda sağlandığında $c\,\vec{a}$ noktasında da sağlanıyorsa, özellik her $t$ için sağlanır.
2. `motive : T p⃗ → Sort v` olsun, durumları $\vec{f}$ olsun ve $g : (t : T\,\vec{p}) \to \mathrm{motive}\,t$ fonksiyonu ι-kurallarını denklem olarak sağlasın: her $j$ ve her $\vec{a}$ için $g\,(c_j\,\vec{a}) = f_j\,\vec{a}\,(\lambda \vec{y}.\,g\,(a_l\,\vec{y}))_l$. O zaman fonksiyon genişlemesi verildiğinde her $t$ için $g\,t = T.\mathrm{rec}\,\vec{f}\,t$ olur.
:::

::: proof
Madde 1, $\mathrm{motive}\,t$ bir önerme olacak şekilde okunan @def:indt-recursor tanımıdır: $M_c$, $c$'nin durumudur ve $H_l$, $a_l$ noktasındaki hipotezdir.

Madde 2 için $g\,t = T.\mathrm{rec}\,\vec{f}\,t$ eşitliğini madde 1 ile, `fun t => g t = T.rec f⃗ t` motifiyle ispatlayın. $c_j\,\vec{a}$ noktasında hipotezler her $\vec{y}$ için $g\,(a_l\,\vec{y}) = T.\mathrm{rec}\,\vec{f}\,(a_l\,\vec{y})$ verir. Bu yüzden fonksiyon genişlemesi gereğince $\lambda \vec{y}.\,g\,(a_l\,\vec{y}) = h_l$ olur. $r = 0$ olduğunda buna gerek yoktur. Sonra şu olur:
$$ g\,(c_j\,\vec{a}) = f_j\,\vec{a}\,(\lambda \vec{y}.\,g\,(a_l\,\vec{y}))_l = f_j\,\vec{a}\,(h_l)_l = T.\mathrm{rec}\,\vec{f}\,(c_j\,\vec{a}), $$
burada ilk eşitlik $g$ için denklemden, son eşitlik ι-kuralından gelir.
:::

::: lean prop:indt-induction
:::

`Nat` için madde 2, @thm:typ-nat-rec içindeki tekliktir. Lean'de listeler üzerinde tümevarımla bir ispat, `Prop` içinde bir motifle `List.rec`'tir ve bir ι-adımı, `rfl`'nin ispatladığı bir tanımsal eşitliktir:

```lean
theorem append_nil' {α : Type} (l : List α) : l ++ [] = l :=
  List.rec (motive := fun l => l ++ [] = l) rfl (fun x _ ih => congrArg (x :: ·) ih) l

example {α β : Type} (a : β) (f : α → List α → β → β) (x : α) (xs : List α) :
    List.rec (motive := fun _ => β) a f (x :: xs) = f x xs (List.rec (motive := fun _ => β) a f xs) := rfl
```

`x :: xs` durumu, `List.append` ile bir adımdan sonra `x :: (xs ++ []) = x :: xs` tipindedir ve `congrArg` bunu `ih : xs ++ [] = xs` hipotezinden verir.

::: check chk:indt-recursor
1. `Ord.rec`'in kaç küçük öncülü vardır ve her biri hangi hipotezleri alır?
2. `Nat.rec` için `Nat.succ n` noktasındaki ι-kuralını yazın.
:::
