---
title: "Notlar ve tarihçe"
source: content/N16-ergodic-theory/05-invariant-measures/notes.md
source_hash: "e665543e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Krylov ve Bogolyubov, kompakt bir metrik uzayın sürekli bir dönüşümünün bir değişmez ölçüsü olduğunu 1937'de ispatladı [@krylov1937]. Oxtoby 1952'de bu teorinin bir derlemesini yazdı [@oxtoby1952].

Weyl, @thm:uqe-weyl-polynomial teoremini 1916'da üstel toplamların tahminleriyle ispatladı [@weyl1916]. Furstenberg, @thm:uqe-furstenberg teoremini 1961'de, simidin birkaç değişmez ölçüsü olan minimal bir dönüşümünü de içeren bir makalede buldu [@furstenberg1961]. Weyl teoreminin çarpık çarpımlarla ispatı onun kitabındadır [@furstenberg1981].

Thue-Morse dizisi, Prouhet'nin 1851 tarihli bir makalesinde örtük olarak vardır. Thue onu 1906'da, tekrarsız kelimeler üzerine bir incelemede tanıttı; Morse da 1921'de yüzeylerin geometrisinde yeniden buldu. Bu hikâyeyi Allouche ve Shallit anlatır [@allouche1999]. Morse ve Hedlund, diziler üzerindeki kaydırmayı kendi başına bir konu yaptı [@morse1938]. Michel, ilkel yerine koymaların tek türlü ergodikliğini inceledi [@michel1976].

## Buradan nereye

Bölüm 7, odometrelerin ve Thue-Morse sisteminin spektrumunu bulur. Bölüm 8, tek bir dönüşümün değişmez ölçülerini entropileriyle karşılaştırır. Bölüm 10, bunların her birini ergodik olanların bir ortalaması olarak yazar. Weyl teoremindeki hız T19'un konusudur.

## Başka kitaplar

Einsiedler ve Ward konuyu Bölüm 4'te [@einsiedler2011], Walters Bölüm 6'da [@walters1982], Furstenberg ise Bölüm 3'te [@furstenberg1981] işler. Queffélec'in kitabında Bölüm 5, yerine koymaların sistemleri üzerinedir [@queffelec2010]. Kuipers ve Niederreiter eşit dağılımı işler [@kuipers1974].

Mathlib'de bir değişmez ölçünün varlığı `exists_measurePreserving_probabilityMeasure` olarak bulunur. @thm:uqe-extreme teoreminin uç noktalar üzerine iddiası `Ergodic.iff_mem_extremePoints`'tir. Kompakt bir grubun bir dönmesi için `ergodic_mul_left_iff_denseRange_zpow`, dönmenin ancak ve ancak elemanın kuvvetleri yoğunsa ergodik olduğunu söyler [@mathlib2026].
