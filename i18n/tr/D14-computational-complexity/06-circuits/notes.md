---
title: Notlar
source: content/D14-computational-complexity/06-circuits/notes.md
source_hash: "99ecdd1d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

C. E. Shannon 1949'da anahtarlardan oluşan devreleri saydı [@shannon1949a], O. B. Lupanov da 1958'de kesin sabiti buldu [@lupanov1958]. R. E. Ladner 1975'te devre değeri probleminin $\mathrm{P}$ için tam olduğunu ispatladı [@ladner1975a]. A. Borodin 1977'de derinliği alanla karşılaştırdı [@borodin1977], N. Pippenger ve M. J. Fischer da 1979'da @thm:ckts-from-machines teoremini ispatladı [@pippengerfischer1979].

L. Adleman'ın teoremi 1978'dendir [@adleman1978]. R. M. Karp ve R. J. Lipton tavsiyeyi 1980'de ortaya koydu ve makaleleri A. R. Meyer'in teoremini içerir [@karplipton1980]. R. Kannan çöküşü alt sınırı için 1982'de kullandı [@kannan1982]. Parite için alt sınırlar M. Ajtai'nin [@ajtai1983], M. Furst, J. Saxe ve M. Sipser'ın [@furstsaxesipser1984] ve güçlü biçimiyle J. Håstad'ındır [@hastad1986]. A. A. Razborov 1985'te değillemesiz devreleri ele aldı [@razborov1985]. D. A. Barrington, genişliği $5$ olan programları 1986'da buldu; tam makale 1989'dandır [@barrington1989].

N. Nisan ve A. Wigderson üreteçlerini 1988'de kurdu; tam makale 1994'tendir [@nisanwigderson1994]. R. Impagliazzo ve Wigderson varsayımı 1997'de zayıflattı [@impagliazzowigderson1997]. $3.1$ sabiti, 2022'de J. Li ve T. Yang tarafından elde edildi [@liyang2022].

H. Huang 2019'da, bir Boole fonksiyonunun iki ölçüsünün, duyarlılık ile blok duyarlılığının, birbirinin polinomlarıyla sınırlı olduğunu ispatladı [@huang2019]. Kısa ispatın yeri, Boole fonksiyonları üzerine olan cilttir (D9).

## Buradan nereye

Bölüm 8 devrelerden kuantum bilgisayarları kurar. Bölüm 9, devreler için bir alt sınırın ispatının nasıl olamayacağını sorar. Bölüm 10'da $\mathrm{PSPACE}$ için küçük devreler, @sec:ckts-karp-lipton kısmındaki gibi bir çöküş verir. Bölüm 11, bir kelimenin küçük bir devrenin kabul ettiği bir kelimeye yakın olup olmadığını az soruyla test eder. Devreler ve ispatlar üzerine olan cilt (D24), küçük derinlik için ve değillemesiz devreler için alt sınırları ispatlar.

## Başka kitaplar

[@arora2009, Bölüm 6, 14 ve 23] devreleri, onların alt sınırlarını ve bilinen yöntemlerin sınırlarını ele alır; aynı kitabın Bölüm 20'si ise Nisan ve Wigderson teoremini ispatlar. [@sipser2013, Bölüm 9 ve 10] devreleri ve küçük derinlikli düzgün aileleri tanıtır.
