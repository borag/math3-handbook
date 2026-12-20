---
title: Özet
source: content/F4-formal-mathematics/04-structures-and-classes/summary.md
source_hash: "dd8eb765"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Yapı, tek kurucusu olan ve argümanları adlandırılmış alanlar olan bir tümevarımsal tiptir (@def:cls-structure). Lean her alan için bir izdüşüm tanımlar. Bir değer kurucuyla, açılı parantezlerle ya da alanların adlarıyla yazılır ve eta kuralı `rfl` ile geçerlidir.
- Bir alan bir ispat tutabilir, bu yüzden yapının bir değeri kendi ispatını taşır. `Rat` bir pay, bir payda ve kesrin en sade biçimde olduğunu gösteren ispatları tutar. `extends` bir üst yapının alanlarını kopyalar ve iki üst yapının ortak alanı bir kez görünür.
- `{x : α // p x}` alt tipi bir değeri ve `p` önermesinin o değer için geçerli olduğunu gösteren bir ispatı tutar (@def:cls-subtype). Bir alt tip bir tiptir, `{x | p x}` kümesi ise bir yüklemdir.
- Paketli bir kavram, verileri ve ispatlarını tek bir yapıda tutar. `V →ₗ[ℝ] W` doğrusal dönüşümleri bunu yapar (@def:cls-bundled). Mathlib, bileşkesini aldığı dönüşümleri paketler ve `Continuous f` gibi özellikleri paketsiz tutar.
- Tip sınıfı, değerlerini Lean'in kendisinin bulduğu bir yapıdır (@def:cls-type-class). Örnek, bir sınıfın bildirilmiş bir değeridir (@def:cls-instance). Köşeli parantez içindeki bir argüman örnek arama ile bulunur. `+` ve sayı terimleri gibi gösterimler `HAdd`, `Add` ve `OfNat` sınıfları üzerinden işler.
- Örnek arama, örnek argümanlarını yeni hedefler olarak alıp örnekleri zincirler ve bir hedef başarısız olduğunda geri döner (@def:cls-instance-search, @alg:cls-instance-search). `#synth` sonucu gösterir. Bir örneğe giden iki yol bir elmas oluşturur ve Mathlib iki değeri `rfl` ile eşit yapar.
- Cebirsel hiyerarşi, `extends` ile bağlanmış sınıflardan oluşan bir çizgedir (@def:cls-algebraic-hierarchy). `Group.ofLeftAxioms` üç aksiyomdan bir grup yapar (@prop:cls-group-from-monoid). `Field K` ve `AddCommGroup V` ile birlikte `Module K V`, bir vektör uzayının sekiz aksiyomunu verir (@prop:cls-module-is-vector-space).
- Zorlama (coercion), Lean'in eklediği ve `↑` ile gösterdiği bir fonksiyondur (@def:cls-coercion). `Nat.cast`, `Int.cast` ve `Rat.cast` zorlamaları `ℕ`, `ℤ`, `ℚ` ve `ℝ` tiplerini birbirine bağlar. Toplamayı (@prop:cls-cast-add) ve diğer işlemleri korurlar, `push_cast`, `norm_cast` ve `exact_mod_cast` bunları kullanır. `ℕ` içindeki çıkarmayı korumazlar.
- Bir `p` önermesi, onu yansıtan bir Boolean veren bir `Decidable p` örneği varsa karar verilebilirdir (@def:cls-decidable). `if` ve `decide` böyle bir örneğe ihtiyaç duyar. Gerçek sayıların eşitliği yalnızca klasik mantıkla karar verilebilirdir, bu yüzden onu test eden bir tanım `noncomputable` olmalıdır.
