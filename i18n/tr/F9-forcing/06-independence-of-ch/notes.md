---
title: Notlar
source: content/F9-forcing/06-independence-of-ch/notes.md
source_hash: "cba1ddea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Paul Cohen sonuçlarını 1963 baharında duyurdu ve iki kısım hâlinde yayımladı [@cohen1963; @cohen1964]. Nisan 1963 tarihli bir el yazmasında bunların dördü zaten vardı. İlk ikisi, bir yeni gerçek sayı ve CH'nin başarısızlığıyla birlikte birçok yeni gerçek sayıdır. Üçüncü modelde gerçek sayıların bir iyi sıralaması yoktur, dördüncüsünde ise seçim, ikililerden oluşan sayılabilir bir aile için başarısız olur. Cohen Δ-sistemi lemmasını kendi başına buldu ve onu kardinallerin korunduğunu göstermek için kullandı. Haziran 1963'te Cohen ve Robert Solovay, her biri kendi başına, CH'nin başarısız olduğu ilk modeldeki kontinuumun tam olarak $\aleph_2$ olduğunu buldu [@kanamori2008]. Cohen'in kitabı ispatları 1966'daki biçimiyle verir [@cohen1966].

Sonlu kümelerin sayılamaz aileleri için Δ-sistemi lemması, N. A. Shanin'in bir notuna dayanır [@shanin1946]. Erdős ve Rado böyle sistemleri her büyüklükten kümeler için inceledi ve Kısım 6.9'daki sınırı verdi [@erdosrado1960]. Solovay, $2^{\aleph_0}$'ın hangi değerleri alabileceğini belirledi [@solovay1965]. William Easton bunu bütün düzenli kardinaller için aynı anda yaptı [@easton1970].

Kısım 6.8'deki modele çoğu zaman temel Cohen modeli denir. Seçimi başarısız kılmak için permütasyonların kullanılması daha eskidir: Fraenkel ve Mostowski, atomlu kümeler teorisinin modellerini bu yolla kurdu. Solomon Feferman ve Azriel Lévy 1963'te, gerçek sayılar kümesinin sayılabilir kümelerin sayılabilir bir birleşimi olduğu bir ZF modeli buldu [@kanamori2008]. J. D. Halpern ve Lévy, seçim yanlış olduğu hâlde, temel Cohen modelinde her Boole cebirinin bir asal ideali olduğunu ispatladı [@halpernlevy1971].

## Buradan nereye

Bölüm 7, sayılabilir zincir koşulunu ve onun çeşitlemelerini inceler ve başka hangi kısmi sıralı kümelerin kardinalleri koruduğunu sorar. Bölüm 8, $2^{\kappa}$'yı birçok $\kappa$ kardinali için aynı anda değiştirir. Bölüm 9 tekrar tekrar zorlama yapar ve $\aleph_1$ gerçek sayıdan oluşan her kümenin ölçüsünün sıfır olduğu ve Suslin hipotezinin doğru olduğu bir model elde eder. Bölüm 12, Kısım 6.4'teki teoremin bir bilgisayar tarafından nasıl denetlendiğini anlatır.

Aynı teoremin demetlerle bir ispatı vardır: koşullar bir sitenin açık kümeleri olur, adlar da bir toposun nesneleri olur. Kategoriler ve toposlar üzerine olan F10 cildi bunu gösterir.

## Başka kitaplar

[@kunen2011, Bölüm III ve IV] bu bölüme en yakın olandır ve sayılabilir zincir koşulunun kombinatoriği üzerine daha fazlasını içerir. [@jech2003, Bölüm 14 ve 15] Boole değerli modeller kullanır ve simetrik alt modeller üzerine daha çok örnek içeren bir kısmı vardır. Nik Weaver zorlamayı başka alanlardan matematikçiler için, birçok kısa uygulamayla açıklar [@weaver2014]. Mathlib ile Lean'de CH, kütüphanenin iki kardinali arasındaki `Cardinal.continuum = Cardinal.aleph 1` eşitliğidir. Jesse Han ve Floris van Doorn bağımsızlığı Lean 3'te ispatladı [@han2020].
