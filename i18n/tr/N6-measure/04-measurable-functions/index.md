---
title: "Ölçülebilir fonksiyonlar"
source: content/N6-measure/04-measurable-functions/index.md
source_hash: "f77974e9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'de Lebesgue'in fikri, bir fonksiyonun tanım kümesini değil görüntü kümesini kesmekti. $f \ge 0$ fonksiyonunun yüksekliklerini $2^{-n}$ yüksekliğinde dilimlere kesin ve $f$'nin her değerini kendi diliminin tabanına yuvarlayın. Sonuç, @fig:mfn-opening içindeki gibi $f$'nin grafiğinin altında kalan bir $\varphi_n$ basamaklı fonksiyonudur. Bu fonksiyon her değerini $\{a \le f < b\}$ biçimindeki bir küme üzerinde alır. Basamaklı fonksiyona bir alan vermek için bu kümeleri ölçmemiz gerekir. $\{f > t\}$ kümeleri ölçülebilen bir fonksiyon ölçülebilir bir fonksiyondur ve bu bölüm bu fonksiyonlar hakkındadır.

::: figure fig:mfn-opening {fig=n6-mfn-opening width=0.95}
$[0, 3]$ üzerinde $f(x) = 1 + \sin(3x)/2 + x/4$ fonksiyonu ve soldan sağa, grafiğinin altındaki $\varphi_1$, $\varphi_2$ ve $\varphi_3$ basamaklı fonksiyonları. $\varphi_n$ basamaklı fonksiyonu, $f$'nin her değerini $2^{-n}$'nin bir katına yuvarlar. $\varphi_n$'nin her basamağı, birkaç aralığın birleşimi olabilen bir $\{k 2^{-n} \le f < (k + 1) 2^{-n}\}$ kümesinin üzerinde durur.
:::

Ölçülebilir bir dönüşüm, ölçülebilir kümelerin ters görüntülerini ölçülebilir kümeler yapar. Gerçek fonksiyonlar için $\{f > t\}$ kümelerini test etmek yeterlidir (@sec:mfn-measurable). Ölçülebilir fonksiyonların toplamları, çarpımları ve noktasal limitleri ölçülebilirdir. Bu yüzden limit alarak bu sınıfın dışına hiç çıkmayız (@sec:mfn-operations). Ölçülebilir her $f \ge 0$, resimdeki basamaklı fonksiyonların oluşturduğu artan bir basit fonksiyon dizisinin limitidir (@sec:mfn-simple). Sıfır ölçülü bir küme üzerindeki değişiklikler önem taşımaz ve tam ölçüler bunu kolaylaştırır (@sec:mfn-ae). Sonra iki teorem, ölçülebilir fonksiyonların en iyi fonksiyonlara neredeyse eşit derecede iyi olduğunu söyler. Noktasal yakınsaklık neredeyse düzgündür (@sec:mfn-egorov) ve ölçülebilir bir fonksiyon neredeyse süreklidir (@sec:mfn-lusin). Son olarak ölçülebilir bir dönüşüm bir ölçüyü yeni bir ölçüye taşır; buna görüntü ölçüsü denir (@sec:mfn-image). Olasılıkta bu, bir rastgele değişkenin dağılımıdır (@sec:mfn-link-p1).

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun ölçülebilir olup olmadığını $\{f > t\}$ kümeleriyle test etmek ve sürekli ile monoton fonksiyonların Borel ölçülebilir olduğunu göstermek;
- ölçülebilir fonksiyonların toplamlarının, çarpımlarının, supremumlarının ve noktasal limitlerinin ölçülebilir olduğunu ispatlamak;
- bir basit fonksiyonu standart biçimde yazmak ve ölçülebilir bir $f \ge 0$ fonksiyonunun artan basamaklı fonksiyonlarını kurmak;
- ölçü tam olduğunda sıfır ölçülü bir küme üzerindeki değişikliğin fonksiyonu neden ölçülebilir bıraktığını söylemek;
- Egorov ve Lusin teoremlerini ifade edip ispatlamak ve varsayımlarının sağlanmadığı örnekler vermek;
- bir ölçünün bir dönüşüm altındaki görüntüsünü ve $t \mapsto \mu\{|f| > t\}$ dağılım fonksiyonunu hesaplamak.

## Ön koşullar

Bölüm 2'den σ-cebirlere (@def:salg-sigma-algebra), üretilen σ-cebirlere (@def:salg-generated), Borel kümelerine ve onların üreteçlerine (@def:salg-borel, @prop:salg-borel-generators), ölçülere ve ölçülerin sürekliliğine (@def:salg-measure, @thm:salg-continuity), sıfır ölçülü kümelere ve tam ölçülere (@def:salg-null-set, @def:salg-complete) ihtiyacınız var. Bölüm 3'ten Lebesgue ölçüsüne (@def:omeas-lebesgue-measure) ve onun düzenliliğine (@thm:omeas-regularity, @cor:omeas-borel-modulo-null) ihtiyacınız var. N1'den düzgün yakınsaklığa (@def:uniform-convergence) ve bir dizinin üst limitine (@def:limsup) ihtiyacınız var. G1'den Tietze genişleme teoremine (@thm:ury-tietze-unbounded) ihtiyacınız var.
