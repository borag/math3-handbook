---
title: "Çoklu alt harmonik fonksiyonlar ve sözde dışbükeylik"
source: content/N15-several-complex-variables/04-pseudoconvexity/index.md
source_hash: "a9b91f8a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{C}^2$'deki birim kürenin iki yanı vardır. İçeride, yuvarda, $\frac{1}{1 - z}$ fonksiyonu holomorftur ve $(1, 0)$ noktasında daha ileri gidemez. Dışarıda hiçbir fonksiyonun böyle bir noktası yoktur. @cor:hart-isolated gereğince $\lvert (z, w) \rvert > 1$ için holomorf olan her fonksiyon $\mathbb{C}^2$'nin tamamına genişler. İki yan eşit derecede pürüzsüzdür. Bir fonksiyon hangi yanda olduğunu nasıl görebilir?

Küreye $(1, 0)$'da değen $z = 1$ karmaşık doğrusuna ve $\rho = \lvert z \rvert^2 + \lvert w \rvert^2 - 1$ fonksiyonuna bakın. Bu doğrudaki, noktanın çevresindeki bir çember üzerinde şu geçerlidir:
$$ \rho(1, r e^{i\theta}) = r^2 > 0 = \rho(1, 0) . $$ {#eq:plsh-two-sides}
Demek ki doğru, @fig:plsh-two-sides içindeki gibi, noktanın yakınında dış yandadır. İç yandaki bir bölgeyle kesişmez. Dış yandaki bir bölgede ise küçük diskleri, sınır çemberleri bölgede kalırken, kürenin içinden geçirebiliriz. Maksimum ilkesi gereğince bütün holomorf fonksiyonlar diskleri izlemek zorundadır.

::: figure fig:plsh-two-sides {fig=n15-plsh-two-sides width=0.95 panels=2}
$(1, 0)$ noktasının yakınında, $\operatorname{Re} z$ ve $\operatorname{Re} w$ düzleminde $\mathbb{C}^2$'nin birim küresi ve $z = 1$ karmaşık doğrusu. Boyalı yan bölgedir. Solda: doğru bölgeye dışarıdan değer. Sağda: doğru, bir nokta dışında bölgenin içindedir ve yakınında bölgenin içinde diskler vardır.
:::

İlk adım bir fonksiyon sınıfıdır: bir diskin merkezindeki değeri, sınır çemberi üzerindeki ortalamayı aşmayan çoklu alt harmonik fonksiyonlar. $f$ holomorf olmak üzere bütün $\log \lvert f \rvert$'leri içerirler. Ama kurulmaları çok daha kolaydır, çünkü maksimum alabilir ve yapıştırabiliriz. Bir bölgenin, sınırda $\infty$'a giden böyle bir fonksiyonu varsa bölge sözde dışbükeydir.

Dört koşulun aynı olduğu ortaya çıkar: biri sınıra uzaklık üzerine, biri fonksiyonlar üzerine, biri kompakt kümeler üzerine, biri de hareket eden diskler üzerine bir koşuldur. Pürüzsüz bir sınır için bir beşincisi vardır: Levi'nin koşulu. Bu, ikinci türevlerden oluşan bir matrisin, boyutu $n - 1$ olan bir karmaşık uzay üzerindeki işaretidir ve hesaplanabilir. Her holomorfluk bölgesi sözde dışbükeydir. Karşıtı Levi problemidir ve onu Bölüm 6 çözer.

Yol üzerinde bir sonuç daha vardır. Alt harmonik fonksiyonlar üzerine Hartogs lemması Bölüm 1'den kalan bir boşluğu kapatır: her değişkene göre holomorf olan bir fonksiyon holomorftur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun alt harmonik ya da çoklu alt harmonik olup olmadığına ortalama değer eşitsizliğiyle ya da ikinci türevlerle karar vermek;
- Hartogs lemmasını kullanmak ve her değişkene göre holomorf olan bir fonksiyonun neden holomorf olduğunu açıklamak;
- bir fonksiyonun ve bir sınırın Levi formunu hesaplamak ve ikisini de holomorf dönüşümler altında izlemek;
- bir kümenin sözde dışbükey olduğunu fonksiyonlarla, işlemlerle, disklerle ya da yerel bir testle ispatlamak ve sözde dışbükey olmadığını bir disk ailesiyle göstermek;
- sürekli bir çoklu alt harmonik tüketme fonksiyonunun yerine, Levi formu pozitif tanımlı olan pürüzsüz bir tüketme fonksiyonu koymak;
- pürüzsüz bir sınırın zayıf ve güçlü sözde dışbükey noktalarını bulmak;
- hangi tüp bölgelerin ve hangi Hartogs bölgelerinin sözde dışbükey olduğuna karar vermek.

## Ön koşullar

Bölüm 1'den şunları kullanırız:

- $\partial_j$ ve $\bar\partial_j$ türevleri ile @eq:hsev-chain zincir kuralı;
- @prop:hsev-osgood, @thm:hsev-taylor, @prop:hsev-estimates, @thm:hsev-equivalent ve @eq:hsev-geometric serisi;
- @thm:hsev-inverse, @def:hsev-biholomorphic ve, alıştırmalarda, @thm:hsev-identity.

Bölüm 2'den, girişte @thm:hart-extension ve @cor:hart-isolated sonuçlarını, bir alıştırmada @lem:hart-tori lemmasını kullanırız. Bölüm 3'ten şunları kullanırız:

- @def:dhol-domain, @def:dhol-hull ve @thm:dhol-cartan-thullen;
- @prop:dhol-operations önermesinin 1. maddesi ile @eq:dhol-figure ve @eq:dhol-triangle örnekleri;
- bir alıştırmada @thm:dhol-reinhardt.

N5 düzlemdeki harmonik fonksiyonları verir: @thm:harm-mean-value ve @thm:harm-dirichlet-disc. N6'dan @thm:mct-monotone, @thm:mct-fatou, @thm:mct-parameter-derivative, @eq:cvar-polar-plane, Tonelli ve Fubini teoremleri ile yumuşatıcıları, @def:lsp-mollifier, kullanırız. N3, @cor:baire-category sonucunu ve trigonometrik polinomları, @cor:sw-trigonometric, verir. N2'den @thm:inverse-function, @rem:inv-ck, @thm:taylor-second-order-rn ve @prop:ext-convex-hessian, N1'den ise dışbükey bir fonksiyonun üç kirişini, @lem:mvt-three-chords, kullanırız.

Önceki gibi $\Delta$ birim disktir ve $D(a, r)$ bir açık disktir. Merkezi $p$, yarıçapı $r$ olan açık yuvar $B(p, r)$'dir ve $B_n$, $\mathbb{C}^n$'deki birim yuvardır. $\langle w, z \rangle = \sum w_j \bar z_j$ yazarız ve $\lambda$ Lebesgue ölçüsüdür. $\mathbb{C}^2$'de değişkenler $(z, w)$'dir ve bir vektör $(s, t)$'dir. Programlar `examples/N15/levi/` içindedir.
