---
title: "Korelasyon eşitsizlikleri: Harris, FKG ve dört fonksiyon teoremi"
source: content/D4-probabilistic-method/08-correlation-inequalities/index.md
source_hash: "db9a7a2f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G(6, 1/2)$'yi çekin. Yaklaşık $0.823$ olasılıkla bir üçgen içerir. Şimdi çizgenin bağlantılı olduğunu öğrendiğinizi varsayın. Bir üçgenin bulunması daha mı olası, daha mı az olası, yoksa ikisi de değil mi? İki özellik de ayrıt eklendiğinde doğru kalır. Bu bölüm, böyle özelliklerin birbirine yardım ettiğini ispatlar: bağlantılılık verildiğinde üçgenin olasılığı yaklaşık $0.866$'dır. $(0, 1)$ içindeki her $p$ için bağlantılılık bir üçgeni en az eskisi kadar olası kılar ve aynısı bu türden herhangi iki özellik için doğrudur.

::: figure fig:corr-opening {fig=d4-corr-opening width=1}
$\{1, 2, 3\}$'ün kapsamaya göre sıralanmış sekiz alt kümesi; $\{1, 3\}$ kümesi $13$ diye yazılır. (a) $1$'i içeren ya da hem $2$'yi hem $3$'ü içeren kümelerin $\mathcal{U}$ yukarı kümesi. (b) En çok bir elemanı olan kümelerin $\mathcal{D}$ aşağı kümesi. Düzgün ölçü altında $\mu(\mathcal{U}) = 5/8$ ve $\mu(\mathcal{D}) = 1/2$'dir, ama $\mu(\mathcal{U} \cap \mathcal{D}) = 1/8$'dir ve bu, $5/16$ olan çarpımdan küçüktür.
:::

Çalıştığımız yer, sonlu bir kümenin alt kümelerinin kapsamaya göre sıralanmış ailesidir. Daha büyük kümelere geçmeye göre kapalı olan bir olay bir yukarı kümedir. T. E. Harris 1960'ta, iki yukarı kümenin bir çarpım ölçüsü altında pozitif korelasyonlu olduğunu ispatladı [@harris1960]. R. Ahlswede ve D. E. Daykin 1978'de bu olgunun ve genişlemelerinin arkasındaki tek eşitsizliği, dört fonksiyon teoremini buldu [@ahlswede1978].

Bölüm bu sonuçları ispatlar ve onları rastgele çizgeler, kesişen aileler ve perkolasyon için kullanır. Son iki kısım negatif korelasyona döner: ayrık gerçekleşme ve düzgün dağılımlı kapsayan ağaç.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir küme ailesinin ya da çizgelerin bir özelliğinin yukarı küme mi, aşağı küme mi olduğuna karar vermek;
- Harris eşitsizliğini nokta sayısı üzerinde tümevarımla ispatlamak ve onu artan olayların kesişimleri için kullanmak;
- dört fonksiyon teoremini ispatlamak ve ondan Daykin, FKG ve Holley eşitsizliklerini türetmek;
- bir ölçünün log-süpermodüler olup olmadığını kontrol etmek ve böyle olmayan bir ölçü bulmak;
- iki artan olayın ayrık gerçekleşmesinin olasılığını van den Berg ve Kesten eşitsizliğiyle sınırlamak;
- küçük bir kümenin bütün alt kümeleri üzerinden kesin beklenen değerler hesaplamak ve her eşitsizliği bir programla test etmek.

## Ön koşullar

F1'den: [[partial-order|kısmi sıralamalar]] (@def:partial-order) ve [[power-set|kuvvet kümeleri]] (@def:power-set). N6'dan: [[product-measure|çarpım ölçüleri]] (@def:fub-product-measure). P1'den: [[covariance|kovaryans]] (@def:covariance). P3'ten: perkolasyonda bir kutunun geçilmesi (@ex:indep-percolation). D1'den: [[spanning-tree|kapsayan ağaçlar]] (@def:spanning-tree), [[perfect-matching|mükemmel eşlemeler]] (@def:perfect-matching) ve [[planar-graph|düzlemsel çizgeler]] (@def:plane-graph). Bölüm 4'ten: [[binomial-random-graph|binom]] ve [[uniform-random-graph|düzgün rastgele çizgeler]] (@def:gnp-model), [[monotone-graph-property|monoton çizge özellikleri]] (@def:gnp-monotone) ve @prop:gnp-monotone-coupling. Bölüm 5'ten: @thm:lll-general.
