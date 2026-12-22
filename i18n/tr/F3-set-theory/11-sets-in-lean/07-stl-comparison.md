---
title: Sınıflar, evrenler ve Lean'in eklediği şeyler
source: content/F3-set-theory/11-sets-in-lean/07-stl-comparison.md
source_hash: "0e9a93e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

ZFC ve Lean aynı problemle iki farklı yoldan karşılaşır. Bazı koleksiyonlar nesne olamayacak kadar büyüktür: ZFC'de bütün kümelerin sınıfı, Lean'de bütün tiplerin tipi.

## Öz sınıflar ve evrenler

ZFC'de bir sınıf bir formüldür ve öz sınıf, küme olmayan bir sınıftır (@def:zfc-class). Bütün kümelerin $V$ sınıfı öz sınıftır (@thm:zfc-no-universal-set), bütün ordinallerin sınıfı da öyledir (@thm:wo-burali-forti). ZFC'de bir öz sınıf için bir nesne yoktur. $V$ hakkındaki bir önerme bir formül hakkındaki bir önermedir ve bütün ordinaller hakkındaki bir ispat, bir ispatlar şemasıdır.

Lean, öz sınıfların yerine @def:stl-universe-level ile verilen evrenleri koyar. `Type 0` içindeki bütün tiplerin koleksiyonu bir nesnedir, `Type 0`'ın kendisidir, ama bir düzey yukarıda, `Type 1` içinde yaşar. `Type 0` içindeki ordinaller yine `Type 1` içinde olan `Ordinal.{0}` tipini oluşturur ve @prop:stl-not-small bunun `Type 0` düzeyine inemeyeceğini söyler. Böylece Burali-Forti paradoksu ve Russell paradoksu düzeylerle ilgili birer olguya dönüşür.

```lean
open ZFClass in
example : (Set.univ : ZFClass.{0}) ᶜ∉ Set.univ := ZFClass.univ_notCMem_univ
example : Type 1 := Type 0
example (x : ZFSet.{0}) : ZFClass.{0} := {y | y ∈ x}
example : ¬ Small.{0} Ordinal.{0} := not_small_ordinal
example : Cardinal.IsInaccessible Cardinal.univ.{0, 1} := Cardinal.IsInaccessible.univ
```

Üçüncü örnek, `ZFSet` içindeki her kümeden, ZFC'de olduğu gibi, elemanlarının sınıfı olan bir sınıf yapar. Son örnek, `Cardinal.{0}` tipinin `Cardinal.{1}` içinde görülen kardinaline bakar. Mathlib bu kardinalin, @def:cum-inaccessible anlamında, erişilemez olduğunu ispatlar. Kısım 10.5 gereğince ZFC, tutarlıysa, erişilemez bir kardinalin var olduğunu ispatlamaz. Yani Mathlib ile Lean, kardinaller hakkında, ZFC'nin ispatlamadığı bir önermeyi ispatlar. İki sistemi burada daha fazla karşılaştırmayız, çünkü bu, Lean'in mantığının dikkatli bir incelemesini gerektirir ve bu kitabın bunun için bir kaynağı yoktur.

## Tiplerin gizledikleri ve gösterdikleri

Tipler ZFC'nin bazı sorularını gizler. ZFC'de $3 \in 4$ doğrudur ve $3 \in \pi$ sorusunun cevabı gerçek sayıların nasıl kodlandığına bağlıdır. Lean'de bu sorulardan hiçbiri yazılamaz, çünkü `3 : ℕ` ve `π : ℝ` küme değildir. Matematiğin çoğu bu sorulara ihtiyaç duymaz ve tipler onları uzak tutar.

Tipler ayrıca ZFC'nin örtük bıraktığı bazı yapıları da gösterir. Lean'in her nesnesi kendi tipini taşır, bu yüzden bir fonksiyon, bir küme ve bir sayı hiçbir zaman birbirine karışmaz. Bir tipin kardinali, bütün tipler için aynı anda, bir bölümle tanımlanır. Bölüm 6'da ise her küme için bir başlangıç ordinali seçmek amacıyla seçim aksiyomuna ihtiyaç duyulmuştu. Bir önerme gerçekten ZFC kümelerine ihtiyaç duyduğunda, Bölüm 1, 2 ve 10'daki gibi, Kısım 11.5'teki `ZFSet` modeli hazırdır.

İki temel, bu cildin matematiği konusunda anlaşır. Lean kısımlarının ifade ettiği, iyi sıralamaların karşılaştırılmasından König teoremine kadar Bölüm 3'ten Bölüm 9'a kadar olan bölümlerin her teoremi, Mathlib'de bu bölümdeki biçimiyle geçerlidir.

::: check chk:stl-comparison
1. `Type 0` içindeki bütün ordinallerin öz sınıfının rolünü Lean'in hangi nesnesi oynar?
2. Lean neden `3 ∈ π` önermesini kuramaz?
3. `Cardinal.IsInaccessible.univ` ne söyler? Sözle açıklayın.
:::
