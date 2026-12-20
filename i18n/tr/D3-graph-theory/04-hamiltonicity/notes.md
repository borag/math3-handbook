---
title: Notlar
source: content/D3-graph-theory/04-hamiltonicity/notes.md
source_hash: "bb988aff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

W. R. Hamilton 1857'de ikosiyen oyununu icat etti ve T. P. Kirkman aşağı yukarı aynı zamanda çokyüzlülerin bütün köşelerinden geçen döngüleri inceledi. A. S. Herschel 1862'de @fig:ham-opening içindeki çizgeyi tanımladı. G. A. Dirac derece koşulunu 1952'de ispatladı [@dirac1952], O. Ore ise 1960'ta bu koşulu komşu olmayan köşe çiftlerine zayıflattı [@ore1960]. L. Pósa 1962'de derece dizisi üzerine bir koşul buldu [@posa1962], V. Chvátal da 1972'de bu türün en iyi koşulunu buldu [@chvatal1972b]. J. A. Bondy ve V. Chvátal 1976'da kapanışı tanıttı ve bu koşulları onun birleştirdiğini gösterdi [@bondy1976]. Chvátal ve P. Erdős, bağlantılılık ve bağımsızlık üzerine teoremlerini 1972'de üç sayfalık bir makalede yayımladı [@chvatal1972].

Chvátal dayanıklılığı 1973'te tanıttı ve sanısını aynı makalede ortaya koydu [@chvatal1973]. D. Bauer, H. J. Broersma ve H. J. Veldman 2000'de dayanıklılığı $9/4$'e yakın olan ve Hamilton döngüsü içermeyen çizgeler buldu [@bauer2000]. W. T. Tutte 1946'da Tait'in sanısını çürüttü [@tutte1946], E. Grinberg ise formülünü 1968'de buldu [@grinberg1968]. R. Bellman ve ondan bağımsız olarak M. Held ile R. M. Karp, alt kümeler üzerinde dinamik programı 1962'de verdi [@bellman1962; @held1962]. Karp, Hamilton döngüsü problemini 1972'de NP-tam problemler listesine koydu [@karp1972]. Pósa 1976'da rastgele çizgeler için döndürmeleri tanıttı [@posa1976].

## Buradan nereye

Bölüm 5 boyamalara döner, Bölüm 9 ise her güçlü bağlantılı turnuvanın bir Hamilton döngüsü olduğunu ispatlar. D12 Algoritmalar ve D14 Hesaplama Karmaşıklığı, Hamilton döngüsü probleminin NP-tam olduğunu ispatlar. C7 Kombinatoryal Optimizasyon, sorunun ağırlıklı biçimi olan gezgin satıcı problemini ele alır. Rastgele çizgeler, en küçük dereceleri 2'ye ulaştığı anda Hamilton çizgesi olur; bu sonuç Pósa'nın döndürmelerinden doğmuştur. Chvátal'ın dayanıklılık üzerine sanısı hâlâ açıktır.

## Başka kitaplar

[@bondy2008, Bölüm 18], kapanışı, Chvátal-Erdős teoremini ve dayanıklılığı ayrıntılı biçimde ele alır. [@west2001, Kısım 7.2], Ore ve Chvátal koşullarını çok sayıda alıştırmayla verir. [@diestel2017, Bölüm 10], Chvátal-Erdős teoremini ve Chvátal'ın derece koşulunu kısa biçimde ispatlar.
