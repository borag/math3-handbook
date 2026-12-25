---
title: Notlar
source: content/D14-computational-complexity/03-space-complexity/notes.md
source_hash: "fa30c061"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

R. E. Stearns, J. Hartmanis ve P. M. Lewis 1965'te bellek sınıflarını tanımladı ve bunlar için bir hiyerarşi teoremi ispatladı [@stearnshartmanislewis1965]. S.-Y. Kuroda, belleği girdi kadar uzun olan nondeterministik makineleri inceledi [@kuroda1964]. Bunların deterministik olanlardan daha güçlü olup olmadığını ve kümelerinin tümleyen altında kapalı olup olmadığını sordu. İkinci soru yirmi yıldan uzun bir süre açık kaldı. N. Immerman [@immerman1988] ve o sırada Bratislava'da öğrenci olan R. Szelepcsényi [@szelepcsenyi1988] bu soruyu 1987'de aynı yöntemle yanıtladı. Birinci soru, $\mathrm{SPACE}(n) = \mathrm{NSPACE}(n)$ olup olmadığı sorusudur ve 24 Aralık 2026'da açıktı.

A. R. Meyer ve L. J. Stockmeyer 1972'de, kare alma içeren ifadelerin üstel alan gerektirdiğini gösterdi [@meyerstockmeyer1972]. 1973'te TQBF'nin polinom alan için tam olduğunu ispatladılar [@stockmeyermeyer1973]. T. J. Schaefer başka PSPACE-tam problemler bulmak için oyunları kullandı [@schaefer1978] ve coğrafya oyunu bunlardan biridir.

Dolu olan ama yine de işe yarayan bir bellek fikrini 2014'te H. Buhrman ve başkaları kesin biçimde ortaya koydu [@buhrman2014]. Bu fikrin kökleri M. Ben-Or ve R. Cleve'in üç yazmaçlı programlarındadır [@benorcleve1992]. J. Cook ve I. Mertz bu fikri 2024'te ağaçlar için kullandı [@cookmertz2024], R. Williams da bir yıl sonra onların teoremini kullandı [@williams2025].

## Buradan nereye

Bölüm 4, hamle sayısı sabit olan oyunları inceler. Bölüm 9, hangi ispatların bir kâhinle de geçerli kaldığını sorar. Bölüm 10, niceleyicili bir formülün doğruluğu için yeni türden bir ispat verir: polinom zamanı olan bir doğrulayıcıyla yapılan bir konuşma.

## Başka kitaplar

[@arora2009, Bölüm 4] ve [@sipser2013, Bölüm 8], @sec:spcx-classes ile @sec:spcx-games arasındaki kısımları ele alır. @sec:spcx-tree ve @sec:spcx-williams için önce kısa makaleyi [@goldreich2025], sonra [@williams2025] kaynağını okuyun.
