---
title: Çözümler
source: content/F7-type-theory/08-inductive-types/solutions.md
source_hash: "e87317f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:indt-recursor
1. Üç küçük öncül, her kurucu için bir tane. `succ` durumunun bir hipotezi vardır: `motive o`. `lim` durumunun da bir hipotezi vardır: `(a : Nat) → motive (f a)`, yani her dal için motifin bir değeri.
2. `Nat.rec z s (Nat.succ n) ⟶ s n (Nat.rec z s n)`.
:::

::: answer chk:indt-w
1. Etiketler `Option α` olur. `none` için dal yoktur, `some a` için bir dal vardır: $B\,\mathrm{none} = \mathrm{Empty}$ ve $B\,(\mathrm{some}\,a) = \mathrm{Unit}$.
2. $\mathrm{sup}\,\mathrm{zero}\,e$ ağacı, `zero` etiketli tek bir yapraktır.
:::

## Çözümler

::: solution exr:indt-bool-rec
`Bool` tipinin `false` ve `true` kurucuları vardır ve ikisinin de argümanı yoktur. Bu yüzden her küçük öncül, kurucudaki motiftir:
```text
Bool.rec : {motive : Bool → Sort u} → motive Bool.false → motive Bool.true → (t : Bool) → motive t
  Bool.rec x y Bool.false ⟶ x
  Bool.rec x y Bool.true ⟶ y
```
`fun _ => A` motifiyle tip `A → A → Bool → A` olur ve ι-kuralları koşul ifadesinin kurallarıdır: `Bool.rec x y b`, `if b then y else x` demektir. Sıraya dikkat edin: Lean'in bildiriminde `false` önce gelir.
:::

::: solution exr:indt-iota-tree
`node` için ι-kuralı şunu verir:
$$ \mathrm{Tree.rec}\,z\,s\,t \to_\iota s\,\mathrm{leaf}\,7\,\mathrm{leaf}\,(\mathrm{Tree.rec}\,z\,s\,\mathrm{leaf})\,(\mathrm{Tree.rec}\,z\,s\,\mathrm{leaf}), $$
ve `leaf` kuralıyla iki adım daha atınca $s\,\mathrm{leaf}\,7\,\mathrm{leaf}\,z\,z$ elde edilir. Toplam üç adım vardır ve $t$ içinde `Tree` tipinin üç kurucusu bulunur: bir `node` ve iki `leaf`. @prop:indt-iota da bunu söyler. 7 sayısı `Tree` tipinin bir kurucusu değildir.
:::

::: solution exr:indt-which-positive
1. Kesin pozitif: `T`, argüman tipinin sonucudur ve bağlayıcı tipi `Nat` içinde `T` yoktur.
2. Kesin pozitif değil: `T`, `T → Nat` içinde okun solundadır.
3. Kesin pozitif değil: `T`, `Nat → T` bağlayıcı tipinin içindedir. Yeri pozitiftir, iki okun solundadır, ama @def:indt-positive hiçbir bağlayıcıda `T` bulunmamasını ister.
4. Kesin pozitif: `Nat` ve `Fin n` içinde `T` yoktur ve üçüncü argüman `T`'dir.
5. @def:indt-positive gereğince kesin pozitif değil: `T`, `Prod` tipinin bir argümanının içindedir. `Prod` argümanlarını kesin pozitif biçimde kullandığı için Lean bildirimi iç içe bir tip olarak kabul eder (Bölüm 9).

Program da aynı kararları verir: 2 ve 3 için `T occurs to the left of an arrow`, 5 için `T occurs inside an argument of Prod, in Prod T T` yazdırır.
:::

::: solution exr:indt-cases-on
Hipotezi atın: `casesOn n z s = Nat.rec (motive := motive) z (fun k _ => s k) n`. O zaman `casesOn 0 z s` bir ι-adımıyla `z`'ye iner. `casesOn (k + 1) z s` bir ι-adımıyla `(fun k _ => s k) k (Nat.rec z (fun k _ => s k) k)` ifadesine, iki β-adımıyla da `s k`'ye iner. Öncel, `casesOn (motive := fun _ => Nat) n 0 (fun k => k)` ifadesidir. `k` üzerindeki özyineleyici çağrısı yine ι-adımıyla yapılır ama hiç kullanılmaz, bu yüzden tembel bir strateji onu hiç hesaplamaz.
:::

::: solution exr:indt-add-mul
Şunları alın:
$$ \begin{gathered} \mathit{add} = \lambda m{:}\mathbb{N}.\lambda n{:}\mathbb{N}.R_{\mathbb{N}}\,m\,(\lambda k{:}\mathbb{N}.\lambda r{:}\mathbb{N}.S\,r)\,n, \\ \mathit{mul} = \lambda m{:}\mathbb{N}.\lambda n{:}\mathbb{N}.R_{\mathbb{N}}\,0\,(\lambda k{:}\mathbb{N}.\lambda r{:}\mathbb{N}.\mathit{add}\,r\,m)\,n. \end{gathered} $$
$\mathit{add}\,\underline{m}\,\underline{n}$ için değerlendirici iki β-adımıyla $R\,\underline{m}\,g\,\underline{n}$ ifadesine ulaşır. $\underline{n}$ içindeki her $S$, bir ι-adımı ve $g\,k\,r$ için iki β-adımı verir. Son $0$ bir ι-adımı verir: $2n + 2$ β-adımı ve $n + 1$ ι-adımı.

$\mathit{mul}\,\underline{m}\,\underline{n}$ için ilk iki β-adımından sonra, $\underline{n}$ içindeki her $S$ bir ι-adımı, durum için iki β-adımı ve sonra $r$ bir özyineleyici terimi olmak üzere $\mathit{add}\,r\,\underline{m}$ verir. Bu toplama iki β-adımı, her biri iki β-adımlı $m$ tane ι-adımı ve $0$'da $r$'yi döndüren bir ι-adımı alır. $\underline{n}$'nin son $0$'ı bir ι-adımı verir. Böylece $2 + n(2m + 4)$ β-adımı ve $n(m + 2) + 1$ ι-adımı vardır. `ExampleNormalize_counts` şunu yazdırır:

```text
add 2 3  : N = 5     8 β   4 ι
add 3 2  : N = 5     6 β   3 ι
mul 2 3  : N = 6    26 β  13 ι
mul 3 2  : N = 6    22 β  11 ι
```

Bu da formüllerin söylediğidir. $\mathit{mul}$ adımları $m n$ ile büyür, çünkü dıştaki özyinelemenin her adımı $\underline{m}$ üzerinde $\mathit{add}$ çalıştırır.
:::

::: solution exr:indt-tree-rec
`size` ve `mirror` için motif ağaca bağlı değildir. İspat `fun t => size (mirror t) = size t` motifini kullanır ve `node` durumu iki tümevarım hipotezini alır:

```lean
noncomputable def Tree.size {α : Type} (t : Tree α) : Nat :=
  Tree.rec (motive := fun _ => Nat) 0 (fun _ _ _ sl sr => sl + sr + 1) t
noncomputable def Tree.mirror {α : Type} (t : Tree α) : Tree α :=
  Tree.rec (motive := fun _ => Tree α) Tree.leaf (fun _ a _ ml mr => Tree.node mr a ml) t
theorem size_mirror {α : Type} (t : Tree α) : Tree.size (Tree.mirror t) = Tree.size t :=
  Tree.rec (motive := fun t => Tree.size (Tree.mirror t) = Tree.size t) rfl
    (fun l _ r hl hr => by
      show Tree.size (Tree.mirror r) + Tree.size (Tree.mirror l) + 1 = Tree.size l + Tree.size r + 1
      rw [hl, hr]; omega) t
```

`leaf` durumunda iki taraf da ι-adımlarıyla `0`'a iner, bu yüzden `rfl` durumu ispatlar. `node l a r` durumunda ι-adımları hedefi `show` sonrasındaki hedefe çevirir. `hl` ve `hr` hipotezleri ile toplamanın değişme özelliği ispatı bitirir.
:::

::: solution exr:indt-nat-w-bool
1. $e : \mathrm{Empty} \to N$, boş tipten çıkan fonksiyon olsun. $\mathrm{zero} = \mathrm{sup}\,\mathrm{false}\,e$ ve $\mathrm{succ}\,w = \mathrm{sup}\,\mathrm{true}\,(\lambda \_.\,w)$ alın. $\mathit{dbl} = \mathrm{W.rec}\,s$ için $s : (a : \mathrm{Bool}) \to (B\,a \to N) \to (B\,a \to N) \to N$ durumu, etiket üzerinde bir durum analizidir: $s\,\mathrm{false}\,f\,h = \mathrm{zero}$ ve $s\,\mathrm{true}\,f\,h = \mathrm{succ}\,(\mathrm{succ}\,(h\,()))$. Bu, $\lambda a.\,(B\,a \to N) \to (B\,a \to N) \to N$ motifiyle `Bool.rec` ile yazılır. O zaman $\mathit{dbl}\,(\mathrm{succ}\,w) \to_\iota s\,\mathrm{true}\,(\lambda \_.\,w)\,(\lambda b.\,\mathit{dbl}\,w)$ olur ve bu $\mathrm{succ}\,(\mathrm{succ}\,(\mathit{dbl}\,w))$'ye iner. $\mathit{dbl}\,\mathrm{zero}$ da $\mathrm{zero}$'ya iner.
2. $\mathit{dbl}\,(\mathrm{succ}\,\mathrm{zero})$, $\mathrm{W}$'nin bir ι-adımı, `Bool`'un bir ι-adımı ve β-adımlarıyla $\mathrm{succ}\,(\mathrm{succ}\,(\mathit{dbl}\,\mathrm{zero}))$'ya iner. Her birinden bir adım daha atınca $\mathrm{succ}\,(\mathrm{succ}\,\mathrm{zero})$ elde edilir.
3. Her $f$ için $\mathit{dbl}\,(\mathrm{sup}\,\mathrm{false}\,f) \to_\iota s\,\mathrm{false}\,f\,(\dots) \to \mathrm{zero}$ olur, çünkü `false` durumu $f$'ye bakmaz. Ama $\mathrm{sup}\,\mathrm{false}\,f = \mathrm{sup}\,\mathrm{false}\,e$ eşitliği $f = e$ ister ve `Empty` tipinden çıkan iki fonksiyon, @prop:indt-nat-w ispatındaki gibi, yalnızca fonksiyon genişlemesiyle eşittir. $f$ değişken olduğunda $\mathrm{sup}\,\mathrm{false}\,f$ ve $\mathrm{sup}\,\mathrm{false}\,e$ terimleri birbirinden ayrı normal biçimlerdir, yani tanım gereği eşit değildir. Demek ki $\mathit{dbl}$ ağaçları ayırt edemez, ama onların eşitliği bir ispat ister ve fonksiyon genişlemesi bunu sağlar.
:::

::: solution exr:indt-ev
1. Motif indisi alır:
```text
Ev.rec : {motive : (a : Nat) → Ev a → Prop} → motive 0 Ev.zero → ((n : Nat) → (h : Ev n) → motive n h → motive (n + 2) (Ev.add_two n h)) → {a : Nat} → (t : Ev a) → motive a t
```
2 ve 3. Birincisinde `add_two` durumu $n = k + k$ eşitliğini $n + 2 = (k + 1) + (k + 1)$ eşitliğine çevirir. İkincisinde `fun n _ => n ≠ 1 ∧ n ≠ 3` motifi 0'da geçerlidir ve $n \ne 1$ olduğundan $n + 2 \ne 3$ çıkar:

```lean
theorem Ev.half {n : Nat} (h : Ev n) : ∃ k, n = k + k :=
  Ev.rec (motive := fun n _ => ∃ k, n = k + k) ⟨0, rfl⟩
    (fun n _ ⟨k, hk⟩ => ⟨k + 1, by omega⟩) h
theorem not_ev_three : ¬ Ev 3 := fun h =>
  (Ev.rec (motive := fun n _ => n ≠ 1 ∧ n ≠ 3) ⟨by decide, by decide⟩
    (fun n _ ⟨h1, _⟩ => ⟨by omega, by omega⟩) h).2 rfl
```

`fun n _ => n ≠ 3` motifi tek başına işe yaramaz: `add_two 1 h` durumu $1 \ne 3 \to 3 \ne 3$ ister.
:::

::: solution exr:indt-sigma
$\lambda \_.\,\alpha$ motifiyle $\mathrm{fst} = \lambda s.\,\mathrm{Sigma.rec}\,(\lambda a\,b.\,a)\,s$ olsun. $\lambda s.\,\beta\,(\mathrm{fst}\,s)$ motifiyle $\mathrm{snd} = \lambda s.\,\mathrm{Sigma.rec}\,(\lambda a\,b.\,b)\,s$ olsun. Özyineleyici, $(a : \alpha) \to (b : \beta\,a) \to \beta\,(\mathrm{fst}\,(\mathrm{mk}\,a\,b))$ tipinde bir durum ister. $\lambda a\,b.\,b$ durumunun tipi $(a : \alpha) \to \beta\,a \to \beta\,a$'dır ve ikisi yalnızca $\mathrm{fst}\,(\mathrm{mk}\,a\,b) \to_\iota a$ olduğu için uyuşur; bu, @prop:indt-projection ispatında $m = 2$ alındığındaki durumdur. Lean'de:

```lean
noncomputable def fst' {α : Type} {β : α → Type} (s : Sigma β) : α :=
  Sigma.rec (motive := fun _ => α) (fun a _ => a) s
noncomputable def snd' {α : Type} {β : α → Type} (s : Sigma β) : β (fst' s) :=
  Sigma.rec (motive := fun s => β (fst' s)) (fun _ b => b) s
```
:::

::: solution exr:indt-acc-nat
0'da $m < 0$ sağlayan bir $m$ yoktur. $n + 1$'de $m < n + 1$ olsun. `Acc (· < ·) m` göstermek için `Acc.intro` uygulayın ve $k < m$ alın. O zaman $k < n$ olur ve $n$'deki hipotez `Acc (· < ·) k` verir. $n + 1$'deki motif, $n$'deki iddiayı verir:

```lean
theorem acc_lt (n : Nat) : Acc (· < ·) n :=
  Nat.rec (motive := fun n => ∀ m, m < n → Acc (· < ·) m)
    (fun m h => absurd h (Nat.not_lt_zero m))
    (fun n ih m h => Acc.intro m fun k hk => ih k (by omega)) (n + 1) n (Nat.lt_succ_self n)
```

`fun n => Acc (· < ·) n` motifi tek başına işe yaramaz: $n + 1$'deki durum her $k < n + 1$ için `Acc` ister, hipotez ise bunu yalnızca $n$'de verir.
:::

::: solution exr:indt-compute
`indt -all` on iki bildirimi kabul eder, `D`, `Bad`, `P` ve `Rose` bildirimlerini @sec:indt-positivity içindeki iletilerle reddeder. `Tree`, `Ord`, `Vec`, `Fin` ve `Point` tiplerini kendi ad alanlarında bildirin, çünkü Lean ve Mathlib `Tree`, `Ord` ve `Fin` adlarını başka şeyler için zaten kullanır. Sonra bunlar için ve `Nat`, `Bool`, `List` için `set_option pp.fieldNotation false` ile Lean, şu gösterim farkları dışında aynı tipleri yazdırır:

1. Mathlib açıkken Lean, `Nat` için `ℕ` yazar. Evren düzeylerini `u_1` ve `u_2` diye adlandırır. Çekirdekteki `List` her evrende tanımlı olduğu için Lean'in `List` tipi `α : Type u_2` alır.
2. Lean kurucuları kendi gösterimiyle yazdırır: `false`, `true`, `[]`, `head :: tail` ve `Point.mk x y` için `{ x := x, y := y }`. Aynı tipteki bağlayıcıları `(x y : ℕ)` gibi gruplar.
3. Hiçbir durum motifi belirlemediği için `Empty.rec` motifi açıktır.
4. Tipleri `Prop` içinde olan `Ev` ve `Acc` için Lean, Π-tiplerini `∀` ile yazar ve sonuçtaki ispatları `⋯` olarak gizler.
5. Lean'in `Acc.rec` motifinin değerleri `Prop` içinde değil `Sort u_1` içindedir: `Acc` her sıraya eleme yapabilir. Bu kuralı Bölüm 10 açıklar. Lean'in `Acc` tipi ayrıca `α : Sort u_2` alır ve programın `Acc α r y` yazdığı yerde `Acc r y` yazar.
6. Lean'in `WType.rec` tipi `W.rec` ile aynı biçimdedir ve `W.mk` yerine `WType.mk` kullanır.

Farkların hiçbiri kurallardaki bir fark değildir.
:::

::: solution exr:indt-lean-wtype
`WType.elim` durumu, bir etiketi ve dalların değerlerini bağımlı bir ikili olarak alır:

```lean
def TreeB (α : Type) : Option α → Type
  | none => Empty
  | some _ => Bool
abbrev WTree (α : Type) := WType (TreeB α)
def WTree.leaf {α : Type} : WTree α := ⟨none, Empty.elim⟩
def WTree.node {α : Type} (l : WTree α) (a : α) (r : WTree α) : WTree α :=
  ⟨some a, fun b : Bool => cond b r l⟩

def WTree.size {α : Type} : WTree α → Nat :=
  WType.elim Nat fun
    | ⟨none, _⟩ => 0
    | ⟨some _, f⟩ => f false + f true + 1
theorem WTree.size_node {α : Type} (l : WTree α) (a : α) (r : WTree α) :
    WTree.size (WTree.node l a r) = WTree.size l + WTree.size r + 1 := rfl
example : WTree.size (WTree.node WTree.leaf 5 (WTree.node WTree.leaf 6 WTree.leaf)) = 2 := rfl

#check @WType.equivSigma  -- {α : Type u_1} → (β : α → Type u_2) → WType β ≃ (a : α) × (β a → WType β)
example {α : Type} {β : α → Type} (a : α) (f : β a → WType β) :
    (WType.equivSigma β).symm ⟨a, f⟩ = WType.mk a f := rfl
```

`node` için eşitlik `rfl` ile geçerlidir, çünkü `WType.elim` yapısal özyinelemeyle tanımlanmıştır ve ι-adımları iki tarafı da indirger. Denklik bir ağaçtan etiketine ve dallarına gider, geri dönüş `WType.mk` iledir. İki yön de ι-adımlarıdır, bu yüzden ters `rfl` ile `WType.mk`'dir.
:::

::: solution exr:indt-family-rec-type
Bir aile için bir kurucunun tipi $c : (\vec{a} : \vec{A}) \to T\,\vec{p}\,\vec{e}$'dir ve özyinelemeli bir argümanın tipi $A_l = (\vec{y} : \vec{B}) \to T\,\vec{p}\,\vec{\imath}_l$'dir. Küçük öncülü şudur:
$$ M_c = (\vec{a} : \vec{A}) \to H_{l_1} \to \cdots \to H_{l_q} \to \mathrm{motive}\,\vec{e}\,(c\,\vec{a}), \qquad H_l = (\vec{y} : \vec{B}) \to \mathrm{motive}\,\vec{\imath}_l\,(a_l\,\vec{y}), $$
ve özyineleyici $\{\vec{\imath}\} \to (t : T\,\vec{p}\,\vec{\imath}) \to \mathrm{motive}\,\vec{\imath}\,t$ ile biter. ι-kuralı $T.\mathrm{rec}\,\vec{f}\,\{\vec{e}\}\,(c_j\,\vec{a}) \to f_j\,\vec{a}\,\vec{h}$ biçimindedir ve $h_l = \lambda \vec{y}.\,T.\mathrm{rec}\,\vec{f}\,\{\vec{\imath}_l\}\,(a_l\,\vec{y})$'dir.

Sol tarafın bir tipi varsa $c_j\,\vec{a} : T\,\vec{p}\,\vec{e}$ olur, yani örtük indisler $\vec{e}$'dir ve sol tarafın tipi $\mathrm{motive}\,\vec{e}\,(c_j\,\vec{a})$'dır. Sağ tarafta $f_j\,\vec{a}$ ifadesinin tipi $H_{l_1} \to \cdots \to \mathrm{motive}\,\vec{e}\,(c_j\,\vec{a})$'dır. $\vec{y} : \vec{B}$ altında $a_l\,\vec{y}$ terimi $T\,\vec{p}\,\vec{\imath}_l$ tipindedir, bu yüzden $\vec{\imath}_l$ indislerindeki özyineleyici uygulanabilir ve $h_l : H_l$ olur. İspat, indisler taşınarak @thm:indt-recursor-type ispatıdır.

`Vec` için adım `Vec.rec nil cons {n + 1} (Vec.cons a v) ⟶ cons a v (Vec.rec nil cons {n} v)` biçimindedir ve `v : Vec α n`'dir. Sol tarafın tipi `motive (n + 1) (Vec.cons a v)`'dir. Sağ tarafta `cons : (a : α) → {n : Nat} → (v : Vec α n) → motive n v → motive (n + 1) (Vec.cons a v)` ifadesi `a`'yı, `v`'yi ve `Vec.rec nil cons v : motive n v` hipotezini alır, bu yüzden sağ tarafın tipi aynıdır.
:::

::: solution exr:indt-negative-bool
$d = \lambda e.\,\mathrm{not}\,(\mathrm{unmk}\,e\,e) : E \to \mathrm{Bool}$ ve $b = d\,(\mathrm{mk}\,d)$ olsun. O zaman
$$ b \to_\beta \mathrm{not}\,(\mathrm{unmk}\,(\mathrm{mk}\,d)\,(\mathrm{mk}\,d)) \to \mathrm{not}\,(d\,(\mathrm{mk}\,d)) = \mathrm{not}\,b, $$
olur, yani $b = \mathrm{not}\,b$ yansıma ile geçerlidir. Bir $x$ Boolean değeri üzerinde durum analiziyle $x \ne \mathrm{not}\,x$ elde edilir: durumlar $\mathrm{true} \ne \mathrm{false}$ ve $\mathrm{false} \ne \mathrm{true}$'dur ve kurucular farklı olduğu için geçerlidir. $x = b$ alınca `False` çıkar. Bu, Cantor'un yöntemidir: $\mathrm{mk}$, $E \to \mathrm{Bool}$ tipinden $E$'ye giden ve sol tersi olan bir dönüşüm olurdu. Yalnızca birbirinden farklı iki değeri olan bir tip gerekir, impredikatif bir sıra gerekmez ve $b$ teriminin, @thm:indt-negative teoreminin 1. maddesindeki gibi, normal biçimi yoktur. Program bildirimi `E occurs to the left of an arrow, in E` iletisiyle reddeder.
:::

::: solution exr:indt-w-initial-list
$C$ üzerinde $X \mapsto 1 + \alpha \times X$ için bir cebir, bir $c_0 : C$ değeri ile bir $c_1 : \alpha \to C \to C$ fonksiyonundan oluşur. $h = \mathrm{List.rec}\,c_0\,(\lambda x\,t\,r.\,c_1\,x\,r)$, yani sağ katlama olsun. ι-kuralları tanım gereği $h\,[\,] \equiv c_0$ ve $h\,(x :: t) \equiv c_1\,x\,(h\,t)$ verir. $k$ aynı iki denklemi sağlasın ve `Prop` içine `List.rec` ile $k\,l = h\,l$ ispatlayın. $[\,]$'de iki taraf da $c_0$'a eşittir. $x :: t$'de hipotez $k\,t = h\,t$'dir ve
$$ k\,(x :: t) = c_1\,x\,(k\,t) = c_1\,x\,(h\,t) = h\,(x :: t). $$
Ortadaki adım bir fonksiyonu değil bir değeri yeniden yazar. Listelerin W-tipinde `some x` dalları bir $\mathrm{Unit} \to \mathrm{W}$ fonksiyonu oluşturur ve orada adım $k \circ f = h \circ f$ olur, bu da fonksiyon genişlemesi ister. `List` tipinde kuyruk, `List α` tipinin kendisinden bir argümandır ve $r = 0$'dır.
:::

::: solution exr:indt-compile-alt
`fun _ => Int` motifini alın, böylece `List.below` içinde $b_{x :: t} = \langle g\,t, b_t \rangle$ olur. $F$ şu durum analizi olsun:
$$ F\,[\,]\,b = 0, \qquad F\,[a]\,b = a, \qquad F\,(a :: c :: l)\,b = a - c + b.2.1. $$
$b$'nin tipi listeye bağlıdır. Son durumda $b : \mathrm{List.below}\,(a :: c :: l)$ tipi ι-adımlarıyla, $v$ değeri $c :: l$'deki değer ve $w$ değeri $l$'deki değer olmak üzere $\langle v, \langle w, b' \rangle \rangle$ ikililerinin tipine açılır. @prop:indt-compile gereğince $g\,l \equiv F\,l\,b_l$ olur, yani $g\,[\,] \equiv 0$, $g\,[a] \equiv a$ ve $g\,(a :: c :: l) \equiv a - c + (b_{a :: c :: l}).2.1 = a - c + g\,l$ elde edilir. Bunlar `alt` denklemleridir. $l = [5, 3, 2]$ için $b_l = \langle g\,[3, 2], \langle g\,[2], \langle g\,[\,], () \rangle \rangle \rangle$ ve $g\,[5, 3, 2] \equiv 5 - 3 + g\,[2] \equiv 2 + 2 = 4$ olur.
:::

::: solution exr:indt-dybjer1994
Oluşum kuralı $T : I \to \mathrm{Type}$'dır. Bir kurucunun tipi şudur:
$$ c : (\vec{a} : \vec{A}) \to \big((\vec{y} : \vec{B}_1) \to T\,(e_1(\vec{a}, \vec{y}))\big) \to \cdots \to \big((\vec{y} : \vec{B}_q) \to T\,(e_q(\vec{a}, \vec{y}))\big) \to T\,(e_0(\vec{a})), $$
burada $T$ hiçbir $\vec{A}$, $\vec{B}_l$ ya da $e_l$ içinde geçmez. Özyinelemeli argümanlara $u_1, \dots, u_q$ diyelim. Eleme kuralı bir $C : (i : I) \to T\,i \to \mathrm{Type}$ motifi ve her kurucu için bir durum alır:
$$ (\vec{a} : \vec{A}) \to (\vec{u}) \to \big((\vec{y} : \vec{B}_1) \to C\,(e_1(\vec{a}, \vec{y}))\,(u_1\,\vec{y})\big) \to \cdots \to C\,(e_0(\vec{a}))\,(c\,\vec{a}\,\vec{u}), $$
ve $\mathrm{rec} : (i : I) \to (t : T\,i) \to C\,i\,t$ verir. Eşitlik kuralı $\mathrm{rec}\,(e_0(\vec{a}))\,(c\,\vec{a}\,\vec{u}) = f_c\,\vec{a}\,\vec{u}\,(\lambda \vec{y}.\,\mathrm{rec}\,(e_l(\vec{a}, \vec{y}))\,(u_l\,\vec{y}))_l$ biçimindedir ve @exr:indt-family-rec-type içindeki yöntemle tipi korur. Burada özyinelemeli olmayan argümanlar, Dybjer'in şemasındaki gibi önce gelir.

`Vec α` için $I = \mathbb{N}$'dir: `nil` için argüman yoktur ve $e_0 = 0$'dır. `cons` için $\vec{a} = (a, n)$, bir $u : T\,n$ ve $e_0 = n + 1$'dir. `Fin` tipinde, `zero` için $\vec{a} = (n)$ ve $e_0 = n + 1$'dir. `succ` için $\vec{a} = (n)$, $u : T\,n$ ve $e_0 = n + 1$'dir. `Ev` tipinde, `zero` için $e_0 = 0$'dır. `add_two` için $\vec{a} = (n)$, $u : T\,n$ ve $e_0 = n + 2$'dir.

$e_l$ indisi yalnızca $\vec{a}$ ve $\vec{y}$'yi kullanabilir. İkinci indisi özyinelemeli $u$ argümanını kullanan $c : (u : T\,0) \to T\,(\mathit{size}\,u) \to T\,1$ gibi bir kurucu, $T$ ile birlikte tanımlanan bir $\mathit{size}$ fonksiyonunu gerektirir ve bu, şemanın dışındadır.
:::

::: solution exr:indt-paulinmohring1993
$a : A$ olsun. `Type` içinde $\lambda \_.\,\mathrm{Bool}$ motifiyle $f = \mathrm{Or.rec}\,(\lambda \_.\,\mathrm{true})\,(\lambda \_.\,\mathrm{false}) : A \vee A \to \mathrm{Bool}$ tanımlayın. ι-kuralları $f\,(\mathrm{Or.inl}\,a) \equiv \mathrm{true}$ ve $f\,(\mathrm{Or.inr}\,a) \equiv \mathrm{false}$ verir. $\mathrm{Or.inl}\,a$ ve $\mathrm{Or.inr}\,a$ terimleri aynı $A \vee A$ önermesinin ispatlarıdır, bu yüzden ispat ilgisizliği gereğince eşittir ve kongrüans $\mathrm{true} = f\,(\mathrm{Or.inl}\,a) = f\,(\mathrm{Or.inr}\,a) = \mathrm{false}$ verir, bu da `False` ispatlar. İspat ilgisizliğinin tanımsal eşitliğin bir kuralı olduğu Lean de, onun bir aksiyom olarak eklenebildiği Coq da `Type` içinde motifi olan bir `Or.rec` kullanımını reddeder.

Hata, $f$'nin değerinin iki ispatı ayırt etmesidir. Tümevarımsal bir önerme, hiçbir fonksiyon bunu yapamadığında `Type` içine eleme yapabilir: yani hiç kurucusu olmadığında ya da tek bir kurucusu olduğunda ve bu kurucunun her argümanı ya bir ispat olduğunda ya da sonuç tipinin indisleri arasında göründüğünde. `False`, `True`, `And`, `Eq` ve `Acc` bu türdendir. Kuralı Bölüm 10 verir.
:::
