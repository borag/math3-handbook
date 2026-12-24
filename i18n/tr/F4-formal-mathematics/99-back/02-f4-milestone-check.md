---
title: Kitap sonu değerlendirmesi
source: content/F4-formal-mathematics/99-back/02-f4-milestone-check.md
source_hash: "5d6b9607"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kontrol, kitabın dönüm noktasını test eder: A1'in bir bölümünü, tanımlardan rank-sıfırlık teoremine kadar, math3-lean üslubunda baştan sona biçimselleştirebilirsiniz. Kontrolde her bölüm için bir ya da iki soru var, toplam 15 soru. Lean isteyen soruları kitabın sabitlediği sürümdeki Mathlib ile bir projede yapın, ötekileri kalemle çözün. Çoğu kişi için yaklaşık 90 dakika gerekir. Cevaplar @sec:f4-milestone-answers içinde ve her cevap yeniden okunacak kısımları belirtir.

## Dil

1. İmleci, `∀ x : ℕ, x > 0 → x ≠ 0` hedefinin bir ispatında `intro x hx` satırının sonuna koyun. İnfoview'un ne gösterdiğini yazın. İspat teriminde hangi taktik bir `fun` yazar?
2. Lean `example (n : ℕ) : n + 0 = n := rfl` satırını kabul eder ama `example (n : ℕ) : 0 + n = n := rfl` satırını reddeder. Nedenini söyleyin.
3. `¬p` tipini bir fonksiyon tipi olarak yazın. Sonra `p → ¬¬p` için hiç taktik kullanmadan bir terim ispatı verin.
4. `∀ (p q : Prop), p ∧ q → q ∧ p` önermesini iki kez ispatlayın: bir kez `intro`, `obtain` ve `exact` taktikleriyle, bir kez de terim olarak.
5. Mathlib'in `V →ₗ[K] W` doğrusal dönüşümleri paketlidir ama `Continuous f` bir fonksiyonun özelliğidir. Burada “paketli” ne demektir ve Mathlib doğrusal dönüşümleri neden paketler? Köşeli parantez içindeki `[Module K V]` argümanı Lean'den ne yapmasını ister?

## Kütüphane

6. `a < b → a ≤ b` ve `a + b = b + a` önermelerinin Mathlib adlarını tahmin edin. `h : a < b` için `h.le` neyin yerine geçer ve Lean onu neden bulur?
7. “Bir birleşimin görüntüsü, görüntülerin birleşimidir” önermesini bulan bir Loogle kalıbı yazın. Bulduğu lemmanın adını söyleyin.
8. Her hedefi kapatan bir taktik söyleyin. `exact?` kullanmayın.
    1. `(a + b) ^ 2 = a ^ 2 + 2 * a * b + b ^ 2`, burada `a b : ℝ`
    2. `n - 1 ≥ 2`, burada `n : ℕ` ve `h : n ≥ 3`
    3. `x + y < 5`, burada `x y : ℝ`, `h1 : x ≤ 2` ve `h2 : y < 3`
    4. `Nat.Prime 97`
    5. `0 < x ^ 2 + 1`, burada `x : ℝ`
9. Soru 8'deki Hedef 3 için `linarith`'in bulduğu sertifikayı verin: hipotezlerin ve değillenmiş hedefin katsayılarını ve bunların verdiği çelişkiyi.
10. `f : α → β` ve `s t : Set β` için `f ⁻¹' (s ∩ t) = f ⁻¹' s ∩ f ⁻¹' t` eşitliğini Lean'de `ext` ile ve `simp` kullanmadan ispatlayın.
11. Bir bölüm tipi üzerindeki bir fonksiyon `Quotient.lift` ile yapılır. Lean hangi ispatı ister ve neden? `Quotient.sound`'un arkasında Lean'in hangi aksiyomu vardır?

## Biçimselleştirilmiş bir bölüm

12. Bir okuyucu rank-sıfırlık teoremini `T : V →ₗ[K] W` için Lean'de yazarken `[FiniteDimensional K V]` hipotezini unutuyor. Önermenin yanlış olduğu bir `V` uzayı ve bir `T` dönüşümü verin. İspat `sorry` olduğunda denetleyici bu hatayı neden bulmaz?
13. Her `T : (Fin 3 → ℝ) →ₗ[ℝ] (Fin 2 → ℝ)` doğrusal dönüşümünün `1 ≤ Module.finrank ℝ (LinearMap.ker T)` sağladığını Lean'de ispatlayın. Mathlib'in rank-sıfırlık teoremi olan `LinearMap.finrank_range_add_finrank_ker` lemmasını ve bir alt uzay üzerindeki `Submodule.finrank_le` sınırını kullanın.

## Büyük projeler

14. Bir blueprint'in beş düğümü var. B düğümü A'yı, C düğümü A'yı, D düğümü B ile C'yi, E düğümü D'yi kullanıyor. A ve B düğümleri ispatlanmış. Düğümlerin bir topolojik sırasını verin ve hangi düğümlerin hazır olduğunu söyleyin. Şimdi iki kişi aynı anda çalışabilir mi?
15. math3-lean'in bir teoremi `@[book "thm:fla-rank-nullity"]` taşıyor. Bu öznitelik ne yapar ve `bookexport` onun için ne yazar? `checkaxioms` aracı bir değişiklikten sonra teoremi reddediyor. Aracın kabul ettiği üç aksiyomu söyleyin ve reddin iki nedenini verin.

## Nereden başlamalı

12 ya da daha fazla soruyu doğru yaptıysanız dönüm noktasına ulaştınız. Bildiğiniz başka bir cildin bir bölümünü Bölüm 9'daki gibi biçimselleştirin: önermeleri planlayın, `sorry` ile yazın, her önermeyi kitapla karşılaştırarak okuyun, sonra ispatlayın. Bir soruyu kaçırdıysanız cevabında adı geçen kısımları okuyun ve soruyu yeniden yapın.
