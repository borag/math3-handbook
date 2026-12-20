---
title: Lean'de ordinal aritmetiği
source: content/F3-set-theory/05-ordinal-arithmetic/08-oar-lean.md
source_hash: "5e3a6693"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, Mathlib'in bu bölümdeki aritmetiği nasıl ifade ettiğini gösterir. F1'de olduğu gibi, Lean'i çalıştırmadan da okuyabilirsiniz ve metin her satırı açıklar. Bütün listeler Lean 4 ve Mathlib ile kontrol edildi.

Mathlib'in ordinalleri, @sec:wo-lean içindeki gibi, izomorfizma farkıyla iyi sıralamalardır. Mathlib toplamı ve çarpımı, @def:oar-ordered-sum ve @def:oar-ordered-product içindeki sıralamaların tipleri olarak tanımlar ve @def:oar-addition ile @def:oar-multiplication içindeki özyineleme denklemlerini teorem olarak ispatlar. Yani bizim sıramızın tersine, sıralama resimlerinden özyinelemeye gider. Mathlib, $\omega$ ordinalini `ω` diye yazar. Bu, `Ordinal.omega0` için bir gösterimdir ve `open Ordinal in` satırı onu kullanılabilir yapar.

## Toplama

```lean
open Ordinal in
example {α β : Type} (r : α → α → Prop) (s : β → β → Prop)
    [IsWellOrder α r] [IsWellOrder β s] :
    type (Sum.Lex r s) = type r + type s :=
  type_sum_lex r s

open Ordinal in
example : (1 : Ordinal) + ω = ω := one_add_omega0

open Ordinal in
example : (1 : Ordinal) + ω ≠ ω + 1 := by
  rw [one_add_omega0]
  exact (Order.lt_add_one_iff.mpr le_rfl).ne

example (a b c : Ordinal) (h : a + b = a + c) : b = c :=
  add_left_cancel h
```

`α ⊕ β` tipi, `α` tipinin bir kopyasını ve `β` tipinin bir kopyasını tutar. `Sum.Lex r s` sıralaması birinci kopyada `r` sıralamasını, ikinci kopyada `s` sıralamasını kullanır ve birinci kopyanın her elemanını ikinci kopyanın her elemanının altına koyar. Böylece ilk örnek @prop:oar-add-type önermesidir. İkinci ve üçüncü örnekler $1 + \omega = \omega \ne \omega + 1$ ifadesidir. Üçüncüde `rw`, $1 + \omega$ ifadesini $\omega$ yapar ve hedef $\omega \ne \omega + 1$ olur. `Order.lt_add_one_iff` lemması, ancak ve ancak $a \le b$ ise $a < b + 1$ olduğunu söyler. $\omega \le \omega$ ispatı olan `le_rfl` ile birlikte $\omega < \omega + 1$ verir ve `.ne` kesin bir eşitsizliği $\ne$ ifadesine çevirir. Son örnek, soldan sadeleştirmedir (@prop:oar-add-laws içindeki madde 4). Mathlib bunu bu türden bütün sıralı yapılar için bir kez ispatlar. Bu yüzden adın önünde `Ordinal.` yoktur.

## Çarpma

```lean
open Ordinal in
example {α β : Type} (r : α → α → Prop) (s : β → β → Prop)
    [IsWellOrder α r] [IsWellOrder β s] :
    type (Prod.Lex s r) = type r * type s :=
  type_prod_lex r s

open Ordinal in
example : (2 : Ordinal) * ω = ω :=
  mul_omega0 (by norm_num) (ofNat_lt_omega0 2)

open Ordinal in
example : ω * 2 = ω + ω := Ordinal.mul_two ω

example (a b c : Ordinal) : a * (b + c) = a * b + a * c := mul_add a b c
```

`β × α` içindeki ikililer üzerindeki `Prod.Lex s r` sıralaması, önce birinci koordinatları `s` ile, sonra ikinci koordinatları `r` ile karşılaştırır. Tipi $\operatorname{type}(r) \cdot \operatorname{type}(s)$ olur ve çarpanlar koordinatların tersi sıradadır. Bu, @prop:oar-mul-type önermesidir. Orada da $A \otimes B$ çarpımı önce $B$ içindeki koordinatı karşılaştırır. `mul_omega0` lemması, $0 < a < \omega$ için $a \cdot \omega = \omega$ olduğunu söyler. $a = 2$ için iki hipotezi `norm_num` ve `ofNat_lt_omega0` sağlar. Üçüncü örnek $\omega \cdot 2 = \omega + \omega$ eşitliğidir ve bu ordinal $\omega$ değildir. Sonuncusu, soldan dağılma yasasıdır (@prop:oar-mul-laws içindeki madde 3). Mathlib'de ordinaller için sağdan dağılma yasası yoktur, çünkü o yanlıştır.

## Üs alma

```lean
open Ordinal in
example (a : Ordinal) : a ^ (0 : Ordinal) = 1 := opow_zero a

open Ordinal in
example (a b : Ordinal) : a ^ (b + 1) = a ^ b * a := opow_add_one a b

open Ordinal in
example {a b : Ordinal} (ha : a ≠ 0) (hb : Order.IsSuccLimit b) :
    a ^ b = ⨆ x : Set.Iio b, a ^ x.1 :=
  opow_limit ha hb

open Ordinal in
example : (2 : Ordinal) ^ ω = ω := ofNat_opow_omega0 2

open Ordinal in
example (a b c : Ordinal) : a ^ (b + c) = a ^ b * a ^ c := opow_add a b c

open Ordinal in
example (a b c : Ordinal) : a ^ (b * c) = (a ^ b) ^ c := opow_mul a b c
```

İlk üç örnek, @def:oar-exponentiation içindeki üç durumdur. Ardıl durumu `opow_add_one` ile verilir. Mathlib bunu `b + 1` yerine `Order.succ b` kullanan `Ordinal.opow_succ` olarak da ifade eder ama artık bu adı kullanımdan kalkmış olarak işaretler. Limit durumunda `Set.Iio b`, `b` değerinin altındaki ordinallerin kümesidir ve `⨆ x : Set.Iio b, a ^ x.1`, bu $x$ değerleri üzerinde $a^x$ değerlerinin supremumudur. $a \ne 0$ hipotezi vardır, çünkü $0^\lambda = 0$ değeri, $0^0 = 1$ değerini de içeren $0^x$ değerlerinin supremumu değildir. Dördüncü örnek $2^\omega = \omega$ eşitliğidir. Son ikisi @prop:oar-exp-laws içindeki madde 2 ve 3'tür.

## Bölme ve normal biçim

```lean
open Ordinal in
example (a b : Ordinal) : b * (a / b) + a % b = a := div_add_mod a b

open Ordinal in
example (a b : Ordinal) (hb : b ≠ 0) : a % b < b := mod_lt a hb

open Ordinal in
example (b o : Ordinal) :
    (CNF b o).foldr (fun p r ↦ b ^ p.1 * p.2 + r) 0 = o :=
  CNF.foldr b o

open Ordinal in
example : CNF ω (ω ^ (2 : Ordinal) * 2 + 3) = [(2, 2), (0, 3)] := by
  have h3 : (3 : Ordinal) < ω := ofNat_lt_omega0 3
  rw [CNF.opow_mul_add one_lt_omega0 (by norm_num) (ofNat_lt_omega0 2)
      (h3.trans_le (left_le_opow ω (by norm_num)))]
  rw [CNF.of_lt (by norm_num) h3]
```

İlk iki örnek @thm:oar-division teoremidir: `a / b`, $a = b \cdot q + r$ eşitliğindeki $q$ bölümüdür ve `a % b`, $r$ kalanıdır. `CNF b o` fonksiyonu, $o$ ordinalinin $b$ tabanındaki normal biçimini, @def:oar-normal-form içindeki üslerden ve katsayılardan oluşan $(\beta_i, c_i)$ ikililerinin listesi olarak verir. Üçüncü örnek, listenin $o$ ordinalini geri verdiğini söyler: `foldr` listeyi sağdan başlayarak dolaşır ve o ana kadarki toplamın önüne $b^{\beta_i} \cdot c_i$ ekler. Bu, @thm:oar-cantor-normal-form teoreminin varlık kısmıdır.

Son örnek, $\omega^2 \cdot 2 + 3$ ordinalinin normal biçimini hesaplar. `CNF.opow_mul_add` lemması, $0 < c < b$ ve $r < b^e$ için $b^e \cdot c + r$ ordinalinin biçiminin, $r$ ordinalinin biçiminin önüne $(e, c)$ ikilisi konarak elde edildiğini söyler. Dört hipotezi $1 < \omega$, $2 \ne 0$, $2 < \omega$ ve $3 < \omega^2$ ifadeleridir. Sonra `CNF.of_lt` lemması, $3 < \omega$ sayısının biçimini $[(0, 3)]$ olarak verir. Üs `(2 : Ordinal)` diye yazılır. Düz bir `2` doğal sayı olurdu ve lemma eşleşmezdi.

## Mathlib'de olmayanlar

Mathlib'de epsilon sayıları vardır. Bunlar Veblen fonksiyonları dosyasında `Ordinal.epsilon` adıyla bulunur ve $\varepsilon_0$ için `ε₀` kullanılır. Ayrıca $\varepsilon_0$ altındaki ordinaller için Cantor normal biçiminde gösterimlerin bulunduğu bir `NONote` tipi vardır. Bu tipte @sec:oar-computing içindeki karşılaştırma, toplama ve çarpma bulunur. Kalıtsal $b$ tabanı gösterimi ve Goodstein dizileri yoktur, bu yüzden @thm:oar-goodstein Mathlib'de yoktur.
