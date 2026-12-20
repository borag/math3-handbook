---
title: Notlar
source: content/C3-numerical-linear-algebra/08-sparse-direct/notes.md
source_hash: "a18fdf7d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Seyrek yok etme uygulamalarla başladı. H. M. Markowitz 1957'de doğrusal programlamada seyrek LU için pivotları seçti [@markowitz1957]. S. Parter 1961'de matrisin çizgesi üzerinde yok etmeyi tanımladı [@parter1961]. W. F. Tinney ve J. W. Walker 1967'de güç şebekeleri için en küçük derece sıralamasını kullandı [@tinneywalker1967]. E. Cuthill ve J. McKee sıralamalarını 1969'da verdi [@cuthill1969] ve A. George, ters sıralamanın çoğu zaman daha küçük bir zarf verdiğini gözlemledi [@georgeliu1981].

Teori 1970'lerde geldi. A. George iç içe bölmeyi 1973'te ortaya koydu [@george1973]. A. J. Hoffman, M. S. Martin ve D. J. Rose aynı yıl, ızgara için hiçbir sıralamanın $k^{3}$ mertebesinden daha az flop gerektirmediğini gösterdi [@hoffmanmartinrose1973]. D. J. Rose, R. E. Tarjan ve G. S. Lueker dolgu yolu teoremini ispatladı [@rose1976]. R. J. Lipton ve R. E. Tarjan 1979'da düzlemsel ayırıcı teoremini ispatladı [@lipton1979]. M. Yannakakis 1981'de, en az dolgu veren sıralamayı bulmanın NP-tam olduğunu gösterdi [@yannakakis1981].

Yok etme ağacı R. Schreiber'in 1982 tarihli çalışmasında ortaya çıktı [@schreiber1982] ve J. W. H. Liu 1990'da kullanım alanlarını derledi [@liu1990]. I. S. Duff ve J. K. Reid çok cepheli yöntemi 1983'te ortaya koydu [@duffreid1983]. P. R. Amestoy, T. A. Davis ve I. S. Duff 1996'da yaklaşık en küçük derece sıralamasını verdi [@amestoy1996].

## Buradan nereye

Bölüm 9, yalnızca $A$ ile çarpıma ihtiyaç duyan ve hiçbir çarpan gerektirmeyen klasik yinelemeli yöntemlere döner. Üç boyutta çarpan $n^{4/3}$ gibi büyür (@exr:spm-prove-nd-grid) ve yinelemeli yöntemler daha iyi seçim olur. Bölüm 10 ile 12 Krylov yöntemlerini kurar, Bölüm 13 ise eksik ayrışımları ön koşullandırıcı olarak kullanır. Ağaç ve ayırıcılar orada, paralel ön koşullandırıcılarda ve bölge ayrıştırmada yeniden karşımıza çıkar.

## Başka kitaplar

George ve Liu [@georgeliu1981], pozitif tanımlı sistemler için sıralamalar konusunda klasik metindir. Davis [@davis2006] bu bölümün algoritmalarını kısa C programları olarak verir. Golub ve Van Loan [@golubvanloan2013], doğrudan yöntemler arasında seyrek ve bant sistemlerini ele alır. Saad [@saad2003], saklama biçimlerini ve çizge bakışını yinelemeli yöntemler tarafından işler.
