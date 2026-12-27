---
title: Notlar
source: content/P5-information-theory/01-entropy-chain-rule/notes.md
source_hash: "c8375181"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Ralph Hartley 1928'de bilgiyi, olanaklı mesajların sayısının logaritmasıyla ölçtü [@hartley1928]. Claude Shannon, 1948 tarihli makalenin ilk sayfasında ona atıfta bulunur [@shannon1948]. Bu makalede eşit olmayan olasılıklar için formül, entropi adı, zincir kuralı, koşullamanın entropiyi artıramayacağını söyleyen teorem ve ikinci ekinde @thm:entr-uniqueness ile verilen karakterizasyon vardır. Shannon bu makalede “bit” sözcüğünü John W. Tukey'in önerdiğini yazar. Formülün istatistiksel mekanikteki daha eski kullanımını da anar.

Dmitry Faddeev, sonlu dağılımlar için entropi kavramı üzerine 1956'da bir makale yayımladı [@faddeev1956]. Sürekliliği yalnızca iki harf için isteyen, @exr:entr-two-letters alıştırmasındaki karakterizasyon sık sık onun adını taşır. John von Neumann'ın yanlı bir madenî para için hileyi içeren makalesi 1951 tarihlidir [@vonneumann1951], Peter Elias'ın yansız rastgele diziler üzerine makalesi ise 1972 tarihlidir [@elias1972]. Donald Knuth ve Andrew Yao, ağaçlara ilişkin teorilerini 1976'da bir sempozyumda sundu [@knuthyao1976].

## Buradan nereye

Bölüm 2, iki dağılım arasındaki uzaklığı Gibbs eşitsizliğinin iki tarafının farkıyla ölçer ve iki değişkenin paylaştığı şeye bir ad verir. Bölüm 4, uzun bir kelimenin, olasılığı yüksek yaklaşık $2^{nH}$ değeri olduğunu gösterir. Bölüm 5, @sec:entr-opening kısmındaki soruları kodlara dönüştürür. İkili entropi fonksiyonu, D5'te, verilen bir kelimenin yakınındaki kelimeleri de sayar. N16'daki bir bölüntünün entropisi, bir bölüntünün kümeleri için aynı formüldür ve böylece bir dönüşümün de bir entropisi olur. P8'deki entropi fonksiyoneli bu formülün bir akrabasıdır, aynısı değildir.

## Başka kitaplar

Thomas Cover ve Joy Thomas bu konuları, birçok alıştırmayla birlikte, kitaplarında Bölüm 2'de, yazı tura atışlarının ağaçlarını ise Bölüm 5'te ele alır [@coverthomas2006]. Yury Polyanskiy ve Yihong Wu kitaplarında, Bölüm 1'de, entropiyle başlar ve daha hızlı ilerler [@polyanskiywu2025].

## Lean

Mathlib'de $-x \ln x$ fonksiyonu `Real.negMulLog` adıyla, `Real.negMulLog_nonneg` ile ve içbükeyliği `Real.concaveOn_negMulLog` içinde olmak üzere vardır [@mathlib2026]. İkili entropi fonksiyonu `Real.binEntropy` adını taşır, sınırı da `Real.binEntropy_le_log_two` ile verilir. Bunlar doğal logaritmayı kullanır. Bir dağılımın entropisi, zincir kuralı ve karakterizasyon yeni bağlantılar olarak planlanmıştır.
