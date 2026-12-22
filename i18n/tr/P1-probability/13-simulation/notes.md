---
title: Notlar
source: content/P1-probability/13-simulation/notes.md
source_hash: "f947face"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Georges-Louis Leclerc, Buffon Kontu, 1777'de paralel tahtalardan oluşan bir zemine atılan bir iğnenin bir çizgiyi kesme olasılığını sordu [@buffon1777]. Monte Carlo yöntemi adını savaştan sonra Los Alamos'ta aldı. Stanislaw Ulam ve John von Neumann orada nötronların yayılımı için yeni bilgisayarlarda rastgele oyunlar kullandılar. Nicholas Metropolis ve Ulam, yöntem hakkındaki ilk makaleyi 1949'da yayımladılar [@metropolis1949].

Bilgisayarların rastgele sayılara ihtiyacı vardı. Von Neumann orta kare yöntemini ve reddetme yöntemini önerdi [@vonneumann1951]. Derrick Lehmer ise 1949'da çarpımsal kongrüans üretecini önerdi [@lehmer1951]. Doğrusal kongrüans üreteçleri kırk yıl boyunca standart oldu. George Marsaglia 1968'de bu üreteçlerin demetlerinin düzlemler üzerinde yer aldığını gösterdi [@marsaglia1968]. Makoto Matsumoto ve Takuji Nishimura 1998'de Mersenne Twister'ı yayımladılar [@matsumoto1998]. Melissa O'Neill de 2014'te PCG ailesini yayımladı [@oneill2014].

Alastair Walker takma ad yöntemini 1974'te buldu ve 1977'de yayımladı [@walker1977]. Michael Vose 1991'de bu yöntemin doğrusal zamanda kurulmasını gösterdi [@vose1991]. Marsaglia ve Wai Wan Tsang ziggurat yöntemini 2000'de yayımladılar [@marsaglia2000].

## Buradan nereye

Monte Carlo yöntemleri, hesaplama yapan her bilimin bir aracıdır. Yarı Monte Carlo yöntemleri rastgele noktaların yerine uzayı daha düzgün dolduran dizileri koyar.

Markov zinciri Monte Carlo, Bayesçi istatistiğin başlıca hesaplama aracıdır. Bölüm 12'deki karışma süreleri bir zincirin ne kadar hızlı karıştığını ölçer [@levin2017]. Önem örneklemesi (@exr:sim-importance) nadir olayların olasılıklarını kestirir. Brown hareketi gibi sürekli zamanlı süreçlerin simülasyonu P3'te yer alır.

## Başka kitaplar

Luc Devroye (1986), verilen bir dağılımdan örnekleme konusunda standart eserdir [@devroye1986]. Donald Knuth (1997), Bölüm 3'te düzgün üreteçleri, spektral testi ve istatistiksel testleri derinlemesine ele alır [@knuth1997]. Art Owen (2013), varyans azaltma ve önem örneklemesini içeren, Monte Carlo yöntemleri üzerine ücretsiz ve modern bir kitaptır [@owen2013]. Christian Robert ve George Casella (2004), istatistik için Monte Carlo yöntemlerini ve Markov zinciri Monte Carlo ispatlarını ele alır [@robert2004]. Genel durum uzaylarındaki zincirler için Sean Meyn ve Richard Tweedie'ye (2009) bakın [@meyn2009].

## Lean

Mathlib sözde rastgele üreteçleri modellemez, çünkü sabit bir tohumla çalışan bir program bir fonksiyondur, rastgele değişken değildir. Lebesgue ölçüsü `MeasureTheory.volume` ile gösterilir. `Real.volume_Ioc` bir aralığın uzunluğunu verir. @thm:inverse-transform teoreminin arkasındaki olgu budur ve @exr:sim-lean alıştırmasında bu olgu ispatlanıyor. `ProbabilityTheory.cdf`, $\mathbb{R}$ üzerindeki bir dağılımın dağılım fonksiyonudur. Kesikli dağılımlar ise `PMF` ile gösterilir. Mathlib'de kantil fonksiyonu, Box-Muller teoremi ve Metropolis algoritması yoktur.
