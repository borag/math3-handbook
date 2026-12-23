---
title: Notlar
source: content/D3-graph-theory/07-list-coloring/notes.md
source_hash: "ed51680e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

V. G. Vizing liste boyamalarını 1976'da ortaya koydu [@vizing1976]. P. Erdős, A. L. Rubin ve H. Taylor da bunları 1979'da bağımsız olarak inceledi [@erdos1979]. Erdős, Rubin ve Taylor 2-seçilebilir çizgeleri karakterize etti, $m = \binom{2k-1}{k}$ için $K_{m,m}$ çizgesinin $k$-seçilebilir olmadığını ispatladı ve derece-seçilebilir çizgeleri buldu. Ayrıca her düzlemsel çizgenin 5-seçilebilir olup olmadığını ve 4-seçilebilir olmayan bir düzlemsel çizgenin bulunup bulunmadığını sordu. C. Thomassen ilk soruyu 1994'te @sec:lcol-thomassen ile verilen ispatla yanıtladı [@thomassen1994]. M. Voigt ikinci soruyu 1993'te 238 köşeli bir çizgeyle yanıtladı [@voigt1993]. S. Gutner daha küçük örnekler buldu ve düzlemsel çizgelerin 4-seçilebilirliğine karar vermenin zor olduğunu gösterdi [@gutner1996]. J. Kratochvíl ve Zs. Tuza, üçgensiz düzlemsel çizgeler için sınırı belirtti [@kratochvil1994].

N. Alon ve M. Tarsi teoremlerini 1992'de polinomlar üzerine kurulu bir yöntemle ispatladı [@alon1992]. Alon bu yöntemi sonradan Kombinatorik Nullstellensatz adıyla ifade etti. J. H. Dinitz dizilimlerle ilgili sorusunu 1979'da sordu ve F. Galvin bunu 1995'te çözdü [@galvin1995]. Galvin'in ispatı, oyun teorisinden ve mükemmel çizgeler üzerindeki çalışmalardan gelen çekirdek yöntemini, D. Gale ve L. S. Shapley'nin kararlı eşlemeleriyle birleştirdi [@gale1962].

## Buradan nereye

Liste boyama sanısı hâlâ çözülmemiştir. J. Kahn, D4 Olasılıksal Yöntem kitabındaki olasılıksal yöntemlerle $\operatorname{ch}'(G) = (1 + o(1)) \Delta(G)$ olduğunu ispatladı. Bölüm 9 turnuvaları ve onların çekirdeklerini inceler. Bölüm 12 ise @sec:lcol-thomassen ile verilen ispatın kullandığı düzlem üçgenlemeleri ve döndürme sistemleri üzerine olguları ispatlar.

## Başka kitaplar

[@west2001, Kısım 8.4] liste boyamalarını ve seçilebilirliği çok sayıda alıştırmayla ele alır. [@diestel2017, Kısım 5.4] bu bölümün yaptığı gibi Thomassen teoremini ve Galvin teoremini çekirdeklerle ispatlar. [@bondy2008, Kısım 14.5] liste boyamalarını kapsar.
