---
title: Özet
source: content/F3-set-theory/09-filters-clubs/summary.md
source_hash: "ea4e253c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $S$ üzerinde bir filtre, $S$'yi içeren, $\emptyset$'i içermeyen, üst kümeler ve sonlu kesişimler altında kapalı olan bir alt küme ailesidir (@def:club-filter). $\langle A \rangle$ biçimindeki esas filtreler (@def:club-principal) sonlu bir küme üzerindeki bütün filtrelerdir, bu yüzden $n$ nokta $2^n - 1$ filtre taşır. Sonlu tümleyenli kümeler Fréchet filtresini oluşturur (@def:club-frechet). İdealler, filtrelerin dualidir (@def:club-ideal).
- Bir ultrafiltre, her kümeyi ya da onun tümleyenini içerir (@def:club-ultrafilter). Bu, maksimal bir filtreyle ya da içerdiği her birleşimin bir parçasını da içeren bir filtreyle aynıdır (@prop:club-ultrafilter-char). Bir ultrafiltre ancak ve ancak sonlu bir küme içeriyorsa esastır (@prop:club-finite-principal).
- Seçim aksiyomuyla, Zorn lemması gereğince her filtre bir ultrafiltreye genişler (@thm:club-ultrafilter-exists). Böylece $\omega$ üzerinde esas olmayan ultrafiltreler vardır ve ispat bunların hangi kümeleri içerdiğini söylemez.
- $\omega$ üzerinde bir ultrafiltre boyunca, her sınırlı dizinin tek bir limiti vardır (@ex:club-ultralimit). Esas olmayan bir ultrafiltre, ikililer için Ramsey teoreminin kısa bir ispatını verir (@thm:club-ramsey) ve ultrafiltreler ultraçarpımları kurar (Kısım 9.3).
- Düzenli sayılamaz bir $\kappa$ içinde bir club, kapalı ve sınırsız bir kümedir (@def:club-club). $\kappa$'dan az sayıda club bir club içinde kesişir ve bir club içeren kümeler club filtresini oluşturur (@thm:club-club-filter). Normal bir fonksiyonun görüntü kümesi ve sabit noktaları club'dır (@prop:club-fixed-points).
- $\kappa$ tane club'ın köşegen kesişimi bir club'dır (@def:club-diagonal-intersection, @prop:club-diagonal). Durağan bir küme her club ile kesişir (@def:club-stationary). Kofinalitesi $\omega$ olan ordinaller, $\omega_2$ içinde club olmayan durağan bir küme oluşturur (@prop:club-cof-omega-stationary).
- Fodor lemması: durağan bir küme üzerinde regresif bir fonksiyon, durağan bir alt kümede sabittir (@def:club-regressive, @thm:club-fodor).
- Ulam teoremi: $\omega_1$ üzerinde sayılabilir kesişimler altında kapalı esas olmayan bir ultrafiltre yoktur, bu yüzden $\omega_1$'in bütün alt kümelerinde $0$ ve $1$ değerlerini alan ve noktalarda sıfır olan bir ölçü yoktur (@thm:club-ulam). İspat Ulam matrisini kullanır.
- Mathlib'de `Filter`, `Ultrafilter`, `Filter.cofinite`, `Filter.hyperfilter`, `IsClub` ve `IsStationary` vardır ve Fodor lemması `exists_isStationary_preimage_singleton` olarak yer alır.
