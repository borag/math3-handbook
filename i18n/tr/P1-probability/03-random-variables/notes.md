---
title: Notlar
source: content/P1-probability/03-random-variables/notes.md
source_hash: "61bda675"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Uzun süre rastgele değişken, değeri şansa bağlı olan bir nicelikti ve dağılımıyla betimleniyordu: değerler ile olasılıklardan oluşan bir tablo ya da bir yoğunluk eğrisi. Bu niceliğin hangi küme üzerinde bir fonksiyon olduğunu kimse sormuyordu. Andrey Kolmogorov 1933'te onu örnek uzay üzerinde bir fonksiyon yaptı ve her $\{X < x\}$ kümesinin bir olay olmasını koşul olarak koydu [@kolmogorov1933]. Bu tek koşulla, tablolar ve yoğunluklarla yapılan önceki bütün uygulama ölçü teorisinin bir parçası oldu. Kolmogorov dağılım fonksiyonunu kesin eşitsizlikle yazdı, $F(x) = \mathbb{P}(X < x)$, böylece onun $F$ fonksiyonu soldan süreklidir; @pit:rv-less-or-equal buradan gelir.

@fig:rv-cantor içindeki fonksiyon, nokta kümelerinin incelenmesinden gelir. Georg Cantor 1884'te orta üçte birler kümesini, hiçbir aralıkta yoğun olmayan mükemmel bir küme örneği olarak ve kaldırılan her aralıkta sabit olan sürekli bir fonksiyonla birlikte betimledi [@cantor1884]. Henri Lebesgue, sürekli ve artan bir fonksiyonun, kendi türevinin integrali olmak zorunda olmadığını göstermek için bu tür fonksiyonları 1904 tarihli integral derslerinde kullandı [@lebesgue1904]. Bu bölümün diliyle, sürekli bir dağılım fonksiyonunun yoğunluğu olmak zorunda değildir.

William Feller'in birinci cildi, 1968 tarihli üçüncü basımında, kasıtlı olarak kesikli örnek uzaylarla kalır [@feller1968]. Hiçbir integral görünmeden önce olasılık kütle fonksiyonlarının ve toplamların ne kadar ileri gidebildiğini gösterir ve @sec:rv-discrete kısmının büyük bölümü onun üslubunu izler. Patrick Billingsley 1995'te, teklik teoremi ve genel değişken değiştirme ile birlikte, ölçü teorik anlatımın tamamını verir [@billingsley1995].

## Buradan nereye

Bölüm 4 beklenen değeri tanımlar: önce bir olasılık kütle fonksiyonu üzerinden toplam olarak, sonra bir yoğunluğa göre integral olarak. Bölüm 5 ve 6, @ex:rv-pmf-examples ve @ex:rv-density-examples örneklerindeki adlandırılmış dağılımları tek tek inceler. Bölüm 7, birkaç rastgele değişkeni tek bir olasılık uzayına koyar ve ortak dağılımlarını ve bağımsızlıklarını inceler. Bölüm 13, @thm:quantile-transform teoremindeki kantil dönüşümünü ilk simülasyon yöntemi olarak kullanır ve bir örnekleyiciyi test etmek için @sec:rv-quantiles kısmındaki $D_n$ uzaklığını kullanır. N6'da @thm:rv-uniqueness kendi ispatını bulur ve yoğunluk, bir ölçünün başka bir ölçüye göre türevi olur.

## Başka kitaplar

Charles Grinstead ve Laurie Snell (1997), kesikli ve sürekli dağılımları ayrı bölümlerde ve çok sayıda programla ele alır [@grinstead1997, Bölüm 1 ve 2]. Joseph Blitzstein ve Jessica Hwang (2019), rastgele değişkenleri ve dağılımlarını çok sayıda hikâye ve resimle anlatır [@blitzstein2019, Bölüm 3 ve 5]. Geoffrey Grimmett ve David Stirzaker (2020), ölçü teorik tanımları bu bölümün düzeyinde verir [@grimmett2020, Bölüm 2].

## Lean

Mathlib'de bir rastgele değişken, `Measurable X` özelliğine sahip bir `X : Ω → ℝ` fonksiyonudur; bu, @def:random-variable ile aynıdır. Dağılımı, `MeasureTheory.Measure.map X P` görüntü ölçüsüdür ve `MeasureTheory.Measure.map_apply` onu ölçülebilir bir küme üzerinde hesaplar; bu, @def:distribution ile aynıdır. `ProbabilityTheory.HasLaw X μ P` ifadesi $X$ değişkeninin $\mu$ dağılımına sahip olduğunu söyler; bu, bu bölümdeki $X \sim \mu$ gösterimidir.

Bir `μ : Measure ℝ` olasılığının dağılım fonksiyonu `ProbabilityTheory.cdf μ` ile verilir. Mathlib onu bir `StieltjesFunction` olarak, yani sağdan sürekli, azalmayan bir fonksiyon olarak kurar. @thm:cdf-properties teoreminin diğer maddeleri `ProbabilityTheory.cdf_nonneg`, `ProbabilityTheory.cdf_le_one`, `ProbabilityTheory.tendsto_cdf_atBot` ve `ProbabilityTheory.tendsto_cdf_atTop` ile verilir. `MeasureTheory.Measure.cdf_eq_iff` teoremi @thm:cdf-determines-distribution teoremidir ve ispatı, @thm:rv-uniqueness teoreminin bir biçimi olan `MeasureTheory.Measure.ext_of_Iic` üzerine kuruludur. @exr:rv-lean-cdf-limits alıştırması limitleri kullanır. Yoğunluklar `MeasureTheory.HasPDF` ve `MeasureTheory.pdf` ile verilir; bunlar değerler üzerindeki genel bir ölçü için tanımlanır ve bu yüzden @def:density tanımından daha geneldir.
