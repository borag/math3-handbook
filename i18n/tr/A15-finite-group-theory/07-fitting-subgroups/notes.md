---
title: "Notlar"
source: content/A15-finite-group-theory/07-fitting-subgroups/notes.md
source_hash: "ef8edee2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Fitting'in sonlu gruplar üzerine uzun makalesi 1938'de çıktı [@fitting1938]. Bu makalede nilpotent iki normal alt grubun çarpımının nilpotent olduğunu gösterir. En büyük nilpotent normal alt grup bugün onun adını taşır.

Wielandt altnormal alt grupları 1939'da “nachinvariante Untergruppen” adıyla inceledi [@wielandt1939]. Grubun bir bileşim serisi varsa bunların kesişim ve birleşim altında kapalı olduğunu ispatladı. Baer teoremi, Engel elemanları üzerine 1957 tarihli bir makaledendir [@baer1957]. Alperin ve Lyons 1971'de iki sayfalık bir ispat verdi [@alperinlyons1971].

Hall ve Higman lemmalarına, Burnside'ın bir sorusu için gerek duydu: üreteç sayısı ve üssü verilen sonlu bir grup ne kadar büyüktür [@hallhigman1956]? $F^*(G)$ grubu, Bender'in Sylow 2-alt grupları değişmeli olan gruplar üzerine 1970 tarihli bir makalesinden gelir [@bender1970].

Sylvester sintematik totalleri 1844'te saydı [@sylvester1844]. $n \ne 6$ için $S_n$'nin dış otomorfizmasının olmaması genellikle Hölder'in 1895 tarihli bir makalesine atfedilir [@holder1895a]. Janusz ve Rotman, $S_6$'nın dış otomorfizmasının kısa ve modern bir anlatımını verir [@janusz1982].

## Buradan nereye

Bölüm 10, basit bir grubun $T^k$ kuvvetlerini ilkel permütasyon gruplarının kaideleri olarak kullanır. Bölüm 11'in konusu olan sonlu basit grupların sınıflandırılmasında, bir involüsyonun merkezleyeninin $F^*$'ına bakılır. Orada bir bileşen, bilinen bir basit grubun ilk izidir.

## Başka kitaplar

Isaacs altnormal alt grupları ve Baer teoremini erken, bileşenleri çok daha sonra ele alır [@isaacs2008, Bölüm 2 ve 9]. Kurzweil ve Stellmacher'de altnormal alt gruplar ve bileşenler aynı bölümdedir [@kurzweil2004, Bölüm 6]. Aschbacher'de, sınıflandırmayı göz önünde tutan, $F^*(G)$ üzerine bir bölüm vardır [@aschbacher2000, Bölüm 11].

Mathlib'de altnormal alt gruplar `Subgroup.IsSubnormal` olarak, kesişimler, görüntüler ve ters görüntülerle birlikte vardır [@mathlib2026]. Orada ne Fitting alt grubu, ne bileşenler ne de $p$-çözülebilir gruplar bulduk.
