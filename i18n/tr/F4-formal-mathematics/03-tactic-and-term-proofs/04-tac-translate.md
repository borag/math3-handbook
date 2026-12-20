---
title: Bir biçimden ötekine
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/04-tac-translate.md
source_hash: "8e09ce08"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir taktik ispatı bir terim oluşturur ve Lean bu terimi size gösterebilir. Lean ayrıca kütüphanede bir hedefi kapatan bir terim arayabilir. Bu kısım iki aracı da kullanır: `show_term` taktikleri bir terime çevirir, `exact?` ise Mathlib içinde bir terim bulur.

## Bir taktik bloğunun terimi

`show_term tac` taktiği `tac` taktiğini çalıştırır, sonra `tac` taktiğinin oluşturduğu terimi “Try this” önerisi olarak yazdırır. Blok tek bir taktik olabilir ya da `show_term` altında girintili birkaç satır olabilir.

```lean
example (p q r : Prop) (hpq : p → q) (hqr : q → r) : p → r := by
  show_term
    intro hp
    apply hqr
    apply hpq
    exact hp
example (p q : Prop) (hp : p) (hq : q) : p ∧ q := by
  show_term constructor <;> assumption
```

```text
Try this:
  [apply] exact fun hp => hqr (hpq hp)
Try this:
  [apply] exact ⟨hp, hq⟩
```

İlk terim @fig:tac-opening ile gösterilen terimdir. İkinci satır, Kısım 3.6'daki `<;>` birleştiricisini kullanır: `constructor` taktiğinin oluşturduğu her hedefte `assumption` çalıştırır. `assumption` taktiğinin yaptığı arama terimde iz bırakmaz, terim `⟨hp, hq⟩` çiftidir. Editörde öneriye tıklarsanız `show_term` satırının yerine `exact ⟨hp, hq⟩` gelir.

Demek ki bir taktik ispatının terimi, aramasından çok daha kısa, kaynağından ise çok daha uzun olabilir. `simp` ya da `linarith` gibi bir taktik arama yapar, sonra bulduğu adımları yazar ve terimi uzun olabilir. `rw` taktiğinin terimi `Eq.mpr` ve `congrArg` kullanır, bunları Kısım 3.5 açıklar. Bir taktiğin ne yaptığını öğrenmek için bu gibi terimleri okuyun ama onları dosyaya yapıştırmayın: taktik daha açık bir kaynaktır.

## Kütüphanede arama

Bir ispattaki küçük hedeflerin çoğu, Mathlib'in zaten bildiği olgulardır. `exact?` taktiği kütüphanede hedefi kapatan bir terim arar: hedefin hipotezlerine ve değişkenlerine uygulanmış bir lemma. `apply?` taktiği ise sonucu hedefle eşleşen ve yeni hedefler bırakan lemmaları da döndürür.

```lean
example (n : ℕ) : n ≤ n + 1 := by
  exact?
example (a b : ℕ) : a + b = b + a := by
  exact?
example (x : ℝ) : 0 ≤ x ^ 2 := by
  apply?
```

```text
Try this:
  [apply] exact Nat.le_add_right n 1
Try this:
  [apply] exact Nat.add_comm a b
Try this:
  [apply] exact sq_nonneg x
```

Her öneri bir lemmanın adını verir ve işe yarayan çıktı bu addır. `Nat.le_add_right`, her $n$ ve $k$ için $n \le n + k$ olduğunu söyler. `sq_nonneg`, sıralı bir halkada bir karenin negatif olmadığını söyler. Öneriyi dosyada `exact?` yerine koyun. Arama zaman alır ve Lean dosyayı her kontrol edişinde aramayı yeniden yapar.

Arama hiçbir şey bulamazsa `exact?` bir hata bildirir. Bu, olgunun Mathlib içinde bu biçimde bulunmadığı anlamına gelebilir, hedefin yanlış olduğu anlamına gelebilir ya da bağlamda olmayan bir hipoteze ihtiyaç duyduğu anlamına gelebilir. F1, @sec:finding-lemmas bir lemmayı bulmanın öbür yollarını verir: adlandırma kurallarına göre adı ve Mathlib'in arama sayfaları.

## Bir taktik ispatının ortasında terim

İki biçim her adımda karışır. `exact t` taktiği hedefi `t` terimiyle kapatır, `refine t` taktiği ise `?_` boşlukları olan bir terim kullanır ve her boşluk yeni bir hedef olur. `have h : A := t` taktiği bir olguyu terim ispatıyla ekler, `have h : A := by tac` taktiği ise taktik ispatıyla ekler. Yani terimler ile taktikler arasındaki seçim bütün bir ispat için bir kez değil, satır satır yapılır.

```lean
example (p q r : Prop) (hp : p) (hqr : q ∧ r) : (p ∧ q) ∧ r := by
  refine ⟨⟨hp, ?_⟩, ?_⟩
  · exact hqr.1
  · exact hqr.2
```

Burada `⟨⟨hp, ?_⟩, ?_⟩` terimi ispatın biçimini belirler ve bilinen kısmı verir. İki boşluk, bu sırayla `q` ve `r` hedefleridir ve her biri bir izdüşümle kapatılır. İyi bir ispat çoğu kez bu biçimdedir: bir terim taslağı verir, taktikler de emek isteyen boşlukları doldurur.

::: check chk:tac-translate
1. `show_term`, `constructor <;> assumption` için `exact ⟨hp, hq⟩` yazdırır. `assumption` taktiğinin araması terimin neresine gitti?
2. `exact?` önerisini neden dosyada `exact?` yerine koyarsınız?
3. Hedef `p ∧ q ∧ r` ve `hq : q` bir hipotez. `refine ⟨?_, hq, ?_⟩` taktiğinden sonra hangi hedefler kalır?
:::
