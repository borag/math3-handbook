---
title: Etiketli yapılar ve üstel formül
source: content/D2-combinatorics/08-labelled-structures/index.md
source_hash: "e9829435"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1, 2, 3, 4 köşeleri üzerindeki bir çizge, etiketlerin bir bölünüşünün her parçası üzerinde birer bağlantılı çizgeden oluşan bir kümedir. Bu dört etiket üzerindeki 64 çizgeden 38'i bağlantılıdır ve @fig:lbl-opening hepsini çiziyor. 38 sayısını bulmak için bir listeye gerek yoktur. Bütün çizgelerin üstel üreteç fonksiyonunu yazmak kolaydır ve bunun logaritması, bağlantılı çizgelerin üstel üreteç fonksiyonudur.

::: figure fig:lbl-opening {fig=d2-lbl-opening width=1.0}
1'den 4'e kadar etiketler üzerindeki 38 bağlantılı çizge. 1 numaralı köşe sol üsttedir ve etiketler saat yönündeki sırayla gelir. Çizgeler biçimlerine göre gruplanmıştır ve her biçimin kendi rengi vardır: 12 yol, 4 yıldız, 3 döngü, 12 kuyruklu üçgen, 6 kirişli döngü ve 1 tam çizge.
:::

Bu bölüm, Bölüm 7'nin sözlüğünü etiketli nesneler için yeniden kurar. İki etiketli nesnenin çarpımı etiketleri aralarında paylaştırır ve bu çarpımın serilerdeki karşılığı, D1'de bulunan üstel üreteç fonksiyonların çarpımıdır. Küme yapısı üstel fonksiyona, devir yapısı logaritmaya dönüşür ve Bölüm 7'nin tekrar eden nesneler için gerek duyduğu düzeltmelerin hiçbiri gerekmez. Ardından üstel formül, bağlantılı parçalardan oluşan bir nesnenin serisinin $\exp C(x)$ olduğunu söyler.

Bu sözlükle permütasyonların, küme bölüntülerinin, involüsyonların, düzensiz sıralamaların, köklü etiketli ağaçların ve bir sonlu kümenin kendi içine dönüşümlerinin her birinin tek satırlık bir serisi olur. Her iki türden Stirling sayıları tek bir iki değişkenli seriden gelir ve D1'in alıştırma olarak bıraktığı, Bell sayıları için Dobiński formülü buradan çıkar. Bölüm, serisi $\sec x + \tan x$ olan alterne permütasyonlarla biter; bu seriyi D. André 1879'da bulmuştur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir etiketli sınıfı etiketli çarpım ve dizi, küme ve devir yapılarıyla betimlemek ve üstel üreteç fonksiyonunu yazmak;
- bir sınıf ile onun bağlantılı nesneleri arasında geçmek için üstel formülü kullanmak ve bağlantılı etiketli çizgeleri saymak;
- permütasyonları devir uzunluklarına, küme bölüntülerini blok büyüklüklerine göre saymak ve Stirling sayılarının iki değişkenli serisini kullanmak;
- Bell sayıları için Dobiński formülünü ispatlamak;
- köklü etiketli ağaçların $T = x \exp T$ denklemini yazmak ve bir sonlu kümenin kendi içine dönüşümlerini ağaç devirleriyle saymak;
- alterne permütasyonları boustrophedon ile saymak ve André teoremini ispatlamak.

## Ön koşullar

D1'den [[exponential-generating-function|üstel üreteç fonksiyonları]] ve çarpımlarını (Bölüm 7), her iki türden [[stirling-second-kind|Stirling sayılarını]], [[bell-number|Bell sayılarını]] ve bir permütasyonun [[cycle-decomposition|devir ayrışımını]] (Bölüm 8) bilmeniz gerekir. Ayrıca [[connected-graph|bağlantılı çizgeleri]] (Bölüm 10) ve Cayley formülüyle birlikte [[rooted-tree|köklü ağaçları]] (Bölüm 11) bilmelisiniz. Bölüm 7'den [[combinatorial-class|kombinatoryal sınıfları]], yapıları ve @lem:smb-exp-log içindeki formal üstel fonksiyonu ve logaritmayı bilmeniz gerekir.
