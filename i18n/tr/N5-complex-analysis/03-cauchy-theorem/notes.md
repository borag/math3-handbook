---
title: Notlar
source: content/N5-complex-analysis/03-cauchy-theorem/notes.md
source_hash: "ac40c7d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Augustin-Louis Cauchy, 1825'te basılan bir incelemesinde, karmaşık değişkenli bir fonksiyonun integralini iki karmaşık sınır arasında tanımladı. Fonksiyon iki yol arasında sonlu ve sürekli kaldığı sürece, yol kaydırıldığında değerin değişmediğini gösterdi [@cauchy1825]. 1846 tarihli bir notta teoremi kapalı bir eğri için ifade etti ve ispatını, ispatsız verdiği Green teoremi formülünden çıkardı [@cauchy1846]. @prop:cint-green ispatı budur ve sürekli bir türev ister.

Édouard Goursat bu koşulu kaldırdı. 1900'de teoremi, her noktasında karmaşık türevi olan bir fonksiyon için, türev üzerinde hiçbir koşul olmadan, bölgeyi küçük karelere bölerek ispatladı [@goursat1900]. Alfred Pringsheim bir sonraki ciltte bölmenin üçgenlerle daha basit olduğunu gösterdi [@pringsheim1901]. İç içe üçgenlerle kurulan onun biçimi, çoğu kitapta @thm:cint-goursat ispatıdır.

@thm:cint-general genel biçiminin birçok ispatı vardır. John Dixon 1971'de yalnızca disk için integral formülünü ve Liouville teoremini kullanan bir sayfalık bir ispat verdi [@dixon1971]. Bölüm 4 bu ispatı izler.

## Buradan nereye

Bölüm 4, Cauchy integral formülünü ispatlamak için Cauchy teoremini disklerde kullanır. @thm:cint-general ispatı da bu formülden çıkar. Bölüm 5, bir dairesel halka üzerinde holomorf olan bir fonksiyonu Laurent serisine açar. Bölüm 6, gerçek integralleri rezidü teoremi, uzunluk kestirimi ve anahtar deliği konturlarıyla hesaplar. Bölüm 7'deki argüman ilkesi, $f \circ \gamma$ görüntü eğrisinin $0$ noktası etrafındaki indisidir. Bölüm 10, basit bağlantılı bölgeler için Riemann dönüşüm teoremini ispatlar.

## Başka kitaplar

[@ahlfors1979, Bölüm 4], Goursat teoremini dikdörtgenler için ispatlar ve Cauchy teoremini, @thm:cint-general içindeki gibi indislerle ilgili koşulla, çevrimler için ifade eder. [@steinshakarchi2003, Bölüm 2], Goursat teoremini üçgenler için, sonra Cauchy teoremini disklerde ve oyuncak konturlarla sınırlanan bölgelerde ispatlar. Homotopi ve basit bağlantılılık Bölüm 3'tedir. [@needham2023, Bölüm 7-9], integrali, indisi ve eğrilerin deformasyonunu çok sayıda resimle açıklar. [@trefethen2014], @alg:cint-trapezoid yamuk kuralının periyodik integrandlar için geometrik yakınsamasını çözümler. Mathlib'de bir çember üzerindeki integral `circleIntegral`, yollar boyunca integraller ise `curveIntegral` ile verilir. Mathlib'de @prop:cint-circle-powers önermesinin adı `circleIntegral.integral_sub_zpow_of_ne` şeklindedir. Dikdörtgenler için Goursat teoremi `Complex.integral_boundary_rect_eq_zero_of_differentiableOn` ile, disklerdeki ilkeller ise `DifferentiableOn.isExactOn_ball` ile elde edilir [@mathlib2026].
