---
title: Notlar
source: content/F14-monoidal-categories/03-string-diagrams/notes.md
source_hash: "5ae7a4ec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1980'de Kelly ve Laplaza, bir kategori üzerindeki serbest kompakt kapalı kategoriyi betimledi [@kellylaplaza1980]. Onun morfizmaları etiketli yaylar ve ilmekler olarak çizilebilir. 1991'de Joyal ve Street, resimlerin monoidal kategoriler için doğru olduğunu, düzlemdeki eğriler ve deformasyonlarla ispatladı [@joyalstreet1991]. Bu çizgelere ilerleyen adını verdiler. Delpeuch ve Vicary 2022'de hamleyi bir yeniden yazma kuralı olarak inceledi [@delpeuchvicary2022]. Ayrıca Joyal ve Street'in teoreminin, deformasyon sırasında çizgelerin ilerleyen kalmasının gerekmediği daha güçlü bir biçimini ispatladılar.

## Buradan nereye

Bölüm 4, Hopf cebirlerinin kurallarını bu yolla çizer. Bölüm 5'te bir ip başka bir ipin üzerinden geçebilir. Bölüm 6 nesnelerin iplerini büker ve @prop:strd-adjunction içindeki zikzak denklemleri bir dual nesnenin tanımı olur.

## Mathlib

Mathlib [@mathlib2026] bir katmanı, $f$'nin soluna ya da sağına bir ip koyan `X ◁ f` ve `f ▷ Y` işlemleriyle yazar. İki kutu için yer değiştirme hamlesi `whisker_exchange` lemmasıdır. `Tactic/Widget/StringDiagram.lean` dosyası, bir hedefin resmini ispatın yanında gösterir. $\mathcal{D}(\Sigma)$ kategorisini ya da Joyal ve Street teoremini Mathlib'de bulamadık.

## Başka kitaplar

Selinger'in derleme makalesi [@selinger2010], birçok monoidal kategori türü için resim dillerini listeler. Heunen ile Vicary [@heunenvicary2019] ve Coecke ile Kissinger [@coeckekissinger2017] kuantum teorisini resimlerle öğretir ve resimleri aşağıdan yukarıya okur.
