---
title: Notlar
source: content/S21-counting-and-probability/03-choosing-subsets/notes.md
source_hash: "55c81aaf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Mahavira, Hindistan'da *Ganita Sara Samgraha* adlı kitabı yazdı ve kitap MS 850 yılına tarihlenir. Kitap, Jaina matematiğinde özel bir ilgi konusu olan permütasyonlar ve kombinasyonlar için özel kurallar verir [@oconnor2000mv].

Avrupa'da Jacob Bernoulli, *Ars conjectandi* adlı kitabının ikinci kısmını permütasyonlara ve kombinasyonlara ayırdı [@bernoulli1713]. Kitap 1713'te Basel'de basıldı. Bernoulli, oyunların ve tekrarlanan denemelerin olasılıkları için bu sayımlara ihtiyaç duydu.

$\binom{n}{k}$ sembolü 1826'da, Andreas von Ettingshausen'in *Die Combinatorische Analyse* adlı kitabında görünür. Birçok hesap makinesi nCr biçimini gösterir. George Chrystal bu biçimi 1899 tarihli *Algebra* kitabında kullandı [@miller2026st].

## Buradan nereye

Bölüm 4, binom katsayılarını Pascal üçgenine yerleştirir ve @prop:cmb-chair önermesindeki gibi iki yolla sayarak Pascal kuralını ispatlar. Bölüm 5, $\binom{n}{k}$ sayısının $(a + b)^n$ açılımında $a^{n-k} b^k$ teriminin katsayısı olduğunu gösterir (@thm:bnt-binomial) ve @cor:cmb-sum sonucunu cebirle yeniden ispatlar (@prop:bnt-row-sum). @sec:eql-counting kısmında bir iskambil elinin olasılığı, iki binom katsayısının bölümüdür.

D1 Ayrık Matematik, tekrarlı seçimleri genel olarak sayar ve @sec:cmb-stars kısmındaki yıldızlar ve çubuklar, onun sonuçlarından birinin özel bir hâlidir.

## Başka kitaplar

Patrick [@patrick2007], her problemde sıranın önemli olup olmadığına karar verir ve kurulları, iskambil ellerini ve eş nesnelerin paylaşımlarını sayar. Benjamin ve Quinn [@benjamin2003], binom katsayılarının birçok özdeşliğini, @prop:cmb-chair önermesindeki gibi bir kümeyi iki yolla sayarak ispatlar.
