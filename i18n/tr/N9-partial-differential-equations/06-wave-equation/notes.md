---
title: "Notlar"
source: content/N9-partial-differential-equations/06-wave-equation/notes.md
source_hash: "7590166f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

D'Alembert 1747'de bir telin hareketini iki dalganın toplamı olarak yazdı [@dalembert1747]. Euler kısa süre sonra, d'Alembert'in izin verdiğinden daha genel eğriler istedi ve bir fonksiyonun anlamı üzerine tartışma onlarca yıl sürdü (@exr:pwv-functions). Euler ses üzerine makalelerinde, hava için dalga denklemini buldu, silindirik ve küresel dalgalar için de [@euler1766].

Poisson denklemi üç ve iki boyutta integrallerle çözdü [@poisson1819]. Kirchhoff'un daha fazlasına, bir perdedeki bir açıklığın arkasındaki ışık için bir formüle ihtiyacı vardı. Işık ışınları üzerine makalesi, bir noktadaki dalgayı, kapalı bir yüzey üzerindeki daha önceki anlardaki değerlerinden verir [@kirchhoff1883]. Bu bölümün formülü, küre durumudur (@exr:pwv-light-rays).

Huygens ışığın yollarını küçük dalgalarla açıkladı. Işığın ulaştığı her nokta bir dalga yayar ve daha sonraki bir andaki ışık, bütün bu dalgaların ortak zarfı üzerindedir [@huygens1690]. Zarfın arkasında neden hiç ışık olmadığını söylemedi. Hadamard, ilkenin keskin biçiminin hangi denklemler için geçerli olduğunu sordu ve boyut indirme yöntemini, boyutu çift sayı olan denklemler için kullandı [@hadamard1923].

## Buradan nereye

Bölüm 7 dalga denklemini sınırlı kümeler üzerinde özfonksiyonlarla çözer. Bölüm 8, her boyutta hızın sonlu olduğunu ve sınırlı kümeler üzerindeki çözümlerin biricik olduğunu enerjiyle ispatlar. Bölüm 11 formülleri Fourier dönüşümüyle yeniden bulur ve onları bir temel çözümle yazar.

## Başka kitaplar

[@evans2010, Kısım 2.4] bütün $n$'ler için formülleri, kaynakları ve enerjiyi içerir. [@john1982, Bölüm 2 ve 5] doğruyu, küresel ortalamaları ve boyut indirmeyi ele alır. [@strauss2008, Bölüm 2, 3 ve 9] doğru üzerinde ve uzayda birçok örnek içerir.

Mathlib'de integral altında türev alma `hasDerivAt_integral_of_dominated_loc_of_deriv_le` olarak, birim kürenin yüzey ölçüsü `MeasureTheory.Measure.toSphere` olarak vardır [@mathlib2026]. d'Alembert, Kirchhoff ve Poisson formülleri Mathlib'de yoktur.
