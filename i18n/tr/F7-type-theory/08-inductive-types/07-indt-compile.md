---
title: "Örüntü eşlemeden özyineleyicilere"
source: content/F7-type-theory/08-inductive-types/07-indt-compile.md
source_hash: "8a8a7898"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir Lean kullanıcısı bir fonksiyonu örüntü eşlemeyle tanımlar ve özyinelemeli çağrıları daha küçük argümanlar üzerinde yapar. Lean tanımı özyineleyiciden kurulan bir terime çevirir, böylece çekirdek yalnızca özyineleyicileri ve ι-adımlarını denetler. Bu kısım, yapısal özyineleme ([[structural-recursion|yapısal özyineleme]]) ve iyi temelli özyineleme için çeviriyi izler.

## `brecOn` ile yapısal özyineleme

Eşlemeyle verilen şu tanımı ele alın:

```lean
def double : Nat → Nat
  | 0 => 0
  | n + 1 => double n + 2
#print double   -- def double : ℕ → ℕ := fun x => Nat.brecOn x double._f
```

Lean'in bu sırada ürettiği `double._f` fonksiyonunu yazdırın (@fig:indt-compile). `double n` özyinelemeli çağrısı `x.1` olmuştur. Bu, `x : Nat.below (n + 1)` tablosunun ilk bileşenidir. `Nat.below` tipi özyineleyiciyle `Nat.rec PUnit (fun n n_ih => motive n ×' n_ih)` olarak tanımlanır, bu yüzden `Nat.below n`, fonksiyonun `n - 1`, ..., `0` noktalarındaki değerlerini tutar. `Nat.brecOn`, `n` noktasındaki değeri bu demetle birlikte `Nat.rec` üzerinden tek geçişte hesaplar ve eşleme `Nat.casesOn` olur.

::: figure fig:indt-compile {fig=f7-indt-compile width=1.0}
Eşlemeyle verilmiş bir tanım ve Lean'in ondan ürettiği özyineleyici terimi. `double n` özyinelemeli çağrısı, `x : Nat.below (n + 1)` tablosunun ilk bileşeni `x.1` olur ve `Nat.brecOn` tabloyu `Nat.rec` ile doldurur.
:::

Tablo bütün daha küçük sayılardaki değerleri tuttuğu için bir çağrı birden fazla kurucu kadar aşağı inebilir. Listelerde `List.below l`, `List.rec PUnit (fun head tail tail_ih => motive tail ×' tail_ih) l` ifadesidir; yani `l` listesinin bütün kuyruklarındaki değerlerdir.

::: proposition prop:indt-compile (Özyineleyiciyle yapısal özyineleme)
`motive : List α → Sort v` ve `F : (l : List α) → List.below l → motive l` olsun. $\mathit{go} : (l : \mathrm{List}\,\alpha) \to \mathrm{motive}\,l \times \mathrm{List.below}\,l$ fonksiyonunu `List.rec` ile şöyle tanımlayın:
$$ \mathit{go}\,[\,] = \langle F\,[\,]\,(), () \rangle, \qquad \mathit{go}\,(x :: t) = \langle F\,(x :: t)\,(\mathit{go}\,t),\ \mathit{go}\,t \rangle, $$
ve $g\,l$, $\mathit{go}\,l$'nin ilk bileşeni olsun. $b_{[\,]} = ()$ ve $b_{x :: t} = \langle g\,t, b_t \rangle$ olsun. O zaman kurucularla verilen her $l$ listesi için $\mathit{go}\,l$, ι-adımları ve izdüşümlerle $\langle g\,l, b_l \rangle$ ifadesine indirgenir ve şu geçerlidir:
$$ g\,l \equiv F\,l\,b_l. $$
:::

::: proof
$\mathit{go}\,(x :: t)$'nin ikinci bileşeninin tipi $\mathrm{motive}\,t \times \mathrm{List.below}\,t$ olur. Bu tip bir ι-adımıyla $\mathrm{List.below}\,(x :: t)$ olur, yani tanımın bir tipi vardır. $\mathit{go}\,l \equiv \langle g\,l, b_l \rangle$ eşitliğini $l$'nin uzunluğu üzerinde tümevarımla ispatlayın. $[\,]$ için ι-kuralı $\mathit{go}\,[\,] \equiv \langle F\,[\,]\,(), () \rangle$ verir. Bunun ilk bileşeni $g\,[\,]$'dir ve $b_{[\,]} = ()$'dir. $x :: t$ için ι-kuralı $\mathit{go}\,(x :: t) \equiv \langle F\,(x :: t)\,(\mathit{go}\,t), \mathit{go}\,t \rangle$ verir ve hipoteze göre $\mathit{go}\,t \equiv \langle g\,t, b_t \rangle = b_{x :: t}$'dir. Böylece ilk bileşen $g\,(x :: t) \equiv F\,(x :: t)\,b_{x :: t}$, ikinci bileşen $b_{x :: t}$ olur.
:::

::: lean prop:indt-compile
:::

Dolayısıyla özyinelemeli çağrıları argümanın kuyruklarına düşen bir tanım, uygun bir $F$ için $g$ olur. $k$-inci kuyruğa yapılan bir çağrı, ikinci bileşene $k - 1$ adım indikten sonra $b$'nin ilk bileşenini okur. Lean `List.brecOn`'u bu yolla kurar. Şu tanım için

```lean
def alt : List Int → Int
  | [] => 0
  | [a] => a
  | a :: b :: l => a - b + alt l
example : alt [5, 3, 2] = 4 := rfl
```

`alt l` çağrısı `a :: b :: l` listesinin ikinci kuyruğu üzerindedir ve `#print alt._f` onu `x.2.1` olarak gösterir. `rfl` çalışır, çünkü her adım bir ι-adımı ya da bir izdüşümdür.

## İyi temelli özyineleme

`n` sayısının ikili basamak sayısı, kendini `n / 2` üzerinde çağırır. Bu, `n`'nin bir kurucuyla kurulmuş bir parçası değildir. Lean azalan bir ölçü ister ve fonksiyonu ℕ üzerindeki `<` bağıntısının iyi temelliliğinden kurar:

```lean
def bits (n : Nat) : Nat :=
  if n = 0 then 0 else bits (n / 2) + 1
termination_by n
decreasing_by omega
example : bits 6 = 3 := by simp [bits]
```

Burada `#print bits` şunu gösterir: `@[irreducible] def bits : ℕ → ℕ := WellFounded.Nat.fix ...`. `bits 6 = 3` eşitliğini ne `rfl` ne de `decide` ispatlar; `simp`, Lean'in tanım için ispatladığı denklemi kullanır. Nedeni, iyi temelli bağıntıların arkasındaki yüklemde, yani erişilebilirlikte yatar:

```text
inductive Acc {α : Sort u} (r : α → α → Prop) : α → Prop where
  | intro (x : α) (h : (y : α) → r y x → Acc r y) : Acc r x
```

Altındaki bütün elemanlar erişilebilirse bir eleman erişilebilirdir ve `WellFounded r`, her elemanın erişilebilir olduğunu söyler. `Acc r x` ispatı, kökü `x` olan ve `r y x` sağlayan her `y` için bir `Acc r y` alt ağacı bulunan bir ağaçtır (@fig:indt-acc).

::: figure fig:indt-acc {fig=f7-indt-acc width=1.0}
ℕ üzerinde `<` altında 3'ün erişilebilirlik ağacı. Her $n$ düğümünden her $m < n$ için bir dal çıkar ve her dal 0 yaprağında biter. `Acc` özyineleyicisi ağaç boyunca özyineleme yapar.
:::

::: proposition prop:indt-acc (Erişilebilirlik üzerinde özyineleme)
`r : α → α → Prop` ve `C : α → Sort v` olsun.

1. `Acc r x` ise her $i$ için $r\,x_{i+1}\,x_i$ sağlayan bir $x = x_0, x_1, x_2, \dots$ dizisi yoktur.
2. $\mathit{wf} : \mathrm{WellFounded}\,r$ ve $F : (x : \alpha) \to ((y : \alpha) \to r\,y\,x \to C\,y) \to C\,x$ olsun. $\mathit{fix}$ fonksiyonu, durumu $\lambda x\,h\,\mathit{ih}.\,F\,x\,\mathit{ih}$ olan `Acc.rec` özyineleyicisinin $\mathit{wf}\,x$ ispatına uygulanmasıyla verilsin. O zaman her $x$ için, önermesel bir eşitlik olarak,
$$ \mathit{fix}\,x = F\,x\,(\lambda y\,\_.\,\mathit{fix}\,y) $$
sağlanır.
:::

::: proof
1. `Acc.rec`'i `Prop` içine, “hiçbir azalan dizi $x$'ten başlamaz” motifiyle kullanın. `intro x h ih` durumunda, $x$'ten başlayan bir dizide $r\,x_1\,x$ vardır ve $\mathit{ih}\,x_1$, hiçbir azalan dizinin $x_1$'den başlamadığını söyler. Oysa $x_1, x_2, \dots$ böyle bir dizidir.
2. $a : \mathrm{Acc}\,r\,x$ için $\phi\,x\,a = \mathrm{Acc.rec}\,(\lambda x\,h\,\mathit{ih}.\,F\,x\,\mathit{ih})\,a$ yazın; böylece $\mathit{fix}\,x = \phi\,x\,(\mathit{wf}\,x)$ olur. `Acc`'in ι-kuralı $\phi\,x\,(\mathrm{intro}\,x\,h) \equiv F\,x\,(\lambda y\,p.\,\phi\,y\,(h\,y\,p))$ verir. Her $a : \mathrm{Acc}\,r\,x$ için $\phi\,x\,a = F\,x\,(\lambda y\,\_.\,\mathit{fix}\,y)$ eşitliğini, $a$ üzerinde `Prop` içine durum ayrımıyla ispatlayın, sonra $a = \mathit{wf}\,x$ alın. $a = \mathrm{intro}\,x\,h$ için `Acc r y` ispatları $h\,y\,p$ ve $\mathit{wf}\,y$ tanım gereği eşittir, çünkü ispat ilgisizliği Lean'in tanımsal eşitliğinin bir kuralıdır. Böylece $\lambda y\,p.\,\phi\,y\,(h\,y\,p) \equiv \lambda y\,\_.\,\mathit{fix}\,y$ olur ve ι-kuralı istenen sonucu verir.
:::

::: lean prop:indt-acc
:::

Madde 2'deki denklem bir teoremdir, bir adım değildir: `Acc`'in ι-kuralı yalnızca bir `intro x h` ispatında çalışır ve $\mathit{wf}\,x$, `intro`'ya indirgenmeyen lemmalar ve aksiyomlar kullanabilir. Lean'de `WellFounded.fix` ve `WellFounded.fix_eq` denklemi vardır ve yukarıdaki `bits`, ℕ için bir çeşidini kullanır. Elle şöyle yazılır:

```lean
noncomputable def bits' : Nat → Nat :=
  WellFounded.fix (wellFounded_lt (α := Nat)) fun n r =>
    if h : n = 0 then 0 else r (n / 2) (Nat.div_lt_self (Nat.pos_of_ne_zero h) (by decide)) + 1
theorem bits'_eq (n : Nat) : bits' n = if n = 0 then 0 else bits' (n / 2) + 1 := by
  rw [bits', WellFounded.fix_eq]
  split <;> rfl
```

Burada `rfl`, `bits' 6 = 3` üzerinde başarısız olur, ama `bits'_eq` ile dört yeniden yazma ve ardından `decide` bunu ispatlar: `alt` fonksiyonunun yapısal özyinelemesi çekirdekte hesaplanır, `bits'` fonksiyonunun iyi temelli özyinelemesi ise yalnızca denklemi üzerinden hesaplanır. Bu yüzden Lean böyle tanımları indirgenemez olarak işaretler ve yapısal özyinelemeyi tercih eder. Bölüm 10, `Prop` içinde yaşamasına rağmen herhangi bir `Sort` içine eleme yapabilen `Acc`'e geri döner.
