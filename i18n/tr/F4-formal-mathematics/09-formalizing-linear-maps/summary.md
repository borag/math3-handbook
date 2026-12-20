---
title: Özet
source: content/F4-formal-mathematics/09-formalizing-linear-maps/summary.md
source_hash: "924fb457"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir biçimselleştirme (@def:fla-formalization), denetleyicinin kabul ettiği tanımları, biçimsel önermeleri ve ispatları içerir. Denetleyici yanlış ispatları bulur ama yanlış bir tanımı ya da yanlış bir önermeyi yalnızca insan okuyucu bulur. Bu yüzden her biçimsel önerme, biçimselleştirdiği A1 önermesinin yanında durur.
- Önce plan yapın: önermeleri sıralayın, hangi ispatın hangi önermeyi kullandığını gösteren çizgeyi çizin ve neyi kendiniz kuracağınıza, neyi Mathlib'den alacağınıza karar verin. `[FiniteDimensional K V]` gibi eksik bir hipotez bir önermeyi yanlış yapar ve `sorry`, bir önermeyi ispatından önce kontrol etmenizi sağlar.
- Kendi yapımız `LinMap` (@def:fla-linmap) bir fonksiyonu ve iki yasayı tutar. Mathlib'deki `V →ₗ[K] W` ile, ispatları `rfl` olan bir `Equiv` aracılığıyla denktir.
- Çekirdek ve görüntü (@def:fla-kernel, @def:fla-image) alt uzaylardır (@thm:fla-kernel-image-subspaces) ve `LinearMap.ker` ve `LinearMap.range` ile örtüşürler. Bir dönüşüm ancak ve ancak çekirdeği sıfır ise bire birdir (@thm:fla-kernel-injective).
- `Matrix` iki indeksin fonksiyonudur ve `#eval` küçük matrislerle hesap yapar. `Fin n → K` uzayından `Fin m → K` uzayına giden her doğrusal dönüşüm bir matris çarpı bir vektördür (@thm:fla-matrix-of-map) ve bileşkenin matrisi çarpımdır.
- A1, Bölüm 5'teki boyut teorisi Mathlib'den gelir: `Module.finrank`, tabanlar ve alt uzayların tümleyenleri. `finrank`, sonsuz boyutlu bir uzay için `0` olur.
- Rank-sıfırlık teoremi (@thm:fla-rank-nullity) için, çekirdeğin bir tümleyeniyle A1'i izleyen bir ispat ve bir bölüm uzayıyla yazılan beş satırlık bir ispat vardır. İspat yalnızca `propext`, `Classical.choice` ve `Quot.sound` aksiyomlarını kullanır.
- Sonuçlar birkaç satırda gelir: sonlu boyutlu bir uzayın bir operatörü, ancak ve ancak örten ise bire birdir (@cor:fla-injective-iff-surjective) ve iki uzay ancak ve ancak aynı boyuta sahipse izomorftur (@thm:fla-isomorphic-iff-dimension).
