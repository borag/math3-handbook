---
title: Lean'de ulaşılabilirlik
source: content/D12-algorithms/06-graph-algorithms/08-gra-lean.md
source_hash: "a3833a29"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Mathlib'de yönlü çizgeler {#sec:gra-lean-link link=F4}

Bu kısım bölümü F4'e bağlar ve kitabın geri kalanı ona bağlı değildir. Mathlib'de, köşelerin bulunduğu bir `V` tipi üzerinde yönlü çizge için bir `Digraph V` yapısı vardır. Tek alanı olan `Adj : V → V → Prop`, hangi çiftlerin yay olduğunu söyler. Ulaşılabilirlik, bu bağıntının yansıyan geçişken kapanışı olan `Relation.ReflTransGen G.Adj`'dir; uzunluğu en az 1 olan yürüyüşler ise `Relation.TransGen G.Adj` verir. Aşağıdaki kod, yayları $01, 12, 20, 23$ olan dört köşeli bir çizge tanımlar.

```lean
def G : Digraph (Fin 4) where
  Adj u v := (u, v) ∈ [((0 : Fin 4), (1 : Fin 4)), (1, 2), (2, 0), (2, 3)]

instance : DecidableRel G.Adj := fun u v => by unfold G; infer_instance

example : Relation.ReflTransGen G.Adj 0 3 := by
  apply Relation.ReflTransGen.head (b := 1) (by decide)
  apply Relation.ReflTransGen.head (b := 2) (by decide)
  exact Relation.ReflTransGen.single (by decide)

example : Relation.TransGen G.Adj 0 0 :=
  .tail (.tail (.single (show G.Adj 0 1 by decide)) (show G.Adj 1 2 by decide))
    (show G.Adj 2 0 by decide)

example : ¬ G.Adj 3 0 := by decide

#check @Quiver.Path
-- @Quiver.Path : {V : Type u_2} → [Quiver V] → V → V → Type (max u_2 u_1)
```

İlk `example`, $0, 1, 2, 3$ yürüyüşünü her seferinde bir yay ekleyerek kurar: `head` bir yürüyüşün önüne bir yay koyar, `single` ise tek yaylık bir yürüyüştür. Sonlu bir listeye üyelik karar verilebilir olduğu için her yay `decide` ile kontrol edilir. İkinci `example`, `tail` ile sondan kurulan $0, 1, 2, 0$ döngüsüdür. Mathlib'de ayrıca `Quiver.Path` vardır. Bu tipin elemanları, yalnızca bir yürüyüşün var olduğu bilgisi değil, yürüyüşlerin kendisidir. @alg:gra-bellman-ford algoritmasının ebeveyn bağlantıları gibi bir yol döndüren bir program bu tipe daha iyi uyar.

## Karşılıklı ulaşılabilirlik

@sec:gra-strong kısmında $\leftrightarrow$ bağıntısının bir denklik bağıntısı olduğunun ispatı üç satırdır, Lean ispatı da öyledir.

```lean
def Mutual {V : Type*} (G : Digraph V) (u v : V) : Prop :=
  Relation.ReflTransGen G.Adj u v ∧ Relation.ReflTransGen G.Adj v u

theorem mutual_equivalence {V : Type*} (G : Digraph V) : Equivalence (Mutual G) where
  refl _ := ⟨.refl, .refl⟩
  symm h := ⟨h.2, h.1⟩
  trans h k := ⟨h.1.trans k.1, k.2.trans h.2⟩
```

`refl` alanı her iki yönde de uzunluğu 0 olan yürüyüşü kullanır. `symm` alanı iki yürüyüşün yerini değiştirir. `trans` alanı yürüyüşleri `ReflTransGen.trans` ile birleştirir: $u$'dan $v$'ye ve $v$'den $w$'ye, sonra $w$'den $v$'ye ve $v$'den $u$'ya. `Mutual G` bağıntısının sınıfları, @def:gra-strong-component tanımındaki güçlü bileşenlerdir. `Mutual` tanımı ve teorem yenidir.

## Yönsüz çizgeler

Yönsüz bir çizge için Mathlib, D1'in olgularını `SimpleGraph` için ifade eder.

```lean
example {V : Type*} (H : SimpleGraph V) : Equivalence H.Reachable :=
  H.reachable_is_equivalence

example {V : Type*} (H : SimpleGraph V) (hc : H.Connected) (u v w : V) :
    H.dist u w ≤ H.dist u v + H.dist v w :=
  hc.dist_triangle

#check @SimpleGraph.dist
-- @SimpleGraph.dist : {V : Type u_1} → SimpleGraph V → V → V → ℕ
```

`SimpleGraph.Reachable` ulaşılabilirliktir. Bu, sınıfları bağlantılı bileşenler olan bir denklik bağıntısıdır. `SimpleGraph.dist`, en kısa bir yürüyüşün ayrıtlarını sayar. Bu, genişlik öncelikli aramanın bulduğu uzaklıktır (@thm:bfs-distance) ve bağlantılı bir çizgede üçgen eşitsizliğini sağlar. Mathlib'de bir `Digraph` üzerinde ağırlıklı $\delta$ uzaklığı yoktur, bu yüzden @thm:gra-bellman-ford ve @thm:gra-floyd-warshall Lean'de ifade edilmemiştir.

## Kahn algoritması ve doğrusal genişlemeler

Lean'de bir program hesap da yapabilir. `kahn` fonksiyonu, @alg:gra-kahn algoritmasının adımını yineler: geriye kalan köşeler arasından, kendisine geriye kalan hiçbir köşeden yay girmeyen ilk köşeyi seçer. `fuel` argümanı adım sayısını sınırlar, böylece Lean özyinelemeyi kabul eder.

```lean
def kahn (n : ℕ) (arcs : List (ℕ × ℕ)) : List ℕ :=
  go n (List.range n) []
where
  go : ℕ → List ℕ → List ℕ → List ℕ
    | 0, _, out => out
    | fuel + 1, rest, out =>
      match rest.find? (fun v => arcs.all fun (u, w) => w != v || !rest.contains u) with
      | none => out
      | some v => go fuel (rest.erase v) (out ++ [v])

#eval kahn 6 [(0, 1), (0, 3), (1, 2), (3, 2), (3, 4), (2, 5), (4, 5)]
-- [0, 1, 3, 2, 4, 5]
#eval kahn 3 [(0, 1), (1, 2), (2, 1)]
-- [0]

example {α : Type*} (r : α → α → Prop) [IsPartialOrder α r] :
    ∃ s : α → α → Prop, IsLinearOrder α s ∧ r ≤ s :=
  extend_partialOrder r
```

@fig:gra-kahn içindeki çizgede $a, \dots, f$ köşeleri $0, \dots, 5$ olarak alınınca fonksiyon, resimdeki $a, b, d, c, e, f$ sırasını verir. İkinci çizgede $1, 2, 1$ döngüsü, @prop:gra-kahn içinde söylendiği gibi, 0'dan sonra çıktıyı engeller. Fonksiyon yenidir ve doğruluğu burada ispatlanmamıştır. Bu, iki girdi üzerinde yapılmış bir hesaptır.

Döngüsüz bir çizgede ulaşılabilirlik bir [[partial-order|kısmi sıralama]]dır ve topolojik sıra, onu genişleten bir tam sıralamadır. Mathlib'in `extend_partialOrder` teoremi, her $r$ kısmi sıralamasının, bağıntı olarak $r \le s$ olacak biçimde bir $s$ doğrusal sıralamasına genişletilebileceğini söyler. Sonlu döngüsüz bir çizge için bu, @thm:gra-topological-sort teoreminin varlık yarısıdır. Mathlib ispatı Zorn lemmasını kullanır ve sonsuz kümeler için de çalışır, ama bir sıra hesaplamaz. Mathlib'de ayrıca böyle bir doğrusal sıralamayı taşıyan bir tip olan `LinearExtension α` vardır. Bu bölümdeki $O(n + m)$ sınırları Lean'de ifade edilmemiştir.
