---
title: Notlar
source: content/T8-diophantine-approximation/02-continued-fractions-revisited/notes.md
source_hash: "6a8ef1bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Euler, $e$'nin kısmi bölümlerini verdi [@euler1744]. @sec:dcfr-e kısmındaki integraller Hermite'e dayanır ve ispatımız Cohn'u izler [@cohn2006]. Padé, bir kuvvet serisinin yaklaşımlarını bir tabloda düzenledi [@pade1892]. Ortak kuyruklar üzerine teorem, Serret'nin yüksek cebir ders kitabındandır [@panti2018].

Markov, @thm:dcfr-markov içindeki sayıları kuadratik formlarla buldu [@markov1879; @markov1880]. Hurwitz, kesirler için $\sqrt5$ sınırını ispatladı [@hurwitz1891]. Steinhaus üç uzaklık üzerine teoremi sanı olarak ortaya attı ve Sós, Surányi ile Świerczkowski onu 1958'de ispatladı [@sos1958; @suranyi1958; @swierczkowski1958].

Zaremba, sanısıyla integrallerin hesaplanmasında karşılaştı [@zaremba1972]. Hall'un makalesi daha eskidir [@hall1947]. Hemen hemen bütün $q$ için olan teoremden sonra [@bourgainkontorovich2014], 2026 tarihli bir ön baskı bütün asal $q$ için mutlak bir sınır iddia ediyor [@shkredov2026]. Bu ön baskı hakem denetiminden geçmemiştir.

## Buradan nereye

Bölüm 3, $e$'nin üssünden başlar ve $e$'nin aşkın olduğunu ispatlar. Bölüm 10, $(1 - z)^{1/3}$ fonksiyonunun Padé yaklaşımlarını kullanır. Bölüm 11, verilen bir üsse sahip sayıların kümesinin ne kadar büyük olduğunu sorar. Hemen hemen bütün sayılar için kısmi bölümler N16'da, Bölüm 6'da ele alınır.

Mathlib'de [@mathlib2026] yakınsayanlar `Real.convergent` adını taşır. Legendre ölçütü `Real.exists_rat_eq_convergent`, Hurwitz teoremi ise `Real.infinite_rat_abs_sub_lt_one_div_sqrt_five_mul_den_sq_of_irrational` adıyla bulunur. `LiouvilleWith` yüklemi, verilen bir kuvvetle yaklaşımı betimler.

## Başka kitaplar

[@cassels1957], Markov teoreminin bir ispatını içeren kısa bir klasiktir. [@bugeaud2004, Bölüm 1] üsleri ve Khinchin teoremini ele alır. [@aigner2013], Markov sayılarının hikâyesini ispatlarla birlikte anlatır.
