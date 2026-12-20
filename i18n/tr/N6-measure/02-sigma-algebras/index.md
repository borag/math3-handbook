---
title: "σ-cebirler ve ölçüler"
source: content/N6-measure/02-sigma-algebras/index.md
source_hash: "74a19804"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sekiz noktayı, @fig:salg-opening içindeki gibi üç hücreye bölelim ve bir noktanın yalnızca hücresini görebildiğimizi varsayalım. O zaman karara bağlayabileceğimiz kümeler, hücrelerin sekiz birleşimidir ve bunlar tümleyen ve birleşim altında kapalıdır. Bir ölçü, birleşimler yerine sayılabilir birleşimlerin kullanıldığı böyle bir küme ailesine ihtiyaç duyar. Bölüm 1, uzunluk sayılabilir toplamsal ve öteleme altında değişmez olacaksa bu ailenin $\mathbb{R}$'nin bütün alt kümelerinden oluşamayacağını gösterdi.

::: figure fig:salg-opening {fig=n6-salg-opening width=0.95}
Solda: $X = \{1, \dots, 8\}$ kümesi, $A = \{1, 2, 3\}$, $B = \{4, 5\}$ ve $C = \{6, 7, 8\}$ hücrelerine bölünmüştür. Sağda: hücrelerin $8$ birleşimi; her birleşimden, bir hücre daha içeren her birleşime bir çizgi çekilmiştir.
:::

Bu bölüm, cildin geri kalanının dilini kurar. Bir σ-cebir, tümleyen ve sayılabilir birleşim altında kapalı bir küme ailesidir (@sec:salg-algebras). Açık kümeleri içeren en küçük σ-cebir, Borel kümelerini verir (@sec:salg-generated). Bir ölçü, bir σ-cebir üzerinde sayılabilir toplamsal bir büyüklüktür ve sayılabilir toplamsallık, limitlerin ihtiyaç duyduğu sürekliliği sağlar (@sec:salg-measures). Sıfır ölçülü kümeler, tam ölçülere ve tamlamaya götürür (@sec:salg-complete). Sonra @sec:salg-pi-lambda içindeki π-λ teoremi, bir ölçünün, $(a, b]$ aralıkları gibi küçük bir küme ailesi üzerindeki değerleriyle belirlendiğini ispatlar (@sec:salg-uniqueness).

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir küme ailesinin cebir, σ-cebir, π-sistemi ya da Dynkin sistemi olup olmadığına karar vermek ve sonlu bir ailenin ürettiği σ-cebiri atomları üzerinden listelemek;
- $\mathbb{R}$ ve $\mathbb{R}^n$ içindeki Borel kümelerini üreten birkaç aileyi adlandırmak ve $\mathbb{R}^n$ içindeki bir açık kümeyi dyadik kutuların sayılabilir birleşimi olarak yazmak;
- bir σ-cebir üzerindeki bir fonksiyonun ölçü olduğunu kontrol etmek, sayma ölçüleri, Dirac ölçüleri ve nokta kütlelerinin toplamlarıyla çalışmak;
- monotonluğu, sayılabilir alt toplamsallığı, aşağıdan ve yukarıdan sürekliliği kullanmak ve ölçü sonsuz olduğunda karşı örneği vermek;
- bir ölçünün tamlamasını kurmak;
- π-λ teoremini ispatlamak ve iki ölçünün eşit olduğunu göstermek için kullanmak.

## Ön koşullar

F1'den kuvvet kümesine (@def:power-set), sayılabilir kümelere (@def:countable, @prop:card-countable-union, @thm:rationals-countable) ve Cantor teoremine (@thm:cantor-power-set) ihtiyacınız var. G1'den topolojik uzaylara (@def:tsp-topology) ihtiyacınız var. N3'ten $\mathbb{R}$ içindeki açık kümelerin aralıkların birleşimi olarak yazılmasına (@exr:mtop-open-sets-of-r), $G_\delta$ ve $F_\sigma$ kümelerine (@def:baire-g-delta, @def:baire-f-sigma, @prop:baire-rationals) ve sıfır ölçülü kümelere (@def:leb-measure-zero, @def:leb-almost-everywhere) ihtiyacınız var. Bölüm 1'den bir uzunluk için istek listesine ve Vitali kümesine ihtiyacınız var.
