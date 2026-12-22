---
title: "Notlar"
source: content/C6-signal-processing/06-time-frequency/notes.md
source_hash: "7a034a79"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Gabor 1946'da bir sesin zamanda ve frekansta birlikte betimlenmesini istedi ve sinyalleri, alanı $1$ olan hücrelerin bir kafesi üzerindeki Gauss atomlarıyla açtı [@gabor1946]. Wigner dağılımını 1932'de, kuantum sistemlerinin istatistiksel mekaniği için buldu [@wigner1932]. Ville onu 1948'de, analitik sinyalle birlikte, sinyallere getirdi. Biz İngilizce çevirisini kaynak gösteriyoruz [@ville1958]. Hudson'ın teoremi 1974'tendir [@hudson1974].

Duffin ve Schaeffer çatıları 1952'de, harmonik olmayan Fourier serileri üzerine bir makalede tanımladı [@duffinschaeffer1952]. Daubechies, Grossmann ve Meyer 1986'da, @thm:tfrq-painless teoreminin pencereleriyle, onları sinyal analizinin bir aracı yaptı [@daubechiesgrossmannmeyer1986]. Balian 1981'de, Low ise 1985'te alan $1$'deki engeli buldu [@balian1981; @low1985]. Battle'ın ispatı 1988'de yayımlandı [@battle1988].

Griffin ve Lim algoritmalarını 1984'te yayımladı [@griffinlim1984]. Princen ve Bradley 1986'da, komşu blokların ayna terimlerinin birbirini nasıl götürdüğünü gösterdi [@princenbradley1986].

## Buradan nereye

Bölüm 7, uzunluğu sabit olan pencerenin yerine, yüksek frekanslar için kısa, alçak frekanslar için uzun olan birini koyar. Bunlar dalgacıklardır ve iyi ortonormal tabanları vardır. Bölüm 9, bir sinyali az sayıda katsayıyla yazmak için, fazlalığı olan sistemleri bilerek kullanır. Fazın geri kazanılması C4'ün Kısım 12.6'sında geri gelir.

## Başka kitaplar

[@mallat2009, Bölüm 4, 5 ve 8] zaman ve frekans düzlemini, çatıları ve yerel kosinüsleri inceler. [@grochenig2001] konunun matematiği üzerine standart metindir. [@daubechies1992, Bölüm 2-4] taşınmış pencerelerin çatılarını dalgacıkların çatılarıyla karşılaştırır. [@oppenheimschafer2010, Bölüm 10] kayıtların kısa zamanlı dönüşümünü mühendisler için inceler.

Mathlib'de sınırlı bir operatörün eşleniği `ContinuousLinearMap.adjoint` olarak vardır; çatı operatörü bundan kurulur [@mathlib2026].
