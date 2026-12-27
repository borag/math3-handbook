---
title: Notlar
source: content/D7-extremal-combinatorics/07-sunflowers/notes.md
source_hash: "edea77cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

P. Erdős ve R. Rado teoremlerini 1960'ta ispatladılar ve delta sistemi adını kullandılar [@erdosrado1960]. H. Abbott, D. Hanson ve N. Sauer, çarpımlar ve kopyalarla elde edilen alt sınırları 1972'de derlediler [@abbott1972]. $f_3(3) = 20$ değeri daha eskidir [@abbottgardner1969].

P. Frankl, 1970'lerde ve 1980'lerde, kısmen Z. Füredi ile birlikte, kesişimleri üzerine koşullar konan aileler için delta sistemlerini kullandı [@franklfuredi1985]. $[n]$ kümesinin bütün alt kümeleri için olan soru, Erdős ve Szemerédi'nin makalesinden gelir [@erdosszemeredi1978].

Birleşime kapalı kümeler sanısının entropi yönteminden önceki tarihini H. Bruhn ve O. Schaudt anlatır [@bruhnschaudt2015]. J. Gilmer'ın ön baskısı 16 Kasım 2022 tarihlidir [@gilmer2022]. $\psi$ sabitini içeren ve burada kaynak gösterdiğimiz iki ön baskı, Chase ve Lovett'in ön baskısı ile Alweiss, Huang ve Sellke'nin ön baskısı, bir hafta içinde bunu izledi. İkincisi artık bir dergi makalesidir [@alweisshuang2024]. Bu makale tek değişkenli eşitsizliği kısmen bilgisayarla denetler. R. Boppana, 2023 tarihli bir ön baskıda kalkülüs kullanan ve bilgisayar kullanmayan bir ispat verdi [@boppana2023]. Bizim @lem:sunf-entropy-inequality için verdiğimiz ispat da aynı anlayışla türevlerin sıfırlarını sayar.

## Buradan nereye

Bölüm 9, $[n]$ kümesinin alt kümelerinden oluşan ve üç taç yapraklı ayçiçeği içermeyen aileleri polinom yöntemiyle sınırlar (@thm:capm-naslund-sawin). D5, $h$ fonksiyonunu ve kodları inceler. P5 ise entropiye büyük sapmalar teorisinde bir yer verir.

## Başka kitaplar

Jukna, ayçiçeklerini devrelere uygulamalarıyla birlikte ele alır; kitabında kombinatorikte entropi üzerine bir bölüm de vardır [@jukna2011]. Entropi hakkında daha fazlası için Cover ve Thomas'a bakın [@coverthomas2006].

Mathlib'de doğal logaritmalarla tanımlanan `Real.binEntropy` fonksiyonu vardır ve `Real.binEntropy_le_log_two`, $h \le 1$ sınırının bu ölçekteki hâlidir [@mathlib2026]. Bulabildiğimiz kadarıyla Mathlib'de ne Erdős ve Rado'nun sınırı ne de Gilmer'ın teoremi vardır.
