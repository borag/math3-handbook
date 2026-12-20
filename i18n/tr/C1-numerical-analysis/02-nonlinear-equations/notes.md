---
title: Notlar
source: content/C1-numerical-analysis/02-nonlinear-equations/notes.md
source_hash: "f9c7e41c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Yanlış konum kuralı cebirden daha eskidir: Mısır, Çin ve Hint metinlerinde doğrusal problemleri çözmüştür ve ortaçağ Avrupası ona regula falsi adını vermiştir. I. Newton yöntemini 1669'da $x^3 - 2x - 5 = 0$ denklemi üzerinde, bir polinomda değişken değiştirme olarak anlattı. J. Raphson 1690'da daha basit bir biçim verdi. T. Simpson ise 1740'ta türevli biçimi verdi ve bu biçimi iki bilinmeyenli iki denklem için de kullandı [@ypma1995].

A. Aitken yöntemini 1926'da, bir polinomun en büyük kökü için Bernoulli yöntemini hızlandırmak amacıyla ortaya koydu [@aitken1927]. J. Steffensen ise onu yinelemenin içinde kullandı [@steffensen1933]. M. Dowell ve P. Jarratt, Illinois yöntemini 1971'de çözümledi [@dowell1971]. T. Dekker 1969'da ikiye bölme yöntemini kiriş yöntemiyle birleştirdi. R. Brent ise ters ikinci dereceden interpolasyonu ve güvence ispatını ekledi [@brent1971; @brent1973]. L. Kantorovich teoremini 1948'de Banach uzayları çerçevesinde ispatladı [@kantorovich1948]. C. Broyden'in 1965 tarihli yöntemi [@broyden1965] yarı Newton yöntemlerini başlattı. J. Wilkinson, polinomların deflasyonunu ve köklerin sırasını inceledi [@wilkinson1963; @peterswilkinson1971].

## Buradan nereye

Bölüm 3, kiriş yönteminin ve ters ikinci dereceden interpolasyonun arkasındaki interpolasyon polinomlarını inceler. Bölüm 9, bir polinomun bütün köklerini eşlik matrisinin özdeğerleri olarak bulur. Bölüm 11 ve 12, diferansiyel denklemler için kapalı bir yöntemin her adımında doğrusal olmayan bir sistemi Newton yöntemiyle ya da basitleştirilmiş Newton yöntemiyle çözer. Burada iyi başlangıç noktası bir önceki adımdan gelir.

## Başka kitaplar

E. Süli ve D. Mayers [@suli2003, Bölüm 1 ve 4], tek denklem ve sistemler için eksiksiz ispatlarla bir ilk ders verir. R. Brent [@brent1973, Bölüm 3 ve 4], interpolasyon yöntemlerinin mertebelerini ve kendi yönteminin güvencesini ispatlar. C. Kelley [@kelley2003], sistemler için Newton yöntemine dair kısa ve uygulamalı bir kılavuzdur. J. Ortega ve W. Rheinboldt [@ortega2000] ise teorinin tamamını verir.
