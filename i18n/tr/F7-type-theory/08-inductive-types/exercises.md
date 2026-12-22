---
title: Alıştırmalar
source: content/F7-type-theory/08-inductive-types/exercises.md
source_hash: "f81b12b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:indt-bool-rec {level=1}
@def:indt-recursor tanımına göre `Bool.rec`'in tipini ve iki ι-kuralını yazın. `fun _ => A` motifi ile bunun koşullu ifade olduğunu gösterin.
:::

::: exercise exr:indt-iota-tree {level=1}
`t = Tree.node Tree.leaf 7 Tree.leaf` olsun. `Tree.rec z s t` teriminin bir ι-adımından sonraki hâlini ve ι-adımlarının ulaştığı, özyineleyici içermeyen terimi yazın. Adım sayısı @prop:indt-iota ile uyuşuyor mu?
:::

::: exercise exr:indt-which-positive {level=1}
`T` tipinin şu kurucularından hangileri kesin pozitiftir? Kesin pozitif olmayan her biri için kötü geçişi belirtin.

1. `c : (Nat → T) → T`
2. `c : (T → Nat) → T`
3. `c : ((Nat → T) → Nat) → T`
4. `c : (n : Nat) → Fin n → T → T`
5. `c : Prod T T → T`
:::

::: exercise exr:indt-cases-on {level=1}
`casesOn : {motive : Nat → Sort u} → (n : Nat) → motive 0 → ((k : Nat) → motive (k + 1)) → motive n` fonksiyonunu `Nat.rec` ile tanımlayın ve iki ι-kuralını kontrol edin. Bunu kullanarak önceli tanımlayın.
:::

::: exercise exr:indt-add-mul {level=2}
Toplamayı ve çarpmayı, @sec:indt-system-t içinde $\mathit{pred}$'in yaptığı gibi ikinci argüman üzerinde özyineleme yapan T sistemi terimleri $\mathit{add}$ ve $\mathit{mul}$ olarak yazın. `examples/F7/indt` değerlendiricisinin $\mathit{add}\,\underline{m}\,\underline{n}$ ve $\mathit{mul}\,\underline{m}\,\underline{n}$ için attığı β-adımlarını ve ι-adımlarını $m$ ve $n$'nin fonksiyonları olarak sayın ve `indt -t` çıktısıyla karşılaştırın.
:::

::: exercise exr:indt-tree-rec {level=2}
`Tree.rec` ile düğüm sayısını veren `size : Tree α → Nat` fonksiyonunu ve her düğümde iki alt ağacın yerini değiştiren ayna görüntüsü `mirror : Tree α → Tree α` fonksiyonunu tanımlayın. `Prop` içine giden `Tree.rec` ile `size (mirror t) = size t` eşitliğini ispatlayın.
:::

::: exercise exr:indt-nat-w-bool {level=2}
$A = \mathrm{Bool}$, $B\,\mathrm{false} = \mathrm{Empty}$ ve $B\,\mathrm{true} = \mathrm{Unit}$ olsun ve $N = \mathrm{W}_{a : A}\,B\,a$ alın.

1. $\mathrm{zero}, \mathrm{succ}$ terimlerini tanımlayın ve $\mathrm{W.rec}$ ile $\mathit{dbl}\,\mathrm{zero} = \mathrm{zero}$ ve $\mathit{dbl}\,(\mathrm{succ}\,w) = \mathrm{succ}\,(\mathrm{succ}\,(\mathit{dbl}\,w))$ koşullarını sağlayan bir $\mathit{dbl} : N \to N$ fonksiyonu tanımlayın.
2. $\mathit{dbl}\,(\mathrm{succ}\,\mathrm{zero})$ değerini ι-adımlarıyla hesaplayın.
3. Her $f : \mathrm{Empty} \to N$ için $\mathit{dbl}\,(\mathrm{sup}\,\mathrm{false}\,f)$ ve $\mathrm{zero}$ terimlerinin tanımsal olarak eşit olduğunu, ama $\mathrm{sup}\,\mathrm{false}\,f$ ve $\mathrm{zero}$ terimlerinin tanımsal olarak eşit olmadığını ve fonksiyon genişlemesinin bunların eşit olduğunu ispatladığını gösterin.
:::

::: exercise exr:indt-ev {level=2}
@sec:indt-families içindeki `Ev` ailesi için:

1. İndisli tarife göre `Ev.rec` tipini yazın.
2. `Ev.rec` ile `Ev n → ∃ k, n = k + k` önermesini ispatlayın.
3. `Ev.rec` ve 3 indisinde başarısız olan bir motifle `¬ Ev 3` önermesini ispatlayın.
:::

::: exercise exr:indt-sigma {level=2}
`β : α → Type` için `Sigma β` bağımlı ikilisinin tek kurucusu `mk : (a : α) → β a → Sigma β` terimidir. İzdüşümlerini @prop:indt-projection ile tanımlayın, her birinin motifini yazın ve ikinci izdüşümün bir tipinin olması için neden birincinin ι-kuralının gerektiğini söyleyin.
:::

::: exercise exr:indt-acc-nat {level=2}
`Nat.rec` ile `∀ n : Nat, Acc (· < ·) n` önermesini ispatlayın. `fun n => ∀ m, m < n → Acc (· < ·) m` motifini kullanın.
:::

::: exercise exr:indt-compute {level=2 compute=true}
`Chapter` içindeki on altı bildirimi denetleyen ve doğru olanların her birinin özyineleyicisini ve ι-kurallarını yazdıran `indt -all` komutunu çalıştırın. Her özyineleyici tipini Lean'deki `#check @T.rec` çıktısıyla karşılaştırın ve her farkı açıklayın.
:::

::: exercise exr:indt-lean-wtype {level=2 lean=true}
@sec:indt-w-types içindeki `WTree α` ikili ağaçları için, düğüm sayısını veren `WTree.size : WTree α → Nat` fonksiyonunu `WType.elim` ile tanımlayın. `WTree.size (WTree.node l a r) = WTree.size l + WTree.size r + 1` eşitliğini `rfl` ile ispatlayın ve @fig:indt-w-tree içindeki ağacın boyutunu hesaplayın. Sonra `#check @WType.equivSigma` çıktısını okuyun ve tersinin `⟨a, f⟩` elemanını `WType.mk a f` elemanına gönderdiğini ispatlayın.
:::

::: lean exr:indt-lean-wtype
:::

::: exercise exr:indt-family-rec-type {level=3}
@thm:indt-recursor-type teoremini @def:indt-family içindeki tümevarımsal ailelere genişletin: indisli bir kurucunun küçük öncülünü yazın ve her ι-kuralının tipi koruduğunu gösterin. `Vec.rec` için `Vec.cons a v` noktasındaki adımı tam olarak kontrol edin.
:::

::: exercise exr:indt-negative-bool {level=3}
`E` tipinin tek kurucusu `mk : (E → Bool) → E` olsun ve `unmk : E → E → Bool`, `unmk (mk f) → f` adımıyla onun durum analizi olsun. `False` önermesinin bundan çıktığını ispatlayın. `E` tipinin `Type` içinde yaşadığına dikkat edin.
:::

::: exercise exr:indt-w-initial-list {level=3}
@thm:indt-w-initial teoremini `List α` için, $X \mapsto 1 + \alpha \times X$ funktörüyle ifade edin ve `List.rec` ile ispatlayın. Burada teklik için fonksiyon genişlemesinin gerekmediğini gösterin.
:::

::: exercise exr:indt-compile-alt {level=3}
@sec:indt-compile içindeki `alt` fonksiyonunu elle derleyin: $g$ fonksiyonu `alt` denklemlerini sağlasın diye @prop:indt-compile içindeki gibi `motive` ve `F` değerlerini verin ve $g\,[5, 3, 2]$ değerini $b_l$'den hesaplayın.
:::

::: exercise exr:indt-dybjer1994 {level=4 source=dybjer1994}
Dybjer, tümevarımsal aileler için bir kural şeması verir. Bunu $I$ tipinde tek bir indis için yazın: bir kurucu özyinelemeli olmayan $\vec{a}$ argümanlarını ve $(\vec{y} : \vec{B}) \to T\,(e(\vec{a}, \vec{y}))$ biçimindeki özyinelemeli argümanları alır ve $T\,(e_0(\vec{a}))$ döndürür. Eleme ve eşitlik kurallarını şemadan çıkarın, `Vec`, `Fin` ve `Ev` tiplerinin şemaya uyduğunu kontrol edin ve bir indisin neden özyinelemeli bir argüman kullanamayacağını söyleyin.
:::

::: exercise exr:indt-paulinmohring1993 {level=4 source=paulinmohring1993}
Tümevarımsal yapılar hesabında iki kurucusu olan tümevarımsal bir önerme yalnızca önermelere eleme yapar. Nedenini gösterin: `Or`'un `Type` içine giden bir eleyicisiyle `f (Or.inl a) = true` ve `f (Or.inr a) = false` olacak şekilde `f : A ∨ A → Bool` fonksiyonunu tanımlayın ve `A` önermesinin bir ispatından `False` önermesini ispat ilgisizliğini kullanarak ispatlayın. Hangi tümevarımsal önermeler bu kusur olmadan `Type` içine eleme yapabilir?
:::
