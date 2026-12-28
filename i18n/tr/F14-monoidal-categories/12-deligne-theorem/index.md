---
title: Karakteristik sıfırda tensör kategorileri üzerine Deligne teoremi
source: content/F14-monoidal-categories/12-deligne-theorem/index.md
source_hash: "123bf6bb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 11 bir kategoriyle ve vektör uzaylarına giden bir funktörle başlar ve bir grup bulur. Kimse bize funktörü vermezse ne söyleyebiliriz? Kategori üzerinde, onun bir gruptan gelip gelmediğini söyleyen bir test var mıdır?

::: figure fig:dlgn-cycles {fig=f14-dlgn-cycles width=0.95}
Bir $X$ nesnesinin dört kopyasının iki permütasyonu. İpleri kapattığımızda birincisi iki kapalı ilmek, ikincisi üç kapalı ilmek verir. Her ilmeğin değeri $t = \dim X$'tir. Demek ki izler $t^2$ ve $t^3$'tür.
:::

Testi simetrik gruplar verir. Simetrik bir kategoride $S_n$, $X^{\otimes n}$ üzerinde etki eder ve karakterleri bu kuvveti parçalara ayırır. Her parçanın boyutu, $t = \dim X$'in bir polinomudur. Bu formülü bir tek sayımla ispatlarız: @fig:dlgn-cycles içindeki ilmekler permütasyonun devirleridir.

Sonra $X^{\otimes n}$ kuvvetlerinin ne kadar hızlı büyüdüğünü sorarız. Deligne teoremi, süper vektör uzaylarına izin verirsek karakteristik 0'da yavaş büyümenin tek koşul olduğunu söyler. Yolun yalnızca bu cildi ve A8'i gerektiren parçalarını ispatlar, gerisini kaynağıyla ifade ederiz.

Testi geçemeyen kategoriler vardır. Bunlardan birinde bir nesne, $\frac{1}{2}$ noktalı bir permütasyon temsili gibi davranır. Onu resimlerden kurarız. Karakteristik $p$'de test yetmez ve $X^2 = 1 + X$ denklemi olan yeni bir kategori bunun nedenini gösterir. Bildiğimiz kadarıyla karakteristik $p$ için genel soru 2026'nın sonunda açıktır. Son kısım neyin bilindiğini söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir tensör kuvvetinin bir permütasyonunun izini ve her Schur funktörünün boyutunu hesaplamak;
- hiçbir Schur funktörü bir nesneyi sıfırlamıyorsa hızlı büyümenin bundan çıktığını göstermek;
- Deligne teoremini varsayımlarıyla ifade etmek ve bir süper grubun ne olduğunu söylemek;
- bölüntü diyagramlarını bileştirmek ve onları $S_n$'nin temsilleriyle karşılaştırmak;
- bir kategorinin ihmal edilebilir morfizmalarını bulmak ve onlara göre bölümün yarı basit olduğunu ispatlamak.

## Ön koşullar

Bu ciltten, $S_n$'nin tensör kuvvetleri üzerindeki etkisine (@cor:brcr-symmetric-coherence), küresel kategorilerdeki izlere (@def:rgpv-spherical, @prop:rgpv-trace-rules), Karoubi zarfına (@prop:cody-linear) ve Bölüm 11'in ana teoremine (@thm:tnag-deligne-milne) ihtiyacınız var. A8'den Specht modüllerine, dallanma kuralına ve kanca uzunluğu formülüne (@thm:ytab-irreducible, @thm:ytab-branching, @thm:ytab-hook-length) ihtiyacınız var.
