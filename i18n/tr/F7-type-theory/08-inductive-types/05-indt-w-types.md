---
title: "W-tipleri"
source: content/F7-type-theory/08-inductive-types/05-indt-w-types.md
source_hash: "f5878339"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Martin-Löf, diğerlerini içinde barındıran tek bir tümevarımsal tip buldu [@martinlof1984]. Değerleri iyi temelli ağaçlardır: bir düğüm bir etiket taşır ve etiket, düğümden kaç dalın çıktığını ve dalların nasıl indislendiğini söyler.

::: definition def:indt-w-type (W-tipi)
$A$ bir tip ve $B : A \to \mathrm{Type}$ olsun. $\mathrm{W}_{a : A}\,B\,a$ **W-tipi** (W-type), tek bir kurucusu olan şu tümevarımsal tiptir:
$$ \mathrm{sup} : (a : A) \to (B\,a \to \mathrm{W}_{a : A}\,B\,a) \to \mathrm{W}_{a : A}\,B\,a. $$
$\mathrm{sup}\,a\,f$ değeri, $a$ etiketli bir düğümdür ve her $b : B\,a$ için bir $f\,b$ alt ağacı vardır. $B\,a$ boş olan bir $a$ etiketi bir yaprak oluşturur.
:::

::: lean def:indt-w-type
:::

Burada $(a : A) \to \dots$ ifadesi, @def:dept-pi içindeki $\Pi a{:}A.\dots$ Π-tipinin Lean gösterimidir. $\mathrm{sup}$'ın $B\,a \to \mathrm{W}$ tipindeki argümanı kesin pozitiftir ve sonucu $\mathrm{W}$'dir, bu yüzden @def:indt-recursor içindeki tarif uygulanır. $\mathrm{W}_{a : A}\,B\,a$ yerine $\mathrm{W}$ yazarsak özyineleyici ve onun ι-kuralı şöyledir:
$$ \begin{aligned} \mathrm{W.rec} : {} & \{\mathrm{motive} : \mathrm{W} \to \mathrm{Sort}\,u\} \\ &\to \big((a : A) \to (f : B\,a \to \mathrm{W}) \to ((b : B\,a) \to \mathrm{motive}\,(f\,b)) \to \mathrm{motive}\,(\mathrm{sup}\,a\,f)\big) \\ &\to (t : \mathrm{W}) \to \mathrm{motive}\,t, \end{aligned} $$
$$ \mathrm{W.rec}\,s\,(\mathrm{sup}\,a\,f) \to s\,a\,f\,(\lambda b.\,\mathrm{W.rec}\,s\,(f\,b)). $$
Bu, Martin-Löf'ün eleme kuralıdır. Lean'de bu tip, `β : α → Type` için `WType β` olarak geçer ve $\mathrm{sup}$ yerine `WType.mk` kurucusu kullanılır.

## Sayılar ve ağaçlar

Doğal sayılar için iki etiket alın: dalı olmayan `zero` ve tek dalı olan `succ`. Mathlib bunları `WType.Natα` olarak tanımlar ve `WType.Natβ zero = Empty`, `WType.Natβ succ = Unit` olur. @fig:indt-w-tree 2'nin ağacını çiziyor.

::: figure fig:indt-w-tree {fig=f7-indt-w-tree width=1.0}
İki W-ağacı. Solda, 2 sayısı $\mathrm{sup}\,\mathrm{succ}\,(\lambda \_.\,\mathrm{sup}\,\mathrm{succ}\,(\lambda \_.\,\mathrm{sup}\,\mathrm{zero}\,e))$ olarak gösterilmiştir; $e$ boş tipten çıkan fonksiyondur. Sağda, kökü $5$ olan, solunda bir yaprak, sağında $6$ düğümü bulunan ikili ağaç vardır; etiketler `Option Nat` içindedir ve dallar `Bool` ile indislenmiştir.
:::

::: proposition prop:indt-nat-w (W-tipi olarak ℕ)
$N = \mathrm{W}_{a : \mathrm{Nat}\alpha}\,\mathrm{Nat}\beta\,a$ olsun ve $\mathit{to} : \mathbb{N} \to N$ ile $\mathit{from} : N \to \mathbb{N}$ fonksiyonlarını şöyle tanımlayın:
$$ \begin{gathered} \mathit{to}\,0 = \mathrm{sup}\,\mathrm{zero}\,e, \quad \mathit{to}\,(n + 1) = \mathrm{sup}\,\mathrm{succ}\,(\lambda \_.\,\mathit{to}\,n), \\ \mathit{from}\,(\mathrm{sup}\,\mathrm{zero}\,f) = 0, \quad \mathit{from}\,(\mathrm{sup}\,\mathrm{succ}\,f) = \mathit{from}\,(f\,()) + 1, \end{gathered} $$
burada $e : \mathrm{Empty} \to N$ boş tipten çıkan fonksiyondur. O zaman her $n$ için $\mathit{from}\,(\mathit{to}\,n) = n$ olur ve fonksiyon genişlemesiyle her $w$ için $\mathit{to}\,(\mathit{from}\,w) = w$ olur.
:::

::: proof
$\mathit{to}$ dönüşümü `Nat.rec`'tir, $\mathit{from}$ ise etiket üzerinde durum ayrımı yapan `W.rec`'tir, bu yüzden eşitlikler ι-adımlarıdır. $n$ üzerinde tümevarımla $\mathit{from}\,(\mathit{to}\,(n+1)) = \mathit{from}\,(\mathit{to}\,n) + 1 = n + 1$ olur.

Diğer yön için $N$'nin önermelere giden özyineleyicisini kullanın. $\mathrm{sup}\,\mathrm{zero}\,f$ noktasında $\mathit{to}\,0 = \mathrm{sup}\,\mathrm{zero}\,e$ elde ederiz ve fonksiyon genişlemesiyle $e = f$ olur, çünkü `Empty`'den çıkan iki fonksiyon her noktada aynı değeri alır. $\mathrm{sup}\,\mathrm{succ}\,f$ noktasında hipotez, her $b : \mathrm{Unit}$ için $\mathit{to}\,(\mathit{from}\,(f\,b)) = f\,b$ eşitliğidir. O zaman $\mathit{to}\,(\mathit{from}\,(\mathrm{sup}\,\mathrm{succ}\,f)) = \mathrm{sup}\,\mathrm{succ}\,(\lambda \_.\,\mathit{to}\,(\mathit{from}\,(f\,())))$ olur. Buradaki fonksiyon, tek nokta $()$'de $f$ ile aynı değeri alır, bu yüzden fonksiyon genişlemesiyle $f$'ye eşittir.
:::

::: lean prop:indt-nat-w
:::

Mathlib'de bu dönüşümler `WType.ofNat` ve `WType.toNat` adıyla, denklik de `WType.equivNat` adıyla bulunur. Bir liste, etiketleri `Option α` olan bir ağaçtır: `none`'ın dalı yoktur, `some a`'nın kuyruk için bir dalı vardır. İkili ağacın etiketleri aynıdır, ancak `some a` noktasında `Bool` ile indislenmiş iki dal vardır:

```lean
example : WType.toNat (WType.ofNat 3) = 3 := rfl
#check WType.equivNat   -- WType.equivNat : WType WType.Natβ ≃ ℕ

def TreeB (α : Type) : Option α → Type
  | none => Empty
  | some _ => Bool
abbrev WTree (α : Type) := WType (TreeB α)
def WTree.leaf {α : Type} : WTree α := ⟨none, Empty.elim⟩
def WTree.node {α : Type} (l : WTree α) (a : α) (r : WTree α) : WTree α :=
  ⟨some a, fun b : Bool => cond b r l⟩
theorem leaf_eq {α : Type} (f : TreeB α none → WTree α) : (⟨none, f⟩ : WTree α) = WTree.leaf := by
  congr
  funext e
  exact e.elim
#print axioms leaf_eq   -- 'leaf_eq' depends on axioms: [Quot.sound]
```

`leaf_eq` teoremi tek bir yaprak olduğunu söyler ve ispatı, Lean'in `funext`'i ispatladığı aksiyom olan `Quot.sound`'u kullanır.

## Başlangıç cebiri

Motif ağaca bağlı değilse, bir W-tipinin özyineleyicisi bir katlamadır. Bir etiketten ve dalların değerlerinden bir değer kurmanın bir yolunu, bütün ağaçlar üzerinde bir fonksiyona çevirir. Bu, katlama eşitliğini sağlayan tek fonksiyondur. Aşağıda $\Sigma_{a : A}\,X$, @def:dept-sigma içindeki $\Sigma a{:}A.X$ Σ-tipidir ve ikililerini $\langle a, r \rangle$ diye yazarız.

::: theorem thm:indt-w-initial (W-tipleri başlangıç cebirleridir)
$C$ bir tip ve $c : (\Sigma_{a : A}\,(B\,a \to C)) \to C$ olsun. O zaman $h = \mathrm{W.rec}\,(\lambda a\,f\,r.\,c\,\langle a, r \rangle) : \mathrm{W} \to C$ fonksiyonu, bütün $a$ ve $f$ için
$$ h\,(\mathrm{sup}\,a\,f) = c\,\langle a, h \circ f \rangle $$
eşitliğini tanımsal eşitlik olarak sağlar. Fonksiyon genişlemesiyle, aynı eşitliği sağlayan her $k : \mathrm{W} \to C$ fonksiyonu her ağaçta $h$'ye eşittir.
:::

::: proof
ι-kuralı gereğince $h\,(\mathrm{sup}\,a\,f) \to c\,\langle a, \lambda b.\,h\,(f\,b) \rangle$ olur ve $\lambda b.\,h\,(f\,b)$ ifadesi $h \circ f$'dir. Teklik için $k\,t = h\,t$ eşitliğini $t$ üzerinde tümevarımla ispatlayın. $\mathrm{sup}\,a\,f$ noktasında hipotez, her $b : B\,a$ için $k\,(f\,b) = h\,(f\,b)$ verir. Bu yüzden fonksiyon genişlemesiyle $k \circ f = h \circ f$ olur ve
$$ k\,(\mathrm{sup}\,a\,f) = c\,\langle a, k \circ f \rangle = c\,\langle a, h \circ f \rangle = h\,(\mathrm{sup}\,a\,f). $$
:::

::: lean thm:indt-w-initial
:::

Böylece $\mathrm{sup}$, $\mathrm{W}$'yi $X \mapsto \Sigma_{a : A}\,(B\,a \to X)$ funktörü için başlangıç cebiri yapar. Lean'de $h$, `WType.elim C c` olarak bulunur ve `WType.equivSigma`, tersi $\mathrm{sup}$ olan $\mathrm{W} \simeq \Sigma_{a : A}\,(B\,a \to \mathrm{W})$ denkliğini verir.

## Hangi tipler W-tipidir

İndisi olmayan bir bildirim alın. Bu bildirimde her özyinelemeli argümanın tipi $(\vec{y} : \vec{B}) \to T\,\vec{p}$ biçimindedir ve hiçbir argüman tipi bir özyinelemeli argüman kullanmaz. Etiket, özyinelemeli olmayan argümanlarının değerleriyle birlikte bir $c_j$ kurucusudur. Bu etiketteki dallar ise, $\vec{y}$ değerleriyle birlikte bir $l$ özyinelemeli argümanıdır; $r = 0$ olduğunda dal tipi $\mathrm{Unit}$'tir.

W-tipinin özyineleyicisi, ι-kuralları tanım gereği geçerli olan bir katlama verir. Ancak tümevarım ilkesi fonksiyon genişlemesi ister: bu ilke, bütün $\mathrm{sup}\,\mathrm{zero}\,f$ ağaçlarını kodlanmış sıfıra eşit yapar. Fonksiyon genişlemesiyle kodlama, @prop:indt-nat-w önermesindeki gibi bir denkliktir. Aileler için, her indiste etiketleri olan indisli W-tipleri gerekir. Bu nedenlerle Lean, Coq ve Agda tümevarımsal bildirimleri temel alır ve `WType`'ı da tümevarımsal tiplerden yalnızca biri olarak tutar.

::: check chk:indt-w
1. Hangi etiketler ve hangi dal tipleri, `α` üzerindeki listeleri bir W-tipi yapar?
2. `WType.ofNat 0` hangi ağaçtır?
:::
