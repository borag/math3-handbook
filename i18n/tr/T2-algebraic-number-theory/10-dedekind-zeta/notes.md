---
title: "Notlar"
source: content/T2-algebraic-number-theory/10-dedekind-zeta/notes.md
source_hash: "be6f7861"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Dirichlet, aritmetik dizilerdeki asallar üzerine teoremini 1837'de L-fonksiyonlarıyla ispatladı [@dirichlet1837]. Sonraki iki yılda ikili kuadratik formlar için sınıf sayısı formülünü buldu [@dirichlet1839]. Bizim dilimizde bunlar @sec:dzet-quadratic kısmının formülleridir. Dedekind, Dirichlet'nin derslerini yayıma hazırladı [@dedekind1871]. 1871'de, ikinci baskının X. Eki'nde (Kısım 167), bir sayı cisminin zeta fonksiyonunu ve onun $1$'deki limitini tanıttı. İdeallerini daha geniş bir okur kitlesine [@dedekind1877] içinde açıkladı.

Landau 1903'te, normu en çok $x$ olan asal ideallerin sayısının her sayı cisminde $x/\log x$ gibi büyüdüğünü ispatladı [@landau1903]. Hecke 1917'de $\zeta_K$'yi bütün düzleme devam ettirdi [@hecke1917]. Bir yıl önce Bauer iki cismi, onlarda parçalanan asallarla karşılaştırmıştı [@bauer1916]. Perlis 1977'de aynı zeta fonksiyonuna sahip cisimleri inceledi [@perlis1977].

## Buradan nereye

Bölüm 9'daki Kummer ölçütü, $\mathbb{Q}(\zeta_p)$'nin sınıf sayısı formülüne ve @thm:dzet-factorization teoremine dayanır. T3, bütün düzlemde $\zeta(s)$ ve $L(s, \chi)$'yi, T4 ise eliptik eğrilerin L-fonksiyonlarını inceler.

Mathlib'de [@mathlib2026] @def:dzet-zeta ile tanımlanan zeta fonksiyonu `NumberField.dedekindZeta`'dır. Rezidü `NumberField.dedekindZeta_residue`'dur ve @thm:dzet-class-number-formula, gerçek $s > 1$ için, `NumberField.tendsto_sub_one_mul_dedekindZeta_nhdsGT`'dir. $I_K(X)/X$'in limiti, hata için bizim sınırımız olmadan, `NumberField.Ideal.tendsto_norm_le_div_atTop`'tur. @thm:dzet-dirichlet `Mathlib.NumberTheory.LSeries.PrimesInAP` içindedir. Orada sınıf sayıları için sonlu bir formül bulamadık.

## Başka kitaplar

[@marcus2018], ideallerin sayımını ve sınıf sayısı formülünü bu cildin düzeyinde, birçok alıştırmayla ispatlar. [@neukirch1999], Bölüm VII'de fonksiyonel denklemi ve Chebotarev teoremini ispatlar. [@washington1997] sınıf sayısı formülünü siklotomik cisimler için kullanır.
