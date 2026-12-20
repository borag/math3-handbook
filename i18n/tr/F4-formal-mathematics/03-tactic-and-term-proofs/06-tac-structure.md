---
title: Yapılandırılmış ispatlar
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/06-tac-structure.md
source_hash: "719ceeb7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

On satırlık bir ispat bir liste gibi okunabilir. Elli satırlık bir ispatın ise bir yapıya ihtiyacı vardır: okuyucu hangi olguların hangi sırayla ispatlandığını ve her durumun nerede bittiğini görebilmelidir. Lean'in bunun için araçları vardır ve bunlar kâğıt üzerindeki bir ispatın kullandığı araçların aynısıdır: adlandırılmış adımlar, hedefin indirgenmesi ve durumlar. Bu kısım bu araçları ve Mathlib'in izlediği yerleşim kurallarını gösteriyor.

## Adlandırılmış adımlar: have ve suffices

`have h : A := by tac` taktiği `A` olgusunu ispatlar ve onu `h` adıyla bağlama ekler. Bu, kâğıt üzerindeki bir ispatın “önce $A$'yı gösteririz” adımıdır. `suffices h : A by tac` taktiği ters yönde gider: `A`'nın yeterli olduğunu söyler ve `tac` bloğu hedefi `h : A` ile ispatlar. Bundan sonra hedef `A` olur.

```lean
example (n : ℕ) (h : 3 ≤ n) : 9 ≤ n ^ 2 := by
  suffices h' : 3 * 3 ≤ n * n by
    rw [sq]
    exact h'
  exact Nat.mul_le_mul h h
```

İlk blok $3 \cdot 3 \le n \cdot n$ ifadesinin yeterli olduğunu gösterir, çünkü $n^2 = n \cdot n$ ve $3 \cdot 3$ hesaplanınca $9$ olur. Son satır, iki eşitsizliği çarparak indirgenmiş hedefi ispatlar. Kâğıt üzerinde bu, “$9 \le n \cdot n$ ifadesini göstermek yeterlidir ve bu, $3 \le n$ ifadesinden çıkar” demektir. İndirgeme ispatın fikriyse `suffices` kullanın, bir olgu ispatın fikriyse `have` kullanın.

İki taktik de aynı türden bir terim kurar: `A`'nın bir ispatı ve `h`'nin bu ispatı adlandırdığı, hedefin bir ispatı. İkisi, iki parçayı yazma sırasıyla ayrılır.

## Aynı anda birçok hedef

Bir taktiğin oluşturduğu hedefler çoğu zaman aynı ispatı ister. İki araç tekrarı önler. `all_goals tac`, `tac` taktiğini her hedefte çalıştırır. `t <;> s` birleştiricisi önce `t`'yi, sonra `t`'nin oluşturduğu her hedefte `s`'yi çalıştırır.

```lean
example (p q r : Prop) (hp : p) (hq : q) (hr : r) : (p ∧ q) ∧ r := by
  refine ⟨⟨?_, ?_⟩, ?_⟩
  all_goals assumption
example (p q r : Prop) (hp : p) (hq : q) (hr : r) : (p ∧ q) ∧ r := by
  refine ⟨⟨?_, ?_⟩, ?_⟩ <;> assumption
```

`refine` taktiğinden sonra üç hedef vardır. Lean bunları onları oluşturan taktiğe göre adlandırır:

```text
case refine_1
p q r : Prop
hp : p
hq : q
hr : r
⊢ p

case refine_2
p q r : Prop
hp : p
hq : q
hr : r
⊢ q

case refine_3
p q r : Prop
hp : p
hq : q
hr : r
⊢ r
```

`assumption` taktiği, bir hedefi aynı tipteki bir hipotezle kapatır, bu yüzden üçünü de kapatır. `any_goals tac` taktiği `all_goals` gibidir, ama `tac` en az bir hedefte çalışırsa başarılı olur. Hedefler birbirine benziyorsa bu araçları kullanın. Her hedef kendi ispatını istiyorsa, her hedef için bir odak noktası daha açıktır.

## Ada göre durumlar

`case name => tac` taktiği, listenin neresinde olursa olsun `name` adlı hedefe odaklanır. `induction` ve `cases` ile adlar kurucuların adlarıdır:

```lean
example (n : ℕ) : 0 + n = n := by
  induction n
  case zero => rfl
  case succ k ih => rw [Nat.add_succ, ih]
```

`case succ k ih =>` satırı durumun değişkenlerini de adlandırır: `k + 1` içindeki `k` ve tümevarım hipotezi `ih : 0 + k = k`. Ad vermezseniz Lean onlara ispatta kullanamayacağınız adlar verir; bunlar infoview içinde hançer işaretiyle gösterilir. @sec:tac-basic kısmındaki gibi `induction n with` biçimi ve `| zero => ...` ile `| succ k ih => ...` satırları aynı işi yapar.

## Hedeflerin ağacı

Tümevarımla bir ispat bir ağaç oluşturur: kökte hedef vardır ve altında her taktiğin bıraktığı hedefler vardır. İşte F1, Bölüm 7'deki $2 \sum_{i=0}^{n} i = n(n+1)$ formülü:

```lean
theorem F4.sum_id (n : ℕ) : 2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, mul_add, ih]
    ring
```

@fig:tac-goal-tree hedefleri gösteriyor. `succ` durumunda `Finset.sum_range_succ` son terimi toplamdan çıkarır, `mul_add` $2$ çarpanını iki parçaya dağıtır ve `ih`, $2 \sum_{i=0}^{k} i$ ifadesini $k(k + 1)$ ile değiştirir. Geriye kalan hedef bir polinom özdeşliğidir ve `ring` onu ispatlar.

::: figure fig:tac-goal-tree {fig=f4-tac-goal-tree width=1.0}
`F4.sum_id` ispatının hedefleri; `Finset.range` burada `range` olarak yazılmıştır. `induction` taktiği hedefi `zero` ve `succ` durumlarına ayırır ve `succ` durumunda `ih` hipotezi vardır. Her yol, hedefi kalmayan bir kutuda biter. İspat metni, bu ağacın taktiklerini soldan sağa bir gezinti sırasıyla sıralar.
:::

## Daha uzun bir ispat

İşte F1'deki lemma. $\sqrt 2$ sayısının irrasyonel olduğunun ispatının ilk adımıdır: $n^2$ çiftse $n$ de çifttir.

```lean
theorem F4.even_of_sq_even (n : ℤ) (h : Even (n ^ 2)) : Even n := by
  by_contra hn
  have hodd : Odd n := Int.not_even_iff_odd.mp hn
  obtain ⟨k, rfl⟩ := hodd
  have hsq : ¬Even ((2 * k + 1) ^ 2) := by
    rw [Int.not_even_iff_odd]
    exact ⟨2 * k ^ 2 + 2 * k, by ring⟩
  exact hsq h
```

İspat, kâğıt üzerindeki ispatın biçimindedir. $n$ çift olmasın. O zaman $n$ tektir, yani $n = 2k + 1$. `obtain` içindeki `rfl` örüntüsü her yerde $n$'nin yerine $2k + 1$ koyar, böylece `h`, $(2k + 1)^2$ hakkında bir önerme olur. Sonra $(2k + 1)^2 = 2(2k^2 + 2k) + 1$ tektir, yani çift değildir. Bu, `h` ile çelişir.

Her `have`, bir olguyu adı ve tipiyle belirtir. Böylece okuyucu infoview olmadan ispatı izleyebilir. `hsq` ispatı onun altında girintilidir ve okuyucu onu atlayabilir.

## Yerleşim kuralları

Mathlib ispatlar için bir üslup izler ve kuralları uzun bir ispatı okumayı kolaylaştırır:

- Her satırda bir taktik. `<;>` ya da `;` ile bağlanan kısa taktikler bunun dışındadır.
- Bir taktik birkaç hedef oluşturduğunda her hedef için bir `·` odak noktası ve her hedefin ispatı noktasının altında girintili.
- İspatın sonradan kullandığı her hipotez için bir ad; bu ad hipotezin göründüğü yerde verilir: `intro`, `obtain`, `case` ya da `have` içinde.
- Okuyucunun bilmesi gereken her olgu için tipiyle bir `have`, hedefin indirgenmesi ispatın fikriyse `suffices`.
- Bitmiş bir ispatta `show_term` ya da `exact?` bırakılmaz.

Bu kurallara uyan bir ispat, uymayan bir ispattan birkaç satır daha uzundur. Ama her satır tek bir şey söyler ve infoview yalnızca bir adımı denetlemek için gerekir, ispatın ne yaptığını anlamak için değil.

::: check chk:tac-structure
1. Yukarıdaki `suffices` ispatını, `suffices` yerine `have` kullanarak yeniden yazın.
2. `constructor <;> assumption` ile `constructor; assumption` arasındaki fark nedir?
3. `F4.even_of_sq_even` ispatında `obtain ⟨k, rfl⟩ := hodd` satırından sonra `h` nedir?
:::
