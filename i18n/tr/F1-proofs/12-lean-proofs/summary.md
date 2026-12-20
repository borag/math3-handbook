---
title: Özet
source: content/F1-proofs/12-lean-proofs/summary.md
source_hash: "5ca2e203"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir ispatı okumak için hedefi bulun, planı bulun, her adımı kontrol edin ve adımları bir örnek üzerinde test edin. İspat bir hedefler ağacıdır: her adım bir hedefi daha basit hedeflerle değiştirir ve her yaprak bir tanım, bir aksiyom veya önceden ispatlanmış bir teorem olduğunda ispat tamamlanır.
- İyi yazılmış bir ispat neyi ispatladığını belirtir, her nesneyi kullanmadan önce adlandırır, okuyucusu için açık olmayan her adıma bir gerekçe verir ve nerede bittiğini söyler. “Olsun”, “varsayalım”, “o zaman”, “dolayısıyla” ve “yani” sözcüklerinin her birinin tek bir görevi vardır.
- Beş hata sık görülür: karşıtını ispatlamak veya iddiadan başlamak, eksik bir durum, yanlış sıradaki niceleyiciler, sıfıra bölme ve döngüsel akıl yürütme. Örnekleri kontrol etmek bir iddiayı test eder, ama yalnızca sonlu sayıda durum hakkındaki bir iddiayı ispatlar.
- Bir taktik, bir Lean ispatının hedefini değiştirir (@def:tactic). `intro`, `apply`, `exact`, `rw`, `simp`, `induction`, `rcases`, `use`, `constructor`, `omega` ve `decide` taktiklerinin her biri, kâğıt üzerindeki bir ispatın bir adımını yapar. Infoview her taktikten sonra bağlamı ve hedefi gösterir.
- Mathlib bir lemmayı, onun ifadesine göre adlandırır. Bir lemma bulmak için adını tahmin edip `#check` ile test edin, `exact?` veya `apply?` taktiğine sorun veya belgelerde arayın.
- Lean bir ispatın her adımını kontrol eder ve `#print axioms` ispatın `sorry` kullanıp kullanmadığını gösterir. Lean, bir ifadenin adının veya yazarının kastettiği şeyi söyleyip söylemediğini kontrol etmez. Hipotezlerin sağlanabildiğini, çıkarma ve bölmenin kâğıt üzerindeki gibi davrandığını ve tanımların olağan tanımlarla uyuştuğunu kontrol edin.
