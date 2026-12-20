---
title: Özet
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/summary.md
source_hash: "e620f39d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Taktik durumu, hedeflerin bir listesidir. Her hedef, bir hipotezler bağlamından ve bir amaç tipinden oluşur (@def:tac-tactic-state). Bir taktik ilk hedef üzerinde çalışır. Hedefi kapatabilir, değiştirebilir ya da birkaç hedefe bölebilir.
- Her hedef, bitmemiş bir terimdeki bir boşluktur. Bir taktik ispatı boşlukları doldurur ve hiç hedef kalmadığında terim, ispat terimi olur (@def:tac-proof-term, @def:tac-tactic-proof). `#print` onu gösterir.
- Temel taktiklerin her biri terimin küçük bir parçasını yazar. `intro` bir `fun`, `apply` bir uygulama, `constructor` ve `use` bir kurucu yazar. `obtain` eleme kurallarını, `left` ve `right` `∨` tipinin iki gömmesini, `exfalso` ise `False` elemesini yazar. `by_contra` çelişkiyle ispatı, `induction` ise özyineleyiciyi yazar.
- Terim ispatı, terimi doğrudan yazar: anonim kurucular, örüntülü `fun`, `match`, `▸`, `have` ve `show ... from` kullanır (@def:tac-term-proof). Bir `by` bloğu bir terimin bir parçasını doldurabilir. `exact` ve `refine` ise bir taktik ispatına terimler yerleştirir.
- `show_term`, bir taktik bloğunun kurduğu terimi yazdırır. `exact?` ve `apply?` ise kütüphanede hedefi kapatan bir lemma arar.
- Eşitlik, tek kurucusu `Eq.refl` olan `Eq` tümevarımsal tipidir. Bir yeniden yazma, hedefi bir motife soyutlar ve onun terimi, yeni hedefin bir ispatına uygulanan `Eq.mpr (congrArg P h)` terimidir (@prop:tac-rw-is-eq-rec). `funext`, `ext`, `congr` ve `calc`, eşitlikler için diğer araçlardır.
- Uzun bir ispata yapıyı `have` ve `suffices`, odak noktaları, `case`, `all_goals` ve `<;>` ile daha sonra kullanılan hipotezlerin adları verir.
- Ayrıntılandırma, kaynak metni bir terime çevirir ve taktikleri çalıştırır (@def:tac-elaboration). Çekirdek terimi denetler ve tipini önermeyle karşılaştırır (@def:tac-proof-kernel). Bu yüzden taktiklere güvenmek gerekmez: bu, de Bruijn ölçütüdür (@rem:tac-de-bruijn). @alg:tac-goal-engine içindeki motor bunu Go ile gösterir.
- Lean üç aksiyoma güvenir: `propext`, `Quot.sound` ve `Classical.choice` (@def:tac-standard-axioms). Üçüncü hâlin olmazlığı bunların bir teoremidir (@prop:tac-em-from-choice). `#print axioms`, bir teoremin kullandığı aksiyomları listeler. `native_decide` ile yapılan bir ispat ise derleyiciye güvenen bir aksiyom ekler.
