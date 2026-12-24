---
title: Notlar
source: content/D12-algorithms/08-dynamic-programming/notes.md
source_hash: "449d6c52"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

R. Bellman, dinamik programlamayı 1950'lerin başında RAND Corporation'da geliştirdi. 1954 tarihli derlemesi, çok aşamalı karar süreçlerinin ve bunların fonksiyonel denklemlerinin teorisini ortaya koyar [@bellman1954]. 1957 tarihli kitabı optimallik ilkesini ifade eder [@bellman1957]. 1958'de aynı fonksiyonel denklemi bir ağdaki en kısa yollara uyguladı [@bellman1958]. 1962'de Bellman ve ondan bağımsız olarak M. Held ile R. M. Karp, gezgin satıcı problemi için alt kümeler üzerinde tanımlı tabloyu verdiler [@bellman1962; @held1962].

V. I. Levenshtein, 1965'te simgelerin eklenmesi, silinmesi ve ters çevrilmesinden oluşan uzaklığı, bu tür hataları düzelten kodlar için tanımladı [@levenshtein1966]. S. B. Needleman ve C. D. Wunsch, 1970'te iki proteinin amino asit dizilerini, önekleri üzerinde tanımlı bir tabloyla hizaladılar [@needleman1970]. R. A. Wagner ve M. J. Fischer, 1974'te düzenleme uzaklığı tablosunu ve izlerle yapılan ispatını verdiler [@wagner1974]. D. S. Hirschberg, 1975'te en uzun ortak alt dizi için gereken belleği doğrusala indirdi [@hirschberg1975]. D. E. Knuth, 1971'te optimal ikili arama ağaçları için tabloyu ve onu $O(n^2)$ adıma indiren monoton kökleri buldu [@knuth1971].

## Buradan nereye

Bölüm 9 en büyük akışları bulur. Orada artırıcı yollar bir tablodan değil, bir aramadan gelir. Bölüm 10 dizgi eşleme yapar ve oradaki otomatlar, @sec:dyp-sequences içindeki gibi önekler üzerinde tanımlı tablolardır. Bölüm 12, alt küme toplamı, sırt çantası problemi ve gezgin satıcı problemi için NP-tamlığı ya da NP-zorluğu ispatlar. Bu yüzden bu bölümdeki sözde polinom ve üstel tablolar beklenen biçimdedir. Bölüm 6 en kısa yolları daha derinlemesine ele alır. D15 Rastgele Algoritmalar, C7 Kombinatoryal Optimizasyon ve D25 ise sırt çantası probleminin ve gezgin satıcı probleminin yaklaşık çözümlerini ele alır. N3, düzenleme uzaklığını bir metriğin örneği olarak inceler.

## Başka kitaplar

J. Kleinberg ve É. Tardos [@kleinberg2006, Bölüm 6], dinamik programlamayı ağırlıklı aralık çizelgelemeden başlayarak kurar. Ayrıca parçalı en küçük kareler, sırt çantası, Hirschberg yöntemiyle dizi hizalama ve Bellman-Ford konularını işler. T. H. Cormen, C. E. Leiserson, R. L. Rivest ve C. Stein [@cormen2022, Bölüm 14], çubuk kesmeyi, matris zincirlerini, en uzun ortak alt diziyi ve optimal ikili arama ağaçlarını ele alır. Optimal alt yapı üzerine genel bir tartışma da yapar.
