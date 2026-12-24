---
title: Kitap sonu değerlendirmesinin cevapları
source: content/F4-formal-mathematics/99-back/03-f4-milestone-answers.md
source_hash: "f1addb6f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bunlar @sec:f4-milestone-check kontrolünün cevaplarıdır. Lean cevapları kitabın sabitlediği sürümde kontrol edildi. Her cevaptan sonra parantezler, yeniden okunacak kısımları belirtir. Lean'in kabul ettiği başka bir ispat da doğrudur.

## Dil

1. Infoview, `x : ℕ` ve `hx : x > 0` bağlamını, sonra turnike işaretini ve amacı gösterir: `⊢ x ≠ 0`. `intro` taktiği ispat terimine bir `fun` yazar, her ad için bir `fun`. (@sec:ide-infoview ve @sec:tac-basic.)
2. `ℕ` üzerindeki toplama, ikinci argüman üzerinden özyinelemeyle tanımlanır. Bu yüzden `n + 0` ifadesi `n` olarak hesaplanır ve iki taraf tanımsal olarak eşittir. `0 + n` terimi hesaplanmaz, çünkü `n` bir değişkendir ve özyineleme onun üzerinde bir adım atamaz. Bu yüzden `0 + n = n` için, `Nat.zero_add` gibi, tümevarımla bir ispat gerekir. (@sec:typ-recursion ve @sec:typ-defeq.)
3. `¬p` tipi `p → False` demektir. `p → ¬¬p` için bir terim ispatı `fun hp hnp => hnp hp` olur: `hp : p` ispatını ve `hnp : p → False` ispatını alır, `hnp`'yi `hp`'ye uygulayarak `False` tipinde bir terim elde eder. (@sec:typ-propositions ve @sec:tac-terms.)
4. İşte iki ispat.

    ```lean
    example : ∀ (p q : Prop), p ∧ q → q ∧ p := by
      intro p q h
      obtain ⟨hp, hq⟩ := h
      exact ⟨hq, hp⟩

    example : ∀ (p q : Prop), p ∧ q → q ∧ p :=
      fun _ _ ⟨hp, hq⟩ => ⟨hq, hp⟩
    ```

    Terim, taktiklerin kurduğu ispat teriminin elle yazılmış hâlidir. (@sec:tac-basic, @sec:tac-terms ve @sec:tac-translate.)
5. Paketli bir doğrusal dönüşüm, fonksiyonu ve iki yasanın ispatlarını tutan bir yapının tek bir değeridir. Mathlib, sık bileşke aldığı dönüşümleri paketler. O zaman `f.comp g` ve `f + g` yine paketli dönüşümlerdir, ispatları kütüphanede bir kez yapılmıştır ve bir lemma, paketsiz biçimin iki argüman istediği yerde bir argüman alır. `[Module K V]` argümanı, Lean'den `Module K V` sınıfının bir tip sınıfı örneğini, tip sınıfı örneği aramasıyla bulmasını ister. (@sec:cls-subtypes, @sec:cls-classes ve @sec:cls-search.)

## Kütüphane

6. Adlar `le_of_lt` ve `add_comm` olur: önce sonuç gelir, sonra `_of_` ve hipotez. `h.le` terimi `LT.lt.le h` yerine geçer. `h`'nin tipinin başı `LT.lt` olduğu için nokta gösterimi `le` adını `LT.lt` ad alanında arar ve Mathlib `le_of_lt` lemmasını oraya `LT.lt.le` adıyla koyar. (@sec:mlib-naming ve @sec:mlib-namespaces.)
7. `⊢ ?f '' (?s ∪ ?t) = ?f '' ?s ∪ ?f '' ?t` sorgusu, her yerde aynı dönüşüm ve aynı kümelerle bu sonucu ister. Cevaplarından biri `Set.image_union`'dır. Adı projenizde `#check` ile kontrol edin. (@sec:srch-pattern ve @sec:srch-guess.)
8. Bu taktikler beş hedefi kapatır. (@sec:auto-numbers, @sec:auto-algebra ve @sec:auto-inequalities.)
    1. `ring`, çünkü değişmeli bir halkada iki tarafın normal biçimi aynıdır.
    2. `omega`, `ℕ` üzerindeki çıkarmayı bilir.
    3. `linarith`.
    4. `norm_num`.
    5. `positivity`.
9. Değillenen hedef $x + y \ge 5$'tir. $2 - x \ge 0$ eşitsizliğinin $1$ katını, $3 - y > 0$ eşitsizliğinin $1$ katını ve $x + y - 5 \ge 0$ eşitsizliğinin $1$ katını toplayın. Toplam $0 > 0$ olur, bu bir çelişkidir. Demek ki katsayılar $1$, $1$ ve $1$'dir. (@sec:auto-inequalities.)
10. Ters görüntü, `f x` elemanının üyeliğiyle tanımlanır, bu yüzden üyeliğin iki tarafı da aynı iki ispattan oluşan ikililerdir.

    ```lean
    example {α β : Type*} (f : α → β) (s t : Set β) :
        f ⁻¹' (s ∩ t) = f ⁻¹' s ∩ f ⁻¹' t := by
      ext x
      constructor
      · intro h
        exact ⟨h.1, h.2⟩
      · rintro ⟨hs, ht⟩
        exact ⟨hs, ht⟩
    ```

    (@sec:sfq-sets ve @sec:sfq-images.)
11. Lean, fonksiyonun ilişkili iki eleman üzerinde aynı değeri aldığının ispatını ister. Bu olmasaydı bir sınıf üzerindeki değer, sınıftan seçtiğimiz elemana bağlı olurdu ve fonksiyon iyi tanımlı olmazdı. `Quotient.sound`, Lean'in üç aksiyomundan biri olan `Quot.sound`'dan gelir. (@sec:sfq-quotients ve @sec:tac-kernel.)

## Biçimselleştirilmiş bir bölüm

12. `V` için sonsuz boyutlu `K × (ℕ → K)` çarpımını, `T` için ikinci çarpana izdüşümü alın. Mathlib'de `Module.finrank`, sonsuz boyutlu bir uzay için $0$'dır. `K × {0}` çekirdeğinin `finrank` değeri $1$, `ℕ → K` görüntüsünün `finrank` değeri $0$ ve `V`'nin `finrank` değeri $0$'dır. Bu yüzden önerme $0 = 1 + 0$ der. Denetleyici, ispatı `sorry` olan her önermeyi, doğru da olsa yanlış da olsa kabul eder. Hatayı ancak önermeyi A1 ile karşılaştıran bir okuyucu bulur. (@sec:fla-plan ve @sec:fla-dimension.)
13. Mathlib teoremi `finrank (range T) + finrank (ker T) = 3` verir. Görüntü, `Fin 2 → ℝ` uzayının bir alt uzayıdır, bu yüzden `Submodule.finrank_le` onun `finrank` değerini 2 ile sınırlar. Sonra `omega` işi bitirir.

    ```lean
    example (T : (Fin 3 → ℝ) →ₗ[ℝ] (Fin 2 → ℝ)) :
        1 ≤ Module.finrank ℝ (LinearMap.ker T) := by
      have h := LinearMap.finrank_range_add_finrank_ker T
      have h2 := Submodule.finrank_le (LinearMap.range T)
      simp only [Module.finrank_fin_fun] at h h2
      omega
    ```

    Demek ki çekirdek sıfır değildir ve $\mathbb{R}^3$'ten $\mathbb{R}^2$'ye hiçbir doğrusal dönüşüm birebir değildir. (@sec:fla-rank-nullity ve @sec:fla-corollaries.)

## Büyük projeler

14. Bir topolojik sıra A, B, C, D, E'dir. C düğümü hazırdır, çünkü yalnızca A'yı kullanır ve A ispatlanmıştır. D ve E düğümleri hazır değildir, çünkü D, C'yi ve E, D'yi kullanır. Yani yalnızca bir düğüm hazırdır ve şimdi yalnızca bir kişi çalışabilir. C ispatlanınca D hazır olur. (@sec:blue-blueprint.)
15. Öznitelik, bildirimi el kitabının `thm:fla-rank-nullity` etiketine bağlar ve etiketin `kind:slug` biçiminde olduğunu denetler. `bookexport`; etiketi, adı, dosyayı, satırları, önermeyi, aksiyomları, türü ve durumu içeren bir kayıt yazar. `checkaxioms` yalnızca `propext`, `Classical.choice` ve `Quot.sound` aksiyomlarını kabul eder. İspattaki bir `sorry`, `sorryAx` ekler ve `native_decide` ile yapılan bir ispat, derleyiciye güvenen bir aksiyom ekler. Bunların her biri `checkaxioms`'in teoremi reddetmesine yol açar. (@sec:m3l-attribute ve @sec:m3l-checks.)
