---
title: "Notlar"
source: content/A10-homological-algebra/08-spectral-sequences/notes.md
source_hash: "b2098e7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Leray, sürekli bir dönüşümün kohomolojisini incelemek için demetleri ve spektral dizileri birlikte, İkinci Dünya Savaşı'nın sonunda buldu. Bunları 1946 tarihli notlarda duyurdu; bunların ilki [@leray1946] demetleri, bir sonraki ise spektral diziyi tanıtır. Aynı yıl Lyndon, bir normal alt grubu olan bir grubun kohomolojisi üzerine tezinde ana özellikleri bağımsız olarak buldu. Koszul 1947'de, Cartan'ın bir önerisi üzerine, cebirin yalnızca filtrelenmiş bir kompleksi gerektirdiğini gördü. Serre'in lifli uzayların homolojisi üzerine 1951 tarihli tezi, yöntemin ne kadar çok şey yapabildiğini gösterdi. Bu bilgilerde [@weibel1999] kaynağını izliyoruz. Ad da yavaş yerleşti. Koszul bir homolojiler dizisinden söz etti ve *suite spectrale* adı Serre'indir [@mccleary1999]. Leray'in 1950 tarihli bir makalesinin başlığında hâlâ *anneau spectral* vardır.

Massey tam çiftleri 1952'de tanımladı [@massey1952]. Zeeman bir karşılaştırma teoremi ispatladı [@zeeman1957]. Sonsuz sayıda katmanı olan spektral diziler limitlerde özen ister. Boardman'ın koşullu yakınsama üzerine makalesi 1981'den beri ön baskı olarak elden ele dolaştı ve 1999'da yayımlandı [@boardman1999].

## Buradan nereye

Bölüm 9, filtrelenmiş bir kompleksin sayfalarını doğrudan kurar ve bunların çiftin sayfalarıyla uyuştuğunu gösterir. O zaman bir çift kompleksin iki filtrasyonu iki spektral dizi verir. Çift kompleks örneğin birinci bölgede ise bunların limiti aynıdır. Bölüm 10'da iki funktörün bileşkesi için Grothendieck'in spektral dizisi vardır. Planlanan G10 cildi (Homotopi Teorisi), bir fibrasyon için Serre'in spektral dizisini kullanır ve orada @sec:spsq-extension kısmının çarpımları diferansiyelleri bulmaya yardım eder.

Mathlib'de [@mathlib2026], her $r \geq r_0$ için bir sayfası ve veri olarak @eq:spsq-next-page izomorfizmaları olan `CategoryTheory.SpectralSequence` yapısı vardır. `CohomologicalSpectralSequence` ve `E₂CohomologicalSpectralSequence`, @eq:spsq-bidegree içindeki çift dereceleri sabitler. Mathlib böyle dizileri, bütün $F^pC/F^{p'}C$ bölüm komplekslerinin kohomolojisini içeren *spektral nesneler*inden kurar. Orada tam çift bulamadık.

## Başka kitaplar

[@weibel1994] kaynağında spektral diziler üzerine, çok alıştırmalı bir bölüm vardır ve sınırsız dizilerin yakınsamasını da ele alır. [@mccleary2001] bütünüyle bu konu üzerine bir kitaptır ve merkezinde topolojinin spektral dizileri vardır. [@cartaneilenberg1956] homolojik cebiri bir konu olarak kurdu ve son bölümleri spektral dizileri ele alır.
