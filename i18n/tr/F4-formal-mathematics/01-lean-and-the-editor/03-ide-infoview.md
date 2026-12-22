---
title: Infoview
source: content/F4-formal-mathematics/01-lean-and-the-editor/03-ide-infoview.md
source_hash: "7bfcd57e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ispatı kâğıda yazarken neyi bildiğinizi ve neyin ispatlanması kaldığını aklınızda tutarsınız. Lean bunu bir listede tutar ve ispatın her noktasında listeyi size gösterir. Editörün, imlecin bulunduğu yerde Lean'in bildiklerini gösteren bölmesine **infoview** denir. İspatın durumunu, `#check` ve `#eval` komutlarının cevaplarını ve satır için çıkan iletileri gösterir. Onunla F1'de, @sec:paper-to-lean kısmında tanışmıştınız. Bu kısım onu dikkatle okur.

## Hedef

Infoview'daki asıl şey hedeftir. F1 onu sözcüklerle anlatmıştı. İşte tanımı.

::: definition def:ide-goal (Hedef) {lean="none: a goal is a state of the elaborator, printed in the infoview, not a declaration"}
İspatlanması kalan bir önermeye, bağlamıyla birlikte, **hedef** (goal) denir. Bağlam, her biri bir tipe sahip adların listesidir. Tipi `ℕ` ya da `Set ℝ` gibi bir nesne türü olan ad bir değişkendir. Tipi bir önerme olan ad ise bir hipotezdir: kullanabileceğiniz bir olgudur. İspatlanması kalan önermeye amaç denir. Lean bir hedefi şöyle yazar: bağlam, her satırda bir öğe, sonra `⊢` işareti (turnike) ve amaç.
:::

Bir taktik ilk hedef üzerinde çalışır. Hedefi kapatır ya da onu yeni hedeflerle değiştirir. Taktik kipindeki bir ispat, hiç hedef kalmadığında tamamlanmıştır. “Hedef” ve “amaç” sözcükleri çoğu zaman aynı şey için, yani `⊢` işaretinden sonraki önerme için kullanılır. Bu kitap, @def:ide-goal içindeki durumun tamamına “hedef”, turnikeden sonraki önermeye “amaç” der.

@fig:ide-goal-anatomy, parçalarının adları verilmiş bir hedefi gösteriyor. Bu, @fig:ide-opening içindeki `use a + b` satırından sonraki hedeftir.

::: figure fig:ide-goal-anatomy {fig=f4-ide-goal-anatomy width=1.0}
Parçalarıyla bir hedef. İlk satır durumun adını verir. Sonra `ℕ` tipindeki `m`, `n`, `a` ve `b` değişkenleri ile eşitlik olan `ha` ve `hb` hipotezleri gelir. Turnikeli satır amacı taşır. Sağdaki ayraç neyi kullanabileceğinizi ve neyi ispatlamanız gerektiğini söyler.
:::

Resimdeki üç küçük ayrıntı bir hedefi hızlı okumanıza yardım eder.

- Aynı tipteki adlar tek satırı paylaşır: `m n a : ℕ`, `m : ℕ`, `n : ℕ` ve `a : ℕ` olmak üzere üç satırın yerine geçer.
- Bağlamın sırası, adların gelme sırasıdır. Burada `a` ve `ha` bir taktikten, `b` ve `hb` sonrakinden gelmiştir.
- İlk satır olan `case h`, hedefin adıdır. Lean, bir taktik birden fazla hedef yaptığında ya da bir önermenin bir parçasını doldurduğunda hedeflere ad verir. Adı yalnızca bir hedefi adıyla seçerken kullanırsınız.

## Her satırdan sonra hedef

Aşağıdaki ispat @fig:ide-opening içindeki ispattır. Onu yazın ve imleci sırayla her satırın sonuna koyun.

```lean
example (m n : ℕ) (hm : Even m) (hn : Even n) : Even (m + n) := by
  obtain ⟨a, ha⟩ := hm
  obtain ⟨b, hb⟩ := hn
  use a + b
  rw [ha, hb]
  ring
```

`by` sözcüğünden sonra, ilk satırın sonunda infoview ilk taktikten önceki hedefi gösterir. `m` ve `n` değişkenleri ile `hm : Even m` ve `hn : Even n` hipotezleri bağlamdadır, amaç ise `Even (m + n)` ifadesidir. Mathlib'de `Even m`, `m = r + r` olacak şekilde bir `r` bulunduğunu söyler. `obtain ⟨a, ha⟩ := hm` taktiği, F1'de `rcases` taktiğinin yaptığı gibi bunu parçalara ayırır. `hm` hipotezini kaldırır ve yerine bir `a` sayısı ile `ha` eşitliğini koyar.

```text
m n : ℕ
hn : Even n
a : ℕ
ha : m = a + a
⊢ Even (m + n)
```

@fig:ide-goal-steps geri kalanı gösteriyor. Her sıra ispatın bir satırıdır ve sağında o satırın değiştirdiği hedef parçası vardır.

::: figure fig:ide-goal-steps {fig=f4-ide-goal-steps width=1.0}
Her satırdan sonraki hedefle birlikte bir ispat. İki `obtain` satırı bağlama birer sayı ve birer eşitlik koyar. `use a + b` satırı tanığı verir ve amaç bir eşitliğe dönüşür. `rw [ha, hb]` satırı `m` yerine `a + a`, `n` yerine `b + b` koyar. `ring` satırı hedefi kapatır ve hiç hedef kalmaz.
:::

Resmi yukarıdan okuyun ve her adımı sözcüklerle söyleyin. “$m = a + a$ ve $n = b + b$ olsun. Tanık olarak $a + b$ sayısını alırız, bu yüzden $m + n = (a + b) + (a + b)$ eşitliğini ispatlamalıyız. $a$ ve $b$ cinsinden bu, $(a + a) + (b + b) = (a + b) + (a + b)$ olur ve cebirle doğrudur.” Bu, kâğıttaki ispattır ve infoview onun her adımını gösterdi.

## Yeni bir olgu taşıyan hedef

`have` taktiği bağlama, kendi ispatıyla birlikte bir olgu ekler. Hedef aynıdır ama bağlamı daha büyüktür.

```lean
example (x : ℝ) (h : 0 < x) : 0 < x ^ 2 + x := by
  have h2 : 0 < x ^ 2 := by positivity
  linarith
```

`have` satırından sonra infoview yeni `h2` hipotezini gösterir.

```text
x : ℝ
h : 0 < x
h2 : 0 < x ^ 2
⊢ 0 < x ^ 2 + x
```

Şimdi amaç, `h` ve `h2` toplanarak elde edilir ve `linarith` bunu bulur. `positivity` taktiği, bir ifadenin pozitif (ya da negatif olmayan) olduğunu biçiminden ispatlar: burada sıfır olmayan bir sayının karesi. Bölüm 7 iki taktik hakkında daha fazlasını söyler.

## Birkaç hedef

Bazı taktikler iki ya da daha fazla hedef yapar. `constructor` taktiği `p ∧ q` hedefini `p` için bir hedefe ve `q` için bir hedefe böler. Infoview bunların hepsini gösterir ve taktik ilkine etki eder.

```lean
example (p q : Prop) (hp : p) (hq : q) : p ∧ q := by
  constructor
  · exact hp
  · exact hq
```

`constructor` taktiğinden sonra infoview, `left` ve `right` adlı iki hedef gösterir.

```text
case left
p q : Prop
hp : p
hq : q
⊢ p

case right
p q : Prop
hp : p
hq : q
⊢ q
```

`·` noktası (`\.` diye yazılır) bir hedefin ispatını başlatır. Noktadan sonraki girintili satırlar o hedefi tamamen kapatmalıdır, kapatmazlarsa Lean hata verir. Bir taktik birden fazla hedef yaptığında her hedef için bir nokta kullanın. O zaman ispatın biçimi, kâğıtta “Birinci durumda” sözcüklerinin yaptığı gibi durumları gösterir.

## Beklenen tip ve üzerine gelme

Infoview hedeflerden fazlasını gösterir. İmleç bir terimin içindeyken infoview beklenen tipi gösterir: o yerdeki bir terimin sahip olması gereken tip. Bunu görmenin iyi bir yolu, bir terimin bir parçasının yerine `_` yazmaktır. Lean o zaman boşluğun ne olması gerektiğini söyler.

```text
example (x : ℝ) (h : 0 < x) : 0 ≤ x := le_of_lt _
```

`le_of_lt` lemması `a < b` ispatını `a ≤ b` ispatına çevirir. Yani boşluk `0 < x` ispatı olmalıdır ve hata iletisi de bunu söyler: boşluğu dolduramaz ve boşluğun hedefini gösterir.

```text
don't know how to synthesize placeholder for argument `hab`
context:
x : ℝ
h : 0 < x
⊢ 0 < x
```

Şimdi `h` boşluğu doldurur ve `le_of_lt h` bir ispattır.

Üzerine gelme, her zaman elinizin altında olan öbür yardımdır. Fareyi bir adın, bir taktiğin ya da bir sembolün üzerinde tutun, bir kutu onun ne olduğunu gösterir. Ad için tipi ve docstring'i, taktik için docstring'i, sembol için kısaltmasını gösterir. Ctrl tuşu basılıyken (Mac'te Cmd) bir ada tıklamak, tanımlandığı dosyayı açar. Infoview ve üzerine gelme birlikte, “bu nedir?” biçimindeki soruların çoğunu cevaplar.

::: check chk:ide-infoview
1. `x y : ℝ`, `hx : 0 < x`, `hxy : x < y`, `⊢ 0 < y` hedefinde hangi adlar değişken, hangileri hipotezdir? Amaç nedir?
2. Yukarıdaki ispatta `obtain ⟨a, ha⟩ := hm` satırından sonra `hm` hipotezi artık bağlamda değildir. İspat neden ona ihtiyaç duymaz?
3. Bir hedef `⊢ p ∧ q ∧ r` olsun. Bir `constructor` taktiğinden sonra kaç hedef vardır ve amaçları nedir?
:::
