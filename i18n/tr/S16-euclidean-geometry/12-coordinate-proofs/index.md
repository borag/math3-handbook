---
title: "Koordinatlar da ispatlar"
source: content/S16-euclidean-geometry/12-coordinate-proofs/index.md
source_hash: "669e1a33"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kareli kâğıda eksenleri çizin ve köşeleri $A = (0, 6)$, $B = (-2, 0)$ ve $C = (3, 0)$ olan üçgeni işaretleyin (@fig:cop-opening). Bölüm 9 bu üçgene üç merkez vermişti: çevrel çemberin merkezi $O$, ağırlık merkezi $G$ ve diklik merkezi $H$. Burada bunlar $O = (\tfrac12, \tfrac52)$, $G = (\tfrac13, 2)$ ve $H = (0, 1)$ noktalarıdır. $H$'den $G$'ye giderken koordinatlar $\tfrac13$ ve $1$ kadar artar. $G$'den $O$'ya giderken $\tfrac16$ ve $\tfrac12$ kadar artar, bu da aynı yönde yarısı kadardır. Demek ki üç nokta bir doğru üzerindedir ve $GH = 2\,OG$ olur. Bu, Bölüm 9'daki Euler doğrusudur; onu benzer üçgenler olmadan, kesirlerle bulduk.

::: figure fig:cop-opening {fig=s16-cop-opening width=0.5}
Köşeleri $A = (0, 6)$, $B = (-2, 0)$ ve $C = (3, 0)$ olan üçgen. Çevrel çemberinin merkezi $O$, ağırlık merkezi $G$ ve diklik merkezi $H$ kesikli çizgiyle gösterilen tek bir doğru üzerindedir.
:::

Sayılarla verilmiş tek bir üçgen, başka üçgenler hakkında hiçbir şeyi ispatlamaz. Ama sayıların yerine harf yazarsak aynı hesap her üçgen için işler. Cebir, bu kitabın teoremlerini böyle ispatlayabilir mi? Cebirle yapılan bir ispat, eş üçgenlerle yapılan ispat kadar iyi midir?

Bu bölüm iki soruyu da cevaplar. Önce eksenleri aksiyomlarımızdan kurar. Böylece bir noktanın koordinatları ve Bölüm 7'deki uzaklık formülü, kitabın geri kalanıyla aynı temele dayanır. Sonra doğruları denklemlerle anlatır ve paralel ile dik doğruların koşullarını eğimlerle ispatlar. Bu araçlarla Bölüm 5'ten 9'a kadar olan teoremleri yeniden ispatlarız: paralelkenarın köşegenleri, orta taban teoremi, Varignon teoremi, ağırlık merkezi, diklik merkezi ve Euler doğrusu. Çemberin denklemi, teğetleri ve çapı gören çevre açıyı verir. Son kısım iki ispat türünü karşılaştırır ve kitaba geriye dönüp bakar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. eksenlerin ve koordinatların aksiyomlardan nasıl geldiğini açıklamak; uzaklık, orta nokta ve bölen nokta formüllerini kullanmak;
2. bir doğrunun denklemini yazmak; eğimlerine bakarak iki doğrunun paralel ya da dik olup olmadığına karar vermek ve kullanılan koşulu ispatlamak;
3. durumları kaybetmeden analitik ispatı kısa tutan eksenleri seçmek ve genel bir şeklin kaç harf gerektirdiğini saymak;
4. paralelkenarlar, orta noktalar ve üçgenin merkezleri üzerindeki teoremleri koordinatlarla ispatlamak;
5. bir çemberin merkezini ve yarıçapını denkleminden, üzerindeki bir noktadaki teğeti de bulmak;
6. verilen bir teorem için koordinatlarla ispatın mı, yoksa eş ve benzer üçgenlerle ispatın mı daha iyi bir araç olduğuna karar vermek.

## Başlamadan önce

Bölüm 1'den cetvel aksiyomunu (@def:prf-axiom-ruler), arasında olmayı (@def:prf-between) ve bir noktadaki dikmeyi (@thm:prf-perpendicular-unique) bilmeniz gerekir. Bölüm 3'ten bir noktadan inen dikmeyi (@thm:pll-perpendicular-exists) ve paralel ile dik doğrular üzerindeki bilgileri (@cor:pll-corresponding-parallel ve @cor:pll-perp-to-parallel) bilmeniz gerekir. Bölüm 4 ve 5'ten üçgen eşitsizliğini (@thm:iso-triangle-inequality), orta dikme teoremini (@thm:iso-perp-bisector) ve paralelkenarın özellikleri ile koşullarını (@thm:pgm-properties ve @thm:pgm-tests) bilmeniz gerekir. Bölüm 7'den Pisagor bağıntısını, karşıtını ve uzaklık formülünü (@thm:pyt-similar, @thm:pyt-converse ve @cor:pyt-distance) bilmeniz gerekir. Önceki ciltlerden bir doğrunun eğimini ve $y = mx + k$ denklemini (S14, Bölüm 2-5) bilmeniz gerekir. Ayrıca tam kareye tamamlamayı, diskriminantı ve ikinci dereceden bir denklemin köklerinin çarpımını (S15, Bölüm 7, 8 ve 11) bilmeniz gerekir.

Kısım 1, 2, 3 ve 6 yalnızca Bölüm 1 ile 7 arasını gerektirir; bunun tek istisnası Kısım 3'ün alanla ilgili son parçasıdır ve o Bölüm 10'u kullanır. Kısım 4, Bölüm 9'daki sonuçları yeniden ispatlar ve oradaki adları kullanır. Kısım 5 ise Bölüm 8'deki teğeti ve noktanın kuvvetini kullanır. Buraya Bölüm 7'den hemen sonra gelen bir okuyucu, Kısım 4 ve 5'i o bölümlerin tanımlarını elinin altında tutarak okuyabilir.

::: note {for=teachers}
Bölümün iki amacı vardır. Birincisi bir boşluğu kapatmaktır: önceki ciltler koordinatları verilmiş kabul etti ve Bölüm 7 bunları uzaklık formülü için kullandı. @sec:cop-axes bunları Bölüm 1'den 3'e kadar olan aksiyomlardan kurar, @sec:cop-lines ise bir doğrunun denklemini ve eğim koşullarını bunlardan ispatlar. Sınıf bu iki kısmı hızlı okuyabilir, ama dik doğrular için eğim koşulu (@thm:cop-perpendicular) tam bir ders hak eder, çünkü Pisagor bağıntısını S14'ün cebirine bağlar. İkinci amaç yöntemin kendisidir ve @sec:cop-choosing ile @sec:cop-centres kısımlarında işlenir. @pit:cop-special-position uyarısındaki harf sayma kuralı, eksen seçiminin ne zaman durum kaybettirdiğini öğrencilerin görmesine yardım eder. @sec:cop-centres kısmındaki diklik merkezi ve Euler doğrusu ispatlarını Bölüm 9'daki ispatların yanına koymak iyidir: öğrencilere hangisini daha ikna edici bulduklarını ve nedenini söyletin. @sec:cop-compare bir tartışma dersidir. Kısım 1 ve 2 iki derse, Kısım 3 ve 4 iki derse, Kısım 5 bir derse ve Kısım 6 bir derse uygundur.
:::
