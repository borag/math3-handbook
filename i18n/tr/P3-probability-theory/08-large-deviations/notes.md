---
title: Notlar
source: content/P3-probability-theory/08-large-deviations/notes.md
source_hash: "91fcc2d1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Filip Lundberg, 1903 tarihli tezinde [@lundberg1903] hasarları Poisson süreciyle gelen bir sigorta şirketi modelini ortaya koydu ve daha sonra @prop:ldev-lundberg içindeki üstel sınırı buldu. Harald Cramér aynı problem üzerinde uzun yıllar çalıştı. 1938'de, bugün onun adını taşıyan örneklem ortalaması teoremini eğilmiş dağılımla ispatladı; bu dağılıma sonradan eşlenik dağılım dendi [@cramer1938]. Amacı, aktüerlerin ihtiyaç duyduğu uzak kuyrukta normal yaklaşımı düzeltmekti.

Herman Chernoff, 1952'de iki hipotez arasındaki testler için $e^{-nI(x)}$ sınırını verdi ve en iyi testin üssünü, yani @eq:ldev-chernoff-information ifadesini buldu [@chernoff1952]. Wassily Hoeffding, 1963'te sınırlı terimler için kendi adını taşıyan eşitsizliği ispatladı [@hoeffding1963]. Ivan Sanov, 1957'de ampirik dağılım üzerine teoremi ispatladı [@sanov1957]. S. R. S. Varadhan, 1966'da büyük sapmalar ilkesinin genel tanımını verdi. Bununla birlikte, $\int e^{nF} \, d\nu_n$ integralleri için bugün onun adını taşıyan asimptotiği de verdi [@varadhan1966].

## Buradan nereye

Bölüm 10, Lundberg eşitsizliğini bir martingal ile yeniden ispatlar ve sınırlı artışlı martingaller için Hoeffding eşitsizliğini genişleten üstel sınırlar verir. Bölüm 13, Brown hareketini tanıtır. Schilder'e ait olan ve Brown hareketinin yolları için geçerli olan bir büyük sapmalar ilkesi, bir noktadan başka bir noktaya en ucuz yolu anlatır. Aynı fikir, rastgele dinamik sistemlerin küçük gürültü limitlerini de belirler. İstatistiksel fizikte @thm:ldev-contraction ve @exr:ldev-gibbs-die, dengedeki büyük bir sistemin neden bir Gibbs dağılımına sahip olduğunu açıklar. Bilgi teorisi üzerine P5 cildi, tipler yöntemini kodlama ve testler için kullanır.

## Başka kitaplar

Rick Durrett (2019), Cramér teoremini kısa bir ispatla verir [@durrett2019, Kısım 2.7]. Amir Dembo ve Ofer Zeitouni (1998), büyük sapmalar üzerine standart kitaptır. Cramér teoremini $\Lambda$ üzerinde hiçbir koşul olmadan, Sanov teoremini Polonya uzaylarında, daraltma ilkesini ve Varadhan lemmasını birçok uygulamayla ispatlar [@dembozeitouni1998]. William Feller'in ikinci cildi, iflas problemini ve $\psi(u)$ için kesin formülün arkasındaki yenileme denklemini ele alır [@feller1971].

## Lean

Mathlib, moment üreten fonksiyonu `ProbabilityTheory.mgf` ve kümülant üreten fonksiyonu `ProbabilityTheory.cgf` olarak `Moments/Basic.lean` dosyasında tanımlar. Chernoff sınırı `measure_ge_le_exp_mul_mgf` teoremidir, `measure_ge_le_exp_cgf` ise bunun bir varyantıdır. Bağımsız toplamlar için kural `iIndepFun.mgf_sum` olarak verilmiştir. @exr:ldev-lean bunları birleştirir. Eğilmiş ölçü `MeasureTheory.Measure.tilted` olarak tanımlıdır. `Moments/Tilted.lean` dosyası, eğilmiş dağılımın ortalamasının kümülant üreten fonksiyonun türevi olduğunu (`integral_tilted_mul_self`) ve varyansının ikinci türevi olduğunu (`variance_tilted_mul`) ispatlar. Bu, @prop:ldev-tilted-mean önermesinin 1. maddesindeki gibidir. Göreli entropi `InformationTheory.klDiv` olarak tanımlıdır. $\Lambda$'nın Legendre dönüşümü, Cramér teoremi ve Sanov teoremi Mathlib'de bulunamadı.
