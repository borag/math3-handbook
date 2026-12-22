---
title: Notlar
source: content/C3-numerical-linear-algebra/11-gmres/notes.md
source_hash: "254a016e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Y. Saad ve M. H. Schultz, GMRES yöntemini 1986'da yayımladı [@saad1986]; yöntemde Arnoldi tabanı ve @sec:gmr-algorithm içindeki dönmeler kullanıldı. Simetrik olmayan matrisler için daha eski minimal artık yöntemleri, örneğin H. C. Elman'ın tezinde incelenenler [@elman1982], kesilmiş ya da yeniden başlatılan indirgeme bağıntıları kullanıyordu; @thm:gmr-elman içindeki sınır bu çalışmadan gelir. Simetrik belirsiz matrisler için C. C. Paige ve M. A. Saunders, MINRES yöntemini 1975'te vermişti [@paige1975].

İki taraflı yöntemler daha eskidir. C. Lanczos biortogonalleştirmeyi 1950'de anlattı [@lanczos1950] ve R. Fletcher bunu 1976'da BiCG olarak yazdı [@fletcher1976]. P. Sonneveld 1989'da CGS yöntemini [@sonneveld1989], H. A. van der Vorst 1992'de BiCGSTAB yöntemini [@vandervorst1992], R. W. Freund ve N. M. Nachtigal 1991'de ileri bakışlı QMR yöntemini [@freund1991] verdi. V. Faber ve T. Manteuffel 1984'te, hiçbir yöntemin bütün matrisler için hem GMRES'in optimalliğine hem de kısa bir indirgeme bağıntısına sahip olamayacağını gösterdi [@faber1984].

GMRES'in polinom yaklaşımı olarak görülmesi ve bu görüşün sınırları daha sonra ortaya çıktı. N. M. Nachtigal, S. C. Reddy ve L. N. Trefethen, örneklerle hiçbir yöntemin bütün problemlerde kazanmadığını gösterdi [@nachtigal1992]. A. Greenbaum, V. Pták ve Z. Strakoš 1996'da @thm:gmr-any-curve sonucunu ispatladı [@greenbaum1996]; M. Arioli, Pták ve Strakoš bu tür bütün matrisleri betimledi [@arioli1998]. Sözde spektrumlar, Trefethen ve M. Embree'nin çalışmasıyla konuya girdi [@trefethen2005]. Paige, M. Rozložník ve Strakoš, yöntemin ortaya çıkışından yirmi yıl sonra, 2006'da MGS-GMRES yönteminin geriye doğru kararlılığını ispatladı [@paige2006].

## Buradan nereye

Bölüm 12, bu bölümün simetrik akrabaları olan eşlenik gradyanları ve LSQR yöntemini işler. Bölüm 13, uygulamada GMRES ve BiCGSTAB yöntemlerinin ne kadar hızlı yakınsadığını belirleyen ön koşullandırıcıları inceler. İç çözücü olarak GMRES kullanılan karma duyarlıklı yinelemeli iyileştirme (@sec:luc-refinement), @thm:gmr-mgs-stable sonucundaki geriye doğru kararlılığı kullanır. Bölüm 6, @sec:gmr-polynomial kısmında kullanılan değerler alanını ve sözde spektrumları geliştirir.

## Başka kitaplar

Saad [@saad2003], bu bölümdeki bütün yöntemleri algoritmaları ve birçok türevleriyle verir. Greenbaum [@greenbaum1997] kısadır ve yakınsama sonuçlarını özenle ispatlar. Liesen ve Strakoš [@liesen2013], Krylov yöntemlerinin teorisini geliştirir ve bunun içinde Faber-Manteuffel teoremini eksiksiz verir. Trefethen ve Embree [@trefethen2005], normal olmayan matrisler için sözde spektrumları ve GMRES'i ele alır. Carson, Liesen ve Strakoš [@carson2022], CG ve GMRES'in davranışını hesaplanmış örneklerle açıklar; örneklerin birçoğu bu bölümdekilere benzer. Golub ve Van Loan [@golubvanloan2013] ile Trefethen ve Bau [@trefethenbau1997] daha kısa anlatımlar sunar.
