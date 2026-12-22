---
title: Notlar
source: content/C4-optimization/05-linear-programming/notes.md
source_hash: "8eedae6b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

J. Fourier, 1826'da bir doğrusal eşitsizlik sisteminden her seferinde bir değişkeni yok etmeyi anlattı [@fourier1826] ve doğrusal bir maliyetin en küçük değerini bir köşede aldığını gördü. H. Minkowski bir kafesin konilerini ve politoplarını inceledi [@minkowski1896]. H. Weyl, 1935'te sonlu sayıda üreteçle verilen bir koninin sonlu sayıda eşitsizlikle de verildiğini, tersinin de doğru olduğunu ispatladı [@weyl1935]. L. Kantorovich, 1939'da makinelerin, malzemelerin ve taşımanın en iyi kullanımını doğrusal programlar olarak yazdı ve bunları dual fiyatlar olan çözücü çarpanlarla çözdü [@kantorovich1939]. F. Hitchcock, 1941'de ulaştırma problemini ortaya koydu [@hitchcock1941]. A. Schrijver, taşıma ve akışların ilk tarihini anlatır [@schrijver2002].

G. Dantzig, 1947'de Birleşik Devletler Hava Kuvvetleri'nin planlama problemleri için simpleks yöntemini önerdi. Kitabı yöntemi ve türevlerini bir araya toplar [@dantzig1963]. Aynı yıl J. von Neumann ona dualiteden söz etti. Dualite, 1928 tarihli minimaks teoremiyle başlayan oyun teorisinden gelir [@vonneumann1928a]. D. Gale, H. Kuhn ve A. Tucker dualite teoremini 1951'de yayımladı [@gale1951]. E. Beale, 1955'te döngüye giren örneği buldu [@beale1955]. R. Bland, 1977'de en küçük indis kuralını verdi [@bland1977].

V. Klee ve G. Minty, 1972'de Dantzig kuralının $2^n - 1$ pivot gerektirebileceğini gösterdi [@klee1972]. L. Khachiyan, 1979'da elipsoit yönteminin doğrusal programları polinom zamanda çözdüğünü ispatladı [@khachiyan1979]. N. Karmarkar, 1984'te uygulamada da hızlı olan polinom zamanlı bir iç nokta yöntemi verdi [@karmarkar1984]. D. Spielman ve S.-H. Teng, 2004'te simpleks yönteminin çoğu problemde neden hızlı olduğunu açıkladı: verinin küçük bir rastgele değişimi, beklenen pivot sayısını polinom yapar [@spielman2004].

## Buradan nereye

Bölüm 9, doğrusal programlar için iç nokta yöntemlerini kurar. Bu yöntemler çokyüzlünün içinde bir merkezî yolu izler ve adım sayıları verinin boyutunun bir polinomuyla sınırlıdır. Aynı bölüm, bu bölümdeki dualiteyi değişkenin pozitif yarı tanımlı bir matris olduğu yarı tanımlı programlara da genişletir. C7 cildi, en büyük akış ve en küçük kesimi bir çift dual doğrusal program olarak ele alır. C3 cildi ise gözden geçirilmiş simpleks yönteminin ihtiyaç duyduğu seyrek ayrışımları verir.

## Başka kitaplar

V. Chvátal [@chvatal1983], simpleks yöntemini, dejenereliği ve duali birçok uygulamayla açık biçimde anlatır. D. Bertsimas ve J. Tsitsiklis [@bertsimas1997], çokyüzlülerin geometrisini, gözden geçirilmiş simpleks yöntemini ve doğrusal programlamanın karmaşıklığını ele alır. G. Dantzig [@dantzig1963], yöntemin ve tarihinin kaynağıdır. S. Boyd ve L. Vandenberghe [@boyd2004, Bölüm 4], doğrusal programları dışbükey problemler arasına yerleştirir.
