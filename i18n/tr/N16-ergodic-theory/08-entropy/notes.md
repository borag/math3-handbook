---
title: "Notlar ve tarihçe"
source: content/N16-ergodic-theory/08-entropy/notes.md
source_hash: "b7458273"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Shannon bir kaynağın entropisini 1948'de, iletiler ve kodlar için tanıttı [@shannon1948]. Kolmogorov onu 1958'de ergodik teoriye getirdi [@kolmogorov1958] ve Sinai 1959'da bütün sistemler için tanımı verdi [@sinai1959]. Abramov formülü de aynı yıldandır [@abramov1959]. Rokhlin'in 1967 tarihli dersleri bu on yılın teorisini anlatır [@rokhlin1967].

McMillan, kelimelerin bilgisi için limit teoremini 1953'te $L^1$ içinde [@mcmillan1953], Breiman 1957'de hemen her yerde ispatladı; ikisi de sonlu alfabeler içindi [@breiman1957]. Chung 1961'de bunu sayılabilir alfabelere genişletti [@chung1961].

Adler, Konheim ve McAndrew 1965'te topolojik entropiyi tanımladı [@adler1965]. Goodwyn 1969'da varyasyon ilkesinin bir yarısını ispatladı [@goodwyn1969]. Dinaburg ve Goodman bunu 1970'te ve 1971'de tamamladı [@dinaburg1970; @goodman1971]. Kısım 8.9'daki kısa ispat Misiurewicz'indir [@misiurewicz1976]. Parry, @def:kse-parry tanımındaki ölçüyü 1964'te buldu [@parry1964].

## Buradan nereye

Bölüm 9, eşit entropinin bir izomorfizma için ne zaman yettiğini sorar. Bölüm 12, amenabl grupların etkilerinin entropisinden söz eder. N27 yörüngeleri bir fonksiyonla ağırlıklandırır ve onun basıncı entropinin yerini alır.

## Başka kitaplar

Walters iki tür entropiyi de varyasyon ilkesini de işler [@walters1982]. Petersen üreteçler ve tanımın arkasındaki düşünceler üzerine daha fazlasını verir [@petersen1983]. Cornfeld, Fomin ve Sinai birçok örnek hesaplar [@cornfeld1982]. Kaynaklar ve kodlar için Cover ve Thomas'ı [@coverthomas2006], tek bir diziden ölçüye giden yol için Shields'i okuyun [@shields1996].

Mathlib'de $\phi$ fonksiyonu `Real.negMulLog`, göreli entropi `InformationTheory.klDiv`, topolojik entropi `Dynamics.coverEntropy` olarak vardır. Orada ölçü koruyan bir sistemin entropisini bulamadık [@mathlib2026].
