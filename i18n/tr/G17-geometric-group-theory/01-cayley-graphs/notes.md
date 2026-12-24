---
title: Notlar
source: content/G17-geometric-group-theory/01-cayley-graphs/notes.md
source_hash: "a42d482b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Cayley 1878'de sonlu bir grubun çizgesini, her üreteç için bir tür çizgi kullanarak çizdi [@cayley1878]. Dehn bu çizgeyi sonsuz gruplar için kullandı. 1911'de üreteçleri ve bağıntıları olan gruplar için kelime problemini ortaya koydu [@dehn1911]. Novikov 1955'te, Boone 1959'da kelime problemi çözülemez olan sonlu sunumlar verdi [@novikov1955; @boone1959]. Sabidussi 1958'de Cayley çizgelerini simetrilerinden tanıdı [@sabidussi1958].

Malcev 1940'ta sonlu üreteçli matris gruplarının rezidüel sonlu ve Hopf özellikli olduğunu ispatladı [@malcev1940]. Onun akıl yürütmesi @thm:wmet-malcev sonucunu verir. Hopf, Hopf özellikli olmayan sonlu üreteçli bir grup olup olmadığını sormuştu. İlk örnekler, B. H. Neumann'ın ve Higman'ın örnekleri, 1950 civarında ortaya çıktı. 1962'de Baumslag ve Solitar tek bir bağıntı sözcüğü olan örnekler buldu [@baumslagsolitar1962]. @thm:wmet-mckinsey içindeki iki arama yöntemi sık sık McKinsey'e atfedilir. McKinsey bu yöntemi 1943'te cebir sınıfları için kullandı [@mckinsey1943]. Gruplar için yöntemi 1960'larda Dyson ve Mostowski yazıya döktü. Linton ve Nyberg-Brodda bu tarihi kaynaklarıyla anlatır [@lintonnybergbrodda2025, Bölüm 1].

## Buradan nereye

Bölüm 2, iki kelime metriğinin sınırlı oranının yerine kuazi izometriyi koyar. Bölüm 3 $b(n)$'nin büyümesini, Bölüm 4 ise Dehn fonksiyonu doğrusal olan grupları inceler. Bölüm 6, $L_2$'nin sonlu sunumlu olmadığını gösterir ve bütün $BS(m, n)$ grupları için normal biçimler bulur. Bölüm 11'de Cayley kompleksinin diskleri küplere dönüşür. @thm:wmet-word-problem sonucunun arkasındaki hesaplanabilir fonksiyonlar teorisi F5'tedir. G12 ise matris elemanları gerçek sayı olan Heisenberg grubunu ele alır.

## Başka kitaplar

Löh üreteçleri, Cayley çizgelerini ve kuazi izometriyi birçok alıştırmayla işler [@loh2017, Bölüm 2, 3 ve 5]. Druţu ve Kapovich sonlu sunumları, alanları ve rezidüel sonluluğu, ardından bozulmayı ele alır [@drutukapovich2018, Bölüm 7 ve 8]. Bridson ve Haefliger, uzaylar üzerinde etki eden gruplar için Cayley kompleksini ve Dehn fonksiyonunu kullanır [@bridsonhaefliger1999, Bölüm I.8].

Mathlib'de [@mathlib2026] basit Cayley çizgesi `SimpleGraph.mulCayley` adını taşır. Sonlu sunumlu gruplar `Group.IsFinitelyPresented`, rezidüel sonlu gruplar `Group.ResiduallyFinite` adıyla yer alır. @thm:wmet-finite-index içindeki madde 1, `Subgroup.fg_of_index_ne_zero` adını taşır. `Subgroup.Commensurable` bağıntısı bir grubun iki alt grubunu karşılaştırır, bu yüzden @def:wmet-commensurable ile verilen tanımdan daha dardır. Kelime uzunluğu `Group.Generators.wordLength` adını taşır ve `Group.Generators.normedGroup` kelime metriğini verir. Orada Cayley kompleksi, Dehn fonksiyonu ya da Hopf özellikli grup bulamadık.
