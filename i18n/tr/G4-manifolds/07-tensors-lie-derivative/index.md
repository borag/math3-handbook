---
title: Tensörler, Riemann metrikleri ve Lie türevi
source: content/G4-manifolds/07-tensors-lie-derivative/index.md
source_hash: "6b20d8f5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pürüzsüz bir manifoldun teğet vektörleri vardır ama uzunlukları yoktur. Bölüm 1'deki simit, $\mathbb{R}^3$ içinde bir halkanın yüzeyi olabilir ya da karşılıklı kenarları yapıştırılmış kare olabilir. İkisi difeomorftur ama uzunlukları farklı ölçer. Ölçmek için her teğet uzayda bir iç çarpım seçmeliyiz ve bu iç çarpımın noktayla pürüzsüz biçimde değişmesini sağlamalıyız. Bu seçime Riemann metriği denir. @fig:tlie-opening üç metriği birim çemberleriyle çiziyor: bir noktanın çevresinde belli bir küçük yarıçaplı çember, bir haritada görüldüğünde, biçimi noktaya bağlı olan bir elipstir.

::: figure fig:tlie-opening {fig=g4-tlie-opening width=1.0}
Üç metrik için aynı küçük $\rho = 0.3$ yarıçaplı çemberler, haritalarda çizilmiştir. (a) Stereografik haritada yuvarlak küre: $4(du^2 + dv^2)/(1 + u^2 + v^2)^2$ metriği orijinden uzakta küçüldüğü için çemberler orijinden uzaklaştıkça büyür. (b) Düz simit, yani karşılıklı kenarları yapıştırılmış kare: bütün çemberler eşittir. (c) $a = 2$ ve $b = 0.75$ için dönel simit, $(u, v)$ açılarında: çemberler elipse yakındır. Halkanın iç tarafında, yani $a + b\cos v$ değerinin küçük olduğu $v = \pi$ orta satırında, $u$ doğrultusunda en geniştirler.
:::

$T_pM$ üzerindeki bir iç çarpım, iki teğet vektörün fonksiyonu olan bir çift doğrusal formdur. Teğet uzaylar üzerindeki çift doğrusal formlar kovaryant tensörlerdir ve bölüm onlarla başlar. Bir kovektör alanı her noktada tek bir teğet vektör alır. Bir fonksiyonun $df$ diferansiyeli ilk örnektir. Orijini çıkarılmış düzlem üzerindeki $d\theta$ açı formu, o küme üzerinde hiçbir fonksiyonun diferansiyeli olmayan bir kovektör alanıdır. Kovaryant $k$-tensörler $k$ vektör alır ve Bölüm 6'daki gibi kotanjant demetten kurulan, $M$ üzerinde vektör demetleri oluşturur.

Riemann metriği, simetrik ve pozitif tanımlı bir $2$-tensör alanıdır. Onunla eğrilerin uzunluklarını ölçeriz ve iki nokta arasındaki en kısa uzunluk $M$ üzerinde bir uzaklıktır. Bu uzaklık $M$'nin topolojisini geri verir. Birimin ayrışımı sayesinde her manifoldun bir metriği vardır, dolayısıyla her manifold metriklenebilirdir. Bir metrik ayrıca bir fonksiyonun diferansiyelini bir vektör alanına, yani gradyanına dönüştürür.

Bölümün ikinci yarısı tensör alanlarını bir $X$ vektör alanı boyunca türetir. $X$'in akışı bir tensör alanını hareket ettirir ve $0$ anındaki değişim hızı Lie türevidir. Vektör alanları üzerinde bu, Bölüm 5'teki parantezdir. Akışı metriği koruyan alana Killing alanı denir. Düzlemin üç bağımsız Killing alanı vardır, yuvarlak kürenin üç, düz simidin iki, dönel simidin bir tane. Böylece Killing alanları, haritaların görmediği bir simetriyi sezer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kovektör alanlarıyla, onların eğrisel integralleriyle ve geri çekmeleriyle çalışmak ve açı formunun bir fonksiyonun diferansiyeli olmadığını göstermek;
- kovaryant tensör alanlarını koordinatlarda yazmak ve bileşenlerini bir haritadan ötekine dönüştürmek;
- $\mathbb{R}^N$ içindeki altmanifoldlar üzerinde indüklenen metrikleri hesaplamak, örneğin $S^2$'nin stereografik haritadaki yuvarlak metriğini ve iki simidin metriklerini;
- her manifoldun bir Riemann metriği olduğunu ve Riemann uzaklığının manifoldun topolojisini verdiğini ispatlamak;
- bir metrikle indis yükseltip indirmek ve Riemann manifoldları üzerinde gradyan hesaplamak;
- fonksiyonların, vektör alanlarının ve tensör alanlarının Lie türevlerini akıştan ve formüllerden hesaplamak;
- düzlemin, kürenin ve iki simidin Killing alanlarını bulmak;
- eğrilerin uzunluklarını Simpson kuralıyla, bir metriğin Lie türevlerini de bir programla hesaplamak.

## Ön koşullar

Bölüm 2'den diferansiyel, kotanjant uzaylar ve kotanjant demet gerekir (@def:tgt-differential, @def:tgt-cotangent-space, @def:tgt-cotangent-bundle), ayrıca @eq:tgt-df-coordinates ve @eq:tgt-covector-change formülleri. Bölüm 3'ten gömülü altmanifoldlar ve daldırmalar gerekir (@def:sie-embedded-submanifold, @def:sie-immersion). Bölüm 4'ten birimin ayrışımı gerekir (@thm:pou-partition-exists). Bölüm 5'ten vektör alanları, akışlar, Lie parantezi ve bir alanın bir akış boyunca türevi gerekir (@def:vff-vector-field, @thm:vff-fundamental-flows, @def:vff-lie-bracket, @prop:vff-lie-derivative). Bölüm 6'dan vektör demetleri, kesitler ve @sec:vbd-constructions kısmındaki kurulumlar gerekir (@def:vbd-vector-bundle, @def:vbd-section). A2'den [[bilinear-form|çift doğrusal formlar]], [[dual-space|dual uzaylar]] ve [[tensor-product|tensör çarpımları]] gerekir (@def:form-bilinear, @def:tp-tensor-product). N2'den [[line-integral|eğrisel integraller]] ve [[angle-field|açı alanı]] gerekir (@def:line-integral-vector, @def:angle-field). G1'den [[metrizable-space|metriklenebilir uzaylar]] gerekir (@def:metz-metrizable).
