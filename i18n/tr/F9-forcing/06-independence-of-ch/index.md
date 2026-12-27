---
title: "Cohen: CH'nin bağımsızlığı"
source: content/F9-forcing/06-independence-of-ch/index.md
source_hash: "aa913bd8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kaç tane gerçek sayı vardır? Cantor bunların $\aleph_0$'dan çok olduğunu ispatladı ve cevabın bir sonraki kardinal, yani $\aleph_1$ olduğuna inanıyordu. Bu, süreklilik hipotezidir, kısaca CH. Bölüm 3'teki Gödel modeli $\mathbf{L}$, ZFC'nin onu çürütemeyeceğini gösterir. ZFC onu ispatlayabilir mi? 1963'te Paul Cohen ispatlayamayacağını gösterdi. Bu bölüm onun ispatını verir. Plan, bir modele $\aleph_2$ tane yeni gerçek sayı eklemektir. Bu neden tek başına yeterli değildir ve planı işler kılan nedir?

::: figure fig:cnch-opening {fig=f9-cnch-opening width=0.95}
$\omega_2$ satırı ve $\omega$ sütunu olan bir tablo. Bir koşul sonlu sayıda elemanı, burada dokuz tanesini, belirler. Jenerik filtre tabloyu doldurur ve her satır yeni bir gerçek sayı olur. İşaretli iki eleman, koşulun satırlardan ikisini birbirinden farklı kıldığını gösterir.
:::

@fig:cnch-opening eklediğimiz nesneyi gösterir. Bu, sıfırlardan ve birlerden oluşan bir tablodur ve planın hiçbir parçasını söylemek zor değildir. Zorluk “$\aleph_2$” sözcüğündedir. Daha büyük modelde, eski modelin $\aleph_2$'sini küçük yapan yeni bir fonksiyon bulunabilir. O zaman birçok yeni gerçek sayı hiçbir şey ispatlamaz.

Kısım 6.1 tabloyu doldurur ve tehlikenin adını koyar. Kısım 6.2 sonlu kümeler üzerine bir teoremi, Δ-sistemi lemmasını ispatlar. Bu lemma, kısmi sıralı kümenin bir özelliğini, sayılabilir zincir koşulunu verir. Kısım 6.3 böyle bir kısmi sıralı kümenin bütün kardinalleri olduğu gibi bıraktığını gösterir. Kısım 6.4 parçaları bir araya getirir: ZFC ne CH'yi ne de onun değillemesini ispatlar. Bu, cildin dönüm noktasıdır. Kısım 6.5 yeni modelin kontinuumunu kesin olarak hesaplar. Kısım 6.6 ters yönde gider ve sayılabilir koşullarla CH'yi zorlar. Kısım 6.7 bir yeni gerçek sayıyla elde edilen genişlemeyi ve bunun eski gerçek sayılara ne yaptığını inceler. Kısım 6.8 seçim aksiyomunun yanlış olduğu bir ZF modeli kurar. Kısım 6.9 sonlu parçaları bir programa denetletir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sayılabilir geçişken bir modele istenen sayıda gerçek sayı eklemek ve bunların birbirinden farklı ve yeni olduğunu ispatlamak;
- Δ-sistemleri bulmak ve sonlu kısmi fonksiyonlar için sayılabilir zincir koşulunu ispatlamak;
- sayılabilir zincir koşulunu sağlayan bir kısmi sıralı kümenin kardinalleri ve kofinaliteleri koruduğunu ispatlamak;
- CH'nin ZFC'den bağımsız olduğunu ispatlamak ve bunun tam olarak ne anlama geldiğini ve ne anlama gelmediğini söylemek;
- bir genişlemede $2^{\aleph_0}$ değerini güzel adları sayarak hesaplamak;
- hiçbir gerçek sayı eklemeden CH'yi zorlamak;
- bir gerçek sayının bir özelliğinin Cohen gerçek sayılarını dışlayıp dışlamadığına karar vermek ve eski gerçek sayıların sıfır ölçülü bir küme hâline geldiğini ispatlamak;
- bir kısmi sıralı kümenin otomorfizmalarını kullanarak seçim aksiyomunun geçerli olmadığı bir ZF modeli kurmak.

## Ön koşullar

Bölüm 4'ten $\operatorname{Fn}(I, J)$ ve $\operatorname{Fn}(I, J, \kappa)$ kısmi sıralı kümelerine (@def:fpos-fn), yoğun kümelere ve bir jenerik filtrenin fonksiyonuna (@prop:fpos-generic-function) ihtiyacınız var. Bölüm 5'ten adlara, zorlama teoremine (@thm:fnam-truth, @thm:fnam-definability), $M[G]$ içindeki aksiyomlara (@thm:fnam-zfc) ve modellerden tutarlılığa geçiş adımına (@thm:fnam-consistency) ihtiyacınız var. Kısım 6.5 ve Kısım 6.6 ayrıca Kısım 5.7'yi kullanır. Bölüm 3'ten yalnızca @thm:gchl-consistency sonucuna ihtiyacınız var. Kısım 6.7, Kısım 4.5'teki $2^\omega$ uzayını, Kısım 6.8 ise Kısım 4.8'deki otomorfizmaları kullanır. F3'ten kardinallere ve kofinaliteye ihtiyacınız var: birleşim sınırı (@thm:crd-union-bound), König teoremi (@thm:cof-konig) ve Hausdorff formülü (@thm:cof-hausdorff).
