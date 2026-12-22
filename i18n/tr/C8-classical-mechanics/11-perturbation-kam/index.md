---
title: "Pertürbasyon teorisi ve KAM"
source: content/C8-classical-mechanics/11-perturbation-kam/index.md
source_hash: "2dd26dee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sürtünmesiz bir tekerleğe, saniyede bir kez, hep aynı kuvvetle aynı yönde vurun. Döndürme etkisi tekerleğin açısına bağlıdır. Tekerlek gittikçe daha hızlı mı döner? Kural bir satır cebirdir ve @fig:kam-opening onun ne yaptığını gösteriyor.

::: figure fig:kam-opening {fig=c8-kam-opening width=0.75}
$K = 0.97$ için darbeli rotor: birçok başlangıç için her darbeden önceki $q$ açısı ve $p$ momentumu. Kapalı eğriler ve dalgalı çemberler düzeni, gri bölgeler kaosu gösterir. Vurgulu iki eğri, bütün silindiri dolanan, altın frekanslı, hesapla bulunmuş çemberlerdir. Hiçbir yörünge onları geçemez.
:::

Darbeler olmadan tekerlek integrallenebilir bir sistemdir ve Bölüm 10 onu tam olarak betimler. Küçük darbelerle yalnızca integrallenebilir bir sisteme yakındır. Astronomlar iki yüz yıl boyunca aynı problemle gökyüzünde karşılaştı: gezegenler birbirini biraz bozar ve küçük etkilerin birikip birikmediğini kimse bilmiyordu. Bu bölümün iki cevabı vardır. Ortalama alma, uzun ama sınırlı bir süre boyunca ne olduğunu söyler. Kolmogorov, Arnold ve Moser'in teoremi ise değişmez torların çoğunun sonsuza dek varlığını koruduğunu söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- integrallenebilir bir sisteme yakın bir sistemi yazmak ve $\varepsilon$'un bir kuvvet serisinin neden başarısız olabileceğini açıklamak;
- hızlı bir salınımın ortalamasını almak ve hata için bir sınır vermek;
- hızlı sarsılan bir sarkacın neden dik durabildiğini açıklamak;
- etkiyi adyabatik değişmez olarak kullanmak;
- homolojik denklemi çözmek ve küçük bölenlerini bulmak;
- bir frekans vektörünün Diofant olup olmadığına karar vermek ve bir Lindstedt serisi hesaplamak;
- KAM teoremini varsayımlarıyla ifade etmek ve neyi iddia etmediğini söylemek;
- darbeli rotorun benzetimini yapmak ve bir rezonansın genişliğini tahmin etmek.

## Ön koşullar

Bölüm 10'dan etki-açı değişkenleri (@thm:larn-action-angle), frekans dönüşümü (@def:larn-frequency-map) ve torlar üzerindeki yoğun yörüngeler (@prop:larn-weyl) gerekir. Bölüm 9'dan üreteç fonksiyonlar (@prop:hjac-generating), Bölüm 7'den Liouville teoremi (@thm:hmec-liouville) gerekir. Bölüm 4, askı noktası hareket eden sarkacı verir (@eq:sosc-pivot). N4'ten Gronwall eşitsizliği (@cor:dep-gronwall-affine) ve çözümlerin devam ettirilmesi (@thm:exu-blowup) gerekir. N3'ten düzgün yakınsama (@prop:nsp-m-test) ve karmaşık Stone-Weierstrass teoremi (@thm:sw-complex), N2'den ise sıfır ölçülü kümeler (@rem:mult-measure-zero) gerekir.
