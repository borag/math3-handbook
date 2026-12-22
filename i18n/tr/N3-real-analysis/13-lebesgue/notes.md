---
title: Notlar
source: content/N3-real-analysis/13-lebesgue/notes.md
source_hash: "c8a8f050"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bernhard Riemann integralini 1854'te, Göttingen'de ders verme hakkı için yazdığı trigonometrik seriler üzerine tezinde tanımladı. Tez ancak 1867'de, ölümünden sonra yayımlandı [@riemann1867]. Riemann, integrallenebilirlik için iki koşul verdi. İkincisi @prop:leb-bad-length içindeki koşuldur: her $\sigma > 0$ için salınımın $\sigma$'yı aştığı parçaların toplam uzunluğu, parçalar kısaldıkça küçülmelidir. Ayrıca, paydası çift olan her rasyonel noktada süreksiz olan ve bir testere dişi fonksiyonları serisinden kurulan integrallenebilir bir fonksiyon da verdi.

Riemann'ın koşulu, kümelerin büyüklüğünün incelenmesine yol açtı. Hermann Hankel 1870'te sonsuz sıklıkta salınan fonksiyonlar üzerine yazdı. Makale 1882'de Mathematische Annalen'de yeniden basıldı [@hankel1882]. Hankel, büyük salınım noktaları hiçbir yerde yoğun olmayan bir küme oluşturuyorsa fonksiyonun integrallenebilir olduğunu ileri sürdü. Henry Smith 1875'te bunun yanlış olduğunu gösterdi [@smith1875]. Bir aralığın parçalarını sonsuz sayıda aşamada çıkardı. Çıkarılan parçalar yeterince hızlı küçülüyordu. Sonuç, toplam uzunluğu küçük aralıklarla örtülemeyen, hiçbir yerde yoğun olmayan kapalı bir kümedir. Bunlar @sec:leb-consequences içindeki şişman Cantor kümeleridir ve Cantor'un kendi kümesinden sekiz yıl önce bulunmuştur. Vito Volterra o sırada Pisa'da öğrenciydi. 1881'de böyle bir kümeyi, türevi sınırlı olduğu hâlde Riemann integrallenebilir olmayan bir fonksiyon için kullandı [@volterra1881]. Bu, @rem:leb-volterra ve @exr:leb-volterra içindeki fonksiyondur.

Camille Jordan 1892'de, bir kümenin iç ve dış içeriğini sonlu sayıda aralık kullanarak tanımladı [@jordan1892]. Dış içeriği $0$ olan bir kümenin içeriği sıfırdır. Bir bölgenin içeriği ise onun N2 alanıdır. Émile Borel 1895'te sayılabilir çoklukta aralığa izin verdi [@borel1895]. Bir aralığın, toplam uzunluğu daha küçük olan sayılabilir çoklukta açık aralıkla örtülemeyeceğini ispatladı. Bu, @thm:leb-interval-not-null teoremidir.

Henri Lebesgue ölçüsünü ve integralini 1902 tarihli tezinde kurdu [@lebesgue1902]. Tez, @thm:leb-criterion içindeki ölçütü de içerir. 1904'te yayımlanan Collège de France derslerinde integrali, @fig:leb-slicing ile gösterildiği gibi görüntü kümesinin dilimlenmesiyle sundu [@lebesgue1904]. Bu dersler Volterra fonksiyonunun sorununu da ele alır: yeni integralle sınırlı bir türev her zaman integrallenebilirdir ve integrali fonksiyonu geri verir.

Ölçü kullanmayan @sec:leb-riesz-integral içindeki kurulum iki yönden gelir. Percy John Daniell 1918'de, basit fonksiyonlar uzayı üzerindeki bir temel integralden yola çıktı ve onu monoton limitlerle genişletti [@daniell1918]. Frigyes Riesz 1920'de, @thm:leb-monotone-lemmas içindeki iki lemmayla basamak fonksiyonlarından kurulan yapıyı verdi [@riesz1920]. Riesz ve Béla Szőkefalvi-Nagy bunu, fonksiyonel analiz kitaplarının integrasyon üzerine ilk bölümü yaptı [@riesznagy1955]. Thomas Hawkins, Riemann'dan Lebesgue'e integralin tarihini yazdı [@hawkins1970]. David Bressoud aynı tarihi bir ders olarak, her adımı zorunlu kılan problemlerle birlikte izler [@bressoud2008].

## Buradan nereye

N6, $\mathbb{R}^n$ üzerinde Lebesgue ölçüsünü ve genel bir ölçüye göre integrali kurar. @sec:leb-next içindeki yakınsaklık teoremlerini, katlı integraller için Fubini teoremini ve monoton bir fonksiyonun hemen her yerde türevi olduğunu söyleyen Lebesgue teoremini ispatlar. N7, $L^p$ uzaylarını inceler. Bu uzayların tamlığı @thm:leb-l1-complete teoremini genişletir. Olasılıkta P1, beklenen değerleri yoğunluklar ve dağılım fonksiyonlarıyla hesaplar. Beklenen değerlerin limitleri üzerindeki teoremler yakınsaklık teoremleridir. Fourier analizi ciltleri, bir Fourier serisinin katsayıları için $L^1$ ve $L^2$ uzaylarını kullanır.

## Başka kitaplar

[@apostol1974, Bölüm 7] Lebesgue ölçütünü, bu bölümdeki gibi salınımla ispatlar. [@apostol1974, Bölüm 10] ise Lebesgue integralini Riesz'in yoluyla basamak fonksiyonlarından ve üst fonksiyonlardan kurar. [@rudin1976, Bölüm 11] önce ölçüyü kurar, sonra iki integrali karşılaştırır ve ölçütü üst ve alt fonksiyonlarla ispatlar. [@riesznagy1955, Bölüm 2], @sec:leb-riesz-integral içindeki yöntemin kaynağıdır. Mathlib'de $\mathbb{R}$ üzerindeki uzunluk, `volume` ölçüsüdür ve `Real.volume_Icc` bir aralığın uzunluğunu verir. Sayılabilir bir küme, `Set.Countable.measure_zero` ile sıfır ölçülüdür. Hemen her yerde geçerli özellikler `MeasureTheory.ae` filtresini kullanır ve `MeasureTheory.ae_iff` ile ifade edilir. İntegral, `MeasureTheory.Integrable` koşulunu sağlayan fonksiyonlar için `MeasureTheory.integral` ile verilir. `intervalIntegral` ise bir aralık üzerindeki integraldir. Yakınsaklık teoremleri `MeasureTheory.integral_tendsto_of_tendsto_of_monotone` ve `MeasureTheory.tendsto_integral_of_dominated_convergence` ile verilir. $L^1$ uzayı `MeasureTheory.Lp` ile gösterilir ve `MeasureTheory.Lp.instCompleteSpace` ile tamdır. Mathlib'de N1 biçiminde bir Riemann integrali yoktur, bu yüzden @thm:leb-criterion teoreminin bir karşılığı da yoktur. `MeasureTheory.IntegrableOn.hasBoxIntegral` içeren kutu integrali, @thm:leb-riemann-agree teoremine en yakın biçimdir [@mathlib2026].
