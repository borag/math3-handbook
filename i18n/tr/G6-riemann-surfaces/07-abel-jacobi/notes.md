---
title: "Notlar"
source: content/G6-riemann-surfaces/07-abel-jacobi/notes.md
source_hash: "93676a59"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Abel, cebirsel fonksiyonların integrallerinin toplamları üzerine büyük makalesini Ekim 1826'da Paris Akademisi'ne verdi. Hakemler o yaşarken makale hakkında rapor vermedi ve makale 1841'de basıldı [@abel1841]. Makale, tek bir cebirsel fonksiyonun, bir eğrinin değişen ikinci bir eğriyle karşılaştığı noktalara kadar alınan integrallerinin toplamlarını ele alır. @prop:ajac-trace, holomorf diferansiyellerin ve $f = t$ eğrilerinin durumudur. Abel ayrıca bir eliptik integralin tersinin iki periyodunu bulmuştu [@abel1827b] ve Jacobi bu fonksiyonları teta serilerine açtı [@jacobi1829].

1832'de Jacobi hipereliptik integrallerin ters çevrilmesini sordu ve onlara Abel'in adını verdi [@jacobi1832]. 1835'te, tek değişkenli bir fonksiyonun üç bağımsız periyodu olamayacağını ve iki integrali birden ters çevirip dört periyotlu iki değişkenli fonksiyonlar elde etmek gerektiğini gösterdi [@jacobi1835]. @exr:ajac-jacobi bu yolu izler. Cins $2$ durumunu Göpel ve Rosenhain, kısa süre sonra da hipereliptik durumu Weierstrass çözdü. Riemann 1857'de bütün cebirsel fonksiyonları ele aldı [@riemann1857]. Yüzeyi kesip açtı, bilineer bağıntıları buldu ve periyotlardan $g$ değişkenli teta fonksiyonunu kurdu.

## Buradan nereye

Bölüm 8 her kompakt Riemann yüzeyinin bir cebirsel eğri olduğunu gösterir. Bölüm 9, cinsi $1$ olan bir yüzeyin bir simit olduğunun ikinci bir ispatını veren uniformizasyon teoremini ispatlar.

Mathlib'de [@mathlib2026] iki periyodun kafesini `PeriodPair.lattice` olarak, `PeriodPair.weierstrassP` fonksiyonunu ve onun diferansiyel denklemini bulduk. Orada bir yüzeyin periyot matrisini, Jacobi varyetesini, Abel teoremini ya da ters çevirme teoremini bulmadık.

## Başka kitaplar

Forster [@forster1981] Abel teoremini @lem:ajac-weak-solution içindeki pürüzsüz çözümlerle ispatlar ve ters çevirme teoremini bizim gibi çıkarır. Farkas ve Kra [@farkaskra1992] yüzeyi kesip açar ve üçüncü tür diferansiyelleri kullanır; Riemann'ın teta fonksiyonunun sıfırları üzerine teoremini ayrıntılı olarak ele alırlar. Miranda [@miranda1995] cebirsel eğriler için ispatları verir, McKean ve Moll [@mckeanmoll1997] ise cins $1$'de kalır. Mumford'un dersleri [@mumford1983] teta fonksiyonlarından başlar.
