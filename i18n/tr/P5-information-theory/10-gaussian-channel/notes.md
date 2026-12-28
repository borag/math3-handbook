---
title: Notlar
source: content/P5-information-theory/10-gaussian-channel/notes.md
source_hash: "3237d406"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Ralph Hartley 1928'de, bir sistemin gönderebileceği bilginin, bandının genişliği ile zamanın çarpımıyla orantılı olduğunu yazdı [@hartley1928]. Bilgiyi olası mesajların sayısının bir logaritmasıyla ölçtü ve gürültü için bir dağılımı yoktu.

Claude Shannon'ın 1948 tarihli makalesinde bir yoğunluğun entropisi ve entropisi en büyük olan dağılım olarak normal dağılım vardır. $W \log \frac{P + N}N$ formülü oradaki Teorem 17, entropi gücü eşitsizliği ise Teorem 15'tir [@shannon1948]. 1949'da @fig:gchn-spheres resmini, bir yuvardaki kod kelimeleri ve küçük gürültü yuvarlarıyla birlikte verdi [@shannon1949b]. Orada örnekleme teoreminin iletişim alanında ortak bilgi olduğunu söyler. Bunun için J. M. Whittaker, Harry Nyquist, Dennis Gabor ve W. R. Bennett'in adlarını verir. Aynı makale gücü, gürültüsü farklı olan frekanslar arasında @fig:gchn-water gibi bir resimle paylaştırır.

Shannon'ın entropi gücü eşitsizliği için akıl yürütmesi tam değildi. A. J. Stam onu 1959'da ispatladı [@stam1959] ve N. M. Blachman 1965'te bu ispatın bir biçimini verdi [@blachman1965]. Olivier Rioul'un makalesi bu ispatları karşılaştırır ve yeni bir ispat verir [@rioul2011]. Yury Polyanskiy'nin 2010 tarihli tezi, sonlu uzunluktaki kelimeler için Gauss kanalını ele alır. @exr:gchn-mean-power alıştırmasının arkasındaki ortalama güç teoremi de oradadır [@polyanskiy2010b].

## Buradan nereye

Bölüm 11, hata kareler ortalaması verilen bir değeri aşmadan normal bir değişkeni kaç bitin betimlediğini sorar ve cevap, tersten okunan $C$'ye benzer. Bölüm 12'de normal gürültülü bir kanalda iki gönderici vardır ve karşıtı için @lem:gchn-product-bound kullanılır. C4 (Optimizasyon) su düzeyini Karush, Kuhn ve Tucker koşullarıyla bulur. N8 (Fourier Analizi) örnekleme teoremini ispatlar.

İzin verilen bir $\delta$ hatası için $nC$'den sonraki terim, @cor:ccth-dispersion içindeki gibi, $-\sqrt{nV} \, Q^{-1}(\delta)$'dır. Bu bölümün güç kısıtı için $V$, @eq:gchn-dispersion sayısıdır [@polyanskiy2010].

## Başka kitaplar

Cover ve Thomas diferansiyel entropiyi Bölüm 8'de, Gauss kanalını Bölüm 9'da ve entropi gücü eşitsizliğini Bölüm 17'de ele alır [@coverthomas2006]. Polyanskiy ve Wu'da entropi gücü eşitsizliği Kısım 3.8'de, Gauss kanalları Bölüm 20'de ve bir bit için enerji Bölüm 21'dedir [@polyanskiywu2025].

## Lean

Mathlib'de normal dağılım `ProbabilityTheory.gaussianReal`, iki ölçünün ıraksaması `InformationTheory.klDiv` adıyla vardır [@mathlib2026]. Diferansiyel entropi ve Gauss kanalı orada bulunamadı. `Real.log_le_sub_one_of_pos` eşitsizliği bu bölümün neredeyse her ispatının arkasındadır. @exr:gchn-lean-water onu iki kanal için kullanır.
