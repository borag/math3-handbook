---
title: "k-ortalamalar ve hiyerarşik kümeleme"
source: content/C5-data-analysis/07-k-means/index.md
source_hash: "3f9fce72"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:kmc-opening, Bölüm 1'in 342 penguenini gaga uzunluğu ve gaga derinliğine göre, önce türleri gizli, sonra üç grup hâlinde gösterir. Grupları bir program, standartlaştırılmış dört ölçümden buldu ve türü hiç görmedi.

::: figure fig:kmc-opening {fig=c5-kmc-opening width=0.95}
342 penguen, mm cinsinden gaga uzunluğu ve gaga derinliğine göre. Solda: türler gizli. Sağda: standartlaştırılmış dört ölçüm üzerinde k-ortalamaların üç kümesi; her biri en iyi eşleştiği türün işaretiyle: Adelie dolu, Chinstrap içi boş, Gentoo çarpı. Kümesi türüyle eşleşmeyen 29 kuşun her biri bir halkayla işaretlidir. Kümelerde 132, 87 ve 123 kuş vardır.
:::

Üç grup, 342 kuşun 313'ünde üç türle eşleşir. Program, kendi merkezlerinin yakınında duran üç nokta grubu aradı ve türler de rastlantı eseri böyle gruplar oluşturur. Bu bölüm böyle programları inceler.

Bölümde iki yöntem ailesi vardır. k-ortalamalar problemi, uzaklıkların kareleri toplamı en küçük olan $k$ merkezi ister ve Lloyd algoritması bu problemi çözmeye çalışır. Hiyerarşik kümeleme her seferinde en yakın iki kümeyi birleştirir; tek bağlantı ise D1'in en küçük kapsayan ağacının başka bir biçimidir.

Programlar `examples/C5/cluster/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- k-ortalamalar problemini ifade etmek, ortalamaların ve Voronoi bölüntüsünün onun iki yarısını çözdüğünü ispatlamak ve problemin tamamının neden zor olduğunu söylemek;
- Lloyd algoritmasını çalıştırmak, bir yerel minimumda durduğunu ispatlamak, yeniden başlatmaları ve k-ortalamalar++ tohumlamasını kullanmak;
- Lance-Williams güncellemesiyle tek, tam, ortalama ve Ward bağlantısına göre kümelemek, bir dendrogramı okumak ve tek bağlantıyı en küçük kapsayan ağaçtan elde etmek;
- kümelerin sayısını dirsek, siluet ve boşluk istatistiğiyle seçmek ve bir kümelemeyi bilinen sınıflarla düzeltilmiş Rand indeksiyle karşılaştırmak;
- Kleinberg'in olanaksızlık teoremini ifade etmek ve k-ortalamaların bulamadığı küme şekillerini saymak.

## Ön koşullar

Bu cildin Bölüm 1'inden [[standardized-data|standartlaştırılmış veri]] (@def:dmx-standardized) ve Gram matrisinden uzaklıkların kareleri (@def:dmx-gram, @thm:dmx-gram-distance) gerekir. A1'den [[centred-data|merkezlenmiş veri]] ve [[sample-covariance|örneklem kovaryansı]] (@def:centred-data, @def:sample-covariance) gerekir. D1'den [[stirling-second-kind|ikinci tür Stirling sayıları]] (@def:stirling-second), [[minimum-spanning-tree|en küçük kapsayan ağaç]] (@def:minimum-spanning-tree) ve Kruskal algoritması (@alg:kruskal, @thm:kruskal-correct) gerekir. Ayrıca N2'nin [[euclidean-distance|Öklid uzaklığı]], burada birkaç merkezin bir fonksiyonunun [[local-minimum|yerel minimumu]] (@def:local-minimum) ve bir rastgele değişkenin [[expected-value|beklenen değeri]] gerekir.
