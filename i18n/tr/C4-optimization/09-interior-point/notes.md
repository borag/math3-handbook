---
title: Notlar
source: content/C4-optimization/09-interior-point/notes.md
source_hash: "c983338d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

R. Courant, 1943'te bir varyasyonel probleme kısıtın karesini ekledi. Amacı, problemi kısıtsız problemler için olan yöntemlerle çözmekti [@courant1943]. R. Frisch, 1955 tarihli bir muhtırada doğrusal programlar için logaritmik potansiyeli önerdi [@frisch1955]. A. Fiacco ve G. McCormick, 1968 tarihli kitaplarında ceza ve engellerle kurulan kısıtsız problem dizilerinin teorisini geliştirdi [@fiacco1968]. Alt problemlerin kötü koşullu olması, M. Hestenes ile M. Powell'ı 1969'da, birbirinden bağımsız olarak, çarpanlar yöntemine götürdü [@hestenes1969; @powell1969]. I. Dikin, 1967'de doğrusal programlar için afin ölçekleme yöntemini önerdi [@dikin1967]. Bu yöntem Batı'da yirmi yıl boyunca bilinmedi.

L. Khachiyan, 1979'da elipsoit yönteminin doğrusal programları polinom zamanda çözdüğünü ispatladı [@khachiyan1979]. Ancak yöntem uygulamada yavaştır. N. Karmarkar, 1984'te polinom sınırlı projektif bir yöntem verdi [@karmarkar1984]. Hız konusundaki iddiaları geniş bir çalışma alanı başlattı. Kısa sürede onun yönteminin Frisch, Fiacco ve McCormick'in engel yöntemine yakın olduğu görüldü. J. Renegar, 1988'de $O(\sqrt n \log(1/\varepsilon))$ adımlı ilk yol izleme yöntemini verdi [@renegar1988]. S. Mehrotra'nın 1992 tarihli öngörücü-düzeltici yöntemi [@mehrotra1992], doğrusal programlar için yazılan kodların çoğunun temelidir. Y. Nesterov ve A. Nemirovski, öz-uyumlu fonksiyonları tanımladı ve teoriyi koni programlarına genişletti [@nesterov1994]. L. Vandenberghe ve S. Boyd, 1996'da yarı tanımlı programlamayı ve kullanım alanlarını derledi [@vandenberghe1996].

## Buradan nereye

Bölüm 10, @sec:ipm-augmented içindeki genişletilmiş Lagrange fonksiyonunu değişken bloklarına ayırır. Bu da çarpanların alternatif yön yöntemini verir (@def:prox-admm). Kısıtlı doğrusal olmayan programlar için yazılan kodlar, @sec:ipm-barrier içindeki engeli Bölüm 8'deki doğru aramaları ve güven bölgeleriyle birleştirir. Bölüm 12 ise dışbükey olmayan problemleri ele alır. Yarı tanımlı programlar, Bölüm 4'teki bölüntüleme problemi gibi zor kombinatoryal problemler için sınırlar ve yaklaşık çözümler verir.

## Başka kitaplar

S. Wright [@wright1997], doğrusal programlar için primal-dual yöntemleri ele alır. Sınırların tam ispatlarını ve uygulamadaki ayrıntıları verir. S. Boyd ve L. Vandenberghe [@boyd2004, Bölüm 11], engel yöntemini, öz-uyumluluğu ve koni programlarını bu bölümün düzeyinde ele alır. J. Nocedal ve S. Wright [@nocedal2006], ceza yöntemlerini ve genişletilmiş Lagrange fonksiyonlarını Bölüm 17'de, doğrusal programlar için iç nokta yöntemlerini Bölüm 14'te, doğrusal olmayan programlar için iç nokta yöntemlerini Bölüm 19'da verir. Y. Nesterov [@nesterov2018, Bölüm 5], öz-uyumlu engellerin teorisini verir.
