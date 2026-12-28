---
title: Notlar
source: content/F9-forcing/10-measurable-cardinals/notes.md
source_hash: "4e0c8842"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Kısım 10.1'deki soru Stefan Banach'a aittir. Stanisław Ulam'ın 1930 tarihli makalesi bu soruyla başlar ve soruyu $\omega_1$ için yanıtlayan matrisi içerir [@ulam1930]. İlk erişilemez kardinalin ölçülebilir olup olamayacağını uzun süre kimse bilmiyordu. Yanıt, sonsuz uzunluktaki formüllerin mantığından, William Hanf'ın [@hanf1964] ve H. Jerome Keisler ile Alfred Tarski'nin [@keislertarski1964] çalışmalarında geldi. Kısım 10.5'teki ispat modern ispattır.

Dana Scott 1961'de bütün evrenin ultrakuvvetini aldı [@scott1961]. Haim Gaifman kümeler teorisinin modellerinin gömmelerini ve bunların yinelemelerini inceledi [@gaifman1974]. Frederick Rowbottom bölüntü teoremini ispatladı ve ölçülebilir bir kardinal varsa $\mathbf{L}$'nin yalnızca sayılabilir sayıda gerçek sayısı olduğunu gösterdi [@rowbottom1971]. Jack Silver $\mathbf{L}$ için ayırt edilemezleri buldu [@silver1971]. Küçük zorlama üzerine teorem Azriel Lévy ve Robert Solovay'a [@levysolovay1967], merdivenin tepesindeki duvar ise Kenneth Kunen'a aittir [@kunen1971]. Daha yeni iki konu, W. Hugh Woodin'in Ultimate L'si [@woodin2017] ve Gabriel Goldberg'in ultrakuvvetleri birbiriyle karşılaştıran Ultrakuvvet Aksiyomu'dur [@goldberg2022].

## Buradan nereye

Kısım 11.9, analitik oyunların belirlenmiş olduğunu göstermek için normal ultrafiltreyi ve Kısım 10.3'teki bölüntü teoremini kullanır. F16 cildi $0^\#$'ı, ölçülebilir kardinalli iç modelleri ve bunların üstündeki kardinalleri ele alır. O zaman @exr:msbl-l-of-u ilk adımdır.

## Başka kitaplar

[@kanamori2003, Kısım 2, 5 ve 7-9] kitabı büyük kardinaller üzerine standart metindir ve onların tarihini de anlatır. [@jech2003, Bölüm 10, 17 ve 18] bölümleri ölçülebilir kardinalleri, ultrakuvvetleri ve $0^\#$'ı ele alır.

Mathlib'de ultrafiltreler `Ultrafilter`, $\kappa$'dan az sayıda kümenin kesişimi altında kapalı filtreler `CardinalInterFilter`, erişilemez kardinaller de `Cardinal.IsInaccessible` adıyla vardır [@mathlib2026]. Dolayısıyla ölçülebilir kardinalin tanımı orada tek satırda ifade edilebilir. Mathlib'de ölçülebilir kardinallere ve Scott'ın bir teoremine rastlamadık.
