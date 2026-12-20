---
title: Notlar
source: content/D3-graph-theory/12-kuratowski/notes.md
source_hash: "f3f6b144"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

K. Kuratowski teoremini 1930'da yayımladı [@kuratowski1930]. İspatı düzlem topolojisinin diliyle yazılmıştı. K. Wagner, minörlü biçimi 1937'de verdi [@wagner1937]. C. Thomassen 1980'de, $K_4$ dışındaki 3-bağlantılı bir çizgenin, daraltıldığında 3-bağlantılı kalan bir ayrıtı olduğunu ispatladı ve bunu kısa bir ispat için kullandı [@thomassen1980]. 1981'de teoremin üç kısa ispatını verdi [@thomassen1981]. Kısım 3, daraltmalı olan ispatı izler.

I. Fáry 1948'de, düz ayrıtların yeterli olduğunu ispatladı [@fary1948]. W. T. Tutte 1963'te, “How to draw a graph” adlı makalesinde ağırlık merkezli çizimi buldu [@tutte1963]. G. Demoucron, Y. Malgrange ve R. Pertuiset testlerini 1964'te yayımladı [@demoucron1964]. J. Hopcroft ve R. Tarjan ilk doğrusal zamanlı testi 1974'te verdi [@hopcroft1974]. @thm:kur-dmp teoreminin ispatı [@bondymurty1976, Kısım 9.8] içinde yer alır.

Dört renk problemi 1852'ye uzanır. A. B. Kempe 1879'da bir ispat yayımladı [@kempe1879]. P. J. Heawood 1890'da bu ispatta bir boşluk olduğunu gösterdi [@heawood1890]. Heawood'un aynı makalesi, yüzeyler için $H(g)$ sınırını ispatladı. P. Wernicke 1904'te kaçınılmaz kümesini buldu [@wernicke1904]. G. D. Birkhoff 1913'te indirgenebilir konfigürasyonların incelenmesini başlattı [@birkhoff1913]. K. Appel ve W. Haken ispatı 1976'da tamamladı [@appel1977]. N. Robertson, D. Sanders, P. Seymour ve R. Thomas ikinci ispatı 1997'de verdi [@robertson1997]. G. Ringel ve J. W. T. Youngs $K_n$ çizgesinin cinsinin belirlenmesini 1968'de tamamladı [@ringel1968]. Bu, Heawood'un problemini cinsi $g \ge 1$ olan bütün yüzeyler için çözdü. G. Gonthier ve B. Werner biçimsel ispatı Coq'ta 2005'te tamamladı [@gonthier2008].

## Buradan nereye

Düzlemsel çizgeler, iki dışlanan minörü olan minör-kapalı bir aile oluşturur. N. Robertson ve P. Seymour, her minör-kapalı ailenin dışlanan minörlerinin sonlu bir listesi olduğunu ispatladı [@robertson2004]. Örneğin, verilen bir yüzeyin üzerine çizilebilen çizgelerin böyle bir listesi vardır. Ancak simit için liste uzundur ve tam olarak bilinmez. D10 Yapısal Çizge Teorisi, minörleri ve bu teoremi ele alır.

Kısım 7 döndürme sistemlerini kullandı ve yüzeyleri topolojiden ispatsız aldı. G rafı yüzeyleri tanımlar, G5 Cebirsel Topoloji ise sınıflandırmalarını ispatlar: kapalı her yönlendirilebilir yüzey, $g$ kulplu bir küredir. F1, Bölüm 12 ve F4, ispatların Lean'de nasıl kontrol edildiğini gösterir. Kısım 8'in ortamı budur.

## Başka kitaplar

[@diestel2017, Bölüm 4], Kuratowski teoremini Thomassen'in yöntemiyle ispatlar ve bu bölümün çizimlerle ilgili belirttiği olguları ispatlar. [@bondymurty1976, Bölüm 9], Kısım 5'teki düzlemsellik testini tam ispatıyla ve dört renk problemini verir.
