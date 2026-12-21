---
title: Lean'de bağımlı tipler
source: content/F7-type-theory/07-dependent-types/07-dept-lean.md
source_hash: "b07e3ea0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean, $\Pi x{:}A.B$ ifadesini `(x : A) → B` ya da `∀ x : A, B` biçiminde, $\Sigma x{:}A.B$ ifadesini ise `Sigma (fun x : A => B)` için bir gösterim olan `(x : A) × B` biçiminde yazar.

```lean
#check @Vector.append
example : ((n : Nat) → Vector Nat n) = (∀ n : Nat, Vector Nat n) := rfl
example : ((n : Nat) × Fin (n + 1)) = Sigma (fun n : Nat => Fin (n + 1)) := rfl
#check ((n : Nat) ×' n > 2)
#check {n : Nat // n > 2}
```

İlk satır, @fig:dept-opening içindeki fonksiyonun tipini yazdırır:

```text
@Vector.append : {α : Type u_1} → {n m : Nat} → Vector α n → Vector α m → Vector α (n + m)
```

## Örtük argümanlar

`Vector.append` fonksiyonunun süslü parantez içindeki bağlayıcıları örtüktür: Lean bunları vektörlerin tiplerinden bulur. Bu, ayrıntılandırmanın (@def:tac-elaboration) bir hizmetidir, tip teorisinde bir değişiklik değildir: çekirdek (@def:tac-proof-kernel) terimi beş argümanın hepsiyle denetler.

@fig:dept-elaboration tek bir kullanımı izliyor. `v : Vector Nat 2` ve `w : Vector Nat 3` olmak üzere `Vector.append v w` için ayrıntılandırıcı ${?}\alpha$, ${?}n$ ve ${?}m$ metadeğişkenlerini üretir. `Vector Nat 2 =?= Vector ?α ?n` problemi ${?}\alpha := \mathrm{Nat}$ ve ${?}n := 2$ sonucunu verir, ikinci vektör de ${?}m := 3$ sonucunu verir. Çekirdek, `@` işaretinin örtük bağlayıcıları kapattığı `@Vector.append Nat 2 3 v w` terimini denetler:

```lean
def v : Vector Nat 2 := #v[1, 2]
def w : Vector Nat 3 := #v[3, 4, 5]
#check Vector.append v w
#check @Vector.append Nat 2 3 v w
example : Vector Nat 5 := Vector.append v w
```

Her iki `#check` satırı da `v.append w : Vector Nat (2 + 3)` yazdırır. Son satır çevrim kuralıyla geçer, çünkü `2 + 3` hesaplanınca `5` olur.

::: figure fig:dept-elaboration {fig=f7-dept-elaboration width=1.0}
`Vector.append v w` ifadesinin ayrıntılandırılması: her örtük argüman için bir metadeğişken, `v` ve `w` tipleriyle birleştirme ve tam terimin çekirdeğe verilmesi. Çekirdek terimi yeniden denetler.
:::

Çekirdek, tanımsal eşitliğe @sec:dept-checking kısmından farklı bir yolla karar verir. İki tarafı yalnızca başları karşılaştırılabilir olana kadar indirger, tanımları ancak zorunlu olduğunda açar ve η ile ispat ilgisizliği gibi kurallar ekler.

## Çevrim iş başında

Kendi yazdığımız bir vektör tipi, çevrim kuralının nerede işe yaradığını ve nerede yaramadığını gösterir. `Nat` üzerindeki toplama, ikinci argüman üzerinde özyinelemeyle tanımlanır. Bu yüzden `n + 0` hesaplanınca `n` olur, ama `n` bir değişkense `0 + n` hesaplanmaz.

```lean
namespace Dept
inductive Vec (α : Type) : Nat → Type where
  | nil : Vec α 0
  | cons {n : Nat} : α → Vec α n → Vec α (n + 1)

def Vec.append {α : Type} {m : Nat} : {n : Nat} → Vec α n → Vec α m → Vec α (m + n)
  | _, .nil, w => w
  | _, .cons a v, w => .cons a (Vec.append v w)

example {α : Type} {n : Nat} (v : Vec α n) : Vec α (n + 0) := v
example {α : Type} {n : Nat} (v : Vec α n) : Vec α (0 + n) := by
  rw [Nat.zero_add]; exact v
end Dept
```

`Vec.append` fonksiyonunun durumları `Vec α m` ile `Vec α (m + 0)` ve `(m + n) + 1` ile `m + (n + 1)` karşılaştırmalarını gerektirir ve ikisi de hesaplamayla sağlanır. Sonuç tipi `Vec α (n + m)` olsaydı durumlar `0 + m` ve `n + 1 + m` ifadelerini gerektirirdi ve bunlar hesaplanmaz. Lean iki durumu da reddeder. İkincisi için verilen ileti şudur:

```text
Type mismatch
  cons a (append v w)
has type
  Vec α (n✝ + m + 1)
but is expected to have type
  Vec α (n✝ + 1 + m)
```

İki tip her sayı için eşittir, ama bu ancak tümevarımla gösterilir ve çevrim kuralı tümevarım yapmaz. Son örnek çareyi gösterir: `Nat.zero_add` ile yeniden yazma, hedefi bir `0 + n = n` ispatı boyunca değiştirir. `0 + n = n` bir özdeşlik tipidir; özdeşlik tipleri Bölüm 11'in konusudur.

::: check chk:dept-lean
1. `Vector.append` fonksiyonunun tipini, bütün bağlayıcılar açık olacak şekilde, @def:dept-pi tanımındaki bir terim olarak yazın.
2. `Vector.append v w` ifadesinde ayrıntılandırıcı neyi çözer ve sonucu ne denetler?
3. `example {n : Nat} (v : Dept.Vec Nat n) : Dept.Vec Nat (n + 1 + 0) := Dept.Vec.cons 0 v` tip denetiminden geçer mi?
:::
