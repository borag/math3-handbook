---
title: "Tümevarımsal tipler"
source: content/F7-type-theory/08-inductive-types/02-indt-declarations.md
source_hash: "82ea7c07"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

T sisteminin kuralları içine yerleştirilmiş tek bir tümevarımsal tipi vardır. Bir ispat asistanı ise bunun yerine bir bildirim alır, onu denetler ve kuralları bildirimden üretir. F4, Lean bildirimlerini tiplerin tanımları olarak okudu (@def:typ-inductive-type); bu kısım onları kurallar olarak okur.

::: definition def:indt-declaration (Tümevarımsal bildirim)
Bir tümevarımsal bildirim, bir $T$ adı, $(p_1 : P_1) \cdots (p_k : P_k)$ parametreleri, bir $s$ sırası ve bir kurucu listesi verir. $T\,p_1 \cdots p_k$ yerine $T\,\vec{p}$ yazın. Her kurucunun bir tipi vardır:
$$ c : (a_1 : A_1) \to \cdots \to (a_m : A_m) \to T\,\vec{p}, $$
burada her $A_l$, $\vec{p}$ ile $a_1, \dots, a_{l-1}$ değişkenlerini kullanabilir. $A_l$ içinde $T$ geçiyorsa $a_l$ argümanı özyinelemelidir. O zaman $A_l$ biçimi $(y_1 : B_1) \to \cdots \to (y_r : B_r) \to T\,\vec{p}$ olmalıdır; hiçbir $B_j$ içinde $T$ bulunmaz ve $r = 0$ olabilir.
:::

::: lean def:indt-declaration
:::

Özyinelemeli bir argüman üzerindeki koşul kesin pozitifliktir; bu, @sec:indt-positivity kısmının konusudur. Lean'de bildirim `inductive` ile yazılır: parametreler addan sonra, kurucular `|` işaretinden sonra gelir. Parametreler her kurucuda aynıdır, bu yüzden Lean onları kurucu tiplerinden çıkarır ve kurucuların örtük argümanları yapar. Mathlib'in kendi `Tree` tanımı vardır, bu yüzden Mathlib açıkken bu bloğu bir ad alanına koyun:

```lean
inductive Tree (α : Type) where
  | leaf : Tree α
  | node (l : Tree α) (a : α) (r : Tree α) : Tree α
#check @Tree.node   -- {α : Type} → Tree α → α → Tree α → Tree α
```

Bu bölümde beş bildirim tekrar tekrar karşımıza çıkar: `Nat`, `List α`, `Tree α`, kurucuları `false` ve `true` olan `Bool` ve hiç kurucusu olmayan `Empty`. `Tree` dışındakilerin hepsi Lean'in çekirdeğinde bulunur.

## Dört kural

Bir bildirim dört kural verir. Bu kurallar, Martin-Löf'ün kendi teorisindeki her tip için verdiği dört tür kuralı izler; dördüncüsüne eşitlik kuralı denir [@martinlof1984]. `Tree α` için kurallar şunlardır; $C$ motifi, ağaçlar üzerinde bir tip ailesidir.

1. Oluşum: her `α : Type` için `Tree α : Type`.
2. Giriş: `Tree.leaf : Tree α` ve `l r : Tree α` ile `a : α` için `Tree.node l a r : Tree α`.
3. Eleme: `z : C Tree.leaf` ile, `l`, `a`, `r` ve `C l` ile `C r` değerlerinden `C (Tree.node l a r)` veren bir `s` fonksiyonundan, her `t` ağacı için bir `C t` değeri elde edilir.
4. Hesaplama: 3. kuraldaki fonksiyon `Tree.leaf` noktasında `z` verir; `Tree.node l a r` noktasında ise `s l a r` ifadesinin, bu fonksiyonun `l` ve `r` noktalarındaki değerlerine uygulanmış hâlini verir.

Oluşum ve giriş kuralları bildirimin kendisidir. Eleme kuralı yeni bir sabittir. Tipin bu sabitine **eleyici** (eliminator) denir. Eleyicinin tipi kuralı ifade eder, hesaplama kuralları ise onun çekirdekteki adımlarıdır. Lean, $T$ tipinin eleyicisine `T.rec` özyineleyicisi der. Özyineleyici adı fonksiyon tanımlamak için kullanılmasını, eleyici adı ise kuralın mantıktaki yerini vurgular; bu yer, Bölüm 3'teki elemelerin yanındadır. Lean ondan başka eleyiciler üretir; örneğin tümevarım hipotezlerini bırakan `T.casesOn` bunlardan biridir.

İki uç durum kuralların ne söylediğini gösterir. `Bool` tipinin argümansız iki kurucusu vardır, bu yüzden eleyicisi `false` için bir değer ve `true` için bir değer alır: bu, tipi değere bağlı olabilen koşul ifadesidir. `Empty` tipinin kurucusu yoktur, bu yüzden eleyicisi hiçbir durum istemez:

```lean
#check @Empty.rec   -- Empty.rec : (motive : Empty → Sort u_1) → (t : Empty) → motive t
```

`Empty` tipindeki bir terimden her tipin bir terimi elde edilir. `False` önermesinin `Prop` içinde aynı bildirimi vardır ve eleyicisi, $\bot$'tan her önermenin çıktığını söyleyen, Bölüm 3'teki kuraldır. Hiçbir durum motifi belirlemediği için motif açık bir argümandır.

Bölümün programı bir bildirimi Lean'e yakın bir sözdiziminde okur; her kurucu tipi tam olarak yazılır. `ParseDecl`, ikili ağaçları şöyle alır:

```text
inductive Tree (α : Type) | leaf : Tree α | node : (l : Tree α) → (a : α) → (r : Tree α) → Tree α
```

`Chapter` ise bölümün bildirimlerini bu biçimde tutar; @sec:indt-positivity kısmındaki kötü bildirimler de bunların arasındadır.
