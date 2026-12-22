---
title: "Notlar"
source: content/N9-partial-differential-equations/05-heat-equation/notes.md
source_hash: "f3cc9d6c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Joseph Fourier'nin 1822 tarihli kitabı ısı denklemini verdi ve onu sonlu cisimler için serilerle, sonsuz bir doğru için integrallerle çözdü [@fourier1822]. Jean-Marie Duhamel, sıcaklığı zamanla değişen bir ortamdaki bir cismi inceledi ve çözümü, sabit ortamlar için olan çözümlerden kurdu [@duhamel1833]. Bugün onun adını taşıyan ilke daha geneldir.

Thomson, Dünya'nın soğuması üzerine makalesini 1862'de Edinburgh'da okudu [@thomson1862]. Tahmini $100$ milyon yıla yakındı ve sınırları genişti, çünkü kayanın erime noktası ve difüzyon katsayısı iyi bilinmiyordu. Jeologlar ve biyologlar kaya tabakaları ve evrim için daha çok zamana ihtiyaç duyuyordu ve tartışma onlarca yıl sürdü. Radyoaktiflik 1896'da keşfedildi.

Tychonoff'un 1935 tarihli makalesi, @sec:pht-tychonoff kısmının örneğini ve en çok $e^{a|x|^2}$ gibi büyüyen çözümler için bir teklik teoremini içerir [@tychonoff1935b]. Makale Fransızca yazılmıştır ve ilk sayfada adı, bizim kullandığımız Fransızca biçimiyledir. @eq:pht-parabolic-condition koşulu, Courant, Friedrichs ve Lewy'nin makalesinde vardır [@courant1928].

## Buradan nereye

Bölüm 7 ısı denklemini bir çubuk üzerinde, sonra da her sınırlı açık küme üzerinde, özfonksiyon serileriyle çözer. Bölüm 8 ısı denklemini bir enerjiyle inceler ve sınırlı bir küme üzerinde geçmişin biricik olduğunu gösterir. Bölüm 10, çekirdeği viskozitesi küçük olan korunum yasaları için kullanır. Bölüm 11, Fourier dönüşümüyle çekirdeğe geri döner. Çekirdeğin olasılık yanı P4 ve P6'ya aittir.

## Başka kitaplar

[@evans2010, Kısım 2.3] çekirdeği, Duhamel ilkesini, ortalama değer özelliğini ve güçlü maksimum ilkesini ve geçmişin biricik olduğunun bir enerji ispatını içerir. [@john1982, Bölüm 7], Tychonoff örneğini karmaşık düzlemde bir çemberle aynı kestirimle ve Widder teoremini içerir. [@strauss2008, Bölüm 2 ve 3] doğruyu ve yarı doğruyu birçok örnekle ele alır.

Mathlib'de Gauss integrali `integral_gaussian` olarak, integral altında türev alma `hasDerivAt_integral_of_dominated_loc_of_deriv_le` olarak vardır [@mathlib2026]. Isı denklemi için Cauchy problemi, onun maksimum ilkesi ve Tychonoff örneği Mathlib'de yoktur.
