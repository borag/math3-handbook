---
title: "Notlar"
source: content/D5-coding-theory/08-berlekamp-welch/notes.md
source_hash: "81219d54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

W. W. Peterson 1960'ta ikili BCH kodları için ilk çözücüyü, sendromlardaki doğrusal denklemlerle verdi [@peterson1960]. D. Gorenstein ve N. Zierler onu 1961'de daha büyük alfabelere genişletti [@gorensteinzierler1961]. G. D. Forney 1965'te hata değerlerinin hesaplanmasını iyileştirdi ve silintileri ekledi [@forney1965]. E. R. Berlekamp'ın 1968 tarihli kitabı onun yinelemeli algoritmasını içerir [@berlekamp1968]. J. L. Massey 1969'da bunun, herhangi bir sonlu dizi için en kısa kaydırma yazmacını bulduğunu gösterdi [@massey1969]. Y. Sugiyama ve ortak yazarları 1975'te anahtar denklemi, Goppa kodları için, Öklid algoritmasıyla çözdü [@sugiyama1975].

L. R. Welch ve Berlekamp 1983'te sendromsuz bir çözücü için patent başvurusu yaptı. Patent 1986'da 4,633,470 numaralı ABD patenti olarak verildi. $E$ ve $N$ polinomlarıyla olan kısa biçim, P. Gemmell ve M. Sudan'ı izler [@gemmellsudan1992].

## Buradan nereye

Bölüm 13, Kısım 8.2'deki denklemlerden yola çıkar ve en küçük uzaklığın yarısının ötesinde çözer. Doğrusal karmaşıklık, bir bit akışının ne kadar kolay tahmin edilebileceğini de ölçer, çünkü $2L$ terim yeter.

## Başka kitaplar

[@roth2006] çözücüleri genelleştirilmiş Reed-Solomon kodları için, [@macwilliams1977] ise BCH kodları için türetir.
