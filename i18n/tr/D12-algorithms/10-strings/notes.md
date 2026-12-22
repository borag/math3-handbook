---
title: Notlar
source: content/D12-algorithms/10-strings/notes.md
source_hash: "fefe7d99"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

D. E. Knuth, J. H. Morris ve V. R. Pratt, @sec:str-kmp kısmındaki doğrusal eşleyiciyi 1977'de birlikte yayımladı [@knuthmorrispratt1977]. Morris bu eşleyiciyi bir metin düzenleyicisi yazarken bulmuştu. Knuth ve Pratt ise onu bağımsız olarak, otomatlarla ilgili bir sonuçtan yola çıkarak buldu. N. J. Fine ve H. S. Wilf, iki periyoda ilişkin teoremlerini 1965'te diziler ve gerçek değişkenli fonksiyonlar için ispatladı [@fine1965]. P. Weiner, sonek ağacını 1973'te doğrusal zamanda kurdu [@weiner1973]. K. S. Booth, bir kelimenin en küçük dönmesini 1980'de önek fonksiyonuyla buldu [@booth1980].

R. M. Karp ve M. O. Rabin, parmak izi yöntemini 1987'de yayımladı [@karp1987]. Onlar asalı rastgele seçer; @sec:str-rabin-karp kısmında ise taban rastgele seçilir. U. Manber ve G. Myers, sonek dizisini sonek ağacından daha az bellek kullanan bir dizin olarak tanıttı [@manber1993]. T. Kasai ve arkadaşları, lcp dizisini 2001'de doğrusal zamanda hesapladı [@kasai2001]. J. Kärkkäinen, P. Sanders ve S. Burkhardt, soneklerin üçte ikisi üzerinde özyineleme yaparak sonek dizisini doğrusal zamanda kurdu [@karkkainen2006].

## Buradan nereye

Bölüm 11, problemlerin girdilerini bir alfabe üzerindeki dizgiler olarak yazar ve büyüklüklerini harf sayısıyla ölçer. D15 Rastgele Algoritmalar, parmak izlerini rastgele seçimlerin başka kullanımlarıyla birlikte ele alır ve her zaman doğru olan yöntemleri büyük olasılıkla doğru olanlarla karşılaştırır. @sec:str-kmp kısmındaki otomat bir sonlu otomattır. D2 ve F5 Hesaplanabilirlik bu makineleri ve kabul ettikleri dilleri inceler.

## Başka kitaplar

T. H. Cormen, C. E. Leiserson, R. L. Rivest ve C. Stein [@cormen2022, Bölüm 32], saf eşleyiciyi, Rabin-Karp'ı, bir örüntü için otomatı, Knuth-Morris-Pratt'ı ve sonek dizilerini ele alır. D. Gusfield [@gusfield1997], kesin eşlemeyi, sonek ağaçlarını ve kullanımlarını, ayrıca biyolojide dizilerin hizalanmasını ele alır.
