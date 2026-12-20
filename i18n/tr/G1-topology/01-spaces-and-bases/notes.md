---
title: Notlar
source: content/G1-topology/01-spaces-and-bases/notes.md
source_hash: "5fc4089c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Maurice Fréchet, 1906 tarihli tezinde soyut kümelerde limitleri inceledi: fonksiyonlardan, eğrilerden ya da noktalardan oluşan kümeler, bir uzaklıkla ya da dizilerin limitleri için bir kuralla birlikte [@frechet1906]. Felix Hausdorff 1914'te komşuluklarla verilen bir uzaya doğru adımı attı [@hausdorff1914]. Onun (A), (B) ve (C) aksiyomları @exr:tsp-hausdorff-axioms alıştırmasındakilerdir; (D) aksiyomu ise iki noktayı ayrık komşuluklarla ayırır. Bölüm 6 bu aksiyomu inceler.

Casimir Kuratowski 1922'de kapanışı temel kavram olarak aldı [@kuratowski1922a]. Bu makale, 1920 tarihli tezinin ilk kısmıdır ve ortamı Öklid uzayının nokta kümeleridir. Kapanışın dört özelliğini, @def:tsp-kuratowski içindekileri, aksiyom olarak aldı ve kapalı ve açık kümeler teorisinin geri kalanını bunlardan türetti. Aynı makalede kapanış ve tümleyenin en çok on dört küme verdiğini ispatladı ve @thm:tsp-fourteen içindeki gibi, doğrunun on dört küme veren bir kümesini verdi.

Yarı açık aralıkların taban olarak kullanımı, Robert Sorgenfrey'in 1947 tarihli kısa bir notunda görülür [@sorgenfrey1947]. Sorgenfrey, iki parakompakt uzayın çarpımının parakompakt olmak zorunda olmadığını göstermek için $\mathbb{R}_{\ell}$ doğrusunu kullandı. $\mathbb{R}_{\ell} \times \mathbb{R}_{\ell}$ karesi, Bölüm 6'daki bir ayırma aksiyomunu sağlamaz.

## Buradan nereye

Bölüm 2 sürekli dönüşümleri açık kümelerle tanımlar. Bölüm 3 eski uzaylardan alt uzaylar, çarpımlar ve bölüm uzayları olarak yeni uzaylar kurar. Bölüm 4 bağlantılı uzayları inceler, Bölüm 6 da $\mathbb{R}_{\ell}$ ve $[0, \omega_1)$'i test örnekleri olarak kullanıp ayırma aksiyomlarını inceler. Bölüm 8 dizilerin yerine ağları ve filtreleri koyar. @prop:tsp-cocountable-sequences içindeki dizilerin aksine, bunlar her uzayda kapanışı bulur.

## Başka kitaplar

[@munkres2000, Bölüm 2] tabanları, alt tabanları, sıralama topolojisini ve kapanışı bu bölümle aynı sırayla ele alır ve çok sayıda alıştırma sunar. Mathlib bir uzayı `TopologicalSpace` sınıfıyla tanımlar. Bu tanımda `IsOpen`, `IsClosed`, `closure`, `interior`, `frontier`, `nhds`, `TopologicalSpace.IsTopologicalBasis` ve `TopologicalSpace.generateFrom` kullanılır [@mathlib2026].
