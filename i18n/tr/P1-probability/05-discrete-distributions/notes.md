---
title: Notlar
source: content/P1-probability/05-discrete-distributions/notes.md
source_hash: "5d639e87"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Binom dağılımı, olasılık teorisi kadar eskidir. Jacob Bernoulli bu konu üzerinde yirmi yıl çalıştı ve “Ars conjectandi” adlı kitabı, ölümünden sekiz yıl sonra, 1713'te yayımlandı [@bernoulli1713]. Kitap, başarı olasılığı herhangi bir değer olan denemeler için binom olasılıklarını hesaplar. Ayrıca ilk büyük sayılar yasasını ispatlar: $n$ denemedeki başarı oranı, olasılığı 1'e giden bir olasılıkla $p$'ye yakındır. Bölüm 10 bu yasayı Chebyshev eşitsizliğiyle yeniden ispatlar.

Siméon Denis Poisson, @thm:poisson-limit teoremindeki limiti 1837'de, mahkeme kararlarının olasılığı üzerine yazdığı bir kitapta buldu [@poisson1837]. Ona göre bu, binom toplamları hakkında küçük bir not idi. Kullanımı altmış yıl sonra geldi. 1898'de Ladislaus von Bortkiewicz, çocuk intiharları ve at tekmesiyle ölümler gibi seyrek olayların sayımlarını topladı ve Poisson dağılımının bunlara uyduğunu gösterdi [@bortkiewicz1898]. Buna küçük sayılar yasası adını verdi. At tekmesi tablosu bu dağılımın standart örneği oldu ve @sec:dl-rare-events onun uydurmasını yineler.

1960'ta Lucien Le Cam, Poisson yaklaşımının hatası için her $n$ için geçerli olan bir sınır verdi [@lecam1960]. Bu sınır, başarı olasılıkları farklı olan denemeleri de kapsar. Böylece “seyrek olaylar yasası”, yalnızca bir limit olmaktan çıkıp açık bir hata payı olan bir teorem oldu.

## Buradan nereye

Bölüm 6 bu dağılımların sürekli karşılıklarını verir: üstel dağılım geometrik dağılımın limitidir ve gama dağılımı negatif binom dağılımı için aynı rolü oynar. Bölüm 7, bağımsız değişkenlerin varyanslarının toplandığını ispatlar ve böylece negatif binom dağılımının varyansını tamamlar. Ayrıca bağımsız Poisson değişkenlerinin toplamının Poisson olduğunu ispatlar. Bölüm 9, @sec:dl-table kısmındaki tabloda yer alan her dağılımın üreten fonksiyonunu verir. Bölüm 11, merkezlenip ölçeklenen binom dağılımının normal dağılıma yaklaştığını gösterir. Bir istatistik dersi, @sec:dl-rare-events kısmındaki karşılaştırmayı bir uyum testine dönüştürür.

## Başka kitaplar

William Feller (1968) altı dağılımın hepsini, kibrit kutusu problemi ve bekleme sürelerine ilişkin birçok başka örnekle ele alır [@feller1968]. Joseph Blitzstein ve Jessica Hwang (2019), @sec:dl-table kısmındaki gibi dağılımları hikâyelerle ilişkilendirir [@blitzstein2019]. Charles Grinstead ve Laurie Snell (1997) binom ve Poisson dağılımlarının simülasyonunu yapar [@grinstead1997]. Geoffrey Grimmett ve David Stirzaker (2020) Poisson limitini ve Poisson sürecinin özelliklerini ispatlar [@grimmett2020].

## Lean

Mathlib, dağılımları $\mathbb{N}$ üzerinde ölçüler olarak tanımlar. Binom dağılımı `ProbabilityTheory.binomial n p` ile verilir; bu, $n$ bağımsız denemenin başarı sayısı altındaki görüntüsüdür. `Fin (n + 1)` üzerinde bir olasılık kütle fonksiyonu olan `PMF.binomial` da vardır. Geometrik dağılım `ProbabilityTheory.geometricMeasure p`, ilk başarıdan önceki başarısızlıkları sayar; bu yüzden değerleri 0'dan başlar, @pit:dl-geometric-conventions bu konuda uyarır. Poisson dağılımı `ProbabilityTheory.poissonMeasure r` ile verilir. Poisson limiti, @exr:dl-lean-poisson-limit alıştırmasında kullanılan `ProbabilityTheory.tendsto_choose_mul_pow_of_tendsto_mul_atTop` teoremidir. İfadesi gerçek sayıların bir limitidir; $n - k$ üssü doğal sayılardadır ve $n < k$ olduğunda 0 olur.
