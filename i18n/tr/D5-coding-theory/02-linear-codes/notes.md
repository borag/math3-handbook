---
title: "Notlar"
source: content/D5-coding-theory/02-linear-codes/notes.md
source_hash: "8445b72f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hamming'in 1950 tarihli makalesi bir kodu daha o zaman parite denetimleriyle betimler ve hatanın yerini, başarısız olan denetimlerden okur [@hamming1950]. D. Slepian 1956'da ikili doğrusal kodları $\mathbb{F}_2^n$'nin alt grupları olarak inceledi ve onlara grup alfabeleri dedi [@slepian1956]. Standart dizilimi kullandı ve onun ikili simetrik kanal için en iyi çözücüyü verdiğini ispatladı.

E. R. Berlekamp, R. J. McEliece ve H. C. A. van Tilborg, doğrusal kodların çözülmesinin NP-zor olduğunu 1978'de ispatladı [@berlekamp1978]. Üç boyutlu eşlemeden yola çıkarlar; bu, R. M. Karp'ın listesindeki bir problemdir [@karp1972]. McEliece'in aynı yıla ait şifreleme sistemi, bilerek eklenmiş 50 hatayla, uzunluğu 1024 olan gizli bir Goppa kodu kullanır [@mceliece1978].

## Buradan nereye

Bölüm 3, denetim matrisinin sütunları, katları farkıyla, sıfırdan farklı bütün sütunlar olan kodları ve uzunluğu 24 olan öz-dual Golay kodunu inceler. Bölüm 4, iyi doğrusal kodların var olduğunu ispatlamak için @sec:lcod-counting kısmındaki iki rastgele modeli kullanır.

## Başka kitaplar

[@vanlint1999, Bölüm 3] ve [@roth2006, Bölüm 2] doğrusal kodları aynı adımlarla işler. [@macwilliams1977, Bölüm 1] standart dizilim hakkında daha çok şey içerir. [@huffmanpless2003, Bölüm 1] denklik ve öz-dual kodlar hakkında daha çok şey söyler.
