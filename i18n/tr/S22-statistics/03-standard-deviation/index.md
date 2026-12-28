---
title: "Standart sapma"
source: content/S22-statistics/03-standard-deviation/index.md
source_hash: "d3ee3db7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ziyaretçi Old Faithful'a bir püskürmeden hemen sonra varıyor. Bölüm 2'de, Ağustos 1985'te bir sonraki püskürmeye kadar geçen sürenin ortalamasının 72.3 dakika olduğunu bulmuştuk [@azzalini1990]. Ama hiçbir ziyaretçi tam olarak ortalama kadar beklemez. Bu yüzden ziyaretçi şunu da sorar: 72 dakikadan ne kadar az ya da çok beklenebilir? Cevap için bekleme sürelerinin ortalama çevresindeki yayılımını gösteren bir sayı gerekir.

::: figure fig:sdv-opening {fig=s22-sdv-opening width=1}
Old Faithful'ın Ağustos 1985'teki 299 püskürmesinden önceki bekleme süreleri, yoğunluk ölçeğinde [@azzalini1990]. Kesikli çizgiler ortalamayı ve ortalamanın iki yanındaki bir standart sapmayı gösteriyor.
:::

Bu bölüm o sayıyı, yani standart sapmayı (SS) oluşturuyor. Bekleme süreleri için bu sayı 13.9 dakikadır, bu yüzden cevap “72 dakika, 14 dakika kadar az ya da fazla” olur. @fig:sdv-opening içindeki resimde, 58.4 ile 86.2 dakika arasındaki bekleme süreleri ortalamadan en çok bir SS uzaktadır. Bunlar 299 bekleme süresinin 178'idir, yani %59.5'idir. Bir listedeki değerlerin çoğunun neden her zaman ortalamadan birkaç SS uzaklık içinde kaldığını ve hesap makinelerinde neden SS için iki tuş bulunduğunu göreceğiz.

::: note {for=teachers}
Bir listenin SS'si, Freedman, Pisani ve Purves'ün kitabındaki gibi, $n$ böleniyle hesaplanır. $n - 1$ bölenli örneklem standart sapması $s$ yalnızca son kısımda, nedeniyle birlikte gelir. Hesap makinelerinde iki tuş da bulunan öğrenciler bunları 1, 2, 3 listesiyle denemelidir. Her ifadenin, yalnızca S20'deki $\Sigma$ kurallarını kullanan kısa bir ispatı vardır. Resimler Bölüm 2'deki gerçek verileri kullanır, bu yüzden sayılar tanıdıktır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir sayı listesinin karesel ortalamasını ve bir listenin standart sapmasını, sapmalarının karesel ortalaması olarak hesaplamak;
2. SS'yi kestirme formülle hesaplamak ve birimler değişince SS'nin nasıl değiştiğini söylemek;
3. ortalamanın ortalama kare sapmayı en küçük yaptığını ispatlamak;
4. bir listenin ortalamadan uzak kalan yüzdesini sınırlamak için Chebyshev eşitsizliğini kullanmak;
5. bir listenin $\sigma$ SS'si ile $s$ örneklem SS'sini birbirinden ayırmak ve doğru hesap makinesi tuşunu seçmek.

## Başlamadan önce

Bölüm 2'den $\bar{x}$ [[list-mean|liste ortalaması]] (@def:dst-mean), [[deviation-from-mean|sapmalar]] ve toplamlarının 0 olduğu bilgisi (@prop:dst-deviations) ile $a + b x$ ortalaması için kural (@prop:dst-linear) gerekir. S20'den [[sigma-notation|toplam sembolü]] ve kuralları (@prop:sig-constant, @prop:sig-factor, @prop:sig-add) gerekir. Karekökleri de bilmeniz gerekir.
