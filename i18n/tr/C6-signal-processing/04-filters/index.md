---
title: "Filtreler"
source: content/C6-signal-processing/04-filters/index.md
source_hash: "ff21d76d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir telefon görüşmesi bir elektrik kablosunun yanında kaydediliyor. Ses 300 ile 3400 Hz arasındadır. Kablo, 50 Hz'lik bir uğultu ve bunun ikinci harmoniğini, 100 Hz'i ekler. Sesi olduğu gibi tutmak ve uğultuyu gidermek istiyorsunuz. Komşuların farkı, $y[n] = x[n] - x[n-1]$, 50 Hz'lik tonu yirmi beşte birine zayıflatır. Ama 3400 Hz'deki tonları da 300 Hz'dekilerin 8 katından daha güçlü yapar.

Daha iyi bir filtre 300 Hz ve üstündeki her tonu tam gücünde tutar ve 100 Hz'e kadar olan her tonu yüzde birine zayıflatır. Bunun kaç filtre katsayısına ihtiyacı vardır? Bir filtre alçak tonları tümüyle giderebilir mi?

Filtre yalnızca şimdiyi ve geçmişi kullanıyorsa ikinci sorunun cevabı hayırdır. Bu yüzden hangi hataları kabul ettiğimizi söylememiz gerekir (@fig:fltr-specification). Bölüm, bu hataların içinde kalan kısa bir filtre bulmanın üç yolunu verir: bir pencere, en küçük kareler ve en büyük hatanın en küçüğü.

::: figure fig:fltr-specification {fig=c6-fltr-specification width=1}
(a) 11 katsayılı bir alçak geçiren filtrenin kazancı. Boyalı iki bölgede kalır: geçirme bandında $1$'e uzaklığı en çok $\delta_p$, durdurma bandında değeri en çok $\delta_s$'dir. (b) 11 katsayılı başka bir filtrenin kazancı. @exr:fltr-read alıştırmasında bunun bantlarını ve hatalarını okursunuz.
:::

Son iki kısımda sinyalin de gürültünün de kendisi rastgeledir. Kaydı sinyale olabildiğince yaklaştıran filtreyi hesaplarız. Sonra bir filtre, bu katsayıları her seferinde tek bir örnek kullanarak kendi başına bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir filtre için belirtim yazmak ve nedensel, kararlı bir filtrenin neden bir bant üzerinde $0$ olamayacağını söylemek;
- doğrusal fazlı filtrelerin dört tipini ve her birinin taşımak zorunda olduğu sıfırları tanımak;
- bir alçak geçiren filtreyi üç yolla tasarlamak ve uzunlukları karşılaştırmak;
- bir filtrenin en iyisi olduğunu, hatasının dönüşümlü işaretlerinden ispatlamak;
- gürültüye karşı en iyi filtreyi kovaryanslardan ya da spektrumlardan hesaplamak;
- öğrenen bir filtreyi çalıştırmak ve adımını seçmek.

## Ön koşullar

Bölüm 1'den frekans yanıtı, grup gecikmesi, kararlılık ve beyaz gürültü (@def:ltis-frequency-response, @def:ltis-group-delay, @thm:ltis-stability, @def:ltis-white-noise) gerekir. Pencereler ve Toeplitz matrisleri (@def:fftp-window, @def:fftp-toeplitz) Bölüm 3'ten gelir. Kısım 4.2, holomorf fonksiyonlar için özdeşlik teoremini (@thm:cif-identity) ve Gibbs olayını (@thm:fejr-gibbs) kullanır. Kısım 4.6, C1'in eşit salınım teoremini (@thm:bap-equioscillation) genişletir. Kısım 4.7 kovaryansları (@def:covariance) ve Wiener lemmasını (@thm:gelf-wiener), Kısım 4.8 stokastik gradyan inişini (@def:sgd-method) kullanır.
