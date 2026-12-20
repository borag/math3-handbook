---
title: Notlar
source: content/P1-probability/04-expectation/notes.md
source_hash: "2f0e0971"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Beklenen değer, olasılıktan daha eskidir. Christiaan Huygens 1657'de bir oyunun adil fiyatını, ödemelerinin ağırlıklı ortalaması olarak hesapladı. Kitabının Latince çevirisi bu fiyata beklenen değer adını verdi [@huygens1657]. Bir yüzyıl boyunca olasılık problemleri adil fiyatlarla ilgili problemlerdi ve beklenen değer, bir olayın olasılığından önce geliyordu.

St Petersburg oyunu bu bakış açısının sınırlarını gösterdi. Daniel Bernoulli bu oyun hakkında 1738'de St Petersburg akademisinin yayınlarında yazdı ve parayı logaritmasıyla değerlendirmeyi önerdi [@bernoulli1738]. Fayda fikri olan bu yaklaşım bugün de iktisadın temelidir. William Feller 1945'te @exr:exp-st-petersburg alıştırmasının cevabını verdi. Bu cevap, olağandışı $n \log_2 n$ normalleştirmesiyle yazılmış bir büyük sayılar yasasıdır [@feller1945].

@thm:chebyshev-inequality ile verilen eşitsizlik ilk kez Irénée-Jules Bienaymé'nin 1853 tarihli bir makalesinde görünür [@bienayme1853]. Pafnuty Chebyshev onu 1867'de yeniden buldu ve bağımsız değişkenler için bir büyük sayılar yasasını ispatlamakta kullandı [@chebyshev1867]. @thm:markov-inequality ile verilen daha basit eşitsizlik, bu tür sınırlar ve kullanımları üzerinde uzun yıllar çalışan öğrencisi Andrei Markov'un adını taşır [@markov1906]. Johan Jensen 1906'da dışbükey fonksiyonlar için eşitsizliği sonlu ortalamalar durumunda ispatladı [@jensen1906].

@sec:exp-general kısmındaki genel tanım, Henri Lebesgue'in 1902'de kurduğu integralden gelir [@lebesgue1902]. Andrey Kolmogorov 1933'te beklenen değeri bu integral olarak tanımladı ve bununla ortalamalar hakkındaki her teorem, integral teorisinin bir teoremi oldu [@kolmogorov1933].

## Buradan nereye

Bölüm 5 ve 6 klasik dağılımların ortalamalarını ve varyanslarını hesaplar. Bunu çoğunlukla gösterge değişkenleri, kuyruk formülü ve @thm:lotus ile yapar. Bölüm 7 kovaryansı ekler ve bağımsız değişkenlerin çarpımının beklenen değerinin, beklenen değerlerin çarpımı olduğunu ispatlar. Böylece bu değişkenlerin varyansları toplanır. Bölüm 8 koşullu beklenen değeri tanımlar. Bölüm 9 bütün momentleri üreten fonksiyonlarında toplar. Bölüm 10 Chebyshev eşitsizliğini çok sayıda denemenin ortalamasına uygular ve zayıf büyük sayılar yasasını ispatlar. Bölüm 11, standart sapmanın bir ortalamanın sapmalarının ölçeğini belirlediğini gösterir. N6 analiz dersi Lebesgue integralini kurar ve @thm:exp-general-agrees teoreminin 1. maddesini, genel doğrusallığı ve genel kuyruk formülünü ispatlar.

## Başka kitaplar

William Feller (1968), St Petersburg oyununu ve kesikli değişkenlerin beklenen değerini derinlemesine tartışır [@feller1968]. Joseph Blitzstein ve Jessica Hwang (2019), @ex:exp-hats örneğindeki gibi gösterge değişkenleriyle doğrusallığa dair çok örnek verir [@blitzstein2019]. Charles Grinstead ve Laurie Snell (1997), ortalamaları ve varyansları simülasyonlarla ele alır [@grinstead1997]. Geoffrey Grimmett ve David Stirzaker (2020), burada olduğu gibi genel tanımı yaklaşımla verir [@grimmett2020]. Patrick Billingsley (1995), N6 için yalnızca ifade ettiğimiz teoremleri ispatlar [@billingsley1995].

## Lean

Mathlib'de beklenen değer, Bochner integralidir: `∫ ω, X ω ∂P`. Bu, `open ProbabilityTheory` altında `P[X]` diye yazılır ve `MeasureTheory.Integrable X P`, $X$'in integrallenebilir olduğunu söyler. Doğrusallık `MeasureTheory.integral_add` ve `MeasureTheory.integral_smul` ile verilir, monotonluk ise `MeasureTheory.integral_mono` ile verilir. Markov eşitsizliği `MeasureTheory.mul_meas_ge_le_integral_of_nonneg`, Chebyshev eşitsizliği `ProbabilityTheory.meas_ge_le_variance_div_sq` ile verilir ve @exr:exp-lean-chebyshev alıştırmasında kullanılır. Varyans `ProbabilityTheory.variance` ile verilir ve `ProbabilityTheory.variance_eq_sub`, @prop:variance-formula önermesidir. Bir fark önemlidir. İntegrallenebilir olmayan bir fonksiyonun Bochner integrali, kural olarak 0'dır. Bu yüzden `P[X]` hakkında bir Lean ifadesi, kitabın “$X$'in bir beklenen değeri varsa” dediği yerde `Integrable X P` koşulunu ister.
