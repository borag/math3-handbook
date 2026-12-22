---
title: "Notlar"
source: content/D5-coding-theory/04-bounds/notes.md
source_hash: "039fe17d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

R. C. Singleton, olası en büyük uzaklığı taşıyan kodları 1964'te inceledi [@singleton1964] ve sınır onun adını taşır. Sınır daha eskidir: Y. Komamiya'da 1953'te, D. D. Joshi'de 1958'de vardı. E. N. Gilbert'in 1952 tarihli makalesinde [@gilbert1952], ikili kodlar için iki sınır tek bir teoremdedir. Üst sınırı R. W. Hamming'e atfeder. Alt sınırı, kelimeleri birbiri ardına seçerek ispatlar. R. R. Varshamov'un doğrusal kodlar üzerine makalesi 1957'de çıktı [@varshamov1957]. M. Plotkin'in sınırı 1951'de Pennsylvania Üniversitesi'nin bir raporundaydı ve Plotkin onu 1960'ta yayımladı [@plotkin1960].

P. Elias, @prop:cbd-elias önermesinin sınırını 1960 dolaylarında buldu ve yayımlamadı; L. A. Bassalygo onu 1965'te yayımladı. R. J. McEliece, E. R. Rodemich, H. Rumsey ve L. R. Welch, @eq:cbd-mrrw eşitsizliğini 1977'de, $\delta < 0.273$ için daha iyi olan ikinci bir sınırla birlikte ispatladı [@mceliece1977]. Neredeyse elli yıl boyunca bunlar, uzun ikili kodlar için bilinen en iyi üst sınırlardı. Ağustos 2026'da, 0 ile $1/2$ arasındaki her $\delta$ için, küçük bir miktar iyileştirildiler [@barg2026].

B. Segre 1955'te, projektif uzaylardaki yayların diliyle, bir MDS kodunun ne kadar uzun olabileceğini sordu. S. Ball, sanıyı asal cisimler için 2012'de ispatladı [@ball2012]. 2026 tarihli ön baskılar, bütün çift $q$ sayıları için ve $p \ge 5$ asallarının bütün kuvvetleri için ispatlar duyuruyor. Bunları kontrol etmedik.

J. Justesen'in kodları 1972'den [@justesen1972], Tsfasman, Vlăduţ ve Zink'in kodları 1982'dendir [@tsfasman1982]. T. Jiang ve A. Vardy, ikili kodlar için Gilbert-Varshamov sınırını $d \le 0.499 n$ için, $\log_2 V_2(n, d - 1)$ ile orantılı bir çarpanla iyileştirdi [@jiang2004]. Bu, $1 - h(\delta)$ eğrisini değiştirmez.

## Buradan nereye

Bölüm 7, birer MDS kodu olan Reed-Solomon kodlarını kurar ve Kısım 7.6 Justesen'in kodlarını kurar. Bölüm 9, Plotkin sınırında eşitliği sağlayan kodlar bulur. Bölüm 10'da doğrusal programlama sınırı vardır ve Bölüm 13, Elias-Bassalygo sınırını ispatlar.

## Başka kitaplar

[@macwilliams1977, Bölüm 17] sınırlar hakkındadır ve bir ekinde bilinen en iyi kodların tabloları vardır. [@roth2006, Bölüm 4], Singleton, Hamming ve Gilbert-Varshamov sınırlarını Shannon teoremiyle birlikte işler. [@vanlint1999, Bölüm 5] Gilbert sınırıyla başlar, sonra üst sınırları işler. [@huffmanpless2003, Bölüm 2] sınırlar üzerine uzun bir bölümdür; asimptotik sınırlar sondadır.
