---
title: "Terimlere bağlı tipler"
source: content/F7-type-theory/07-dependent-types/01-dept-why.md
source_hash: "4824f6e9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F4, Lean'de tip ailelerini tanıtmıştı (@sec:typ-dependent): `Fin n`, `n`'den küçük sayıları tutar, `Vector α n`, uzunluğu `n` olan listeleri tutar ve bir `P n` önermesi her `n` için bir ispat tipi verir. Böyle bir ailenin terimini döndüren bir fonksiyonun bağımlı fonksiyon tipi vardır (@def:typ-dependent-function-type): sonucunun tipi, argümanının adını içerir.

```lean
#check @Vector.replicate
example : Vector Nat 3 := Vector.replicate 3 0
example (n : Nat) : Fin (n + 1) := 0
example : ∀ n : Nat, n + 0 = n := fun _ => rfl
```

```text
@Vector.replicate : {α : Type u_1} → (n : Nat) → α → Vector α n
```

F sisteminde böyle bir tip yoktur: `3` gibi bir terim tiplerinin içinde hiçbir zaman görünmez.

Üç şey değişir: yeni tip kurucuları Π (@sec:dept-pi) ve Σ (@sec:dept-sigma) gelir, önceki sistemler tek bir küpün köşeleri olur (@sec:dept-cube, @sec:dept-coc) ve bir denetleyicinin hesap yapması gerekir. Yukarıdaki son satır tip denetiminden geçer, çünkü `n + 0` hesaplanınca `n` olur. @sec:dept-checking, bir denetleyicinin bu tür eşitliklere nasıl karar verdiğini gösterir ve @sec:dept-lean yeniden Lean'e döner.

Formal sistemlerde bölüm boyunca kullanılan örnekler şu sabitleri kullanır:

$$ \mathrm{Nat} : \mathrm{Type}, \quad \mathrm{zero} : \mathrm{Nat}, \quad \mathrm{succ} : \mathrm{Nat} \to \mathrm{Nat}, \quad \mathrm{Vec} : \mathrm{Nat} \to \mathrm{Type}, $$ {#eq:dept-signature}

$$ \mathrm{nil} : \mathrm{Vec}\,\mathrm{zero}, \qquad \mathrm{cons} : \Pi n{:}\mathrm{Nat}.\ \mathrm{Nat} \to \mathrm{Vec}\,n \to \mathrm{Vec}\,(\mathrm{succ}\,n). $$

Vektörler sayıları tutar ve $\mathrm{cons}$ önce kuyruğun uzunluğunu alır. `examples/F7/dept` içindeki `Vectors` fonksiyonu bu sabitleri, $\mathrm{one} := \mathrm{succ}\,\mathrm{zero}$ tanımıyla birlikte bildirir.

::: check chk:dept-why
1. Şu tiplerden hangileri bir terime bağlıdır: `Nat → Nat`, `Fin 3`, `(n : Nat) → Fin (n + 1)`, `(α : Type) → α → α`?
2. $\mathrm{cons}\,\mathrm{zero}$ ifadesinin tipini yazın.
:::
