---
title: "Notlar"
source: content/T2-algebraic-number-theory/09-cyclotomic-fields/notes.md
source_hash: "24c78a22"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Euler 1753 tarihli bir mektupta $3$ üssü için bir ispatı olduğunu ileri sürdü, ama 1770 tarihli *Algebra*'sındaki ispatta bir boşluk vardır. $a + b\sqrt{-3}$ sayılarıyla, tam sayıların aritmetiğine sahiplermiş gibi hesap yaptı. Sophie Germain problemi iki duruma ayırdı ve birinci durumu $100$'den küçük bütün asal üsler için ispatladı [@oconnor1996fl].

1 Mart 1847'de Lamé Paris'te genel bir ispat duyurdu [@lame1847] ve fikrin Liouville'den geldiğini söyledi. Ardından Liouville konuştu ve asallara ayrılışın biricik olduğundan kuşku duydu. 24 Mayıs'ta, Kummer'in bunun biricik olmadığını ve ideal sayıların onu onardığını söylediği bir mektubu okudu [@oconnor1996fl]. Kummer ideal sayıları 1845'te bulmuştu [@lemmermeyer2009]. Düzenli asallar için ispat Mart 1847'nin sonundandır ve onu Nisan'da Dirichlet'ye gönderdi. Lemmermeyer, mektuplardan, Jacobi'nin Jacobi toplamları üzerine çalışmasının Kummer'i ideal sayılarına götürdüğünü gösterir [@lemmermeyer2009]. Paris Akademisi 1857'de teorem için ödülünü Kummer'e verdi, oysa Kummer yarışmaya katılmamıştı [@oconnor1997ku]. Düzenli asallar için, iki durumla ve ölçütle birlikte, tam ispat [@kummer1850] içindedir.

## Buradan nereye

Bölüm 5, bir sınıf grubunun aşikâr olduğunu ispatlamaya yarayan sınırlar verir, Bölüm 6 ise onun her zaman sonlu olduğunu ispatlar. Bölüm 7 birimler grubunun rankını bulur. Bölüm 10, Kummer ölçütünün dayandığı sınıf sayısı formülünü ispatlar. T4'te $x^3 + y^3 = 1$ eğrisi bir eliptik eğridir ve Kısım 9'un $\lvert A \rvert < 2\sqrt p$ sınırı, bütün eliptik eğriler üzerine bir teoremin bir durumudur.

Mathlib'de [@mathlib2026] asal kuvvetleri için @thm:cyfd-integers `IsCyclotomicExtension.Rat.isIntegralClosure_adjoin_singleton_of_prime_pow`'dur ve `IsCyclotomicExtension.Rat.discr_prime_pow` diskriminanttır. `IsCyclotomicExtension.Rat.three_pid` ve `IsCyclotomicExtension.Rat.five_pid` adları @prop:cyfd-euclidean önermesine aittir ve tam sayılar için @thm:cyfd-three `fermatLastTheoremThree`'dir. Orada düzenli asalların bir tanımını bulamadık.

## Başka kitaplar

[@edwards1977] Kummer'in yolunu, onun hesaplarıyla, adım adım izler ve düzenli asallar için iki durumu da ispatlar. [@stewarttall2015] yeni başlayan birini cebirsel sayılardan Kummer teoremine götürür. [@marcus2018] içinde siklotomik cisimler üzerine birçok alıştırma vardır. [@irelandrosen1990] Gauss ve Jacobi toplamlarını ele alır ve bunlarla eğriler üzerindeki noktaları sayar. [@washington1997], Kummer'den sonraki siklotomik cisimler üzerine standart kitaptır; Kısım 8 ve 10'daki, Herbrand'ın teoremine kadar olan ifadelerin ispatlarını içerir.
