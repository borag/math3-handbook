---
title: Notlar
source: content/N10-dynamical-systems/04-structural-stability/notes.md
source_hash: "aaa32e81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Andronov ve Pontryagin, yapısal kararlılığı 1937'de “kaba sistemler” adıyla ortaya koydu [@andronov1937]. Andronov radyo mühendisliğindeki osilatörler üzerinde çalışıyordu ve faz portrelerine bir fizikçinin güvenebileceği modelleri istiyordu. Notları, bir daire üzerindeki akış için koşulları belirtiyordu: hiperbolik denge noktaları ve çevrimler olacak, eyerden eyere giden hiçbir yörünge olmayacaktı. Peixoto teoremi kompakt yönlendirilebilir yüzeyler üzerinde, kararlı alanların yoğunluğuyla birlikte 1962'de ispatladı [@peixoto1962]; @thm:sst-peixoto teoreminin içeriği budur.

Smale başlangıçta, yüzeylerde olduğu gibi, Morse-Smale sistemlerinin her boyutta yoğun olacağını umuyordu. Onun at nalı, kararlı bir difeomorfizmanın sonsuz sayıda periyodik noktası olabileceğini gösterdi. Kedi dönüşümü ise periyodik noktaları yoğun olan kararlı bir örnek verdi. Anosov 1967'de, her noktada hiperbolik olan her difeomorfizmanın ve akışın yapısal kararlı olduğunu ve negatif eğrilikteki geodezik akışların bu türden olduğunu ispatladı [@anosov1967]. Arnold ve Avez, bir kedi resmiyle tor otomorfizmasını standart örnek hâline getirdi [@arnoldavez1968]. Smale'in 1967 tarihli tarama makalesi [@smale1967] hiperbolik dinamiğin programını belirledi. Palis ve Smale 1970'te Morse-Smale sistemlerinin kararlılığını ispatladı [@palis1970], Shub ise 1969'da genişleyen dönüşümlerin kararlı olduğunu ispatladı [@shub1969].

## Buradan nereye

Bölüm 5, kararlılığın bozulduğu yerde ne olduğunu inceler. Bir dönüşüm ailesinde ya da akış ailesinde, sistemin kararlı olmadığı parametreler çatallanma değerleridir ve @fig:sst-persistence içindeki katlanma, eyer-düğüm çatallanmasıdır. @sec:sst-expanding kısmındaki genişleyen dönüşümler ikili basamaklarıyla kodlanır; Bölüm 8 bu kodlamayı sembolik dinamiğe dönüştürür. Bölüm 9, transversal bir homoklinik nokta yakınındaki bir at nalının, çevresindeki sistem Morse-Smale olmasa da, yapısal kararlı olduğunu gösterir. Kedi dönüşümünün periyodik noktalarının yoğunluğu ve ekspansifliği, Bölüm 10'da kaosun belirtileri olarak geri döner.

## Başka kitaplar

[@palis1982, Bölüm 4], Morse-Smale sistemlerinin yapısal kararlı olduğunu ve yüzeylerde yoğun olduklarını ispatlar. Bu da Peixoto teoremini verir. [@guckenheimer1983, Kısım 1.7], düzlemdeki akışlar için yapısal kararlılığı ve jenerikliği Peixoto teoremiyle birlikte ele alır.

Mathlib'de yapısal kararlılık, Morse-Smale sistemleri ve genişleyen dönüşümler yoktur [@mathlib2026]. Tam sayı matrisleri ve determinantları vardır; @exr:sst-lean bunları kedi matrisi için kullanır. Toplamsal çember `AddCircle` de vardır; @sec:sst-expanding kısmındaki dönüşümler onun üzerinde tanımlıdır.
