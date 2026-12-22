---
title: Notlar
source: content/F7-type-theory/10-universes/notes.md
source_hash: "583d2290"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Russell'ın tip hiyerarşisi [@russell1908] ve Martin-Löf'ün `V : V` içeren ilk teorisi [@martinlof1971], @sec:univ-why içindeki iki cevaptır. Girard doktora tezinde U sisteminin ve dolayısıyla ikinci cevabın tutarsız olduğunu gösterdi [@girard1972]. Bunun üzerine Martin-Löf, bütün tiplerin tipinin yerine bir evren hiyerarşisi koydu.

Coquand, yüksek mertebeden mantığın ve yapılar hesabının uzantılarının tutarlılığını inceledi ve paradoksun uygulandığı daha fazla sistem buldu [@coquand1986]. Hurkens, paradoksun terimini, λU⁻ içinde, $\sigma$ ve $\tau$ dönüşümleri bulunan bir evren üzerine kurulu kısa bir terime indirdi ve bu terimin nasıl indirgendiğini inceledi [@hurkens1995]. Harper ve Pollack, bir denetleyicinin evren düzeylerini nasıl çıkarsayabileceğini ve düzeyler arasındaki kısıtları nasıl çözebileceğini gösterdi. Bu, evren çok biçimliliğini kullanışlı hâle getirdi [@harper1991]. Carneiro, Lean'in tip teorisini düzeyleriyle, impredikatif `Prop` ile, tanımsal ispat ilgisizliğiyle ve alt tekil elemeyle birlikte yazdı ve erişilemez kardinallerle bunun bir küme modelini kurdu [@carneiro2019].

## Buradan nereye

Bölüm 11, `Eq` tipini bir özdeşlik tipi olarak okur ve @prop:univ-irrelevance içindeki ilgisizlik, özdeşlik ispatlarının tekliğini verir. Bölüm 12, Lean çekirdeğinin ispat ilgisizliğini ve düzeyleri nerede denetlediğini gösterir ve `Nonempty` tipinden çıkışın tek yolu olan `Classical.choice` aksiyomunu ekler. Bölüm 13, Lean'in gücünü ZFC'nin gücüyle karşılaştırır.

## Başka kitaplar

[@avigad2024tpil], Lean'in evrenlerini, evren çok biçimliliğini ve impredikatif `Prop` evrenini kullanıcı açısından tanıtır. [@carneiro2019], Lean'in tip teorisinin tam kurallarını, büyük elemeye ilişkin koşullarla birlikte verir.
