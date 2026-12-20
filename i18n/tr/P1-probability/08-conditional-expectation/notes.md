---
title: Notlar
source: content/P1-probability/08-conditional-expectation/notes.md
source_hash: "49f75dea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bir niceliğin, başka bir niceliğin her değeri için ortalaması verilerden doğdu. 1886'da Francis Galton, 928 yetişkin çocuğun boylarını anne babalarının boylarıyla karşılaştırdı [@galton1886]. Bulduğu etkiye sıradanlığa doğru regresyon dedi. $x \mapsto \mathbb{E}[Y \mid X = x]$ fonksiyonu için kullanılan regresyon sözcüğü onun makalesinden gelir.

Olasılığı 0 olan bir olaya koşullamak uzun süre soruna yol açtı. Émile Borel, 1909 tarihli ders kitabında küre üzerindeki nokta konusunu tartıştı [@borel1909elements]. Andrey Kolmogorov, 1933'te @sec:ce-general kısmındaki genel tanımı Radon ve Nikodym teoremiyle birlikte verdi [@kolmogorov1933]. Küreyi, koşullu dağılımın yalnızca olaya değil, gözlediğimiz değişkene de ihtiyaç duyduğunu göstermek için kullandı. Joseph Doob, bir σ-cebire göre koşullu beklenen değeri 1953 tarihli stokastik süreçler kitabının ana aracı yaptı ve onunla martingal teorisini kurdu [@doob1953].

Abraham Wald, 1944'te rastgele bir anda duran bir toplam için @thm:wald-identity içindeki özdeşliği ispatladı [@wald1944]. Buna ardışık analiz için ihtiyaç duydu. Ardışık analizde bir test gözlemleri tek tek alır ve kanıt yeterince güçlü olunca durur.

## Buradan nereye

Bölüm 9, terim sayısına koşullayarak rastgele bir toplamın üreten fonksiyonunu bulur. Bölüm 12, Markov zincirlerini kurar ve robot örneğindeki gibi birinci adım analizi onların ulaşma olasılıklarını ve ortalama ulaşma sürelerini verir. İstatistikte en iyi kestirici, en küçük kareler regresyonunu verir ve madenî para örneğindeki sonsal ortalama bir Bayes kestirimidir. N6 analiz dersi, @thm:conditional-expectation-exists teoremini Radon ve Nikodym teoremiyle ispatlar. P3, bir σ-cebire göre koşullu beklenen değeri, martingalleri ve isteğe bağlı durdurma teoremini inceler. Bu teorem @exr:ce-wald-proof alıştırmasını kapsar.

## Başka kitaplar

Joseph Blitzstein ve Jessica Hwang (2019), koşullamaya ve kule kuralına dair birçok örnek verir. Kule kuralına Adam yasası, @thm:total-variance teoremine Eve yasası adını verirler [@blitzstein2019]. Geoffrey Grimmett ve David Stirzaker (2020) konuyu Kısım 3.7 ve 4.6'da işler [@grimmett2020]. William Feller (1968), oyunlar ve bekleme süreleri hakkındaki birçok problemde koşullamayı ve birinci adım analizini kullanır [@feller1968]. Charles Grinstead ve Laurie Snell (1997), koşullu dağılımların simülasyonlarını verir [@grinstead1997]. Patrick Billingsley (1995), koşullu beklenen değerin varlığını ispatlar ve Borel ile Kolmogorov paradoksunu Kısım 33'te tartışır [@billingsley1995].

## Lean

Mathlib'de bir `m` σ-cebirine göre koşullu beklenen değer `MeasureTheory.condExp` ile gösterilir ve `P[Y | m]` biçiminde yazılır. Bu, `m` için ölçülebilir olan ve @thm:conditional-expectation-exists teoremindeki gibi bir sıfır kümesi farkıyla tanımlı bir fonksiyondur. Bir `X` rastgele değişkeninin σ-cebiri `MeasurableSpace.comap X` ile verilir, dolayısıyla $\mathbb{E}[Y \mid X]$ ifadesi `P[Y | MeasurableSpace.comap X inferInstance]` olur. Kule kuralı `MeasureTheory.integral_condExp` ile verilir ve @exr:ce-lean-tower alıştırmasında kullanılır. İki σ-cebir için biçimi `MeasureTheory.condExp_condExp_of_le` ile verilir. @prop:independent-conditioning önermesi `MeasureTheory.condExp_indep_eq` ile verilir. Koşullu varyans `ProbabilityTheory.condVar` ile verilir. $Y$'nin $X$ verildiğindeki koşullu dağılımı `ProbabilityTheory.condDistrib` çekirdeğidir. `Y` integrallenebilir olmadığında `P[Y | m]` anlaşma gereği 0'dır, bu yüzden kitabın “$Y$'nin beklenen değeri varsa” dediği yerde bir Lean ifadesi `Integrable Y P` ister.
