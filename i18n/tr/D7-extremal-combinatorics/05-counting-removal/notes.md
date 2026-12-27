---
title: Notlar
source: content/D7-extremal-combinatorics/05-counting-removal/notes.md
source_hash: "d082d5a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

I. Z. Ruzsa ve E. Szemerédi, altı nokta ve üç üçlü üzerine olan teoremi 1978 tarihli bir makalede ispatladı [@ruzsaszemeredi1978]. Soru, $f(n; v, e)$ fonksiyonunu genel olarak soran W. G. Brown, P. Erdős ve V. T. Sós'tan geldi. Üçgenler için çıkarma lemması bu çalışmanın içinde yer alır ve kendi başına daha sonra ifade edilmiştir. 1986'da P. Erdős, P. Frankl ve V. Rödl, $n$ köşeli ve $H$ içermeyen bir çizgenin, $r = \chi(H)$ olmak üzere, $K_r$'nin bütün kopyalarını $o(n^2)$ ayrıtın silinmesinden sonra yitirdiğini ispatladı [@erdosfranklrodl1986]. D. Conlon ve J. Fox'un derleme makalesi, her $H$ çizgesi için ilk ifadeyi 1994'e tarihlendirir [@conlonfox2013]. Z. Füredi bu teoremi, çapı 2 olan en büyük minimal çizgeleri bulmak için kullandı [@furedi1992].

K. F. Roth, aritmetik dizi oluşturan üç terim üzerine olan teoremini 1953'te ispatladı [@roth1953]. M. Ajtai ve Szemerédi köşeler teoremini 1974'te, Szemerédi teoremini kullanan bir ispatla buldu. @sec:rmvl-corners kısmındaki kısa ispatı J. Solymosi verdi [@solymosi2003]. F. A. Behrend'in aritmetik dizi içermeyen büyük kümeleri 1946'dandır [@behrend1946].

M. Simonovits, kritik ayrıtlar üzerine olan teoremi, bizim de kullandığımız en küçük derece yöntemiyle, ekstremal çizgeler üzerine 1968'den başlayan çalışmalarında ispatladı [@simonovits1968; @simonovits1974].

## Buradan nereye

Bölüm 11, yoğun çizge dizilerini ve bunların limitlerini inceler. Orada bir sayma lemması, birbirine yakın çizgelerde küçük alt çizgelerin yoğunluklarının neredeyse aynı olduğunu söyler. D8 Toplamsal Kombinatorik aritmetik dizilerle devam eder: Roth teoreminin Fourier analizi ile ispatını, Behrend'in kümelerini ve daha uzun aritmetik dizileri içerir.

## Başka kitaplar

Y. Zhao'nun kitabı [@zhao2023, Bölüm 2] düzenlilik lemmasını uygulamalarıyla birlikte aynı sırada ele alır: üçgenler, köşeler, çizge çıkarma, özellik testi. R. Diestel [@diestel2017, Bölüm 7], Erdős ve Stone'un teoremini düzenlilik lemmasından ispatlar. D. Conlon ve J. Fox'un derleme makalesi [@conlonfox2013], sınırlar ve çıkarma lemmasının birçok biçimi hakkında okumak için en iyi yerdir.

Mathlib'de üçgenler için sayma lemması ve çıkarma lemması, `SimpleGraph.triangle_counting` ve `SimpleGraph.triangle_removal` adlarıyla vardır [@mathlib2026]. Mathlib'de sonlu değişmeli gruplar için ve ızgara için köşeler teoremi de `corners_theorem` ve `corners_theorem_nat` adlarıyla vardır ve Mathlib, Roth teoremini, yani `roth_3ap_theorem_nat` teoremini, bizim yaptığımız gibi çıkarır. @prop:rmvl-lower içindeki alt sınır, `rothNumberNat_le_ruzsaSzemerediNumberNat` teoremine karşılık gelir. Kullandığımız sürümde genel çizgeler için çıkarma lemması da kritik ayrıtlar üzerine olan teorem de yoktur.
