---
title: "Notlar"
source: content/T2-algebraic-number-theory/02-norm-trace-discriminant/notes.md
source_hash: "56288066"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Dedekind diskriminantı yalnızca bir denkleme değil, bir cisme bağladı. 1878'de bir $\theta$ tam sayısının indeksini inceledi ve bir asalın bu indeksi bölüp bölmediğini bir polinomun nasıl belirlediğini gösterdi [@dedekind1878]. @ex:nrmd-dedekind içindeki $x^3 - x^2 - 2x - 8$ kübiği onun örneğidir. Bir kökün kuvvetlerinin $-2012$ diskriminantını ve cismin, *Grundzahl* (temel sayı) dediği $-503$ diskriminantını hesapladı ve her indeksin çift sayı olduğunu gösterdi. Hensel daha sonra bir cismin bütün indekslerini bölen asalları inceledi [@hensel1894].

Diskriminantın işareti Brill'e, bir denklemin diskriminantı üzerine 1877 tarihli bir makaleye dayanır [@brill1877]. Stickelberger'in $4$ modülündeki kalanı içeren makalesi, 1897'de Zürih'te yapılan ilk Uluslararası Matematikçiler Kongresi'nin bildirilerindedir [@stickelberger1897]. Konuşma duyurulmuştu, ama ona zaman kalmadı.

Rastgele bir polinom için @cor:nrmd-squarefree koşulu çoğu zaman doğrudur, ama verilen bir derecede sonsuz kez geçerli olduğunu ispatlamak zordur. Kedlaya her derece için ve ayrıca derecenin izin verdiği her gerçek kök sayısı için bir kuruluş verdi [@kedlaya2012].

## Buradan nereye

Bölüm 4, $d_K$'yi hangi asalların böldüğünü açıklar. Bunlar, $\mathcal{O}_K$ içindeki ideallerinin tekrarlanan bir çarpanı olan asallardır. Aynı bölüm indeksi asalların çarpanlara ayrılması için kullanır ve Dedekind'in kübik cisminin kuvvetlerden oluşan bir tam tabanı olmadığını gösterir. Bölüm 5'te $\sqrt{\lvert d_K\rvert}$ sayısı, @fig:nrmd-area içindeki gibi, $2$'nin bir kuvveti olan bir çarpan farkıyla, bir kafesin bir hücresinin hacmidir. Bölüm 9 her siklotomik cismin diskriminantını bulur.

Mathlib'de [@mathlib2026] bir eleman ailesinin diskriminantı `Algebra.discr`'dir ve $d_K$ `NumberField.discr`'dir. `NumberField.discr_eq_discr` teoremi her tam tabanın aynı sayıyı verdiğini söyler. @prop:nrmd-square `Algebra.discr_eq_det_embeddingsMatrixReindex_pow_two`'dur ve @prop:nrmd-power-basis önermesinin normlu biçimi `Algebra.discr_powerBasis_eq_norm`'dur. @prop:nrmd-units önermesindeki birim testi `NumberField.isUnit_iff_norm`'dur ve @prop:nrmd-sign `NumberField.sign_discr`'dir.

## Başka kitaplar

[@marcus2018, Bölüm 2] diskriminantı, tam tabanları ve bileşik cisimleri bir tek bölümde, birçok alıştırmayla ele alır. [@stewarttall2015] tam tabanları bir asaldaki aynı testle hesaplar ve daha çok küçük örnek içerir. [@neukirch1999, Bölüm I] daha kısadır ve diskriminantı tam halka genişlemelerinin genel çerçevesine yerleştirir.
